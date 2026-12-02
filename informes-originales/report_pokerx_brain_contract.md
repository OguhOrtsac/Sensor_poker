# Contrato exacto del cerebro + datos de mesa (variante, doble board, mesa bomba) — PokerX v1.0.0030

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático y mocks locales en `127.0.0.1`. Sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`; sin peticiones de red externas, sin cuentas reales.
- **Alcance:** igual que antes. Quedan fuera `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Informes base reutilizados:** `report_pokerx.md`, `report_pokerx_deep.md`, `report_pokerx_deep_addendum.md`, `report_pokerx_decision_logic.md`, `report_pokerx_brain_feed.md` (el esquema anterior, ahora sustituido por el contrato exacto siguiente).
- **Fecha:** 2026-11-30.

## 1. Qué se encontró en datos de mesa: variante, doble board y mesa bomba

### 1.1. Variante

**En .NET no existe ningún campo `variant`.** Búsquedas `variant`, `boards`, `multiboard`, `doubleboard`, `bomb` sobre todos los decompilados `.NET` y listas de tipos: **0 resultados**. La variante se infiere de tres cosas:

| Fuente .NET | Cómo se infiere la variante |
|---|---|
| Controlador | `DWPokerHoldemNetworkController2X` / `DWPokerOmahaNetworkController` / `DWPokerAllInNetworkController2X` (cada uno pide `g_getinfo` y despacha los mismos `g_*`) |
| Subclase de mesa | `DWPokerHoldemTableInfo` / `DWPokerOmahaTableInfo` / `DWPokerAllInTableInfo` / `DWPokerTournamentTableInfo`, todas heredan de `DWTableInfo` (`TableId`, `TableName`, `TableNameAsKey`, `TablePassword`, `PlayingPlayerCount`, `MaxPlayerCount`, `IsPasswordRequired`, `ConnectionInfo`, `ServerId`, `IsForbid`, `LimitBuyIn`, `IsFull`, `IsFast`) |
| Zona | En `DWPokerHoldemTableInfo.Parse(string)`, si `Zone == "holdempoker"` entonces `SmartFoxConnectionInfo.Version = (SFSInterface)1`, si no `(SFSInterface)0`. `DWPokerOmahaTableInfo.Parse` y `DWPokerTournamentTableInfo.Parse` ponen `Version = (SFSInterface)1` **sin comprobar la zona**. `DWPokerAllInTableInfo` **no tiene ningún `Parse`** (hereda los no-op vacíos de `DWTableInfo`). |

`OnGetInfo` (`DWPokerHoldemNetworkController2X.OnGetInfo`, `DWPokerOmahaNetworkController.OnGetInfo` con el mismo cuerpo) lee de `g_getinfo` → `data`: `tableName`, `betTime`, `maxPlayer`, `gameNo`, `chatEnabled`, `jackpotEnabled`, `minBuy`, `maxBuy`, `bigBlind`, `smallBlind`, `anteBlind`, `dealerBtn`, `players[]` (`userId`, `nickName`, `avatar`, `state`, `seatNo`, `buyIn`, `betAmount`, `buyJackpot`, `balance`, `cards`, `avatarFrame`), `pots`, `jackpotPrizeList` (`prize1/2/3`) y `jackpotPayout` (`straightFlush`, `fullHouse`, `superRoyalFlush`, `royalFlush`, `fourOfKind`). **No hay ningún campo de variante, doble board ni bomba en `g_getinfo`.** El jackpot es otra cosa (premio por mano), no la mesa bomba.

**En DEX sí existe la variante, como enum del protocolo `shell/ppp` (classes5.dex): `RoomInfo.getGameMode()` devuelve `GameMode`, con valores confirmados:**

