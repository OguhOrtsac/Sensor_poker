# Lógica de decisión de jugada: local vs. servidor externo — PokerX v1.0.0030 (análisis estático)

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático, sin instalar ni ejecutar nada, sin peticiones de red, sin resolver ni contactar hosts, sin cuentas reales.
- **Alcance:** arquitectura general y las DLLs de `assets/` (`SmartFox2XIDN.dll`, `Assembly-CSharpGG.dll`, `Assembly-CSharpIDN.dll`, `Assembly-CSharpQQ.dll`, `CodeLib.dll` + `CodeLib.pdb`) y las clases DEX ya inspeccionadas. Quedan fuera, como se pidió, `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Informes base reutilizados:** `~/workspace/apk_lab/output/report_pokerx.md` y `~/workspace/apk_lab/output/report_pokerx_deep.md` (SmartFox, `DWGlobal`, `DWPokerHoldemSeatModel`, `DWLobbyWebSocketController`, `SystemController`, etc.).
- **Fecha de este informe:** 2026-11-30 (análisis estático; los nombres son los que aparecen en el código decompilado).
- **Trabajo paralelo:** otro subagente trabaja en el addendum de Omaha/All-In/mock; este informe no toca `report_pokerx_deep_addendum.md` ni `~/workspace/apk_lab/mock/`.

## Pregunta central y respuesta corta

**¿Contiene este APK lógica propia de toma de decisiones de jugada (fold, check, call, bet, raise, estrategia) en local, o captura/empaqueta información y la envía a un servidor externo para recibir instrucciones/acciones?**

**Veredicto estático: captura/empaqueta y ejecuta órdenes que llegan de fuera; no se encontró lógica de estrategia de póker en local en los tipos revisados.** El paquete es, en lo inspeccionado, un módulo auxiliar/observador con tres papeles:

1. **Intercepta y reenvía** el tráfico del juego (desencripta, parsea, serializa a JSON/base64 y lo manda por el canal local/CC).
2. **Recibe órdenes ya decididas** desde fuera y las ejecuta: un `SCAction` (BET/CHECK/FOLD/RAISE/CALL…), un texto `CodeLib:BET:<monto>` por TCP local, o un JSON `game_action` con `action` + `stacks`.
3. **Automatiza solo cosas predefinidas o elegidas por el usuario**, no calculadas a partir de la mano: pre-apuesta elegida en UI, resolver un captcha copiando/sumando sus parámetros, pedir "run it twice" con `times=2` fijo, bloquear mesas de una lista, o esconder los botones al expirar el tiempo.

La decisión —qué acción y con qué monto— **no se calcula en el código revisado**: llega como dato (tipo de acción, `amount`, `delay`, `callAmount`, `minBet`/`maxBet`) desde el servidor del juego, desde el servidor de control CC, o desde el cliente local que habla con ellos. Lo que sí hay en local es evaluación de *presentación* (mostrar la mano, el bote o las odds que el servidor ya calculó) y reglas de *ejecución* (si el monto a igualar es 0, check; si no, fold, según la pre-apuesta elegida).

**Límite de este veredicto:** se revisaron los tipos/clases relevantes para la pregunta (listados abajo), no los 8.422 tipos .NET ni las 49.325 clases DEX. No se puede probar la ausencia absoluta en todo el paquete con lectura estática; lo que se afirma es que **en todos los puntos de entrada de decisión inspeccionados la acción viene dada desde fuera**, y que no apareció ningún evaluador de mano, rango, bote u odds en esos puntos. Las cadenas de `HHMain` están ofuscadas con Paranoid (`Deobfuscator.app.Release.getString(-1587…L)`), así que los nombres de clase/método del juego objetivo no se leen en claro; la estructura (qué hook hace qué) sí es legible.

## Herramientas y comandos usados

| Herramienta | Uso en este informe |
|---|---|
| ilspycmd 8.2.0.7535 (`~/.dotnet/tools/ilspycmd`, `DOTNET_ROLL_FORWARD=LatestMajor`) | Decompilación de tipos .NET de `CodeLib.dll`, `Assembly-CSharpIDN/GG/QQ.dll` |
| JADX 1.5.7 (`~/workspace/apk_lab/tools/jadx/bin/jadx --single-class`) | Decompilación puntual de clases DEX (una clase por llamada, nunca el APK completo) |
| Androguard 4.1.4 (venv) + `strings` / `grep` | Firmas DEX, listas de clases y barrido de cadenas en los 16 `classes*.dex` |
| Listas ya existentes | `~/workspace/apk_lab/output/analysis/types_*.txt`, `dex_classes.txt`, `dex_hhpoker.txt`, `dex_deep.txt`, `dex_bridge.txt` |

Artefactos nuevos de este informe (copias de los decompilados usados, sin tocar los del addendum):

- `~/workspace/apk_lab/output/analysis/decision/ilspy/`: `DWPokerHoldemApplication.cs` (1.937 líneas), `DWPokerHoldemNetworkController2X.cs` (1.295 líneas), `AnyHelper_IDN.cs`, `AnyHelper2.cs`, `AnyHelper_GG.cs`, `AnyHelper_QQ.cs`
- `~/workspace/apk_lab/output/analysis/decision/jadx/`: `HHMain.java`, `PPPMain.java`, `ModGameManager.java`, `MyService.java`, `CCServerController.java`, `CCBroadcastReceiver.java`, `CCPackage.java`, `a888BroadcastReceiver.java`, `PPPGameConnector.java`, `WSPppServer.java`

---

## 1. Procesamiento de jugadas, turnos y acciones (.NET)

### 1.1. Estado de jugada en Hold'em: solo datos, sin decidir

**`CodeLib.Controller.Games.PokerHoldem.Model.DWPokerHoldemModel`** (`CodeLib.dll`) — campos de estado, todos asignados desde respuestas del servidor (ver §1.3):

| Campo | Tipo | Origen / uso |
|---|---|---|
| `gameNo`, `tableName`, `maxPlayer` | `int` / `string` | De `g_getinfo` |
| `anteBlind`, `smallBlind`, `bigBlind`, `minBuy`, `maxBuy` | `double` | De `g_getinfo` |
| `seats` | `List<DWPokerHoldemSeatModel>` | De `g_getinfo` (`players`) |
| `pots` | `List<double>` | De `g_makepot` / `UpdatePot` |
| `totalPot`, `currentPotAmount` | `double` | Acumulados locales al mostrar el bote |
| `callChips`, `minRaiseChips`, `maxRaiseChips`, `prebetCallAmount`, `raisedChipAmount` | `double` | De `g_betoption` (ver `BetOption`) |
| `balance` | `double` | De `g_balance` |
| `timer` | `float` | De `g_betturn` |
| `IsGameRunning` | `bool` | Estado local |
| `IsMyTurn` | propiedad `bool` | Lee `seats[i].IsMe → seats[i].isTurn`; su `set` solo pone `isTurn` |
| `MeStatus` / `MeChips` / `MeCallChips` | propiedad | Leen el asiento propio (`IsMe`) |

Métodos del modelo: `SetPot(int potId, double)`, `UpdatePot(int potId, double)`, `ClearPots()` — solo mantienen la lista `pots`. **No hay ningún método `Evaluate`, `GetHandRank`, `CalcOdds` ni similar en este modelo.**

**`CodeLib.Controller.Games.PokerHoldem.Model.DWPokerHoldemSeatModel`** (ya decompilado en el informe profundo):

- `StatusEnum`: `None, Empty, Waiting, Playing, SB, BB, Ante, Check, Call, Bet, Raise, AllIn, Fold, Win, Lose` — es un **estado que se recibe**, no una decisión: lo asigna `PlayerAct(StatusEnum, seatNo, amount)` cuando llega `g_act`.
- Campos: `seatNo`, `userId`, `userName`, `avatar`, `chips`, `callChips`, `balance`, `isTurn`, `status`, `dealHoles: List<STCardData>`.
- Métodos: `AddHole(STCardData)`, `ClearHoles()`, `ToString()` — solo guardan cartas.

**`CodeLib.Comparers.DWPokerHoldemComparer` / `DWPokerOmahaComparer` / `DWAllInPokerComparer`:** no evalúan manos. `Compare(object x, object y)` ordena **mesas del lobby** (`DWListTableResponse.DWPokerHoldemTableInfo`) por `Option.Name` (`TableName`), `Option.Bet` (`MinBuy`), `Option.Blind` (`SmallBlind`) o `PlayingPlayerCount`. Es ordenación de lista, no estrategia.

**`DWPokerHoldemRaiseOptionView`:** es UI de apuesta. Campos `inputChips` (`InputField`), `slider`, botones `nodeMin`, `nodeAllIn`, `nodePot`, `nodeHalfPot`, `nodeThreeQuarterPot`, `submitButton`, `closeButton`, `addition`, `subtraction`; campos `chips`, `pot`, `minchips`, `maxchips`. Sus `onClick` llaman a `OnChoiceValueOfChips("Min"|"Max"|"Pot"|"1/2"|"3/4"|"Addition"|"Subtraction")` y `OnClickedConfirmRaise()` / `OnClickedExitRaise()`. Los valores Min/Pot/½/¾ son atajos de UI sobre el bote y los límites que dio el servidor; no hay cálculo de estrategia.

### 1.2. Las acciones nacen de clics UI o de pre-apuestas, y se envían tal cual

**`CodeLib.Controller.Games.PokerHoldem.DWPokerHoldemApplication`** (`decision/ilspy/DWPokerHoldemApplication.cs`, 1.937 líneas). Constantes de notificación (origen: clics en la vista):

| Constante | Valor |
|---|---|
| `NOTIFY_ACTION_CHECK_OR_CALL_CLICKED` | `"action.CheckOrCall@click"` |
| `NOTIFY_ACTION_RAISE_CLICKED` | `"action.Raise@click"` |
| `NOTIFY_ACTION_FOLD_CLICKED` | `"action.Fold@click"` |
| `NOTIFY_ACTION_RAISE_CONFIRMED` | `"action.RaiseOption@confirmed"` |
| `NOTIFY_PREBET_CHECK_OR_FOLD` / `NOTIFY_PREBET_CHECK` / `NOTIFY_PREBET_CALL_ANY` / `NOTIFY_PREBET_CALL` | `"preAction.CheckOrFold@change"`, `"preAction.Check@change"`, `"preAction.CallAny@change"`, `"preAction.Call@change"` |

`OnNotification(string p_event, object p_target, params object[] p_data)` despacha por clic:

- `"action.CheckOrCall@click"` → `CheckOrCall()`
- `"action.RaiseOption@confirmed"` → `BetOrRaise((double)p_data[0])`
- `"action.Fold@click"` → `Fold()`

Definiciones (todas terminan en `NetworkController.Send*`, sin evaluar nada):

```csharp
protected void CheckOrCall()
{
    AnyHelper.getInstance().sendLog(2, "CheckOrCall0", (object)null);
    View.ActiveActionBG = false;
    View.doSetActionLoadingTime();
    NetworkController.SendCheckOrCall(Mathf.FloorToInt((float)Model.callChips));
}
public void BetOrRaise(double _amount)
{
    AnyHelper.getInstance().sendLog(2, "BetOrRaise0", (object)null);
    View.ActiveActionBG = false;
    View.doSetActionLoadingTime();
    NetworkController.SendBetOrRaise(_amount);
}
public void Fold()
{
    AnyHelper.getInstance().sendLog(2, "Fold0", (object)null);
    View.ActiveActionBG = false;
    View.doSetActionLoadingTime();
    NetworkController.SendFold();
}
```

Nótese: `CheckOrCall()` no decide entre check y call: usa `Model.callChips`, que es el monto a igualar que el servidor envió en `g_betoption`. Si es 0, el servidor lo interpreta como check; si no, como call. La "decisión" es del servidor.

**La única automatización local en este controlador es la pre-apuesta** (`BetOption`, §1.2): el usuario elige antes una acción en UI (`View.IsPrebetChecked`, `View.PrebetAction`) y, cuando llega `g_betoption`, se ejecuta sola con una regla trivial sobre `Model.callChips`:

```csharp
public void BetOption(DWPokerHoldemSeatModel.StatusEnum state, double chips,
    double callAmount = 0.0, double minRaise = 0.0, double maxRaise = 0.0)
{
    Model.callChips = callAmount; Model.minRaiseChips = minRaise; Model.maxRaiseChips = maxRaise;
    if (View.IsPrebetChecked)
    {
        switch (View.PrebetAction)
        {
            case "preAction.Call@change":
                if (Floor(Model.callChips) == Model.raisedChipAmount - Model.MeCallChips)
                    NetworkController.SendCheckOrCall(Floor(Model.callChips));
                break;
            case "preAction.CallAny@change":
                NetworkController.SendCheckOrCall(Floor(Model.callChips));
                break;
            case "preAction.CheckOrFold@change":
                if (Floor(Model.callChips) == 0) NetworkController.SendCheckOrCall(0.0);
                else NetworkController.SendFold();
                break;
            case "preAction.Check@change":
                if (Floor(Model.callChips) == 0) NetworkController.SendCheckOrCall(0.0);
                break;
        }
        View.PrebetResetAction();
    }
    UpdatePlayerMeAction();
    View.BetOption(state, chips, callAmount, minRaise, maxRaise, Model.totalPot + Model.currentPotAmount);
}
```

Es automatización de una elección previa del usuario (check/call/fold según si hay que igualar algo), **no** evaluación de mano, bote o rivales. No hay lectura de `dealHoles`, ni de cartas comunitarias, ni de odds en esta rama.

**Timeout sin acción automática:** `StartTimeOutAction(float time)` / `SetActionTimeOut(float time)` solo esperan y al final hacen `View.ActiveActionGroup = false`. No envían fold ni check al expirar. `UpdatePlayerMeAction()` solo activa/desactiva grupos de botones según `Model.IsMyTurn`, `Model.MeStatus` (`Fold`/`AllIn`/`Waiting`) y `ConnectionType`.

**`PlayerAct(DWPokerHoldemSeatModel.StatusEnum act, int seatNo, double amount = 0.0)`** actualiza el asiento y la vista cuando el servidor comunica que alguien actuó. `ShowWinner` / `ShowDefaultWinner` / `doFoldPotCollectAndWinner(seatId, winAmount, feeAmount)` y `doFoldPotCollectAndWinner2X(...)` son animaciones de recogida del bote (`MakePot(potId, 0.0)`, `Model.UpdatePot(potId, 0.0)`, `View.GetPot(potId).ChangeAmount(0.0, false)`) con los importes que dio el servidor. `ShowCommunityCard`, `ShowFlopCards`, `ShowTurnCard`, `ShowRiverCard`, `ShowMeHoleCards`, `ShowPlayerHoleCards` solo pintan cartas recibidas.

### 1.3. El servidor resuelve el juego: `DWPokerHoldemNetworkController2X.OnExtensionResponse`

**`Dewa.Games.PokerHoldem.Network.DWPokerHoldemNetworkController2X`** (`decision/ilspy/DWPokerHoldemNetworkController2X.cs`, 1.295 líneas). Interfaz `DWPokerHoldemControllerInterface`: `Joined()`, `SendCheckBalance()`, `SendTakeSeat(int seatNo, double buyIn)`, `SendQuickBuyIn(double)`, `SendTopUp(double)`, `SendStandUp()`, `SendCheckOrCall(double)`, `SendBetOrRaise(double)`, `SendFold()`, `SendBuyJackpot(double)`, `SendUnBuyJackpot()`, `SendChat(string)`, `GoToLobby()`, `Ping()`.

`OnExtensionResponse(string cmd, SFSRoom room, SFSObject data, long packetId)` es un `switch (cmd)` puramente reactivo; cada caso lee `data` (`errorCode`, `errorMessage`, `data`) y llama a un `On*` que actualiza modelo/vista:

| `cmd` (servidor → cliente) | Handler | Qué hace |
|---|---|---|
| `g_getinfo` | `OnGetInfo` | Lee `tableName`, `betTime`, `maxPlayer`, `gameNo`, `chatEnabled`, `jackpotEnabled`, `minBuy`/`maxBuy`, `bigBlind`/`smallBlind`/`anteBlind`, `dealerBtn`, `players[]` (`userId`, `nickName`, `avatar`, `state`, `seatNo`, `buyIn`, `betAmount`, `buyJackpot`, `balance`, `cards[]`, `avatarFrame`), `pots[]`, `jackpotPrizeList`, `jackpotPayout` (`straightFlush`, `fullHouse`, `superRoyalFlush`, `royalFlush`, `fourOfKind`) |
| `g_balance` | `OnBalanceUpdate` | `balance` |
| `g_sit` / `g_standup` / `g_buyin` / `g_asktopup` / `g_topup` | `OnTakeSeat` / `OnStandUp` / `OnBuyInUpdate` / `OnBuyBack` / `OnBuyBackSuccess` | Asientos y saldo |
| `g_clear` / `g_startgame` | `OnClearHand` / `OnStartHand` | Limpieza / inicio de mano |
| `g_dealtcard` | `OnCommunityCardUpdate` | `communityCards[]` → `ShowCommunityCard(ConvertCardFromCodes(...))`, `ClearPlayersCall()` |
| `g_act` | `OnAct` | Lee `act`, `seatNo`, `amount`, `userId`, `actName`, `abnormal`; `GetPlayerStatus(act)` → `Controller.PlayerAct(...)` |
| `g_betturn` | `OnBetTurn` | Lee `seatNo`, `userId`; `ClearCurrentTurn()`; `Controller.MakeTurn(seatNo)` |
| `g_makepot` | `OnMakePot` | Bote |
| `g_dealhole` | `OnDealHole` | Cartas propias |
| `g_betoption` | `OnBetOption` | Lee `option`, `optionName`, `callAmount`, `minBet`, `maxBet`; `GetActOption(option)` → `Controller.BetOption(actOption, Model.MeChips, callAmount, minBet, maxBet)` |
| `g_showdown` | `OnShowDown` | Resultado |
| `g_handvalue` | `OnHandeValueUpdate` | Lee `handName`, `handResult[]`, `handType`, `handUsed[]` → `Controller.UpdateCardRankProgress(handType, ConvertCardFromCodes(handResult))` — **el valor de la mano viene calculado del servidor** |
| `g_winodds` | `OnWinOdds` | Lee por jugador `drawOdds`, `loseOdds`, `winOdds` → `Controller.SetPlayerWinOdds(seatNo, drawOdds, loseOdds, winOdds)` — **las odds vienen calculadas del servidor** |
| `g_chat` / `g_runningtext` / `g_dealerbuttonchange` / `g_emoji` / `g_finishgame` / `g_getroomlist` / `g_askquickbuyin` / `g_preferences` / `g_useframe` / `g_buyjackpot*` / `g_winjackpot` / `g_updateglobaljackpot` | `OnChatMessage`, etc. | Chat, dealer, jackpot, sala |
| `joinRoomByTableId` | `OnJoinRoomByTableId` | Unión a mesa |

Envío (cliente → servidor), con códigos de acción de una sola letra, sin evaluación:

```csharp
public void SendCheckOrCall(double amount) // SendCheckOrCall2
    => Send(SmartFox2XRequest.Create("g_act",
        SmartFoxDataExtension.Append(new SFSObject(), "act", "c")
            .Append("callAmount", Convert.ToInt32(amount))));
