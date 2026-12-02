# 02 — Arquitectura del sistema completo

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

El sistema tiene tres piezas: el **sensor** (la APK Chessai en el emulador, que lee las mesas y ejecuta órdenes), el **cerebro** (el servidor en Vultr, que recibe la información, calcula el consejo y lo devuelve como orden) y el **alimentador** (el feeder, que traduce lo que el sensor ve al contrato del cerebro). El jugador entra por el **panel** del cerebro.

## Cómo funciona

### Diagrama en texto

```
Emulador (computadora de Hugo)
┌─────────────────────────────────────────────────────────────────┐
│  Juego PP Poker (PPPoker, "Pepe")                               │
│        │  tráfico de mesa por el proxy MITM del módulo          │
│        ▼                                                        │
│  APK Chessai (módulo Xposed/LSPosed, com.example.hhpoker)       │
│    - lee el tráfico (RoomInfo, TableStatus, ActionBRC, ...)     │
│    - lo reenvía por 127.0.0.1:17770 (PkgLocal "traffic")        │
│    - muestra el overlay (dragón) con el consejo / modo          │
│    - ejecuta órdenes SCAction por el proxy (ActionREQ)          │
│        │                                                        │
│  Alimentador (feeder, Python, en la misma máquina o en red)     │
│    - lee 17770 (ppp_live.py) o un log (ppp_translator.py)       │
│    - traduce a los 6 eventos del contrato del cerebro           │
│        │  HTTPS POST /api/feed/event (puerto 8765)              │
└────────┼────────────────────────────────────────────────────────┘
         │
         ▼
Servidor Vultr 45.32.207.189 (cerebro-omaha, Ubuntu 24.04)
┌─────────────────────────────────────────────────────────────────┐
│  feed_server.py (puerto 8765, HTTPS)                            │
│    - feed: recibe eventos, calcula el consejo (equity, acción)  │
│    - panel: login de jugadores, letras, modelos, estadísticas   │
│    - mesas dinámicas: crea la mesa al primer avistamiento       │
│    - unión multialimentador: junta varias pantallas             │
│  Puente CC (mismo proceso, TCP puerto 19001)                    │
│    - recibe CSLogin/CSPing de la APK, responde SCLogin/SCFuel   │
│    - envía SCAction con el consejo a la APK de esa pantalla     │
│        │  TCP 19001, SCAction                                   │
└────────┼────────────────────────────────────────────────────────┘
         │
         ▼
  APK Chessai: overlay "CALL 20" → retardo 800 ms → ejecuta en el juego
```

### Puertos y canales (resumen)

| Puerto / canal | Qué es | Quién habla con quién |
|---|---|---|
| 8765 HTTPS | Feed + login + panel | Alimentador/APK → cerebro |
| 19001 TCP | Puente CC | APK ↔ cerebro (consejo como SCAction) |
| 17770 TCP loopback | Canal local del módulo | APK → alimentador (tráfico de mesa) |
| 4000 (proxy MITM) | Proxy protobuf PPP | Juego ↔ servidor del juego, pasando por el módulo |
| 16633 WS local | Servidor WS del módulo | Juego → módulo (escena PPP) |
| 18999 | PPPGameConnector | Juego → módulo (solo registro base64) |
| 8852 | Puente .NET (GG/IDN) | Fuera del prototipo PPP |

### El contrato cerebro ↔ alimentador (resumen)

- 6 tipos de evento: `snapshot`, `hand_start`, `hero_cards`, `board`, `action`, `hand_end`. Campos comunes: `table`, `session`, `seq` (desde 1, sin huecos), `type`, `hand_id`, `source_screen`.
- El `snapshot` lleva el descriptor **plano** en el nivel superior (variant/boards/format/sb/bb/special_hands). Variantes en mayúsculas: `PLO5`, `PLO6`, `PLO5_DB`, `PLO6_DB`, `HOLDEM`.
- `decision.amount` = fichas a **añadir**. Acciones en mayúsculas.
- El consejo llega en la respuesta del evento que deja al héroe por actuar (en la práctica, la respuesta de `hero_cards`, seq 5). Un solo `snapshot` no devuelve consejo.
- El `hand_kind` (`normal`/`bomba`/`pozo_fold`) nunca se asume `normal`: se deriva de `special_hands` de la mesa.
- Detalle completo: `informes-originales/brain_repo_docs/enchufe.md` y `docs/07-alimentador.md`.

## Dónde está

| Pieza | Ruta / lugar |
|---|---|
| Cerebro (código) | Repo https://github.com/OguhOrtsac/Cerebro_Omaha (`feed_server.py` en la raíz, módulos en `app_local/`, motor en `src/plo6_engine/`, docs en `docs/`); clon local `~/workspace/brain_repo` |
| Cerebro (servidor) | Vultr `cerebro-omaha`, IP `45.32.207.189`, Dallas, Ubuntu 24.04, 1 vCPU / 1 GB / 25 GB; servicio systemd `cerebro`; archivos en `/opt/cerebro/` (incl. `feed_keys.json`, ruta fijada por la variable `PLO6_FEED_KEYS` de la unidad) |
| Sensor (APK) | `~/workspace/apk_lab/mod/PokerX_v1.0.0032_mod.apk` (Chessai 2.0.2); original en `~/workspace/apk_lab/apk_raw/` |
| Alimentador | `~/workspace/apk_lab/feeder/` |
| Mocks | `~/workspace/apk_lab/mock/` |
| Panel | https://45.32.207.189:8765/panel (aviso de certificado autofirmado la primera vez) |
| Salud del servidor | `GET https://45.32.207.189:8765/salud` → `{"ok": true, "servidor": "feed"}` |

## Estado

| Pieza | Estado |
|---|---|
| Cerebro + panel + HTTPS | En vivo, servicio activo, `/salud` ok. Head de `main`: `e0fb3dbf` (PR #3, corrección de la migración de huella). |
| Puente CC | Desplegado; handshake en vivo en el servidor: OK. Falta verlo actuar con la APK en el emulador. |
| Mesas dinámicas | Desplegadas (v2.13). Mesas 2 y 3 quedan para pruebas; el resto se crea al primer avistamiento. |
| Feeder | 91/91 pruebas en loopback. Falta tráfico real. |
| APK Chessai 2.0.2 | Construida y verificada en estático. Falta la Prueba 2 en vivo. |
| Unión multialimentador | v1 construida; regla de crecimiento de mesas (v2.13) incluida. |

## Qué falta

- Verificación en vivo de la cadena completa (Prueba 2): sensor → feeder → cerebro → puente CC → ejecución en el juego.
- Los puntos abiertos de `docs/10-pendientes-e-ideas.md` (codec de cartas PPP, `hand_id`, valor de chips de un CALL, `roomid == tid`, `seatNum` como asientos físicos, framing de 17770, proxy 4000 o 3999).
