# PokerX — Receptores de clic: cómo se ejecutan las acciones

**Fecha:** 2026-11-30
**APK:** `PokerX_v1.0.0030.apk` (`com.example.hhpoker`, versionCode `100030`)
**Método:** análisis estático local en `~/workspace/apk_lab/`, sin tocar servidores externos ni cuentas reales, sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`.
**Alcance:** los 37 `*BroadcastReceiver` de los 16 DEX y las clases de ayuda de entrada. Quedan fuera, como se pidió, `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron.
**Decompilados:** `~/workspace/apk_lab/output/analysis/click/jadx/` (39 archivos `.java`: 37 receptores + `Input.java`, `UiAutomatorHelper.java`, `Session.java`, `DelayedActions.java`). Base reutilizada: `~/workspace/apk_lab/output/report_pokerx_decision_logic.md` y `~/workspace/apk_lab/output/analysis/decision/jadx/` (`CCBroadcastReceiver.java`, `a888BroadcastReceiver.java`, `HHMain.java`, `PPPMain.java`, `ModGameManager.java`, `MyService.java`).

## 1. La cadena común: del `SCAction` al clic

Todos los receptores heredan de `com.example.hhpokerx.xp.CCBroadcastReceiver` y comparten la misma firma:

```java
public void onActionReceived(Context context, Intent intent, CCPackage cCPackage, Messages.SCAction sCAction) throws Exception
```

El flujo antes de llegar a cada receptor está en la base (`decision/jadx/CCBroadcastReceiver.java`, `onMessage`, paquete `type == 4`):

1. **La instrucción se muestra en el overlay antes de ejecutarse.** Si es una acción de juego (`isPlayAction`: `CALL`, `FOLD`, `BET`, `RAISE`, `OFCPUT`, `CHECK`), la base llama a `showMessageAct(this.mApp, sCAction.getMessage(), 0)` → `Session.showMessageAct` → overlay. Si no es acción de juego y tiene mensaje, `showMessage`. Es decir, el usuario ve la orden en pantalla antes de que se ejecute — el comportamiento de overlay que ya se conocía.
2. **Interruptor de ejecución.** Si `!isActsEnabled()` y es acción de juego, no se ejecuta: log `"Bot moves disabled …"` y mensaje en overlay `"Bot moves disabled: …"`.
3. **Retardo.** En caso contrario se programa con `delayedActions.addAction(new DelayedActions.ActionItem(delay, runnable, isPlayAction))`, donde `delay = sCAction.getDelay()`. `DelayedActions` es una `DelayQueue` con un hilo trabajador: `ActionItem` expira en `System.currentTimeMillis() + delay` (milisegundos). Si la acción es de juego, `addAction` primero ejecuta `clearPlayActions()`: **solo sobrevive la última acción de juego programada**; las anteriores en cola se descartan. Si el retardo ya venció, se ejecuta de inmediato.
4. **Ejecución y confirmación.** El hilo ejecuta `onActionReceived(...)` y después muestra `"Applied action: " + sCAction.getMessage()` en el overlay.

Cada receptor empieza con `super.onActionReceived(...)` (la base solo registra el log `"onActionReceived …"` / `"Executing action …"`), y a partir de ahí cada plataforma ejecuta a su manera. **Ningún receptor evalúa la mesa antes de actuar**: la acción llega ya decidida (`type`, `amount`, `subtype`, `delay`, `arguments`, `message`); el receptor solo la traduce al mecanismo de su plataforma y la dispara.

## 2. Tabla por receptor

Estado: **V** = decompilado y verificado (cuerpo leído completo); **V\*** = decompilado, cuerpo leído, pero parte del contenido es opaco (cadenas en `Deobfuscator.getString(long)` o delegación a una clase no decompilada); **D** = decompilado con advertencia de JADX (ver §6).