public void SendBetOrRaise(double amount) // SendBetOrRaise2
    => Send(SmartFox2XRequest.Create("g_act",
        SmartFoxDataExtension.Append(new SFSObject(), "act", "r")
            .Append("callAmount", Convert.ToInt32(amount))));
public void SendFold() // SendFold2
    => Send(SmartFox2XRequest.Create("g_act",
        SmartFoxDataExtension.Append(new SFSObject(), "act", "f")));
public void SendTakeSeat(int seatNo, double buyIn)
    => Send(SmartFox2XRequest.Create("g_sit",
        SmartFoxDataExtension.Append(new SFSObject(), "seatNo", seatNo)
            .Append("buyIn", Convert.ToInt32(buyIn))));
public void SendStandUp() => Send(SmartFox2XRequest.Create("g_standup"));
```

Cada `Send*` registra además `AnyHelper.getInstance().sendLog(2, "SendFold2" / "SendCheckOrCall2" / "SendBetOrRaise2", null)` — telemetría hacia el canal local 8852 (§2.4), no decisión.

**No verificado en este pase:** los controladores de red de Omaha y All-In (`DWPokerOmahaNetworkController2X`, `DWPokerAllInNetworkController2X`) no se decompilaron aquí; por analogía de los `*LobbyController2X` (idénticos salvo `joinRoomByTableId`) se espera el mismo patrón, pero queda como no confirmado.

### 1.4. Gostop: despacho de comandos del servidor, no estrategia de póker

**`GostopCommands`** (`Assembly-CSharpQQ.dll`): `IProcSvrCmdStrategy` es una sola interfaz, `void DoProcCmd(string[] param)`. `CmdContext` tiene un `Dictionary<ServerCommand, IProcSvrCmdStrategy> s` estático que registra una estrategia por comando, y `DoProcCmd(string cmd)` hace `cmd.Split('|')`, `Enum.Parse(typeof(ServerCommand), array[0])` y despacha a `s[key].DoProcCmd(array)`.

`ServerCommand` (enum, en orden): `GostopUnknownCmd = -1, GostopHost, GostopJackpot, GostopRoomMasterInfo, GostopRoomMasterGameStartRequest, GostopRoomNumber, GostopMoney, GostopAnteMoney, GostopSeatInformation, GostopDecideBoss, GostopOpenBossCard, GostopNewGame, GostopPlayerCard, GostopPlayerCardCount, GostopPlayerTurn, GostopBind9Card, GostopAddOpenCard, GostopDeleteOpenCard, GostopPlayerGetCard, GostopChat, GostopMessage, GostopMessageClear, GostopClear, GostopMission, GostopPlayerStatus, GostopResult, GostopExit, GostopGameGiveupInfo, GostopSound, GostopNotice, GostopMadeEventPrize, GostopMadeEventResult, GostopTargetEventResultGostop, GostopTargetEventResultEffect, GostopUserNotice`.

Muestras de `DoProcCmd` (todas leen `param[]` y actualizan `GostopRoomManager.instance` / UI):

| Estrategia | Qué hace |
|---|---|
| `GostopPlayerTurnStrategy` | `g.GetPlayerIndex(param[1])`; `g.turnCounter.Count(playerIndex)`; `g.turnInfo.playerIdx`, `turnStartTime = Time.time`, `cardState = param[2]`, `selectEnable = true`; si es el jugador 0: `ResetPlayer0HandCard`, `ShowGiveup` si `giveupInfo.loseMoney != 0 && leftTurn > 0`, `PlaySound("GS_MY_TURN")`, `SetCardOpenTimer`, `ChGameState(GameState.Player0Turn)`; si no: `ChGameState(GameState.Player1Turn)`; `SetTurnMarker`; `EvaluateMission(playerIdx)` |
| `GostopResultStrategy` | `GetPlayerIndex(param[1])`; `ChGameState(GameState.GameResult)`; parsea `param[2]` (resultado), `param[3]`, y las cadenas de puntuación `param[5]`/`param[6]` por pares de caracteres contra `GostopScoreRecord` / `GostopMultipleRecord` para componer el texto de resultado |
| `GostopMoneyStrategy` | `g.Player[playerIndex].Money = ulong.Parse(param[2])`; `g.SetPlayerInfo(playerIndex)` |
| `GostopPlayerStatusStrategy` | Lee `param[2..7]` en `InfoPlayerScoreStatus[playerIndex]` (`CountGo`, `Broke`, `CountMix`, `Score`, `OpenCardCount`, `Penalties[]` por carácter) y `UpdatePlayerScoreStatus` |
| `GostopDecideBossStrategy` | `ChGameState(GameState.BossElectionStart)`; reparte 10 cartas de jefe en `BossCards` con `AddDealCard` |
| `GostopStrategy` (base) | `DoProcCmd` vacío |

Conclusión: pese al nombre, las `*Strategy` son **handlers de comandos del servidor** (turno, dinero, resultado, estado), no evaluadores de jugada. `EvaluateMission` es una comprobación de misión (cartas de misión) dentro del turno, no una decisión de acción. No hay fold/call/bet en Gostop: es otro juego (Go-Stop coreano) y su "turno" es mostrar/activar cartas.

---

## 2. Lógica local / automatización en DEX y .NET

### 2.1. `HHMain`: interceptar, desencriptar, recolectar, filtrar — no decidir

**`com.example.hhpokerx.xp.master.HHMain`** (`extends AppLoader`, `decision/jadx/HHMain.java`, 656 líneas). Campos: `mCmdParser` (`MainCmdParser`), `mGameManager` (`ModGameManager`), `mSpoofer` (`Spoofer`), `mSpooferAdv` (`SpooferAdv`), `broadcastReceiver` (`HHBroadcastReceiver`), `profile` (`JSONObject`), `tableActivity` (static), `forEmu = true`, `isScanLobbyFinished`, y listas `EXCLUDED_CMDS`, `CMD_WITHOUT_KEY`, `NON_PROCESS_CMDS` (cadenas ofuscadas con `Deobfuscator.app.Release.getString(...)`, ilegibles en claro). Constructor: crea `ModGameManager`, `HHBroadcastReceiver`, `MainCmdParser`, llama a `hookGps()`, `hookDomainAndPrefs()`, `hookver1()` (emulador) o `hookver2()`, y `Spoofer.spoof()` o `SpooferAdv`.

| Método | Qué hace (según decompilado) |
|---|---|
| `processBeforeSend()` / `processBeforeSend2()` | `XposedHelpers.findAndHookMethod(...)` sobre el envío del juego: si no hay VPN (`Utils.isVpnPresent(_proxy)`) llama a `quit()`; extrae `TEXAS_CMD` y el cuerpo del paquete, lo desencripta con `decryptBody`/`decryptBody2`, y llama a `mGameManager.collectDataHandler(cmd, bytes, "send", seqNo, time, now)`; si `cmd == TEXAS_CMD.Cmd_CSSitDown`, reescribe la petición con `RoomListFilter.getFilteredSitdownRequest(...)` |
| `proceeAfterReceive()` / `proceeAfterReceive2()` [sic] | Hook sobre la recepción (`byte[]`): `Package.parseFrom(args[0])`, `decryptBody`, `mGameManager.collectDataHandler(cmd, bytes, "receive", ...)`; si `cmd == TEXAS_CMD.Cmd_SCGetFrontPageInfoV4Rsp`, sustituye el cuerpo por `RoomListFilter.getFilteredList(...)` (filtrado de salas) reescribiendo `args[0]` |
| `processGameLog()` / `processGameLog2()` | Hook que solo registra `gameLo.info(args[0].toString())` |
| `decryptBody(Object, String, String)` / `decryptBody2(...)` | Desencripta el cuerpo con la clase de cripto del juego y `getKey()` (vía `CCDataUtils`); respeta `EXCLUDED_CMDS` y `NON_PROCESS_CMDS` |
| `hookGps()` / `hookLocation()` | Reemplaza la latitud/longitud del juego por `mGameManager.getGameInfo().getGps_lat()/getGps_lon()`; registra la actividad visible en `HHMain.location` |
| `hookDomainAndPrefs()` | Reemplaza el dominio devuelto por el juego por `HHMain._domain`; guarda el pid en `mGameManager.getGameInfo().setPid(...)` |
| `hookSysLibLoad(...)` | Intercepta `System.load`/`loadLibrary` y carga bibliotecas concretas del juego |
| `hookver1()` / `hookver2()` | `processBeforeSend + proceeAfterReceive + processGameLog + hookLocation + SpoofEmu.spoof + SpoofVersion.spoof` (v1) / variantes v2 con `preventLoginCrash()` |
| `loadLibs()`, `dumpProtoDesc(ClassLoader)`, `lookAtDecryptArrayData()`, `disableXGPush()` / `restoreXGPush()`, `preventExitCrash()` / `preventLoginCrash()`, `getRoomName()`, `quit()` | Carga de libs, volcado de descriptores protobuf a fichero, registro, supresión de push, captura de la actividad de mesa (`tableActivity`), salida del proceso |

**No hay en `HHMain` ninguna evaluación de mano, bote, apuestas o turno para elegir una acción.** Su única "decisión" es de filtrado/transporte: qué comandos se procesan (`EXCLUDED_CMDS`/`NON_PROCESS_CMDS`), qué salas se muestran (`RoomListFilter`), si hay VPN o no (`quit()`), y qué GPS/dominio/dispositivo se finge (`Spoofer`, `SpoofEmu`, `SpoofVersion`).

### 2.2. `ModGameManager`: el traductor de órdenes externas a paquetes del juego

**`com.example.hhpokerx.xp.master.ModGameManager`** (`decision/jadx/ModGameManager.java`, 880 líneas). Campos: `gameInfo` (`ActiveGameInfo`), `isValidAction = false`, `storedPkgs`, `cTexasCmd`.

| Método | Qué hace |
|---|---|
| `collectDataHandler(String cmd, byte[] data, String dir, long seq, long t1, long t2)` | Parsea el protobuf con la clase del juego (`getGameClassByName(cmd)`), lo serializa a JSON con `gson`, arma una cadena con fecha, `pid`, `uuid`, `cmd`, `base64_encodeS(data)`, el JSON y `HHMain.location`, la pasa por un handler por comando (clase `…<Cmd>…` resuelta por reflexión, si existe) y la envía con `sendData(str3)`; además `gameInfo.handlePackage(cmd, data)` actualiza el estado local |
| `sendData(String)` | `Session.sendTraffic(str)` (§3) |
| `gameTcpAction(Object cmd, byte[] data)` / `gameHttpAction(...)` / `gameOtherAction(...)` | Inyectan un paquete ya construido en el envío TCP/HTTP del juego (vía reflexión sobre sus clases de red) |
| `makePackage(Object, byte[])` | Construye un paquete del juego con `uuid` |
| `game_action(String json)` | **Punto de entrada de acción externa** (ver abajo) |
| `sit_down`, `enter_room2`, `ofc_sit_down`, `ofc_enter_room`, `get_game_info`, `get_hand_history`, `get_all_poker_history`, `balance`, `login`, `goto_lobby`, `leave_room`, `standup`, `chat_message`, `buyin`, `ofc_buy_in`, `insurance_action`, `scan_lobby`, `scan_club`, `traffic_cmd_tcp/http`, `set_gps`, `set_phone_details`, `setCode`, `uploadCode`, `apply_LeagueCreditCoin`, `get_user_info_v4`, `get_my_clubs_info_v2`, `send_message`, `voice_message` | Métodos públicos que toman un JSON (`String`) y construyen la petición correspondiente del juego. Son la API de control local: cada uno recibe los parámetros ya decididos |

`game_action(String str)` — el flujo completo, sin evaluar nada:

```java
public void game_action(String str) {
    RequestData.RequestDataGameAction a =
        (RequestData.RequestDataGameAction) this.gson.fromJson(str, RequestData.RequestDataGameAction.class);
    this.isValidAction = true;
    Object cmd = getCmdByName(<"Cmd_CSGameAction" ofuscado>);
    CSGameAction.Builder b = CSGameAction.newBuilder();
    b.setUuid(a.Uuid);
    // a.action es una cadena; el switch es por hashCode (cadenas ofuscadas)
    switch (hash(a.action)) {
        case …: b.setEGameActType(GAME_ACT_TYPE.GAME_ACT_TYPE_FOLD);   break;
        case …: b.setEGameActType(GAME_ACT_TYPE.GAME_ACT_TYPE_CALL);   break;
        case …: b.setEGameActType(GAME_ACT_TYPE.GAME_ACT_TYPE_BET);    break;
        case …: b.setEGameActType(GAME_ACT_TYPE.GAME_ACT_TYPE_CHECK);  break;
        case …: b.setEGameActType(GAME_ACT_TYPE.GAME_ACT_TYPE_RAISE);  break;
        case …: b.setEGameActType(GAME_ACT_TYPE.GAME_ACT_TYPE_ALLIN);  break;
    }
    b.setLStacks(a.stacks);
    b.setLRoomID(this.gameInfo.getEnterGameRoomRsp().getLGameRoomID());
    b.setLBettingID(this.gameInfo.getBettingId());
    gameTcpAction(cmd, b.build().toByteArray());
}
```

`RequestData$RequestDataGameAction` tiene solo tres campos: `long Uuid`, `String action`, `long stacks`. La acción y el monto llegan en el JSON; el código solo traduce la cadena a `GAME_ACT_TYPE_*` y la inyecta en el TCP del juego. **Quién llama a `game_action` no se localizó en este pase** (no aparece un llamador directo en las listas DEX muestreadas; el método es público y sigue el mismo patrón JSON que `sit_down`, `enter_room2`, etc., que son puntos de entrada del cliente local/CC). Queda como no confirmado (§4).

### 2.3. `PPPMain`: proxy MITM, captcha automático y "run it twice" predefinido

**`com.example.hhpokerx.xp.ppp.PPPMain`** (`extends AppLoader`, `decision/jadx/PPPMain.java`, 398 líneas). Campos: `proxy` (`PPPMITMProxy`, static), `wss` (`WSPppServer`), `gameConnector` (`PPPGameConnector`, puerto 18999), `gameData` (`pppGameData`, static: `uuid`, `tableId`, `ip`, `gps_lat`/`gps_lon`, `spoof_gps_lat`/`spoof_gps_lon`, `riskPoolId`, `riskFromUid`), `disabledRowsList` / `notRecommendedRowsList` (static), `serverCount = 4000`, `working_mode`, `PREF_LAST_IP` / `PREF_LAST_PORT` / `PREF_IS_VALID_SERVER`.

| Método | Qué hace |
|---|---|
| Constructor | `new PPPGameConnector(18999, ...)`, `new WSPppServer(new InetSocketAddress(<host ofuscado>, 16633), ...)` y `wss.start()`; `requestIpAndGps()` (HTTP GET a `getIpCheckUrl()` — URL ofuscada — y guarda `ip`, `gps_lat`, `gps_lon` en `gameData`) |
| `startProxy(String ip, String port)` | Crea `new PPPMITMProxy(4000, ip, port, RoomType.PPPoker, ...)` o `repoint(ip, port)`; guarda último servidor en prefs |
| `onClientRequest(PPPPackage)` | `pkgsLo.info(toLogString())`; `Session.sendTraffic(logString)`; guarda `tableId` y `uuid` en `gameData`; **si la mesa está en `disabledRowsList`, devuelve `null`** (bloquea el paquete) |
| `onServerResponse(PPPPackage)` | `Session.sendTraffic(logString)`; si es el proto de captcha → `sendCaptcha(pkg)` y devuelve `null` (lo consume); si es `RunItMultiTimes*` y `working_mode > 1`, guarda `riskPoolId`/`riskFromUid` y devuelve `null`; si es el proto de sala de club → `processClubRoomRSP(pkg)`; si no, devuelve el paquete tal cual |
| `sendCaptcha(PPPPackage)` | **Automatización local (captcha, no póker):** lee `ShowCaptchaRSP.getType()`; tras un retardo aleatorio de 0–2 s (`new Random().nextInt(3)`), construye `CaptchaREQ`: tipo 0 copia `slideParameter`, tipo 1 copia `iconParameterList`, tipo 2 **suma** `numParameterList` (`stream().mapToInt(...).sum()`) y lo pone en `numParameter`; lo envía con `proxy.sendPkgToServer(new PPPPackage(<proto CaptchaREQ ofuscado>, bytes, gameData.tableId))` |
| `sendMultiTimes(PPPPackage)` | **Acción predefinida:** ante `RunItMultiTimesPush`, espera un tiempo aleatorio (`timeLeft - 10` s) y envía `RunItMultiTimesREQ` con `setUid(gameData.uuid).setTimes(2)` — el "2" es fijo, no se calcula a partir de la mano |
| `processClubRoomRSP(PPPPackage)` | Reescribe los nombres de las salas de club añadiendo la fecha o un prefijo según estén en `disabledRowsList` / `notRecommendedRowsList` |
| `getRoomType()` | `PPPMITMProxy.RoomType.PPPoker` |

No hay evaluación de cartas, bote o turno en `PPPMain`. Sus automatismos son: resolver el captcha con sus propios parámetros, pedir correr la mano dos veces con un valor fijo, y bloquear/renombrar mesas de listas.

**`PPPGameConnector`** (puerto 18999, `NettyServer`): `sendMessage(String)` → `server.sendToAll(str)`; `onServerMessageReceived(String)` solo registra `Utils.base64_decodeS(str)`. Es un canal local de difusión, no un decisor.

**`WSPppServer`** (puerto 16633, `WebSocketServer`): `onOpen` guarda `clientConn` y envía el GPS (`{"type":"gps","lat":…,"lon":…}`); `onMessage` procesa `[PPP_SCENE]::…` (actualiza `PPPMain.mLocation`: `Lobby`/`Club`/`Table`) y JSON con `gserver_ip`/`gserver_port` o `standby_server` para arrancar el proxy con `main.startProxy(ip, port)` (ignora `127.0.0.1`/`localhost` y usa el primer `standby_server` no local). Es el canal por el que el cliente local le dice al módulo a qué servidor del juego conectarse.

### 2.4. El puente .NET: `AnyHelper` — órdenes por TCP local 127.0.0.1:8852

**`ModIDN.AnyHelper`** (`Assembly-CSharpIDN.dll`, `decision/ilspy/AnyHelper_IDN.cs`, 355 líneas) — el mismo patrón existe en `Mod.AnyHelper` (`Assembly-CSharpGG.dll` y `Assembly-CSharpQQ.dll`), todos contra el mismo puerto:

```csharp
private TcpClient socketConnection;
private Thread clientReceiveThread;
public ISmartfoxInterface i;
public AnyHelper() { ConnectToTcpServer(); }
private void ConnectToTcpServer()
{
    socketConnection = new TcpClient(AddressFamily.InterNetwork);
    socketConnection.Connect("127.0.0.1", 8852);
    clientReceiveThread = new Thread(ListenForData); clientReceiveThread.IsBackground = true; clientReceiveThread.Start();
}
private void ListenForData() { while (true) { /* lee del NetworkStream y llama a ProcessMessage(string) */ } }
public void sendLog(int direction, string packetId, object packetData = null)
    => sendLog(direction, packetId, JsonMapper.ToJson(packetData)); // o "{}"
