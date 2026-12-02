# Mapa completo solo PP Poker (PPPoker) — PokerX v1.0.0030

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático local. Sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`; sin peticiones de red externas, sin cuentas reales.
- **Fecha:** 2026-11-30.
- **Alcance de este pase: SOLO PP Poker (PPPoker).** Las demás plataformas (GG, IDN, QQ, HH, SunCity, etc.) quedan fuera y se dejan para después, cuando el cerebro/servidor crezca. Quedan fuera, como siempre, `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Motivo:** Hugo dice que PP Poker es la plataforma que más se asemeja a su propio juego, que él creó, y que es la que les interesa.
- **Método:** Androguard 4.1.4 (parser DEX directo, por archivo) sobre los 16 `classes*.dex`; JADX 1.5.7 con OpenJDK 25, `--single-class`, para las clases MITM y los mensajes protobuf clave; relectura de los informes y decompilados ya existentes. Veredictos: **verificado** / **no localizado** / **no confirmable estáticamente**. Nada inventado: lo que no se pudo confirmar se marca como tal.

## Resumen ejecutivo

PP Poker no usa el puente 8852 ni las DLLs. **Toda la plataforma PPP vive en el DEX, sobre un proxy MITM de protobuf.** El cliente del juego PPP es Cocos/Java y está fuera de este APK; lo que PokerX hace es sentarse en medio de su tráfico TCP con `PPPMITMProxy` (servidor local 4000 ↔ servidor real del juego), registrar cada paquete como JSON con `PPPPackage.toLogString()` y reenviarlo por `Session.sendTraffic` al proceso PokerX (Netty 17770). **Ese log JSON es la fuente de extracción para el cerebro**: cada paquete trae `PacketId` (el nombre real del mensaje protobuf, leído del cable, no ofuscado), `PacketDirection`, `PacketData` (base64 del cuerpo) y `Json` (el mensaje ya parseado a JSON).

El protocolo es `shell/ppp`: **3.378 clases base** (23.656 con internas/Builder/OrBuilder) y **1.269 tipos de mensaje BRC/RSP/REQ**. Los mensajes que alimentan los 6 eventos del cerebro existen y están mapeados en §4: `TableStatus` (estado vivo de la mesa), `RoomInfo`/`ClubRoomInfo` (descriptor de mesa, variante, bomba, doble board), `DealerInfoRSP` (botón, ciegas, fichas iniciales), `RoundStartBRC` + `HandsInfo`/`CRoundRD`/`ActionRD` (cartas, board por calle, historial de acciones), `HandCardRSP` (cartas del héroe), `ActionBRC`/`ActionNotifyBRC` (acción en vivo), `WinnerRSP`/`WinningInfo` (ganadores) y `RoundOverBRC` (bote). Los valores numéricos de los enums clave quedaron cerrados en este pase (`GameMode`, `RoomType`, `RoomMode`, `ActionType`, `BombPotType`, `RoundStage`).

**Lo que falta para conectar el extractor real:** el adaptador actual solo traduce `g_*`/SFS (.NET); no hay ningún traductor de paquetes PPP todavía. Y hay tres incógnitas que solo se cierran con tráfico vivo en el emulador: (1) el codec de carta int → 2 caracteres del protocolo PPP (no está en el DEX; el codec `.NET` `ConvertCardFromCode` es de SFS, no de PPP), (2) cuál es exactamente el `hand_id` (candidato: `HandsInfo.id`, string, campo 1; no confirmado por consumo), y (3) la semántica exacta de `ActionBRC.chips` frente a `handChips` para la convención de montos del contrato.

## 1. El protocolo `shell/ppp` (y su gemelo `shell/fishpoker/protobuf`)

### 1.1. Tamaño y organización

| Paquete | Clases base | Mensajes BRC/RSP/REQ (base) | Papel |
|---|---|---|---|
| `shell/ppp` | 3.378 | 1.269 | Protocolo de PPPoker (este pase) |
| `shell/fishpoker/protobuf` | 2.851 | — | Mismos nombres de mensaje, paquete de la variante FishPoker (`PPPMITMProxy.RoomType.FishPoker`) |
| `shell/kkpoker/protobuf` | — | — | Variante KK (`RoomType.KKPoker`); fuera de este pase |

`PPPPackage.getClassByPkg` resuelve el nombre del mensaje (`proto_name`, sin el prefijo `"pb."`) al paquete según `PPPMITMProxy.roomType`: PPPoker → `shell.ppp.`, KKPoker → `shell.kkpoker.protobuf.`, FishPoker → `shell.fishpoker.protobuf.`, por `Class.forName(...).parseFrom(bytes)`. Es decir: **el mismo código de proxy sirve para las tres variantes cambiando solo el paquete de mensajes.**

### 1.2. Formato de cable de `PPPPackage` (verificado, JADX)

`PPPPackage.updateRaw()` / `parseRaw()` (`output/analysis/ppp/MITM/PPPPackage.java`):

```
[int32 pkg_len][int16 proto_name_len][proto_name bytes][int32 table_id][proto_body]
pkg_len = proto_name_len + 2 + 4 + len(proto_body)
```

En TCP, `PPPPackageDecoder` lee un `int32` de longitud, luego ese número de bytes, y reconstruye el `raw` (`PPPPackageDecoder.java`, 20 líneas); `PPPPackageEncoder` escribe `raw` tal cual. Campos del objeto: `date` (string), `direction` (1 = ClientToServer, 2 = ServerToClient), `msg` (mensaje protobuf parseado), `pkg_len`, `proto_body`, `proto_name`, `proto_name_len`, `raw`, `table_id`.

`PPPPackage.toLogString()` produce el JSON que el extractor debe leer:

```json
{
  "Date": "...",
  "Pid": "pid<uuid>",
  "Uuid": <uuid>,
  "PacketId": "<proto_name, p. ej. RoundStartBRC>",
  "PacketDirection": "ClientToServer" | "ServerToClient",
  "PacketData": "<base64 del cuerpo protobuf>",
  "location": "<Lobby|Club|Table>",
  "Json": { ...mensaje parseado... }
}
```

**Punto clave para el extractor:** el `PacketId` del log es el nombre real del mensaje leído del cable. Los nombres de paquete que `PPPBroadcastReceiver` construye al enviar sí van ofuscados con `Deobfuscator.getString(long)` (por eso no se citan como literales), pero los paquetes que llegan por el MITM se registran con su nombre verdadero. El extractor debe clasificar por `PacketId` del log.

### 1.3. Enums con valores numéricos (verificado, JADX — cierra un punto abierto)

`GameMode` (`shell/ppp/GameMode.java`, classes5.dex) — valores relevantes para PPP:

| Valor | Número | Valor | Número |
|---|---|---|---|
| `GAME_MODE_REGULAR` | 0 | `GAME_MODE_PLO_5_CARDS` | 10 |
| `GAME_MODE_PLO_6_CARDS` | 18 | `GAME_MODE_NLH_6_PLUS` | 12 |
| `GAME_MODE_ALLIN_FOLD` | 13 | `GAME_MODE_AOF_NLH` | 508 |
| `GAME_MODE_HUNTER` | 14 | `GAME_MODE_MYSTERY_BOUNTY` | 21 |
| `GAME_MODE_ZOOM` | 11 | `GAME_MODE_MTT_ENTITY` | 17 |
| `GAME_MODE_HiLo_PLO_4` | 500 | `GAME_MODE_HiLo_PLO_5` | 501 |
| `GAME_MODE_HiLo_PLO_6` | 506 | `GAME_MODE_MIXED_GAME_PLO_4` | 300 |
| `GAME_MODE_MIXED_GAME_PLO_5` | 301 | `GAME_MODE_REGULAR_CALLTIME` | 200 |
| `GAME_MODE_PLO_5_CARDS_CALLTIME` | 210 | `GAME_MODE_PLO_6_CARDS_CALLTIME` | 211 |

(Los sufijos `_CALLTIME`, `_72o`, `_FLOP` son variantes del mismo modo base; la lista completa está en `output/analysis/ppp/shell/GameMode.java`.)

| Enum | Valores (verificado) |
|---|---|
| `RoomType` | `TEST_ROOM`=0, `CUSTOM_ROOM`=1, `MTT_ROOM`=2, `SNG_ROOM`=3, `LADDER_ROOM`=4, `CLUB_ROOM`=5, `ALLIN_FOLD_ROOM`=6, `LOBBY_ROOM`=7, `OMAHA_ROOM`=8, `PINE_ROOM`=9, `OMAHA_SNG_ROOM`=10, `OMAHA_MTT_ROOM`=11, `MIXED_ROOM`=12, `SPINUP_ROOM`=13, `PUSOY_ROOM`=14, `TP_ROOM`=15, `COLOR_ROOM`=16, `TONGITS_ROOM`=17, `SEKA_ROOM`=18 |
| `RoomMode` | `ROOM_MODE_NONE`=0, `ROOM_MODE_LOBBY`=1, `ROOM_MODE_LADDER`=2, `ROOM_MODE_CLUB`=3, `ROOM_MODE_HALL`=4, `ROOM_MODE_OFFICIAL`=5 |
| `ActionType` | `ACTION_NONE`=0, `ACTION_FOLD`=1, `ACTION_CHECK`=2, `ACTION_CALL`=3, `ACTION_RAISE`=4, `ACTION_WAIT`=5, `ACTION_SITED`=6, `ACTION_BET`=7, `ACTION_SB`=8, `ACTION_BB`=9, `ACTION_ANTE`=10, `ACTION_FORCE_BB`=11, `ACTION_SYSTEM_FOLD`=12, `ACTION_SYSTEM_CHECK`=13, `ACTION_STRADDLE`=14, `ACTION_POT`=15, `ACTION_FAST_FOLD`=16, `ACTION_BOMBPOT_BB`=17 |
| `BombPotType` | `NONE_BOMBPOT_TYPE`=0, `HANDS_BOMBPOT_TYPE`=1, `SECONDS_BOMBPOT_TYPE`=2 |
| `RoundStage` | `ROUND_NONE`=0, `ROUND_PRE_FLOP`=1, `ROUND_FLOP`=2, `ROUND_TURN`=3, `ROUND_RIVER`=4, `ROUND_COMPLETE`=5 |

## 2. Mensajes PPP relevantes para una mano (campos confirmados)

Fuentes: JADX `--single-class` en `output/analysis/ppp/shell/` (30 archivos) y barrido Androguard en `output/analysis/ppp/key_getters.txt`. Tipos: `int`/`long`/`boolean`/`String`/`List<T>` según el decompilado. Los números entre paréntesis son los números de campo protobuf.

### 2.1. Descriptor de mesa

**`shell.ppp.RoomInfo`** (classes7.dex, 91 campos). Relevantes:

| Campo (nº) | Tipo | Uso en el feed |
|---|---|---|
| `roomid` (1) | int | `table` / `table_id` del contrato |
| `roomName` (2) | String | Nombre de la mesa |
| `blind` (4) | long | Ciega (valor de referencia; ver §4.1: `DealerInfoRSP` da `smallBlind`/`bigBlind` por separado) |
| `ante` (5) | long | Ante |
| `minBuyin` (6) / `maxBuyin` (22) / `defaultBuyin` (19) | long | Límites de compra |
| `seatNum` (9) | int | Nº de asientos |
| `roomType` (11) | enum `RoomType` | Tipo de sala |
| `gameMode` (38) | enum `GameMode` | **Variante** → `descriptor.variant` |
| `roomMode` (35) | enum `RoomMode` | Modo de sala |
| `bombpotType` (72) | int (enum `BombPotType`) | Tipo de bomba |
| `cycleBombpotHands` (73) / `cycleBombpotSeconds` (74) | int | Frecuencia de bomba |
| `handsToBombpot` (75) / `secondsToBombpot` (76) | int | Faltante para la próxima bomba |
| `isInBombpot` (77) | boolean | La mano actual es bomba |
| `isBombpotWithoutEvchop` (83) | boolean | Bomba sin reparto por EV |
| `bombpotAdditionalBoard` (80) / `additionalBoard` (81) | int | Flags de doble board |
| `minBombTimes` (78) / `maxBombTimes` (79) | int | Multiplicador de bomba (rango) |
| `clubid` (17), `clubName` (26), `ownerName` (3), `ownerid` (10) | int/String | Sala / club |
| `isRunMultiTimes` (23), `isEvchop` (52), `isInsurance` (24), `isJackpot` (70), `isCaptcha` (61) | boolean | Opciones de mesa |
| `calltimeType` (86), `calltimeMinutes` (41) | int | Call-time |

La misma configuración aparece al crear la sala (`CreateClubRoomREQ`, classes5.dex: mismos campos bomba + `gameMode`, `seatNum`, `blind`, `ante`, `minBuyin`, `maxBuyin`) y en `ClubRoomInfo` (classes5.dex, ~100 campos: `gameMode`, `roomType`, `bombpotType`, `additionalBoard`, `bombpotAdditionalBoard`, `isBombpotWithoutEvchop`, `currentPlayerNum`, `totalPlayerNum`, `players`, `waitUsers`, `seatNum`, `blind`, `ante`, `minBet`/`middleBet`/`highBet`, `isStarted`, `isSuspended`, `mttStatus`, `isMysteryBounty`, `isHunter`, `isSquidGame`, …) y en `LobbyRoomItem` (`gameMode`, `bombpotType`, `additionalBoard`, `bombpotAdditionalBoard`, `playerNum`, `minChips`/`maxChips`, `blindDesc`, `lobbyScore`).

**`shell.ppp.DealerInfoRSP`** (classes5.dex): `dealer` int (asiento del botón), `smallBlind` int, `bigBlind` int, `gameid` String (id de la mano candidata), `handsToBombpot` int, `isInSquidRound` bool, `startInfo` List<`StartInfo`> (por asiento: `seatid` int, `chips` long, `hunterBonus` long, `isInGame` bool, `squidChips` long, `squidMark` int).

### 2.2. Estado vivo de la mesa

**`shell.ppp.TableStatus`** (classes8.dex, `output/analysis/ppp/shell/TableStatus.java`) — el mensaje de estado completo, dentro de `TableStatusBroadcast.info`:

| Campo (nº) | Tipo | Uso |
|---|---|---|
| `isPlaying` (1) | boolean | Hay mano en curso |
| `actionIdx` (2) | int | Asiento al que le toca actuar |
| `dIdx` (3) | int | **Botón** (dealer) |
| `sbIdx` (4) / `bbIdx` (5) | int | Ciegas |
| `seat` (6) | List<`SeatStatus`> | Asientos (ver abajo) |
| `pool` (7) | List<Long> | Botes por calle |
| `stage` (8) | enum `RoundStage` | Calle actual (0–5) |
| `board` (9) | List<Integer> | Cartas comunitarias (códigos int) |
| `tid` (10) | int | Id de mesa |
| `multiBoards` (12) | List<`MultiBoard`> | Doble board |
| `curBlind` (20) | long | Ciega actual |
| `gameid` (16) | String | Id de la mano candidata |
| `gameType` (19) | int | Tipo de juego |
| `secondBoard` (29) | List<Integer> | Segundo board |
| `isFinalTable` (11), `isWaitSync` (14), `isShowCardEnable` (17), `isCompleteDiscard` (26), `isDuringDiscard` (28), `isInSquidRound` (30) | boolean | Estados |

**`shell.ppp.SeatStatus`** (classes7.dex, `output/analysis/ppp/shell/SeatStatus.java`): `seatid` int, `actionType` enum `ActionType` (última acción del asiento), `player` `UserBrief`, `handChips` long, `destopChips` long, `hasCard` bool, `card1`–`card6` int (cartas del asiento, visibles según `isSeeCard`), `status` int (valor sin decodificar — **no confirmable estáticamente qué número es cada estado**), `isEmpty` bool, `isInGame` bool, `waitBlind` bool, `isBooked` bool, `bookType` int, `clubName` String, `country` String, `gpsLat`/`gpsLon` long, `level` int, `vipLevel` int, `frameId` String, `hunterBonus` long, `squidChips` long, `squidMark` int, `rebuyLeftTime` int, `isSeeCard` bool, `isCompleteDiscard` bool, `tpActionType` int, `calltimeInfo`.

**`shell.ppp.UserBrief`**: `uid` long, `name` String, `iconUrl` String, `clubid` int, `clubName` String, `certification` int, `userPpglCountry` String. **El héroe se resuelve por `uid == PPPMain.gameData.uuid`** (ver §3.3); no hay ningún campo `kind:"yo"` en PPP — esa etiqueta es del contrato del cerebro, no del protocolo.

### 2.3. Manos, cartas y acciones

**`shell.ppp.HandsInfo`** (classes6.dex): `id` String (1) — **candidato a `hand_id`**; `hands` List<`PlayerHands`> (2); `board` List<Integer> (3); `multiBoards` List<`MultiBoard`> (4); `isInsurance` bool (5), `insuranceChips` long (6); `iBlind` long (7), `iStartTime` long (8); `kRound` List<`CRoundRD`> (9); `iAnte` long (10); `hunters` List<`HunterInfo`> (11); `gametype` int (12); `isEvchop` bool (13), `evchopProfit` long (14); `sevenDeuceWinner` List<`SevenDeuceUser`> (15); `bombpotChips` long (16); `isInDoubleBoard` bool (17); `secondBoard` List<Integer> (18); `getSquidMarkUid` int (19); `squidLoser`/`squidWinner` List<`SquidUserInfo`> (20/21). `HandsInfoRSP.info` es List<`HandsInfo`> (verificado).

**`shell.ppp.PlayerHands`**: `uid` long (1), `name` String (2), `cards` List<Integer> (3) — cartas mostradas al final; `profit` long (4), `position` int (5), `jackpotReward` long (6), `bIsShow` bool (7), `iBeginChip` long (8) — fichas al inicio de la mano; `bCardShow` bool (9), `playStatus` int (10), `ploloProfit`/`plohiProfit` long (11/12), `userDiscardCard` int (13), `sevenDeuceWin` bool (14), `sevenDeuceReward` long (15), `jackpotFee` long (16), `firstBoardProfit`/`secondBoardProfit` long (17/18), `jackpotFeeType` int (19).

**`shell.ppp.CRoundRD`** (por calle, dentro de `HandsInfo.kRound`): `stage` enum `RoundStage`, `action` List<`ActionRD`>, `card` List<Integer> (cartas nuevas de la calle), `secondBoardCard` List<Integer>, `iAllChips` long, `iPoolsChips` List<Long>, `poolInfo` List, `kHistoryRiskRD` List.

**`shell.ppp.ActionRD`**: `type` int (enum `ActionType`), `preType` int (acción previa — interpretación por nombre, no verificada por consumo), `chips` long, `seatid` int, `uid` long, `time` long, `mstime` long, `isAllin` bool.

**`shell.ppp.ActionBRC`** (acción en vivo, classes4.dex): `seatid` int (1), `actionType` enum `ActionType` (2), `chips` long (3), `handChips` long (4). **Semántica de `chips` frente a `handChips` no confirmada por consumo** (ver §4.4): por nombre, `chips` es el monto de esta acción y `handChips` el acumulado en la mano; hay que validarlo con tráfico vivo antes de usarlo para la convención de montos.

**`shell.ppp.ActionNotifyBRC`**: `seatid` int, `callNeedChips` long, `maxChipin` long, `minChipin` long — notificación de turno con lo que falta por igualar y los límites de subida. Útil para validar el `call` del contrato.

**`shell.ppp.RoundStartBRC`** (classes7.dex): `stage` enum `RoundStage` (1), `board` List<Integer> (2), `curBlind` long (3), `riverSqueeze` `RiverSqueeze` (4: `isRiverSqueeze`, `squeezeSecond`, `squeezeTime`, `uid`, `name`), `secondBoard` List<Integer> (5).

**`shell.ppp.RoundOverBRC`**: `pool` List<Long> (1) — botes al cerrar la calle/mano.

**`shell.ppp.HandCardRSP`** (classes6.dex): `card1`–`card6` int (1–5, 7), `defaultCard` int (6), `canViewHand` bool (8), `isAllin` bool (9). Hasta 6 cartas: cubre Hold'em (2), PLO4 (4), PLO5 (5) y PLO6 (6).

**`shell.ppp.BombPotStartBRC`** (classes4.dex): `roomid` int (1), `startBrc` `RoundStartBRC` (2), `handCard` `HandCardRSP` (3), `actions` List<`ActionBRC`> (4), `roundOver` `RoundOverBRC` (5), `bombpotTimes` int (6), `backs` List<`ChipsBackBRC`> (7). `ChipsBackBRC`: `seatid` int, `chips` long.

**`shell.ppp.MultiBoard`**: `boards` List<Integer> (repetido de códigos int de carta). `shell.ppp.JackPotMultiBoardBRC`: `jackpotBrc` List<`MultiBoard`>.

**`shell.ppp.WinnerRSP`**: `winner` List<`WinningInfo`> (1), `profit` List, `currentProfit` List, `rabbit` , `ko`, `mysteryBounties` List, `calltimeInfo` List. `WinningInfo`: `seatid` int, `uid` long, `chips` long, `type` int, `poolid` int, `handPoint` int, `evchopChips`/`evchopProfit`/`userEvchopProfit` long, `insuranceChips` long, `jackpotFee` long, `boardIndex` int, `ploloWinType` String, `evchopFee` long.