| # | Receptor (paquete) | Plataforma / `*Main` | Mecanismo de clic | Coordenadas | Retardo | Canal de salida | Estado |
|---|---|---|---|---|---|---|---|
| 1 | `xp.a888.a888BroadcastReceiver` | 888 / `a888Main` | `simulateTap` (MotionEvent) solo para EXIT; resto reenvío JSON | EXIT: 3 taps aleatorios (ver §4.1) | EXIT: 1500–1800 ms entre taps; UP a 35–61 ms | `main.wss.clientConn.send(JSON)` | V |
| 2 | `xp.master.HHBroadcastReceiver` | PokerMaster / `ModGameManager` | Inyección TCP al juego: `ModGameManager.game_action(JSON)` → `CSGameAction` | — (sin coordenadas) | Solo `delay` base | TCP del juego (`game_action`) | V |
| 3 | `xp.ppp.PPPBroadcastReceiver` | PPPoker / `PPPMain` | Protobuf `shell.ppp.ActionREQ` (`actionType` + `chips`) | — | Solo `delay` base | `PPPMain.proxy.sendPkgToServer(PPPPackage)` | V\* (nombres de paquete por `Deobfuscator`) |
| 4 | `xp.qqpoker2.QQBroadcastReceiver` | QQ / `QQMain` | JS en WebView (`window.initTableId.*`) + `simulateTap`/`simulateScroll` (solo HHgrabber) | HHgrabber fijas: (472, `i*72+364`), cierre (33, 81); scrolls (392,750)→(392,150) y (350,330)→(350,730); `clickSec` aleatorio (610–730, 1310–1340) | `clickSec`: 1500–1800 ms; scroll: inicio 50–100 ms, total 400–600 ms; UP a 20–41 ms | `main.runJS(...)` / toques directos | V |
| 5 | `xp.a23poker.A23BroadcastReceiver` | A23 / `A23PokerMain` | JS DOM en WebView (`cvws.eval`, `.click()` sobre selectores) | — (selectores DOM, no coordenadas) | EXIT: `Thread.sleep(1000)` ×2; BET/RAISE: sondeo cada 100 ms + `setTimeout(…, 1000)` | `a23.cvws.eval(JS)` | V |
| 6 | `xp.adda52.Adda52BroadcastReceiver` | Adda52 / `Adda52Main` | JS DOM, misma plantilla que A23 | — | Igual que A23 | `adda52.cvws.eval(JS)` | V |
| 7 | `xp.callingstation.CallingstationBroadcastReceiver` | Calling Station / `CallingstationMain` | JS DOM, misma plantilla que A23, con EXIT distinto (`#exit` + `app-msg-dialog`) | — | Igual que A23 | `poker.cvws.eval(JS)` | V |
| 8 | `xp.acr.AcrBroadcastReceiver` | ACR / `AcrMain` | Reenvío JSON genérico | — | `delay` va dentro del JSON | `main.wss.clientConn.send(JSON)` | V |
| 9 | `xp.coinpoker.CoinPokerBroadcastReceiver` | CoinPoker / `CoinPokerMain` | Reenvío JSON genérico | — | `delay` en JSON | `main.wss.clientConn.send(JSON)` | V |
| 10 | `xp.ddpoker.DDPokerBroadcastReceiver` | DDPoker / `DDPokerMain` | Reenvío JSON genérico | — | Sin `delay` en JSON | `main.wss.clientConn.send(JSON)` | V |
| 11 | `xp.pokerboss.PokerBossBroadcastReceiver` | PokerBoss / `PokerBossMain` | Reenvío JSON genérico | — | `delay` en JSON | `main.wss.clientConn.send(JSON)` | V |
| 12 | `xp.swc.SwCBroadcastReceiver` | SwC / `SwCMain` | Reenvío JSON genérico (`amount` ×100, `arguments` como JSONArray u JSONObject) | — | `delay` en JSON | `main.wss.clientConn.send(JSON)` | V |
| 13 | `xp.clubgg.ClubGGBroadcastReceiver` | ClubGG / `ClubGGMain` | Reenvío JSON con `action` en texto (`BET`, `CHECK`, `CALL`, `RAISE`, `FOLD`, `EXIT`, `BUYIN`, `REBUY`, `CALL_ALLIN`, `RAISE_ALLIN`, `RUN_TWICE`, `SITIN`, `OPENTABLE`, `…OnClick…`) | — | Solo `delay` base | `main.wss.clientConn.send(JSON)` | V |
| 14 | `xp.idnpoker.IdnPokerBroadcastReceiver` | IDN / `IdnPokerMain` | Reenvío JSON con `action` en texto (`check`, `fold`, …), `type` numérico, `delay`, `amount` redondeado | — | `delay` en JSON (0 si RUN_TWICE) | `main.wss.clientConn.send(JSON)` — **condición invertida, ver §6** | V |
| 15 | `xp.wpthome.WPTHomeBroadcastReceiver` | WPT Home / `WPTHomeMain` | Reenvío JSON con `action` en texto | — | Solo `delay` base | `main.wss.clientConn.send(JSON)` (con chequeo de nulo correcto) | V |
| 16 | `xp.pokerrrr2.Pokerrrr2BroadcastReceiver` | Pokerrrr2 / `Pokerrrr2Main` | JSON con comando nombrado por WS (`rt_move`, `rt_ofcMove`, `prefold`, `sit`, `reload`, `chat`, `runItTwiceConfirm`, `clubGameList`, …) | — | Solo `delay` base | `main.wss.SendToServer(cmd, JSON)` / `SendToServerRaw` | V\* (jadx código 3, sin marcadores de error en el archivo; ver §6) |
| 17 | `xp.circle.CircleBroadcastReceiver` | Circle / `CircleMain` | Comandos `panel …` por WS con clases CSS del botón; subida por teclado numérico (`num-pad-button key-48…57`, `key-188` para `.`) | — (clases CSS, no coordenadas) | Aleatorios: 500–1000 ms entre pasos; EXIT: 3000–4000 ms entre pasos | `main.wss.send("panel …")` | V |
| 18 | `xp.gg.GGBroadcastReceiver` | GGPoker / `GGPokerMain` | Script **Lua** construido como cadena y enviado al juego | — | Solo `delay` base | `ggMain.gameConnector.send(lua)` | V |
| 19 | `xp.kk.KKBroadcastReceiver` | KK Poker / `KKMain` | Protobuf `pb.ActionREQ` (`actionType` + `chips`, CALL con `chips = 0`) | — | Solo `delay` base | `KKMain.proxy.sendPkgToServer(PPPPackage("pb.ActionREQ", …))` | V |
| 20 | `xp.nex.NEXBroadcastReceiver` | NEX / `NEXMain` | JS `window.GameState.doReqAction(TableId, amount, código)` | — | Solo `delay` base | `main.runJS(...)` | V |
| 21 | `xp.wpt.WPTBroadcastReceiver` | WPT / `WPTMain` | JS `MTTPtr.*` / `ActionPtr.*` | — | Solo `delay` base | `main.runJS(...)` | V |
| 22 | `xp.pokerking.PokerKingBroadcastReceiver` | PokerKing / `PokerKingMain` | JS `cv.default.gameNet.RequestAction(roomId, Enum_Action_*, amount)` | — | Solo `delay` base | `pokerKingMain.runJS(...)` | V |
| 23 | `xp.heropoker.HeroPokerBroadcastReceiver` | HeroPoker / `HeroPokerMain` | JSON `Net.sendRequest` con `m_msgId` 537 y `m_operType` numérico | — | Solo `delay` base | `heroPokerMain.runJS("…Net.sendRequest(req)…")` | V |
| 24 | `xp.poker2u.Poker2UBroadcastReceiver` | Poker2U / `Poker2UMain` | JS `networkController.request('room.roomHandler.clientMessage', {f: "fold"/"check"/"call"/"raise"/"all_in", …})` | — | Solo `delay` base | `main.runJS(...)` | V |
| 25 | `xp.suprema.SupremaBroadcastReceiver` | Suprema / `SupremaMain` | Igual que Poker2U (misma plantilla, con `__require('networkController')`) | — | Solo `delay` base | `main.runJS(...)` | V |
| 26 | `xp.wepoker.WePokerBroadcastReceiver` | WePoker / `WePokerMain` | JS opaco: plantilla + códigos numéricos (FOLD=2, CHECK=1, CALL=3, BET=4, RAISE=5; `subtype==1` → 6) | — | Solo `delay` base | `WePoker.runJS(Deobfuscator…)` | V\* (JS opaco) |
| 27 | `xp.wepokerclub.WePokerClubBroadcastReceiver` | WePoker Club / `WePokerMain` | JS opaco, misma familia que WePoker | — | Solo `delay` base | `WePoker.runJS(Deobfuscator…)` | V\* (JS opaco) |
| 28 | `xp.ptime.PTimeBroadcastReceiver` | PTime / `PTimeMain` | JS opaco por `Deobfuscator.getString(long)` | — | Solo `delay` base | `PTime.runJS(Deobfuscator…)` | V\* (JS opaco) |
| 29 | `xp.pbros.PBrosBroadcastReceiver` | PBros / `PBrosMain` | JS opaco: un solo `String.format(plantilla, type, subtype, amount, message, arguments)` | — | Solo `delay` base | `PBros.runJS(Deobfuscator…)` | V\* (JS opaco) |
| 30 | `xp.pokerman.PokerManBroadcastReceiver` | PokerMan / `PokerManMain` | JSON por `gameConnector`, claves y valores opacos (`Deobfuscator`) | — | Solo `delay` base | `pokerManMain.gameConnector.sendMessage(JSON)` | V\* (claves opacas) |
| 31 | `xp.xpoker.XPokerBroadcastReceiver` | XPoker / `XPokerMain` | JSON por `gameConnector`, claves y valores opacos (`Deobfuscator`) | — | Solo `delay` base | `main.gameConnector.sendMessage(JSON)` | V\* (claves opacas) |
| 32 | `xp.bigcash.BigCashBroadcastReceiver` | BigCash / `BigCashMain` | Reflexión Xposed en proceso: `XposedHelpers.callMethod(HoldemWorld, "a5", [moveType, amount])` | — | Solo `delay` base | Llamada directa en el proceso del juego | V |
| 33 | `xp.spartan.SpartanBroadcastReceiver` | Spartan / `SpartanMain` | Reflexión en proceso: `FooterVM.sendUserAction(código, amount, false)`; EXIT por `GameMenuVM.leaveTableTapped()` | — | Solo `delay` base | Llamada directa en el proceso del juego | V |
| 34 | `xp.suncity.SunCityBroadcastReceiver` | SunCity / `SunCityMain` | Delegación: `WebViewSunCityActivity.executeAction(sCAction)` | — | Solo `delay` base | Delegado (cuerpo de `executeAction` no decompilado) | V\* (delegado) |
| 35 | `xp.qqpoker.QQPokerBroadcastReceiver` | QQPoker / `QQPokerMain` | Delegación: `WebViewQQPokerActivity.executeAction(sCAction)` | — | Solo `delay` base | Delegado (cuerpo no decompilado) | V\* (delegado) |
| 36 | `xp.pokerklass.PokerKlassBroadcastReceiver` | PokerKlass / `PokerKlasMain` | Solo si `isSemiAutomatic`: `WebViewPokerKlasActivity.instance.executeAction(tipo, amount/100)` | — | Solo `delay` base | Delegado a la Activity; si no es semiautomático, **no hace nada** | V |

