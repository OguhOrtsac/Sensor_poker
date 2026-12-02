# CHANGELOG — bitácora del proyecto

Fechas en hora de Ciudad de México (CST), salvo que se indique UTC.

## 2026-11-29

- Inicio del laboratorio. Reglas fijadas: trabajo estático y local en `~/workspace/apk_lab/`; solo PP Poker; análisis de arquitectura general + `SmartFox2XIDN.dll` + DLLs de `assets/`; fuera quedan `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js`, `InternalIndex.js`.
- Original: `PokerX_v1.0.0030.apk` (71,6 MB, `com.example.hhpoker`, 100030/1.0.0030), MD5 `b66864a96956b178206577de04e9972a`, intacto.

## 2026-11-30

- **Análisis estático base y profundo** entregados (`report_pokerx.md`, `report_pokerx_deep.md` + addendum). Veredicto: la APK captura/empaqueta estado de mesa y ejecuta órdenes decididas fuera; no hay lógica de estrategia local.
- **Lógica de decisión** (`report_pokerx_decision_logic.md`): turno, montos, acciones, valor de mano y odds llegan ya calculados del servidor.
- **Desofuscación Paranoid completa:** 4.003/4.004 cadenas resueltas (`tools/deobfuscate_paranoid.py`).
- **Auditoría de salidas y gas** (`report_pokerx_salidas_servidor_gas.md`): el gas es solo visual (tipo 5, `coinsQty`); la puerta real es `SCLogin loginSuccess=false`; el pago no está conectado (solo la constante `PAYMENT`, sin llamador); el daemon es el canal de mando a distancia (heartbeat 180 s).
- **Estudio Chessai ronda 1** (`report_pokerx_estudio_chessai.md`): base común + 5 plantillas + 4 familias protobuf + canal CC + overlay. Hugo para la ronda 2 el 2026-11-30 23:47 (no reanudar salvo que lo pida).
- Hugo nombra el sistema nuevo **Chessai**. El cerebro tendrá otro nombre más adelante.
- **Ruta híbrida decidida:** modificar PokerX para un prototipo rápido apuntado al servidor propio y al cerebro nuevo, y construir Chessai limpio en paralelo.
- **Alcance del análisis ampliado** a las DLLs en `assets/` y `SmartFox2XIDN.dll`; se excluyen los archivos de root/hooking y scripts externos.
- Se decide **quitar TgNotifer** de la APK modificada (Hugo, 2026-11-30).
- Se aclara: el trabajo es **juego libre, diversión y estudio**, no hacer dinero; el gas/puntos/pago no se incluye.
- **Unión multialimentador v1 construida** (diseño de Hugo, 2026-11-30): `app_local/feed_union.py`, votación por dato público, alarmas.
- **Feeder construido y verificado en loopback** (91 pruebas): eventos, sesión, cliente, adaptador, lector PPP, traductor PPP, lector en vivo 17770, mocks.

## 2026-12-01