**`shell.ppp.AnteBRC`**: `ante` long, `info` List<`AnteInfo`> (`seatid` int, `ante` long). **`shell.ppp.AddonBRC`**: `seatid` int, `chips` long, `code` int. **`shell.ppp.BlindStatusBRC`**: `ante`/`blind`/`curBlind` long, `nextAnte`/`nextBlind` long, `currentBlindLevel` int, `started` bool, `time` long.

**Estadísticas de sala (existen en protocolo, con matices):** `shell.ppp.RoundVpipBRC`: `roomid` int, `gameid` String, `userVpip` List — VPIP por usuario en broadcast (tipo de `UserVpip` no extraído en este pase; **no confirmable** si trae PFR/3-bet). `shell.ppp.GameDataRSP`: `totalHands`/`totalGames`/`totalProfit`/`totalFee` long, `totalSpinupBuyin`/`totalSpinupProfit`/`totalSpinupReward` long, `nowTime` long, `set` List — estadísticas de sesión, no de mesa en vivo. No se encontró ninguna tabla VPIP/PFR/3-bet/c-bet por asiento: el cerebro las calcula desde los eventos, como ya decía el contrato.

**Variante FishPoker:** `shell.fishpoker.protobuf.RoomInfo`/`HandsInfo`/`ActionBRC`/`MultiBoard`/`ClubRoomInfo`/`CreateClubRoomREQ`/`DealerInfoRSP` tienen los mismos getters relevantes (`getGameMode`, `getBombpotType`, `getIsInBombpot`, `getHandsToBombpot`, `getSecondsToBombpot`, `getBombpotAdditionalBoard`, `getBoard`, `getMultiBoardsList`, `getBombpotChips`, `getIsInDoubleBoard`, `getSecondBoard`, `getActionType`, `getChips`, `getHandChips`, `getSeatid`). El mapeo de §4 vale para ambas variantes cambiando solo el paquete.

### 2.4. Acciones que se envían (REQ usados por `PPPBroadcastReceiver`)

`PPPBroadcastReceiver.onActionReceived` (`output/analysis/click/jadx/PPPBroadcastReceiver.java`) construye y envía por `PPPMain.proxy.sendPkgToServer(new PPPPackage(<nombre ofuscado>, bytes, tableId))`:

| Acción SCAction | Mensaje | Campos que fija |
|---|---|---|
| RAISE / BET | `ActionREQ` (`actionType` 1, `chips` 2) | `actionType=ACTION_RAISE` (caso RAISE) / `ACTION_BET` (caso BET), `chips=(long) amount`; CALL fija `chips=0` |
| CHECK | `ActionREQ` | `actionType=ACTION_CHECK`, `chips=amount` |
| CALL | `ActionREQ` | `actionType=ACTION_CALL`, `chips=0` |
| FOLD | `ActionREQ` | `actionType=ACTION_FOLD`, `chips=amount` |
| CALLTIME | `CallTimeREQ` (sin campos) | Vacío; `tableId` del JSON de argumentos |
| RUN_TWICE subtype 1–3 | `RunItMultiTimesREQ` (`uid`, `times`) | `uid=gameData.uuid`, `times=subtype`; `appendInt32Field(bytes, 3, riskPoolId)` |
| RUN_TWICE subtype 0 | `QuitRisk` (`uid`) | `uid=gameData.uuid`; `appendInt32Field(bytes, 2, riskPoolId)` |
| RUN_TWICE subtype 4–5 | `RunItMultiTimesAcceptREQ` (`toUid`, `fromUid`, `isAccept`) | `toUid=uuid`, `fromUid=amount` (o `riskFromUid` si amount=0), `isAccept=(subtype==4)` |
| ROWS_DENIED | — (solo listas locales) | Rellena `disabledRowsList` / `notRecommendedRowsList` desde el JSON |
| TAP_PLAYER | `UserTotalDataREQ` (`roomid`, `uid`, `reqType=2`, `dataType`) | Datos del jugador objetivo |
| SCANTABLES | `ClubRoomREQ` (`clubid`, `amount=1000`, `isServerFilter=true`, `startIndex=1`, `isValidFilter=false`, `filter=ClubRoomFilter{clienMark=1, roomType=0, isExcludeFull=false, isPlaying=false}`) | Búsqueda de mesas |
| OPENTABLE | `EnterRoomREQ` (`roomid`, `clubid`, `ip=gameData.ip`, `tid=-1`) | Entrar en mesa |
| OFCPUT | `PineActionREQ` (`headCard`, `middleCard`, `tailCard` desde `OFCPack`) | Pineapple/OFC |
| SITIN subtype 1 | `JoinWaitListREQ` (vacío) | Unirse a lista de espera |
| SITIN | `SitDownREQ` (`chips`, `seatid`, `ip`, `gpsLat`, `gpsLon`) | Sentarse con fichas |
| SITOUT subtype 1 | `RefuseSitDownREQ` (`roomid`) | Rechazar sentarse |
| SITOUT | `LeaveRoomREQ` (vacío) | Levantarse |
| USER_DATA | `UserTotalDataREQ` (`uid`, `roomid`, `dataType`, `reqType`) | Datos de usuario |
| BUYIN subtype 0 | `ExchangeChipsREQ` (`chips=(long) amount`) | Comprar fichas |
| BUYIN subtype 1 | `AddonREQ` (`addonMultiple` del JSON) | Add-on |
| BUYIN subtype 2 | `RebuyREQ` (`chips`, `isRebuy`, `rebuyMultiple` del JSON) | Rebuy |
| EXIT | `LeaveRoomREQ` (vacío) | Salir |
| PREFOLD | `PreActionREQ` (`type=PREFOLD_TYPE=1`, `chips=0`) | Prefold |
| `onMessageShow` con texto de conejo | `ShowRabbitCardREQ` (`uid=gameData.uuid`) | Ver carta rabbit |

`appendInt32Field(bytes, fieldNo, value)` añade un campo varint protobuf al final del mensaje serializado (se usa para `riskPoolId`, que no es campo declarado de esos REQ).

## 3. Flujo completo PPPMain / MITM / conectores

### 3.1. Arranque (`PPPMain` constructor, `output/analysis/decision/jadx/PPPMain.java`)

1. `setReceiver(new PPPBroadcastReceiver(mApp, this))` — receptor de órdenes CC.
2. `new PPPGameConnector(18999, mApp, lo, pkgsLo)` — servidor Netty local 18999.
3. `loadPreferences()` — `RemotePreferences`, `working_mode` (int, default 0), `spoof_gps_lat/lon` (dobles parseados de strings con reemplazo de `,` por `.`).
4. `requestIpAndGps()` — HTTP GET a `getIpCheckUrl()` (URL ofuscada, **no confirmable estáticamente**); la respuesta JSON rellena `gameData.ip`, `gps_lat`, `gps_lon` (long).
5. `new WSPppServer(new InetSocketAddress(<host ofuscado>, 16633), lo, pkgsLo, this)`; `setReuseAddr(true)`; `wss.start()`. **Puerto 16633 confirmado; host ofuscado, no confirmable.**
6. `gameData` estático (`pppGameData`): `uuid` long (0), `tableId` int (0), `ip` String, `gps_lat`/`gps_lon` long, `spoof_gps_lat/lon` double, `riskPoolId` int (0), `riskFromUid` long (0). `serverCount = 4000` (el proxy usa el puerto local 4000; `startProxy` devuelve `serverCount - 1` = 3999).

