# Feeder — alimentador modular hacia el servidor del cerebro de Hugo

Alimentador/emisor limpio y modular (solo librería estándar de Python)
que implementa el CONTRATO EXACTO del cerebro: `POST /api/feed/source`,
`POST /api/feed/event` (un evento por petición), `GET /api/feed/state`,
`GET /api/feed/advice`, `seq` desde 1, `snapshot` inicial/resync,
`hand_kind` y `special_hands`, cartas en 2 caracteres y la convención
de montos (`call` = añadido, `bet`/`raise` = total de calle,
`post` = lo que se pone, `fold`/`check` sin `amount`).

No conoce el APK ni ninguna DLL/.so/.js: recibe eventos ya traducidos
(desde el mock SFS, desde el extractor real o desde los flujos
guionizados de `feeder/flows.py`).

## Archivos

| Archivo | Papel |
|---|---|
| `events.py` | Construcción/validación de los 6 tipos, cartas 2 caracteres (incl. `card_from_code` con el codec `ConvertCardFromCode`), convención de `amount`, `hand_kind` y `special_hands`. Puro, sin red ni estado. |
| `session.py` | Sesión por mesa: `session`/`session_id` estable, `seq` incremental, último `snapshot` guardado, diario de eventos, resolución de `hand_kind` (explícito > bomba permanente > ausente, nunca "normal" por defecto) y totales de calle. |
| `client.py` | Cliente HTTP (stdlib): `activate_source()`, `post_event()`, `get_state()`, `get_advice()`, `health()`. Cabecera `Authorization` opcional por `BRAIN_FEED_AUTH_HEADER` (el valor nunca se registra). |
| `feeder.py` | Orquestador: activa la fuente, envía con disciplina de `seq`, duplicado (no reenvía), resync automático con `snapshot` + repetición del diario ante `SEQ_FUERA_DE_ORDEN`, reintento ante `ASIENTO_SIN_FICHAS`, rollback de `seq` ante error de validación, y `hero_cards` antes de la primera acción del héroe (posteos encolados). |
| `flows.py` | Flujos guionizados de demostración: `normal`, `bomba`, `pozo_fold`, `double_board` (y `gap` en el CLI). |
| `__main__.py` | CLI: `python3 -m feeder --script normal\|bomba\|pozo_fold\|double_board\|gap`. |
| `adapter.py` | Capa adaptadora: lee JSON/JSONL/stdin o mock local y traduce a llamadas sobre `Feeder` (cartas por codigo, montos con totales de calle, `hero_cards` antes de la primera accion del heroe, `hand_kind`/`special_hands`, doble board, mensajes `g_*`). Los items no traducibles se registran y se saltan sin romper el flujo. |
| `adapter_main.py` | CLI del adaptador: `python3 -m feeder.adapter_main <archivo.jsonl\|-> [--mock] [--mock-sfs normal\|bomba\|pozo_fold\|double_board] [--receiver http://127.0.0.1:8765] [--dry-run]`. |
| `ppp_log.py` | Lector de log MITM PPP: lee lineas `PPPPackage.toLogString()` (JSONL/JSON/stdin), las clasifica por `PacketId` + `PacketDirection` y extrae el `Json` ya parseado. NO traduce a eventos del contrato ni aplica codec de carta: los codigos int de carta PPP se marcan como pendientes de codec. Interfaz para el traductor: `PppLogReader.records_for_translator()`. |
| `ppp_reader_main.py` | CLI del lector PPP: `python3 -m feeder.ppp_reader_main <log.jsonl\|-> [--only PacketId] [--stats] [--dry-run] [--receiver-check] [--log resumen.jsonl]`. Solo clasifica; no envia eventos. |
| `test_ppp_log.py` | Pruebas del lector PPP (unittest; clasificacion, lineas rotas, `PacketData` sin `Json`, filtro `--only`, stdin, CLI y loopback con `--receiver-check` en 18767). |
| `ppp_cards.py` | Codec de cartas PPP (int → 2 caracteres) como mapa configurable y separado. Sin mapa, un codigo no se traduce (nunca se inventa una carta). `load_card_map(path)` / `load_card_map_text(text)` aceptan `{"int_to_card": {...}}` o dict plano. |
| `ppp_translator.py` | Traductor PPP → 6 eventos del contrato sobre `Feeder` (reutiliza seq, resync, `hero_cards` antes del primer posteo, `hand_kind`/`special_hands`, doble board). Mapeo `PacketId` → evento segun §4.1 del informe PPP-focus. |
| `ppp_translator_main.py` | CLI del traductor PPP: `python3 -m feeder.ppp_translator_main <log.jsonl\|-> [--card-map mapa.json] [--receiver http://127.0.0.1:8765] [--table N] [--session id] [--source-screen s] [--dinamica] [--dry-run] [--stats]`. Solo loopback. |
| `ppp_live.py` | Lector en vivo PPP: lee el stream `sendTraffic` (127.0.0.1:17770) en streaming, clasifica con `PppLogReader` y traduce en vivo con `PppTranslator`. Framing `line` (por defecto) o `length-prefix` (alternativa NO verificada para 17770, ver el docstring); pre-escaneo del `hero_uid` antes del primer `hand_start`; reconexion con backoff sin perder la sesion del `Feeder` (`seq` continua); `ended`/`stopped` en las stats. |
| `ppp_live_main.py` | CLI del lector en vivo: `python3 -m feeder.ppp_live_main [--host 127.0.0.1] [--port 17770] [--framing line\|length-prefix] [--card-map mapa.json] [--receiver http://127.0.0.1:8765] [--allow-remote-receiver] [--table N] [--dinamica] [--session id] [--dry-run] [--log captura.jsonl] [--reconnect-max N] [--reconnect-delay S] [--idle-timeout S] [--max-lines N] [--stats]`. El stream es siempre loopback; el receptor remoto solo con `--allow-remote-receiver` (cerebro real de Hugo en la red de laboratorio). |
| `test_ppp_live.py` | Pruebas del lector en vivo (unittest; decode_frames, flujo completo por TCP, lineas partidas en dos escrituras, framing length-prefix, linea rota en medio del stream, reconexion sin perder seq, sin mapa de cartas, CLI --dry-run y loopback real en 18770). |
| `test_ppp_translator.py` | Pruebas del traductor PPP (unittest; flujo completo del log de ejemplo, bomba, doble board, `hero_cards` antes del primer posteo, montos, codec pendiente sin mapa, `hand_id` ausente, CLI y loopback real en 18768). |
| `test_mesas_dinamicas_feeder.py` | Pruebas de mesas dinámicas v2.13 (unittest, cliente falso; `table_key`/`tid`/`num_seats` en el snapshot, letra y mesa aprendidas de la respuesta, firma con la letra, resync con la huella, traductor con `roomid`/`tid`/`seatNum`, camino viejo sin cambios). |
| `test_adapter.py` | Pruebas del adaptador (unittest; la mayoria con cliente falso, dos contra el doble local en 18766). |
| `test_smoke.py` | Prueba de humo (unittest) contra el doble local. |
| `README.md` | Este archivo. |

