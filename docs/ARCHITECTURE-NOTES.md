# ARCHITECTURE-NOTES — Fase 1: lectura del fork de LinearMouse

> Resultado de la **Fase 1** de `SPEC.md` (§5.1, §8). Solo lectura: no se ha modificado código.
> Base: `upstream/main` @ `e36ee2f` ("Fix lint failures with SwiftFormat 0.64.8"). Rutas relativas a la raíz del repo.
> Lo que está **verificado leyendo código** se afirma sin más. Lo que es **hipótesis o no se ha probado** va marcado con **[?]**.

---

## 0. Resumen ejecutivo

1. **La aceleración del puntero NO pasa por el event tap.** LinearMouse solo escribe propiedades HID en el servicio del dispositivo (`HIDPointerResolution`, `HIDMouseAcceleration`/`HIDPointerAcceleration`, `HIDUseLinearScalingMouseAcceleration`). Los deltas de movimiento no se tocan en ningún sitio hoy.
2. **Ya existe un event tap de movimiento** (`mouseMoved` y `*Dragged`), separado del tap de botones/rueda y apagado salvo que alguna regla lo necesite. El modo "Curva de Windows" cabe como un `EventTransformer` nuevo que declare esa necesidad.
3. **Hay una vía a cuentas crudas ya montada:** cada `PointerDevice` registra un `IOHIDDeviceRegisterInputValueCallback` (valores HID X/Y con marca de tiempo) y `PointerDeviceManager` recibe `IOHIDEvent`s por `IOHIDEventSystemClient`. Hoy solo se usan para "marcar dispositivo activo" y rueda.
4. **Riesgo principal de la vía B** (descubierto en el código, ver §5.3): el propio proyecto documenta que devolver `nil` para un `mouseMoved` **no impide** que el cursor se mueva. Hay que comprobar empíricamente si reescribir `delta` y `location` del evento en el tap HID basta para mover el cursor a la posición deseada.
5. **Conflicto de esquema con SPEC §5.3:** `pointer.acceleration` ya existe y es un **número** (0–40). No se puede convertir en objeto `{mode: "windows", …}` sin romper configuraciones existentes. Propuesta en §7.
6. **Ruta de configuración real:** `~/Library/Application Support/linearmouse/linearmouse.json`; `~/.config/linearmouse/linearmouse.json` es la ruta **obsoleta** (se sigue leyendo). SPEC §5.1 cita solo la obsoleta.
7. **Rueda:** el ajuste existente `scrolling.distance.vertical: 3` ya implementa "3 líneas por salto" por dispositivo. Probablemente no hay que escribir código nuevo para §6 (solo configurar y verificar).

---

## 1. Entorno y compilación

| Dato | Valor |
|---|---|
| Fork | https://github.com/varogarmos1/linearmouse (remotes `origin` = fork, `upstream` = linearmouse/linearmouse) |
| macOS del Mac | 26.7.3 (25G342), Apple M5 Pro |
| Xcode | 27.2 (27B52) |
| Pantallas visibles ahora | **Solo** "Color LCD" (Liquid Retina XDR, 3024×1964). La externa no está conectada → **la pregunta del Dell (SPEC §9) sigue abierta**. |
| Proyecto | `LinearMouse.xcodeproj`, esquema `LinearMouse`; módulos locales SwiftPM en `Modules/` (PointerKit, HIDPP, GestureKit, KeyKit, DockKit, ObservationToken) |
| Deployment target | `LM_DEPLOYMENT_TARGET = 10.15` (12.0 con SDK macosx27) en `Config.xcconfig`. CLAUDE.md del repo exige **preservar el mínimo**: no usar APIs > 10.15 sin `#available`. |
| Bundle id en dev | `com.lujjjh.dev.LinearMouse` (`Config.xcconfig`) |
| Firma | No existe `Signing.xcconfig` (se genera con `Scripts/configure-code-signing`). Compilar sin firmar funciona, pero **TCC (Accesibilidad / Monitorización de entrada) liga el permiso a la firma**: con firma ad-hoc cambiante habrá que reconceder permisos tras cada compilación. [?] |
| Tests | `LinearMouseUnitTests/` (XCTest, ~100 ficheros) + `swift test --package-path Modules/<X>`; `Makefile` target `test` |
| Linter | `swiftformat --lint` y `swiftlint` (hook pre-commit en `Scripts/pre-commit`) |

