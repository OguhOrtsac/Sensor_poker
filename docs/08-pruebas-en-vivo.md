# 08 — Pruebas en vivo

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

El registro de las pruebas reales contra el servidor y en el emulador de Hugo: qué se probó, qué pasó, qué se aprendió y qué falta. Hay dos familias: las pruebas de flujo real por HTTPS (sin APK modificada) y la Prueba 2 (con la APK modificada en el emulador).

Regla de las pruebas con el panel (Hugo, 2026-12-01): **después de entrar al panel, siempre cerrar sesión**, para liberar la letra asignada. Todas las corridas la cumplieron (cada logout devolvió `{"ok": true}`).

## Prueba 1 y 1b — flujo real por HTTPS (2026-12-01 ~11:02–11:40 CST)

**Qué es:** mandar una mano completa de 6 eventos al cerebro por HTTPS y recibir el consejo, sin APK modificada. Hugo aprobó correr las dos pruebas ("Sí, corre las dos pruebas").

**Cómo:** scripts `~/workspace/apk_lab/prueba1_flujo_real.py` (mesa 2, PLO5, jugador1, bb 20, stacks 2000, cartas del héroe As Ah Kd Qc Js) y `~/workspace/apk_lab/prueba1b_flujo_real_plo6.py` (mesa 3, PLO6, jugador2, bb 10, stacks 1000, mismas cartas). Ambos contra `https://45.32.207.189:8765` con contexto SSL sin verificar (la VM no puede verificar la huella por el proxy del sandbox).

**Resultados:**

| Prueba | Resultado |
|---|---|
| **1b (mesa 3, PLO6, jugador2)** | ✅ **PASÓ COMPLETA.** Login 200, letra A (BASE), 6/6 eventos aplicados, consejo en la respuesta: equity 0.358, decisión **CALL 10.0**, state 200, logout ok. |
| **1 (mesa 2, PLO5, jugador1)** | ✅ **PASÓ COMPLETA por HTTPS ~11:40 CST** (tras el reinicio de la v2.12 y reactivar la fuente a externa). Login, letra A (BASE), 6/6 eventos aplicados, consejo: equity 0.39, decisión **CALL 20.0**, state 200, logout ok. Una corrida parcial previa había verificado el consejo por `GET /api/feed/advice`: equity 0.405, CALL 20.0, posición BTN. |

**Hallazgos (qué se aprendió):**

1. **La fuente se resetea a manual al reiniciar el servicio.** La primera corrida falló con 409 `FUENTE_NO_ACTIVA`. Se reactivó con `POST /api/feed/source {table, mode: "externa"}` (200) para las mesas 2 y 3. Matiz: en el reinicio del 2026-12-01 ~15:10 las mesas **no** habían caído a manual; hay que comprobarlo tras cada reinicio, no asumirlo.
2. **Bug del guion (corregido):** el seq 6 tiene que ser la acción del **héroe** (asiento 1), no el call del asiento 2 (409 `FUERA_DE_TURNO`). El consejo llega en la respuesta del seq 5 (`hero_cards`).
3. **Artefacto de la unión (no es un fallo del juego):** las sesiones de prueba repetidas dejaron 4 flujos en la mesa 2; con 3+ flujos un evento público necesita 2 votos, así que `hand_start` quedó "pending" y `hero_cards` falló con `SIN_MANO`. En juego real cada pantalla tiene **una** sesión. Las dos manos de prueba se cerraron limpias con `hand_end` seq 6 (`applied=True`).

**Dónde está el registro:** `informes-originales/plan_prueba_flujo_real_tarde_2026-12-01.md`.

## Prueba 2 — APK modificada en el emulador de Hugo (2026-12-01 23:01 → 2026-12-02 00:31 CST, en curso)

**Qué es:** instalar la APK modificada en el emulador nuevo de Hugo y probar el flujo completo: login contra el servidor propio, detección de la sala, overlay, y (cuando todo funcione) una mano entera con el consejo ejecutándose por el puente CC.

**Qué se verificó (en vivo):**