## Arranque rápido (loopback)

```bash
cd ~/workspace/apk_lab
# 1. Doble local del cerebro (puerto 8765 por defecto)
python3 mock/brain_receiver.py &
# 2. Flujos del feeder contra el doble
python3 -m feeder --script normal
python3 -m feeder --script bomba
python3 -m feeder --script pozo_fold
python3 -m feeder --script double_board
python3 -m feeder --script gap          # hueco de seq + resync automático
python3 -m feeder --script normal --hand-kind mesa_relampago
# 3. Prueba de humo completa (9 tests, receptor en puerto 18765)
python3 -m feeder.test_smoke
# 4. Estado y consejo del doble
curl "http://127.0.0.1:8765/api/feed/state?table=101"
curl "http://127.0.0.1:8765/api/feed/advice?table=101&sims=2000"
```

## Capa adaptadora (JSON / mock local -> Feeder)

`adapter.py` + `adapter_main.py` permiten probar primero con un flujo
JSON o con el mock local, sin extractor real:

```bash
cd ~/workspace/apk_lab
python3 mock/brain_receiver.py &   # doble local en 127.0.0.1:8765
# 1. Archivo JSONL de ejemplo (mano normal, formatos mezclados:
#    eventos del contrato + comandos g_* con codigos de carta)
python3 -m feeder.adapter_main mock/input_example.jsonl
# 2. Archivo JSONL de mano bomba
python3 -m feeder.adapter_main mock/input_example_bomba.jsonl
# 3. Modo mock: flujo de mock/feed_example.json
python3 -m feeder.adapter_main --mock --flow flow_bomba
# 4. Modo mock SFS: guion de mock/feed_emitter.py (sin socket TCP)
python3 -m feeder.adapter_main --mock-sfs bomba
python3 -m feeder.adapter_main --mock-sfs double_board
# 5. Desde stdin (JSON o JSONL)
cat mock/input_example.jsonl | python3 -m feeder.adapter_main -
# 6. Solo validar/traducir sin enviar nada
python3 -m feeder.adapter_main mock/input_example.jsonl --dry-run
# 7. Pruebas del adaptador (cliente falso + doble local en 18766)
python3 -m feeder.test_adapter
```