`GAME_MODE_REGULAR`, `GAME_MODE_PLO_5_CARDS`, `GAME_MODE_PLO_6_CARDS`, `GAME_MODE_HiLo_PLO_4`, `GAME_MODE_HiLo_PLO_5`, `GAME_MODE_HiLo_PLO_6`, `GAME_MODE_MIXED_GAME_PLO_4`, `GAME_MODE_MIXED_GAME_PLO_5`, `GAME_MODE_NLH_6_PLUS`, `GAME_MODE_ALLIN_FOLD`, `GAME_MODE_AOF_NLH`, `GAME_MODE_HUNTER`, `GAME_MODE_HUNTER_5_CARDS`, `GAME_MODE_HUNTER_6_PLUS`, `GAME_MODE_MYSTERY_BOUNTY`, `GAME_MODE_MYSTERY_BOUNTY_5_CARDS`, `GAME_MODE_MYSTERY_BOUNTY_6_PLUS`, `GAME_MODE_MTT_6_PLUS`, `GAME_MODE_MTT_ENTITY`, `GAME_MODE_ZOOM`, `GAME_MODE_ZOOM_PLO_5`, `GAME_MODE_3_1_NLH`, `GAME_MODE_ENTITY_5_CARDS`, `GAME_MODE_ENTITY_6_PLUS`, `GAME_MODE_SATELLITE_5_CARDS`, `GAME_MODE_SATELLITE_6_PLUS`, `GAME_MODE_SEKA_21_CARDS`, `GAME_MODE_SEKA_32_CARDS`, `GAME_MODE_SEKA_36_CARDS`, `GAME_MODE_SPINUP`, `GAME_MODE_TP_AK47`, `GAME_MODE_TP_HUKAM`, `GAME_MODE_TP_MUFLIS`, `GAME_MODE_OFC_PROGRESSIVE`, `GAME_MODE_OFC_ULTIMATE`, y variantes `_CALLTIME` / `_72o` / `_FLOP` de varias de ellas.

Corrección respecto al informe anterior: **PLO5/PLO6 sí existen en el código revisado, pero solo en DEX** (`GAME_MODE_PLO_5_CARDS`, `GAME_MODE_PLO_6_CARDS` en `shell/ppp`), no en .NET. Lo mismo para Omaha en general: `RoomType` (`shell/ppp`, classes7.dex) trae `OMAHA_ROOM`, `OMAHA_MTT_ROOM`, `OMAHA_SNG_ROOM`, además de `ALLIN_FOLD_ROOM`, `CLUB_ROOM`, `COLOR_ROOM`, `CUSTOM_ROOM`, `LADDER_ROOM`, `LOBBY_ROOM`, `MIXED_ROOM`, `MTT_ROOM`, `PINE_ROOM`, `PUSOY_ROOM`, `SEKA_ROOM`, `SNG_ROOM`, `SPINUP_ROOM`; y `RoomMode` trae `ROOM_MODE_CLUB`, `ROOM_MODE_HALL`, `ROOM_MODE_LADDER`, `ROOM_MODE_LOBBY`, `ROOM_MODE_OFFICIAL`, `ROOM_MODE_NONE`.

`SFSRoom` / `ROOM_VARIABLES_UPDATE` no aportan variante ni bomba: `SFSRoom` tiene `Id`, `Name`, `GroupId`, `IsGame`, `IsHidden`, `IsJoined`, `MaxUsers`, `UserCount`, `PlayerList`/`SpectatorList` y variables genéricas (`GetVariable(string name)`, `SetVariable(RoomVariable)`, `ContainsVariable`); `SystemController.FnSetRoomVariables` despacha `SFSEvent.ROOM_VARIABLES_UPDATE` con variables nombre/valor sin semántica de mesa.

### 1.2. Doble board (DB)

**En .NET: NO ENCONTRADO** (0 resultados para `multiboard`, `doubleboard`, `double board`, `boards` en decompilados y listas de tipos).

**En DEX sí existe, en el protocolo protobuf `shell/*`:**