Estado de la compilación base (SPEC §5.1.1): ver §9 al final de este documento.

---

## 2. Mapa de componentes relevantes

```
IOKit/HID                                   CoreGraphics
  IOHIDEventSystemClient ───────┐             cghidEventTap (headInsert, defaultTap)
  IOHIDServiceClient props      │               ├─ tap "botones/rueda/teclas"  (siempre activo)
  IOHIDDevice input values      │               └─ tap "movimiento"            (solo si hace falta)
        │                       │                          │  EventThread (hilo propio)
 PointerKit (Modules/)          │                          ▼
  PointerDeviceManager ─ PointerDevice          GlobalEventTap.callback
        │                                                  │
 DeviceManager ── Device (VID/PID/…) ◄── deviceFromCGEvent ┘
        │                                    EventTransformerManager.resolve → getRoute(device, process, display)
        │  updatePointerSpeed(for:)                         │  Configuration.matchScheme(...) → Scheme fusionado
        ▼                                                   ▼
 PointerSchemeApplier (propiedades HID)           cadena [EventTransformer] (rueda, botones, redirect-to-scroll…)
```

### 2.1 Identificación de dispositivos

- `Modules/PointerKit/Sources/PointerKit/PointerDeviceManager.swift`: crea un `IOHIDEventSystemClient` con matching `GenericDesktop/Mouse` y `GenericDesktop/Pointer`, mantiene `[IOHIDServiceClient: PointerDevice]` y notifica altas/bajas y `IOHIDEvent`s.
- `Modules/PointerKit/.../PointerDevice.swift:101`: envuelve un `IOHIDServiceClient` (+ `IOHIDDevice?`); lee `vendorID`, `productID`, `product`, `serialNumber`, `transport`, `locationID`, etc.
- `LinearMouse/Device/Device.swift:43`: modelo de la app (`id`, `vendorID`, `productID`, `serialNumber`, `productName`, `category`: mouse|trackpad). `detectCategory` (≈`Device.swift:648`) clasifica Magic Mouse/Trackpad/trackpad integrado por VID/PID de Apple.
- `LinearMouse/Device/DeviceManager.swift`: ciclo de vida, `markDeviceActive`, `lastActiveDeviceRef`.
- **Atribución evento → dispositivo** (`DeviceManager.swift:926`, `deviceFromCGEvent`): `CGEventCopyIOHIDEvent(event)` → `IOHIDEventGetSenderID` → `EventDeviceSnapshot.device(for:)`. **Si no hay IOHIDEvent (teclas, eventos sintéticos) o el sender no se conoce, devuelve `lastActiveDevice`** (`Device/EventDeviceSnapshot.swift`, `device(for:)`). Existe también `identifiedDevice(for:)` (`DeviceManager.swift:922`), que **no** recurre al último activo.
  - ⚠ Para el filtro estricto de SPEC §5.2.6 hay que usar la atribución *identificada*, no la que cae al último dispositivo activo; si no, un evento sintético o de otro origen podría heredar el perfil del Razer.

### 2.2 Esquema de configuración y perfiles

- `LinearMouse/Model/Configuration/Configuration.swift`: `Configuration { $schema, schemes: [Scheme] }`. `matchScheme(...)` recorre **todos** los `schemes` activos en orden y los **fusiona** (los posteriores pisan a los anteriores) → `Scheme` resultante.
- `Model/Configuration/Scheme/Scheme.swift`: `Scheme { if: [If]?, scrolling, pointer, buttons, logitech }`. `isActive(in:)`: sin `if` = siempre; con varios `if` = OR.
- `Model/Configuration/Scheme/If/If.swift` + `Model/Configuration/DeviceMatcher.swift`: condiciones por `device` (`vendorID`/`productID` en hex vía `@HexRepresentation`, `productName`, `serialNumber`, `category`), `app`, `display`, proceso… Un esquema es "específico de dispositivo" si tiene un único `if` con VID **y** PID.
- **Pantalla:** `ScreenManager` (`ScreenManager/ScreenManager.swift`) publica `currentScreenName` (y una copia thread-safe `currentScreenNameSnapshot` para el hilo de eventos); `displayName(at: CGPoint)` resuelve por posición. La coincidencia es por **nombre** de pantalla (`if.display`). El nombre llega a `matchScheme(withDisplay:)`.
  - El `ScreenManager` actualiza por notificación de cambio de pantallas + temporizador; el propio código avisa de que el snapshot "puede ir retrasado hasta medio segundo" en un cruce rápido (por eso existe `displayName(at:)`).
