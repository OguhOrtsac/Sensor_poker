# Tipos de mano y alimentador modular — PokerX v1.0.0030

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático y mocks/feeder locales en `127.0.0.1`. Sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`; sin peticiones de red externas, sin cuentas reales.
- **Alcance:** igual que antes. Quedan fuera `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Informes base reutilizados:** `report_pokerx.md`, `report_pokerx_deep.md`, `report_pokerx_deep_addendum.md`, `report_pokerx_decision_logic.md`, `report_pokerx_brain_feed.md`, `report_pokerx_broad_sweep.md` y `report_pokerx_brain_contract.md` (contrato exacto del cerebro y hallazgos de variante/doble board/bomba).
- **Fecha:** 2026-11-30.

## Parte A — Tipos de mano y manos especiales en el código revisado

Método: `grep`/`strings` sobre los decompilados, las listas de tipos y los
16 `classes*.dex`, más relectura de `report_pokerx_brain_contract.md`
§1. No se decompiló todo el APK de golpe. Los términos buscados fueron:
`bomb`, `bombpot`, `BombPot`, `pozo_fold`, `pot-or-fold`, `potorfold`,
`pot_or_fold`, `hand_kind`, `special_hands`, `ACTION_POT`,
`ACTION_BOMBPOT_BB`, `special`, `GAME_MODE_ALLIN_FOLD`, `GAME_MODE_AOF`.

### A.1. Bomba / bomb pot — CONFIRMADO, solo en DEX (`shell/ppp`, `shell/fishpoker/protobuf`)

En .NET: **NO ENCONTRADO** (0 resultados para `bomb` en decompilados y
listas de tipos; `OnGetInfo`/`g_getinfo` solo trae jackpot, que es otra
cosa). En `PPPMain.java` / `WSPppServer.java`: **NO ENCONTRADO**.

En DEX existe completa, en el protocolo protobuf:

| Clase / enum | Ubicación | Campos/métodos confirmados |
|---|---|---|
| `shell/ppp/RoomInfo` | classes7.dex | `getBombpotType()` (`BombPotType`), `getCycleBombpotHands()` int, `getCycleBombpotSeconds()` int, `getHandsToBombpot()` int, `getSecondsToBombpot()` int, `getIsInBombpot()` boolean, `getIsBombpotWithoutEvchop()` boolean, `getBombpotAdditionalBoard()` int, `getAdditionalBoard()` int |
| `shell/ppp/BombPotType` | classes4.dex | `NONE_BOMBPOT_TYPE`=0, `HANDS_BOMBPOT_TYPE`=1, `SECONDS_BOMBPOT_TYPE`=2 |
| `shell/ppp/BombPotStartBRC` | classes4.dex (JADX) | `roomid`(1) int32, `startBrc`(2) `RoundStartBRC`, `handCard`(3) `HandCardRSP`, `actions`(4) lista de `ActionBRC`, `roundOver`(5) `RoundOverBRC`, `bombpotTimes`(6) int32, `backs`(7) lista de `ChipsBackBRC` |
| `shell/fishpoker/protobuf/HandsInfo` | classes12.dex | `getBombpotChips()` long (el aporte), `getMultiBoardsList()` |
| `shell/ppp/CreateClubRoomREQ` | classes5.dex | mismos campos de bomba al crear la sala |
| `shell/fishpoker/protobuf/ActionType` | classes11.dex | ver A.3 |

Periodicidad/multiplicador: la frecuencia es `cycleBombpotHands` (cada N
manos) o `cycleBombpotSeconds`; el faltante es `handsToBombpot` /
`secondsToBombpot`. **NO ENCONTRADO:** ninguna constante de aporte fijo
tipo "5× la ciega grande" ni ningún campo `bombpotAnte`/`bombpotAmount`.
El aporte llega como valor (`HandsInfo.bombpotChips`, long) y como acción
(`ACTION_BOMBPOT_BB`, 17). El `multiplier: 5` del contrato es, por tanto,
un dato que la sala debe mostrar o que el extractor debe tomar del
`bombpotChips` observado: si no se muestra, **no se inventa**.

### A.2. `pozo_fold` / pot-or-fold — NO EXISTE ESE NOMBRE EN EL CÓDIGO

