# 06 — Mesas dinámicas: la mesa y la letra nacen del primer avistamiento

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

Desde la v2.13 del cerebro, las mesas **no se pre-crean** y la letra **no se asigna en el login**. El cerebro **crea la mesa cuando el alimentador la ve por primera vez**, y la letra se asigna en ese primer avistamiento, en orden de llegada por mesa. El login solo autentica.

Motivo (Hugo, 2026-12-01): las mesas de la sala son de 5, 6 o 7 jugadores, con variantes y ciegas distintas, y nadie las puede pre-crear todas. Un jugador puede llegar primero a una mesa y esperar a que lleguen más. Tiene que escalar a muchísimos jugadores, agrupados por ID de mesa: mismo ID mesa → una mesa del cerebro (A/B/C); distinto ID mesa → otra mesa, jugando individualmente.

## Cómo funciona

### La huella: SOLO el roomid

La huella que agrupa las pantallas que miran **la misma mesa** es el **`RoomInfo.roomid`** (entero, campo protobuf 1). Forma canónica: el texto del roomid (p. ej. `"101"`).

El `clubid` **NO** forma parte de la huella (corrección de Hugo, 2026-12-01): los jugadores pueden entrar a la **misma mesa desde clubes distintos**, así que el clubid partiría una mesa en varias — dos pantallas en la misma mesa entrando por clubes distintos recibirían huellas distintas y cada una sería A en su propia mesa, en vez de A y B en la misma. La APK actual ya se comporta así (quienes entran por clubes distintos se ven en la misma mesa).

- `TableStatus.tid` (entero, campo 10) es la **comprobación en vivo**: si el snapshot trae `tid` y no coincide con el `roomid`, la respuesta lleva el aviso `TID_NO_COINCIDE` y la huella sigue siendo el roomid (se avisa, no se asume nada).
- El `PPPPackage.table_id` del cable (canónico, estable entre manos, el que la APK guarda en `PPPMain.gameData.tableId`) **NO** llega por el canal actual del log (17770: `toLogString()` no lo incluye), así que no se usa. Leerlo exigiría el flujo MITM crudo del puerto 4000.
- No existe ningún campo llamado `tableId` ni "ID mesa" con ese nombre literal. No son la mesa: `clubid` (el club), `roomName` (nombre visible, se repite), `gameid`/`HandsInfo.id` (candidatos a `hand_id`), `ppsrid`/`ppstid` (semántica sin decodificar).

### El flujo

```
Jugador hace login (solo autentica, sin letra)
  -> se sienta en una mesa -> el alimentador manda su snapshot
     con table_key (la huella) + variante + ciega + asientos
  -> el cerebro busca la huella:
     - no la conoce y el evento es un snapshot:
       CREA la mesa (variante, ciega, nº de asientos del
       descriptor; fuente externa ACTIVA desde que nace) y
       el jugador recibe la A
     - la conoce: el jugador recibe la primera letra libre
       en esa mesa (B si ya hay A, C si ya hay A y B)
     - otra huella: OTRA mesa, con su propia A
  -> la respuesta del POST dice: su letra, la huella, el nº
     de mesa del programa y si la mesa se acaba de crear
```

El alimentador firma el primer snapshot con su **usuario del panel** (`source_screen: "jugador1"`): es lo único estable que tiene antes de tener letra. El servidor lo traduce a su letra antes del candado, así que el candado, la unión, el consejo y el puente CC siguen viendo letras como siempre. La respuesta le dice su letra; a partir de ahí firma con la letra (o sigue firmando con su usuario; el servidor la traduce igual).

### El snapshot con huella

| Campo | Qué es |
|---|---|
| `table_key` | La huella: el roomid (entero `101`, texto `"101"` u objeto `{"roomid": 101}`). Un `clubid` en el objeto se ignora. Alias: `huella`. También vale el campo suelto `roomid`. |
| `tid` | Opcional: el `tid` de `TableStatus`, comprobación en vivo. Si difiere del roomid, aviso `TID_NO_COINCIDE` (sin tumbar el evento). |
| `num_seats` | Opcional: nº de asientos físicos de la mesa (5, 6 o 7). Si no viene, se infiere del asiento ocupado más alto, con suelo 5. |