- **Carga/validación** (`State/ConfigurationState.swift`, `Configuration.load`): lee JSON con `JSONPatcher` (tolera comentarios/comas) y decodifica con `Codable`. **No hay validación contra JSON Schema en ejecución**; "validar" = que el `Decodable` no falle (mensajes en `ConfigurationError`). Recarga en caliente con `FileWatcher`.
- **Rutas** (`ConfigurationState.configurationPaths`):
  1. `~/Library/Application Support/linearmouse/linearmouse.json` (preferida)
  2. `~/.config/linearmouse/linearmouse.json` (obsoleta, se sigue leyendo)
- **Esquema publicado:** `Documentation/Configuration.d.ts` → `npm run generate:json-schema` → `Documentation/Configuration.json` (+ `Configuration.md`). Hay `LinearMouseUnitTests/Model/ConfigurationSchemaTests.swift`. CLAUDE.md del repo: regenerar el schema tras tocar el `.d.ts`.

### 2.3 Cómo se aplican hoy velocidad y aceleración (SPEC §5.1.2)

Camino: `ConfigurationState.configuration` → `DeviceManager.updatePointerSpeed(for:)` (`DeviceManager.swift:954`) → `matchScheme(withDevice:, withPid: frontmost, withDisplay:)` → `device.pointerSchemeState.apply(scheme, to: device)` → `PointerSchemeApplier.apply` (`Device/PointerSchemeApplication.swift:53`) → métodos de `Device`:

| Ajuste del esquema | Método (`Device.swift`) | Propiedad HID escrita (`PointerDevice.swift`) |
|---|---|---|
| `pointer.speed` (0…1) | `setPointerSpeed` (:710) | `HIDPointerResolution` (IOFixed, clamp 10…1995; speed = 1/resolución normalizada) |
| `pointer.acceleration` (0…40) | `setPointerAcceleration` (:699) | `HIDMouseAcceleration` o `HIDPointerAcceleration` (según `pointerAccelerationType`) |
| `pointer.disableAcceleration` | `setDisablePointerAcceleration` (:721) | `HIDUseLinearScalingMouseAcceleration` = 1; si el dispositivo no la soporta, `setPointerAcceleration(-1)` |

- Es por **servicio HID** (por dispositivo), no global → es lo que permite tocar solo al Razer sin afectar al trackpad.
- Con `disableAcceleration: true` la velocidad deja de aplicarse (`PointerSchemeApplier`: "Speed changes while disabled are recorded but not applied"). Con escalado lineal, **el escalado del delta lo sigue haciendo macOS** según la "resolución" del dispositivo; el tap recibe deltas ya escalados. [?] Habrá que medir el factor (cuentas→delta) con el Razer.
- `Device.restore…` devuelve las propiedades originales al cerrar la app (`restorePointerAccelerationAndPointerSpeed`, `restoreUseLinearScalingMouseAcceleration`). Reutilizable tal cual.
- **No hay ninguna lectura/escritura de `mouseEventDeltaX/Y` para mover el puntero** en el código existente (solo en `PointerRedirectsToScrollTransformer` para convertir movimiento en scroll, y en el reconocimiento de gestos).

### 2.4 Event tap

- `EventTap/EventTap.swift`: `CGEvent.tapCreate(tap: .cghidEventTap, place: .headInsertEventTap, options: .defaultTap)` — es un tap **activo** (puede modificar/descartar) a nivel HID. Incluye temporizador de salud (5 s) y reactivación ante `tapDisabledByTimeout`.
- `EventTap/GlobalEventTap.swift:121-145`: **dos taps**:
  1. `eventTypes = EventType.all` sin movimiento (botones, rueda, teclas, `flagsChanged`).
  2. Tap de **movimiento** (`mouseMoved`, `left/right/otherMouseDragged`), con `EventTap.Control(isEnabled: false)`; se activa si `manager.pointerMotionRequirements` no está vacío o hay "focus follows mouse".