private void SendPing() => SendMessage("{\"cmd\":\"ping\"}");
```

`sendLog(int direction, string packetId, string packetData)` envía `{"PacketDirection":"…", "PacketId":"…", "PacketData":…}` por ese TCP. Por eso `DWPokerHoldemApplication` y `DWPokerHoldemNetworkController2X` llaman a `AnyHelper.getInstance().sendLog(2, "Fold0"/"BetOrRaise0"/"SendFold2"/…, null)`: es **telemetría de acciones hacia el cliente local**, no decisión.

`ProcessMessage(string message)` (IDN) — **traductor de órdenes a `g_act`**, sin evaluar nada:

```csharp
private void ProcessMessage(string message)
{
    if (!message.StartsWith("CodeLib")) return;
    string[] array = message.Split(':');
    if (array[1] == "BET" || array[1] == "RAISE")
        i.Send(SmartFox2XRequest.Create("g_act", Append(new SFSObject(), "act", "r")
            .Append("callAmount", Convert.ToInt32(array[2]))));
    else if (array[1] == "CHECK" || array[1] == "CALL")
        i.Send(SmartFox2XRequest.Create("g_act", Append(new SFSObject(), "act", "c")
            .Append("callAmount", Convert.ToInt32(array[2]))));
    else if (array[1] == "FOLD")
        i.Send(SmartFox2XRequest.Create("g_act", Append(new SFSObject(), "act", "f")));
    else if (array[1] == "BUYIN")
        i.Send(SmartFox2XRequest.Create("g_sit", Append(...,"seatNo", array[2]).Append("buyIn", array[3])));
    else if (array[1] == "QUICKBUY")  i.Send(Create("g_quickbuyin", ... "buyIn", array[2]));
    else if (array[1] == "TOPUP")     i.Send(Create("g_topup", ... "buyIn", array[2]));
    else if (array[1] == "STANDUP")   i.Send(Create("g_standup", new SFSObject()));
    else if (array[1] == "GETROOMLIST") i.Send(Create("g_getroomlist", new SFSObject()));
    else if (array[1] == "EXIT")      /* CLRSharp: ModCodeLib.AnyHelper2.exit() */
    else if (array[1] == "REFRESH")   /* CLRSharp: ModCodeLib.AnyHelper2.refresh() */
    else if (array[1] == "OPENTABLE") /* CLRSharp: ModCodeLib.AnyHelper2.openTable(int array[2]) */
    else if (array[1] == "CHANGEROOM")/* CLRSharp: ModCodeLib.AnyHelper2.changeRoom(int array[2]) */
}
```

Protocolo exacto (texto, separado por `:`): `CodeLib:BET:<monto>`, `CodeLib:RAISE:<monto>`, `CodeLib:CHECK:<monto>`, `CodeLib:CALL:<monto>`, `CodeLib:FOLD`, `CodeLib:BUYIN:<seatNo>:<buyIn>`, `CodeLib:QUICKBUY:<buyIn>`, `CodeLib:TOPUP:<buyIn>`, `CodeLib:STANDUP`, `CodeLib:GETROOMLIST`, `CodeLib:EXIT`, `CodeLib:REFRESH`, `CodeLib:OPENTABLE:<tableId>`, `CodeLib:CHANGEROOM:<tableId>`. El monto se parsea de la cadena (`Convert.ToInt32(array[2])`); **no se calcula**.

Variantes: en GG, `ProcessMessage` hace `LuaManager.DoLuaString(message, "no_dump")` — el mensaje que llega por 8852 es **código Lua que se ejecuta**; en QQ, `ProcessMessage` hace `SendMessage(message)` (reenvío; el decompilado no muestra una rama de comandos, se marca como tal). Las tres variantes comparten `Connect("127.0.0.1", 8852)`.

**`ModCodeLib.AnyHelper2`** (`CodeLib.dll`, `decision/ilspy/AnyHelper2.cs`): `holdemApplication` (`DWPokerHoldemApplication`), `lobbyController` (`DWLobbyController`); `sendLog(...)` delega en `AnyHelper`; `exit()` → `holdemApplication.RequestExitToLobby()`; `openTable(int tableId)` → `lobbyController.JoinGame(...)` (o la primera mesa si es 0); `refresh()` → `lobbyController.OnRefreshRoomClicked()`; `changeRoom(int tableId)` → `holdemApplication.ChangeRoom(tableId)`. Son ejecutores de órdenes, no decisores.

**Quién escucha en 8852: no localizado.** En los 16 DEX, la cadena `8852` no aparece (`grep` sobre `strings` de todos los dex: 0 resultados), y en las DLLs `AnyHelper` es solo cliente. El servidor de ese TCP local no está en el paquete inspeccionado: es un proceso local externo (el cliente de control en el emulador/host) o un componente no revisado. Queda como no confirmado (§4).

### 2.5. `CCBroadcastReceiver`: la ejecución de órdenes CC, con retardo y con interruptor

**`com.example.hhpokerx.xp.CCBroadcastReceiver`** (`decision/jadx/CCBroadcastReceiver.java`, 295 líneas) — base de todos los `*BroadcastReceiver` por plataforma. Campos: `playActTypes = [CALL, FOLD, BET, RAISE, OFCPUT, CHECK, OFCPUT]` (lista con `OFCPUT` duplicado), `isSemiAutomatic = true`, `delayedActions` (`DelayedActions`), `isActEnabled` (de la preferencia `actions_enabled`, por defecto `true`), `overlay` (`Overlay { boolean on; String msg }`).

Flujo (`onMessage(Context, Intent)` → `onActionReceived`):

1. `onClientMessageReceived(byte[] b)` deserializa `PkgLocal`; si `tag == "cc"`, `CCPackage.deserialize(data)` y emite el intent `pokerx_cc_msg_received`; si `tag == "broadcast"`, construye un intent desde el JSON (`action` + extras).
2. Si `cCPackage.type == 4` (SCAction): `isPlayAction(sCAction.getType())` (¿está en `playActTypes`?); si es jugada, `showMessageAct(...)`; si `!isActsEnabled() && isPlayAction`, registra `"Bot moves disabled …"` y **no ejecuta**; si no, `delayedActions.addAction(new DelayedActions.ActionItem(delay, () -> onActionReceived(...), isPlayAction))` — la acción se ejecuta tras `sCAction.getDelay()` milisegundos.
3. Si `cCPackage.type == 11` (SCSettings): `code == "SETTINGS"` → `allowNoRootApk`, `blocking_overlay` / `blocking_overlay_message` en `overlay`; luego `onSettingsReceived(JSONObject)`.
4. `onActionReceived(...)` en la base solo registra `"Executing action {}"`. Cada plataforma lo sobrescribe.

**`Messages.SCAction`** (protobuf, `com.example.hhpokerx.cc.Messages$SCAction`): campos `getType()` (`ACTION`), `getSubtype()` (`int`), `getAmount()` (`float`), `getArguments()` (`String`, JSON), `getDelay()` (`int`), `getDeviceId()`, `getLifetime()` (`int`), `getMessage()` (`String`). Enum `ACTION` (valores exactos):

| Valor | Acción | Valor | Acción |
|---|---|---|---|
| 0 | `NONE` | 16 | `EXITNEXT` |
| 1 | `BET` | 17 | `AUTHORIZATION` |
| 2 | `CHECK` | 18 | `ENTERCLUB` |
| 3 | `FOLD` | 19 | `SCANTABLES` |
| 4 | `RAISE` | 20 | `OPENTABLE` |
| 5 | `CALL` | 21 | `ROWS_DENIED` |
| 6 | `OFCPUT` | 22 | `TAP_PLAYER` |
| 7 | `INFO` | 23 | `GET_BALANCE` |
| 8 | `INSURANCE` | 24 | `RESTART` |
| 9 | `BUYIN` | 25 | `RETURN_BALANCE` |
| 10 | `SITIN` | 26 | `USER_DATA` |
| 11 | `SITOUT` | 27 | `CHAT_DATA` |
| 12 | `EXIT` | 28 | `CALLTIME` |
| 13 | `HALT` | 29 | `PREFOLD` |
| 14 | `ALERT` | 30 | `CAPTCHA` |
| 15 | `STANDUP` | 31 | `RUN_TWICE` |

La acción (BET/CHECK/FOLD/RAISE/CALL, con `amount`, `subtype`, `delay`, `arguments`) **llega ya decidida** en el `SCAction`; el receptor solo la retrasa y la ejecuta. `PREFOLD` (29) es la contrapartida CC de la pre-apuesta .NET.

**`a888BroadcastReceiver`** (ejemplo concreto de ejecutor, `decision/jadx/a888BroadcastReceiver.java`):

```java
public void onActionReceived(Context ctx, Intent intent, CCPackage pkg, Messages.SCAction a) {
    if (a.getType() == ACTION.EXIT) {
        simulateTap(main.activity, random(29..89), random(33..86));
        // + 2 taps más con postDelayed aleatorio (1500–1800 ms)
        return;
    }
    JSONObject o = new JSONObject();
    o.put("type", a.getType().getNumber());
    o.put("subtype", a.getSubtype());
    o.put("delay", a.getDelay());
    o.put("amount", a.getAmount());
    o.put("arguments", new JSONObject(a.getArguments().isEmpty() ? "{}" : a.getArguments()));
    main.wss.clientConn.send(o.toString()); // al WS local del módulo
}
private void simulateTap(Activity act, float x, float y) {
    MotionEvent down = MotionEvent.obtain(now, now, ACTION_DOWN, x, y, 0);
    act.getWindow().getDecorView().dispatchTouchEvent(down);
    MotionEvent up = MotionEvent.obtain(now, now + 35 + random(0..26), ACTION_UP, x, y, 0);
    act.getWindow().getDecorView().dispatchTouchEvent(up);
}
```

Es decir: o inyecta toques sintéticos (`MotionEvent.obtain` + `dispatchTouchEvent`, con coordenadas y retardos aleatorios) o reenvía el JSON de la acción al WS local (`wss.clientConn.send(...)`). No evalúa la mesa: las coordenadas del caso `EXIT` son aleatorias en rangos fijos, no posiciones de botones calculadas a partir del estado.

Otros receptores siguen el mismo contrato (`onActionReceived(Context, Intent, CCPackage, Messages.SCAction)`): `HHBroadcastReceiver` (con `mGameManager`, `notifyHH`, `onMessageShow`), `PPPBroadcastReceiver`, `QQMain` (`ALLOWED_PACKET_IDS`, `processPacket(JSONObject)`), `WPTHomeMain` (`SendTraffic(JSONObject, String)`), `PokerBossMain` (`SendTraffic`), etc. Sus cuerpos no se decompilaron en este pase salvo `a888`; se marca como no confirmado si alguno evalúa la mesa antes de actuar.

### 2.6. `MyService`: el servicio que une todo

**`com.example.hhpokerx.service.MyService`** (`extends Service`, `decision/jadx/MyService.java`, 658 líneas). Campos: `communicationMethod` (static int), `localServer` (`NetServerLocal`, static), `pingTime`, `inbound`/`outbound` (`AtomicLong`), `ccServer` (`CCServerController`), `daemon` (`Daemon`).

- `onCreate()`: `startForeground(1, notification "PokerX service")`; en un hilo: `shell.su()`; `new NetServerLocal(NetCommon.defaultPort)` → `localServer.start()` (el log dice `"Netty local server started at port 17770"`); lee prefs (`selected_room`, `config`, `daemon`, `cc_transfer_method` → `communicationMethod`, `show_traffic`, `show_ingame_balance`, `use_proxy`); si hay configuración CC válida, `new CCServerController(configArray, context, Rooms.getRoomById(currentRoomNum))`; `startDaemon(prefs daemon)`.
- `startDaemon(int i)`: `DaemonServerUrl.getUrlById(i)` → `new Daemon(this, url).start()`; `isEurope` según la URL.
- `onMessageEvent(CCPackage)`: `Session.sendCCMessage(pkg)` (al servidor local); si `type == 4` (`SCAction`) y `type == ALERT/INFO`, muestra el mensaje en overlay si contiene `call`/`fold`/`bet`/`raise`/`check`/`f:`/`b:`/`d:`/`m:`; `play`/`leave`/`observe` cambian `overlay.setSelectMode(1/2/3)`; `ingame_balance:` y `fuel_price:` actualizan el overlay; si `type == SCANTABLES`, `setSelectMode(0, "")`; si `type == RESTART`, `restartCurrentRoom()`; si `type == 5`, `balance = SCFuelBalance.getCoinsQty()`; si `type == 11` (`SCSettings`), aplica `serviceToken`, `SETTINGS` (`allowNoRootApk`, `displayPlayerStats`, `gameTypes`, `modes`, `enableTgNotif`, `hh_domain` → pref `xmod_domain`), `DISPLAY_PLAYER_STATS` (HUD), `SWITCH_PROXY` (guarda `proxy_config` y arranca SocksDroid).
- `onMessageEvent(JSONObject)`: despacha `pokerx_show_b_overlay`, `pokerx_show_message`, `pokerx_show_message_act`, `pokerx_show_ingame_balance` al overlay.
- `onServerMessageReceivedFromClient(ChannelHandlerContext, byte[] b)`: deserializa `PkgLocal` por `tag`: `broadcast` → `EventBus.post(JSONObject)`; `traffic` → `onTrafficReceived(msg)`; `init_room` → `Overlay.inited = true`; `input` → `Input.tap(x, y)` o `Input.swipe(x1, y1, x2, y2, ms)` según `type == "tap"/"swipe"`.

`MyService` no decide jugadas: enruta paquetes CC, muestra overlays y ejecuta toques de entrada que le llegan por el canal local.

---

## 3. Envío de datos hacia fuera y recepción de respuestas/órdenes

### 3.1. El canal de control CC (el que trae las órdenes de jugada)

**`com.example.hhpokerx.cc.CCServerController`** (`decision/jadx/CCServerController.java`, 288 líneas). Constructor: `new CCClient().setHostAndPort(config[0], Integer.parseInt(config[1])).addListener(this).connect()` — host/puerto vienen de la configuración guardada en prefs (`config` = `host:port:deviceId:password`, validada por `Utils.parseAndValidateSettings`), **no hay host hardcodeado en la clase** (ver §3.4). `fileId = Utils.MD5(MD5 del APK)`.

| Método | Qué hace |
|---|---|
| `sendPkg(int type, byte[] data)` (privado) | Si `client.isConnected()`: `CCPackage{type, zlib = MyService.communicationMethod, nsequence = seqNumber++, timestamp = now/1000, data, size}` → `client.send(pkg)` |
| `sendLogin()` (privado) | `CSLogin{deviceId=config[2], password=config[3], serial=Utils.getAndroidID, os="Android", bundleIdentifier=room.getBundle(), tweakVersion=BuildConfig.VERSION_NAME, lang, version=versión del paquete del juego, device="<BASE_OS> <CODENAME> <SDK_INT> <fileId>"}` → `sendPkg(0, …)` |
| `sendPing()` | `CSPing` → `sendPkg(7, …)`, cada 3 s (`scheduleAtFixedRate(..., 0, 3, SECONDS)`) desde `onConnected()` |
| `sendMessage(String)` / `sendMessage(byte, byte[])` | `CSPacket` → `sendPkg(6, …)` / `sendPkg(type, …)` |
| `sendSettings(JSONObject)` | `CSSettings` → `sendPkg(14, …)` |
| `onConnected()` | `sendLogin()` + ping periódico + `Session.showMessage(msg_server_connected)` |
| `onDisconnected()` | Cancela el ping, `Session.switchOverlay(false, "")` |
| `onMessageReceived(CCPackage)` | Si `type == 5`, `MyService.pingTime = now - sendedPing`; `EventBus.post(pkg)`; despacha a `messageHandlers`: `100 → handleRedirectMessage`, `1 → handleLoginResponse` |
| `handleRedirectMessage(CCPackage)` | Lee JSON `{"server":"host:port"}` y hace `client.disconnect().setHostAndPort(host, port).connect()` — **el servidor puede redirigir al cliente a otro host:puerto** |
| `handleLoginResponse(CCPackage)` | Respuesta de login (SCLogin) |

**`CCPackage`**: `byte type`, `byte zlib`, `int timestamp`, `long nsequence`, `long size`, `byte[] data`; `serialize/deserialize` por `SerializationUtils`; `parseData()` usa `parserMap` (`TypeEnum` → `Messages.*.parseFrom`): `CSLogin`, `SCLogin`, `SCAction` (type 4), `SCFuelBalance` (type 5), `SCPacket`/`CSPacket`, `SCPing`/`CSPing`, `SCSettings`/`CSSettings`.

**Cadena completa de una orden de jugada (CC):**

```
Servidor CC --CCPackage type=4, SCAction{type=BET/CHECK/FOLD/RAISE/CALL, amount, delay, subtype, arguments, message}-->
  CCClient --> CCServerController.onMessageReceived --> EventBus.post(pkg)
  --> MyService.onMessageEvent(CCPackage) [overlay / modos]
  --> Session.sendCCMessage(pkg) --> MyService.localServer.sendMessage(PkgLocal{tag="cc"})
  --> CCBroadcastReceiver.onClientMessageReceived --> intent pokerx_cc_msg_received
  --> CCBroadcastReceiver.onMessage --> DelayedActions(delay) --> onActionReceived(...)
  --> (por plataforma) simulateTap(...) con MotionEvent, o JSON {type, subtype, delay, amount, arguments} --> wss.clientConn.send(...)
  --> el juego recibe el toque / el paquete
