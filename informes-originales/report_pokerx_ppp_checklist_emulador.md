# Checklist de conexión en el emulador — extractor PPP en vivo

- **Fecha:** 2026-11-30.
- **Laboratorio:** `~/workspace/apk_lab/` — solo trabajo local, solo Python
  stdlib. Nada de esto instala ni ejecuta el APK, sus DLLs, `.so` ni `.js`;
  nada contacta servidores externos ni cuentas reales.
- **Alcance: SOLO PP Poker (PPPoker).** Quedan fuera, como siempre,
  `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`,
  `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`.
- **Fuentes:** `output/report_pokerx_ppp_focus.md` (§3 flujo PPPMain/MITM,
  §4 extracción), `output/report_pokerx_dex_dll_bridge.md` (canal 17770),
  informe de desofuscación (`output/report_pokerx_deobfuscate.md`, hosts
  127.0.0.1), `feeder/ppp_live.py` (lector en vivo, con su suposición de
  framing documentada) y `mock/mock_sendtraffic.py` (servidor simulado).
- **Estado:** este documento es una **guía para el día del emulador**. Lo
  que dice "verificado" lo está en laboratorio (loopback, con el servidor
  simulado). Lo que dice "**a confirmar en el emulador**" NO está verificado
  y no debe presentarse como tal hasta que se compruebe allí.

## 0. Datos a rellenar antes de empezar (sin inventarlos)

| Dato | Valor | Estado |
|---|---|---|
| IP del cerebro de Hugo | `___.___.___.___` | ☐ Por rellenar — sigue siendo placeholder en el contrato |
| Puerto del cerebro | `8765` (si no se cambia) | ☐ Confirmar |
| Emulador (nombre/versión) | | ☐ Por rellenar |
| Cuenta PPP de prueba (propia, sin dinero real) | | ☐ Por rellenar |
| Mesa/club de prueba | | ☐ Por rellenar |
| Mapa de cartas PPP real (`--card-map`) | (vacío hasta §6) | ☐ Se llena en el emulador |

Sin la IP/puerto real del cerebro, el receptor es el doble local
(`http://127.0.0.1:8765`) y nada sale de la máquina de laboratorio.

## 1. Prerrequisitos (en la computadora de Hugo)

- [ ] Emulador Android instalado y en marcha, con el juego PPP instalado.
- [ ] PokerX instalado en el mismo emulador (el APK ya lo tiene Hugo).
- [ ] Cuenta PPP de prueba propia, sin dinero real en juego. No usar
      cuentas reales con fondos.
- [ ] Cerebro Python de Hugo corriendo y escuchando en
      `http://<IP-cerebro>:8765`, con `POST /api/feed/source`,
      `POST /api/feed/event`, `GET /api/feed/state` y `GET /api/feed/advice`.
      Verificar antes de nada con `curl http://<IP-cerebro>:8765/health`
      (el doble local responde `{"ok": true, "events": N, "tables": [...]}`).
- [ ] En la máquina que corre el lector: `~/workspace/apk_lab/` con
      `feeder/ppp_live.py` y `mock/mock_sendtraffic.py` (para pruebas
      previas, no para el día del emulador).
- [ ] Un archivo donde guardar la captura cruda del día
      (p. ej. `mock/captura_emulador_YYYY-MM-DD.jsonl`): el lector la
      escribe con `--log` y luego se puede rejugar offline con el
      traductor (`feeder/ppp_translator_main.py`).

## 2. Orden de arranque (en este orden)

1. [ ] **Cerebro primero.** Levantar el cerebro en
       `http://<IP-cerebro>:8765` y comprobar `/health`.
2. [ ] **Lector en vivo después, antes de abrir la mesa.** Arrancar el
       lector apuntando al cerebro real (ver §3.4). El lector activa la
       fuente con `POST /api/feed/source` ANTES del primer evento; sin
       eso, los eventos se rechazan con `FUENTE_NO_ACTIVA`.
3. [ ] **PokerX.** Abrir PokerX en el emulador (el módulo PPP arranca
       `PPPGameConnector` 18999 y `WSPppServer` 16633; ver §3).
4. [ ] **Juego PPP.** Abrir el juego PPP y entrar al lobby/club. El
       cliente local del juego envía por WS 16633 el JSON con
       `gserver_ip`/`gserver_port` (o `standby_server`); PokerX arranca
       el proxy MITM con `startProxy(ip, port)` (ver §3.2).