> Nota de conteo: se enumeraron **37 clases `*BroadcastReceiver` de nivel superior** en los 16 DEX (todas en `classes.dex`, paquete `com.example.hhpokerx.xp.*` y subpaquetes): la base `CCBroadcastReceiver` + **36 receptores** (a888, ya decompilado en el informe de decisión, + los 35 restantes decompilados en este pase). La tabla cubre los 36 receptores; la base se describe en §1. Los archivos están en `output/analysis/click/jadx/` (39 `.java`: 36 receptores + `Input.java`, `UiAutomatorHelper.java`, `Session.java`, `DelayedActions.java`).

## 3. Familias de mecanismos de clic

### 3.1. Clic DOM en WebView — A23, Adda52, Callingstation

Los tres usan `cvws.eval(...)` con JavaScript que hace `.click()` sobre selectores del DOM del juego (WebView). Es la única familia que "pulsa un botón" en sentido literal de interfaz:

- **FOLD** → `document.querySelectorAll(".game-action")[0].click()`
- **CHECK / CALL** → `document.querySelectorAll(".game-action")[1].children[1].children[0].click()`
- **BET / RAISE** → si `subtype == 1`, primero `childs = document.querySelector('.list-action-btns').children; if (childs.length < 3) childs[1].click()`; luego `document.querySelector('.gtmRaise').click()`, y un `setInterval` cada 100 ms que espera a que `.action-panel-option` deje de estar oculto; entonces dispara un evento `input` con `ev.value = amount / 100.0` (formato `%.2f`, `Locale.US`) sobre `.mat-slider` y, 1000 ms después, `document.querySelector('.raise-btn').click()`.
- **EXIT** → tres clics con `Thread.sleep(1000)` entre ellos: `.gtmOpenHamburger`, `#gamearea-hamburger-exit-table`, `.fromBottom ion-button`. Callingstation difiere en EXIT: `document.querySelector('#exit').click(); setTimeout(function(){ document.querySelector('app-msg-dialog').querySelector('.dialog-footer').children[0].click() }, 1000)`, y su FOLD es `document.querySelector('.list-action-btns').querySelectorAll('li')[0].children[0].click()`.
- **SITOUT** (A23/Adda52) → `.gtmOpenHamburger` + `#gamearea-hamburger-leave-seat`.

No hay coordenadas: la posición del botón la resuelve el DOM. El monto llega en céntimos (se divide entre 100).

### 3.2. `runJS` contra la API JS del juego — QQ, WPT, NEX, PokerKing, Poker2U, Suprema

Aquí no se pulsa un botón: se invoca directamente la función de acción del juego dentro de su WebView/JS.

- **QQ** (`QQBroadcastReceiver`, paquete `xp.qqpoker2`): `window.initTableId.onActionGiveUp()` (FOLD; `subtype==2` → `onActionGiveUpAndSwitch()`), `onActionPreLookAndGiveUp()` (PREFOLD), `onActionCheck()`, `onActionFollow()` (CALL; `subtype==1` → `onActionAllin()`), BET/RAISE → `onCloseKeyboard(amount, window.initTableId._nowTableId)` o `onActionAllin()` si `subtype==1`. Además: BUYIN → `window.GameState.doReqBringChips(window.TableId, 0, Math.round(amount), 1, …)`, EXIT → `doReqStandUp` + `setTimeout(doReqLeaveTable, 1000)`, RUN_TWICE → `doReqMultipleDealCard`, INFO/OPENTABLE → rutinas HHgrabber (ver §4.2). Monto en bruto, sin dividir.
- **WPT**: `MTTPtr.onClickFoldButton()` / `onClickCallButton()` / `onClickPotButton(amount)` si existe `window.MTTPtr`, si no `window.ActionPtr.onGiveUpCallBack(false)` / `RequestActionAndHideBetButtons(1,0,false,0)` / `OnRaise(amount,true)`; BUYIN → `BuyInPtr.RequestBuyin(roomid, amount, false)`; INSURANCE → `InsPtr._reqNotBuy()`; EXIT → `MTTPtr.room.store.LeaveGame()` o `RoomManager.RequestLeaveRoom()`. Monto en bruto.
- **NEX**: `window.GameState.doReqAction(window.TableId, Math.round(amount), código)` con códigos **FOLD=4, CHECK=0, CALL=1, BET/RAISE=2, all-in (`subtype==1`)=3**; BUYIN → `doReqBringChips(…, Math.round(amount), …)`; INSURANCE → `InsPtr.onActionGiveUp()` / `onActionQuickBuy()`.
- **PokerKing**: construye `cv.default.gameNet.RequestAction(tRoomData.u32RoomId, cv.default.Enum.ActionType.Enum_Action_Check/Fold/Call/Bet/Raise/Allin, amount)`; FOLD→Fold, CHECK→Check, CALL→Call, BET→Bet, RAISE→Raise, `subtype==1` en CALL/BET/RAISE → Allin. BUYIN → `gameNet.RequestBuyin(roomId, amount)`; EXIT → `roomManager.RequestLeaveRoom()`; SITIN → `gameNet.RequestSitdown(roomId, seat_id)`.
- **Poker2U / Suprema**: `window.networkController.request('room.roomHandler.clientMessage', {f: "fold"/"check"/"call"/"raise", args, roomID: game.getRoomID()})`; CALL con `subtype==1` → `f: "all_in"`; si `subtype==1` además `game.cleanMyCooldown()`. EXIT → `window.gamecenter.onBackKeyUp()`; SITOUT → `f: "sittingout", args: 4`; RUN_TWICE → `runtwice(amount)`; CHAT_DATA → `chat(args)`; OFCPUT → dos `request` con `f: "checkscore"` y `f: "confirm"` y las cartas; BUYIN → `buyin(amount)` / `topup(amount)`; SITIN → `f: "takeseat"` con `seat`, `coins: 0`, `lat: n.gpsLat`, `lng: n.gpsLng`; OPENTABLE → `apiPlayer.playerHandler.joinGameRoom`; SCANTABLES → `clubMain.requestMatch()`. Suprema es la misma plantilla con `__require('networkController')`.

