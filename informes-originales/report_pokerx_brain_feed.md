# Mapeo para el motor de análisis ("cerebro") — PokerX v1.0.0030 (análisis estático)

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático y mocks locales en `127.0.0.1`. Sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`; sin peticiones de red externas, sin cuentas reales.
- **Fecha:** 2026-11-30.
- **Alcance:** igual que antes. Quedan fuera `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Informes base reutilizados:** `report_pokerx.md`, `report_pokerx_deep.md`, `report_pokerx_deep_addendum.md`, `report_pokerx_decision_logic.md`.

## Aclaración importante: Hugo YA TIENE un cerebro

**Este informe NO diseña un cerebro nuevo.** Hugo ya tiene un motor de análisis. Lo que se mapea aquí es qué información del código ya decompilado corresponde con lo que ese motor necesita, y la interfaz propuesta (`POST /api/feed/event`, puerto 8765) es **una propuesta a validar contra su cerebro real, no un hecho**. No se asume que su cerebro escuche en 8765 ni que acepte este formato. El receptor local (`brain_receiver.py`) es solo un **doble de prueba** del cerebro, para verificar el esquema, la deduplicación y la resincronización en loopback. Véase §3.5, "Qué necesito del cerebro de Hugo para adaptar el emisor".

## Archivos de la lista del usuario: qué existe y qué no

| Archivo pedido | Estado |
|---|---|
| `DWPokerHoldemNetworkController2X.cs` | Existe: `output/analysis/decision/ilspy/DWPokerHoldemNetworkController2X.cs` (1.295 líneas) |
| `DWPokerHoldemApplication.cs` | Existe: `output/analysis/decision/ilspy/DWPokerHoldemApplication.cs` (1.937 líneas) |
| `DWPokerHoldemModel.cs` | **No existía como archivo.** Se decompiló en este pase: `output/analysis/brain/DWPokerHoldemModel.cs` (202 líneas), FQN `CodeLib.Controller.Games.PokerHoldem.Model.DWPokerHoldemModel` (`CodeLib.dll`) |
| `DWPokerHoldemSeatModel.cs` | Existe: `output/analysis/ilspy/decompiled/deep/DWPokerHoldemSeatModel.cs` |
| `DWPokerOmahaSeatModel.cs` | Existe: `output/analysis/ilspy/decompiled/deep/DWPokerOmahaSeatModel.cs` |
| `DWPokerAllInSeatModel.cs` | Existe: `output/analysis/ilspy/decompiled/deep/DWPokerAllInSeatModel.cs` |
| `DWPokerTournamentSeatModel.cs` | Existe: `output/analysis/ilspy/decompiled/deep/DWPokerTournamentSeatModel.cs` |
| `DWListTableResponse.cs` | Existe: `output/analysis/ilspy/decompiled/deep/DWListTableResponse.cs` (2.629 líneas; contiene `DWTableInfo`, `DWPokerHoldemTableInfo`, `DWPokerOmahaTableInfo`, `DWPokerAllInTableInfo`, `SmartFoxConnectionInfo`) |
| `SFSRoom.cs` / `SFSUser.cs` | Existen: `output/analysis/ilspy/decompiled/SFSRoom.cs`, `SFSUser.cs` |
| `ModGameManager.java` | Existe: `output/analysis/decision/jadx/ModGameManager.java` |
| `PPPMain.java` | Existe: `output/analysis/decision/jadx/PPPMain.java` |
| `STCardData` (mencionado por el usuario) | **Tipo anidado, no archivo propio.** `Frameworks.Casino.STCard.STCardData` (en `STCard`, `Assembly-CSharpIDN.dll`); decompilado en este pase: `output/analysis/brain/STCard.cs` (218 líneas, incluye `STCardSuit`, `STCardRank` y `STCardData`) |
| Controladores Omaha / All-In | **No existían como archivos.** Se decompilaron en este pase: `output/analysis/brain/DWPokerOmahaNetworkController.cs` (1.194 líneas, `Dewa.Games.PokerOmaha.Network.DWPokerOmahaNetworkController`) y `output/analysis/brain/DWPokerAllInNetworkController2X.cs` (982 líneas, `Dewa.Games.PokerAllIn.Network.DWPokerAllInNetworkController2X`) |

Comandos representativos de este pase (todos de solo lectura sobre copias locales, salvo los mocks en loopback):

```bash
export PATH="$PATH:$HOME/.dotnet/tools" DOTNET_ROLL_FORWARD=LatestMajor
ilspycmd -t CodeLib.Controller.Games.PokerHoldem.Model.DWPokerHoldemModel ~/workspace/apk_lab/unpacked/assets/CodeLib.dll
ilspycmd -t "Frameworks.Casino.STCard+STCardData" ~/workspace/apk_lab/unpacked/assets/Assembly-CSharpIDN.dll
ilspycmd -t Dewa.Games.PokerOmaha.Network.DWPokerOmahaNetworkController ~/workspace/apk_lab/unpacked/assets/CodeLib.dll
ilspycmd -t Dewa.Games.PokerAllIn.Network.DWPokerAllInNetworkController2X ~/workspace/apk_lab/unpacked/assets/CodeLib.dll
grep -rnw "PLO5\|PLO6\|PLO4" output/analysis/ilspy/ output/analysis/decision/   # 0 resultados
grep -rni "double board\|doubleboard\|second board" output/analysis/ilspy/ output/analysis/decision/
grep -rn "VPIP\|PFR" output/analysis/ilspy/ output/analysis/decision/          # 0 resultados
```

---

## 1. Correspondencia con estado de mesa, mano y acciones

### 1.1. Mesa, variante, ciegas/antes, botes y asientos

**No existe un campo `variant` en el código.** La variante se infiere de tres cosas: (a) qué controlador de red emite (`DWPokerHoldemNetworkController2X` / `DWPokerOmahaNetworkController` / `DWPokerAllInNetworkController2X` / torneo), (b) la subclase de `DWTableInfo` (`DWPokerHoldemTableInfo` / `DWPokerOmahaTableInfo` / `DWPokerAllInTableInfo`), y (c) la cadena de zona en el `Parse` CSV de la tabla: `DWPokerHoldemTableInfo.Parse` comprueba `text2 == "holdempoker"` para asignar `Version = (SFSInterface)1` (SFS2X). El enum `SFSInterface` (`SmartFox` namespace, `Assembly-CSharpIDN.dll`) solo tiene dos valores: `SFS1X`, `SFS2X` — no es un enum de variantes.

