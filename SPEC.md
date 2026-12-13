# SPEC — Puntero "como en Windows" para el Razer Basilisk V3 en macOS

> Documento de partida para Claude Code. Objetivo: que el Razer Basilisk V3 en el Mac se sienta **igual que en el PC con Windows**, sin tocar el trackpad.
> Estado: los datos de Windows están medidos. El modelo de la curva tiene **hipótesis pendientes de validar** (marcadas con **H**).

---

## 1. Objetivo y alcance

- **Puntero:** reproducir la aceleración de Windows ("Mejorar precisión del puntero" activada, velocidad 6/11, curva por defecto) para **un solo dispositivo**: el Razer.
- **Rueda:** desplazamiento lineal, 3 líneas por salto, sin aceleración. Solo el Razer.
- **Trackpad:** no se toca. Ni el puntero ni el desplazamiento.
- **Fuera de alcance (por ahora):** botones, gestos y otros ratones.

**Enfoque elegido:** fork de [LinearMouse](https://github.com/linearmouse/linearmouse) (MIT, Swift). Ya resuelve los perfiles por dispositivo y por pantalla, desactivar la aceleración de macOS por dispositivo, los permisos de Accesibilidad y la barra de menús. Hay que añadir **un modo de puntero nuevo: "Curva de Windows"**. No reescribir lo que ya existe.

---

## 2. Datos medidos en Windows (PC "pc-garci", 13-12-2026)

| Parámetro | Valor |
|---|---|
| Ratón | Razer Basilisk V3, USB `VID_1532&PID_0099` |
| DPI / sondeo | 1600 DPI / 1000 Hz (perfil en la memoria interna; Synapse normalmente cerrado) |
| `MouseSensitivity` | 10 → posición 6/11 → multiplicador 1.0 |
| `MouseSpeed` / umbrales | 1 / 6 / 10 → mejora de precisión **activada** |
| `WheelScrollLines` / `WheelScrollChars` | 3 / 3 |
| Pantalla de uso | Dell U2417H, 1920×1080, escalado 100 % (96 DPI), 59–60 Hz, ancho útil ~52,7 cm (~36,4 px/cm) |
| Versión de Windows | Windows 10/11 (constante de pantalla 120, ver §3) |

Curvas del registro (hex, 5 puntos × 8 bytes, punto fijo 16.16 little-endian):

```
SmoothMouseXCurve: 00 00 00 00 00 00 00 00 15 6E 00 00 00 00 00 00 00 40 01 00 00 00 00 00 29 DC 03 00 00 00 00 00 00 00 28 00 00 00 00 00
SmoothMouseYCurve: 00 00 00 00 00 00 00 00 FD 11 01 00 00 00 00 00 00 24 04 00 00 00 00 00 00 FC 12 00 00 00 00 00 00 C0 BB 01 00 00 00 00
```

Decodificadas (son las curvas **por defecto** de Windows):

| Punto | X | Y |
|---|---|---|
| 0 | 0.0 | 0.0 |
| 1 | 0.43 | 1.0703 |
| 2 | 1.25 | 4.1406 |
| 3 | 3.86 | 18.9844 |
| 4 | 40.0 | 443.75 |

---

## 3. Modelo de la curva de Windows

No hay documentación oficial. Este modelo sale de la ingeniería inversa de MarkC (donewmouseaccel.blogspot.com, "Out of sync and upside down") y de scripts públicos que la reproducen.

Para cada **actualización del ratón** (cada paquete HID):

```
m      = magnitud del movimiento del paquete, en cuentas ("mickeys")
x      = m / 3.5
y      = interpolación lineal por tramos de la curva (X → Y) en x
px     = y * (DPI_pantalla / 120) * multiplicador_velocidad   # Win 8/10/11 usan 120 (Win 7: 150)
ganancia = px / m        # se aplica a (dx, dy) conservando la dirección
```

Con DPI_pantalla = 96 (100 %) y multiplicador = 1.0, el factor de pantalla es **0,8**.

**Hipótesis a validar:**
- **H1. Por paquete, no por tiempo.** La curva se aplica a las cuentas *de cada paquete*, así que la frecuencia de sondeo cambia la sensación: a 1000 Hz cada paquete lleva poco movimiento y la aceleración es más suave que a 125 Hz. MarkC lo describe así; hay que confirmarlo midiendo (§7).
- **H2. Constante 120** para Windows 10/11.
- **H3. Magnitud.** No está claro cómo combina Windows dx y dy. Usar la euclídea por defecto; la alternativa es `max + min/2`. El impacto es pequeño.
- **H4. Acumulación de restos subpíxel.** Windows arrastra los restos fraccionarios entre paquetes. Hay que hacer lo mismo para que los movimientos lentos no se pierdan.

### Tabla de referencia (1600 DPI, 1000 Hz, pantalla al 100 %, Dell U2417H)

| Velocidad del ratón | Cuentas/paquete | x | Ganancia (px/cuenta) | cm en pantalla por cm de ratón |
|---|---|---|---|---|
| 1–2 cm/s | 0,6–1,3 | 0,18–0,36 | 0,57 | 9,8 |
| 5 cm/s | 3,2 | 0,90 | 0,72 | 12,4 |
| 10 cm/s | 6,3 | 1,80 | 0,92 | 16,0 |
| 20 cm/s | 12,6 | 3,60 | 1,11 | 19,2 |
| 30 cm/s | 18,9 | 5,40 | 1,57 | 27,1 |
| 50 cm/s | 31,5 | 9,00 | 2,02 | 34,9 |
| 80 cm/s | 50,4 | 14,4 | 2,27 | 39,2 |

Como referencia, sin aceleración (1 px por cuenta) serían **17,3 cm de pantalla por cm de ratón**. Es decir: en Windows, con este ratón, los movimientos lentos van a **la mitad** de lo lineal y los rápidos al **doble**, con el cruce hacia 15 cm/s. Si H1 es cierta, esta tabla es el objetivo de la validación.

---

## 4. Pantallas en el Mac

- El ratón solo se usa en el Mac con **dos pantallas**: la del MacBook y una externa. Con solo el portátil se usa el trackpad.
- **Pendiente:** ¿la externa del Mac es el mismo Dell U2417H? Compruébalo con `system_profiler SPDisplaysDataType`.
  - Si **lo es** y está a 1920×1080 sin escalado, entonces 1 punto = 1 píxel, igual que en Windows. **El objetivo es reproducir exactamente la tabla de §3 en píxeles.**
  - Si no lo es, iguala **centímetros físicos**, no píxeles.
- **Pantalla del MacBook (Retina, escalada):** sus puntos son físicamente más pequeños que los del Dell, así que la misma ganancia se sentirá más lenta en el MacBook. Decide con el usuario si:
  1. se mantiene la misma ganancia en puntos (el cursor cruza las dos pantallas sin saltos raros; recomendado para empezar), o
  2. se usa un factor por pantalla para igualar centímetros. LinearMouse ya tiene ajustes por pantalla; reutilízalos.

---

## 5. Arquitectura propuesta

### 5.1 Primero, entender el fork (no escribir código todavía)

1. Clona el repo, compila y ejecuta la versión sin cambios.
2. Localiza:
   - cómo identifica dispositivos (fabricante/modelo) y aplica perfiles por dispositivo y por pantalla;
   - **cómo aplica hoy la velocidad y la aceleración del puntero** y cómo las desactiva (propiedades HID, event tap, o ambas);
   - dónde se guarda el esquema de configuración (`~/.config/linearmouse/linearmouse.json`) y cómo se valida.
3. Resume lo encontrado en `docs/ARCHITECTURE-NOTES.md` antes de proponer cambios.

### 5.2 Dos formas de aplicar la curva (evaluar en este orden)

**A. Nativa (si macOS lo sigue permitiendo).** IOHIDFamily admite curvas de aceleración paramétricas por servicio. Si se pueden fijar desde el espacio de usuario en el macOS actual, ajusta una curva paramétrica que aproxime la de Windows. Ventajas: sin latencia añadida y sin tocar eventos. Riesgos: puede estar restringido o no ser lo bastante flexible para seguir la curva por tramos. **Haz primero una prueba rápida de viabilidad (máximo medio día).**

**B. Reemplazo de eventos (plan de respaldo, el más probable).**
1. Desactiva la aceleración de macOS **solo para el Razer** (LinearMouse ya sabe hacerlo).
2. Obtén las **cuentas crudas y sus marcas de tiempo**. No asumas que el delta de `CGEvent` son cuentas: macOS puede escalarlo según la resolución que supone para el dispositivo. Lee las cuentas con `IOHIDManager` o calibra el factor cuentas→delta.
3. **Velocidad por tiempo, no por evento:** macOS puede agrupar varios paquetes de 1000 Hz en un solo evento. Calcula `v` (cuentas/s) con las marcas de tiempo y conviértela a la magnitud por paquete que vería Windows: `m_equiv = v / 1000`. Así el resultado no depende de cómo agrupe macOS.
4. `ganancia = g(m_equiv)` según §3. Aplícala a los deltas reales del evento, con acumulación de restos subpíxel (H4).
5. Mueve el cursor con el delta nuevo: reescribe la posición del evento, no solo el delta, y respeta los límites de las pantallas y los saltos entre ellas.
6. **Filtro estricto de dispositivo:** solo `VID 0x1532 / PID 0x0099`. Nunca el trackpad ni eventos continuos.

### 5.3 Configuración

Añade al esquema un modo de puntero nuevo, por ejemplo `"acceleration": { "mode": "windows", "xCurve": [...], "yCurve": [...], "sensitivity": 1.0, "screenDPI": 96, "windowsConstant": 120, "assumedPollingHz": 1000 }`, con las curvas por defecto de §2 precargadas. Los parámetros quedan expuestos para poder validar H1–H3 sin recompilar.

---

## 6. Rueda

- Usa lo que ya tiene LinearMouse, **en el perfil del Razer**: desplazamiento **por líneas, 3**, sin aceleración y sin suavizado.
- Comprueba que el trackpad **no** hereda nada (este fue el fallo original con el modo "suavizado").
- El Basilisk V3 tiene modo de giro libre (HyperScroll). En el Mac, usar el modo por pasos.
- Si "por líneas" no da la misma distancia que en Windows en el navegador, prueba "por píxeles". En Chrome para Windows, 3 líneas ≈ 100 px por salto; verifícalo con la página de medición.

---

## 7. Validación (obligatoria; no ajustar a ojo)

### 7.1 Página de medición (`tools/measure/index.html`, autocontenida)

- Registra el cursor durante un gesto (`pointermove` / `pointerrawupdate` donde exista): distancia total en px, duración, velocidad media y pico, y el perfil velocidad-tiempo.
- Opción de *pointer lock* con `unadjustedMovement: true` (Chrome) para leer **cuentas crudas** en un pase aparte, y así estimar la ganancia (px/cuenta).
- Exporta los resultados en JSON/CSV para comparar Windows y Mac.

### 7.2 Protocolo

1. Marca en la alfombrilla un recorrido fijo, por ejemplo 5 cm.
2. Haz ese recorrido a tres velocidades (lenta ~2 cm/s, media ~10–20 cm/s, rápida ~50 cm/s), 5 repeticiones de cada una, **en Windows sobre el Dell**.
3. Repite en el Mac sobre la misma pantalla externa con el modo nuevo.
4. **Criterio de aceptación:** distancia media en pantalla dentro de **±5 %** de Windows en las tres velocidades.
5. Con los datos de Windows, **valida H1**. Si la ganancia medida a 1000 Hz no sigue la tabla de §3, ajusta el modelo (constantes o normalización por tiempo) antes de seguir.

---

## 8. Plan por fases

1. **Lectura del fork** y `ARCHITECTURE-NOTES.md`.
2. **Página de medición** y medidas de referencia en Windows (sirve para validar H1 cuanto antes).
3. **Viabilidad de la vía A** (máximo medio día) → decidir entre A y B.
4. **Implementación del modo "Curva de Windows"** con tests unitarios del cálculo: decodificación de curvas, interpolación, ganancia y acumulación de restos, comparados con la tabla de §3.
5. **Perfil de rueda** del Razer y comprobación de que el trackpad sigue intacto.
6. **Validación en el Mac** con el protocolo de §7. Itera hasta cumplir el ±5 %.
7. (Opcional) Factor por pantalla para el MacBook (§4).

---

## 9. Preguntas abiertas

- ¿La pantalla externa del Mac es el mismo Dell U2417H? ¿A qué resolución y escalado?
- Modelo y resolución en puntos del MacBook (`system_profiler`).
- Confirmar en Synapse que el perfil de la memoria interna tiene 1600 DPI (con Synapse cerrado).
- Versión exacta de macOS y si permite la vía A.