```

El `SCAction` ya trae `type`, `amount` y `delay` decididos. En ningún punto de esta cadena se lee la mano, el bote o las cartas para elegir la acción.

### 3.2. El canal local: tráfico de mesa hacia fuera

**`com.example.hhpokerx.callback.Session`** (`sendTraffic`, `sendInput`, `sendCCMessage`, `sendBroadcastFromXposed/Main`):

```java
public static void sendTraffic(String str) {
    PkgLocal p = new PkgLocal(); p.tag = "traffic";
    if (!AppLoader.ip.isEmpty()) str = str.substring(0, str.lastIndexOf(125)) + ",\"ip\":\"" + AppLoader.ip + "\"}";
    p.msg = str; AppLoader.conn.sendMessage(PkgLocal.serialize(p));
}
public static void sendCCMessage(CCPackage pkg) {
    PkgLocal p = new PkgLocal(); p.tag = "cc"; p.data = CCPackage.serialize(pkg);
    MyService.localServer.sendMessage(PkgLocal.serialize(p));
}
public static void sendInput(String str) { PkgLocal p = new PkgLocal(); p.tag = "input"; p.msg = str; AppLoader.conn.sendMessage(...); }
```

`AppLoader.conn` es el cliente Netty local hacia el servidor local (`NetServerLocal`, puerto 17770 según el log de `MyService`); `MyService.localServer` es ese servidor. Los `tag` observados: `traffic` (logs de paquetes del juego, JSON con `base64` del cuerpo y su parseo), `cc` (paquetes CC), `broadcast` (intents JSON), `input` (`tap`/`swipe` con coordenadas), `init_room`.

**`ModGameManager.collectDataHandler`** (§2.2) es el principal productor de `traffic`: por cada paquete del juego interceptado (antes de enviar y después de recibir, en `HHMain`), envía una cadena con fecha, `pid`, `uuid`, `cmd` (p. ej. `TEXAS_CMD`), `base64` del cuerpo desencriptado y su JSON parseado. **Es envío de estado de mesa hacia fuera (al cliente local/CC), no recepción de una orden**: la respuesta/orden llega por el otro canal (`SCAction` / `game_action` / `CodeLib:`).

**`PPPMain.onClientRequest` / `onServerResponse`** (§2.3) hacen lo mismo para PPP: `Session.sendTraffic(toLogString())` en ambos sentidos del MITM, y el proxy (`PPPMITMProxy`, puerto local 4000, `startProxy(ip, port)`, `sendPkgToServer(PPPPackage)`) reenvía los paquetes al servidor real del juego salvo los que bloquea (mesa deshabilitada, captcha consumido, `RunItMultiTimes` consumido).

### 3.3. Otros envíos hacia fuera

| Origen | Destino | Qué se envía |
|---|---|---|
| `HHMain` (hilo `netCheckThread`) | `mGameManager.sendData(...)` cada 5 s (`CoroutineLiveDataKt.DEFAULT_TIMEOUT`) | Cadena con `_pid` y `JavaPing.ping(<host ofuscado>, 1)` |
| `HHMain.quit()` | `mGameManager.sendData(...)` | Mensaje de salida con `_pid` |
| `PPPMain.requestIpAndGps()` | HTTP GET a `getIpCheckUrl()` (URL ofuscada) con `HttpClient.getUnsafeOkHttpClient()` | Nada (GET); la respuesta JSON rellena `gameData.ip`, `gps_lat`, `gps_lon` |
| `LoginActivity` (DEX, informe base) | OkHttp | Login de la app auxiliar (usuario/contraseña de PokerX, no del juego) |
| `DWLobbyWebSocketController` (.NET, informe profundo) | `ws://103.249.162.223:8080/dwLobby/` o `ws://live.lobbyplay.com:8080/dwLobby/` (fallbacks literales) | `#handshake`, `rpc` (`lobby.servers`, `lobby.tables`), `?user={UserId}&token=…` |
| `DWAssetLoaderManager` (.NET) | `…/flash_connection.php?app={serverInputType}&version={version}` | Petición de configuración del lobby |
| `SmartfoxConnector` (.NET) | SmartFox (`127.0.0.1:9339` por defecto, `Host`/`Port`/`Zone` desde `SmartFoxServerInfo`) | `g_act` (`act=c/r/f`), `g_sit`, `g_standup`, etc. (§1.3) |
| `ModIDN.AnyHelper.sendLog` (.NET) | TCP `127.0.0.1:8852` | `{"PacketDirection":…,"PacketId":…,"PacketData":…}` por cada acción/paquete relevante |
| `WSPppServer` (16633), `PPPGameConnector` (18999), `NetServerLocal` (17770) | Clientes locales (el cliente de control en el emulador) | GPS, tráfico de mesa, paquetes CC, acciones JSON |