| Campo del cerebro | Fuente en el código | Estado |
|---|---|---|
| `table_id` (int) | `DWTableInfo.TableId` (`DWListTableResponse.cs`); `PPPMain.pppGameData.tableId` (int); `PPPPackage.table_id` | Confirmado |
| `table_name` | `DWTableInfo.TableName`; `g_getinfo` clave `"tableName"` (`OnGetInfo`) | Confirmado |
| `variant` | Inferida (controlador + subclase `DWTableInfo` + zona `"holdempoker"`); sin campo propio | Confirmado como inferencia, no como campo |
| `small_blind` / `big_blind` / `ante` | `DWPokerHoldemModel.smallBlind` / `bigBlind` / `anteBlind` (double); `g_getinfo` claves `"smallBlind"` / `"bigBlind"` / `"anteBlind"`; `DW*TableInfo.SmallBlind` / `BigBlind` / `Ante` | Confirmado |
| `min_buy` / `max_buy` | `DWPokerHoldemModel.minBuy` / `maxBuy`; `g_getinfo` `"minBuy"` / `"maxBuy"`; `DWPokerHoldemTableInfo` / `DWPokerOmahaTableInfo.MinBuy` / `MaxBuy` | Confirmado |
| `buy_in` (All-In) | `DWPokerAllInTableInfo.BuyIn` (double). All-In **usa `BuyIn` en vez de `MinBuy`/`MaxBuy`** y su `Parse` no existe (hereda los no-op vacíos de `DWTableInfo`, ver addendum) | Confirmado |
| `max_player` | `DWPokerHoldemModel.maxPlayer` (int); `g_getinfo` `"maxPlayer"`; `DWTableInfo.MaxPlayerCount`; `SFSRoom.MaxUsers` | Confirmado |
| `bet_time` | `g_getinfo` `"betTime"` (int); `DWPokerHoldemApplication.UpdateBetTime(betTime - 3)`. **Omaha difiere:** `UpdateBetTime((float)betTime * 0.8f - 3f)` | Confirmado |
| `dealer_btn` | `g_getinfo` `"dealerBtn"` (int, seatNo del botón); `UpdateDealerButtonPosition(dealerBtn)`; `g_dealerbuttonchange` → `"dealer"` | Confirmado |
| `game_no` | `DWPokerHoldemModel.gameNo` (int); `g_getinfo` y `g_startgame` clave `"gameNo"`; `UpdateGameNo(gameNo)` | Confirmado |
| `pots` / `total_pot` | `DWPokerHoldemModel.pots` (`List<double>`), `totalPot`, `currentPotAmount`; `g_getinfo` / `g_makepot` clave `"pots"` (int[]); métodos `SetPot(potId, potAmount)` / `UpdatePot` / `GetPot(potId)` / `ClearPots()`; `MakeMultiplePot(int[] pots)` | Confirmado |
| `call_chips` / `min_raise` / `max_raise` | `DWPokerHoldemModel.callChips`, `minRaiseChips`, `maxRaiseChips` (double); `g_betoption` `"callAmount"` / `"minBet"` / `"maxBet"` | Confirmado |
| `balance` | `DWPokerHoldemModel.balance`; `g_balance` → `OnBalanceUpdate` → `UpdateUserBalance(balance)`; `DWCurrencyResponse.Balance` | Confirmado |
| `seat_no` | `DWPoker*SeatModel.seatNo` (int, 1..9 en Holdem: el `Model` crea 9 asientos) | Confirmado |
| `user_id` / `nick_name` | `DWPoker*SeatModel.userId` (string) / `userName`; `g_getinfo` jugador: `"userId"` / `"nickName"`; `SFSUser.Id` (int) / `Name` (string) | Confirmado |
| `chips` / `call_chips` (asiento) | `DWPoker*SeatModel.chips` / `callChips` (double) | Confirmado |
| `is_turn` | `DWPoker*SeatModel.isTurn` (bool); `DWPokerHoldemModel.IsMyTurn` lo lee del asiento propio (`seats[i].IsMe → seats[i].isTurn`); `g_betturn` → `OnBetTurn` → `Controller.MakeTurn(seatNo)` | Confirmado |
| `status` | `DWPoker*SeatModel.StatusEnum`: `None, Empty, Waiting, Playing, SB, BB, Ante, Check, Call, Bet, Raise, AllIn, Fold, Win, Lose` | Confirmado |
| `is_me` | `DWPoker*SeatModel.IsMe` (`userId == DWGlobal.Instance.UserId`, ignorando mayúsculas); `SFSUser.IsItMe` | Confirmado |
| `is_empty` | `DWPoker*SeatModel.IsEmpty` (`string.IsNullOrEmpty(userId)`) | Confirmado |
| Sala SFS | `SFSRoom`: `Id`, `Name`, `GroupId`, `IsGame`, `IsHidden`, `IsJoined`, `IsPasswordProtected`, `MaxUsers`, `UserCount`, `Capacity` (= `maxUsers + maxSpectators`), `SpectatorCount`, `UserList` / `PlayerList` / `SpectatorList`, `GetVariable(name)` / `GetVariables()` | Confirmado |
| Usuario SFS | `SFSUser`: `Id`, `Name`, `PlayerId` (por sala), `IsPlayer` (`PlayerId > 0`), `IsSpectator`, `IsItMe`, `IsGuest()` / `IsStandardUser()` / `IsModerator()` / `IsAdmin()`, `GetVariable(name)` | Confirmado |
| `server_id` / `is_fast` / `is_full` / `is_forbid` | `DWTableInfo.ServerId`, `IsFast` (`TableName` contiene `"FAST"`), `IsFull` (`PlayingPlayerCount >= MaxPlayerCount`), `IsForbid`, `PlayingPlayerCount`, `ConnectionInfo` (`SmartFoxConnectionInfo{Host, Port, Zone, Version}`) | Confirmado |