### 3.3. Reenvío JSON por WebSocket local — a888, Acr, CoinPoker, DDPoker, PokerBoss, SwC, ClubGG, IdnPoker, WPTHome

El receptor no toca el juego: empaqueta la acción en JSON y la envía por `main.wss.clientConn.send(...)` al WS local del módulo, que es quien la ejecuta aguas abajo. Dos variantes:

- **JSON genérico** (`{type, subtype, delay, amount, arguments}` con `type = sCAction.getType().getNumber()`): **a888** (para todo lo que no es EXIT), **Acr**, **CoinPoker**, **DDPoker** (sin campo `delay`; `arguments` como cadena, no como JSONObject), **PokerBoss** (añade `service: false`, `amount` como `(int)`), **SwC** (`amount` como `(int)(amount * 100.0f)`; `arguments` como JSONArray si empieza por `[`, si no JSONObject).
- **JSON con `action` en texto**: **ClubGG** (`BET`, `CHECK`, `CALL`, `RAISE`, `FOLD`, `EXIT`, `BUYIN`/`REBUY`, `CALL_ALLIN`, `RAISE_ALLIN`, `RUN_TWICE`, `SITIN` con `seatIdx`, `OPENTABLE` con `key = club_no_table_no`, y acciones de torneo con nombre de handler: `TournamentPrizePopup.OnClickReEnter`, `Tournament_Registration.OnClickRegister`, `Tournament_InformationPopup.OnClickRegist`, `Tournament_Registration.OnClickClose`, `InGameStatsPopup.OnClickClose`, `TournamentPrizePopup.OnClickClose`), **IdnPoker** (`action` en minúsculas, `type` numérico, `delay` — 0 si RUN_TWICE — y `amount` redondeado), **WPTHome** (misma forma que IdnPoker, con chequeo de nulo correcto).

### 3.4. JSON por `gameConnector` y Lua — XPoker, PokerMan, HeroPoker, GG

- **XPoker / PokerMan**: `main.gameConnector.sendMessage(JSONObject)` con **claves y valores ofuscados** (`Deobfuscator.app.Release.getString(long)`); se verifica la estructura (un JSON por caso, `subtype` distingue normal/all-in, OFCPUT con `OFCPack`), pero el contenido exacto del mensaje no es legible en el decompilado. PokerMan además formatea BUYIN con `Math.round(amount)` y un caso con `Integer.parseInt(arguments)`.
- **HeroPoker**: `heroPokerMain.runJS("var req = JSON.parse('…'); Net.sendRequest(req, …)")` con `m_msgId = 537`, `m_deskId = wss.roomId` y `m_operType`: **BET: 20 (subtype 0) / 5 (subtype 1, all-in); CHECK: 17; FOLD: 10; RAISE: 3 / 5; CALL: 2 / 5**; `m_chip = amount` solo en BET/RAISE (CALL no lleva `m_chip`). RUN_TWICE → `m_msgId = 435` con `m_agree` / `m_multiShowCount` según `subtype` (0→`m_agree: 0`, 2→`m_multiShowCount: 2`, 3→3, 4→0, 5→`m_agree: 1`).
- **GG**: construye un **script Lua** como cadena y lo envía con `ggMain.gameConnector.send(lua)`. Ejemplos: BET/RAISE → `tbl.betUI:DoBetAction(Math.round(amount * 10.0f))` (o `tbl.module:GetBetUI():OnClick_AllInBt()` si `subtype == 7`); CHECK → `tbl.betUI:OnClick_CheckBt()`; FOLD → `OnClick_FoldBt()`; CALL → `OnClick_CallBt()`; CAPTCHA (`subtype==0`) → `EV:OnClick_CloseBt()` + `EV:hide()`; EXIT → `tbl.moveTable:OnClick_MoveTable()` / `tbl:closeTable(true)` (con `GGPokerMain.reenter_flag = true` en `subtype==2`); BUYIN → `tableGameNetHandler:sendTakeSeat((int)amount, …)` / `sendBuyInChangeRequest((int)amount)`; SITIN → `betUI:OnClick_DealMeIn(amount > 0)`. El factor de monto aquí es **×10**, distinto del resto.

### 3.5. Protobuf al servidor del juego — PPP, KK

- **PPP** (`PPPBroadcastReceiver`): `PPPMain.proxy.sendPkgToServer(new PPPPackage(nombrePaquete, ActionREQ… , PPPMain.gameData.tableId))`. RAISE→`ACTION_RAISE`, BET→(caso 15, `ACTION_BET` según la estructura), CHECK→`ACTION_CHECK`, CALL→`ACTION_CALL`, FOLD→`ACTION_FOLD`, con `setChips(amount)`; además `CallTimeREQ`, `PineActionREQ` (OFCPUT), `JoinWaitListREQ`, etc. Los nombres de paquete van por `Deobfuscator.getString(long)`, por eso no se citan aquí como literales.
- **KK** (`KKBroadcastReceiver`): igual, con nombres literales visibles: `pb.ActionREQ` con `actionType` **BET/CHECK/CALL/FOLD** y `chips = (long) amount` — **CALL con `chips = 0`** — enviado a `KKMain.gameData.tableId`; además `pb.CallTimeREQ`, `pb.PineActionREQ` (OFCPUT), `pb.UserTotalDataREQ`, `pb.ClubRoomREQ`, `pb.EnterRoomREQ`, `pb.SitDownREQ`, `pb.ExchangeChipsREQ` (`chips = (long) amount`), `pb.LeaveRoomREQ` (EXIT).

