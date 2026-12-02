# 05 — Puente CC: del consejo del cerebro a la mesa

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

El puente CC es el canal por el que el consejo del cerebro llega a la APK como una **orden de jugada** que se ejecuta en el juego. La APK ya trae de fábrica el cliente CC; lo que faltaba era el servidor CC del lado del cerebro. Ahora el cerebro **es** el servidor CC (TCP, puerto 19001, mismo proceso que el feed).

Decisión de Hugo (2026-12-01 11:48 CST): el canal de entrega del consejo es el CC nativo de la APK. Las opciones 17770/listener/proxy quedaron canceladas.

## Cómo funciona

### La cadena completa

```
Mesa (PPP) -> APK (módulo) -> alimentador -> POST /api/feed/event
  -> cerebro calcula el consejo (en hero_cards, seq 5)
  -> la respuesta del POST lleva el consejo (como siempre)
  -> Y ADEMÁS el cerebro manda SCAction por TCP a la APK
  -> APK: overlay "CALL 20" -> retardo 800 ms -> ejecuta en el juego
```

El consejo sigue viajando en la respuesta del POST (el alimentador lo ve y lo registra); el envío CC es adicional y **nunca rompe el feed**: si el CC falla o la APK no está conectada, la respuesta del POST sale igual y solo queda el aviso en el registro del servidor.

### Protocolo CC (verificado en estático contra el DEX)

- TCP en claro, puerto **19001** (variable `CC_PORT`). Un paquete = cabecera de **22 bytes big-endian** (`int64 size`, `int8 type`, `int32 timestamp` en segundos, `int64 nsequence`, `int8 zlib`) + datos. Con `zlib = 0` (codec directo) los datos son el protobuf en claro. Codecs: 0 directo, 1 AES, 2 gzip (en realidad deflate/zlib), 3 gzip+AES. Este servidor solo habla `zlib = 0`; la APK lleva `cc_transfer_method="0"`.
- Conversación: `CSLogin` (tipo 0, `deviceId`/`password` de la `config`) → `SCLogin` (tipo 1, `loginSuccess=true`, `workMode=2` SEMIAUTOMATIC, `wle=false`). Con `loginSuccess=false` la APK desconecta y reintenta en bucle.
- `CSPing` (tipo 7, vacío) cada 3 s desde la APK → `SCFuelBalance` (tipo 5, `coinsQty=1.000.000`). Con saldo alto no aparece la etiqueta `LB` en el overlay. El tipo 5 también mide el ping (`pingTime`).
- `SCAction` (tipo 4): `type` (enum ACTION: BET=1, CHECK=2, FOLD=3, RAISE=4, CALL=5, OFCPUT=6, …), `subtype` (0 normal, 1 all-in), `delay` (ms, 800 por defecto: el overlay se ve antes de ejecutar), `amount` (float32, fichas a **añadir**, tal cual las da el cerebro), `message` (p. ej. `CALL 20`, lo que muestra el overlay), `arguments` (JSON, vacío en jugadas normales), `deviceId`. **No hay ACK.** Una sola orden por turno: si llega otra antes de ejecutar, la APK descarta la anterior (solo sobrevive la última programada).
- Tipos del canal (TypeEnum): 0 CSLogin, 1 SCLogin, 2 SCScreenshot, 3 CSScreenshot, 4 SCAction, 5 SCFuelBalance, 6 CSPacket, 7 CSPing, 10 CSComment, 11 SCSettings, 12 SCTESStart, 13 SCTESStop, 14 CSSettings; tipo 100 = redirect (JSON `{"server":"host:port"}`).

### Quién recibe la orden

El puente es letra → usuario del panel → `deviceId` CC:

1. El evento que produce el consejo llega con su `source_screen` (la letra) y su token del panel.
2. El panel resuelve la letra a su usuario (`assignment_for_letter`).
3. La APK se identifica en su `CSLogin` con ese mismo usuario como `deviceId` (la APK modificada escribe tras su login `config = "45.32.207.189:19001:<usuario>:cc"`).
4. El cerebro manda el `SCAction` a la conexión CC de ese `deviceId`.

Con varias pantallas en la unión, el consejo es el del asiento "yo" de la mesa: solo se envía si la pantalla que publicó el evento es la dueña de ese asiento. Sin consejo disponible, sin letra, sin usuario o sin conexión CC, no se manda nada. `GET /api/feed/advice` **no** reenvía la orden: el envío ocurre una sola vez, en el POST del evento que produce el consejo.

La contraseña del `CSLogin` se acepta siempre y solo se registra: por eso la APK escribe la cadena fija `"cc"` y NO la clave del panel (el canal CC va en claro por diseño de la APK; el `deviceId` —usuario del panel— sí viaja en claro).

### Arranque y variables

El puente arranca solo con el servidor (`feed_server.py`, `main()`), en el mismo host que el feed. Variables:

| Variable | Defecto | Qué hace |
|---|---|---|
| `CC_ENABLED` | `1` | `!= 1` apaga el puente (el feed sigue). |
| `CC_PORT` | `19001` | Puerto TCP del servidor CC. |
| `CC_ACTION_DELAY_MS` | `800` | Retardo del SCAction (ms). |
| `CC_FUEL_COINS` | `1000000` | Saldo que se responde al ping. |

Cada envío deja una línea en el registro: `CC: consejo CALL 20.0 mesa 2 letra A usuario jugador1 -> enviado` (o `SIN CONEXIÓN CC`).

### Lado de la APK (resumen)

- La APK modificada hace login contra `POST /panel/api/login` por HTTPS con la huella fijada, y escribe: `config = "45.32.207.189:19001:<usuario>:cc"`, `selected_room=2` (PPP), `use_cc=true`, `cc_transfer_method="0"`, `actions_enabled=true`, `daemon=0`.
- `MyService` conecta el CC al arrancar si la `config` es válida (4 partes por `:`, puerto > 0). Sin `config` válida, la extracción local sigue funcionando pero no llegan órdenes.
- El interruptor `actions_enabled` de la APK sigue mandando: si está apagado, la APK muestra "Bot moves disabled" y no ejecuta.

## Dónde está

- Código: repo Cerebro_Omaha, `app_local/cc_server.py` (clase `CCBridge`, solo stdlib: protobuf a mano + framing de 22 bytes), enganchado en `feed_server.py` (`_start_cc`, `_cc_send_advice`).
- Doc: `informes-originales/brain_repo_docs/puente_cc.md`.
- Pruebas: `tests/test_cc_server.py` (9) + `tests/test_cc_wiring.py` (4) — **13/13 pasan**.
- Detalle del protocolo en estático: `informes-originales/report_pokerx_estudio_chessai.md` (§5) y `report_pokerx_salidas_servidor_gas.md`.

## Estado

- **Construido, fusionado (PR #1) y desplegado el 2026-12-01.** Handshake en vivo desde el servidor: OK (`SCLogin loginSuccess=1 workMode=2`, `Fuel coinsQty=1.000.000`).
- El intento de handshake desde la VM del laboratorio no fue concluyente (el proxy de salida del sandbox altera el TCP crudo) — no es evidencia de que el puente esté caído; la prueba real es desde el servidor.
- Nota: la línea "Puente CC activo" **no** aparece en el journal de systemd (la salida del programa no llega al journal en ese servidor); la prueba real es el puerto escuchando + el handshake, no el log.

## Qué falta

- Ver en vivo que el `SCAction` se ejecuta en el juego (Prueba 2, mano completa).
- Verificar en vivo el valor de fichas de un CALL en PPP (los informes difieren en si el CALL lleva el monto o 0; el puente manda el `amount` del cerebro tal cual).