**¿Existe un flujo "mando estado de mesa y espero una respuesta con una acción"? Sí, y es el flujo central del módulo:**

| Flujo | Estado que sale | Respuesta/orden que entra | Dónde se ejecuta |
|---|---|---|---|
| HH (PokerMaster) | `collectDataHandler` → `sendTraffic` (JSON + base64 del paquete) | `SCAction` (CC) o JSON `game_action` (`action`, `stacks`) | `CCBroadcastReceiver.onActionReceived` / `ModGameManager.game_action` → `CSGameAction` por TCP del juego |
| PPP | `onClientRequest`/`onServerResponse` → `sendTraffic` | `SCAction` (CC) o JSON por `WSPppServer` | `*BroadcastReceiver.onActionReceived` / `PPPMITMProxy.sendPkgToServer` |
| IDN (Unity/.NET) | `AnyHelper.sendLog` → TCP 8852; `SmartFox` envía `g_act` | Texto `CodeLib:BET/CHECK/CALL/FOLD:<monto>` por TCP 8852 | `AnyHelper.ProcessMessage` → `i.Send(g_act)` |
| GG (Unity/.NET) | `AnyHelper.sendLog` → TCP 8852 | Mensaje por TCP 8852 | `LuaManager.DoLuaString(message, "no_dump")` — ejecución de Lua |
| QQ (Unity/.NET) | `AnyHelper.sendLog` → TCP 8852 | Mensaje por TCP 8852 | `ProcessMessage` → `SendMessage(message)` (reenvío según el decompilado; ver §4) |

