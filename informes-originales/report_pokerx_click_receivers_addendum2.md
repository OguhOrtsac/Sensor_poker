# Addendum 2 al reporte de receptores de clic — claves JSON de SunCity y QQPoker, y DWGlobal

Fecha: 2026-11-30 (verificación en `~/workspace/apk_lab/`, solo análisis estático local, sin tocar servidores externos ni cuentas reales).
Método: Androguard 4.1.4 (`tools/venv-androguard`) sobre `unpacked/classes.dex`, lectura directa del bytecode Dalvik de los métodos citados. No había Java en esta VM, así que JADX no se pudo ejecutar aquí; donde el bytecode no basta para resolver un salto, se marca explícitamente como pendiente de JADX/smali en lugar de inventar el resultado.

## 1. SunCity `executeAction` — claves JSON exactas, resuelto

Clase: `com/example/hhpokerx/xp/suncity/WebViewSunCityActivity.executeAction(SCAction)` (88 instrucciones). Si `webView == null`, retorna sin hacer nada.

El JSON que construye y envía es exactamente:

```json
{
  "type": <SCAction.getType().getNumber()>,   // int, número protobuf de ACTION
  "subtype": <SCAction.getSubtype()>,          // int
  "delay": <SCAction.getDelay()>,              // int
  "amount": <(double) SCAction.getAmount()>,   // double, float convertido a double
  "arguments": <JSONObject>                    // parseado de getArguments(); {} si está vacío
}
```

Es el mismo esquema `{type, subtype, delay, amount, arguments}` que ya usan a888, Acr, CoinPoker, DDPoker y PokerBoss, con `amount` como double (no `(int)` ni ×100). Se envía con `WSSunCityServer.sendJsonToLast(json.toString())`; ese método solo envía si hay un cliente WebSocket abierto, si no registra `sendJsonToLast: no open client`. Puerto del servidor: 5026 (constante `const/16 v2, 5026` en el llamador, ya recogida en `output/analysis/dex_callsites.txt`).

### `ButtonExtractor` — resuelto en parte

`ButtonExtractor(String arguments)` (99 instrucciones) parsea `arguments` como `JSONObject`, lee la clave `"button"`, la pasa a minúsculas y la compara con cinco valores:

| `button` (minúsculas) | código interno `v2` |
|---|---|
| `"quaterpot"` (así, con una sola `r`) | 0 |
| `"halfpot"` | 1 |
| `"fullpot"` | 2 |
| `"allin"` | 3 |
| `"move"` | 4 |

Si no coincide ninguno, imprime `Unknown button type: <valor>` por `System.out` y devuelve 0. Si coincide, imprime `Button: <valor>` y `Set Variable: <n>`. En caso de excepción al parsear, imprime el stack trace y devuelve 0.

El resultado de `ButtonExtractor` se vuelve a meter en el JSON con `put("subtype", resultado)`: en el bytecode, la clave es el registro `v3`, que desde la instrucción 26 contiene `"subtype"` y no se reasigna antes del `put`. Es decir, **sobrescribe el `subtype` original** con el código del botón.

**Pendiente (sin resolver, no inventado):** el `ButtonExtractor` solo se ejecuta para ciertos valores de `type`. El bytecode compara el número de `ACTION` con 4 (RAISE), 1 (BET) y 12 (EXIT) — números verificados en el `<clinit>` de `Messages$SCAction$ACTION`: NONE=0, BET=1, CHECK=2, FOLD=3, RAISE=4, CALL=5, OFCPUT=6, INFO=7, INSURANCE=8, BUYIN=9, SITIN=10, SITOUT=11, EXIT=12, HALT=13, ALERT=14, STANDUP=15, EXITNEXT=16, AUTHORIZATION=17, ENTERCLUB=18, SCANTABLES=19, OPENTABLE=20, ROWS_DENIED=21 — pero los destinos de salto Dalvik se cuentan en unidades de código, no en instrucciones, y varias instrucciones ocupan más de una unidad, así que **la combinación exacta (qué tipo lo dispara) y el valor de retorno exacto por botón no se pueden afirmar desde este listado**; hace falta JADX o baksmali con direcciones reales. No se afirma aquí que sea EXIT, BET ni RAISE.

## 2. QQPoker `executeAction` y `cmd()` — resuelto

Clase: `com/example/hhpokerx/xp/qqpoker/WebViewQQPokerActivity`.

### `cmd(kind, args, delay)` — formato exacto del JS enviado

`cmd(String, String, int)` (37 instrucciones) construye y devuelve esta cadena, que luego se evalúa en el WebView:

```
run({kind:'<kind>', <args>, delay: <delay>})
```

Reglas: `args` se inserta tal cual solo si no es nulo ni vacío (precedido de `", "`); `delay: <n>` solo si `delay > 0`; siempre cierra con `})`. Registra `cmd -> <cadena>` en el log `QQPokerWebView`. No hay JSON con claves `type`/`subtype` aquí: el `kind` es el comando y los argumentos van como texto JS dentro de `run({...})`.

### `executeAction(SCAction)` — comportamiento verificado

