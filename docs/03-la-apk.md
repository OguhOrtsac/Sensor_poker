# 03 — La APK: PokerX / Chessai

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

**PokerX** es la APK que Hugo recibió de su amigo colaborador (hecha en colaboración con él) y que se analiza en este laboratorio. **Chessai** es el nombre del sistema nuevo que Hugo y Nena están construyendo; la APK modificada (el sensor) se llama **Chessai** desde la versión 2.0.2, para no confundirla con la original.

- Original: `PokerX_v1.0.0030.apk` — 71,6 MB, paquete `com.example.hhpoker`, versionCode 100030 / 1.0.0030, 16 DEX, ~49.325 clases.
- Modificada: **Chessai 2.0.2** — paquete `com.example.hhpoker` (sin tocar), versionCode 100032 / 2.0.2. Ver `builds/README.md`.

## Cómo funciona

### Arquitectura general (verificada en estático)

La APK es **una base común + plantillas por sala + un canal de control (CC) + un overlay**. No es una app de póker: es un **módulo auxiliar/observador** que vive encima del juego.

- **Base común (`AppLoader`):** al arrancar abre el canal local `127.0.0.1:17770`, instala loggers por canal y un manejador global de excepciones, carga `libmemtrack.so` según la ABI y registra el receptor de órdenes (`CCBroadcastReceiver`).
- **Canal de salida único:** todo el tráfico de mesa termina en `Session.sendTraffic(JSON)` → `NetClientLocal` 127.0.0.1:17770 → proceso Chessai → CC/cerebro. Cada línea lleva `PacketId`, `PacketDirection`, `PacketData`, `Pid`, `Location`, `Date` (más `Uuid`/`aid` en Cocos).
- **Sala PPP (`PPPMain`):** proxy MITM protobuf (escucha en 4000; `startProxy` devuelve 3999 — discrepancia sin resolver, ver `docs/10-pendientes-e-ideas.md`), servidor WS local 16633 (`WSPppServer`), `PPPGameConnector` 18999 (solo registro). El proxy reescribe el servidor del juego a `127.0.0.1:4000`, registra cada paquete (`PPPPackage.toLogString()`) y lo reenvía por `sendTraffic` a 17770.
- **40 clases `xp/* *Main`** (una por sala/plataforma): 5 plantillas de transporte — MITM protobuf PPP, WS local 16633, Cocos 6665/6666, Netty 18999, CDP/Chrome DevTools 7337–7339. Para el prototipo solo importa la plantilla PPP.
- **El módulo Xposed/LSPosed:** la APK misma **es** el módulo — `assets/xposed_init` = `com.example.hhpokerx.xp.mod`, manifiesto `xposedmodule=true`, descripción "Poker game helper". La detección de salas vive en el módulo dentro del proceso del juego, no en la UI de la app. Al reinstalar la APK con firma nueva hay que **reinstalar/reactivar el módulo en LSPosed Manager y reiniciar** el emulador para que cargue el módulo nuevo.
- **Servicio (`MyService`):** arranca con la `Application` (no depende de la pantalla de login). Levanta el servidor local Netty en 17770, lee la pref `config` y, si es válida, crea el `CCServerController`. Lee también `daemon`, `cc_transfer_method` y `use_proxy`.
- **Daemon:** heartbeat POST cada 180 s al servidor de control. El servidor puede responderle con comandos: ejecutar shell como root, cambiar el GPS, instalar un APK, reemplazar las credenciales CC o pedir logs. Por eso el prototipo lo deja en `daemon=0` (NONE, inerte). **Nunca `daemon=2`**: `getUrlById(2)` devuelve `null` y `MyService` no termina de arrancar (NPE capturada).

### Qué hace y qué NO hace (veredicto estático)

**Hace:** captura y empaqueta el estado de la mesa (jugadores, asientos, stacks, cartas, acciones, board), lo manda fuera por 17770, muestra el consejo en el overlay y **ejecuta órdenes ya decididas** (vía `SCAction` → `CCBroadcastReceiver` → `PPPBroadcastReceiver` → `ActionREQ` protobuf por el proxy MITM).

**NO hace:** no hay lógica de estrategia de póker local en los tipos revisados. El turno, los montos, las acciones disponibles, el valor de la mano y las odds **llegan ya calculados del servidor**. La APK no decide nada.

### Las DLLs .NET (assets/)

| DLL | Qué es |
|---|---|
| `SmartFox2XIDN.dll` | Cliente SmartFoxServer 2X (variante IDN/Dewa) |
| `Assembly-CSharpGG.dll` | Cliente Malibu / GGPoker |
| `Assembly-CSharpIDN.dll` | Envoltura SmartFox 1X/2X |
| `Assembly-CSharpQQ.dll` | Go-Stop |
| `CodeLib.dll` (+ `.pdb`) | Lógica compartida Dewa (cliente IDN) |

Las DLLs hablan con sus servidores por el puente local 8852 (`AnyHelper`, framing 4 bytes BE + UTF-8). Para el prototipo PPP no se usan; quedan documentadas en `informes-originales/report_pokerx_dex_dll_bridge.md` y `report_pokerx_decision_logic.md`.

### La flamita (ahora el dragón) y sus tres modos