**Diferencias Omaha / All-In en `OnGetInfo` (verificadas en este pase):** los tres controladores leen las mismas claves de mesa y de jugador (`tableName`, `betTime`, `maxPlayer`, `gameNo`, `minBuy`, `maxBuy`, `bigBlind`, `smallBlind`, `anteBlind`, `dealerBtn`, `players[]` con `userId`, `nickName`, `avatar`, `state`, `seatNo`, `buyIn`, `betAmount`, `buyJackpot`, `cards` int[]). Diferencias: Omaha no lee `balance` ni `avatarFrame` del jugador y escala `betTime * 0.8f - 3`; Holdem lee `balance` y `avatarFrame` y aplica `betTime - 3`; All-In lee las mismas claves pero con `GetInt`/`GetDouble` en vez de `GetUnstableNumber*`. Los tres comparten el mismo `switch(cmd)` de comandos `g_*` (ver §1.4); All-In añade `g_beforestart`.

### 1.2. Cartas propias, cartas comunitarias y codec de cartas

| Campo del cerebro | Fuente en el código | Estado |
|---|---|---|
| Carta (`STCardData`) | `Frameworks.Casino.STCard.STCardData` (anidada en `STCard`, `Assembly-CSharpIDN.dll`): campos `STCardSuit suit`, `STCardRank rank`, `Sprite sprite`; `ToString()` = `"{rank}_of_{suit}"`; igualdad por `rank` + `suit` | Confirmado |
| `STCardSuit` | Enum anidado: `Spade = 1, Heart, Club, Diamond` | Confirmado |
| `STCardRank` | Enum anidado: `Ace = 1, Two, Three, Four, Five, Six, Seven, Eight, Nine, Ten, Jack, Queen, King` | Confirmado |
| Codec int → carta | `DWPokerHoldemNetworkController2X.ConvertCardFromCode(int code)`: `code == 0` → `null`; `rank = code % 100000` (1–13; **14 también es As**); `suit = floor(code / 100000)` (1=Spade, 2=Heart, 3=Club, 4=Diamond); fuera de rango → `DW.WarnFormat("Failed rankCode…"/"Failed suit…")` y `null`. `ConvertCardFromCodes(int[] code)` aplica la conversión a todo el array | Confirmado |
| Cartas propias | `DWPoker*SeatModel.dealHoles` (`List<STCardData>`); `AddHole(STCardData)` / `ClearHoles()`; `g_dealhole` → `OnDealHole` lee `"seatNo"` + `"cards"` (int[]) → `Controller.ShowMeHoleCards(seatNo, ConvertCardFromCodes(cards))`; `DWPokerHoldemApplication.ShowMeHoleCards` / `ShowPlayerHoleCards` / `ShowMeHoleCardThird` / `ToDealCardThird` | Confirmado |
| Cartas comunitarias | `g_dealtcard` → `OnCommunityCardUpdate` lee `"communityCards"` (int[]) → `Controller.ShowCommunityCard(ConvertCardFromCodes(...))` + `ClearPlayersCall()`; `DWPokerHoldemApplication.ShowCommunityCard(STCardData[])` y `ShowCommunityCard(int cardIdx, STCardRank rank, STCardSuit suit)`, `ShowFlopCards(rank1, suit1, rank2, suit2, rank3, suit3)`, `ShowTurnCard(rank, suit)`, `ShowRiverCard(v1, s1)` | Confirmado |
| Cartas en `g_getinfo` | Jugador: `"cards"` (int[]) → `DistributeHoleCards(Dictionary<int, STCardData[]> seatDatas, List<int> seatsNo)` | Confirmado |
| Mano evaluada | `g_handvalue` → `OnHandeValueUpdate`: `"handName"`, `"handType"` (int), `"handResult"` (int[]), `"handUsed"` (int[]) → `Controller.UpdateCardRankProgress(handType, ConvertCardFromCodes(handResult))`. **El valor de mano lo calcula el servidor**, no el cliente | Confirmado |
| Odds | `g_winodds` → `OnWinOdds`: `players[]` con `"userId"`, `"seatNo"`, `"winOdds"`, `"loseOdds"`, `"drawOdds"` → `Controller.SetPlayerWinOdds(seatNo, drawOdds, loseOdds, winOdds)`. **Las odds las calcula el servidor** | Confirmado |

### 1.3. Omaha 5/6 cartas (PLO5/PLO6) y doble board (DB) — NO ENCONTRADO

| Búsqueda | Dónde se buscó | Resultado |
|---|---|---|
| `PLO5`, `PLO6`, `PLO4` (palabra completa) | Decompilados `.NET` (`ilspy/`, `decision/ilspy/`), DEX (`decision/jadx/`), listas de tipos/métodos (`types_*.txt`, `dex_*.txt`) | **0 resultados. NO ENCONTRADO.** (La búsqueda sin límites de palabra solo devuelve falsos positivos de `Upload`.) |
| `Omaha5`, `Omaha6`, `5-card`, `6-card`, `5Card`, `6Card` | Mismos lugares | **0 resultados. NO ENCONTRADO.** |
| `double board`, `doubleboard`, `second board`, `DoubleBoard` | Mismos lugares | **0 resultados. NO ENCONTRADO.** |
| Conteo de cartas Omaha | `DWPokerOmahaSeatModel.dealHoles` (`List<STCardData>`, idéntico a Holdem), `DWPokerOmahaNetworkController.OnGetInfo` / `OnDealHole` (mismas claves `cards` int[], sin límite de longitud) | **Sin imposición en el código.** El Omaha de 4 cartas solo se deduciría de que el servidor envíe 4 códigos en el int[] `cards`; el código no comprueba ni fija ese conteo. Un Omaha de 5/6 cartas sería indistinguible en esta capa: llegaría como un `cards` más largo. |

Consecuencia para el cerebro: `hole_cards` debe admitir longitud variable (2 en Holdem, 4 en Omaha si el servidor envía 4, N en general). No hay en el código revisado ningún campo `board_index`, `board2` ni `is_double_board` que mapear: si el cerebro necesita doble board, ese dato hoy no existe en lo revisado y habría que buscarlo en otro lado (ver §4).