- `EventTap/EventType.swift:48` `PointerMotionRequirements(configuration:)`: hoy solo se activa por `pointer.redirectsToScroll` (sin trigger) y `buttons.switchPrimaryButtonAndSecondaryButtons` (solo `.dragged`). **El modo Windows debe añadirse aquí** (`.moved` + `.dragged`), si no el tap de movimiento no se enciende.
- Todo corre en un hilo propio (`EventTap/EventThread.swift`, `com.linearmouse.event-thread`, QoS userInteractive). Cualquier estado de transformadores se toca **solo** en ese hilo.
- `GlobalEventTap.callback` → `EventTransformerManager.resolve(...)` → `transform(event)`.

### 2.5 Cadena de transformadores

- `EventTransformer/EventTransformer.swift`: `protocol EventTransformer { var handlesPointerMotion: Bool; func transform(_:in:) -> CGEvent? }`. Devolver el mismo `CGEvent` (mutado) o `nil` (descartar). `handlesPointerMotion` por defecto `true`; los transformadores de rueda lo ponen a `false` para no ver movimiento.
- `EventTransformerManager.getRoute` (`EventTransformerManager.swift:825`): construye la lista según el `Scheme` fusionado de (dispositivo, proceso, pantalla), con caché LRU (16) por `CacheKey(deviceID, deviceMatcher, process, screen)`. Hay un `TODO: Patch EventTransformer instead of rebuilding`.
- `ConfigurationDiff.affectsEventTransformers` (`Model/Configuration/ConfigurationDiff.swift:12`) decide cuándo reconstruir rutas. **Solo mira** `scrolling`, `buttons`, `pointer.redirectsToScroll*`. Un ajuste nuevo de `pointer` quedaría **ignorado en caliente** si no se añade aquí.
- Referencia útil para movimiento: `PointerRedirectsToScrollTransformer` (lee `mouseEventDeltaX/Y`, hace `CGWarpMouseCursorPosition`, devuelve `nil`) y los tests `PointerMotionPipelineTests` / `PointerMotionPerformanceTests` (infraestructura de tests de movimiento con `CGEvent(source: nil)`).

### 2.6 Rueda (SPEC §6)

- `scrolling.distance.{vertical,horizontal}` (`Model/…/Scrolling/Distance.swift`): `"auto"`, entero (= líneas) o `"Npx"`.
- `LinearScrollingVerticalTransformer` (`EventTransformer/LinearScrollingVerticalTransformer.swift`): para `.line(n)` pone `continuous = false` y `deltaY = unidades_normalizadas * n`; para `.pixel(n)` fuerza `continuous = true` y escribe `deltaYPt`/`deltaYFixedPt`. Descarta eventos con `momentumPhase != none`. Se añade en `getRoute` solo si el esquema fusionado define `distance` (`EventTransformerManager.swift:1007`).
- `scrolling.acceleration` / `scrolling.speed`: neutros por defecto (`ScrollingAccelerationSpeedAdjustmentTransformer` solo se añade si ≠ 1 / ≠ 0). `scrolling.smoothed` desactivado por defecto.
- **Aislamiento del trackpad:** depende de que el esquema tenga `if.device` con VID/PID del Razer **y** de que la atribución evento→dispositivo sea correcta. Un esquema sin `if` o con `category: mouse` aplicaría `distance` a todos. Para el trackpad hay que comprobar que los eventos continuos con fase (`scrollPhase`) no pasan por `LinearScrolling*` [?] (el código de `LinearScrollingVertical` filtra solo por `momentumPhase`, no por `continuous`).

---

## 3. Qué hace falta para el modo "Curva de Windows"