Reglas de traduccion (el detalle vive en `adapter.py`):
- Entrada: JSON (`{"events": [...]}`, evento suelto o flujos nombrados
  de `feed_example.json`) o JSONL (un evento por linea) o stdin.
  Tambien mensajes crudos `g_getinfo` / `g_startgame` / `g_dealhole` /
  `g_dealtcard` / `g_act` / `g_showdown` (y formato SFS
  `{"cmd": "extension", "c": cmd, "p": params}`); `g_betturn`,
  `g_betoption`, `g_makepot`, `g_handvalue`, `g_winodds`,
  `g_finishgame`, `g_clear` y comandos desconocidos se registran y se
  saltan sin romper el flujo.
- Cartas: codigos int con `card_from_code` (`code = suit*100000 + rank`;
  code 0 = carta nula, el evento no se envia) o cartas ya en 2
  caracteres (se validan). Cartas invalidas -> evento saltado, sin
  inventar ninguna carta.
- Montos: el adaptador lleva totales de calle por asiento (reiniciados
  en cada `board` y en cada `hand_start`). `call` = lo que anade
  (`to_call` - total de calle, o `amount_added`/`call_amount`, o
  `amount` en convencion de contrato); `bet`/`raise` = total de calle
  (`amount` o `amount_total`); `post` = lo que pone; `fold`/`check`
  sin `amount`. Si falta el monto necesario, el evento se salta.
- `hero_cards`: el adaptador pre-escanea toda la entrada; si la primera
  accion del heroe llega antes que sus cartas en el archivo, emite
  `hero_cards` primero (si las cartas estan en la entrada). Si no hay
  cartas en la entrada, la accion se salta y NO se inventan cartas.
- `hand_kind`: se conserva tal cual; si falta, NO se asume `"normal"`
  (lo resuelve el `Feeder` desde `special_hands`). `--hand-kind` y
  `--special-hands` del CLI son valores explicitos del usuario, no
  inferencias. Tipos nuevos se aceptan tal cual. Doble board con
  `boards: [[...], [...]]` se conserva.
- `seq`: lo asigna el `Feeder`; el `seq` de la entrada se ignora. El
  resync ante huecos o `ASIENTO_SIN_FICHAS` lo hace el `Feeder`.
- Receptor: solo loopback (`127.0.0.1` / `localhost`); cualquier otro
  host se rechaza. `--receiver`, `BRAIN_FEED_URL` /
  `BRAIN_FEED_HOST` + `BRAIN_FEED_PORT`; auth opcional solo por
  `BRAIN_FEED_AUTH_HEADER` (nunca se muestra su valor).

Archivos de ejemplo de entrada (en `mock/`):
`input_example.jsonl` (mano normal, 15 lineas: 14 eventos enviados y
2 saltos — `g_dealhole` duplicado tras el pre-escaneo y un comando
desconocido) e `input_example_bomba.jsonl` (mano bomba, 13 eventos).

## Lector de log MITM PPP (primer paso del extractor PPP)

`ppp_log.py` + `ppp_reader_main.py` leen el log JSON de
`PPPPackage.toLogString()` — la fuente de extraccion de PP Poker
(informe `output/report_pokerx_ppp_focus.md`): cada paquete del proxy
MITM trae `PacketId` (nombre real del mensaje, leido del cable),
`PacketDirection`, `PacketData` (base64 del cuerpo protobuf) y `Json`
(el mensaje ya parseado). El lector SOLO parsea y clasifica; **no
traduce a los 6 eventos del contrato** (eso lo hace el traductor PPP,
seccion siguiente) y **no envia ningun evento al cerebro**.

```bash
cd ~/workspace/apk_lab
# 1. Log de ejemplo: mano normal + bomba + 2 lineas rotas
python3 -m feeder.ppp_reader_main mock/ppp_log_example.jsonl
# 2. Solo clasificar, sin tocar la red (comportamiento por defecto)
python3 -m feeder.ppp_reader_main mock/ppp_log_example.jsonl --dry-run
# 3. Desde stdin
cat mock/ppp_log_example.jsonl | python3 -m feeder.ppp_reader_main -
# 4. Solo ciertos PacketId (repetible, con o sin prefijo "pb.")
python3 -m feeder.ppp_reader_main mock/ppp_log_example.jsonl --only ActionBRC --only WinnerRSP
# 5. Resumen por PacketId y direccion
python3 -m feeder.ppp_reader_main mock/ppp_log_example.jsonl --stats
# 6. Comprobar que el doble local responde en loopback (GET /health, sin enviar eventos)
python3 mock/brain_receiver.py &   # doble local en 127.0.0.1:8765
python3 -m feeder.ppp_reader_main mock/ppp_log_example.jsonl --receiver-check
# 7. Guardar resumen y saltos en JSONL
python3 -m feeder.ppp_reader_main mock/ppp_log_example.jsonl --log /tmp/ppp_resumen.jsonl
# 8. Pruebas del lector (clasificacion + loopback con --receiver-check en 18767)
python3 -m feeder.test_ppp_log
```