### 1.4. Acciones y montos

| Campo del cerebro | Fuente en el código | Estado |
|---|---|---|
| `g_act` (recibido) | `OnAct`: `"act"` (int), `"seatNo"`, `"amount"` (double), `"userId"`, `"actName"`, `"abnormal"` (bool; si es false → `ClearCurrentTurn()`). Traducción con `GetPlayerStatus(int state)`: 1=Ante, 2=SB, 3=BB, 4=Check, 5=Call, 6=Bet, 7=Raise, 8=AllIn, 9=Fold, otro=None. Luego `Controller.PlayerAct(playerStatus, seatNo, amount)` | Confirmado |
| `g_act` (enviado) | `SendCheckOrCall` → `g_act` con `"act"="c"`, `"callAmount"`; `SendBetOrRaise` → `"act"="r"`, `"callAmount"`; `SendFold` → `"act"="f"` (sin monto) | Confirmado |
| `g_betoption` | `OnBetOption`: `"option"` (int) → `GetActOption`: 1=Check, 2=Bet, 3=Call, 4=Raise, 5=AllIn (otro=Check); `"optionName"`, `"callAmount"`, `"minBet"`, `"maxBet"` → `Controller.BetOption(actOption, Model.MeChips, callAmount, minBet, maxBet)` | Confirmado |
| `g_betturn` | `OnBetTurn`: `"seatNo"`, `"userId"` → `ClearCurrentTurn()` + `Controller.MakeTurn(seatNo)` | Confirmado |
| `g_showdown` | `OnShowDown`: `"potId"`, `"potAmount"`, `"betAmount"`, `"winners"` y `"losers"` (SFSArray). Ganador: `"seatNo"`, `"user"`, `"winAmount"`, `"feeAmount"`, `"handType"`, `"handName"`, `"cards"` (int[]), `"handUsed"` (int[]), `"handResult"` (int[]), `"isRefunded"` (bool → `ShowRefundWinner`). Perdedor: mismas claves sin `handType` garantizado | Confirmado |
| `g_startgame` | `OnStartHand`: `"gameNo"`, `"userIds"` (string[]) → `UpdateGameNo(gameNo)`, `ClearCards()`, `DistributeHoleCards(userIds)`, `ResetActStatus()`, `Model.IsGameRunning = Model.IsMePlaying` | Confirmado |
| `g_clear` / `g_finishgame` | `OnClearHand`: `ClearCards()`, `ClearHand()`, `ClearWinners()`, `ResetActStatus()`; `OnGameFinish` | Confirmado |
| `g_makepot` | `OnMakePot`: `"pots"` (int[]) → `MakeMultiplePot(pots)` | Confirmado |
| `CSGameAction` (DEX) | `ModGameManager.game_action(String json)`: `RequestDataGameAction{Uuid, action, stacks}` → `CSGameAction` con `setUuid`, `setEGameActType` (`GAME_ACT_TYPE_FOLD` / `CALL` / `BET` / `CHECK` / `RAISE` / `ALLIN`), `setLStacks`, `setLRoomID(gameInfo.getEnterGameRoomRsp().getLGameRoomID())`, `setLBettingID(gameInfo.getBettingId())` → `gameTcpAction(cmd, bytes)` | Confirmado |
| `PPPPackage` (DEX) | `PPPMain.onClientRequest(PPPPackage)` / `onServerResponse`; `PPPPackage(msg, bytes, table_id)`; `PPPPackage.getField(msg, …)` / `setField` / `clearField` / `addAll`; `PPPMain.pppGameData.tableId` se toma de `pPPPackage.table_id`. Los nombres de campo de los mensajes PPP están ofuscados con `Deobfuscator` (no legibles en claro) | Confirmado (estructura), no legible (nombres de campo) |
| Otros comandos `g_*` | `g_getinfo`, `g_balance`, `g_sit`, `g_standup`, `g_buyin`, `g_asktopup`, `g_topup`, `g_dealerbuttonchange` (`"dealer"`), `g_chat`, `g_emoji`, `g_getroomlist`, `g_buyjackpot` / `g_buyjackpotsuccess` / `g_winjackpot` / `g_updateglobaljackpot`, `g_runningtext`, `g_preferences`, `g_useframe`, `g_askquickbuyin`, `joinRoomByTableId`; All-In añade `g_beforestart` | Confirmado |

### 1.5. Estados de jugador/asiento

| Estado | Fuente | Estado |
|---|---|---|
| Activo / en juego | `StatusEnum.Playing`; `g_getinfo` jugador `"state"` (int) | Confirmado |
| Ciegas / ante | `StatusEnum.SB` / `BB` / `Ante` (valores 2/3/1 de `GetPlayerStatus`) | Confirmado |
| Acción realizada | `StatusEnum.Check` / `Call` / `Bet` / `Raise` / `AllIn` / `Fold` (valores 4–9) | Confirmado |
| Ganador / perdedor | `StatusEnum.Win` / `Lose`; `g_showdown` `winners` / `losers` | Confirmado |
| Vacío / esperando | `StatusEnum.Empty` / `Waiting`; `IsEmpty` | Confirmado |
| Sentado fuera (sit-out) | **Solo torneo:** `DWPokerTournamentSeatModel.sitOut` (bool) y `sitOutInHand` (bool). **No existe** en `DWPokerHoldemSeatModel`, `DWPokerOmahaSeatModel` ni `DWPokerAllInSeatModel` | Confirmado (torneo) / No existe (resto) |
| Desconectado | **No hay campo de desconexión por asiento.** La desconexión se maneja a nivel de conexión: `SFSEvent.CONNECTION_LOST` → `OnConnectionLost(reason)`; `SFSUser.IsJoinedInRoom(room)`; `SystemController` despacha `USER_EXIT_ROOM`. El `state` int de `g_getinfo` fuera de 1–9 se traduce a `StatusEnum.None` | No encontrado como campo de asiento |
| Espectador | `SFSUser.IsSpectator` (`PlayerId <= 0`); `SFSRoom.SpectatorList` / `SpectatorCount` / `MaxSpectators` | Confirmado |