### 3.6. Inyección TCP al juego — HH (PokerMaster)

`HHBroadcastReceiver` construye `RequestData.RequestDataGameAction` con `Uuid = mGameManager.getUuid()`, `stacks = (long) sCAction.getAmount()` y `action = "BET" / "CHECK" / "CALL" / "FOLD" / "RAISE"`, y llama a `mGameManager.game_action(gson.toJson(...))`, que inyecta el `CSGameAction` por el TCP del juego (mecanismo ya descrito en el informe de decisión). Además: CHAT_DATA con voz (`CSSendMsg`, `Cmd_CSSendMsg`), OFCPUT → `gameTcpAction(Cmd_CSPlaceCards, CSPlaceCards…)`, y `onMessageShow`: si el mensaje contiene `"scan lobby is finished"` (insensible a mayúsculas), emite `notifyHH("NOTIFY_TO_GET_GAMEROOMS")` y `notifyHH("NOTIFY_REFRESH_MSG")` y pone `HHMain.isScanLobbyFinished = true`. **No hay clic en botón ni toque sintético en este receptor**: la acción entra como paquete de red del propio juego.

### 3.7. Reflexión Xposed dentro del proceso del juego — BigCash, Spartan

- **BigCash**: `float amount = sCAction.getAmount() / 100.0f`; toma `BigCashMain.currentHoldemWorld` y llama por reflexión `XposedHelpers.callMethod(obj, "a5", [moveType, amount])`, con `moveType` deducido del tipo y del mensaje: FOLD→`"FOLD"`; CALL→`"CALL"` (o `"ALL_IN"` si el mensaje contiene `"all-in"`); CHECK→`"CHECK"`; BET/RAISE→`"RAISE"` (o `"ALL_IN"` si el mensaje contiene `"all-in"`); por defecto `"ALL_IN"`. EXIT no usa `a5`: obtiene el campo `h0` del objeto (warpController) y llama al método `"T"` (nombre ofuscado, `ExifInterface.GPS_DIRECTION_TRUE` = `"T"`) con `(1, "Client|Leave from Quit dialog")`.
- **Spartan**: `double amount = sCAction.getAmount() / 100.0d`; SITOUT no hace nada (`return`); por reflexión sobre el classloader del juego: `Class.forName("com.spatan.poker.ui.gamearea.footer.FooterVM", …).getMethod("sendUserAction", int, double, boolean).invoke(footerObject, código, amount, false)` con códigos **FOLD=1 (amount=0), CALL=0, CHECK=0 (amount=0), BET/RAISE=2**; EXIT → `Class.forName("com.spatan.poker.ui.gamearea.game_area_menu.GameMenuVM", …).getMethod("leaveTableTapped").invoke(gameMenuVMObject)`. Nótese el paquete del juego escrito `com.spatan.poker…` (así está en el código).

### 3.8. Comandos de panel CSS por WS — Circle

`CircleBroadcastReceiver` envía por `main.wss.send(...)` cadenas `panel …` con las clases CSS del elemento a pulsar (el WS local las resuelve a un clic en el panel del juego):

- CALL/CHECK → `panel button SimpleButton …_c_success_secondary_blue … PlayerActionsContainer__action …`
- FOLD → `panel button SimpleButton …_c_danger … PlayerActionsContainer__action …`
- EXIT → menú (`TableHeaderContainer__menu_button`), pausa aleatoria, salir (`TableSidebarComponent__exit_button`), pausa aleatoria, confirmar (`LeaveTableContainer__confirm_action`).
- PREFOLD → `panel FormField … aa-fold …` y luego `aa-check-fold` (nótese: sin `break`, cae al caso BET/RAISE).
- BET/RAISE: si `subtype == 1` (all-in) → botón de subida + `panel button slider-button fa-max` + botón de subida; si no, botón de subida + `panel input-field no-input` y luego **teclea el monto dígito a dígito**: `panel button num-pad-button key-48…57` (dígitos `0`–`9`) y `key-188` para el punto decimal, con `amount = sCAction.getAmount() / 100.0f` formateado sin decimales si es entero. Pausas `Thread.sleep(random.nextInt(500) + 500)` entre pasos; en EXIT, `random.nextInt(1000) + 3000` (3000 es `PathInterpolatorCompat.MAX_NUM_POINTS`).

### 3.9. Delegación a la Activity del juego — SunCity, QQPoker, PokerKlass, WePoker/WePokerClub (parcial)

- **SunCity**: `WebViewSunCityActivity.executeAction(sCAction)` — el receptor solo delega; el cuerpo de `executeAction` no se decompiló en este pase.
- **QQPoker**: `WebViewQQPokerActivity.executeAction(sCAction)` — igual, cuerpo no decompilado.
- **PokerKlass**: solo actúa si `isSemiAutomatic` es verdadero: `WebViewPokerKlasActivity.instance.executeAction(string, amount / 100.0f)` con `string` = nombre del tipo (`"EXIT"` si es EXIT; `"ALL-IN-CALL"` si el mensaje contiene `"call all-in"` en minúsculas). Si no es semiautomático, **no ejecuta nada** (el clic lo haría el usuario desde el overlay). Si `instance` es nulo, solo registra `"instance null — no WebView"`.
- **WePoker / WePokerClub / PTime / PBros**: `runJS` con cadenas ofuscadas (ver §5); el mecanismo es JS, pero el contenido exacto no es legible.

## 4. Coordenadas: las únicas que existen

La gran mayoría de receptores **no usa coordenadas**: la posición del botón la resuelve el DOM, la API JS del juego, el servidor (protobuf/JSON) o el propio juego. Solo hay toques por coordenadas en tres lugares:

### 4.1. `a888BroadcastReceiver.simulateTap` (solo EXIT)

```java
private void simulateTap(Activity act, float x, float y) {
    MotionEvent down = MotionEvent.obtain(now, now, ACTION_DOWN, x, y, 0);
    act.getWindow().getDecorView().dispatchTouchEvent(down);
    MotionEvent up = MotionEvent.obtain(now, now + 35 + random(0..26), ACTION_UP, x, y, 0);
    act.getWindow().getDecorView().dispatchTouchEvent(up);
}
```