Reglas del lector (el detalle vive en `ppp_log.py`):
- Entrada: JSONL (una linea de log por linea), JSON (objeto con
  `"lines"` o `"events"`, o una sola linea como objeto suelto) o
  stdin. Tambien el envoltorio `PkgLocal` de `Session.sendTraffic`
  (`{"tag": "traffic", "msg": "<linea de log JSON>"}`): se desenvuelve
  y se clasifica la linea interior.
- Cada linea clasificada es un registro `{packet_id, packet_id_short
  (sin "pb."), direction, json, packet_data_b64, has_json,
  cards_pending_codec, line_no}`. `direction` acepta
  `"ClientToServer"` / `"ServerToClient"` o su numero
  (1=ClientToServer, 2=ServerToClient, segun `PPPPackage.direction`).
- Si la linea trae `PacketData` y no trae `Json`, se decodifica el
  base64 (sin intentar parsear el protobuf) y el registro queda
  marcado `has_json=False`: el traductor lo vera como "sin Json
  parseado", no como error.
- Lineas rotas (JSON invalido, sin `PacketId`, `Json` que no es un
  objeto) se registran en `skipped` con `kind` y motivo
  (`no_json` / `sin_packet_id` / `json_invalido`) y se saltan sin
  romper el flujo.
- **Cartas: NO se aplica ningun codec.** Los codigos int de carta PPP
  (`card1`–`card6`, `board`, `secondBoard`, ...) se conservan tal cual
  y el registro queda marcado `cards_pending_codec=True`. El codec de
  carta PPP es una incognita abierta del informe PPP-focus (§4.4): el
  codec .NET `ConvertCardFromCode` (`suit*100000+rank`) es de SFS, no
  de PPP, y no se aplica a ciegas. Los valores int del ejemplo
  (`card1: 12`, `board: [5, 18, 33]`, ...) son ilustrativos y estan
  marcados como pendientes de codec; no son cartas traducidas.
- Receptor: solo loopback (`127.0.0.1` / `localhost`); `--receiver`,
  `BRAIN_FEED_URL` / `BRAIN_FEED_HOST` + `BRAIN_FEED_PORT` solo se
  usan con `--receiver-check` (GET /health). Auth solo por
  `BRAIN_FEED_AUTH_HEADER` (nunca se muestra su valor).

Archivo de ejemplo (en `mock/`): `ppp_log_example.jsonl` (17 lineas:
15 clasificadas — `RoomInfo` 1, `TableStatus` 1, `DealerInfoRSP` 1,
`HandCardRSP` 1, `RoundStartBRC` 4, `ActionBRC` 5 (4 con `Json` y 1
solo con `PacketData` base64), `WinnerRSP` 1, `BombPotStartBRC` 1 —
y 2 saltadas: una linea JSON rota y una sin `PacketId`; 1 registro
sin `Json` y 5 con codigos de carta pendientes de codec).

## Traductor PPP → 6 eventos del cerebro

`ppp_translator.py` + `ppp_cards.py` + `ppp_translator_main.py`
consumen los registros de `PppLogReader.records_for_translator()` y
emiten los 6 eventos del contrato sobre el `Feeder` ya existente
(seq desde 1, resync con snapshot, `hero_cards` antes de la primera
accion del heroe, `hand_kind`/`special_hands`, doble board). No se
duplica esa logica: solo cambia la fuente de los datos (log MITM PPP
en vez de JSON/mock SFS).