---

## 2. Identificadores de mesa, mano, historial y estadísticas

| Dato | ¿Aparece? | Fuente exacta |
|---|---|---|
| `gameNo` | **Sí** | `DWPokerHoldemModel.gameNo` (int); `g_getinfo` y `g_startgame` clave `"gameNo"`; `DWPokerHoldemApplication.UpdateGameNo(int)` |
| `tableId` | **Sí** | `DWTableInfo.TableId` (int); `PPPMain.pppGameData.tableId` (int, de `PPPPackage.table_id`); `DWLobbyWebSocketController` / `DWTableInfo` |
| `handId` | **No en .NET. Sí en DEX.** | **.NET: no aparece `handId` en ninguno de los decompilados revisados.** **DEX: sí** — `ModGameManager.get_hand_history` / `get_text_hand_history`: `RequestData.RequestDataHandHistory{uuid, gameId, handId}` → `CSGetPokerHandResultByHandID.setLGameRoomID(gameId)` + `setLGameHandID(handId)` → `gameHttpAction(...)`. También `get_all_poker_history` (`RequestDataAllPokerHistory{gameId, gameType}`) |
| `bettingId` | **Sí en DEX. No en .NET.** | DEX: `gameInfo.getBettingId()` → `CSGameAction.setLBettingID(...)` en `ModGameManager.game_action`. .NET: no aparece |
| `uuid` | **Sí (DEX)** | `ModGameManager`: `RequestDataGameAction.Uuid`, `CSGameAction.setUuid(...)`; `PPPMain.pppGameData.uuid` (long) |
| Historial de manos | **Parcial: existe como petición remota, no como almacenamiento local** | DEX: `ModGameManager.get_hand_history`, `get_text_hand_history`, `get_all_poker_history` (peticiones HTTP al servidor del juego, `gameHttpAction`). GG: `AnyHelper_GG.cs` contiene las cadenas de API remota `SessionClient:getHandHistory`, `TableClient:getHandHistory`, `TourneyLobbyClient:getRushTourneyHandHistories`, `...:getTourneyHandHistoryListToRegister`. **No se encontró** un almacén local de historial ni un parser de historial en el código revisado |
| Repetición (replay) | **No, para póker** | `Assembly-CSharpQQ.dll` tiene clases `ReplayList`, `PopupReplay`, `ReplayPanel`, `FxmReplayDemo` (`list_QQ.txt`), pero pertenecen al módulo QQ (otro juego), no a las mesas de póker. No se encontró replay de manos de póker |
| VPIP | **No encontrado** | `grep -rn "VPIP" ilspy/ decision/ dex_*.txt types_*.txt` → 0 resultados |
| PFR | **No encontrado** | `grep -rn "PFR" …` → 0 resultados |
| 3-bet / c-bet | **No encontrado** | Sin `3Bet`, `3-bet`, `CBet`, `c-bet` en los decompilados ni en las listas revisadas |
| Conteo de manos | **No encontrado** | Sin contador de manos ni acumulador de estadísticas por jugador en los tipos revisados |
| HUD | **Parcial: visualización, no cálculo** | `MyService.java`: `overlay.enableHud(json.getBoolean("displayPlayerStats"))` y `overlay.updateHud(json.toString(), pid)` — el HUD se alimenta con un JSON que llega de fuera; no se calcula en local. GG: `AnyHelper_GG.cs` tiene `SessionClient:getDynamicHudNormal`, `getDynamicHudAoF`, `TableClient:getDynamicHudNormal/AoF/Tournament/SpinAndGold/BattleRoyale`, `TourneyLobbyClient:getDynamicHudTournament/...` — son **llamadas a API remota del servidor GG**, no cómputo local de estadísticas |

**Consecuencia para `hand_id` del feed:** en la capa .NET no hay `handId`; el identificador de mano más cercano es `gameNo`, que cambia en cada `g_startgame`. Se propone `hand_id = "<table_id>:<gameNo>"` (p. ej. `"101:12345"`). En la capa DEX sí existe `handId` (junto a `gameId` = room id) y ahí se usa tal cual. Riesgo honesto: `gameNo` es un `int` del servidor y no está documentado en el código si es único global o solo por mesa; por eso se prefija con `table_id`. Si el cerebro de Hugo ya tiene su propio criterio de `hand_id`, ese manda (ver §3.5).

---

## 3. Esquema JSON para alimentar el motor (propuesta de interfaz, adaptable)

### 3.1. Estado de la propuesta — leer primero

- Hugo **ya tiene** un cerebro/motor de análisis. Este esquema **no** es el diseño de un cerebro nuevo: es la **propuesta de interfaz** para conectar la extracción a **su** cerebro existente.
- `POST /api/feed/event` en el puerto **8765** es el **valor por defecto propuesto**, no un hecho: **no se afirma que su cerebro escuche en 8765 ni que acepte este formato**. Hay que validarlo contra su cerebro real (ver §3.5).
- `brain_receiver.py` es un **doble de prueba local** del cerebro (valida, deduplica y guarda eventos en `feed_log.jsonl`), no su cerebro. `feed_emitter.py` traduce los eventos del mock SFS a este esquema y los envía al receptor — o directamente al cerebro real si se le apunta con `--receiver` / `BRAIN_FEED_URL`.
- Todo es configurable sin tocar código: receptor con `--host/--port/--path/--log` o `BRAIN_FEED_HOST` / `BRAIN_FEED_PORT` / `BRAIN_FEED_PATH` / `BRAIN_FEED_LOG`; emisor con `--sfs-host/--sfs-port/--receiver/--session` o `SFS_HOST` / `SFS_PORT` / `BRAIN_FEED_URL` (o `FEED_RECEIVER_URL`). Solo loopback (`127.0.0.1`); ambos rechazan otro host.

### 3.2. Esquema