| Clase | Ubicación | Campos/métodos confirmados |
|---|---|---|
| `shell/fishpoker/protobuf/MultiBoard` | classes13.dex | `getBoards(int i) int`, `getBoardsCount() int`, `getBoardsList() List` — `boards` es una lista repetida de códigos int de carta |
| `shell/kkpoker/protobuf/MultiBoard` | classes15.dex | Igual: `getBoards(int i) int`, `getBoardsCount()`, `getBoardsList()` |
| `shell/ppp/MultiBoard` y `shell/ppp/JackPotMultiBoardBRC` | dex_classes.txt | Existen por nombre (campos no extraídos en este pase) |
| `shell/fishpoker/protobuf/HandsInfo` | classes12.dex | `getMultiBoards(int i) MultiBoard`, `getMultiBoardsList() List`, `getMultiBoardsCount() int`, además de `getHands(int i) PlayerHands` y `getBombpotChips() long` |
| `shell/ppp/RoomInfo` | classes7.dex | `getAdditionalBoard() int` — flag de board adicional, distinto de `getBombpotAdditionalBoard() int` |
| `shell/fishpoker/protobuf/ClubRoomInfo`, `shell/ppp/ClubRoomInfo`, `shell/ppp/LobbyRoomItem`, `shell/ppp/ProfitSet`, `shell/fishpoker/protobuf/ProfitSet` | varios dex | `getBombpotAdditionalBoard() int` |

Es decir: el doble board se señala con dos flags distintos (`additionalBoard` y `bombpotAdditionalBoard`, ambos int) y las cartas de cada board viajan en `MultiBoard.boards` (int[]) dentro de `HandsInfo.multiBoards`. En el feed del contrato esto se traduce al evento `board` con `boards: [[...],[...]]` (3/1/1 cartas nuevas por board y calle).

### 1.3. Mesa bomba (bomb pot)

**En .NET: NO ENCONTRADO** (0 resultados para `bomb` en decompilados y listas de tipos). **En `PPPMain.java` / `WSPppServer.java`: NO ENCONTRADO** (0 resultados para `bomb`/`double`/`multiboard`; solo `Double.parseDouble` para GPS). **En `OnGetInfo`: NO ENCONTRADO** (solo jackpot, ver §1.1).

**En DEX existe completo, en el protocolo protobuf `shell/ppp` y `shell/fishpoker/protobuf`.** La configuración de la mesa está en un solo mensaje, `RoomInfo`:

`shell/ppp/RoomInfo` (classes7.dex) — todos confirmados con su tipo:

| Método | Tipo | Significado |
|---|---|---|
| `getBombpotType()` | `int` (enum `BombPotType`) | Tipo de bomba: ver abajo |
| `getCycleBombpotHands()` | `int` | Frecuencia en manos (cada N manos) |
| `getCycleBombpotSeconds()` | `int` | Frecuencia en segundos |
| `getHandsToBombpot()` | `int` | Manos que faltan para la próxima bomba |
| `getSecondsToBombpot()` | `int` | Segundos que faltan para la próxima bomba |
| `getIsInBombpot()` | `boolean` | La mano actual es bomba |
| `getIsBombpotWithoutEvchop()` | `boolean` | Bomba sin reparto por EV (sin chop) |
| `getBombpotAdditionalBoard()` | `int` | Board adicional en bomba (doble board ligado a bomba) |
| `getAdditionalBoard()` | `int` | Board adicional (general, no solo bomba) |

La misma configuración aparece al crear la sala (`shell/ppp/CreateClubRoomREQ`, classes5.dex: `getBombpotAdditionalBoard`, `getBombpotType`, `getCycleBombpotHands`, `getCycleBombpotSeconds`, `getIsBombpotWithoutEvchop`) y en `shell/ppp/ClubRoomInfo` y `shell/fishpoker/protobuf/ClubRoomInfo` / `CreateClubRoomREQ` (mismos campos). `shell/fishpoker/protobuf/DealerInfoRSP` trae `getHandsToBombpot() int`, y `shell/fishpoker/protobuf/RoomInfo` (classes14.dex) trae `getBombpotAdditionalBoard() int`, `getIsInBombpot() boolean`, `getSecondsToBombpot() int`.