### 3.2. El proxy MITM (`output/analysis/ppp/MITM/`)

`PPPMITMProxy(int localPort, String remoteHost, int remotePort, RoomType, Logger)`:

- Crea `PPPMITMServer(this, localPort, logger)` — `ServerBootstrap` Netty, `NioServerSocketChannel`, `TCP_NODELAY`, pipeline `PPPPackageEncoder` + `PPPPackageDecoder` + handler. Escucha en **4000** (local). `run()` levanta el servidor en un hilo aparte.
- Crea `PPPMITMClient(this, remoteHost, remotePort, logger)` — `Bootstrap` Netty, `NioSocketChannel`, `SO_KEEPALIVE`, `TCP_NODELAY`, `CONNECT_TIMEOUT_MILLIS=5000` (`Level.TRACE_INT`), `IdleStateHandler(20, 0, 0)` (20 s sin leer → se fuerza reconexión y `disconnectAll()`).
- `sendPkgToServer(PPPPackage)`: `parseRaw()`, `direction=1`, `date=Utils.getDate()`, pasa por cada interceptor (`onClientRequest`; si alguno devuelve `null`, se descarta), y `mitmClient.send(pkg)`. Si no hay canal activo, el paquete se encola en un buffer de **hasta 1000** paquetes (se descarta el más antiguo) y se envía al conectar (`sendBuffer()`).
- `sendPkgToClient(PPPPackage)`: igual en sentido inverso, `direction=2`, interceptores `onServerResponse`, `mitmServer.send(pkg)` a todos los canales de cliente.
- `repoint(host, port)`: cambia el destino, `stop()` + `run()` del cliente. Reintento de conexión cada **5 s** mientras haya clientes conectados al servidor local (`shouldBeConnected()` = `mitmServer.channels.size() > 0`); si no hay clientes, no reintenta.
- `PPPMITMServer.ServerHandler.channelActive` añade el canal y arranca el cliente MITM (`proxy.getMitmClient().run()`); `channelInactive` lo detiene. Es decir: **el proxy solo conecta al servidor real cuando el juego está conectado al proxy local.**

`PPPMITMInterceptor` (interfaz, 12 líneas): `onClientRequest(PPPPackage)` y `onServerResponse(PPPPackage)`; `PPPMain` la implementa.

### 3.3. Qué hace `PPPMain` con cada paquete

**`onClientRequest(pkg)`** (cliente → servidor):

- `pkgsLo.info(pkg.toLogString())` y `Session.sendTraffic(logString)` — **aquí sale la telemetría**.
- Si `pkg.table_id != 0`, `gameData.tableId = pkg.table_id`.
- Si `proto_name` contiene cierta cadena ofuscada, `gameData.uuid = (Long) PPPPackage.getField(pkg.msg, <campo ofuscado>)` — el campo es el uid del login; **el nombre del mensaje y del campo son ofuscados, no confirmables estáticamente** (candidato: respuesta de login; no se afirma).
- Si el proto es de lista de mesas (dos nombres ofuscados) y `table_id` está en `disabledRowsList`, devuelve `null` (bloquea el paquete) y muestra el mensaje en overlay (`Session.showMessage`).

**`onServerResponse(pkg)`** (servidor → cliente):

- Igual: log + `Session.sendTraffic(logString)`; `gameData.tableId` si viene.
- Si el proto es `ShowCaptchaRSP` (nombre ofuscado), `sendCaptcha(pkg)` y devuelve `null` (**consume el paquete: el juego no lo ve**).
- Si `working_mode > 1` y el proto es `RunItMultiTimesPush`, guarda `gameData.riskPoolId = data.pools(0).poolid` y devuelve `null` (consume). Si es `RunItMultiTimesWaiting`, guarda `riskPoolId` y `riskFromUid = waiting.getFromUid()` y devuelve `null` (consume).
- Si el proto contiene cierta cadena ofuscada (sala de club), devuelve `processClubRoomRSP(pkg)` (reescribe los nombres de sala: prefijo para mesas deshabilitadas/no recomendadas, fecha en caso contrario).
- Si no, devuelve el paquete tal cual (pasa).

**`sendCaptcha(pkg)`:** `ShowCaptchaRSP.getType()`: tipo 0 → `CaptchaREQ` con `slideParameter`; tipo 1 → con `iconParameterList`; tipo 2 → `numParameter = sum(numParameterList)`. Espera aleatoria de 0–2 s (`new Random().nextInt(3)`), en un hilo aparte, y lo envía con `proxy.sendPkgToServer(new PPPPackage(<nombre ofuscado>, bytes, gameData.tableId))`.

**`sendMultiTimes(pkg)`:** ante `RunItMultiTimesPush`, espera `timeLeft - 10` s (aleatorio dentro) y envía `RunItMultiTimesREQ{uid=gameData.uuid, times=2}` — el 2 es fijo. **Ojo: en el decompilado de `PPPMain.java` no se localizó ningún llamador de `sendMultiTimes`** (solo su definición, línea 251); el camino vivo de run-it-twice en `onServerResponse` es el de consumo + `riskPoolId`/`riskFromUid` para que el receptor CC lo resuelva con `RunItMultiTimesREQ`/`RunItMultiTimesAcceptREQ` (§2.4). **No se afirma que `sendMultiTimes` se ejecute.**

**`processClubRoomRSP(pkg)`:** reconstruye el mensaje de salas de club campo a campo (`PPPPackage.getField`/`setField` por nombre ofuscado) y devuelve un `PPPPackage` nuevo con el mismo `tableId`.

### 3.4. Los tres canales locales (puertos confirmados)

| Canal | Puerto | Clase | Qué dato cruza | Sentido |
|---|---|---|---|---|
| MITM local (servidor) | **4000** | `PPPMITMServer` ← `PPPMITMProxy` | Paquetes protobuf PPP completos (juego ↔ proxy) | Ambos |
| MITM remoto (cliente) | variable | `PPPMITMClient` | Paquetes PPP hacia el servidor real del juego (host/puerto de `startProxy`) | Ambos |
| WS local | **16633** | `WSPppServer` | GPS al conectar; `[PPP_SCENE]::…`; JSON `gserver_ip`/`gserver_port` o `standby_server` | Cliente local → módulo |
| Netty local | **18999** | `PPPGameConnector` | Mensajes base64 del cliente del juego; solo se registran (`Utils.base64_decodeS(str)`), no se reenvían a `sendTraffic` | Juego → módulo (log) |
| Netty proceso PokerX | **17770** | `NetServerLocal` ← `NetClientLocal` (en `AppLoader`) | `PkgLocal{tag:"traffic", msg:<toLogString JSON>}` (y `tag:"input"`, `"cc"`, `"broadcast"`, `"init_room"`) | Módulo → proceso PokerX |