- `pozo_fold`, `pot-or-fold`, `potorfold`, `pot_or_fold`, `hand_kind`,
  `special_hands`: **0 resultados** en decompilados, listas de tipos y
  cadenas de los 16 DEX (fuera de los archivos de mocks/feeder, que son
  nuestros). `hand_kind` y `special_hands` son etiquetas del **contrato
  del cerebro de Hugo**, no nombres del código del APK.
- Lo más cercano en el código, y distinto del patrón pozo/fold:
  `GAME_MODE_ALLIN_FOLD`, `GAME_MODE_AOF_NLH`, `GAME_MODE_ALLIN_FOLD_*`
  (modos all-in-or-fold: o vas all-in o foldeas; no es "pagar el pozo o
  foldear"). También `PreactionType` en
  `com.example.hhpokerx.xp.ppp.PPPBroadcastReceiver$PreactionType` y
  `shell/ppp/PreActionType` (pre-acciones de UI, no un tipo de mano).
- El patrón pozo/fold **sí tiene correlato de acciones** en el enum de
  acciones (ver A.3): en bomba, tras el flop la única acción de apuesta
  es `ACTION_POT` (15) frente a `ACTION_FOLD` (1). Es decir, la
  restricción "pagar el pozo o foldear" existe como combinación de
  acciones, no como un tipo de mano con nombre propio en el código.

### A.3. Acciones: `ActionType` (`shell/fishpoker/protobuf`, classes11.dex; `shell/ppp/ActionType` existe por nombre)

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

El aporte inicial de la bomba es la acción `ACTION_BOMBPOT_BB` (17), no
una ciega normal; la única apuesta permitida tras el flop en bomba es
`ACTION_POT` (15).

### A.4. Variante / doble board (resumen de lo ya confirmado)

- Variante: en .NET no hay campo `variant`; en DEX,
  `shell/ppp/RoomInfo.getGameMode()` devuelve `GameMode` con
  `GAME_MODE_PLO_5_CARDS`, `GAME_MODE_PLO_6_CARDS`, `GAME_MODE_HiLo_PLO_4/5/6`,
  `GAME_MODE_MIXED_GAME_PLO_4/5`, `GAME_MODE_NLH_6_PLUS`, etc.
- Doble board: en .NET **NO ENCONTRADO**; en DEX, `MultiBoard.boards`
  (int[]), `HandsInfo.getMultiBoardsList()` y los flags
  `additionalBoard` / `bombpotAdditionalBoard` en `RoomInfo`.

### A.5. Qué queda sin verse en claro

- Quién consume `BombPotStartBRC` en `PPPMain`/`HHMain`: no se encontró
  por nombre legible; `PPPPackage` tiene los nombres de campo ofuscados
  con `Deobfuscator` (Paranoid). Solo lectura estática: sin tráfico real
  no se puede confirmar el comportamiento de `ACTION_POT` /
  `ACTION_BOMBPOT_BB` en una mano bomba viva.
- Los valores numéricos de `GameMode`/`RoomType` (solo se extrajeron los
  nombres) y el `multiplier` real de bomba de una mesa concreta (no hay
  constante en el código; debe observarse como `bombpotChips`).
- `SpecialHunterBounty` / `MttSpecialHunterBounty` y
  `QueryUserSpecialEmojiInfoREQ/RSP` (`shell/*`): llevan "Special" en el
  nombre, pero son cazarrecompensas y emojis, no tipos de mano; se
  revisaron por el término `special` y se descartaron como no
  pertinentes.

## Parte B — Tipos de mano en el contrato y en los mocks (`~/workspace/apk_lab/mock/`)

La disciplina general NO cambia: `POST /api/feed/event`, puerto 8765 por
defecto configurable por host/puerto/ruta/variables de entorno, rutas
hermanas `/api/feed/source`, `/api/feed/state`, `/api/feed/advice`,
`/health`, `seq` desde 1, `snapshot` inicial/resync, cartas en 2
caracteres, montos decimales con `call`=añadido, `bet`/`raise`=total de
calle, `post`=lo que se pone, `fold`/`check` sin monto.

### B.1. `brain_receiver.py` (doble local, solo stdlib)

- `hand_start` acepta `hand_kind` **tal cual lo anuncia la sala**
  (`"normal"`, `"bomba"`, `"pozo_fold"` u otro nuevo: se registra en
  `hand_kinds_seen`, no se rechaza ni se renombra).
- Si falta `hand_kind`, **no se asume `"normal"`**: `resolve_hand_kind()`
  lo deriva solo de `descriptor.special_hands` con bomba permanente
  (`every` 1 o `"todas"`/`"all"`); en otro caso queda `None` y se
  registra la nota "hand_start sin hand_kind y sin regla derivable".
- `snapshot` acepta `descriptor.special_hands` `{kind: {every,
  multiplier?}}` (`every` int ≥ 1 o `"todas"`; `multiplier` opcional,
  sin inventarlo) y lo guarda en el estado.
- Patrones impuestos solo por el doble (el cerebro real manda):
  en `pozo_fold`, en el flop se permite la primera apuesta (el pozo) y
  después solo `call`/`fold` (`bet`/`raise` posteriores →
  `PATRON_POZO_FOLD`); en `bomba`, sin acciones voluntarias preflop
  (`call`/`bet`/`raise`/`check` → `ACCION_PRE_FLOP_EN_BOMBA`).
  **Bug encontrado por las pruebas y corregido:** la primera versión
  rechazaba también la apuesta del primer pagador en el flop; ahora se
  cuenta `actions_in_street` y solo se permite esa primera apuesta.
- El estado (`GET /api/feed/state`) ahora expone `hand_kind`,
  `hand_kinds_seen` y `special_hands`.

### B.2. `feed_emitter.py`

- `--hand-kind`, `--special-hands` (JSON), `--bomba` (flujo bomba
  permanente: `special_hands` bomba `every=1, multiplier=5`) y
  `--pozo-fold` (flujo pozo_fold: `special_hands` pozo_fold `every=5`).
- `hand_start` siempre lleva `hand_kind` (explícito, derivado de bomba
  permanente, o `"normal"` explícito del guion normal — documentado como
  valor explícito del guion, no como inferencia por cartas).
- `ACT_MAP` añade `17 → "post"` (`ACTION_BOMBPOT_BB`, aporte de bomba).
- Nuevos guiones `SCRIPT_BOMBA` (13 eventos) y `SCRIPT_POZO_FOLD`
  (11 eventos) con los patrones del contrato.

### B.3. `feed_schema.json` y `feed_example.json`

- Esquema: `hand_kind` en `hand_start` y `special_hands` en
  `descriptor` de `snapshot`, con la regla de no-asumir-normal.
- Ejemplos: los flujos existentes llevan ahora `hand_kind: "normal"`,
  más `flow_bomba` (13 eventos), `flow_pozo_fold` (11 eventos) y
  `flow_hand_kind_ausente` (8 eventos: `hand_start` sin `hand_kind` con
  bomba permanente, que el receptor deriva a `"bomba"`).

### B.4. Verificación de los mocks (loopback, servidores detenidos al final)

Los 5 flujos de `feed_example.json` aplicados al doble: `flow` 14/14,
`flow_bomba` 13/13, `flow_pozo_fold` 11/11, `flow_hand_kind_ausente`
8/8, `double_board_example` 4/4. Una segunda apuesta en `pozo_fold`
tras el flop se rechaza con `400 PATRON_POZO_FOLD`. Log en
`mock/smoke_hand_kinds.log`.

## Parte C — Código fuente modular del alimentador (`~/workspace/apk_lab/feeder/`)

Solo librería estándar de Python, documentado con docstrings y README.
No conoce el APK: recibe eventos ya traducidos o ejecuta flujos
guionizados.

### C.1. Archivos creados

| Archivo | Papel |
|---|---|
| `feeder/__init__.py` | Exporta `Feeder`, `BrainClient`, `Session`, `resolve_hand_kind`, `card_from_code`, `EventError`, `FeederError`. Versión 1.0.0. |
| `feeder/events.py` | Construcción/validación de los 6 tipos; cartas 2 caracteres y `card_from_code` (codec `ConvertCardFromCode`: `code = suit*100000 + rank`); convención de `amount` (`call_added`, `check_amount`); `hand_kind` y `special_hands`. Puro, sin red ni estado. |
| `feeder/session.py` | Sesión por mesa: `session`/`session_id` estable, `seq` incremental con rollback, último `snapshot` guardado, diario de eventos, resolución de `hand_kind` (explícito > bomba permanente > ausente) y totales de calle. |
| `feeder/client.py` | Cliente HTTP: `activate_source()`, `post_event()`, `get_state()`, `get_advice()`, `health()`. URL por `--receiver` / `BRAIN_FEED_URL` / `BRAIN_FEED_HOST`+`BRAIN_FEED_PORT` (por defecto `http://127.0.0.1:8765`). Cabecera `Authorization` opcional por `BRAIN_FEED_AUTH_HEADER` (solo el nombre de la variable; el valor nunca se registra). |
| `feeder/feeder.py` | Orquestador: activa la fuente, envía con disciplina de `seq`, duplicado (no reenvía), resync automático con `snapshot` + repetición del diario ante `SEQ_FUERA_DE_ORDEN`, reintento ante `ASIENTO_SIN_FICHAS`, rollback de `seq` ante error de validación, y `hero_cards` antes de la primera acción del héroe (posteos encolados). |
| `feeder/flows.py` | Flujos guionizados: `normal`, `bomba`, `pozo_fold`, `double_board`. |
| `feeder/__main__.py` | CLI: `python3 -m feeder --script normal\|bomba\|pozo_fold\|double_board\|gap` (+ `--receiver/--host/--port/--table/--session/--hand-kind/--dry-run`). |
| `feeder/test_smoke.py` | Prueba de humo (unittest, 9 tests) contra el doble local en puerto 18765. |
| `feeder/README.md` | Documentación: archivos, arranque, conexión con el cerebro real, uso como librería, reglas de `hand_kind` y estado de Android SDK/Gradle. |

### C.2. Cómo arrancarlo

```bash
cd ~/workspace/apk_lab
python3 mock/brain_receiver.py &            # doble en 127.0.0.1:8765
python3 -m feeder --script normal           # 14 pasos
python3 -m feeder --script bomba            # 13 pasos
python3 -m feeder --script pozo_fold        # 11 pasos
python3 -m feeder --script double_board     # 10 pasos
python3 -m feeder --script gap             # hueco de seq + resync automático
python3 -m feeder --script normal --hand-kind mesa_relampago
python3 -m feeder.test_smoke                # 9 tests
# Cerebro real: python3 -m feeder --script normal --receiver http://<IP-cerebro>:8765
```

Uso como librería (detalle en `feeder/README.md`): `Feeder(table,
session_id, base_url=...)`, `activate_source()`, `snapshot(descriptor,
seats)`, `hand_start(hand_id, button, hand_kind=...)`,
`hero_cards([...])`, `action(seat, action, amount)`,
`board(street, cards|boards)`, `hand_end(winners)`, `state()`, `advice()`.

### C.3. Resultados de las pruebas (loopback, servidores detenidos al final)

Prueba de humo `python3 -m feeder.test_smoke`: **9 tests, OK** —
normal, bomba, pozo_fold, doble board, `hand_kind` ausente que deriva
a bomba, tipo nuevo (`mesa_relampago`) registrado tal cual, duplicado
que no reenvía, hueco de seq con resync automático, y endpoint de advice.

CLI contra el doble (puerto 8765): normal 14/14, bomba 13/13,
pozo_fold 11/11, doble board 10/10, gap 14 pasos con 15 enviados
(14 + 1 snapshot de resync), `resyncs=1`, `last_seq=14`;
`--hand-kind mesa_relampago` 14/14. `feed_emitter.py --bomba` 13
eventos y `--pozo-fold` 11 eventos contra mock SFS + doble. Log
consolidado en `mock/smoke_hand_kinds.log`.

**Errores reales encontrados por las pruebas y corregidos:**
1. El doble rechazaba la primera apuesta del flop en `pozo_fold`
   (ahora permite solo esa primera apuesta, medida por
   `actions_in_street`).
2. Tras un resync, el `hand_id` de la mano reintentada se perdía (el
   resync limpiaba el estado): ahora `send()` lo repone desde el evento
   reintentado antes de reenviarlo.
3. `python3 -m feeder --script gap` fallaba con `KeyError: 'gap'`
   (el CLI buscaba el flujo en `FLOWS` antes de tratar el caso
   especial): corregido.
4. Si la construcción de un evento fallaba (p. ej. stack 0 en
   snapshot), el `seq` ya se había consumido y el siguiente snapshot
   salía con seq=2 (`SNAPSHOT_SEQ_INVALIDO`): ahora hay rollback del
   `seq` al fallar la construcción. La validación local de stack 0
   (`ASIENTO_SIN_FICHAS`) rechaza antes de enviar, sin gastar seq; la
   rama de resync ante `ASIENTO_SIN_FICHAS` del receptor queda como
   defensa y documenta que el asiento debe corregirse (recompra o
   retirada) antes del siguiente `hand_start`.

### C.4. Android SDK / Gradle en esta VM — de frente

**No hay Android SDK ni Gradle configurados para compilar/firmar un APK.**

Verificado con comandos (`which gradle`, `echo $ANDROID_HOME` /
`$ANDROID_SDK_ROOT`, `ls` de los directorios, `aapt2`, `sdkmanager`):

| Herramienta | Estado verificado |
|---|---|
| `java` / `javac` | OpenJDK 25.0.5.1 presente (sirve para JADX/Ghidra, no para compilar apps) |
| `aapt` / `aapt2` | Presentes (paquete Debian `build-tools/debian`, solo empaquetado de recursos) |
| `ANDROID_HOME` / `ANDROID_SDK_ROOT` | Vacíos (sin definir) |
| `/usr/lib/android-sdk/` | Solo `build-tools/debian`; sin `platform-tools`, sin `cmdline-tools`, sin `platforms` |
| `gradle`, `sdkmanager`, `adb` | No instalados (`which` no los encuentra) |

Qué falta para conectarlo a la captura real en el emulador (no
instalado en esta tarea, solo documentado):

1. Android SDK (`cmdline-tools` + una `platform` + `build-tools` +
   `platform-tools` con `adb`), o Android Studio, con `ANDROID_HOME`
   apuntando a él.
2. Gradle (o el wrapper `gradlew` dentro de un proyecto Android) para
   compilar el APK del extractor/observador.
3. Un keystore para firmar el APK (debug o release) si se instala fuera
   del emulador de desarrollo.
4. El emulador (o dispositivo) con el juego objetivo y el extractor
   instalado, y la red local entre el extractor y el cerebro (el feeder
   apunta al cerebro con `--receiver http://<IP-cerebro>:8765`).

El feeder en sí no necesita Android: es Python puro y corre en esta VM;
lo que necesita Android es el extractor que lo alimenta con eventos
reales (hoy solo existen los flujos guionizados y el mock SFS local).

## Pendientes para conectar el extractor real al cerebro

1. **Extractor real, no guionizado:** traducir `g_getinfo` /
   `g_startgame` / `g_dealhole` / `g_dealtcard` / `g_act` / `g_showdown`
   (capa .NET/SmartFox) y/o los mensajes protobuf `shell/ppp`
   (`RoomInfo`, `BombPotStartBRC`, `HandsInfo`, `MultiBoard`,
   `ActionBRC`) a los 6 eventos, usando el `Feeder` como librería.
2. **Descriptor de mesa desde `RoomInfo` (DEX), no desde `g_getinfo`:**
   variante (`GameMode`/`RoomType`), doble board y bomba solo existen
   en el protocolo DEX; la capa .NET no los trae.
3. **`hand_kind` desde la sala:** el extractor debe tomar el tipo de
   `BombPotStartBRC` / `isInBombpot` / `GameMode` y pasarlo tal cual en
   `hand_start`; si la sala anuncia un tipo nuevo, se envía con ese
   nombre, sin renombrarlo.
4. **Aporte de bomba sin constante:** tomar `HandsInfo.bombpotChips` o
   la acción `ACTION_BOMBPOT_BB` (17) cuando llegue; no asumir 5×BB.
5. **Montos:** el extractor debe llevar totales de calle para emitir
   `call` como añadido y `bet`/`raise` como total de calle.
6. **Validar el `advice` real** del cerebro contra el STUB del doble
   (el doble no calcula equity).
7. **Android SDK/Gradle** (ver C.4) para compilar/firmar/instalar el
   extractor en el emulador.