`shell/ppp/BombPotType` (classes4.dex, enum):

| Valor | Número |
|---|---|
| `NONE_BOMBPOT_TYPE` | 0 |
| `HANDS_BOMBPOT_TYPE` | 1 |
| `SECONDS_BOMBPOT_TYPE` | 2 |

El inicio de la mano bomba llega como mensaje propio, `shell/ppp/BombPotStartBRC` (classes4.dex, decompilado con JADX):

| Campo | Nº | Tipo |
|---|---|---|
| `roomid` | 1 | int32 |
| `startBrc` | 2 | `RoundStartBRC` |
| `roundOver` | 5 | `RoundOverBRC` |
| `handCard` | 3 | `HandCardRSP` |
| `actions` | 4 | lista de `ActionBRC` |
| `bombpotTimes` | 6 | int32 |
| `backs` | 7 | lista de `ChipsBackBRC` |

El aporte de la bomba llega como `shell/fishpoker/protobuf/HandsInfo.getBombpotChips() long` (y como acción, ver abajo).

La restricción de acciones en bomba (`pot` / `fold`) tiene su correlato exacto en el enum `ActionType` (`shell/fishpoker/protobuf`, classes11.dex; `shell/ppp/ActionType` existe también por nombre):

| Acción | Valor |
|---|---|
| `ACTION_NONE` | 0 |
| `ACTION_FOLD` | 1 |
| `ACTION_CHECK` | 2 |
| `ACTION_CALL` | 3 |
| `ACTION_RAISE` | 4 |
| `ACTION_WAIT` | 5 |
| `ACTION_SITED` | 6 |
| `ACTION_BET` | 7 |
| `ACTION_SB` | 8 |
| `ACTION_BB` | 9 |
| `ACTION_ANTE` | 10 |
| `ACTION_FORCE_BB` | 11 |
| `ACTION_SYSTEM_FOLD` | 12 |
| `ACTION_SYSTEM_CHECK` | 13 |
| `ACTION_STRADDLE` | 14 |
| `ACTION_POT` | 15 |
| `ACTION_FAST_FOLD` | 16 |
| `ACTION_BOMBPOT_BB` | 17 |

Es decir: la única acción de apuesta permitida tras el flop en bomba es `ACTION_POT` (15), frente a `ACTION_FOLD` (1), y el aporte inicial de la bomba es la acción `ACTION_BOMBPOT_BB` (17), no una ciega normal.

**NO ENCONTRADO explícitamente:** ninguna constante de aporte fijo tipo "5× la ciega grande" ni ningún campo llamado `bombpotAnte`/`bombpotAmount`. El aporte llega como valor (`HandsInfo.bombpotChips`, long) y como acción (`ACTION_BOMBPOT_BB`); la frecuencia es `cycleBombpotHands` o `cycleBombpotSeconds` (no hay un "cada N manos" literal distinto de esos dos campos). Tampoco se encontró quién consume `BombPotStartBRC` en `PPPMain`/`HHMain` (sus cuerpos no lo referencian por nombre legible; `PPPPackage` tiene los nombres de campo ofuscados con `Deobfuscator`).

Resumen de la revisión puntual:

| Dato | ¿Dónde está? |
|---|---|
| Variante | .NET: solo inferida (controlador + subclase `DWTableInfo` + `Zone`). DEX: `RoomInfo.getGameMode()` (`GameMode`: `PLO_5_CARDS`, `PLO_6_CARDS`, `HiLo_PLO_4/5/6`, …) y `getRoomType()` (`RoomType`: `OMAHA_ROOM`, …) |
| Doble board | .NET: no. DEX: `MultiBoard.boards` (int[]), `HandsInfo.getMultiBoardsList()`, flags `additionalBoard` y `bombpotAdditionalBoard` en `RoomInfo` |
| Mesa bomba | .NET: no. DEX: `RoomInfo` (tipo, ciclo en manos/segundos, faltante, `isInBombpot`, `isBombpotWithoutEvchop`), `BombPotStartBRC.bombpotTimes`, `HandsInfo.bombpotChips`, `BombPotType`, `ActionType.ACTION_BOMBPOT_BB` (17) y `ACTION_POT` (15) |
| Aporte fijo 5×BB | NO ENCONTRADO en lo revisado |
| Restricción pot/fold | Confirmada como enum: solo `ACTION_POT` (15) / `ACTION_FOLD` (1) tras el flop en bomba; el resto de acciones no aparece en ese contexto |