En todos los casos la "respuesta con acción" es un comando explícito (tipo + monto + retardo), no un consejo ni una evaluación que el paquete complete: el paquete no combina la orden con el estado de la mesa para decidir otra cosa (salvo la pre-apuesta, §1.2, y los bloqueos por lista, §2.3).

### 3.4. Endpoints y hosts (reutilizado del informe profundo, sin re-verificación de red)

- CC: sin host hardcodeado en `CCServerController`; viene de prefs (`config`) y puede cambiar por `handleRedirectMessage` (`{"server":"host:port"}`). **No localizado** un host CC literal en las clases revisadas.
- SmartFox: defaults `127.0.0.1:9339`, zona `BasicExample`; `Host`/`Port`/`Zone` desde `SmartFoxServerInfo` (JSON del servidor).
- Lobby WS: fallbacks literales `ws://103.249.162.223:8080/dwLobby/` y `ws://live.lobbyplay.com:8080/dwLobby/`.
- Locales confirmados en este pase: TCP `127.0.0.1:8852` (AnyHelper, las tres variantes .NET), WS `16633` (WSPppServer), Netty `18999` (PPPGameConnector), Netty local `17770` (NetServerLocal, según log), MITM `4000` (PPPMITMProxy; `serverCount = 4000`, `startProxy` devuelve `serverCount - 1`).