El primer snapshot de una mesa nueva **debe** traer variante y ciega grande (son los datos con los que nace la mesa); sin ellos, `DESCRIPTOR_INVALIDO`.

La respuesta del primer avistamiento añade: `letra` (`"A"`, `"B"`, `"C"` o `null` si las tres están ocupadas), `table_key`, `mesa_creada` (true solo cuando el snapshot acaba de crear la mesa) y `avisos`.

Errores nuevos: `HUELLA_INVALIDA` (400), `HUELLA_NO_COINCIDE` (409, la huella manda), `MESA_NO_EXISTE` (404, un evento que no es `snapshot` trae una huella aún no vista).

### Mesas de 5, 6 y 7 asientos

La mesa se define por su nº de **asientos físicos** (5, 6 o 7), no por cuántos jugadores hay sentados (Hugo, 2026-12-01). Dos caminos, en este orden:

1. **El snapshot ya trae la capacidad.** El primer snapshot declara `num_seats` (el `seatNum` de `RoomInfo`, que el alimentador ya manda) y la mesa **nace** con esa capacidad, aunque solo haya 2 ocupados. Un snapshot posterior que declare una capacidad mayor también crece la mesa (aunque el asiento nuevo aún esté vacío). La mesa nunca se encoge.
2. **Regla de la unión: solo añadir asientos es un cambio de elenco, no una mala lectura.** Un snapshot posterior cuya parte pública difiere de la ya aplicada **solo por añadir asientos** se aplica y la mesa crece. "Solo añadir" significa, con precisión (`snapshot_is_roster_growth`): mismo descriptor (variante, boards, formato, sb, bb, `special_hands`); cada asiento ya aplicado sigue presente con el **mismo nombre** (la identidad de un asiento es su nº + su nombre); al menos un asiento nuevo, ninguno quitado, ningún nombre cambiado. No se comparan los stacks ni la mano (cambian durante el juego), ni el `kind` (cada pantalla llama "yo" a su asiento; es privado). Cualquier otra diferencia —asiento quitado, nombre cambiado, descriptor distinto, solo stacks movidos— sigue siendo alarma (`snapshot_publico_discrepa`). El crecimiento **no rebobina la mano**: si llega en medio de una mano, no se aplica (alarma con `roster_growth_pending`) y se aplica con el próximo snapshot entre manos.

Las posiciones del héroe para 7 jugadores son BTN, SB, BB, UTG, MP, HJ, CO. El simulador local de torneos (`tournament.py`) sigue siendo de 6 asientos (no es el camino del feed).

## Dónde está

- Código (cerebro): `app_local/mesas_dinamicas.py` (nuevo, puro), `src/plo6_engine/tables.py` (`huella`, `num_seats`, `find_by_huella`, `grow_table`), `src/plo6_engine/table_session.py`, `app_local/feed_core.py`, `app_local/feed_union.py` (`snapshot_is_roster_growth`), `feed_server.py` (resolución antes del candado, letra al sentarse).
- Doc: `informes-originales/brain_repo_docs/mesas_dinamicas.md`.
- Pruebas: `tests/test_mesas_dinamicas.py` (44 pruebas) + `feeder/test_mesas_dinamicas_feeder.py` (16 pruebas).
- Lado alimentador: `feeder/events.py` (`build_snapshot` acepta `table_key`/`tid`/`num_seats`), `feeder/ppp_translator.py` (`table_key_from_records()`), flags `--dinamica` en `ppp_live_main.py` y `ppp_translator_main.py`.

## Estado

- **Desplegado (v2.13, PR #2) el 2026-12-01.** Las 10 mesas pre-creadas se **cancelaron**; las mesas 2 y 3 quedan solo para pruebas.
- Pruebas: 57/57 en verde en local (43 previas + 14 nuevas de la regla de crecimiento), más 44 del cerebro y 16 del feeder.

## Qué falta (solo se verifica en vivo)

- Que `roomid == tid` en tráfico real (los mocks usan 101 por construcción).
- La unicidad global del `roomid` (si dos mesas distintas compartieran roomid, se mezclarían).
- Que `RoomInfo.seatNum` sea de verdad el nº de asientos físicos (si no lo fuera, el camino 1 fallaría y la regla de crecimiento es el respaldo).
- Que el primer snapshot traiga siempre todos los asientos ocupados desde el primer momento.