## 2. Qué se adaptó en los mocks (contrato exacto)

Archivos en `~/workspace/apk_lab/mock/` (solo stdlib, solo loopback):

| Archivo | Cambio |
|---|---|
| `brain_receiver.py` | Reescrito como doble local del contrato exacto. Rutas `POST /api/feed/source`, `POST /api/feed/event`, `GET /api/feed/state?table=N`, `GET /api/feed/advice?table=N&sims=2000`, `GET /health`. Configurable por `--host/--port` y `BRAIN_FEED_HOST`/`BRAIN_FEED_PORT`/`BRAIN_FEED_LOG`. Rechaza hosts fuera de loopback. |
| `feed_emitter.py` | Reescrito: activa la fuente antes de todo; traduce `g_*` a los 6 tipos; montos en la convención del contrato; cartas en 2 caracteres; encola el post del héroe hasta después de `hero_cards`; resync automático con `snapshot` ante `SEQ_FUERA_DE_ORDEN`; flags `--double-board`, `--test-gap`, `--dry-run`, `--table`, `--session`. Configurable por `BRAIN_FEED_URL`/`FEED_RECEIVER_URL`, `SFS_HOST`/`SFS_PORT`. |
| `feed_schema.json` | Reescrito al contrato exacto (6 tipos, campos comunes, alias `table`/`table_id` y `session`/`session_id`, montos, cartas, errores, respuestas). |
| `feed_example.json` | Reescrito: flujo completo de 14 eventos + ejemplo de doble board / mesa bomba de 4 eventos. |
| `README.md` | Sección 3 añadida con el contrato y los comandos de verificación. |
| `smoke_contract.log`, `feed_log_contract.jsonl` | Logs de la suite de humo (loopback). |

Reglas implementadas en el doble (`brain_receiver.py`):
- Fuente: sin `POST /api/feed/source {"table": N, "mode": "externa"}` → `403 FUENTE_NO_ACTIVA`.
- `seq` estricto: duplicado → `200 {applied:false, duplicate:true}`; hueco → `409 SEQ_FUERA_DE_ORDEN` con `needs_snapshot:true`; `snapshot` con `seq != 1` → error; un `snapshot` reenviado es siempre un resync (resetea el estado), nunca un duplicado.
- `snapshot`: exactamente un asiento `kind:"yo"`; asiento listado con `stack` en 0 exacto → `400 ASIENTO_SIN_FICHAS` (sin avanzar `seq`).
- `hero_cards`: formato `^[2-9TJQKA][shdc]$`, longitud según variante (holdem 2, plo4/omaha 4, plo5 5, plo6 6), y debe llegar antes de la primera acción del héroe (el posteo de ciega cuenta como acción).
- `board`: calle en orden flop→turn→river, solo cartas nuevas (3/1/1); en doble board, `boards` con las dos listas.
- `action`: `fold`/`check` sin `amount`; `call`/`bet`/`raise`/`post` con `amount` numérico ≥ 0. El doble descuenta los montos de los stacks del snapshot según la convención (call suma lo añadido, bet/raise fija el total de calle, post suma).
- Respuesta 200: `{ok:true, applied:true, table, session, seq, last_seq, state, advice}`. El `advice` del doble es un **STUB con valores fijos y marcados como tales** (`equity: 0.5`, `equity_ci: [0.42, 0.58]`, `decision: {action:"check", amount:null}`; en doble board añade `equity_board1`, `equity_board2`, `scoop_rate`; `null` si no hay mano activa o no hay cartas del héroe). El doble no calcula equity real; solo valida la forma. El cerebro real de Hugo es quien calcula.