---

## 4. Conclusión de arquitectura y veredicto estático (local vs. servidor externo)

### 4.1. Mapa del flujo

```
Juego real (servidor del juego / SmartFox)
   │  paquetes (protobuf / SFSObject)
   ▼
HHMain.processBeforeSend / proceeAfterReceive ──► decryptBody ──► ModGameManager.collectDataHandler
PPPMain.onClientRequest / onServerResponse (MITM) ──► PPPPackage.toLogString()
DWPokerHoldemNetworkController2X.OnExtensionResponse (g_getinfo/g_act/g_betturn/g_betoption/…)
   │  estado parseado a JSON/base64/log
   ▼
Session.sendTraffic / ModGameManager.sendData / AnyHelper.sendLog
   │  PkgLocal{tag="traffic"} / TCP 127.0.0.1:8852 / CC sendPkg
   ▼
Cliente local / servidor CC (FUERA del paquete: decide)
   │  órdenes ya decididas
   ▼
SCAction{type, amount, delay, subtype, arguments}  (CC, type=4)
CodeLib:BET/RAISE/CHECK/CALL:<monto> | CodeLib:FOLD | …   (TCP 8852 → AnyHelper)
JSON game_action{Uuid, action, stacks}  (local → ModGameManager)
JSON {type, subtype, delay, amount, arguments}  (WS local → *BroadcastReceiver)
   │  ejecución (sin evaluar la mano)
   ▼
simulateTap (MotionEvent) / wss.clientConn.send(JSON) / CSGameAction GAME_ACT_TYPE_* por TCP
i.Send(g_act act=c/r/f) / SendCheckOrCall / SendBetOrRaise / SendFold
CaptchaREQ / RunItMultiTimesREQ(times=2) / bloqueo de mesa
```

### 4.2. Tabla evidencia → interpretación