### 3.1 Piezas existentes que se reutilizan tal cual
- Perfil por dispositivo/pantalla/app (`If`, `DeviceMatcher`, `matchScheme`).
- Desactivar la aceleración de macOS por dispositivo (`pointer.disableAcceleration`) y restaurarla al salir.
- Tap de movimiento y su activación bajo demanda (`PointerMotionRequirements`).
- Hilo de eventos, caché de rutas, tests de pipeline de movimiento.
- `PointerDevice.observeInput` (IOHIDValue crudo con marca de tiempo) y `PointerDeviceManager.observeEventReceived` (IOHIDEvent) como fuentes de cuentas crudas.

### 3.2 Piezas nuevas (cuando llegue la fase 4; **no** se escribe nada ahora)
1. Modelo de config (`Scheme.Pointer`) + `merge` + `Documentation/Configuration.d.ts` + schema regenerado + tests de decodificación.
2. `ConfigurationDiff.affectsEventTransformers` y `PointerMotionRequirements(configuration:)`.
3. Un `EventTransformer` (p. ej. `WindowsPointerCurveTransformer`) añadido en `getRoute` **solo cuando el esquema fusionado lo pide**.
4. Núcleo de cálculo **puro y sin CoreGraphics** (decodificar curva 16.16, interpolación por tramos, ganancia, acumulador de restos) para poder testearlo contra la tabla de SPEC §3.
5. Fuente de cuentas crudas + marcas de tiempo por dispositivo (ver §5.2) y su puente al hilo de eventos.

---

## 4. Vía A (nativa) — qué sabemos y qué no

Lo que el código **demuestra**: LinearMouse solo escribe **escalares** (`HIDPointerResolution`, `HIDMouseAcceleration`). No hay ninguna curva por tramos ni tabla de aceleración en el repo. Con eso solo se elige entre las curvas integradas de macOS.

Lo que **no se sabe** [?] y es el objeto de la Fase 3 (medio día máximo, SPEC §5.2.A):
- Si `IOHIDServiceClientSetProperty` admite en macOS 26 propiedades de tabla/curva por servicio (candidatas a comprobar por nombre: `HIDPointerAccelerationTable`, `HIDMouseAccelerationTable`, claves de curvas paramétricas de `IOHIDFamily`). No las he probado ni confirmado su existencia.
- Si el servicio acepta la escritura sin entitlements/root y si el valor se respeta tras reconexión/suspensión.
- Si, aun aceptadas, la curva paramétrica puede aproximar la de Windows dentro del ±5 % (SPEC §7.2).

Observación: `PointerDevice.setDynamicProperty` ya devuelve el `Bool` de `IOHIDServiceClientSetProperty`, así que la prueba de viabilidad puede hacerse con un script Swift aparte usando la misma llamada, sin tocar el fork.

---

## 5. Vía B (reemplazo de eventos) — hallazgos y riesgos

### 5.1 Qué recibe el tap
En `cghidEventTap` el `CGEvent` ya viene escalado por `IOHIDSystem` (resolución + curva/escalado lineal). `mouseEventDeltaX/Y` (enteros) y `event.location` (posición ya integrada). Por tanto, **tras `disableAcceleration`** el delta es `cuentas × factor_lineal(resolución)` y hay que calibrar ese factor o ignorar el delta y usar cuentas crudas. [?]

### 5.2 Cuentas crudas y marcas de tiempo (SPEC §5.2.B.2-3)
Fuentes ya cableadas en el fork:
- **`IOHIDDeviceRegisterInputValueCallback`** (`PointerDevice.swift:188-192`): un `IOHIDValue` por elemento (X, Y, rueda, botón) con `IOHIDValueGetTimeStamp`. Abre el dispositivo sin `Seize` (`IOHIDDeviceOpen(..., kIOHIDOptionsTypeNone)`), por lo que convive con el sistema. Está programado en `PointerDeviceRunLoopScheduling.inputCallbacks.mode` (run loop del hilo que crea el `PointerDevice`, la cola principal). [?] Latencia y agrupación de este callback a 1000 Hz sin medir; conviene medirlo antes de basar H1 en él.
- **`IOHIDEventSystemClientRegisterEventBlock`** (`PointerDeviceManager.swift:122`): `IOHIDEvent`s (puntero con deltas en punto fijo, rueda…). Hoy `DeviceManager.eventReceived` solo mira rueda.
- Ambos llegan por una vía **distinta** al `CGEvent` del tap; habrá que **correlacionar** (por dispositivo + tiempo) para saber qué cuentas corresponden a qué evento, o bien calcular la velocidad en el hilo del dispositivo y publicarla al hilo de eventos (patrón que ya usa `EventDeviceSnapshot` con `NSLock`).
- SPEC §5.2.B.3 pide `m_equiv = v / 1000` con `v` en cuentas/s calculada por marcas de tiempo: necesita estado por dispositivo (ventana de cuentas + `t`) en el transformador.