**`WSPppServer.onMessage` (decisión del proxy):** si el mensaje contiene `"[PPP_SCENE]::"`, actualiza `PPPMain.mLocation` (`MainScene.unity` → `Lobby`; `ClubScene.unity`/`CreateRoomScene.unity` → `Club`; `MultiTableScene.unity` → `Table`). Si es JSON: si no hay proxy y hay caché válida (`PREF_LAST_IP`/`PREF_LAST_PORT`/`PREF_IS_VALID_SERVER`, y no es `127.0.0.1`/`localhost`), arranca el proxy desde caché. Si trae `gserver_ip`/`gserver_port` no local, lo usa; si es local o falta, toma el primer `standby_server` no local (array de `[ip, puerto]`). Si el servidor es el mismo que el cacheado y el proxy ya arrancó, no reinicia. Guarda el servidor en prefs y llama `main.startProxy(ip, port)` (o `repoint` si el proxy ya existe). **Conclusión: el servidor real del juego lo decide el cliente local por WS 16633, no el APK; por estático no se conoce ningún host real de producción** (punto que sigue abierto, como antes).

**`WSPppServer.onOpen`:** guarda `clientConn` y envía el GPS: `{"type":"gps","lat":<spoof_gps_lat>,"lon":<spoof_gps_lon>}` (de `PPPMain.getGps()`, que lee las prefs remotas).

**`Session.sendTraffic(str)`** (`output/analysis/click/jadx/Session.java`, líneas 148–156): construye `PkgLocal{tag:"traffic", msg:str}` y, si `AppLoader.ip` no está vacío, añade `,"ip":"..."` al JSON; lo envía por `AppLoader.conn.sendMessage(PkgLocal.serialize(...))` → `NetClientLocal` → `NetServerLocal:17770` (proceso PokerX) → CC/cerebro. `sendInput` y `sendBroadcastFromXposed`/`sendBroadcastFromMain` usan el mismo canal con otros `tag`.

## 4. Extracción para el cerebro: mensaje PPP → evento del contrato

El contrato (Hugo, 2026-11-30 01:00): `POST /api/feed/event` con `table`, `session`, `seq` (desde 1, +1), `type` en {`snapshot`, `hand_start`, `hero_cards`, `board`, `action`, `hand_end`}, `hand_id` obligatorio en los eventos de una mano, `source_screen` siempre. Montos en fichas de mesa: `call` = lo que añade, `bet`/`raise` = total de calle, `post` = lo que pone, `fold`/`check` sin `amount`. `hero_cards` antes de la primera acción del héroe (el posteo cuenta como acción). Doble board con `boards: [[...],[...]]`. `hand_kind` en `hand_start` (sin inventar `"normal"`), `special_hands` en `snapshot`.

### 4.1. Tabla mensaje → evento

| Evento del cerebro | Fuente PPP (verificado) | Campos que lo rellenan |
|---|---|---|
| `snapshot` | `RoomInfo` + `ClubRoomInfo` + `TableStatus` + `DealerInfoRSP.startInfo` | `seats`: `TableStatus.seat` (`SeatStatus.seatid`, `player.name`/`uid`, `handChips`/`destopChips` — ver §4.4 —, `status`, `isEmpty`, `isInGame`); exactamente un `kind:"yo"` = asiento con `player.uid == gameData.uuid`. `descriptor`: `variant` ← `RoomInfo.gameMode` (enum, §1.3); `boards` ← `additionalBoard`>0 o `multiBoards` no vacío (1 o 2); `format` ← `RoomType`/`RoomMode` (cash/MTT/SNG, inferido por nombre, no por un campo `format`); `sb`/`bb` ← `DealerInfoRSP.smallBlind`/`bigBlind` (int); `special_hands` ← §4.3. `hand` (si hay mano en curso): `TableStatus.isPlaying` + `HandsInfo` si está disponible |
| `hand_start` | `DealerInfoRSP` (+ `RoundStartBRC.stage=ROUND_PRE_FLOP`) | `hand_id` ← §4.2 (candidato `HandsInfo.id` / `DealerInfoRSP.gameid` / `TableStatus.gameid`); `button` ← `DealerInfoRSP.dealer` (int) o `TableStatus.dIdx`; `hand_kind` ← §4.3 |
| `hero_cards` | `HandCardRSP` (o `SeatStatus.card1..card6` del asiento del héroe) | `cards` ← `HandCardRSP.card1..cardN` según variante (2/4/5/6), solo si `canViewHand`; codec int → 2 caracteres **pendiente** (§4.4). Debe emitirse antes del primer `post` del héroe: en PPP los posteos llegan como `ActionBRC` con `actionType=ACTION_SB/ACTION_BB/ACTION_ANTE` (8/9/10) o `AnteBRC`, así que el extractor debe encolarlos hasta tener `HandCardRSP` |
| `board` | `RoundStartBRC.board`/`secondBoard` por `stage`; `HandsInfo.board`/`secondBoard`; `CRoundRD.card`/`secondBoardCard` por calle; `TableStatus.board`/`secondBoard`/`multiBoards` | `street` ← `RoundStage` (2=flop, 3=turn, 4=river) o `CRoundRD.stage`; `cards` = SOLO las nuevas (3/1/1) — `RoundStartBRC.board` es la lista acumulada o la de la calle según el mensaje (ver §4.4); en doble board, `boards: [[...],[...]]` desde `secondBoard`/`multiBoards`/`MultiBoard.boards` |
| `action` | `ActionBRC` (en vivo) y `CRoundRD.action` (`ActionRD`, historial por calle) | `seat` ← `seatid`; `action` ← `ActionType` (1=fold, 2=check, 3=call, 7=bet, 4=raise, 8=SB/9=BB/10=ante/17=bombpot→`post`, 15=`ACTION_POT`→`bet` en pozo_fold, 14=straddle→`post`); `amount` ← §4.4. `ActionNotifyBRC.callNeedChips` valida el `call` |
| `hand_end` | `WinnerRSP` (+ `RoundOverBRC.pool`, `HandsInfo.hands[].profit`) | `winners` ← `WinnerRSP.winner` (`WinningInfo.seatid`); `TableGameOverRSP.type` marca el fin de mesa (no de mano) |

### 4.2. `hand_id`: candidato, no confirmado

No hay ningún campo llamado `handId` en `shell/ppp`. Candidatos, por orden:

1. **`HandsInfo.id`** (String, campo 1) — el id de la mano dentro del historial de manos (`HandsInfoRSP.info` es la lista de manos). Es el mejor candidato: es string, es por mano y viaja con todo el estado de la mano.
2. **`DealerInfoRSP.gameid`** (String) y **`TableStatus.gameid`** (String) — id de la partida en curso; `RoundVpipBRC.gameid` usa el mismo.
3. **`PPPPackage.table_id`** (int) — **no es `hand_id`**: es el id de mesa/sala y es estable entre manos.

**Veredicto: no confirmable estáticamente.** Ninguna clase `hhpokerx` consume `HandsInfo.id` ni `TableStatus.gameid` (el MITM solo los registra). El extractor debe tomar `HandsInfo.id` como `hand_id` y validarlo en tráfico vivo: si dos manos seguidas cambian de `id`, es correcto; si no, usar `gameid` de `DealerInfoRSP`/`TableStatus`.