| Evidencia (archivo / función) | Interpretación |
|---|---|
| `DWPokerHoldemNetworkController2X.OnExtensionResponse` — `switch (cmd)` con `g_getinfo`, `g_act`, `g_betturn`, `g_betoption`, `g_handvalue`, `g_winodds` (`decision/ilspy/DWPokerHoldemNetworkController2X.cs`) | El servidor resuelve el juego: turno, opciones de apuesta, valor de mano (`handName`, `handType`), odds (`winOdds`/`loseOdds`/`drawOdds`) y ganador llegan ya calculados; el cliente solo los muestra |
| `DWPokerHoldemApplication.CheckOrCall/BetOrRaise/Fold` → `NetworkController.SendCheckOrCall/SendBetOrRaise/SendFold` (`g_act`, `act=c/r/f`) | Las acciones del cliente .NET nacen de clics UI o de pre-apuesta; el monto es `Model.callChips` (del servidor) o el del slider/input del usuario |
| `DWPokerHoldemApplication.BetOption` — pre-apuesta `preAction.Call/CallAny/CheckOrFold/Check` | Única automatización de jugada en .NET: ejecuta una elección previa del usuario según si `callChips == 0`; no evalúa cartas |
| `DWPokerHoldemApplication.SetActionTimeOut` — solo `View.ActiveActionGroup = false` | No hay fold/check automático al expirar el tiempo |
| `DWPokerHoldemModel` / `DWPokerHoldemSeatModel` — solo campos y `SetPot`/`UpdatePot`/`AddHole`/`ClearHoles` | Estado sin lógica de decisión; `StatusEnum` es estado recibido |
| `DWPokerHoldemComparer` — ordena mesas por `TableName`/`MinBuy`/`SmallBlind`/`PlayingPlayerCount` | No es evaluación de manos |
| `GostopCommands.CmdContext.DoProcCmd` + `ServerCommand` + `*Strategy.DoProcCmd(string[] param)` | Despacho reactivo de comandos del servidor (turno, dinero, resultado); el nombre "Strategy" no implica estrategia de juego |
| `HHMain.processBeforeSend/proceeAfterReceive` → `decryptBody` → `collectDataHandler` | Interceptación y recolección; la única "decisión" es filtrar comandos/mesas y fingir GPS/dominio/dispositivo |
| `ModGameManager.collectDataHandler` → `sendData` → `Session.sendTraffic` (JSON + base64) | Envío de estado de mesa hacia fuera |
| `ModGameManager.game_action` — JSON `{Uuid, action, stacks}` → `CSGameAction` `GAME_ACT_TYPE_FOLD/CALL/BET/CHECK/RAISE/ALLIN` → `gameTcpAction` | Traducción de una orden externa a paquete del juego; la acción llega decidida |
| `PPPMain.sendCaptcha` — copia `slideParameter`/`iconParameterList`, suma `numParameterList` | Automatización local de captcha, no de póker |
| `PPPMain.sendMultiTimes` — `RunItMultiTimesREQ.setTimes(2)` tras retardo aleatorio | Acción predefinida con valor fijo |
| `PPPMain.onClientRequest/onServerResponse` — `return null` si la mesa está en `disabledRowsList` | Bloqueo por lista, no por evaluación de la mesa |
| `CCBroadcastReceiver` — `SCAction` → `DelayedActions(delay)` → `onActionReceived`, con interruptor `isActsEnabled` ("Bot moves disabled") y `isSemiAutomatic = true` | Ejecución retardada de órdenes CC; la acción, el monto y el retardo vienen en el mensaje |
| `Messages.SCAction.ACTION` — `BET(1) CHECK(2) FOLD(3) RAISE(4) CALL(5) … PREFOLD(29) CAPTCHA(30) RUN_TWICE(31)` | El vocabulario de órdenes externas; `amount` (`float`), `delay`, `subtype`, `arguments` son datos del mensaje |
| `a888BroadcastReceiver.simulateTap` + reenvío JSON a `wss.clientConn` | Ejecución por toques sintéticos o por WS local; las coordenadas del caso `EXIT` son aleatorias en rangos fijos |
| `ModIDN.AnyHelper` — TCP `127.0.0.1:8852`, `ProcessMessage` `CodeLib:<ACCION>:<monto>` → `i.Send(g_act)` | Puente de órdenes externas a la capa .NET; el monto se parsea, no se calcula |
| `Mod.AnyHelper` (GG) — `ProcessMessage` → `LuaManager.DoLuaString(message, "no_dump")` | El mensaje que llega por 8852 es código Lua que se ejecuta en el cliente |
| `CCServerController.sendPkg/sendLogin/sendPing`, `handleRedirectMessage` | Canal CC: login con `deviceId`/`password`/serie, ping cada 3 s, redirección a otro `host:port` ordenada por el servidor |
| `MyService` — `NetServerLocal` (17770), `onMessageEvent(CCPackage)`, `onServerMessageReceivedFromClient` (`Input.tap`/`swipe`) | Enrutado local y ejecución de entradas; no decide jugadas |
| `Session.sendTraffic/sendCCMessage/sendInput` | Canales locales `traffic`/`cc`/`input`/`broadcast` entre el módulo Xposed y el cliente local |

### 4.3. Veredicto

- **Decisión de jugada en local: no encontrada en lo revisado.** No hay en los tipos inspeccionados ningún método que tome `dealHoles`, cartas comunitarias, `pots`, `callChips` u odds y devuelva una acción (fold/check/call/bet/raise) o un monto. Las únicas ramas que eligen una acción a partir de un dato son la pre-apuesta (`callChips == 0` → check, si no fold/call) y el captcha (`type` 0/1/2 → copiar o sumar), y ninguna evalúa la mano.
- **Captura y envío hacia fuera: confirmado.** `collectDataHandler`, `sendTraffic`, `sendLog` (8852) y los hooks de `HHMain`/`PPPMain` empaquetan el estado de la mesa y lo sacan del juego hacia el cliente local/CC.
- **Recepción de órdenes e instrucciones: confirmado, por tres vías.** (1) CC: `SCAction` (type/amount/delay). (2) TCP local 8852: `CodeLib:<acción>:<monto>` (IDN) o Lua (GG). (3) JSON local: `game_action` (HH) y JSON `{type, subtype, delay, amount, arguments}` por WS local (PPP/888).
- **Ejecución local: confirmada.** Toques sintéticos (`simulateTap`, `Input.tap`/`swipe`), reenvío por WS local, inyección de `CSGameAction` por TCP del juego y envío de `g_act` por SmartFox. La ejecución es fiel a la orden: no la modifica según el estado (salvo pre-apuesta y bloqueos por lista).
- **Lógica local que sí existe (y no es estrategia de póker):** pre-apuestas de UI, captcha automático, "run it twice" con `times=2`, filtrado/bloqueo de mesas, spoofing de GPS/dominio/dispositivo/versión, desencriptación y recolección de paquetes, ping/redirección CC, y presentación de estado (cartas, bote, odds y valor de mano que el servidor ya calculó).

### 4.4. Qué sigue sin confirmarse solo con lectura estática

| Punto | Estado |
|---|---|
| Quién llama a `ModGameManager.game_action(String)` y por qué canal local llega su JSON | **No localizado** en este pase (método público, patrón JSON igual que `sit_down`/`enter_room2`; no apareció un llamador directo en las listas muestreadas) |
| Quién escucha en TCP `127.0.0.1:8852` (servidor del canal `AnyHelper`) | **No localizado**: `8852` tiene 0 apariciones en las cadenas de los 16 DEX y `AnyHelper` es solo cliente en las tres DLLs |
| Quién calcula el `SCAction` (qué servidor/regla decide BET/FOLD/RAISE y el `amount`) | **No confirmable en estático**: el `SCAction` llega ya decidido por el canal CC; su origen está fuera del paquete |
| Cuerpos de los demás `*BroadcastReceiver.onActionReceived` (distintos de `a888`) | **No verificado**: solo se decompilaron `CCBroadcastReceiver` (base) y `a888BroadcastReceiver`; el resto comparte la firma, pero su cuerpo concreto no se revisó |
| Controladores de red de Omaha/All-In (`DWPokerOmahaNetworkController2X`, `DWPokerAllInNetworkController2X`) | **No verificado** en este pase (solo Hold'em); se espera el mismo patrón por los `*LobbyController2X`, sin confirmar |
| `Mod.AnyHelper` (QQ): `ProcessMessage` → `SendMessage(message)` | **Decompilado parcial**: el cuerpo mostrado es un reenvío; no se estableció si hay ramas de comandos como en IDN |
| Nombres reales de clases/métodos del juego objetivo en `HHMain` | **No legible en estático**: cadenas ofuscadas con Paranoid (`Deobfuscator.app.Release.getString(-1587…L)`); solo la estructura de los hooks es legible |
| Comportamiento en ejecución (qué órdenes llegan realmente, con qué frecuencia y con qué montos) | **No confirmable en estático**: requiere el mock local / entorno aislado, sin servidores reales ni cuentas reales |

### 4.5. Qué quedaría pendiente de comprobar en entorno aislado

1. **Mock CC local:** un servidor CC en `127.0.0.1` que envíe un `CCPackage` type=4 con `SCAction{BET, amount, delay}` y observe si el receptor lo ejecuta tras el retardo, y si `actions_enabled=false` lo bloquea con "Bot moves disabled".
2. **Mock TCP 8852:** escuchar en `127.0.0.1:8852`, enviar `CodeLib:FOLD` y `CodeLib:RAISE:1000`, y observar qué `g_act` sale hacia el mock de SmartFox (sin tocar servidores reales). Esto confirmaría el puente .NET sin ejecutar el juego.
3. **Mock de tráfico HH:** alimentar `collectDataHandler` con un paquete `TEXAS_CMD` sintético en el mock y verificar el JSON/base64 que sale por `sendTraffic`.
4. **Verificar `game_action`:** enviar su JSON por el canal local y comprobar que se construye `CSGameAction` con el `GAME_ACT_TYPE` correspondiente.
5. **Completar los no verificados:** decompilar un `*BroadcastReceiver` más (p. ej. `PPPBroadcastReceiver`, `HHBroadcastReceiver`) y los controladores de red Omaha/All-In, y resolver las cadenas Paranoid de `HHMain` solo si el laboratorio lo requiere.

---

*Fin del informe. Todos los nombres, firmas y valores citados proceden de los archivos decompilados listados en el encabezado y en cada sección; lo no localizado se marca explícitamente como tal. Nada se instaló, ejecutó ni contactó fuera de `~/workspace/apk_lab/`.*