EXIT hace 3 taps encadenados con `postDelayed` de **1500–1800 ms** cada uno, todos aleatorios en rangos fijos (no son posiciones de botones):

| Tap | x | y |
|---|---|---|
| 1.º | 29 + aleatorio(0–60) → **29–89** | 33 + aleatorio(0–53) → **33–86** |
| 2.º | 45 + aleatorio(0–675) → **45–720** | 234 + aleatorio(0–124) → **234–358** |
| 3.º | 172 + aleatorio(0–303) → **172–475** | 1187 + aleatorio(0–70) → **1187–1257** |

### 4.2. `QQBroadcastReceiver`: HHgrabber y `clickSec`

- `HHgrabberRoutine(int i)` → `simulateTap(activity, 472, i * 72 + 364)` — coordenada **fija** x=472, y depende del índice de fila.
- `HHgrabberClose()` → `simulateTap(activity, 33, 81)` — fija.
- `HHgrabberScroll()` → `simulateScroll(activity, 392, 750, 392, 150)`; `HHgrabberScrollBackwards()` → `simulateScroll(activity, 350, 330, 350, 730)`. `simulateScroll` emite DOWN, 20 eventos MOVE interpolados y UP; inicio a los 50–100 ms, duración total 400–600 ms, UP a los 20–41 ms tras el último MOVE.
- `clickSec()` → `postDelayed` de 1500–1800 ms y luego `simulateTap` en x = 610 + aleatorio(0–120) → **610–730**, y = 1310 + aleatorio(0–30) → **1310–1340**.
- `simulateTap` de QQ: DOWN y UP con 20–41 ms entre ambos.

Estas coordenadas son de la **pantalla del historial de manos** (HHgrabber), no de los botones de acción de la mesa: las acciones de juego de QQ van por `runJS` (§3.2).

### 4.3. `Input` y `MyService`: toques por coordenadas desde el servidor local

`com.example.hhpokerx.helpers.Input` ejecuta por shell con root (`ShellHelper.su()` en el inicializador estático):

```java
tap(x, y)            → shell.exec("input tap " + x + " " + y);
tap(Position p)      → tap(p.x + p.w/2, p.y + p.h/2);   // centro del rectángulo reconocido por imagen
doubletap(x, y)      → "input tap x y & sleep 0.1; input tap x y";
swipe(x1,y1,x2,y2,ms)→ shell.exec("input swipe …");      // ms == 0 → 1500
text(s)              → shell.exec("input text \"…\"");
keypress(code)       → shell.exec("input keyevent …");
```

`MyService.onServerMessageReceivedFromClient` enruta los paquetes locales con `tag == "input"` a `Input.tap(x, y)` o `Input.swipe(x1, y1, x2, y2, ms)` según `type == "tap" / "swipe"`. Es decir, existe un canal por el que el servidor local (puerto 17770) puede ordenar toques por coordenadas arbitrarias; **las coordenadas en ese caso las pone quien envía el paquete, no el APK**. `Session.sendInput(String)` construye ese paquete (`PkgLocal`, `tag = "input"`).

## 5. Clases de ayuda de entrada

- **`Input`** (`helpers.Input`): ver §4.3. Es el único toque por coordenadas genérico del paquete.
- **`UiAutomatorHelper`** (`xp.UiAutomatorHelper`, 943 líneas): ayuda de automatización de UI basada en `uiautomator dump` + `input tap` por shell: `doUiDump()` / `doUiDumpRetry`, `findTapTarget` / `findBoundsForAny` / `findLabeledSwitchBoundsFlexible` (busca por texto o `resource-id` y expande al ancestro clicable), `tapXY(x, y)` (shell `su -c "input tap x y"`, con fallback a `sh -c` sin root), `execSwipe`, `scrollListDown`, `waitForTapTarget`, `pressBack` (`input keyevent 4`), y una familia `findDirectInstallTarget` / `isDirectInstallSystemOption` / `waitForDirectInstallTarget` orientada a instalación (pantallas de "instalar" del sistema). **No se localizó ningún llamador de `UiAutomatorHelper` en los archivos decompilados revisados** (solo aparece en los listados de clases DEX y en su propio archivo): ningún receptor de clic lo usa. Su uso real queda sin confirmar.
- **`DelayedActions`** (`xp.DelayedActions`): ver §1. Cola con retardo y un hilo trabajador; `addAction` ejecuta de inmediato si el retardo ya venció y descarta acciones de juego anteriores en cola.
- **`Session`** (`callback.Session`, decompilado en `click/jadx/Session.java`): `showMessageAct(context, mensaje, i)` (muestra la instrucción en el overlay antes del clic), `showMessage`, `showError`, `showErrorAct`, `debugBtnAct`, `switchOverlay(context, on/off, mensaje)`, `showIngameBalance`, `initRoom`, `sendTraffic`, `sendInput`, `sendCCMessage`. El overlay muestra la acción **antes** de ejecutarla (base, §1) y `"Applied action: …"` después.
- **`ScreenCap` / `ScreenReader`** (`service.ScreenCap`, `helpers.ScreenCap`, `service.ScreenReader`): no aparecen en ninguna ruta de ejecución de clics revisada; son captura/lectura de pantalla, no entrada. No se decompilaron en este pase porque no tocan clics.
- **`performClick`**: no aparece en ninguno de los archivos decompilados revisados. Los toques sintéticos usan `MotionEvent.obtain` + `dispatchTouchEvent` (a888, QQ) o el comando shell `input tap` (`Input`, `UiAutomatorHelper`), nunca `View.performClick()`.

## 6. Conversión del monto y retardos (resumen)

El campo `SCAction.amount` no tiene una unidad única: cada receptor lo convierte según su plataforma. Patrones observados:

| Conversión | Receptores |
|---|---|
| `amount / 100.0f` (céntimos → unidades) | A23, Adda52, Callingstation, BigCash, Spartan (`/ 100.0d`), Circle, PokerKlass |
| `Math.round(amount)` | NEX, QQ (BUYIN), IdnPoker, Pokerrrr2 (`chips`), PokerMan (BUYIN) |
| `(long) amount` | PPP, KK, HH (`stacks`) |
| `(int) amount` | PokerBoss, Poker2U/Suprema (BUYIN), GG (BUYIN/SITIN) |
| `amount * 10.0f` (redondeado) | GG (`DoBetAction`) |
| `amount * 100.0f` (entero) | SwC |
| En bruto (sin conversión) | WPT, PokerKing, HeroPoker (`m_chip`), ClubGG, Acr, CoinPoker, DDPoker, QQ (BET/RAISE), Poker2U/Suprema, WPTHome |