### 5.3 ⚠ El cursor se mueve aunque se descarte el evento
`LinearMouse/EventTransformer/PointerRedirectsToScrollTransformer.swift:28-32` documenta:

> "Despite making this function return nil, the mouseMoved event still causes the cursor to move, so we need to manually move the cursor…" (`warpPointer(event.location)`)

Implicaciones para SPEC §5.2.B.5 ("reescribe la posición del evento, no solo el delta"):
- **No está confirmado** que modificar `mouseEventDeltaX/Y` o `event.location` en el tap HID cambie el movimiento real del cursor. Si el cursor ya se movió antes del tap, la ganancia nueva no tendría efecto visible o provocaría doble movimiento.
- Alternativas a probar en la Fase 3/4, de menos a más invasiva: (a) mutar `delta` y `location` del evento y comprobar el cursor; (b) `CGWarpMouseCursorPosition` + `CGAssociateMouseAndMouseCursorPosition` (con los efectos secundarios conocidos: se pierde el "pegado" de bordes y puede interferir con arrastres); (c) anular y publicar un evento sintético (LinearMouse ya marca sintéticos con `CGEvent+LinearMouseSynthetic.swift` para no reprocesarlos).
- Esta es la **primera prueba que habría que hacer** en la fase de viabilidad de B, antes de invertir en el modelo de curva.

### 5.4 Pantallas
- La posición de `CGEvent` está en puntos globales (origen arriba-izquierda de la principal). El salto entre pantallas y los límites los gestiona el sistema al integrar la posición; si se reescribe `location` habrá que **clampear a la unión de pantallas** y manejar el cruce (SPEC §5.2.B.5).
- Ganancia por pantalla (SPEC §4, opción 2): la clave `display` ya existe en `If` y llega a `getRoute` (la ruta se **reconstruye** al cambiar de pantalla porque `screen` forma parte de `CacheKey`). Bastaría un parámetro `screenDPI`/factor distinto por esquema con `if.display`. Cuidado con el retraso del `ScreenManager` en cruces rápidos; preferir `displayName(at: event.location)`.

### 5.5 Rendimiento
El tap de movimiento ejecuta `resolve` + cadena por **cada** evento de movimiento. Ya hay `PointerMotionPerformanceTests`. El transformador debe evitar asignaciones por evento y no tocar el hilo principal.

---

## 6. Puntos de extensión concretos (dónde enchufar cada cosa)

| Necesidad | Fichero / símbolo | Cambio previsto |
|---|---|---|
| Nuevo campo de config | `Model/Configuration/Scheme/Pointer.swift` (`Scheme.Pointer`, `merge(into:)`) | Añadir ajuste nuevo + fusión |
| Schema/docs | `Documentation/Configuration.d.ts` → `npm run generate:json-schema` | Documentar y regenerar |
| Reconstruir en caliente | `Model/Configuration/ConfigurationDiff.swift` (`affectsEventTransformers`) | Incluir el campo nuevo |
| Encender el tap de movimiento | `EventTap/EventType.swift` (`PointerMotionRequirements.init(configuration:)`) | `formUnion(.all)` si hay modo Windows |
| Insertar el transformador | `EventTransformer/EventTransformerManager.swift` `getRoute` (≈ línea 1070, junto a `PointerRedirectsToScrollTransformer`) | `append(...)` condicional |
| Desactivar aceleración macOS | `Device/PointerSchemeApplication.swift` | Forzar `disableAcceleration` cuando el modo Windows está activo (o exigirlo en la validación) |
| Cuentas crudas | `PointerDevice.observeInput` / `PointerDeviceManager.observeEventReceived` | Fuente de cuentas+timestamp por dispositivo |
| Filtro estricto VID/PID | `If.device` (`DeviceMatcher`) + `DeviceManager.identifiedDevice(for:)` | No usar el fallback a `lastActiveDevice` |
| UI | `LinearMouse/UI/PointerSettings/` (existe; no leído en detalle) | Opcional; el SPEC prioriza JSON |