```bash
cd ~/workspace/apk_lab
# 1. Sin enviar (traduce y muestra con seq)
python3 -m feeder.ppp_translator_main mock/ppp_log_example.jsonl \
    --card-map mock/ppp_card_map_example.json --dry-run --stats
# 2. En loopback contra el doble local (puerto 8765 por defecto)
python3 mock/brain_receiver.py &   # doble local en 127.0.0.1:8765
python3 -m feeder.ppp_translator_main mock/ppp_log_example.jsonl \
    --card-map mock/ppp_card_map_example.json \
    --receiver http://127.0.0.1:8765 --stats
# 3. Desde stdin
cat mock/ppp_log_example.jsonl | python3 -m feeder.ppp_translator_main \
    --card-map mock/ppp_card_map_example.json --dry-run
# 4. Sin mapa de cartas: hero_cards/board quedan pendientes (no se inventan)
python3 -m feeder.ppp_translator_main mock/ppp_log_example.jsonl --dry-run --stats
# 5. Pruebas del traductor (flujo completo + loopback real en 18768)
python3 -m feeder.test_ppp_translator
```

Tabla `PacketId` → evento (informe PPP-focus, §4.1):

| `PacketId` | Evento del contrato |
|---|---|
| `RoomInfo` / `ClubRoomInfo` + `TableStatus` (+ `DealerInfoRSP` para sb/bb) | `snapshot` (descriptor: `variant` por `gameMode`, `boards` por `additionalBoard`/`secondBoard`, `format` por `roomMode`/`roomType`, `sb`/`bb`, `special_hands` por `bombpotType`; asientos con `kind: "yo"` por `player.uid == gameData.uuid`) |
| `DealerInfoRSP` | `hand_start` (boton, `hand_id` candidato, `hand_kind` si hay bomba pendiente) |
| `HandCardRSP` (`card1`–`card6`) | `hero_cards` (antes de la primera accion del heroe) |
| `RoundStartBRC` (por `stage`) / `HandsInfo` (`CRoundRD`) | `board` por calle, solo cartas nuevas (3/1/1); doble board con `boards: [[...], [...]]` |
| `ActionBRC` / `ActionRD` | `action` (tabla exacta `ActionType` → accion del contrato) |
| `BombPotStartBRC` | `hand_kind="bomba"` para la siguiente mano (sus cartas y posteos se retienen hasta el `hand_start`) |
| `WinnerRSP` | `hand_end` (ganadores por `seatid`) |
| `RoundOverBRC`, `RoundVpipBRC`, `GameDataRSP`, `AddonBRC`, `BlindStatusBRC` | sin evento del contrato (se registran como no traducidos, con motivo) |

Reglas del traductor (el detalle vive en `ppp_translator.py`):
- **Codec de cartas — regla dura.** El codec int → 2 caracteres de
  PPP NO esta confirmado y NO se asume el codec .NET
  `suit*100000+rank` (es de SFS, no de PPP). Vive en `ppp_cards.py`
  como mapa configurable (`--card-map mapa.json`). Sin mapa (o con un
  codigo sin entrada), `hero_cards`/`board` NO se emiten: quedan
  pendientes con motivo y las acciones del heroe se retienen hasta
  que lleguen las cartas. El mapa de ejemplo
  `mock/ppp_card_map_example.json` es SOLO para probar de punta a
  punta con el log de ejemplo (12→"As", 27→"Kd", 5→"Th", 18→"Qh",
  33→"Jc", 41→"9d", 7→"2s") y lleva la etiqueta "EJEMPLO DE PRUEBA —
  NO es el codec real de PPP". **El codec real solo se cierra
  correlacionando los int del log con cartas conocidas en el
  emulador** (informe PPP-focus, §4.4).
- **`hand_id` — candidato, no confirmado.** Orden:
  `DealerInfoRSP.gameid` > `TableStatus.gameid` > `HandsInfo.id`. Si
  no viene ninguno, el `hand_start` NO se emite y los eventos de esa
  mano quedan pendientes con motivo (no se inventa un `hand_id`).
- **Montos.** Suposicion documentada (informe PPP-focus, §4.4,
  validada con la aritmetica de `handChips` del log de ejemplo:
  5000−10−40=4950 en el call del heroe): `ActionBRC.chips` es **lo
  que ANADE la accion**. `call` = `chips`; `bet`/`raise` = total de
  calle previo + `chips`; `post` = `chips`; `fold`/`check` sin
  `amount`. Si un `handChips` no cuadra con los stacks seguidos, se
  registra una advertencia (no se rompe el flujo). Nada se convierte
  a ciegas ni a moneda.
- **`SeatStatus.status`.** Valores numericos sin decodificar en el
  DEX: se conservan tal cual en el estado interno y NO se inventan
  estados de asiento (conectado / sitting out / etc.).
- **Snapshot unico.** El contrato exige `snapshot` con `seq=1` y el
  `Feeder` solo lo emite una vez por sesion: el traductor emite UN
  solo `snapshot` (cuando tiene `RoomInfo` + `TableStatus` +
  `DealerInfoRSP` para sb/bb); un `TableStatus` posterior solo
  actualiza la cache de asientos, sin resync.
