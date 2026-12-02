# Addendum al reporte de receptores de clic — 3 anomalías resueltas

Fecha: 2026-11-30 (verificación en `~/workspace/apk_lab/`, solo análisis estático local, sin tocar servidores externos ni cuentas reales).
Método: Androguard 4.1.4 (`tools/venv-androguard`) sobre `unpacked/classes.dex`, grafo de llamadas (`get_xref_from` = llamadores, `get_xref_to` = llamados), más lectura del bytecode Dalvik. Los archivos `.java` citados son los ya decompilados en `output/analysis/click/jadx/`.

## 1. UiAutomatorHelper — RESUELTO: no es del camino de clics del juego

- Clase: `com/example/hhpokerx/auto/UiAutomatorHelper` (51 métodos: `dumpClickableElements`, `tapAtBounds`, `tapXY`, `doUiDump`, `findDirectInstallTarget`, `findZygiskSwitchWithScroll` — este último nombre es del llamador —, `waitForDirectInstallTarget`, `isDirectInstallSystemOption`, `handleSuperUserDialog` es del llamador).
- Único llamador externo: `com/example/hhpokerx/auto/InstallationManager`, con 96 sitios de llamada. Ningún `*BroadcastReceiver`, ningún `*Main` de juego, ni `CCServerController` / `MyService` lo llama.
- Métodos de `InstallationManager` que lo usan: `runPhase2EnableZygisk`, `runPhase3InstallLsposed`, `enableZygiskViaUi`, `findZygiskSwitchWithScroll`, `handleSuperUserDialog`, `dumpClickableElements`, `finishPhase2AndReboot`, `execLsposedCtl`, lambdas de `installKitsune` y `startGrantWatcher`.
- El helper a su vez llama a `com/example/hhpokerx/utils/ShellHelper` (12 sitios: `input tap` / volcado por shell).
- Veredicto: es el driver de automatización de UI del auto-instalador de LSPosed/Kitsune/Zygisk y del diálogo de superusuario. Pertenece al ámbito de los archivos excluidos del análisis (`lsposed.zip` y afines) y **no** forma parte del camino cerebro → `SCAction` → clic en mesa. No requiere más trabajo para el proyecto del alimentador.

## 2. SunCity y QQPoker `executeAction` — RESUELTO a nivel de grafo de llamadas

Ambas clases están en `classes.dex`. Sus `executeAction(SCAction)` ya no son "cuerpo sin decompilar" a nivel de mecanismo:

- `com/example/hhpokerx/xp/suncity/WebViewSunCityActivity.executeAction(SCAction)`:
  lee `getType` / `getSubtype` / `getAmount` / `getDelay` / `getArguments` y `ACTION.getNumber()`, construye un `JSONObject` y llama a `WSSunCityServer.sendJsonToLast(...)` y a `WebViewSunCityActivity.ButtonExtractor`. Llamado solo por `SunCityBroadcastReceiver.onActionReceived`.
  → Familia: **JSON por WebSocket local** (servidor `WSSunCityServer`, puerto 5026 en localhost según el addendum) + extracción de botones. Sin `simulateTap`, sin coordenadas.
- `com/example/hhpokerx/xp/qqpoker/WebViewQQPokerActivity.executeAction(SCAction)`:
  lee los mismos campos de `SCAction` (`ACTION.name` / `ordinal`, `Math.round` del monto), construye un `JSONObject` y llama a `WebViewQQPokerActivity.cmd(...)`, `WsTrafficLogger.act(...)` y `WsTrafficLogger.setGrabber(...)`, con un lambda que reporta el resultado por `onReceiveValue`. Llamado por `QQPokerBroadcastReceiver.onActionReceived` y por `WebViewQQPokerActivity$2.onReceive`.
  → Familia: **comando JSON/JS por `cmd()`** con registro de tráfico. Sin `simulateTap`, sin coordenadas.
- Pendiente menor: las claves JSON exactas y el cuerpo de `cmd()` / `ButtonExtractor` siguen sin decompilarse (haría falta JADX por clase puntual). No cambia la clasificación de familia.

## 3. IdnPoker, condición "invertida" — RESUELTO: artefacto de JADX, no bug del APK

- El decompilado mostraba `if (this.main.wss == null && this.main.wss.clientConn != null)` en el caso `check`, y en los demás casos un `if (this.main.wss == null) {}` vacío seguido de un `warn` incondicional de "drop action".
- El bytecode real de `IdnPokerBroadcastReceiver.onActionReceived` (111 instrucciones, un solo sitio de envío) dice otra cosa:
  - ins 92–94: carga `main.wss`; `if-eqz v5, +018h` — si `wss == null`, salta por encima del envío (al `warn`).
  - ins 95–98: carga `wss.clientConn`; `if-eqz v5, +010h` — si `clientConn == null`, salta por encima del envío.
  - ins 99–104: `clientConn.send(JSONObject.toString())`; ins 105 `goto` salta el `warn`.
- Es decir, la guarda real es `wss != null && clientConn != null → send; else warn`. JADX invirtió el primer chequeo al reconstruir el flujo y duplicó el bloque compartido de envío por cada caso del `switch`. La ruta de envío de IdnPoker está intacta en bytecode.
- Corrección al reporte de clics: quitar "condición invertida en IdnPoker" de la lista de anomalías del APK y anotarla como artefacto de decompilación.

## Estado del laboratorio (verificado hoy)

- `python3 -m feeder.test_smoke`: **9/9 OK**. `python3 -m feeder.test_adapter`: **18/18 OK**. Sin regresiones.
- Ningún mock corriendo (`mock_sfs.py`, `mock_lobby_ws.py`, `brain_receiver.py` detenidos).
- Sigue abierto (sin cambio): puente DEX ↔ DLL, hosts reales de producción, `IsConnectionLost` / `IsLoggedIn` / `RoomID` en `DWGlobal`, y las claves JSON exactas de los dos `executeAction` de arriba.