Archivo: [feed_schema.json](sandbox://workspace/apk_lab/mock/feed_schema.json). Resumen (el archivo es la referencia completa):

```json
{
  "session_id": "lab-20261130-001",
  "seq": 1,
  "table_id": 101,
  "hand_id": "101:12345",
  "source_screen": "sfs2x",
  "type": "snapshot",
  "ts": 1764470000.0,
  "data": { "...": "campos con los nombres literales del codigo (gameNo, seatNo, userId, act, amount, callAmount, ...)" }
}
```

| Campo | Tipo | Obligatorio | Origen |
|---|---|---|---|
| `session_id` | string | Sí | Generado por el emisor; estable toda la sesión |
| `seq` | int ≥ 1 | Sí | Incremental por sesión (deduplicación y detección de huecos) |
| `table_id` | int \| string \| null | Sí (clave presente) | `DWTableInfo.TableId` / `pppGameData.tableId` / `PPPPackage.table_id` |
| `hand_id` | string \| null | Sí (clave presente) | `"<table_id>:<gameNo>"` en .NET; `handId` tal cual en DEX |
| `source_screen` | enum | Sí | `sfs2x` (capa .NET SmartFox), `lobby_ws`, o `hh` / `ppp` / `qq` / `kk` / `gg` / `wpt` / `nex` / `umain` / `cmain` (clases `*Main` del DEX), `unknown` |
| `type` | enum | Sí | Ver mapeo en §3.3 |
| `ts` | number (Unix) | Sí | Momento de emisión por el emisor |
| `data` | object | Sí | Carga útil; claves con nombres literales del código; todo opcional salvo lo que el tipo exija |

Tipos de evento (`type`) y su mapeo al código: `snapshot` = `g_getinfo`; `hand_started` = `g_startgame`; `hole_cards` = `g_dealhole`; `community_cards` = `g_dealtcard`; `player_action` = `g_act`; `bet_option` = `g_betoption`; `bet_turn` = `g_betturn`; `pot_update` = `g_makepot`; `hand_value` = `g_handvalue`; `win_odds` = `g_winodds`; `showdown` = `g_showdown`; `hand_finished` = `g_finishgame` / `g_clear`; `room_joined` = `ROOM_JOIN`; `user_entered` = `USER_ENTER_ROOM`; `user_exited` = `USER_EXIT_ROOM`; `seat_update`, `balance_update` (`g_balance`), `error`.

`data` incluye, entre otros: `variant` (inferida; null si no se sabe), `table_name`, `game_no`, `bet_time`, `max_player`, `min_buy`, `max_buy`, `buy_in` (All-In), `small_blind`, `big_blind`, `ante`, `dealer_btn`, `pots[]`, `seats[]` (con `seat_no`, `user_id`, `nick_name`, `avatar`, `chips`, `call_chips`, `balance`, `bet_amount`, `buy_in`, `is_turn`, `is_me`, `state_raw`, `status`, `hole_cards`, `sit_out` / `sit_out_in_hand` — solo torneo —, `win_odds` / `lose_odds` / `draw_odds`), `hole_cards` / `hole_cards_by_seat` (mapa `seatNo` → cartas), `community_cards`, `act` (`"c"`/`"r"`/`"f"` al enviar), `act_int` + `act_name` (al recibir), `amount`, `call_amount`, `min_bet`, `max_bet`, `option` / `option_name`, `pot_id`, `pot_amount`, `hand_name`, `hand_type`, `hand_result`, `hand_used`, `winners[]` / `losers[]`, `betting_id` (DEX, null en sfs2x), `history_ref` (`{game_id, hand_id}` para pedir historial remoto), `stats` (**siempre null por ahora**: VPIP/PFR/3-bet/c-bet y conteo de manos no existen en el código revisado; los calcula el motor a partir de los eventos), `raw_cmd` (comando original, p. ej. `"g_act"`), `raw` (payload íntegro opcional).

Cartas: objeto `{code, rank, suit}` con el codec de §1.2 (`code = suit*100000 + rank`). `rank` ∈ `A,2..9,T,J,Q,K`; `suit` ∈ `spades, hearts, clubs, diamonds`. `code: 0` y `rank/suit: null` = sin carta.

**Campos opcionales/nulos por diseño:** todo lo que el código no mapea va en `null` o se omite (`stats`, `sit_out` fuera de torneo, `betting_id` en sfs2x, `buy_in` fuera de All-In, `variant` si no se sabe, `hand_id` antes de la primera mano). El receptor exige las 8 claves de cabecera, no el contenido de `data`.

### 3.3. Ejemplos

Archivo: [feed_example.json](sandbox://workspace/apk_lab/mock/feed_example.json) (3 eventos: `snapshot` seq 1, `player_action` seq 2, `showdown` seq 3; sesión `lab-20261130-001`, mesa 101, `hand_id` `"101:12345"`). Ejemplo abreviado del `showdown`:

```json
{"session_id":"lab-20261130-001","seq":3,"table_id":101,"hand_id":"101:12345",
 "source_screen":"sfs2x","type":"showdown","ts":1764470060.0,
 "data":{"raw_cmd":"g_showdown","variant":"holdem","game_no":12345,"pot_id":1,"pot_amount":150.0,
  "community_cards":[{"code":100001,"rank":"A","suit":"spades"},{"code":400013,"rank":"K","suit":"diamonds"},{"code":200007,"rank":"7","suit":"hearts"},{"code":300011,"rank":"J","suit":"clubs"},{"code":100002,"rank":"2","suit":"spades"}],
  "winners":[{"seat_no":1,"user":"u1001","win_amount":140.0,"fee_amount":10.0,"hand_type":1,"hand_name":"Pair",
   "cards":[{"code":100012,"rank":"Q","suit":"spades"},{"code":300011,"rank":"J","suit":"clubs"}],
   "hand_used":[{"code":100001,"rank":"A","suit":"spades"},{"code":400013,"rank":"K","suit":"diamonds"}],
   "hand_result":[{"code":100001,"rank":"A","suit":"spades"},{"code":400013,"rank":"K","suit":"diamonds"}],"is_refunded":false}],
  "losers":[{"seat_no":2,"user":"u1002","cards":[{"code":200009,"rank":"9","suit":"hearts"},{"code":300005,"rank":"5","suit":"clubs"}]}],
  "stats":null}}
```

### 3.4. Reglas de deduplicación y resincronización

- **Un evento por envío**, `seq` incremental por `session_id`. El receptor (`brain_receiver.py`) deduplica por `(session_id, seq)`: un `seq` repetido responde `200 {"ok": true, "duplicate": true}` sin guardarlo (verificado en la prueba de humo).
- **Huecos:** si llega `seq > last_seq + 1`, el receptor marca `"gap": true` en la respuesta y en el log, pero no pide reenvío. La recuperación la hace el emisor enviando un evento `snapshot` completo (nuevo `seq`, `type: "snapshot"`, con `seats[]`, `pots[]`, `community_cards` y `game_no` actuales). El snapshot es idempotente: el cerebro puede reemplazar su estado de mesa por el del snapshot sin duplicar la mano.
- **Múltiples pantallas redundantes:** `source_screen` distingue la procedencia (`sfs2x`, `hh`, `ppp`, …). El mismo hecho puede llegar dos veces desde dos pantallas distintas; el receptor **no** deduplica entre pantallas (el `seq` es por sesión de emisor, no global). La deduplicación entre pantallas es trabajo del cerebro: clave sugerida `(table_id, hand_id, type, actor_seat_no, amount)` dentro de una ventana corta, o preferir una pantalla canónica por mesa (`sfs2x` para la capa .NET; la pantalla `*Main` que corresponda al juego en el DEX). Esto queda como decisión del cerebro, no del emisor.
- **Resync inicial:** al arrancar una sesión, el primer evento debe ser un `snapshot` (seq 1) con el estado completo conocido; si el cerebro no reconoce la `session_id`, trata el primer `snapshot` como estado inicial.
- **Fuera de orden:** el receptor acepta `seq` menores que el máximo si no son duplicados (los guarda y marca hueco solo si falta un intermedio); el orden cronológico lo da `ts` + `seq`, no la llegada.

### 3.5. Qué necesito del cerebro de Hugo para adaptar el emisor

Para apuntar el emisor al cerebro real no hace falta tocar código, solo estos datos (sin credenciales; no se pide ninguna contraseña, token ni clave):

1. **Endpoint exacto:** ¿escucha en `POST /api/feed/event`? Si no, ¿qué ruta y método usa (p. ej. `/ingest`, `/events`, WebSocket)? ¿Y en qué host/puerto? Con eso basta `--receiver http://127.0.0.1:<puerto><ruta>` o `BRAIN_FEED_URL`.
2. **Formato esperado:** ¿acepta este JSON tal cual, o espera otra envoltura (p. ej. `{"event": {...}}`, NDJSON, un array por envío)? ¿Qué campos son obligatorios en su lado (¿`session_id`? ¿`seq`? ¿`hand_id` con otro formato?) y cuáles rechaza si van en `null`?
3. **Identificadores:** ¿cómo identifica él la mesa y la mano (¿`table_id` numérico? ¿`hand_id` con qué formato? ¿usa `gameNo`, `bettingId` o su propio id)? Si su `hand_id` difiere de `"<table_id>:<gameNo>"`, el emisor lo adapta en una línea (`hand_id()` en `feed_emitter.py`).
4. **Autenticación, si la hay:** ¿requiere cabecera (p. ej. `X-Api-Key`, `Authorization: Bearer …`)? En ese caso, indícame solo el **nombre de la cabecera y el esquema**, no el valor: el valor se pasaría por variable de entorno en el arranque, nunca se escribe en el informe ni en el código.
5. **Respuesta esperada:** ¿qué responde a cada evento (¿`{"ok": true}`? ¿un `ack` con `seq`? ¿códigos de error concretos)? El emisor hoy solo exige `{"ok": true}`.
6. **Qué hace con `snapshot` / resync:** ¿acepta un snapshot completo para resincronizar, o prefiere solo deltas? ¿Y con eventos duplicados (los ignora, los rechaza)?

Con esas 6 respuestas adapto el emisor en minutos. Sin ellas, la interfaz queda como propuesta validada solo contra el doble de prueba local.

### 3.6. Artefactos y prueba de humo (loopback, sin servidores externos)

| Artefacto | Ruta |
|---|---|
| Esquema | [feed_schema.json](sandbox://workspace/apk_lab/mock/feed_schema.json) |
| Ejemplos | [feed_example.json](sandbox://workspace/apk_lab/mock/feed_example.json) |
| Receptor (doble de prueba) | [brain_receiver.py](sandbox://workspace/apk_lab/mock/brain_receiver.py) |
| Emisor (mock SFS → receptor) | [feed_emitter.py](sandbox://workspace/apk_lab/mock/feed_emitter.py) |
| Decompilados nuevos | `output/analysis/brain/DWPokerHoldemModel.cs`, `STCard.cs`, `DWPokerOmahaNetworkController.cs`, `DWPokerAllInNetworkController2X.cs` |

Arranque:

```bash
cd ~/workspace/apk_lab/mock
python3 mock_sfs.py                 # TCP 127.0.0.1:9339 (mock SFS existente)
python3 brain_receiver.py           # HTTP 127.0.0.1:8765, POST /api/feed/event
python3 feed_emitter.py --session lab-20261130-001
# Apuntar al cerebro real (cuando se valide §3.5):
BRAIN_FEED_URL=http://127.0.0.1:<puerto><ruta> python3 feed_emitter.py --session lab-20261130-001
# O receptor en otro puerto/ruta:
BRAIN_FEED_PORT=8766 python3 brain_receiver.py
```

**Prueba de humo 1 (valores por defecto, 8765):** receptor + mock SFS + emisor en loopback. Resultado: **11 eventos enviados, 11 recibidos** (`snapshot`, `hand_started`, `hole_cards`, `community_cards`, `bet_turn`, `player_action`, `bet_option`, `pot_update`, `win_odds`, `showdown`, `hand_finished`), `GET /health` → `{"ok": true, "events": 11, "sessions": ["lab-smoke-001"]}`, log `feed_log.jsonl` con 11 líneas. Reenvío del evento seq 1 → `{"ok": true, "duplicate": true, "gap": false}` (deduplicación verificada). Servidores detenidos al final.

**Prueba de humo 2 (configurabilidad):** receptor en puerto **8766** por variable de entorno (`BRAIN_FEED_PORT=8766`, log `feed_log_8766.jsonl`) y emisor apuntado por `BRAIN_FEED_URL=http://127.0.0.1:8766`. Resultado: **11 eventos, 11 recibidos**, `health` → `events: 11, sessions: ["lab-config-001"]`. La interfaz es configurable por argumentos y variables de entorno; nada está hardcodeado a 8765 salvo como valor por defecto.

**Límites honestos del emisor:** la secuencia de eventos es guionizada con cargas útiles que usan los nombres de campo reales, y el mock SFS las re-emite como `extensionResponse` (claves `c`/`p`/`r`); no es tráfico real de servidor. El mock SFS usa JSON por línea, no el protocolo binario real de SFS2X. El receptor no es el cerebro de Hugo.

---

## 4. Siguiente paso práctico en laboratorio

### 4.1. Qué revisar puntualmente en DLLs/DEX (lo que falta para el cerebro)

1. **Modelos Omaha / All-In / Torneo:** decompilar `DWPokerOmahaModel`, `DWPokerAllInModel`, `DWPokerTournamentModel` (`CodeLib.dll`) y comparar sus campos con `DWPokerHoldemModel` (¿tienen los mismos `callChips` / `minRaiseChips` / `maxRaiseChips` / `pots`?). El asiento ya está comparado; el modelo de mesa, no.
2. **Aplicaciones Omaha / All-In:** `DWPokerOmahaApplication` / `DWPokerAllInApplication` — métodos `Sit`, `PlayerAct`, `MakeTurn`, `BetOption`, `ShowMeHoleCards`, `ShowWinner2X` (¿idénticos a Holdem o con diferencias de conteo de cartas?).
3. **`state` int de `g_getinfo`:** `GetPlayerStatus` solo mapea 1–9; buscar si existen valores de `state` para sentado fuera, desconectado o en espera de ciega en Holdem/Omaha/All-In (hoy van a `StatusEnum.None`).
4. **Nombres de campo PPP:** los campos de los mensajes `PPPPackage` están ofuscados con `Deobfuscator` (`PPPMain.java`, `ModGameManager.java`). Para mapear `table_id`, `uuid` y los campos de mano del DEX haría falta desofuscar estáticamente esas cadenas o capturar el protobuf ya parseado en `collectDataHandler`.
5. **`RequestData*` del DEX:** clases `RequestDataGameAction`, `RequestDataHandHistory`, `RequestDataAllPokerHistory` en `ModGameManager.java` — confirmar sus campos exactos (`Uuid`, `action`, `stacks`, `gameId`, `handId`, `gameType`) y el `GAME_ROOM_TYPE` usado en `get_all_poker_history`.
6. **HUD remoto GG:** si el cerebro quiere estadísticas de jugadores, la vía que existe en el código es la API remota `getDynamicHud*` / `getHandHistory` (cadenas en `AnyHelper_GG.cs`), no un cálculo local: habría que ver qué devuelve esa API en el mock, no buscar un cálculo que no está.

### 4.2. Cómo adaptar los mocks para probar la emisión de eventos JSON

- **Ya hecho:** `feed_emitter.py` inyecta la secuencia `g_*` en `mock_sfs.py` (vía `extension` con `c`/`p`/`r`) y la traduce a eventos del feed hacia `brain_receiver.py` o hacia el cerebro real (`--receiver` / `BRAIN_FEED_URL`).
- **Para probar otra variante:** cambiar `variant` y la longitud de `cards` en `SCRIPT` de `feed_emitter.py` (p. ej. 4 códigos en `g_dealhole` para Omaha) y comprobar que el receptor los acepta; el esquema no impone el conteo.
- **Para probar resync:** enviar dos veces el mismo `seq` (duplicado, ya verificado) y luego un `snapshot` con `seq` nuevo tras simular un hueco (p. ej. `--dry-run` saltando un `seq`); el receptor marca `"gap": true`.
- **Para probar el lobby:** `mock_lobby_ws.py` ya emite `lobby.servers` / `lobby.tables` con `SmartFoxConnectionInfo`; el paso siguiente sería un emisor que traduzca `lobby.tables` a eventos `snapshot` con `source_screen: "lobby_ws"` (hoy el emisor solo cubre la capa SFS2X).
- **Para probar el historial:** añadir al emisor una llamada a `get_hand_history` (DEX: `CSGetPokerHandResultByHandID{uuid, gameId, handId}`) como evento con `history_ref` relleno, una vez validado contra el cerebro qué formato espera para `history_ref`.

### 4.3. Separación honesta: qué existe y qué no

| Existe en el código decompilado | Aún no aparece en lo revisado |
|---|---|
| Estado de mesa completo por `g_getinfo` (mesa, ciegas, antes, botes, asientos, cartas, dealer) | PLO5/PLO6: ninguna mención |
| Cartas propias y comunitarias con codec int → `rank`/`suit` documentado | Doble board (DB): ninguna mención, ningún campo `board2` |
| Acciones y montos (`g_act`, `g_betoption`, `g_betturn`, `g_showdown`, `CSGameAction`) | Estadísticas HUD locales (VPIP/PFR/3-bet/c-bet, conteo de manos): no existen |
| Valor de mano y odds, calculados por el servidor | Historial local: solo petición remota (`get_hand_history`), sin almacén ni parser local |
| `gameNo` (mano, .NET), `tableId`, `bettingId` y `handId` (DEX) | `handId` en .NET: no existe (se construye `<table_id>:<gameNo>`) |
| `sitOut` / `sitOutInHand` (solo torneo) | `sitOut` en Holdem/Omaha/All-In: no existe el campo |
| Estado de asiento (`StatusEnum`, 15 valores) y de sala/usuario SFS | Estado "desconectado" por asiento: no existe como campo |
| `source_screen` distinguible (`sfs2x` vs. clases `*Main` del DEX) | Nombres de campo de mensajes PPP: ofuscados con `Deobfuscator` |

*Fin del informe. Todos los nombres, firmas y valores citados proceden de los archivos decompilados listados en el encabezado y en cada sección; lo no localizado se marca explícitamente como tal. La interfaz del §3 es una propuesta a validar contra el cerebro existente de Hugo, no un hecho sobre su cerebro.*
