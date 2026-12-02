# 07 — Alimentador (feeder): del sensor al cerebro

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

El **feeder** (alimentador) es el programa Python que traduce lo que el sensor ve en la mesa a los eventos del contrato del cerebro, y los manda por HTTPS al servidor. No conoce el APK ni ninguna DLL/.so/.js: recibe eventos ya traducidos (desde el mock SFS, desde el extractor real o desde flujos guionizados) y habla el contrato exacto del cerebro. Solo librería estándar de Python.

## Cómo funciona

### El contrato (resumen)

- Endpoints: `POST /api/feed/source`, `POST /api/feed/event` (un evento por petición), `GET /api/feed/state`, `GET /api/feed/advice`. Salud: `GET /salud`.
- 6 tipos de evento: `snapshot`, `hand_start`, `hero_cards`, `board`, `action`, `hand_end`. Campos comunes: `table`, `session`, `seq` (desde 1, sin huecos), `type`, `hand_id`, `source_screen`.
- El `snapshot` lleva el descriptor **plano** en el nivel superior (variant/boards/format/sb/bb/special_hands). Variantes en mayúsculas: `PLO5`, `PLO6`, `PLO5_DB`, `PLO6_DB`, `HOLDEM`.
- `decision.amount` = fichas a **añadir**. Acciones en mayúsculas. `call` = lo añadido, `bet`/`raise` = total de calle, `post` = lo que se pone, `fold`/`check` sin `amount`.
- El consejo llega en la respuesta del evento que deja al héroe por actuar (en la práctica, la respuesta de `hero_cards`, seq 5). Un solo `snapshot` no devuelve consejo.
- `hand_kind` (`normal`/`bomba`/`pozo_fold` u otro nombre tal cual lo anuncia la sala): **nunca** se asume `normal`; se deriva solo de `special_hands` (bomba permanente) o queda ausente.
- Unión multialimentador: cada (sesión, pantalla) es un flujo aparte; los eventos públicos se deduplican por huella; con 1–2 flujos se aplica la primera versión; con 3+ flujos un evento público necesita 2 votos o queda "pending" (200, `applied=False`). Un snapshot nuevo **no** resetea el feed canónico. Un reinicio del servicio limpia la unión en memoria (las mesas persisten en sqlite).

### Piezas del feeder

| Archivo | Papel |
|---|---|
| `events.py` | Construcción/validación de los 6 tipos, cartas en 2 caracteres, convención de `amount`, `hand_kind` y `special_hands`. Puro, sin red ni estado. |
| `session.py` | Sesión por mesa: `session`/`session_id` estable, `seq` incremental, último `snapshot` guardado, diario de eventos, resolución de `hand_kind`, totales de calle. |
| `client.py` | Cliente HTTP (stdlib): `activate_source()`, `post_event()`, `get_state()`, `get_advice()`, `health()`. |
| `feeder.py` | Orquestador: disciplina de `seq`, duplicado (no reenvía), resync automático con `snapshot` + repetición del diario ante `SEQ_FUERA_DE_ORDEN`, reintento ante `ASIENTO_SIN_FICHAS`, rollback de `seq` ante error de validación, `hero_cards` antes de la primera acción del héroe. |
| `flows.py` | Flujos guionizados: `normal`, `bomba`, `pozo_fold`, `double_board` (y `gap` en el CLI). |
| `adapter.py` / `adapter_main.py` | Capa adaptadora: lee JSON/JSONL/stdin o mock local y traduce a llamadas sobre `Feeder` (cartas por código, montos con totales de calle, `hand_kind`/`special_hands`, doble board). |
| `ppp_log.py` / `ppp_reader_main.py` | Lector de log MITM PPP: lee líneas `PPPPackage.toLogString()` (JSONL/JSON/stdin), clasifica por `PacketId` + `PacketDirection` y extrae el `Json` ya parseado. **No traduce** a eventos ni aplica codec de carta. |
| `ppp_cards.py` | Codec de cartas PPP (int → 2 caracteres) como mapa configurable. Sin mapa, un código no se traduce (nunca se inventa una carta). |
| `ppp_translator.py` / `ppp_translator_main.py` | Traductor PPP → 6 eventos del contrato sobre `Feeder`. |
| `ppp_live.py` / `ppp_live_main.py` | Lector en vivo PPP: lee el stream `sendTraffic` (127.0.0.1:17770) en streaming y traduce en vivo. Framing `line` (por defecto) o `length-prefix` (alternativa **no verificada** para 17770). Pre-escaneo del `hero_uid` antes del primer `hand_start`; reconexión con backoff sin perder la sesión (`seq` continúa). |

### Tabla PacketId → evento (traductor PPP)