### 4.3. `hand_kind` y `special_hands` desde PPP (verificado)

- `RoomInfo.bombpotType` (0=NONE, 1=HANDS, 2=SECONDS) + `cycleBombpotHands`/`cycleBombpotSeconds` + `isInBombpot` → `special_hands: {"bomba": {"every": <cycleBombpotHands o "todas" si cycleBombpotHands==1>, "multiplier": <minBombTimes..maxBombTimes, solo si se muestra>}}`. **No hay un `multiplier` fijo "5×" en el código** (ya verificado en el contrato): `minBombTimes`/`maxBombTimes` son el rango, no una constante.
- `BombPotStartBRC` (mensaje propio al inicio de la mano bomba, con `bombpotTimes` y `startBrc`=`RoundStartBRC`) → `hand_kind="bomba"` para esa mano, sin esperar a `RoomInfo`.
- `HandsInfo.isInDoubleBoard` / `RoomInfo.additionalBoard` / `bombpotAdditionalBoard` → doble board, no un `hand_kind` distinto.
- `pozo_fold`: **no existe ese nombre en PPP** (0 resultados; lo más cercano es `GAME_MODE_ALLIN_FOLD` / `AOF_NLH`, que es all-in-or-fold, distinto). El patrón se reconoce por el flujo, no por un campo: en bomba, tras el flop solo `ACTION_POT` (15) frente a `ACTION_FOLD` (1). Si la sala anuncia otro tipo, se registra con el nombre exacto que anuncie, sin renombrar (regla del contrato).
- Si `hand_start` llega sin `hand_kind` y sin `BombPotStartBRC`: no se asume `"normal"`; se deriva solo de `special_hands` con bomba permanente (`every=1` o `"todas"`), como ya hace el feeder.

### 4.4. Incógnitas que solo se cierran con tráfico vivo

| Incógnita | Estado | Cómo se cierra |
|---|---|---|
| **Codec de carta int → 2 caracteres en PPP** | **No localizado.** Los códigos de carta en `HandCardRSP.card1..6`, `PlayerHands.cards`, `RoundStartBRC.board`, `HandsInfo.board`, `TableStatus.board`, `SeatStatus.card1..6` son `int` sin conversor en el DEX (el juego Cocos los interpreta fuera del APK). El codec `.NET` `ConvertCardFromCode` (`suit*100000+rank`) es de SFS/`STCardData`, **no de PPP**: no se puede asumir que sea el mismo. Hipótesis a probar: (a) mismo esquema `suit*100000+rank`; (b) índice 0–51 (rango×4+palo o palo×13+rango). | En el emulador, correlacionar los int del log con cartas conocidas de una mano de prueba (el propio juego de Hugo, con cartas fijadas) |
| **`ActionBRC.chips` vs `handChips`** | **No confirmable por consumo.** Por nombre: `chips` (3) = monto de esta acción; `handChips` (4) = acumulado del asiento en la mano. Para el contrato hace falta: `call` = lo que añade (si `chips` ya es lo añadido, directo; si es el total, restar el total de calle previo), `bet`/`raise` = total de calle (acumular por calle con `CRoundRD`/`ActionRD`). | Tráfico vivo con montos conocidos; validar contra `ActionNotifyBRC.callNeedChips` |
| **`RoundStartBRC.board`: ¿acumulado o solo nuevas?** | **No confirmable.** `CRoundRD.card` es por calle (con `stage`), así que el extractor debe preferir `CRoundRD` para el `board` por calle; `RoundStartBRC.board`/`HandsInfo.board` son el board completo y sirven para validar, no para emitir directamente. | Tráfico vivo: comparar `board` en flop/turn/river |
| **`SeatStatus.status` (int) y `PlayerHands.playStatus` (int)** | **No confirmable.** Los valores numéricos de cada estado no están decodificados en el DEX. | Tráfico vivo con asientos en estados conocidos |
| **`RoomInfo.blind` (long) frente a `DealerInfoRSP.smallBlind`/`bigBlind`** | Parcial. `RoomInfo` trae un solo `blind` (long) + `ante`; `DealerInfoRSP` trae ambos. Para `sb`/`bb` del descriptor, usar `DealerInfoRSP`; no dividir `blind/2` sin validar. | Tráfico vivo |
| **Estadísticas de sala** | Parcial. `RoundVpipBRC.userVpip` existe (VPIP en broadcast); PFR/3-bet/c-bet no aparecen como campos. El cerebro las calcula desde los eventos. | No bloquea el feed |
| **Estado de asiento (desconectado / sitting out)** | **No localizado en PPP.** No hay campo de desconexión por asiento en `SeatStatus` (solo `isEmpty`, `isInGame`, `waitBlind`, `status` sin decodificar). En el feed va como opcional/null si no se conoce. | Tráfico vivo / `status` decodificado |

### 4.5. Datos adicionales del flujo (contrato §"Additional data")

- **Room ID y nickname por jugador:** `RoomInfo.roomid`/`roomName`/`clubid`/`clubName`; `SeatStatus.player` (`UserBrief.uid`, `name`, `iconUrl`); `PlayerHands.uid`/`name`. **Verificado.**
- **Estado de cada asiento:** `SeatStatus` (`status`, `isEmpty`, `isInGame`, `waitBlind`, `isBooked`) — ver §4.4 (valores de `status` sin decodificar). **Parcial.**
- **Estadísticas de sala tal como se muestran:** `RoundVpipBRC` (VPIP) y `GameDataRSP` (totales de sesión) existen; no hay un panel de estadísticas por asiento con etiqueta y nº de manos en el protocolo. Si la pantalla del juego de Hugo muestra alguna, debe enviarse tal cual, sin renombrar ni inventar. **Parcial.**

## 5. Brechas: qué traduce hoy el adaptador y qué falta

Estado actual (`feeder/adapter.py`, `feeder/flows.py`, `mock/feed_emitter.py`):