5. [ ] **Entrar a una mesa** (la de prueba, §0). El juego se conecta al
       proxy local 4000; el proxy conecta entonces al servidor real del
       juego (solo conecta cuando el juego está conectado al proxy).
6. [ ] **Jugar una mano normal completa** (ver §8) y mirar el `--stats`
       del lector y el `GET /api/feed/state` del cerebro.

## 3. Qué verificar en cada puerto/canal

| # | Canal | Puerto | Qué dato cruza | Cómo se verifica | Qué se espera |
|---|---|---|---|---|---|
| 1 | Cerebro | `8765` en `<IP-cerebro>` | Eventos del contrato (`POST /api/feed/event`) | `curl http://<IP-cerebro>:8765/health` y `GET /api/feed/state?table=N` | `source_active: true`, `last_seq` creciendo de 1 en 1 |
| 2 | `WSPppServer` | `16633` (host `127.0.0.1`, desofuscado — verificado) | GPS al conectar; `[PPP_SCENE]::…`; JSON `gserver_ip`/`gserver_port` o `standby_server` | El lector no lo ve directamente: **a confirmar en el emulador** (ver §5). Señal indirecta: el proxy MITM arranca (punto 3) | Llega el JSON con el servidor del juego, que NO es `127.0.0.1`/`localhost` (si lo es, PokerX toma el primer `standby_server` no local) |
| 3 | Proxy MITM local | `4000` | Paquetes protobuf PPP completos (juego ↔ proxy) | Señal indirecta: empiezan a llegar lineas `toLogString` al lector (§4). **A confirmar en el emulador:** el informe PPP-focus §3.1 dice que `startProxy` devuelve `serverCount - 1 = 3999` mientras §3.2 dice que el servidor escucha en 4000 — comprobar en vivo cuál puerto escucha realmente | Tráfico PPP fluyendo por el proxy |
| 4 | `PPPGameConnector` | `18999` | Mensajes base64 del cliente del juego; solo se registran, NO se reenvían a `sendTraffic` | No alimenta el feed: no hace falta verificarlo para el extractor. **A confirmar en el emulador** si se quiere | Solo log local del módulo |
| 5 | `sendTraffic` → `NetServerLocal` | `17770` (host `127.0.0.1`, desofuscado — verificado; puerto `NetCommon.defaultPort` = 17770, verificado) | `PkgLocal{tag:"traffic", msg:<toLogString JSON>}` (y `tag:"input"`, `"cc"`, `"broadcast"`, `"init_room"`) | El lector se conecta a `127.0.0.1:17770` y recibe lineas. Si no llega nada, ver §5 | Lineas `toLogString` JSON llegando en vivo |
| — | Puente 8852 (GG) | `8852` | Solo GG (Lua). **No aplica a PPP.** | No verificar para PPP | — |

### 3.1. Framing de 17770 — lo más importante del día

**El framing exacto de los bytes que cruzan 17770 NO está verificado
estáticamente** (`PkgLocal.serialize` y `BytesEncoder`/`BytesDecoder` no
están decompilados; el pipeline de `NetClientLocal` es bytes crudos, sin
`LengthFieldBasedFrameDecoder`). El lector lleva dos modos:

- [ ] **Probar primero `line`** (por defecto): una linea JSON por linea.
      Es el formato de los logs JSONL del laboratorio y el que el lector
      ya acepta, incluido el envoltorio `PkgLocal`
      (`{"tag": "traffic", "msg": "<linea de log JSON>"}`).
- [ ] **Si `line` no da lineas parseables** (el `--stats` muestra
      `classified: 0` y `skipped` creciendo, o el lector no recibe nada
      interpretable), **probar `length-prefix`**: prefijo de 4 bytes
      big-endian con la longitud + UTF-8. Es el framing del `NettyServer`
      de 8852, PRESTADO como alternativa: **no está verificado para
      17770**. Quedarse con el modo que produzca lineas `toLogString`
      válidas y anotarlo aquí: modo que funcionó: `________`.
- [ ] Si ninguno de los dos da lineas válidas, NO inventar un tercer
      framing: guardar la captura cruda con `--log` y analizar los
      primeros bytes en el laboratorio (ese es el siguiente paso, no
      adivinarlo en caliente).

### 3.2. Cómo arranca el proxy (para reconocer si no arranca)