Retardos observados (además del `delay` base del `SCAction`, en ms, aplicado por `DelayedActions`):

| Retardo | Dónde |
|---|---|
| `delay` del `SCAction` (ms) | Todos, vía `CCBroadcastReceiver` → `DelayedActions` |
| `Thread.sleep(1000)` ×2 (EXIT) | A23, Adda52 |
| `setTimeout(…, 1000)` tras poner el slider | A23, Adda52, Callingstation; `setTimeout(…, 1000)` en `#exit` de Callingstation |
| Sondeo cada 100 ms hasta que el panel de subida sea visible | A23, Adda52, Callingstation |
| 1500–1800 ms entre taps | a888 EXIT; QQ `clickSec` |
| UP 35–61 ms tras DOWN | a888 `simulateTap`; QQ 20–41 ms |
| 500–1000 ms entre pasos; EXIT 3000–4000 ms | Circle |
| 50–100 ms inicio + 400–600 ms total (scroll, 20 pasos) | QQ `simulateScroll` |
| `setTimeout(doReqLeaveTable, 1000)` | QQ EXIT |

## 7. Anomalías y puntos que quedan sin confirmar

1. **IdnPoker — condición invertida (tal como se decompiló).** El envío es:
   ```java
   if (this.main.wss == null && this.main.wss.clientConn != null) {
       this.main.wss.clientConn.send(jSONObject.toString());
   } else {
       this.lo.warn("[IdnPoker] WS client not connected, drop action {}", str2);
   }
   ```
   Con `wss == null` la segunda parte desreferencia nulo; con `wss != null` cae siempre en el `else` ("drop action"). Tal como está decompilado, **el receptor de IDN nunca enviaría la acción**. Puede ser un bug real o un error de decompilación de JADX; no se puede decidir solo con el decompilado. WPTHome tiene la condición correcta (`wss != null && clientConn != null`).
2. **KK — código aparentemente muerto en `CALLTIME`.** En el caso 1 (`CALLTIME`) el decompilado muestra `int i = 0; … if (i != 0) { … sendPkgToServer(pb.ActionREQ …) }` con `actionType = ACTION_NONE`: ese envío nunca se ejecutaría. Los casos 12–15 (BET/CHECK/CALL/FOLD) sí ponen `i = 1` y envían. Es probablemente un artefacto de JADX al reconstruir el `switch`, no una conclusión segura sobre el bytecode.
3. **HH — advertencia de JADX.** `/* JADX WARN: Can't fix incorrect switch cases order, some code will duplicate */` y `Code duplicated, block: B:62`. El mapeo de casos 13–19 a `BET/CHECK/CALL/FOLD/RAISE` se verificó por las asignaciones literales de `action`, pero la reconstrucción del `switch` no es totalmente fiable.
4. **Pokerrrr2 — jadx código de salida 3 en los dos lotes.** El archivo guardado (339 líneas) está completo y **no contiene marcadores** `Method not decompiled` ni `UnsupportedOperationException`; las lambdas `exit` / `exit_ofc` (`SendToServerRaw`) están presentes. Se marca como verificado con esa salvedad: el código 3 no dejó rastro visible en el archivo.
5. **Contenido opaco por `Deobfuscator`.** En WePoker, WePokerClub, PTime, PBros, PokerMan, XPoker y parte de PPP, los literales (JS, claves JSON, nombres de paquete) se resuelven en runtime con `Deobfuscator.app.Release.getString(long)`. El mecanismo y la estructura están verificados, pero **el texto exacto que se ejecuta no es legible** sin resolver esas cadenas (requeriría ejecutar el desofuscador, fuera del alcance estático de este pase).
6. **Delegaciones sin cuerpo.** `SunCity` y `QQPoker` delegan en `WebViewSunCityActivity.executeAction` / `WebViewQQPokerActivity.executeAction`; `PokerKlass` en `WebViewPokerKlasActivity.instance.executeAction`. Esos métodos no se decompilaron: el mecanismo final de clic de SunCity y QQPoker queda sin confirmar.
7. **`UiAutomatorHelper` sin llamador localizado.** Existe y funciona (dump + `input tap`), pero ningún receptor ni clase decompilada revisada lo instancia. Su uso real (probablemente instalación/automatización fuera del juego) queda sin confirmar.
8. **`g_act` por SmartFox.** El envío de la acción por SmartFox (`g_act`) documentado en el informe de decisión no aparece en los receptores de clic: los receptores usan WS local, JS, protobuf, TCP o reflexión. La ruta SmartFox sigue siendo la de `CodeLib.dll` / `SmartFoxController`, no de los `*BroadcastReceiver`.
9. **Sin `performClick`, sin `AccessibilityService`.** Confirmado en este pase para los receptores: no hay `performClick` ni servicio de accesibilidad propio en las rutas de clic revisadas.

## 8. Conclusión

**Mecanismos de clic que existen en el paquete (verificados):**

1. **Clic DOM en WebView** (`.click()` sobre selectores) — A23, Adda52, Callingstation.
2. **Llamada directa a la API JS del juego** (`runJS`) — QQ, WPT, NEX, PokerKing, Poker2U, Suprema.
3. **Reenvío JSON por WebSocket local** (`wss.clientConn.send`) — a888 (no EXIT), Acr, CoinPoker, DDPoker, PokerBoss, SwC, ClubGG, IdnPoker (con la anomalía del §7.1), WPTHome; y por `wss.send` con comandos de panel CSS — Circle; y por `wss.SendToServer` con comando nombrado — Pokerrrr2.
4. **JSON por `gameConnector.sendMessage`** — XPoker, PokerMan (claves opacas); **Lua por `gameConnector.send`** — GG.
5. **Protobuf al servidor del juego** (`proxy.sendPkgToServer`, `ActionREQ`) — PPP, KK.
6. **Inyección TCP al juego** (`ModGameManager.game_action` → `CSGameAction`) — HH.
7. **Toques sintéticos `MotionEvent.obtain` + `dispatchTouchEvent`** — a888 (EXIT, aleatorio) y QQ (solo HHgrabber, fijos); **toques por shell `input tap`/`swipe`** — `Input` (vía `MyService`, paquete local `tag="input"`) y `UiAutomatorHelper.tapXY` (sin llamador localizado).
8. **Reflexión Xposed en el proceso del juego** — BigCash (`"a5"` en HoldemWorld) y Spartan (`FooterVM.sendUserAction`, `GameMenuVM.leaveTableTapped`).