El overlay muestra un icono flotante (antes una flamita, desde la 2.0.2 un **dragón azul en forma de alfil**) con un selector de modo. Los tres modos funcionan igual en la APK modificada que en la original (no se tocó nada de eso):

| Modo | Qué pasa |
|---|---|
| **Manual** | El overlay solo muestra el consejo; el usuario hace el clic. |
| **Semiautomático** | La APK hace los clics ella misma (es el modo que usa el prototipo). |
| **Automático** | En la práctica igual que el semiautomático (Hugo nunca lo usó). |

Mecanismo verificado: el selector escribe las prefs `actions_enabled` (y `control_actions_enabled`); `CCBroadcastReceiver.isActsEnabled()` la lee y `PPPBroadcastReceiver` la consulta antes de ejecutar. El cerebro manda la misma `SCAction` en los tres modos; lo que cambia es si la APK hace el clic o solo muestra el consejo.

Matiz verificado: el `workMode=2` que manda el puente CC en `SCLogin` **no** fuerza el modo — nadie en el código conecta `workMode` con `isSemiAutomatic`, y PPP no consulta ese campo. Manda la flamita/dragón. El login deja `actions_enabled=true` (ejecutando) por defecto.

El overlay exige el permiso `SYSTEM_ALERT_WINDOW`: `LoginActivity` revisa `Settings.canDrawOverlays()` y si falta abre la pantalla del permiso y cierra. Con una instalación nueva el permiso se resetea y hay que volver a darlo (Ajustes → Apps → Chessai → mostrar sobre otras apps). Además la app necesita conexión para mostrar el overlay (probablemente validación de sesión/CC).

### El ejecutor (cómo se ejecuta una orden)

Una orden ya decidida entra como `SCAction` y se ejecuta por `CCBroadcastReceiver` → `PPPBroadcastReceiver` → `ActionREQ` protobuf por el proxy MITM. Campos de `SCAction`: `type` (enum ACTION: BET=1, CHECK=2, FOLD=3, RAISE=4, CALL=5, …), `subtype` (0 normal, 1 all-in), `delay` (ms), `amount` (fichas), `arguments`, `message` (se muestra en el overlay). La decisión del cerebro se mapea directo (`decision.action` + `decision.amount`). Detalle en `docs/05-puente-cc.md`.

Hallazgo de la ejecución: en el ejecutor PPP verificado línea a línea, RAISE/BET → `ActionREQ` con `chips = amount`; CHECK/FOLD → `chips = amount`; **CALL → `chips = 0` siempre**. El valor de fichas de un CALL en PPP sigue pendiente de verificación en vivo (ver `docs/10-pendientes-e-ideas.md`).

### Gas, pago y Telegram (qué se dejó y qué se quitó)

- **Gas:** `SCFuelBalance` (tipo 5, `coinsQty`) es **solo visual** en el APK: si el saldo ≤ 25.000 se añade el rótulo ` LB` en el overlay. No hay descuento, contador ni puerta por saldo. El cobro y el descuento viven en el servidor, no en el APK. La puerta real de cuenta es `SCLogin loginSuccess=false` (desconecta el CC).
- **Pago:** no conectado. Solo existe la constante `PAYMENT` (`https://services.adv.sp.aishells.com/api/payment/create-url`), sin ningún llamador. Se deja dormida, tal como pidió Hugo.
- **Telegram (`TgNotifer`):** la llamada se eliminó en el build 1.0.0031 (decisión de Hugo 2026-11-30). La auditoría de 2026-12-02 verificó que es inocua: solo formateaba `"Not bot move human play detected: pid = %s, server %s"` y lo mandaba por Telegram; no arranca servicios ni registra nada.
- **Login falso del ViewModel:** pulsar Enter en la contraseña llama a `LoginViewModel.login`, que siempre devuelve éxito como usuario `"NaN"` **sin tocar la red**. No es una vía de entrada real (sin `config`, no hay CC).

## Dónde está

- Original: `~/workspace/apk_lab/apk_raw/PokerX_v1.0.0030.apk` (MD5 `b66864a96956b178206577de04e9972a`).
- Modificada: `~/workspace/apk_lab/mod/PokerX_v1.0.0032_mod.apk` (Chessai 2.0.2).
- Árbol decodificado: `~/workspace/apk_lab/mod/decoded/`; parches en `~/workspace/apk_lab/mod/patches/`.
- Informes: `informes-originales/report_pokerx.md`, `report_pokerx_deep.md`, `report_pokerx_decision_logic.md`, `report_pokerx_estudio_chessai.md`, `report_pokerx_salidas_servidor_gas.md`, `report_pokerx_dex_dll_bridge.md`, `report_pokerx_click_receivers.md` (+ addendums), `report_pokerx_ppp_focus.md`, `report_pokerx_deobfuscate.md`, `report_pokerx_modificacion_inventario.md`.

## Estado

- Análisis estático: completo y verificado. No se reanuda el estudio Chessai (ronda 2) salvo que Hugo lo pida (lo paró el 2026-11-30).
- APK modificada Chessai 2.0.2: construida y verificada en estático. Pendiente la Prueba 2 en vivo.

## Qué falta

- Prueba 2 en vivo (ver `docs/08-pruebas-en-vivo.md`).
- Verificación en vivo del valor de chips de un CALL en PPP, del framing de 17770 y del puerto del proxy (4000 o 3999).