Verificado en el informe PPP-focus §3.4: `WSPppServer.onMessage` — si el
mensaje contiene `"[PPP_SCENE]::"`, actualiza la ubicación
(`Lobby`/`Club`/`Table`); si es JSON, arranca el proxy desde la caché
(`PREF_LAST_IP`/`PREF_LAST_PORT`) o desde `gserver_ip`/`gserver_port`
(no local) o el primer `standby_server` no local; si el servidor es el
mismo que el cacheado y el proxy ya arrancó, no reinicia. El servidor
real del juego lo decide el cliente local por WS 16633, no el APK:
**por estático no se conoce ningún host real de producción** (punto
abierto de siempre; no buscarlo en el código, se ve en vivo en el JSON
de 16633).

### 3.3. Comportamientos del módulo que NO hay que confundir con fallos

- El proxy solo conecta al servidor real cuando el juego está conectado
  al proxy local (si no hay mesa abierta, no hay tráfico: es normal).
- `PPPMain.onServerResponse` CONSUME paquetes: `ShowCaptchaRSP` se
  responde solo (captcha automático, espera aleatoria 0–2 s) y el juego
  no lo ve; `RunItMultiTimesPush`/`RunItMultiTimesWaiting` se consumen
  para guardar `riskPoolId`/`riskFromUid`. El run-it-twice fijo es
  `times=2` (`sendMultiTimes`), pero **en el decompilado no se localizó
  ningún llamador de `sendMultiTimes`: no se afirma que se ejecute**.
- `working_mode` (int, default 0) viene de `RemotePreferences`; el
  captcha y el run-it-twice dependen de él. Si el captcha no se resuelve
  solo, revisar `working_mode` (valor exacto, **a confirmar en el
  emulador**).
- `requestIpAndGps()` hace un GET a `getIpCheckUrl()` (desofuscado:
  `http://wwb.pppoker.club/poker/api/getip.php?need_gps=1`) para rellenar
  `gameData.ip` y el GPS (con spoof por prefs). Es un host conocido del
  informe de desofuscación, no un hallazgo del día; no hay que hacer
  nada con él.

### 3.4. Comando del lector en vivo (día del emulador)

```bash
# En la máquina que corre el lector (el stream 17770 es LOCAL a esa
# máquina: PokerX y el lector corren en el mismo equipo/emulador-host).
# El receptor es el cerebro REAL de Hugo (otra máquina de la red de
# laboratorio): por eso lleva --allow-remote-receiver. Sin esa opción,
# el CLI rechaza receptores no loopback.
python3 -m feeder.ppp_live_main \
    --card-map <mapa_codec_real.json> \
    --receiver http://<IP-cerebro>:8765 --allow-remote-receiver \
    --table <N> --session ppp-live-<N> \
    --log mock/captura_emulador_YYYY-MM-DD.jsonl \
    --stats
```

- Sin mapa de cartas real todavía (§6), arrancar SIN `--card-map`: los
  eventos con cartas quedan pendientes (nunca se inventan cartas) y el
  resto del flujo se verifica igual.
- `--reconnect-max` (por defecto 3, backoff 1 s duplicándose, tope 30 s)
  y `--idle-timeout` (parar tras N segundos sin datos) son para la
  sesión de captura; en laboratorio el lector sale solo al agotarse los
  reintentos tras un stream finito (`ended="reconnects_agotados"`).

## 4. Confirmar que el log `toLogString` llega

- [ ] El `--stats` del lector muestra `lines_read` creciendo y
      `classified` > 0.
- [ ] Las primeras lineas son `RoomInfo` / `TableStatus` /
      `DealerInfoRSP` (al entrar a la mesa), con `PacketId` real y
      `PacketDirection` = `ServerToClient` (el traductor solo traduce
      `ServerToClient`; `ClientToServer` es eco de lo enviado y se
      registra como no traducido).
- [ ] Cada linea trae `PacketId`, `PacketDirection`, `PacketData`
      (base64) y `Json` (mensaje ya parseado). Si llega `PacketData` sin
      `Json`, el lector lo marca `has_json=False` y sigue (ese paquete
      no se traduce).
- [ ] `GET /api/feed/state?table=N` en el cerebro muestra `last_seq`
      creciendo y `source_active: true`.
- [ ] Guardar la captura cruda (`--log`): es la prueba para rejugar
      offline y para resolver el codec (§6).

Si llega el log pero el cerebro rechaza eventos, mirar el `stopped` /
`errors` del `--stats`: `SEQ_FUERA_DE_ORDEN` y `ASIENTO_SIN_FICHAS` los
resuelve el `Feeder` con resync automático (snapshot + repetición del
diario); un error de validación distinto para el lector y se registra.

## 5. Si algo no llega — síntomas → causa probable → verificación