**Lo que NO existe como mecanismo de clic en los receptores:** `View.performClick()` (ausente en todo lo revisado), `AccessibilityService` propio (ausente), y evaluación de la mesa antes de actuar (ningún receptor decide; todos ejecutan la orden ya decidida, con la única excepción parcial de `PokerKlass`, que solo actúa en modo semiautomático, y del bloqueo `isActsEnabled` de la base).

**Lo que queda sin confirmar:** el contenido exacto de los JS/JSON ofuscados (WePoker, WePokerClub, PTime, PBros, PokerMan, XPoker, parte de PPP); el cuerpo de `executeAction` de SunCity y QQPoker (y de PokerKlass); si el envío de IdnPoker es un bug real o un artefacto de JADX; quién usa `UiAutomatorHelper`; y la reconstrucción exacta de los `switch` de KK y HH (advertencias de JADX).

## 9. Resumen corto por receptor

- **a888**: EXIT con 3 `simulateTap` aleatorios (1500–1800 ms entre ellos); resto JSON `{type, subtype, delay, amount, arguments}` por `wss.clientConn.send`.
- **HH (PokerMaster)**: sin clic; `game_action` JSON (`Uuid`, `stacks`, `action` BET/CHECK/CALL/FOLD/RAISE) por TCP al juego; `notifyHH` al terminar el escaneo del lobby.
- **PPP**: protobuf `ActionREQ` (RAISE/CHECK/CALL/FOLD + `chips`) por `proxy.sendPkgToServer`; nombres de paquete ofuscados.
- **QQ**: JS `window.initTableId.*` para jugar; toques fijos solo para el HHgrabber (472, `i*72+364`; cierre 33,81; scrolls 392/350); `clickSec` aleatorio.
- **A23 / Adda52 / Callingstation**: clic DOM (`.game-action`, `.gtmRaise` + slider `.mat-slider` con `amount/100`, `raise-btn` a los 1000 ms); EXIT con 3 clics y sleeps de 1000 ms (Callingstation usa `#exit` + diálogo).
- **Acr / CoinPoker / DDPoker / PokerBoss / SwC**: JSON genérico `{type, subtype, delay, amount, arguments}` por `wss.clientConn.send` (SwC multiplica el monto por 100; DDPoker no incluye `delay`).
- **ClubGG**: JSON con `action` en texto (BET/CHECK/CALL/RAISE/FOLD/EXIT/BUYIN/REBUY/CALL_ALLIN/RAISE_ALLIN/RUN_TWICE/SITIN/OPENTABLE y handlers de torneo) por WS local.
- **IdnPoker**: JSON con `action` en texto por WS local, pero la condición de envío está invertida en el decompilado (nunca enviaría; posible bug o artefacto de JADX).
- **WPTHome**: JSON con `action` en texto por WS local, con chequeo de nulo correcto.
- **Pokerrrr2**: JSON por WS con comando nombrado (`rt_move` con `type` bet/check/call/raise/fold y `chips` redondeado, `rt_ofcMove`, `prefold`, `sit`, `reload`, `chat`, `runItTwiceConfirm`, …); `exit`/`exit_ofc` por `SendToServerRaw`.
- **Circle**: comandos `panel …` con clases CSS por WS; la subida se teclea dígito a dígito (`key-48…57`, `key-188`); pausas aleatorias 500–1000 ms (EXIT 3000–4000 ms).
- **GG**: script Lua por `gameConnector.send` (`DoBetAction(Math.round(amount*10))`, `OnClick_*Bt`, `sendTakeSeat`, `closeTable`).
- **KK**: protobuf `pb.ActionREQ` (`actionType` BET/CHECK/CALL/FOLD, `chips=(long)amount`, CALL con 0) por `proxy.sendPkgToServer`.
- **NEX**: JS `doReqAction(TableId, Math.round(amount), código)` con FOLD=4, CHECK=0, CALL=1, BET/RAISE=2, all-in=3.
- **WPT**: JS `MTTPtr.onClick*Button` o `ActionPtr.OnRaise(amount,true)`; BUYIN por `BuyInPtr.RequestBuyin`.
- **PokerKing**: JS `gameNet.RequestAction(roomId, Enum_Action_Check/Fold/Call/Bet/Raise/Allin, amount)`; `subtype==1` → Allin.
- **HeroPoker**: JS `Net.sendRequest` con `m_msgId` 537 y `m_operType` (BET 20/5, CHECK 17, FOLD 10, RAISE 3/5, CALL 2/5).
- **Poker2U / Suprema**: JS `networkController.request('room.roomHandler.clientMessage', {f: "fold"/"check"/"call"/"raise"/"all_in"})`; EXIT por `gamecenter.onBackKeyUp()`.
- **WePoker / WePokerClub**: JS opaco con códigos numéricos (FOLD=2, CHECK=1, CALL=3, BET=4, RAISE=5; `subtype==1` → 6).
- **PTime**: JS opaco por `Deobfuscator` (FOLD/CHECK/CALL/BET/RAISE).
- **PBros**: un solo JS opaco con `String.format(plantilla, type, subtype, amount, message, arguments)`.
- **PokerMan / XPoker**: JSON por `gameConnector.sendMessage` con claves/valores ofuscados.
- **BigCash**: reflexión Xposed: método `"a5"` del HoldemWorld con (`"FOLD"/"CALL"/"CHECK"/"RAISE"/"ALL_IN"`, `amount/100`); EXIT por método `"T"` del warpController.
- **Spartan**: reflexión: `FooterVM.sendUserAction` (FOLD=1, CALL=0, CHECK=0, BET/RAISE=2; `amount/100`); EXIT por `GameMenuVM.leaveTableTapped()`; SITOUT no hace nada.
- **SunCity**: delega en `WebViewSunCityActivity.executeAction(sCAction)` (cuerpo no decompilado).
- **QQPoker**: delega en `WebViewQQPokerActivity.executeAction(sCAction)` (cuerpo no decompilado).
- **PokerKlass**: solo en modo semiautomático: `executeAction(tipo, amount/100)`; si no, no hace nada.

---

*Fuentes: `output/analysis/click/jadx/*.java` (39 archivos), `output/analysis/decision/jadx/CCBroadcastReceiver.java`, `a888BroadcastReceiver.java`, `MyService.java`, `ModGameManager.java`, y `output/report_pokerx_decision_logic.md` (§2.5–2.6). Ninguna coordenada ni mecanismo de esta tabla es inventado: cada valor procede del decompilado citado; donde el decompilado es opaco o ambiguo, se marca explícitamente.*