---

## 7. Conflictos entre SPEC.md y el fork (decisiones propuestas)

1. **`pointer.acceleration` ya es un número** (`Scheme.Acceleration`, `Unsettable<Decimal>`, rango 0…40; ver `Pointer.swift`). SPEC §5.3 propone `"acceleration": { "mode": "windows", … }`. Cambiarlo rompería configuraciones y el schema. **Propuesta:** clave hermana nueva, p. ej. `pointer.windowsAcceleration` (o `pointer.curve`), con los campos del SPEC (`xCurve`, `yCurve`, `sensitivity`, `screenDPI`, `windowsConstant`, `assumedPollingHz`, y los de H3 como `magnitude: "euclidean" | "maxMinHalf"`). **A decidir con el usuario.**
2. **Ruta de config:** SPEC §5.1 menciona `~/.config/linearmouse/linearmouse.json`; la vigente es `~/Library/Application Support/linearmouse/linearmouse.json`.
3. **Ubicación de este documento:** el SPEC pide `docs/ARCHITECTURE-NOTES.md`; el repo ya tiene `Documentation/` (config y traducciones). Se respeta el SPEC (`docs/`). Tampoco existe aún `tools/measure/` (Fase 2).
4. **Contribución upstream:** `CLAUDE.md`/`AGENTS.md` del repo piden issue previa para features y atribución de agentes en commits. Aplica solo si se quisiera enviar un PR a LinearMouse; para el fork propio no bloquea.

---

## 8. Riesgos y preguntas abiertas (ordenadas por impacto)

1. **¿Reescribir `delta`/`location` en el tap HID mueve realmente el cursor?** (§5.3). Decide la viabilidad de B.
2. **Permisos:** el tap activo requiere Accesibilidad; con compilaciones sin firma estable habrá que reconceder. Decidir cómo firmar los builds de desarrollo (`Scripts/configure-code-signing`, requiere cuenta de desarrollador o certificado local). [?]
3. **Cuentas crudas vs. delta del evento:** medir el factor lineal cuentas→delta con `disableAcceleration` y el Razer a 1600 DPI. Medir también cómo agrupa macOS los paquetes a 1000 Hz (SPEC §5.2.B.3).
4. **Atribución de eventos** con el fallback a `lastActiveDevice` (§2.1).
5. **`ConfigurationDiff`** ignoraría el campo nuevo (§2.5) → fácil de olvidar; cubrirlo con test.
6. **Pantalla externa del Mac** (¿Dell U2417H? ¿resolución/escalado?): sin ella conectada no se puede resolver SPEC §4. Pendiente: ejecutar `system_profiler SPDisplaysDataType` con el Dell enchufado; también resolución en puntos del MacBook.
7. **Synapse / 1600 DPI** y **versión de macOS ↔ vía A**: ver SPEC §9. macOS es 26.7.3; la viabilidad de A sigue sin probar.
8. **H1–H4** del SPEC no se tocan aquí: se validan en Fase 2 con la página de medición.

---

## 9. Compilación y ejecución de la versión sin cambios (SPEC §5.1.1)

- **Compilación:** `xcodebuild build -project LinearMouse.xcodeproj -scheme LinearMouse -configuration Debug CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY=""` → **BUILD SUCCEEDED** (Xcode 27.2, macOS 26.7.3), 75 avisos, sin firma. La primera vez resuelve paquetes SwiftPM desde GitHub (tarda varios minutos).
- **Ejecución:** **no realizada todavía.** La app necesita permiso de Accesibilidad para crear el event tap y, al ser un build sin firma, ese permiso no será estable entre compilaciones. Pendiente de que el usuario decida cómo firmar (§8.2) y de lanzarla una vez para ver el comportamiento base.
- **Tests:** `xcodebuild test` no ejecutado en esta fase.
- Estado del repo: solo `SPEC.md` y `docs/` sin seguir; ningún fichero de código modificado.