Solo con lo verificado en los informes. Los comandos de inspección del
emulador/host (p. ej. ver puertos en escucha) van marcados como
**a confirmar en el emulador**: no se inventa aquí ningún comando
`adb`/emulador.

| Síntoma | Causa probable (verificada) | Qué comprobar |
|---|---|---|
| El lector no conecta a 17770 (`sin conexion`) | PokerX no está abierto, o el módulo no arrancó `NetClientLocal`, o el lector apunta a otro host/puerto | PokerX abierto en el emulador; lector con `--host 127.0.0.1 --port 17770`; **a confirmar en el emulador:** si el puerto 17770 escucha en el host |
| El lector conecta pero `lines_read` = 0 | No hay mesa abierta (el proxy solo conecta con el juego conectado), o el proxy MITM no arrancó | Entrar a una mesa en el juego; revisar si llegó el JSON con `gserver_ip`/`gserver_port` por 16633 (**a confirmar en el emulador** cómo se observa ese JSON en vivo) |
| Llegan lineas pero `classified` = 0 y `skipped` crece | Framing distinto al supuesto (ver §3.1) | Probar `--framing length-prefix`; si tampoco funciona, guardar captura cruda con `--log` y analizarla en el laboratorio |
| Llegan lineas pero el cerebro rechaza con `FUENTE_NO_ACTIVA` | No se hizo `POST /api/feed/source` antes del primer evento | El lector lo hace solo al arrancar (`activate_source`); comprobar que el cerebro estaba arriba ANTES que el lector (§2) |
| El cerebro rechaza con `SEQ_FUERA_DE_ORDEN` y el lector no resincroniza | Hueco real de `seq` en el stream (paquetes perdidos) | El `Feeder` resincroniza solo; si persiste, revisar la captura cruda (`--log`) buscando huecos de `PacketId` |
| El cerebro rechaza con `ASIENTO_SIN_FICHAS` | Un asiento ocupado con stack exactamente 0 | Recompra o retirada de ese asiento en el juego; el resync solo no lo arregla (el `Feeder` lo reintenta una vez y luego lanza el error) |
| `hero_cards` no se emite nunca | No llega `HandCardRSP`, o llega sin `canViewHand`, o falta el mapa de cartas (§6) | En la captura cruda: buscar `HandCardRSP` y su `canViewHand`; sin mapa, los códigos quedan en `codec_missing` |
| El proxy no arranca | El JSON de 16633 trae un servidor local (`127.0.0.1`) y no hay `standby_server` no local, o la caché apunta a un servidor inválido | **A confirmar en el emulador:** qué JSON llega por 16633 al entrar al lobby/club |
| El juego no conecta al proxy | El juego no está configurado para usar el proxy local 4000 | Es decisión del cliente local del juego, no del APK: **a confirmar en el emulador** cómo se dirige el juego al proxy |

## 6. Plan de correlación del codec (día del emulador)

El codec int → 2 caracteres de PPP **no está confirmado** (informe
PPP-focus §4.4). El codec .NET `suit*100000+rank` es de SFS, no de PPP,
y no se asume. Se cierra así, en el emulador, con una mano de prueba:

1. [ ] Jugar (o preparar) una mano con cartas CONOCIDAS en pantalla:
      las del héroe y el board, anotadas a mano tal cual se ven.
2. [ ] En la captura cruda (`--log`), buscar esa mano por `hand_id`
      (`gameid` candidato) y anotar los ints: `HandCardRSP.card1..card6`
      frente a las cartas del héroe, y `RoundStartBRC.board` /
      `secondBoard` frente al board visible.
3. [ ] Rellenar `mock/ppp_codec_correlation_template.csv` (una fila por
      código int observado): columnas `codigo_int`, `carta_2car`,
      `mano_prueba`, `asiento`, `calle`, `packet_id`, `fecha_hora`,
      `notas`. No rellenar un código que no se haya visto con su carta
      delante.
4. [ ] Con al menos las 52 cartas (o las de la variante jugada),
      construir el mapa JSON `{"int_to_card": {"12": "As", ...}}` y
      usarlo con `--card-map`. Probar primero en `--dry-run` contra la
      captura guardada (rejugar con el traductor) antes de usarlo en vivo.
5. [ ] Hipótesis a probar (del informe, §4.4): (a) mismo esquema
      `suit*100000+rank`; (b) índice 0–51 (`rango*4+palo` o
      `palo*13+rango`). La que cuadre con TODAS las filas observadas es
      la buena; si ninguna cuadra, el mapa por filas manda y no se
      fuerza ninguna fórmula.