- Si `webView == null`, registra `executeAction: webView == null, действие <tipo> выброшено` y descarta la acción. Si la acción es nula, retorna.
- **Anti-duplicado:** construye una clave `tipo|subtype|amount|args` y si es igual a la última acción y han pasado menos de 500 ms (`lastActionKey` / `lastActionAt`), registra `executeAction: dup skipped …` y descarta. Si no, guarda clave y hora.
- El `switch` es por ordinal de `ACTION` a través de `$SwitchMap` de `WebViewQQPokerActivity$3` (verificado en su `<clinit>`): 1=USER_DATA, 2=FOLD, 3=PREFOLD, 4=CHECK, 5=CALL, 6=BET, 7=RAISE, 8=BUYIN, 9=INSURANCE, 10=EXIT, 11=RUN_TWICE, 12=RETURN_BALANCE, 13=SITOUT, 14=INFO, 15=OPENTABLE, 16=SCANTABLES. Un tipo desconocido registra `unknown action type: <tipo>`.
- Cada rama llama a `cmd(...)` y pasa el resultado a `WsTrafficLogger.act(webView, js, callback)`, que lo publica en el hilo principal (`Handler` sobre el main looper) para evaluarlo en el WebView. `WsTrafficLogger.setGrabber(boolean)` solo pone `grabberEnabled`.

### Acciones de juego (BET / RAISE / CALL / CHECK / FOLD / PREFOLD)

Verificado en bytecode (ins. 463–519), sin asignar cuál de los dos bloques es BET y cuál RAISE porque ambos comparten la misma forma:

- **BET y RAISE:** si `subtype == 1` → `cmd("allin", "", delay)`; si no → `cmd("betUI", "amount: <amount como float>", delay)`.
- **CALL** → `cmd("call", "", delay)`.
- **CHECK** → `cmd("check", "", delay)`.
- **PREFOLD** → `cmd("prefold", "", delay)`.
- **FOLD:** si `subtype == 2` → `cmd("foldswitch", "", delay)`; si no → `cmd("fold", "", delay)`.

El `delay` que se pasa a `cmd` es el `v0` inicializado a 0 en la entrada del método (el `delay` de `SCAction` se registra en el log, pero el tercer argumento de `cmd` en estas ramas es 0, no el delay de la acción; el retardo real lo aplica `DelayedActions` antes, como ya documenta el reporte base).

### Otros `kind` de `cmd` vistos en `executeAction` (lista literal, sin inventar)

`randomJoin`, `enterTable` (`index: <arguments.Number>`), `matchDetail` y `enterMatchTable` (con `matchId`, `matchMapId`, `tableIndex` leídos de `arguments`), `spnApply`, `records`, `sitout`, `evSkip`, `evBuy`, `runtwice` (`times: …`), `leave`, `spnCancel`, `leaveTable` (`tableId: '…'` leído de `arguments.tableId`), `quitAll`, `insSkip`, `insBuy`, `bring` (`amount: Math.round(amount)`), `bringConfirm`, `mttRebuy`. Además hay ramas OPENTABLE (subtipos con `randomJoin` / `enterTable` / `matchDetail` / `spnApply`) e INFO (sub=1 activa el grabber con `setGrabber(true)`, sub=2 `records`, sub=3/4 con `roundId` vía `longToDecimal`). La tabla completa subtipo → `kind` para OPENTABLE e INFO queda pendiente de JADX; no se reconstruye aquí a partir de saltos.

## 3. `DWGlobal`: `IsConnectionLost` / `IsLoggedIn` / `RoomID` — resuelto: no existen ahí

Re-verificado por grep sobre el decompilado `output/analysis/ilspy/decompiled/Dewa_DWGlobal.cs` (579 líneas): **ninguna** de las tres cadenas aparece. Lo que sí tiene `DWGlobal` es el estado de sesión: `LoginId`, `UserId`, `Password`, `SessionId`, `Cookie`, `LiveLobby`, `CurrencyCode`, `Balance` (vía `CurrencyInfo`), `PlayingGameId`, `MenuGameId`, `LobbyGameId`, `Internet_Available`, entre otros.

El estado de conexión vive en `SmartfoxConnector` (`output/analysis/ilspy/decompiled/SmartfoxConnector_IDN.cs`): `IsConnected` (línea 170, delega en `_connectionInterface.IsConnected()`) e `IsLoggedIn` (línea 218, delega en `_connectionInterface.IsLoggedIn()`). No hay un `RoomID` con ese nombre en `DWGlobal`; la sala/mesa se sigue por `SFSRoom` / `TableId` según el informe profundo (§2.1, §4).

Con esto, de los 7 puntos no confirmados del informe profundo, quedan abiertos solo: el puente DEX ↔ DLL, los hosts reales de producción, y el comportamiento en runtime / tráfico vivo. El punto 3 (`DWGlobal`) y el punto de las claves JSON de SunCity/QQPoker quedan cerrados a nivel estático, con las dos salvedades marcadas arriba (disparador exacto de `ButtonExtractor` y tabla completa OPENTABLE/INFO).

## Estado del laboratorio (verificado hoy, 2026-11-30)

- `python3 -m feeder.test_smoke`: **9/9 OK**. `python3 -m feeder.test_adapter`: **18/18 OK**. Sin regresiones.
- Ningún mock corriendo.
- No se modificó `feeder/` ni `mock/` en este pase; solo se añadió este addendum y los scripts temporales de extracción en `/tmp/extract*.py` (fuera del lab).