- **`hero_cards` antes de la primera accion del heroe.** Las acciones
  del heroe que lleguen antes se RETIENEN en el traductor hasta que
  se emita `hero_cards`; si al cerrar la mano siguen retenidas, se
  registran como no enviadas con motivo.
- **Solo `ServerToClient`.** Los registros `ClientToServer` son eco
  de lo enviado y se registran como no traducidos. Un `PacketId` sin
  mapeo en la tabla §4.1 se registra igual y se salta sin romper el
  flujo. Los registros sin `Json` parseado (solo `PacketData` base64)
  tambien se registran y se saltan.
- Receptor: solo loopback (`127.0.0.1` / `localhost` / `::1`);
  `--receiver`, `BRAIN_FEED_URL` / `BRAIN_FEED_HOST` + `BRAIN_FEED_PORT`
  apuntan al cerebro; auth solo por `BRAIN_FEED_AUTH_HEADER`.

Log de ejemplo traducido (con el mapa de ejemplo): 11 eventos,
`last_seq=11` — `snapshot` 1, `hand_start` 1, `hero_cards` 1
(`["As", "Kd"]`), `action` 4 (post 10 heroe, post 20, bet 40,
call 40), `board` 3 (flop `["Th", "Qh", "Jc"]`, turn `["9d"]`,
river `["2s"]`), `hand_end` 1 (ganador asiento 1). La bomba del
final (`BombPotStartBRC`, linea 14) queda retenida con su
`hand_kind="bomba"` porque el log termina sin `hand_start` posterior.
Sin mapa de cartas solo salen 5 eventos (`snapshot`, `hand_start`,
2 `action`, `hand_end`) y los codigos pendientes son
`[5, 7, 12, 18, 27, 33, 41]`.

### Brechas que siguen abiertas (solo se cierran con trafico real)

1. **Codec real de cartas PPP** (§4.4): correlacionar ints del log
   con cartas conocidas en el emulador (mano de prueba con cartas
   fijadas en el juego de Hugo) y fijar el mapa.
2. **`hand_id`**: confirmar que `HandsInfo.id` (o `gameid`) es el
   identificador de mano que consume el cerebro.
3. **Montos**: confirmar en trafico real que `ActionBRC.chips` es lo
   anadido (frente a `handChips` como total de calle).
4. **`SeatStatus.status`**: decodificar sus valores numericos.
5. **Mock PPP** (hecho, ver `mock/README.md` §5): `mock/mock_ppp.py`
   genera los tres flujos (normal 13 lineas -> 11 eventos,
   `last_seq=11`; bomba 11 lineas -> 12 eventos, `last_seq=12`,
   `hand_kind="bomba"`; doble board 13 lineas -> 11 eventos,
   `last_seq=11`, `boards: [[...], [...]]`) y `--all` (37 lineas ->
   32 eventos, `last_seq=32`), con archivos de ejemplo
   `mock/input_example_ppp*.jsonl` y pruebas
   `feeder/test_mock_ppp.py` (9/9, con loopback real en 18769).
   Opciones `--broken-line` (2 lineas rotas saltadas) y `--gap` (sin
   flop: turn/river rechazados como inconsistentes, 8 eventos).
6. **Lector en vivo PPP** (hecho, ver abajo): `feeder/ppp_live.py` +
   `feeder/ppp_live_main.py` leen el stream `sendTraffic` (17770) en
   vivo y traducen a los 6 eventos; `mock/mock_sendtraffic.py` es el
   servidor simulado de 17770 (ver `mock/README.md` §6).
   Pruebas `feeder/test_ppp_live.py` (11/11, con loopback real en
   18770). **Checklist del día del emulador:**
   `output/report_pokerx_ppp_checklist_emulador.md` (orden de arranque,
   verificación por puerto, framing de 17770, plan de correlación del
   codec con `mock/ppp_codec_correlation_template.csv`, validación de
   `hand_id`/montos/`SeatStatus.status` y criterio de éxito).

## Lector en vivo PPP (stream `sendTraffic` 17770 → cerebro)

```bash
cd ~/workspace/apk_lab
python3 mock/brain_receiver.py &            # doble en 127.0.0.1:8765
python3 mock/mock_sendtraffic.py --flow normal --port 17770 &
python3 -m feeder.ppp_live_main --card-map mock/ppp_card_map_example.json \
    --receiver http://127.0.0.1:8765 --reconnect-max 0 --stats
# Sin enviar: mismo comando con --dry-run
# Framing alternativo (NO verificado para 17770): --framing length-prefix
#   (el servidor simulado debe llevar el mismo: --framing length-prefix)
# Guardar la captura cruda para rejugarla: --log mock/captura.jsonl
# Pruebas: python3 -m feeder.test_ppp_live   (11/11)
```