| Capacidad | Estado hoy | Falta para PPP |
|---|---|---|
| Entrada JSON/JSONL/stdin o mock SFS | **Verificado** (`adapter.py`, 18 tests OK) | Entrada de log MITM: leer líneas `toLogString` JSON (`PacketId`, `PacketDirection`, `Json`) y clasificar por `PacketId` |
| `g_getinfo` → `snapshot`, `g_startgame` → `hand_start`, `g_dealhole` → `hero_cards`, `g_dealtcard` → `board`, `g_act` → `action`, `g_showdown` → `hand_end` | **Verificado** (SFS/.NET) | Traductor PPP: `RoomInfo`/`TableStatus`/`DealerInfoRSP` → `snapshot`; `DealerInfoRSP`/`RoundStartBRC` → `hand_start`; `HandCardRSP` → `hero_cards`; `RoundStartBRC`/`CRoundRD` → `board`; `ActionBRC`/`ActionRD` → `action`; `WinnerRSP` → `hand_end` |
| `ActionType` 15 (`ACTION_POT`) → `bet`, 17 (`ACTION_BOMBPOT_BB`) → `post` | **Verificado** (`ACT_MAP_INT` en `adapter.py`) | Tabla completa `ActionType` 0–17 → acción del contrato (fold/check/call/bet/raise/post; 5=WAIT, 6=SITED, 12/13=SYSTEM_FOLD/CHECK, 16=FAST_FOLD → qué hacer con ellos: definir, no inventar) |
| `GameMode` → `variant` del descriptor | **Parcial** (`_GAME_MODE_VARIANT` por subcadena: PLO_6/PLO_5/PLO_4/OMAHA/NLH/HOLD) | Tabla exacta por valor numérico (§1.3) + `RoomType`/`RoomMode` → `format` |
| `hand_kind` / `special_hands` / doble board | **Verificado** (feeder + receiver) | Alimentarlos desde `RoomInfo`/`BombPotStartBRC`/`HandsInfo` en vez de desde `g_*` |
| Montos con totales de calle, `hero_cards` antes del primer post, resync | **Verificado** (test_smoke 9/9, test_adapter 18/18) | Reutilizable tal cual; solo cambia la fuente de los datos |
| Codec de carta | **Verificado para SFS** (`card_from_code`, `suit*100000+rank`) | **Codec PPP pendiente** (§4.4): módulo aparte, sin asumir el de SFS |
| `hand_id` | Se deriva de `gameNo` en SFS (`f"{table}:{gameNo}"`) | Regla PPP pendiente (§4.2): `HandsInfo.id` como candidato |

**Conclusión de brechas:** el feeder, la sesión, el cliente y el doble del cerebro **no necesitan cambios** para PPP: el trabajo es un traductor nuevo (entrada = log MITM PPP, salida = los 6 eventos del contrato) más la resolución de las 3 incógnitas de §4.4. No hay que tocar `feeder/` ni `mock/` en este pase; el traductor se añadiría como módulo nuevo cuando Hugo lo pida.

## 6. Próximos pasos ordenados (laboratorio, sin servidores reales ni cuentas reales)

1. **Lector de log MITM PPP** (nuevo módulo en `feeder/`, stdlib): leer líneas `toLogString` JSON, clasificar por `PacketId` + `PacketDirection`, y extraer el `Json` ya parseado. Sin esto no hay extractor PPP: es el primer paso y no requiere el emulador.
2. **Traductor PPP → 6 eventos** (nuevo módulo, reutilizando `Feeder`/`Adapter`): implementar la tabla de §4.1 con la tabla exacta `ActionType` → acción y `GameMode` → variante (§1.3). Incluir la puerta de `hero_cards` (encolar `ActionBRC` SB/BB/ante hasta tener `HandCardRSP`).
3. **Mock PPP** (`mock/mock_ppp.py` + `input_example_ppp.jsonl`): generar un flujo de paquetes `RoomInfo` → `DealerInfoRSP` → `RoundStartBRC` → `HandCardRSP` → `ActionBRC` → `WinnerRSP` (normal + bomba + doble board) contra `brain_receiver.py`, y verificar 14/14 como los flujos SFS actuales.
4. **Resolver el codec de carta PPP en el emulador** (único paso que necesita runtime): mano de prueba con cartas conocidas en el juego de Hugo, correlacionar los int del log MITM con las cartas reales, y fijar el codec en el traductor. Sin esto, `hero_cards` y `board` no se pueden emitir desde PPP.
5. **Validar `hand_id` y montos en tráfico vivo**: comprobar que `HandsInfo.id` cambia por mano y que `ActionBRC.chips` es lo añadido (o el total) comparando con `ActionNotifyBRC.callNeedChips` y con los stacks de `TableStatus`.
6. **Checklist de conexión del extractor real en el emulador** (cuando Hugo lo pida; nada de esto se hace en este pase): emulador con el juego PPP y PokerX; `WSPppServer` 16633 recibiendo el JSON con `gserver_ip`/`gserver_port` (o `standby_server`) del cliente local; proxy MITM 4000 levantado por `startProxy`; `working_mode` según se quiera captcha/run-it-twice; captura del log `toLogString` (vía `Session.sendTraffic` → 17770) como entrada del traductor; `POST /api/feed/source` antes del primer evento; y el cerebro de Hugo en `http://<IP-cerebro>:8765` como receptor (la IP/puerto real sigue siendo placeholder en el contrato).
7. **Después, cuando el cerebro crezca:** integrar las demás plataformas (GG por 8852/Lua, IDN por `CodeLib:...`, QQ por WebView/JS) con el mismo patrón: un traductor por plataforma sobre el mismo `Feeder`. No se hace en este pase.

## 7. Lo que queda abierto (tras este pase)

De los 7 puntos no confirmados del informe profundo, con este informe y los anteriores quedan abiertos solo: **hosts reales de producción** y **comportamiento en runtime / tráfico vivo**. El puente DEX ↔ DLL quedó cerrado (informe del puente), las claves JSON de SunCity/QQPoker quedaron cerradas (addendums 2–3), `DWGlobal` quedó cerrado (addendum 2), y ahora el mapa PPP queda cerrado a nivel estático con las salvedades de §4.4 (codec de carta PPP, `hand_id`, semántica de `chips`/`handChips`, valores de `SeatStatus.status`, y los nombres ofuscados de proto/campo en `PPPMain.onClientRequest`/`onServerResponse` y en `PPPBroadcastReceiver`).

## Artefactos de este pase

- Informe: `output/report_pokerx_ppp_focus.md` (este archivo).
- Decompilados JADX `--single-class` en `output/analysis/ppp/shell/` (30 archivos): `RoomInfo`, `ClubRoomInfo`, `CreateClubRoomREQ`, `ClubRoomREQ`, `DealerInfoRSP`, `EnterRoomREQ`, `TableStatus`, `SeatStatus`, `HandsInfo`, `HandsInfoRSP`, `PlayerHands`, `ActionBRC`, `ActionREQ`, `ActionType`, `RoundStartBRC`, `RoundOverBRC`, `RoundStage`, `HandCardRSP`, `BombPotStartBRC`, `ChipsBackBRC`, `MultiBoard`, `JackPotMultiBoardBRC`, `GameMode`, `RoomType`, `RoomMode`, `BombPotType`, `CallTimeREQ`, `CaptchaREQ`, `WinnerRSP`, `TableStatusBroadcast`.
- Decompilados MITM en `output/analysis/ppp/MITM/` (7 archivos): `PPPMITMProxy`, `PPPMITMClient`, `PPPMITMServer`, `PPPMITMInterceptor`, `PPPPackage`, `PPPPackageDecoder`, `PPPPackageEncoder`.
- Listas de apoyo en `output/analysis/ppp/`: `shell_ppp_classes.txt` (3.378 clases base), `shell_fishpoker_classes.txt` (2.851), `key_getters.txt` (getters de los mensajes clave).
- No se modificó `feeder/`, `mock/` ni ningún informe anterior.

---

*Fin del informe. Todos los nombres, firmas, puertos, números de campo y valores de enum citados proceden de los archivos decompilados y del bytecode listados en cada sección; lo no localizado se marca explícitamente como tal. Los mocks y el feeder siguen siendo aproximaciones de laboratorio documentadas, no servidores reales.*