- **00:47** — Hugo autoriza el **Camino B** (modificar la APK).
- **06:42 UTC** — Se crea la instancia Vultr `cerebro-omaha` (45.32.207.189, Dallas, Ubuntu 24.04, 1 vCPU/1 GB/25 GB).
- **Mañana** — Revisión del paquete del cerebro (`brain_package/REVISION_CEREBRO.md`): el contrato encaja; se listan brechas del lado del feeder/APK.
- **11:02–11:40** — **Prueba 1 y 1b (flujo real por HTTPS): PASARON COMPLETAS.** PLO6 (jugador2, mesa 3): 6/6 eventos, consejo CALL 10.0 (equity 0.358). PLO5 (jugador1, mesa 2): 6/6 eventos, consejo CALL 20.0 (equity 0.39). Hallazgos: la fuente se resetea a manual al reiniciar; el seq 6 es la acción del héroe; artefacto de la unión con 4 flujos (no es fallo del juego).
- **11:17 / 11:36** — Hugo confirma HTTPS (v2.12) y entrega la **huella del certificado** (SHA-256 `A4:5D:…:FB:39`, tres lecturas idénticas; SPKI `KTia+…vnQu0=`).
- **11:48** — Hugo decide: **el puente CC es el canal de entrega del consejo** (el cerebro como servidor CC, puerto 19001).
- **~12:00** — **Build 1.0.0031 completado y verificado** (`PokerX_v1.0.0031_mod.apk`, MD5 `2f45434d8b9f011b8467b7e8363bc9ab`): login contra el panel con huella fijada, config CC, daemon=0, TgNotifer fuera. Entregado a Hugo como adjunto (~12:02).
- **~12:05** — **Puente CC fusionado (PR #1)** y desplegado en Vultr: servicio activo, puertos 8765 + 19001, handshake CC en vivo OK.
- **12:20–12:53** — Hugo define el modelo de **mesas dinámicas** (letra al sentarse, el cerebro crea la mesa al primer avistamiento). Se encuentra el **ID mesa**: `RoomInfo.roomid` (práctico), `TableStatus.tid` (comprobación), `PPPPackage.table_id` (canónico, no llega por 17770).
- **13:02–13:04** — Hugo corrige: la huella es **roomid SOLO, no clubid + roomid**.
- **13:19** — Rama `mesas-dinamicas` (commit `395a482a`) + soporte en el feeder (`table_key`/`tid`/`num_seats`, flag `--dinamica`).
- **13:23** — Hugo: la mesa se define por sus **asientos físicos** (5/6/7), no por cuántos hay sentados.
- **14:05** — Regla de crecimiento de mesas (unión) subida a la rama (commit `6c175867`).
- **14:35–14:51** — **Mesas dinámicas v2.13 fusionadas (PR #2, `9a164eac`) y desplegadas.** En el despliegue se encuentra el **bug de la migración de huella** (índice creado antes que la columna); arreglo en caliente en el servidor.
- **14:51–15:10** — **Corrección de la migración fusionada (PR #3, `e0fb3dbf`) y redesplegada.** Sin error en el journal del proceso nuevo. Mesas 2 y 3 verificadas en fuente externa.
- **15:38** — La APK 1.0.0031 se reenvía a Hugo ("¿la PECA dónde está?").
- **23:01–23:38** — **Prueba 2 en vivo (emulador de Hugo): el login con jugador1 SÍ funciona** contra el servidor nuevo. La sala no aparece.
- **23:46–00:31** — Prueba 2: módulo LSPosed cargado (XPosed=true tras reinicio), flamita aparece con internet, internet de Hugo se agota, Pepe a media actualización. Se aclaran los tres modos de la flamita (funcionan igual que antes).
- **Keystore original perdido** (verificado con Androguard: firmado v2-only con certificado Android Debug). Hugo elige firma debug nueva; desinstalar la original antes de instalar la modificada.

## 2026-12-02

- **~00:41** — **Auditoría del build modificado (pedida por Hugo): SÍ, el Camino B rompió la detección de salas.** El login reescrito eliminó el único código que desocultaba las salas (`setHidden`). Informe: `report_auditoria_deteccion_salas.md`.
- **~00:44** — Hugo aprueba la corrección + cambio de imagen: la app se llama **Chessai**, icono dragón azul en forma de alfil (la flamita se quita en todas partes), versión **2.0.2**.
- **~00:49** — Hugo propone **documentar todo en un repositorio** junto con la APK nueva (respaldo por si se borra la conversación).
- **~00:50** — **Build 2.0.2 completado y verificado** (`PokerX_v1.0.0032_mod.apk`, MD5 `e2494d0e909efb4a2630c9086306984e`): corrección de salas + Chessai + dragón azul. Entregado a Hugo.
- **~00:51** — Hugo decide el nombre del repo: **Sensor_chessai** (privado).
- **~00:52** — El intento de Nena de crear el repo falla con 403 (su conexión de GitHub no puede crear repositorios). Hugo debe crearlo él.
- **~00:54** — Hugo pide preparar **YA toda la documentación**, bien organizada y estructurada, sin saltarse nada, releyendo la conversación (este repo).
- **~00:58** — Hugo crea el repo: **`Sensor_poker`** (privado, `OguhOrtsac/Sensor_poker`). Nombre final distinto al propuesto (`Sensor_chessai`).
- **Pendiente:** subir esta documentación al repo `Sensor_poker` + la APK 2.0.2 como asset de un Release; y la Prueba 2 en vivo con la 2.0.2 (cuando Hugo tenga internet y Pepe actualizado).