Reglas del lector en vivo (el detalle vive en `feeder/ppp_live.py`):
- **Framing de 17770, suposición documentada, NO verificada:**
  `PkgLocal.serialize` y `BytesEncoder`/`BytesDecoder` no están
  decompilados, así que el framing exacto de los bytes de 17770 no se
  puede confirmar por estático. Modo `line` (una linea JSON por linea,
  incluido el envoltorio `PkgLocal`) por defecto; modo `length-prefix`
  (4 bytes big-endian + UTF-8, framing del `NettyServer` de 8852)
  como alternativa prestada. El día del emulador se prueba primero
  `line` y luego `length-prefix`, y se anota el que funcione.
- **Pre-escaneo:** el lector acumula registros hasta resolver el
  `hero_uid` (primer `"Uuid"` del stream) o hasta 50 registros, y solo
  entonces crea el `Feeder`/`PppTranslator`; así el primer
  `hand_start` no se descarta por falta de héroe.
- **Reconexión:** si la conexión cae, reintenta con backoff
  (`--reconnect-delay` base, se duplica, tope 30 s, hasta
  `--reconnect-max` intentos) SIN reiniciar la sesión del `Feeder`:
  el `seq` continúa y el traductor sigue con el mismo estado de
  mano/mesa. Un frame parcial se conserva y se completa tras reconectar.
- **`ended` / `stopped`:** `stopped` solo se fija ante un error real
  (el traductor se detuvo, o nunca se llegó a conectar). Que se agoten
  los reintentos DESPUÉS de haber leído un flujo completo es un fin
  normal de una captura finita y queda como
  `ended="reconnects_agotados"`; otros valores: `max_lines`,
  `idle_timeout`, `parado_usuario`, `sin_conexion`,
  `error_traductor`.
- **Receptor remoto:** el stream es siempre loopback (17770 local);
  para el cerebro real de Hugo (otra máquina de la red de
  laboratorio) se usa `--receiver http://<IP-cerebro>:8765
  --allow-remote-receiver`. Sin esa opción, el CLI rechaza cualquier
  receptor no loopback. La IP/puerto real del cerebro sigue siendo
  placeholder hasta que Hugo la pase.
- Resultados en loopback (flujo normal, 13 lineas): 11 eventos,
  `last_seq=11`, sin `stopped`; reconexión probada (servidor caído a
  mitad y vuelto: 11 eventos, `seq` continua); sin mapa de cartas,
  5 eventos y `codec_missing=[5, 7, 12, 18, 27, 33, 41]`.

## Conectar con el cerebro real de Hugo

```bash
# Por URL base (o variables BRAIN_FEED_URL / BRAIN_FEED_HOST / BRAIN_FEED_PORT)
python3 -m feeder --script normal --receiver http://<IP-cerebro>:8765
# Con autenticación opcional (solo el nombre de la variable; el valor es
# secreto del usuario y nunca se escribe en logs ni reportes)
export BRAIN_FEED_AUTH_HEADER='...'
python3 -m feeder --script normal --receiver http://<IP-cerebro>:8765
```

## Mesas dinámicas (cerebro v2.13, rama `mesas-dinamicas`)

El cerebro ya no necesita mesas pre-creadas ni letra en el login: la
mesa se crea al primer avistamiento y la letra se asigna al sentarse.

- El snapshot lleva `table_key` (la huella: SOLO el `RoomInfo.roomid`),
  opcionalmente `tid` (TableStatus, comprobación en vivo) y `num_seats`
  (5, 6 o 7; sin él, el cerebro lo infiere). El `clubid` NO forma parte
  de la huella: dos pantallas en la misma mesa entrando por clubes
  distintos deben agruparse juntas (corrección de Hugo, 2026-12-01).
- El primer snapshot se firma con el **usuario del panel**
  (`source_screen="jugador1"`); la respuesta trae `letra`, `table` (nº
  de mesa del programa, que usan los eventos siguientes), `table_key`,
  `mesa_creada` y `avisos`. El alimentador adopta la letra y la mesa, y
  desde ahí firma con la letra. La mesa nace con la fuente externa
  ACTIVA, así que no se llama a `activate_source()`.
- El traductor PPP ya manda `table_key`/`tid`/`num_seats` solo
  (`PppTranslator._ensure_snapshot`, `table_key_from_records()`).