| `PacketId` | Evento |
|---|---|
| `RoomInfo` / `ClubRoomInfo` + `TableStatus` (+ `DealerInfoRSP` para sb/bb) | `snapshot` (variant por `gameMode`, boards por `additionalBoard`/`secondBoard`, format por `roomMode`/`roomType`, sb/bb, `special_hands` por `bombpotType`; asientos con `kind: "yo"` por `player.uid == gameData.uuid`) |
| `DealerInfoRSP` | `hand_start` (botón, `hand_id` candidato, `hand_kind` si hay bomba pendiente) |
| `HandCardRSP` (`card1`–`card6`) | `hero_cards` (antes de la primera acción del héroe) |
| `RoundStartBRC` (por `stage`) / `HandsInfo` (`CRoundRD`) | `board` por calle, solo cartas nuevas (3/1/1); doble board con `boards: [[...], [...]]` |
| `ActionBRC` / `ActionRD` | `action` |
| `BombPotStartBRC` | `hand_kind="bomba"` para la siguiente mano |
| `WinnerRSP` | `hand_end` (ganadores por `seatid`) |
| `RoundOverBRC`, `RoundVpipBRC`, `GameDataRSP`, `AddonBRC`, `BlindStatusBRC` | Sin evento (se registran como no traducidos) |

### Reglas duras del traductor

- **Codec de cartas: no se asume.** El codec int → 2 caracteres de PPP **no está confirmado**; el codec .NET `suit*100000+rank` es de SFS, no de PPP. Vive en `ppp_cards.py` como mapa configurable (`--card-map mapa.json`). Sin mapa (o con un código sin entrada), `hero_cards`/`board` **no** se emiten: quedan pendientes con motivo. El mapa de ejemplo (`mock/ppp_card_map_example.json`) es solo para probar (12→"As", 27→"Kd", 5→"Th", 18→"Qh", 33→"Jc", 41→"9d", 7→"2s") y lleva la etiqueta "EJEMPLO DE PRUEBA — NO es el codec real de PPP".
- **`hand_id` — candidato, no confirmado.** Orden: `DealerInfoRSP.gameid` > `TableStatus.gameid` > `HandsInfo.id`. Si no viene ninguno, el `hand_start` no se emite (no se inventa un `hand_id`).
- **Montos (suposición documentada).** `ActionBRC.chips` es **lo que añade** la acción (validada con la aritmética del mock: 5000−10−40=4950 en el call del héroe). `call` = `chips`; `bet`/`raise` = total de calle previo + `chips`; `post` = `chips`; `fold`/`check` sin `amount`. Si un `handChips` no cuadra, se registra una advertencia sin romper el flujo.
- **`SeatStatus.status`:** valores numéricos sin decodificar; se conservan tal cual, no se inventan estados.
- **Solo `ServerToClient`.** Los registros `ClientToServer` son eco y se registran como no traducidos.
- **Mesas dinámicas:** el snapshot lleva `table_key` (roomid solo), `tid` opcional y `num_seats` (5/6/7). El primer snapshot se firma con el **usuario del panel**; la respuesta trae `letra`, `table`, `table_key`, `mesa_creada`, `avisos`. El alimentador adopta la letra y desde ahí firma con ella. La mesa nace con fuente externa **activa**, así que no se llama a `activate_source()`. Uso: `python3 -m feeder.ppp_live_main --dinamica --source-screen jugador1 --receiver https://45.32.207.189:8765 --allow-remote-receiver`.

### Arranque rápido (loopback, sin emulador)

```bash
cd ~/workspace/apk_lab
python3 mock/brain_receiver.py &            # doble local del cerebro en 127.0.0.1:8765
python3 -m feeder --script normal
python3 -m feeder --script bomba
python3 -m feeder --script pozo_fold
python3 -m feeder --script double_board
python3 -m feeder.ppp_translator_main mock/ppp_log_example.jsonl \
    --card-map mock/ppp_card_map_example.json --dry-run --stats
python3 -m feeder.ppp_live_main --card-map mock/ppp_card_map_example.json \
    --receiver http://127.0.0.1:8765 --dry-run --stats   # con mock_sendtraffic en 17770
python3 -m feeder.test_smoke               # pruebas de humo (9)
```

## Dónde está

- Código: `~/workspace/apk_lab/feeder/` (README completo en `informes-originales/README_feeder.md`).
- Mocks: `~/workspace/apk_lab/mock/` (`brain_receiver.py`, `mock_ppp.py`, `mock_sendtraffic.py`, `mock_sfs.py`, `ppp_log_example.jsonl`, `ppp_card_map_example.json`, `ppp_codec_correlation_template.csv`).
- Checklist del día del emulador: `informes-originales/report_pokerx_ppp_checklist_emulador.md`.
- Informe de tipos de mano y feeder: `informes-originales/report_pokerx_hand_kinds_feeder.md`.

## Estado

- **91/91 pruebas en verde** (suite completa del feeder, incluidos 16 tests de mesas dinámicas y 11 del lector en vivo).
- Traducción de un log de ejemplo: 11 eventos, `last_seq=11` (snapshot, hand_start, hero_cards, 4 action, 3 board, hand_end). Sin mapa de cartas, solo 5 eventos.

## Qué falta

- Conectar el feeder al tráfico real del emulador (el lector en vivo 17770 está listo; falta el día del emulador).
- Cerrar el codec real de cartas PPP correlacionando ints del log con cartas conocidas (plantilla en `mock/ppp_codec_correlation_template.csv`).
- Confirmar `hand_id`, montos y `SeatStatus.status` en tráfico real.
- Probar el framing de 17770: primero `line`, luego `length-prefix`.