| Hora (CST) | Qué pasó |
|---|---|
| 23:01 | Hugo anuncia que descarga/instala la 1.0.0031 en su emulador y avisa cómo le va. |
| 23:38 | **El login con jugador1 SÍ funciona** contra el servidor nuevo (HTTPS con huella fijada). El gas se ve normal (libre, como se acordó). |
| 23:38–23:51 | **La sala no aparece.** La APK original detectaba las salas (p. ej. Pepe) y dejaba entrar con start; la modificada no muestra el logo/lista. |
| 23:46 | LSPosed Manager muestra la versión **1.0.0031** → es la APK nueva (la vieja era 1.0.0030). Hugo reinicia el emulador para que cargue el módulo nuevo. |
| 23:48 | Device Info: Root Access true, **XPosed: true** (antes del reinicio no lo mostraba; el reinicio lo arregló — el módulo cargó), Serial `258634aeb3e3871d`, "PokerX Version 1.0.0030" (texto fijo en el código, quirk conocido), "APK Version 1.3.7" (otra versión interna), Socksdroid status: NaN (normal antes de arrancar una sala). La sala **sigue sin aparecer**. |
| 23:51 | El juego de Pepe **sí está instalado**, pero al abrirlo no está actualizado y no quiere actualizarse. |
| 23:55 | **Causa raíz provisional: el internet de Hugo.** Nada descarga (ni la actualización del juego ni otra página en otro emulador). Plan: probar en el otro emulador donde Pepe ya estaba actualizado. |
| 23:58 | **Falta la "flamita"** (icono flotante del overlay). Verificado en código: el overlay exige `SYSTEM_ALERT_WINDOW`; con instalación nueva el permiso se resetea (Ajustes → Apps → PokerX → mostrar sobre otras apps). |
| 00:00 | **La flamita YA apareció:** Hugo le pasó datos de su celular al emulador — era el internet (la app necesita conexión para mostrar el overlay). |
| 00:01 | Pepe se está actualizando con datos, pero la sala **sigue sin marcarse** aunque el juego está instalado. Verificado en código: la sala PPP busca el paquete `com.lein.pppoker.android`; si no está, la fila solo se pone gris (#545454), no desaparece. Pendiente: saber si Hugo ve la fila PPP en gris o no ve ninguna fila. |
| 00:03–00:05 | Hugo duda de que la APK nueva esté instalada porque la pantalla dice 1.0.0030. **Prueba decisiva:** el login con jugador1 contra **su** servidor funcionó — la APK vieja no conoce ese servidor — así que la instalada **es** la nueva; el 1.0.0030 es texto fijo en el código. LSPosed lee la versión del manifiesto, así que 0031 ahí = APK modificada instalada. |
| 00:29 | Sigue sin detectar la sala; Hugo pregunta si rompimos algo. Posición de Nena entonces: los parches solo tocaban login/prefs/pin/TgNotifer; el bloqueo más probable era el internet (lento, datos del celular agotados, Pepe a media actualización). Plan: recuperar internet, terminar la actualización de Pepe, abrir Pepe y luego PokerX. |
| 00:31 | Hugo pregunta por los tres modos de la flamita. Verificado en código y respondido: funcionan igual que antes (ver `docs/03-la-apk.md`). |
| 00:41 | **Auditoría (pedida por Hugo): SÍ, el Camino B rompió la detección de salas.** Ver `docs/09-errores-y-correcciones.md` (error #3). |
| 00:44–00:50 | Hugo aprueba la corrección + cambio de imagen (Chessai, dragón azul, versión 2.0.2). Build 2.0.2 completado y verificado. |
| 00:52 | Hugo decide el nombre del repo (`Sensor_chessai`, privado). El intento de Nena de crearlo falla con 403 (su conexión de GitHub no puede crear repos); Hugo debe crearlo él. A las ~00:58 Hugo lo crea con el nombre final **`Sensor_poker`** (`OguhOrtsac/Sensor_poker`, privado). |
| 00:54 | Hugo pide preparar **toda** la documentación (este repo) mientras él instala la APK. |

**Estado actual de la Prueba 2:** bloqueada por el internet de Hugo (sin datos hasta mañana, 2026-12-02) y por Pepe a media actualización. La APK 2.0.2 (con la corrección de salas) está entregada y verificada en estático, pendiente de instalar y probar.

**Qué falta en la Prueba 2 (cuando Hugo tenga internet):**

1. Desinstalar la 1.0.0031, instalar la 2.0.2, reactivar el módulo en LSPosed + reiniciar.
2. Login con jugador1 y verificar que **aparece la sala PPP** (¿activa o en gris?) con Pepe corriendo y actualizado.
3. Verificar que el dragón sale en el overlay y que los tres modos se comportan (manual = solo muestra el consejo; semi = la APK hace los clics).
4. Jugar una mano completa de punta a punta: lectura real de la mesa + consejo del cerebro + `SCAction` ejecutándose en el juego por el puente CC.
5. Verificar en vivo: el valor de fichas de un CALL en PPP, `roomid == tid == table_id` y que `seatNum` es el nº de asientos físicos.

## Dónde están los scripts de prueba

- `~/workspace/apk_lab/prueba1_flujo_real.py` y `~/workspace/apk_lab/prueba1b_flujo_real_plo6.py` (flujo real por HTTPS; usan contexto SSL sin verificar y la contraseña de prueba por variable de entorno `JUGADOR_PASSWORD` — nunca escrita en el repo).
- `~/workspace/apk_lab/mock/` (doble local del cerebro y mocks de flujos).
