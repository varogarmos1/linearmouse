# Página de medición (SPEC §7)

`index.html` es autocontenida: sin dependencias ni red. Ábrela con doble clic en **Chrome** (Windows y Mac). Chrome es necesario para el modo crudo (`unadjustedMovement`) y para `getCoalescedEvents`.

## Ajuste respecto a SPEC §7.2: 5 cm es demasiado en modo libre

Con las ganancias de la tabla de §3, **1 cm de ratón recorre entre 9,8 y 34,9 cm de pantalla**. El Dell mide ~52,7 cm de ancho, así que un recorrido de 5 cm a velocidad media o rápida (95–175 cm de pantalla) se sale de la pantalla y el cursor se recorta en el borde. Por eso hay tres modos:

| Modo | Qué mide | Distancia recomendada | Para qué |
|---|---|---|---|
| **Cursor libre** | `screenX/Y` reales | **≈1 cm** (empezar cerca del borde izquierdo y mover a la derecha) | Lo que ve el usuario; comprobación cruzada |
| **Bloqueo, ajustado** | `movementX/Y` tras la aceleración del SO, sin bordes | **5 cm** | Medida principal de distancia en pantalla, sin recorte |
| **Bloqueo, crudo** | `unadjustedMovement`: cuentas del ratón | **5 cm** | Comprobar DPI (cuentas/cm) y predecir con el modelo por paquetes (H1) |

Hipótesis de la página que hay que confirmar con datos reales: que «Bloqueo, ajustado» devuelve el mismo desplazamiento que «Cursor libre» en distancias cortas. Si no coinciden, manda «Cursor libre».

## Protocolo

1. Marca en la alfombrilla el recorrido (1 cm y 5 cm).
2. Pestaña **Movimiento**. Etiqueta: `windows-dell` (o `mac-dell`). DPI 1600, sondeo 1000.
3. Elige modo y velocidad (teclas `1` `2` `3`), pulsa **Armar** (`A`).
4. Mantén el botón izquierdo al inicio de la marca, recórrela y suelta. 5 repeticiones por velocidad.
   - Los avisos `banda` indican velocidad fuera del rango pedido (lenta 1–3, media 10–20, rápida 40–60 cm/s): repite ese gesto (`Z` borra el último).
   - `recorte`: el cursor tocó el borde; el gesto no cuenta en el resumen.
   - `dpi`: las cuentas/cm del modo crudo se desvían >10 % de lo que da el DPI configurado; la marca de la alfombrilla o el DPI real no son los esperados.
5. Orden sugerido en Windows: **crudo → ajustado → libre**, las tres velocidades en cada uno.
6. **Rueda** (pestaña Rueda): ráfagas de unos 5 pasos con el modo por pasos; espera medio segundo entre ráfagas.
7. **Resumen y exportación** → *JSON completo* (contiene muestras y análisis). Trae el fichero al Mac.

## Qué calcula

- Por gesto: distancia total (px), duración, velocidad media y pico (ventana de 30 ms), perfil velocidad-tiempo (bins de 10 ms), velocidad de ratón (cm/s, a partir de la distancia marcada) y **cm de pantalla por cm de ratón**.
- Modo crudo: cuentas/cm frente a lo esperado por el DPI (1600 DPI ≈ 630 cuentas/cm).
- Dos columnas «modelo» con la curva de §2: por **velocidad media** del gesto y, en modo crudo, **por paquetes** de `Paquete (ms)` (H1). Los parámetros (DPI de pantalla, constante 120, multiplicador, magnitud H3, tamaño de paquete) se cambian en la página y recalculan sin repetir gestos.
- Pestaña **Verificación del modelo**: recalcula la tabla de §3 (coincide con ella) y comprueba la decodificación 16.16 de las curvas del registro.

## Limitaciones conocidas

- Con DPR ≠ 1 (pantallas escaladas) las unidades de `movementX` y `screenX` son CSS px; los gestos guardan `dpr`. Para la comparación con el Dell (100 %) no afecta.
- El recorte en modo libre se detecta solo con el borde de `screen`; en montajes multipantalla puede no avisar.
- La página ve los eventos que entrega el navegador, no los paquetes HID. A 1000 Hz Chrome puede agrupar muestras; por eso H1 se contrasta con «Paquete (ms)» y con el modo crudo, y no se da por probada.

## Prueba del núcleo de cálculo

El bloque entre `// BEGIN-CORE` y `// END-CORE` es puro (sin DOM). Se extrajo y se probó con node contra la tabla de §3: ganancias y cm/cm coinciden (±0,04 px/cuenta, ±0,5 cm/cm), la decodificación de curvas coincide con §2 y un gesto sintético de 5 cm a 10 cm/s da 630 cuentas/cm.