6. [ ] **No usar nunca el mapa de ejemplo**
      (`mock/ppp_card_map_example.json`) con tráfico real: sus ints son
      ilustrativos de laboratorio y las cartas saldrían inventadas.

## 7. Validación de `hand_id`, montos y `SeatStatus.status` (tráfico vivo)

- [ ] **`hand_id`:** candidato `DealerInfoRSP.gameid` >
      `TableStatus.gameid` > `HandsInfo.id` (orden del traductor, no
      confirmado). Comprobar en la captura: si dos manos seguidas cambian
      de `gameid`/`id`, el candidato es correcto; si no cambia, usar el
      siguiente de la lista. El `table_id` de `PPPPackage` NO es
      `hand_id` (es el id de mesa, estable entre manos).
- [ ] **Montos:** suposición documentada del traductor:
      `ActionBRC.chips` = lo que AÑADE la acción (no el total de calle).
      Validar en vivo: `call` = `chips`; `bet`/`raise` = total de calle
      previo + `chips`; `post` = `chips`. Cruzar con `handChips` (el
      stack tras la acción) y con `ActionNotifyBRC.callNeedChips` (lo que
      falta por igualar). El traductor avisa (`warnings`) si `handChips`
      no cuadra con el stack seguido: si hay avisos, la suposición no
      vale para ese caso y hay que revisarla con la captura cruda.
- [ ] **`SeatStatus.status` (int):** valores numéricos sin decodificar.
      Anotar en la captura qué valor trae cada asiento en estados
      conocidos (jugando, sentado fuera, vacío, esperando ciega) y
      construir la tabla; no inventar estados (conectado / sitting out)
      hasta tener esa correlación.
- [ ] **`RoundStartBRC.board`:** ¿acumulado o solo nuevas? El traductor
      prefiere `CRoundRD.card` (por calle) y usa el acumulado solo para
      validar. En vivo, comparar el `board` de flop/turn/river con el
      visible: si el acumulado crece 3/4/5, es acumulado; si trae 3/1/1,
      es por calle.
- [ ] **Estadísticas de sala:** `RoundVpipBRC` (VPIP) existe en
      protocolo; PFR/3-bet/c-bet no aparecen como campos: las calcula el
      cerebro desde los eventos. No bloquea el feed.

## 8. Criterio de éxito (para dar por cerrada la conexión)

- [ ] **Una mano normal completa** traducida en vivo a los 6 eventos
      con `last_seq` continuo, sin resync y sin `stopped`: `snapshot` 1,
      `hand_start` 1, `hero_cards` 1, `action` ≥ 2, `board` 3, `hand_end` 1
      (en laboratorio: 11 eventos, `last_seq=11`).
- [ ] `GET /api/feed/state?table=N` muestra el estado con stacks que
      cuadran con los posteos y el call, y `source_active: true`.
- [ ] **Si se da una bomba:** `hand_kind="bomba"` en `hand_start`, sin
      acciones voluntarias preflop (en laboratorio: 12 eventos,
      `last_seq=12`).
- [ ] **Si se da doble board:** `board` con `boards: [[...], [...]]` y
      `descriptor.boards=2` (en laboratorio: 11 eventos, `last_seq=11`).
- [ ] Captura cruda guardada (`--log`) y mapa de codec real construido
      (§6) o, como mínimo, la plantilla de correlación empezada.
- [ ] Anotado el modo de framing que funcionó en 17770 (§3.1) y el
      puerto real del proxy MITM (4000 o 3999, §3).

## 9. Qué NO hacer el día del emulador

- No usar cuentas PPP reales con dinero, ni mesas con dinero real:
  la prueba es con cuenta y mesa de prueba propias.
- No tocar servidores externos ni cuentas reales fuera del laboratorio.
- No usar el mapa de cartas de ejemplo con tráfico real (§6.6).
- No presentar como verificado lo marcado "a confirmar en el emulador"
  hasta comprobarlo allí.
- Si algo no cuadra, guardar la captura cruda y volver al laboratorio:
  no forzar el feed inventando cartas, montos o `hand_id`.

---

*Fin del checklist. Referencias: informe PPP-focus (§3, §4), informe del
puente DEX ↔ DLL (canal 17770, `NetClientLocal` con reintentos hasta 500
veces cada 1 s), informe de desofuscación (hosts 127.0.0.1), y los
módulos `feeder/ppp_live.py`, `feeder/ppp_translator.py`,
`mock/mock_sendtraffic.py` y `mock/mock_ppp.py`.*