Traducción del emisor (`feed_emitter.py`, `g_*` → contrato): `g_getinfo` → `snapshot` (descriptor `variant` inferida del controlador, `boards`, `format:"cash"`, `sb`, `bb`; en `--double-board`, `boards:2` más `bombpot_type:1`, `cycle_bombpot_hands:10`, `bombpot_additional_board:1`); `g_startgame` → `hand_start` (`button` = `dealerBtn`); `g_dealhole` → `hero_cards` (códigos int → 2 caracteres); `g_dealtcard` → `board` (solo cartas nuevas; con `--double-board`, `boards`); `g_act` (1=Ante, 2=SB, 3=BB → `post`; 4 → `check`; 5 → `call`; 6 → `bet`; 7 → `raise`; 8=AllIn → `raise`; 9 → `fold`); `g_showdown` → `hand_end` (`winners` = asientos). `g_betturn`, `g_betoption`, `g_makepot`, `g_handvalue`, `g_winodds` no tienen evento del contrato: solo estado interno. Los montos del guion ya vienen en la convención del contrato (call = añadido, bet/raise = total de calle); el emisor lleva `street_totals` por asiento para verificar la coherencia interna.

### Pruebas de humo (solo loopback)

Suite en `/tmp/smoke_contract.py` (log en `mock/smoke_contract.log`, eventos en `mock/feed_log_contract.jsonl`). Comandos reproducibles:

```bash
cd ~/workspace/apk_lab/mock
python3 brain_receiver.py --port 8765 --log feed_log_contract.jsonl &
python3 mock_sfs.py --port 9339 &
python3 feed_emitter.py --table 101                    # flujo normal
python3 feed_emitter.py --table 101 --test-gap         # SEQ_FUERA_DE_ORDEN + resync
python3 feed_emitter.py --table 102 --double-board     # doble board
curl "http://127.0.0.1:8765/api/feed/state?table=101"
curl "http://127.0.0.1:8765/api/feed/advice?table=101&sims=2000"
```

Resultados (todos pasaron, servidores detenidos al final):

| Prueba | Resultado |
|---|---|
| `FUENTE_NO_ACTIVA` (evento a mesa 999 sin fuente) | `403 FUENTE_NO_ACTIVA` |
| `ASIENTO_SIN_FICHAS` (snapshot con stack 0) | `400 ASIENTO_SIN_FICHAS`, `state_unchanged:true`, `last_seq` sin avanzar |
| Flujo normal, `feed_emitter.py --table 101` | 14 eventos aplicados, `last_seq=14`; `GET /api/feed/state` y `/api/feed/advice` (null, mano terminada) correctos |
| Duplicado (reenviar `hand_start` seq=2) | `200 applied:false duplicate:true` |
| Resync con snapshot (reenviar `snapshot` seq=1) | `200 applied:true, last_seq=1` (el snapshot resincroniza, no es duplicado) |
| `SEQ_FUERA_DE_ORDEN` directo (seq=99) | `409 SEQ_FUERA_DE_ORDEN`, `needs_snapshot:true` |
| Resync automático (`--test-gap`) | 409 detectado por el emisor, resync con `snapshot` seq=1, mano completa de nuevo, `last_seq=14`, `resyncs=1` |
| Doble board (`--double-board`, mesa 102) | 11 eventos aplicados, `last_seq=11`, descriptor `boards=2`, `bombpot_type=1` |
| `feed_example.json` completo contra el doble | 14/14 eventos del flujo + 4/4 del ejemplo doble board/bomba aplicados; el `board` doble devuelve `advice` con `equity_board1`, `equity_board2`, `scoop_rate` (STUB) |