- Uso en vivo / desde log:

```bash
python3 -m feeder.ppp_live_main --dinamica --source-screen jugador1 \
    --receiver https://45.32.207.189:8765 --allow-remote-receiver
python3 -m feeder.ppp_translator_main mock/ppp_log_example.jsonl \
    --dinamica --source-screen jugador1 --dry-run
```

- Límite declarado (decisión de Hugo pendiente): una mesa que nace de
  5 no crece a 7 por un snapshot posterior en el flujo vivo (la unión
  rechaza el snapshot distinto como `snapshot_publico_discrepa`). Las
  mesas de 7 sí funcionan enteras cuando nacen con 7.
- Pruebas: `python3 -m feeder.test_mesas_dinamicas_feeder` (16).

## Uso como librería

```python
from feeder import Feeder

f = Feeder(table=101, session_id="sesion-001",
           base_url="http://127.0.0.1:8765")
f.activate_source()
f.snapshot({"variant": "holdem", "boards": 1, "format": "cash",
            "sb": 10, "bb": 20,
            "special_hands": {"bomba": {"every": 10, "multiplier": 5}}},
           [{"seat": 1, "kind": "yo", "name": "Hero", "stack": 5000},
            {"seat": 2, "kind": "jugador", "name": "V1", "stack": 5000}])
f.hand_start("101:12345", button=3, hand_kind="normal")
f.hero_cards(["As", "Kd"])
f.action(seat=1, action="post", amount=10)
f.board("flop", cards=["As", "Kd", "Th"])
f.action(seat=2, action="bet", amount=40)
f.action(seat=1, action="call", amount=40)
f.hand_end(winners=[1])
```

## Reglas de tipos de mano (`hand_kind` / `special_hands`)

- Cada mano se etiqueta en `hand_start` con `hand_kind`: `"normal"`,
  `"bomba"`, `"pozo_fold"` u otro nombre tal cual lo anuncia la sala.
  Los tipos nuevos se aceptan y se registran, no se renombran.
- Si falta `hand_kind`, NO se asume `"normal"`: se deriva solo de
  `special_hands` con bomba permanente (`every: 1` o `"todas"`); en otro
  caso queda ausente (`None`) y se registra como tal.
- `special_hands` va en `snapshot.descriptor`, ej.
  `{"bomba": {"every": 10, "multiplier": 5}, "pozo_fold": {"every": 5}}`.
  `multiplier` es opcional: si no se muestra, no se inventa.
- `pozo_fold`: en el flop el primer pagador es `bet` con el monto del
  pozo y los demás `call`; después, y en turn/river, solo `call`/`fold`.
- `bomba`: posteos (`post`) con los montos puestos; si es permanente,
  sin acciones voluntarias preflop y primera decisión en el flop.

## Android SDK / Gradle en esta VM

**No hay Android SDK ni Gradle configurados para compilar/firmar un APK.**

Verificado con comandos (ver el reporte
`output/report_pokerx_hand_kinds_feeder.md`, Parte C):

| Herramienta | Estado |
|---|---|
| `java` / `javac` | OpenJDK 25.0.5.1 presente (sirve para JADX/Ghidra, no para compilar apps) |
| `aapt` / `aapt2` | Presentes (paquete Debian `build-tools/debian`, solo empaquetado de recursos) |
| `ANDROID_HOME` / `ANDROID_SDK_ROOT` | Vacíos (sin definir) |
| `/usr/lib/android-sdk/` | Solo `build-tools/debian`; sin `platform-tools`, sin `cmdline-tools`, sin `platforms` |
| `gradle`, `sdkmanager`, `adb` | No instalados (`which` no los encuentra) |

Qué falta para conectar el feeder a la captura real en el emulador
(no instalado en esta tarea, solo documentado):

1. Android SDK (cmdline-tools + una `platform` + `build-tools` + `platform-tools` con `adb`), o Android Studio, con `ANDROID_HOME` apuntando a él.
2. Gradle (o el wrapper `gradlew` dentro de un proyecto Android) para compilar el APK del extractor/observador.
3. Un keystore para firmar el APK (debug o release) si se instala fuera del emulador de desarrollo.
4. El emulador (o dispositivo) con el juego objetivo y el extractor instalado, y la red local entre el extractor y el cerebro (el feeder apunta al cerebro con `--receiver http://<IP-cerebro>:8765`).

El feeder en sí no necesita Android: es Python puro y corre en esta VM;
lo que necesita Android es el extractor que lo alimenta con eventos
reales (hoy solo existen los flujos guionizados y el mock SFS local).
