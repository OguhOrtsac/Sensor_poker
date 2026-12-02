# REVISIÓN DEL PAQUETE DEL CEREBRO — `Paquete_del_servidor__limpio_0_7f4i.zip`

Fecha de revisión: 2026-11-30. Revisión solo de lectura, en local.
El zip original no se tocó; el paquete se extrajo a `~/workspace/brain_package/`.
No se ejecutó nada contra servidores externos ni cuentas reales.

## 1. Qué es el paquete

El cerebro de Hugo en su forma de **servidor**: un programa Python que no
reparte cartas ni muestra pantallas — **recibe los 6 eventos del contrato
por HTTP, reconstruye la mano y devuelve el consejo en la misma respuesta**.
Es el lado que recibe, junta y decide; la extracción (el emisor) es un
programa aparte, del lado de cada jugador. El programa local completo
(interfaz, simulador, mesas de práctica, Mata Ases) vive en el repositorio
hermano **Sistema_Omaha** y no viene aquí.

- **Juego que sirve: Omaha cash (y torneo) PLO5 / PLO6, board sencillo y
  doble board** (`PLO5`, `PLO6`, `PLO5_DB`, `PLO6_DB`). Solo eso.
  El motor trae además Hold'em (`holdem.py`, `holdem_brain.py`) y Mata Ases,
  pero **el enchufe no los sirve** (README §1.1: "aquí solo corre el
  enchufe de Omaha cash").
- **Contrato del enchufe: v2.8** (`docs/enchufe.md`, `docs/conexion_emisor.md`).
- **Decisión**: `brain.py:decide()` sobre un `DecisionState` reconstruido;
  Monte Carlo de equity (`simulator.py`), perfiles SEGURO / EQUILIBRADO /
  AGRESIVO, marchas por asiento (`gear_core.py`, defaults firmados en
  `data/gear_defaults.json`: SOLO = BASE_C1, PAREJA = SUELTO FIRMADO,
  TRÍO = BASE), capa de equipo (cartas de compañeros como conocidas),
  grabador de manos reales a `data/manos_reales.sqlite`.

### 1.1 Estructura (61 archivos, ~1.5 MB descomprimido)

| Parte | Contenido |
|---|---|
| `feed_server.py` (475 líneas) | El servidor HTTP (solo stdlib) y el CLI de instalación |
| `app_local/feed_core.py` (2,575 líneas) | El receptor del contrato (FeedHub): validación, secuencia, fuente, consejo |
| `app_local/feed_union.py` (348 líneas) | Unión multialimentador: varias pantallas, una mesa |
| `app_local/feed_keys.py` (130 líneas) | La llave por pantalla (candado) |
| `app_local/link_config.py` (155 líneas) | Config del enlace (`link_config.json`: rol centro/cliente, `centro_host`, pantalla, llave) |
| `app_local/gear_core.py` (422 líneas) | Marchas por asiento |
| `app_local/hand_recorder.py` (654 líneas) | Grabador de manos reales (observador, nunca rompe una mano) |
| `src/plo6_engine/` (38 módulos) | El motor: `brain.py` (3,430 líneas), `brain_opponents.py`, `call_eval.py`, `cards.py`, `cerebro2_variantes.py`, `db_brains.py`, `db_rivals.py`, `drift_rivals.py`, `evaluator.py`, `holdem.py`, `holdem_brain.py`, `holdem_table.py`, `mataases*.py` (varios), `nuts.py`, `opponents.py`, `pair.py`, `ppl.py`, `range_read.py`, `roster.py`, `simulator.py`, `table.py`, `table_session.py`, `tables.py`, `team.py`, `team_policy.py`, `tournament.py`, `tournament_brain.py`, `trio_coord.py` |
| `data/gear_defaults.json` (4,486 bytes) | Marchas firmadas del equipo |
| `docs/` (9 documentos) | `enchufe.md` (contrato, 1,115 líneas), `conexion_emisor.md`, `mapeo_campos_cerebro.md`, `peticion_alimentador.md`, `peticion_tipos_de_mano.md`, `union_multialimentador.md`, `guia_servidor_rentado.md`, `guia_red_privada.md`, `auditoria_conexion_2026-11-30.md` |
| `cerebro.service`, `iniciar-servidor.sh` | systemd y arranque a mano |
| `LEEME-SERVIDOR.md`, `README.md` (18 KB) | Instalación y descripción del servidor |

No trae: `requirements.txt`, pruebas, `feed_keys.json`, `link_config.json`,
bases SQLite (se crean al instalar), ni el programa local Sistema_Omaha.
El README afirma 1,308 pruebas en el proyecto completo (no en este paquete,
que no trae ninguna) y una auditoría HTTP real de 25/25 conductas
(`docs/auditoria_conexion_2026-11-30.md`, más addenda v2.5 con pozo_fold).

## 2. Qué necesita el servidor para correr

| Requisito | Valor (con evidencia) |
|---|---|
| Python | **3.10+** (README §1); en este VM hay 3.12.3 |
| Dependencias | **Una sola: `treys`** (evaluador de manos). `pip3 install treys` (LEEME-SERVIDOR.md:33). No hay `requirements.txt`. Todo lo demás es stdlib (`http.server`, `sqlite3`). `treys` se importa en `src/plo6_engine/cards.py:75`, `evaluator.py:16`, `ppl.py:286`, `team_policy.py:31` |
| Servidor | **1 vCPU, 1 GB de RAM, Ubuntu 24.04 LTS** — el plan de $5–6 USD/mes de Vultr o DigitalOcean, ubicación Dallas (docs/guia_servidor_rentado.md). "El programa es liviano... le sobra el servidor más chico" |
| Puerto | **8765** por defecto (`PLO6_PORT`, `link_config.json` → `puerto`). Con rol `centro` escucha en `0.0.0.0`; sin config, en `127.0.0.1` (`feed_server.py`, `main()`) |
| Arranque | `./iniciar-servidor.sh` a mano, o `cerebro.service` (systemd, `Restart=always`, `RestartSec=3`). Ojo: la unidad trae `WorkingDirectory=/home/ubuntu/cerebro` y `ExecStart=/usr/bin/python3 /home/ubuntu/cerebro/feed_server.py` — **hay que ajustar esas rutas** al usuario y carpeta reales de la caja |
| Datos en disco | Todo junto al programa, en `data/`: `tables.sqlite` (mesas, la crea `--crear-mesa`), `manos_reales.sqlite` (todas las manos), `feed_config.json` (interruptor de fuente), `feed_bitacora.jsonl`, `gear_config.json`, `gear_defaults.json`, y `feed_keys.json` (llaves, se genera en la caja, **nunca se sube a un repositorio**). Rutas movibles con `PLO6_TABLES_DB`, `PLO6_HANDS_DB`, `PLO6_FEED_CONFIG`, `PLO6_FEED_LOG`, `PLO6_GEARS_CONFIG`, `PLO6_FEED_KEYS`, `PLO6_LINK_CONFIG`, `PLO6_HOST`, `PLO6_PORT`, `PLO6_FEED_ADVICE_SIMS` |
| Instalación (una vez) | `python3 feed_server.py --crear-mesa "Mesa del equipo"` (crea la mesa y la deja con fuente **externa** activa; el nº impreso es el `table` de cada evento; variante por defecto `PLO5`, ciega 1.0; flags `--variante`, `--ciega`) y luego `python3 feed_server.py --generar-llaves A B C` (muestra cada llave **una sola vez**; si el archivo ya existe, no lo pisa) |
| Plan B | El mismo cerebro puede correr en la PC de un jugador como centro de una red privada Tailscale (`docs/guia_red_privada.md`; plan personal gratis hasta 6 usuarios, uso no comercial) |

## 3. Endpoints y su alineación con el contrato acordado

### 3.1 Endpoints reales (`feed_server.py`, docstring y `Handler`)

| Ruta | Método | Llave | Qué hace |
|---|---|---|---|
| `POST /api/feed/event` | POST | Sí | Un evento del contrato; responde el ack con `state` y `advice` |
| `POST /api/feed/source` | POST | Sí | Interruptor de fuente: `{"table": N, "mode": "externa"}` (modos: `manual` / `prueba` / `externa`) |
| `GET /api/feed/source` | GET | Sí | Estado del interruptor |
| `GET /api/feed/state?table=N` | GET | Sí | Foto completa de la mesa + estado del enchufe + consejo |
| `GET /api/feed/advice?table=N&sims=2000` | GET | Sí | Consejo recalculado (del «yo» canónico; el de cada pantalla va en sus respuestas) |
| `GET /salud` | GET | No | `{"ok": true, "servidor": "feed"}` — "estoy vivo", nada más |

Cualquier otra ruta responde 404. **No existe `GET /health`** (ver §4.5).

### 3.2 Coincidencias con el contrato acordado con Hugo — SÍ encajan

- **6 eventos** (`snapshot`, `hand_start`, `hero_cards`, `board`, `action`,
  `hand_end`), `table` (alias `table_id`), `session` (alias `session_id`),
  `seq` desde 1 (`feed_core.py:126`, `apply_event()`, líneas 572 y ss.).
- **Disciplina de secuencia**: duplicado idempotente (200, `applied: false,
  duplicate: true`), fuera de orden rechazado con `SEQ_FUERA_DE_ORDEN` y
  `needs_snapshot: true`, sesión nueva solo con `snapshot` con `seq=1`,
  rechazo sin tocar el estado (`state_unchanged: true`).
- **Fuente**: sin `POST /api/feed/source` con `mode: "externa"`, todo evento
  se rechaza con `FUENTE_NO_ACTIVA` (409).
- **`ASIENTO_SIN_FICHAS` (409)**: asiento ocupado con stack en 0 exacto no
  abre mano; el `snapshot` es la vía de resincronización.
- **Montos**: `call` = lo que añade, `bet`/`raise` = total de la calle,
  `post` = lo que pone, `fold`/`check` sin `amount`
  (`docs/conexion_emisor.md` §6; `_ev_action`, `feed_core.py:2000` y ss.).
- **`hand_kind`** (`normal` / `bomba` / `pozo_fold`) leído en `hand_start` y
  en `snapshot.hand`; respaldo desde `special_hands` de la mesa si la mano
  no trae etiqueta y la regla es permanente (`every: 1`); etiqueta
  desconocida se guarda como cruda y visible, no se renombra
  (`_resolve_hand_kind`, `feed_core.py:325`; `docs/peticion_tipos_de_mano.md`:
  "IMPLEMENTADO en el receptor (contrato v2.5)").
- **Doble board**: `board` con `boards: [[...],[...]]`, equity por board
  (`equity_board1`, `equity_board2`) y `scoop_rate`.
- **Datos lentos**: `player_id`, `stats` crudas con su rótulo y nº de manos,
  `status` por asiento — se capturan y se guardan; **el consejo en vivo
  todavía no los consume** (README §3.5 y §9: "es la capa siguiente").
- **Respuesta aceptada (200)**: `{"ok": true, "applied": true, "table": N,
  "session": "...", "seq": N, "last_seq": N, "state": {...}, "advice": ...}`
  (`feed_core.py:770-780`). `advice` es `null` si no es turno del héroe o
  no se conocen sus cartas; si hay consejo trae `available: true`,
  `equity`, `equity_ci`, `adjusted_equity` y `decision` con `action` en
  `CHECK` / `CALL` / `RAISE` / `FOLD`, `amount` (fichas a añadir ahora) y
  explicación auditable (`feed_core.py:2191` y ss.; `docs/enchufe.md` §6).
  En `pozo_fold`, la decisión solo puede ser `CALL` / `BET` por el bote /
  `FOLD`, con `modo: "pozo_fold"` y el umbral `1/(k+1)`.
- **Unión multialimentador**: con `source_screen`, cada pantalla lleva su
  propia `session` y su propio `seq`; lo público se vota por huella, lo
  privado (cartas de cada compañero) se fusiona como cartas conocidas
  (`feed_union.py`, `feed_core.py:792` y ss.). Sin `source_screen`, un
  emisor por mesa, como siempre.
- **Candado por pantalla (v2.8)**: llave en encabezado `X-Feed-Key` o campo
  `feed_key` del cuerpo; sin llave o inventada → 401 `LLAVE_INVALIDA`;
  evento sin pantalla → 400 `FALTA_PANTALLA`; llave de otra pantalla →
  403 `LLAVE_DE_OTRA_PANTALLA`; archivo de llaves roto → 503
  `LLAVES_ROTAS` (falla cerrado). Las lecturas también piden llave.

### 3.3 Diferencias y brechas — hay que corregir del lado del feeder/APK

1. **Variantes: solo Omaha, en MAYÚSCULAS.** El receptor solo acepta
   `PLO5`, `PLO6`, `PLO5_DB`, `PLO6_DB` (`feed_core.py: FEED_VARIANTS`,
   línea ~111; `_validate_descriptor`). Cualquier otra → 
   `VARIANTE_NO_SOPORTADA`. Nuestro traductor PPP emite por defecto
   `variant: "holdem"` (minúsculas) y 2 cartas (`feeder/ppp_translator.py:82,
   204`); el cerebro real lo rechazaría, y `hero_cards` con 2 cartas
   fallaría con `NUMERO_CARTAS` (PLO5 exige 5, PLO6 exige 6;
   `_ev_hero_cards`, línea ~1865). **Consecuencia: el camino PPP → cerebro
   real solo sirve para mesas PLO5/PLO6 de PPPoker** (`GAME_MODE_PLO_5_CARDS
   = 10`, `GAME_MODE_PLO_6_CARDS = 18` del informe PPP-focus). Las mesas
   Hold'em de PPP no las sirve este cerebro, aunque el motor traiga
   `holdem.py` / `holdem_brain.py` — el enchufe no los sirve. Si Hugo
   quiere Hold'em, hay que construir esa integración en el cerebro, o
   limitar el prototipo a PLO5/PLO6.
2. **El descriptor va en el NIVEL SUPERIOR del `snapshot`, no anidado.**
   El cerebro lee `event.get("variant")`, `event.get("boards")`,
   `event.get("format")`, `event.get("sb")`, `event.get("bb")` y
   `event.get("special_hands")` directamente del evento
   (`feed_core.py:1356-1450`, `_validate_descriptor`; `docs/enchufe.md`
   §5.1, con ejemplo JSON con `"variant": "PLO5"` al mismo nivel que
   `"type": "snapshot"`). Nuestro feeder mete esos campos dentro de
   `ev["descriptor"]` (`feeder/events.py:136`, `build_snapshot`) y nuestro
   doble `mock/brain_receiver.py` los lee de ahí — por eso los 75 tests
   en loopback pasaban. Contra el cerebro real, el descriptor anidado
   **se ignoraría**: variante, boards y ciegas no se validarían (mandaría
   la mesa creada), y `special_hands` anidado tampoco se leería. Hay que
   aplanar el descriptor en el feeder (o hacer que el cerebro acepte el
   anidado; la forma canónica es la plana).
3. **La mesa manda: hay que crearla antes.** La mesa debe existir
   (`--crear-mesa` con variante y ciega grande) o el evento se rechaza
   con `MESA_NO_EXISTE` (404). Si el snapshot declara otra variante u
   otra ciega grande que la de la mesa creada → `SNAPSHOT_INVALIDO`
   (la mesa manda). Nuestro doble acepta cualquier mesa; el real no.
4. **Asientos 1..6.** El receptor exige `seat` entero entre 1 y 6
   (`_ev_snapshot`, `feed_core.py:1451` y ss.). Las mesas PPP pueden ser
   de 9 asientos — hay que verificar en vivo si PPPoker PLO usa 6-max
   o si esto bloquea mesas de 9.
5. **La llave no viaja como `Authorization`.** El cerebro solo lee el
   encabezado `X-Feed-Key` o el campo `feed_key` del cuerpo
   (`feed_server.py: _guard`). Nuestro `BrainClient` manda el valor de
   `BRAIN_FEED_AUTH_HEADER` como cabecera `Authorization`
   (`feeder/client.py:51-54`) → contra el servidor con llaves daría
   **401 `LLAVE_INVALIDA`**. Hay que cambiar el cliente a `X-Feed-Key`
   (o mandar `feed_key` en el cuerpo). Además, sin archivo de llaves el
   servidor arranca **ABIERTO** y lo avisa en voz alta: en el servidor
   rentado las llaves hay que generarlas antes de jugar.
6. **`GET /health` no existe.** Nuestro `BrainClient.health()` pide
   `/health` (`feeder/client.py`); el servidor real solo tiene `/salud`
   → 404. Cambiar el chequeo a `/salud`.
7. **El cerebro NO habla el protocolo CC.** Búsqueda en todo el paquete:
   cero menciones de `SCAction`, `CCPackage`, `CSLogin` o `CCServer`.
   El consejo viaja **en el ack del mismo POST** y por `GET /api/feed/advice`.
   Nadie lo ejecuta: nuestro feeder solo lee el consejo y lo imprime
   (`feeder/feeder.py:242`, `adapter_main.py:272`), y el cerebro no
   emite órdenes. **Falta el ejecutor**: el componente que toma
   `decision` (`CHECK`/`CALL`/`RAISE`/`FOLD` + `amount`) y la convierte
   en `SCAction` al servidor CC (ruta del inventario de modificación) o
   en `ActionREQ` PPP. Es el eslabón que falta para cerrar el prototipo
   híbrido. (Además, `decision.action` viene en MAYÚSCULAS y `amount`
   son fichas a **añadir**, mientras que en el contrato de eventos
   `bet`/`raise` es total de calle — la traducción la debe hacer el
   ejecutor, no el cerebro.)
8. **`hand_id` obligatorio y con control de mano.** Los eventos de una mano
   sin `hand_id` o con otro `hand_id` que la mano en curso se rechazan
   (`MANO_DISTINTA`, `SIN_MANO`). Nuestro traductor usa el candidato
   `gameid` (no confirmado) — sigue abierto.
9. **`source_screen` es la llave de la unión.** Con llave es obligatorio
   (`FALTA_PANTALLA` si falta). Nuestro feeder sí lo manda siempre — bien.
   Con varias pantallas, cada una declara a SU jugador como `kind: "yo"`
   y a los demás compañeros como `"compañero"`; el consejo de cada
   pantalla viaja en el ack de SUS eventos.

## 4. Secretos

**No hay secretos reales en el paquete.** Revisión por búsqueda de
tokens, claves, contraseñas, `api_key`, `BEGIN` de claves y hosts/IPs:

- No hay `feed_keys.json` ni `link_config.json` (se generan en el servidor).
- No hay contraseñas, tokens de API ni claves privadas en ningún archivo.
- No hay IPs reales de servidores: solo la IP de ejemplo `100.101.102.103`
  en `docs/guia_red_privada.md` y el placeholder `45.32.x.x` en la guía
  del servidor rentado.
- La guía del servidor rentado (`docs/guia_servidor_rentado.md`) incluye
  **una llave pública SSH** (ed25519) para pegar al crear el VPS.
  Es una llave **pública**, no un secreto — no se reproduce su valor en
  este informe por prudencia; está en ese documento, lista para usar.
  Con ella, quien la tenga entra a instalar sin contraseñas: Hugo debe
  saber que esa llave es la que da acceso de instalación al servidor.
- `data/gear_defaults.json` está presente (4,486 bytes, marchas firmadas);
  no contiene secretos.
- Advertencia vigente del propio paquete: `feed_keys.json` **nunca se sube
  a un repositorio**; las llaves de pantalla se reparten en privado.

## 5. Prueba de humo (loopback, sin red externa)

**No se pudo arrancar el servidor en este VM.** `python3 feed_server.py`
falla al importar con `ModuleNotFoundError: No module named 'treys'`
(`src/plo6_engine/evaluator.py:16`, vía `feed_core.py:85`). `treys` no
está instalado aquí y la tarea prohíbe instalar dependencias de red, así
que no se instaló ni se forzó el arranque. Python en este VM: 3.12.3
(el paquete pide 3.10+). Para la prueba real hace falta `pip3 install
treys` en la máquina donde se pruebe. Sin `treys` no hay arranque posible:
es dependencia dura del motor, no opcional.

## 6. Plan de despliegue ordenado (sin ejecutar todavía)

1. **Hugo contrata el VPS**: Vultr o DigitalOcean, Ubuntu 24.04 LTS,
   1 vCPU / 1 GB RAM ($5–6 USD/mes), Dallas. Al crear el servidor, pegar
   la llave pública SSH del documento de la guía (es la vía de acceso
   para instalar).
2. **Hugo pasa la IP del servidor** (la muestra el proveedor al terminar).
   Solo eso por chat; nada de contraseñas por chat.
3. **Subir el paquete** a la caja (p. ej. `~/cerebro`), ajustar
   `cerebro.service` a la ruta y usuario reales (`/home/ubuntu/cerebro`
   es un ejemplo).
4. **Instalar**: `sudo apt update && sudo apt install -y python3 python3-pip`
   y `pip3 install treys`.
5. **Crear la mesa**: `python3 feed_server.py --crear-mesa "Mesa del equipo"
   --variante PLO5 --ciega <bb real>` (o PLO6 / PLO5_DB / PLO6_DB según la
   mesa; la variante y la bb mandan y el snapshot debe coincidir).
6. **Generar las llaves**: `python3 feed_server.py --generar-llaves A B C`
   (una por pantalla; mostrar una vez y repartir en privado; guardar
   `feed_keys.json` solo en la caja).
7. **Arrancar como servicio**: copiar `cerebro.service`, `daemon-reload`,
   `enable --now cerebro`; comprobar `curl http://127.0.0.1:8765/salud`.
8. **Probar de punta a punta desde fuera**: sin llave → 401, llave de otra
   pantalla → 403, llave correcta → consejo de vuelta.
9. **Ajustes del feeder antes de conectar de verdad** (§3.3): aplanar el
   descriptor en el snapshot, variantes en mayúsculas `PLO5`/`PLO6`,
   llave por `X-Feed-Key`, chequeo de salud a `/salud`, mesas PLO5/PLO6
   (no Hold'em) y asientos 1..6.
10. **Construir el ejecutor** de consejo → `SCAction` (CC) o `ActionREQ`
    (PPP), que hoy no existe en ningún lado.
11. **Validar en el emulador** con tráfico real: codec de cartas PPP,
    `hand_id`, montos y `SeatStatus.status` (abiertos del lado APK).

## 7. Datos que faltan de Hugo

1. La IP del servidor una vez contratado (y el proveedor elegido).
2. La variante y la ciega grande reales de su mesa (PLO5/PLO6, bb en fichas)
   para crear la mesa.
3. Las pantallas del equipo (A, B, C…) para generar sus llaves.
4. Decisión: ¿el prototipo es solo PLO5/PLO6, o quiere Hold'em también?
   (Hold'em exige integrar `holdem_brain.py` al enchufe, que hoy no lo sirve.)
5. Las llaves generadas se reparten en privado; la llave SSH pública ya
   está en la guía, pero si Hugo prefiere otra, que lo diga antes de
   contratar.
6. Confirmación de la vía de ejecución del consejo: CC (`SCAction`) o
   directa por PPP (`ActionREQ`).

## 8. Veredicto corto

El paquete es el cerebro real, completo y coherente: contrato v2.8,
Omaha PLO5/PLO6 (sencillo y doble board), candado por pantalla, unión
multialimentador y marchas firmadas. **Encaja con nuestro feeder en lo
esencial (6 eventos, seq, montos, hand_kind, doble board), pero NO
tal cual está hoy**: hay que aplanar el descriptor del snapshot, usar
variantes en mayúsculas, mandar la llave por `X-Feed-Key`, y — lo más
importante — el camino solo sirve para mesas **PLO5/PLO6**, no Hold'em,
y **falta el ejecutor** que convierta el consejo en acción, porque el
cerebro no habla CC. Con esos ajustes, más `pip install treys` y un VPS
pequeño de $5–6/mes, el servidor queda listo para recibir el feed.