Dos errores reales encontrados por las pruebas y corregidos en este pase: (1) el validador exigía mano activa antes de `hand_start`, que es justo el evento que crea la mano; (2) el `snapshot` de resync se trataba como duplicado y no reseteaba el estado. Ambos están corregidos y cubiertos por la suite. Incidencia de herramienta: el primer barrido Androguard con `AnalyzeDex` sobre los 16 dex murió por falta de memoria (OOM); se sustituyó por el parser DEX directo (`androguard.core.dex.DEX` por archivo) y por JADX `--single-class`, que sí funcionaron.

## 3. Qué sigue pendiente para conectar el extractor real al cerebro

1. **Extractor real, no guionizado.** El emisor actual traduce un guion fijo del mock SFS. El extractor real debe producir los 6 eventos desde las fuentes reales del lab: `g_getinfo`/`g_startgame`/`g_dealhole`/`g_dealtcard`/`g_act`/`g_showdown` (capa .NET/SmartFox) y/o los mensajes protobuf `shell/ppp` (`RoomInfo`, `BombPotStartBRC`, `HandsInfo`, `MultiBoard`, `ActionBRC`) para variante, doble board y bomba.
2. **Regla de montos con totales de calle.** El extractor debe llevar `street_totals` por asiento (como hace el emisor): `call` = añadido, `bet`/`raise` = total de calle. En `g_act` el campo `amount` del servidor no distingue por sí solo; hay que calcularlo con el estado de la calle.
3. **`hero_cards` antes del primer post del héroe.** El extractor debe ordenar el feed así (encolar el post del héroe hasta después de `hero_cards`), porque el contrato cuenta el posteo de ciega como acción del héroe.
4. **Descriptor de mesa desde `RoomInfo`, no desde `g_getinfo`.** Variante (`GameMode`/`RoomType`), doble board (`additionalBoard`, `bombpotAdditionalBoard`, `MultiBoard`) y bomba (`bombpotType`, `cycleBombpotHands`/`cycleBombpotSeconds`, `handsToBombpot`, `secondsToBombpot`, `isInBombpot`, `isBombpotWithoutEvchop`, `bombpotChips`) solo existen en el protocolo DEX `shell/ppp`; en .NET no hay nada de esto. El extractor que solo lea la capa .NET no podrá rellenar ese descriptor.
5. **Aporte de bomba sin constante.** No hay un "5×BB" en el código; el aporte debe tomarse de `HandsInfo.bombpotChips` o de la acción `ACTION_BOMBPOT_BB` (17) cuando llegue.
6. **Estadísticas de sala.** No existen en el código revisado (VPIP/PFR/3-bet/c-bet, conteo de manos): el cerebro las calcula desde los eventos; el feed no debe inventarlas. Si la pantalla muestra alguna estadística con su etiqueta y número de manos de respaldo, debe enviarse tal cual, sin renombrar.
7. **Estado de asiento.** Solo `sitOut`/`sitOutInHand` existen (torneo, `DWPokerTournamentSeatModel`); desconectado por asiento no existe como campo en .NET (solo `CONNECTION_LOST` a nivel de conexión). En el feed va como campo opcional/null si no se conoce.
8. **Conexión al cerebro real.** El doble escucha solo en loopback. Para conectar con el cerebro real de Hugo hay que apuntar el emisor a su IP/puerto/ruta reales (`--receiver http://<IP-cerebro>:8765` o `BRAIN_FEED_URL`) y validar contra él: que acepte los alias, que el `advice` real sustituya al STUB, y cómo decide la deduplicación entre pantallas redundantes (el contrato deja esa decisión en el cerebro).
9. **Sin confirmar por estático.** Quién consume `BombPotStartBRC` en `PPPMain`/`HHMain` (nombres ofuscados en `PPPPackage`); los valores numéricos de `GameMode`/`RoomType` (solo se extrajeron los nombres); y el comportamiento real de `ACTION_POT`/`ACTION_BOMBPOT_BB` en una mano bomba viva (solo mock, sin tráfico real).
