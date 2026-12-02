# Inventario de modificación — PokerX v1.0.0030 → prototipo híbrido

- **Fecha:** 2026-11-30.
- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`.
- **Laboratorio:** `~/workspace/apk_lab/` — solo lectura estática local. **Este pase es SOLO inventario y plan: no se modificó el APK, no se recompiló, no se re-firmó, no se instaló ni ejecutó el APK, sus DLLs, `.so` ni `.js`; no se tocó ningún servidor externo ni cuenta real.**
- **Decisión de Hugo (2026-11-30):** ruta híbrida — modificar PokerX ahora para un prototipo rápido apuntado a su servidor y su cerebro nuevos, y construir Chessai limpio desde cero en paralelo. Hugo dice que modificar está permitido y que tiene la PK y los archivos. **La modificación real necesita su go-ahead explícito después de ver este plan y de aportar sus datos.**
- **Alcance:** SOLO PP Poker (PPPoker) para el prototipo. Quedan fuera, como siempre, `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí. GG/IDN/QQ se citan solo donde comparten un punto con PPP.
- **Método:** cruce de los informes ya verificados (no se re-hizo el análisis completo): informe profundo, addendum, decisión, brain-feed, broad-sweep, contrato, clics + addendums 1–3, puente DEX ↔ DLL, PPP-focus, desofuscación Paranoid (4.003 valores en `output/analysis/deobfuscator/decoded.json`) y checklist del emulador. Veredictos: **verificado** / **no localizado** / **a confirmar**. Lo que no está verificado se marca como tal; nada inventado.

## Resumen ejecutivo

El prototipo híbrido **no necesita cambiar el APK en muchos sitios**: los dos interruptores principales no son cadenas hardcodeadas en el DEX, sino **datos que llegan en tiempo de ejecución**:

1. **El canal CC** (`CCServerController`): host/puerto del servidor de control vienen de la preferencia `config` (`host:port:deviceId:password`), validada por `Utils.parseAndValidateSettings`. **No hay host hardcodeado.** Cambiar el cerebro/servidor CC es, en principio, cambiar esa preferencia — no recompilar el DEX.
2. **El servidor real del juego PPP**: lo decide el cliente local del juego por WS 16633 (JSON con `gserver_ip`/`gserver_port` o `standby_server`). **No hay host de producción hardcodeado en el APK.** Para apuntar al juego propio de Hugo, el cambio está en lo que el cliente local envía por 16633 (o en las preferencias cacheadas `PREF_LAST_IP`/`PREF_LAST_PORT`), no en una constante del DEX.

Lo que **sí** exigiría modificar el DEX/DLL son: los puertos locales si se quiere moverlos (16633/4000/18999/17770), el framing del canal 17770 si el lector en vivo no lo acepta, los mapeos de ejecución de PPP (`PPPBroadcastReceiver`), las URLs de daemon/pago/IP-check (ofuscadas con Paranoid), y cualquier cambio en las DLLs .NET (SmartFox IDN), que es lo más difícil porque `ilspycmd` solo decompila, no recompila.

**Conclusión honesta:** el prototipo rápido es viable y el cambio más grande es de **configuración y de protocolo del lado del cerebro** (hablar CC/`SCAction` o usar la vía PPP ya existente), no de reescribir el APK. Lo que no se puede cerrar por estático — framing real de 17770, puerto real del proxy (4000 o 3999), codec de cartas PPP, `hand_id`, montos y `SeatStatus.status` — solo se confirma en el emulador (ver checklist).

### Tabla resumen de puntos

| # | Punto | Dónde vive | Valor actual | Cambiar | Dificultad |
|---|---|---|---|---|---|
| 1 | Servidor CC / cerebro (el interruptor principal) | Pref `config`, `CCServerController` | Sin host hardcodeado; `host:port:deviceId:password` en prefs | Preferencia, sin recompilar | Fácil |
| 2 | `WSPppServer` host/puerto | `PPPMain.<init>`, Paranoid long | `127.0.0.1:16633` | Smali/`const-wide` | Medio (no tocar salvo que se mueva el WS) |
| 3 | Proxy MITM `startProxy` / puerto | `PPPMain.startProxy`, `PPPMITMProxy` | Local 4000; `startProxy` devuelve 3999 (discrepancia) | Smali + confirmar en vivo | Medio |
| 4 | `PPPGameConnector` | `PPPMain.<init>` | 18999, solo log base64 | `const/16` | Fácil (no alimenta el feed) |
| 5 | `sendTraffic` → 17770 | `Session`, `AppLoader.<clinit>`, `MyService` | `127.0.0.1:17770`, `PkgLocal` | Smali / lado receptor | Medio (framing a confirmar) |
| 6 | Canal CC / `SCAction` / `DelayedActions` | `CCBroadcastReceiver`, `Messages.SCAction` | Órdenes ya decididas; delay del mensaje | Hablar el protocolo desde el cerebro | Medio |
| 7 | Ejecución PPP (`PPPBroadcastReceiver`) | `PPPBroadcastReceiver.onActionReceived` | `ActionREQ` etc. (24 `pb.*` desofuscados) | Smali del mapeo | Medio |
| 8 | SmartFox IDN (DLLs .NET) | `SmartfoxConnector`, `SmartFoxServerInfo` | Defaults `127.0.0.1:9339`/`BasicExample`; host real por JSON `ssrv`/`sport`/`sfzone` | Recompilar DLL / IL | Difícil |
| 9 | `DaemonServerUrl` / control / pago | Enum `DaemonServerUrl`, `MyService.startDaemon` | 4 URLs Paranoid | Nuevos `long` Paranoid o pref `daemon` | Medio–difícil |
| 10 | `getIpCheckUrl` / GPS | `PPPMain.getIpCheckUrl` | `http://wwb.pppoker.club/poker/api/getip.php?need_gps=1` | Paranoid long o prefs GPS | Fácil–medio |
| 11 | Overlay / `showMessageAct` | `service.Overlay`, `Session` | HUD flotante, `SYSTEM_ALERT_WINDOW` | Strings / modos | Fácil–medio |
| 12 | Arranque `AppLoader` / `MyService` | `AppLoader`, `MyService.onCreate` | `NetServerLocal` 17770, `shell.su()`, daemon, CC | Smali / manifiesto | Medio–difícil |
| 13 | Puente 8852 (GG, fuera de PPP) | `GGMonoConnector`, 4 × `AnyHelper` | `127.0.0.1:8852`, Lua / `CodeLib:` / eco | Constante + 4 DLLs | Medio (no tocar en PPP) |
| 14 | `ScriptsManager` / staging `CodeLib.dll.file` | `Assembly-CSharpIDN.dll` | `persistentDataPath/resources/files/` | Re-estaging (quién copia: fuera de alcance) | Difícil / a confirmar |
| 15 | Manifiesto / paquete / firma | `AndroidManifest.xml`, `META-INF` | `com.example.hhpoker`, `xposedmodule=true` | Re-firma obligatoria tras cualquier cambio | Medio (firma nueva) |

---

## 1. Servidor CC / cerebro — el interruptor principal

**Qué es y para qué sirve.** El canal CC es el que trae las órdenes de jugada ya decididas (`SCAction`) desde el servidor de control. Es el camino por el que el cerebro nuevo de Hugo mandaría sus decisiones al APK. Es el punto más importante del prototipo: si el cerebro habla este protocolo, el APK ejecuta sin tocar su lógica de juego.

**Dónde vive exactamente.**
- `com.example.hhpokerx.cc.CCServerController` (`output/analysis/decision/jadx/CCServerController.java`, 288 líneas; informe de decisión §3.1).
- Constructor: `new CCClient().setHostAndPort(config[0], Integer.parseInt(config[1])).addListener(this).connect()`.
- `MyService.onCreate()` crea el controlador solo si hay configuración CC válida: `new CCServerController(configArray, context, Rooms.getRoomById(currentRoomNum))` (informe de decisión §2.6).
- `CCPackage`: `byte type`, `byte zlib`, `int timestamp`, `long nsequence`, `long size`, `byte[] data`; serialización por `SerializationUtils`; `parseData()` con `parserMap` (`CSLogin`, `SCLogin`, `SCAction` type 4, `SCFuelBalance` type 5, `SCPacket`/`CSPacket`, `SCPing`/`CSPing`, `SCSettings`/`CSSettings`).
- `sendLogin()`: `CSLogin{deviceId=config[2], password=config[3], serial=Utils.getAndroidID, os="Android", bundleIdentifier=room.getBundle(), tweakVersion=BuildConfig.VERSION_NAME, lang, version=versión del paquete del juego, device="<BASE_OS> <CODENAME> <SDK_INT> <fileId>"}`; `fileId = Utils.MD5(MD5 del APK)`.
- `sendPing()`: `CSPing` cada 3 s desde `onConnected()`.
- `handleRedirectMessage(CCPackage)`: lee JSON `{"server":"host:port"}` y hace `client.disconnect().setHostAndPort(host, port).connect()` — **el servidor puede redirigir al cliente a otro host:puerto**.

**Valor actual verificado.** **No hay host hardcodeado en la clase.** Host/puerto vienen de la configuración guardada en preferencias (`config` = `host:port:deviceId:password`, validada por `Utils.parseAndValidateSettings`). Fuente: informe de decisión §3.1.

**Qué habría que cambiar y cómo.** En principio **nada en el DEX**: poner en las preferencias la dirección del servidor nuevo de Hugo (`host:port:deviceId:password` con el formato que valida `Utils.parseAndValidateSettings`). El cambio real es **del lado del servidor**: el cerebro/servidor nuevo de Hugo debe hablar el protocolo CC (`CCPackage` + `SCLogin`/`SCAction`/`SCPing`/`SCSettings`, con `zlib = MyService.communicationMethod` y `nsequence` incremental). El feeder limpio ya construido (`feeder/`, `mock/`) no habla CC hoy: haría falta un emisor CC (o reutilizar la vía PPP del punto 7) — eso es trabajo nuevo, no modificación del APK.
- Alternativa sin tocar el APK: el servidor nuevo puede usar `handleRedirectMessage` (`{"server":"host:port"}`) para mover el cliente entre servidores.

**Qué no se puede cambiar por estático.** El formato exacto que `Utils.parseAndValidateSettings` acepta (qué valida de `host:port:deviceId:password`) y el valor por defecto de la preferencia `config` no se extrajeron en los informes; **a confirmar** releyendo `Utils.parseAndValidateSettings` y las preferencias por defecto antes de escribir la preferencia. Tampoco está verificado por estático el handshake completo `CSLogin`/`SCLogin` contra un servidor real (solo su construcción).

**Riesgo si se cambia mal.** Si la preferencia es inválida, `MyService` no crea el `CCServerController` y no hay canal de órdenes (el APK sigue extrayendo, pero el cerebro no manda nada). Si el servidor nuevo no responde `SCLogin` o no hace ping cada 3 s, `onDisconnected()` cancela el ping y apaga el overlay (`Session.switchOverlay(false, "")`). Si cambia el MD5 del APK (`fileId`), el `CSLogin` cambia de identidad — hay que verificar si el servidor nuevo lo valida.

**Dificultad: fácil** para el cambio en el APK (preferencia, sin recompilar); **media** para el servidor nuevo (implementar el protocolo CC).

---

## 2. `WSPppServer` — host y puerto 16633

**Qué es y para qué sirve.** Servidor WebSocket local al que el cliente local del juego PPP se conecta y por el que le dice al módulo a qué servidor real del juego conectarse (JSON con `gserver_ip`/`gserver_port` o `standby_server`) y en qué escena está (`[PPP_SCENE]::…`). Es la puerta de entrada del proxy MITM.

**Dónde vive exactamente.**
- `PPPMain.<init>` (`output/analysis/decision/jadx/PPPMain.java`, línea 70): `new WSPppServer(new InetSocketAddress(getString(-1587490406888532770L), 16633), lo, pkgsLo, this)`; `setReuseAddr(true)`; `wss.start()`.
- `WSPppServer.onMessage` (PPP-focus §3.4): `[PPP_SCENE]::` actualiza `PPPMain.mLocation` (`Lobby`/`Club`/`Table`); JSON: si no hay proxy y hay caché válida (`PREF_LAST_IP`/`PREF_LAST_PORT`/`PREF_IS_VALID_SERVER`, y no es `127.0.0.1`/`localhost`), arranca el proxy desde caché; si trae `gserver_ip`/`gserver_port` no local, lo usa; si es local o falta, toma el primer `standby_server` no local; si el servidor es el mismo que el cacheado y el proxy ya arrancó, no reinicia.
- `WSPppServer.onOpen`: guarda `clientConn` y envía el GPS: `{"type":"gps","lat":<spoof_gps_lat>,"lon":<spoof_gps_lon>}`.

**Valor actual verificado.** Host `127.0.0.1` (Paranoid long `-1587490406888532770`, resuelto en `output/analysis/deobfuscator/decoded.json`; informe de desofuscación §4.1) y puerto `16633` (`const/16 v1, 16633`, informe addendum §2.4). Todos los `WS*Server` resuelven a `127.0.0.1`.

**Qué habría que cambiar y cómo.** Para el prototipo PPP, **en principio nada**: el host loopback es correcto, porque quien se conecta es el cliente local del juego en el mismo emulador. Si se quisiera mover el puerto: cambiar el `const/16 16633` en smali (baksmali → editar → smali) **y** cambiar el puerto al que el cliente local del juego se conecta (ese cliente está fuera del APK; si no se cambia también, el juego no encuentra el WS y el proxy no arranca). Si se quisiera cambiar el host (p. ej. escuchar en la IP del emulador para un cliente externo): cambiar el `const-wide` Paranoid por otro `long` que descifre al host nuevo — eso exige **re-ofuscar** con el algoritmo Paranoid (el script `tools/deobfuscate_paranoid.py` solo descifra; no hay codificador verificado — **a confirmar** si se puede invertir el algoritmo).

**Qué no se puede cambiar por estático.** El servidor real del juego **no** está aquí: llega por el JSON de 16633. No hay nada que cambiar en el DEX para apuntar a otro servidor de juego; el cambio es lo que el cliente local envía (o la caché `PREF_LAST_IP`/`PREF_LAST_PORT`).

**Riesgo si se cambia mal.** Cambiar el puerto sin cambiar el cliente local deja el proxy sin arrancar y sin tráfico (síntoma: lector en 17770 con `lines_read = 0`; ver checklist §5). Cambiar el host a algo no-loopback expone el WS a la red del emulador.

**Dificultad: media** (smali simple para el puerto; re-ofuscar el host, difícil y a confirmar). **Recomendación: no tocarlo en el prototipo.**

---

## 3. Proxy MITM `PPPMITMProxy` / `startProxy` — puerto 4000 vs 3999

**Qué es y para qué sirve.** El proxy que se sienta entre el juego PPP y su servidor real, registra cada paquete protobuf como JSON (`PPPPackage.toLogString()`) y lo reenvía por `Session.sendTraffic` al proceso PokerX. Es la fuente de extracción del cerebro.

**Dónde vive exactamente.**
- `PPPMain.startProxy(String ip, String port)` (PPP-focus §3.1; decisión §2.4): crea `new PPPMITMProxy(4000, ip, port, RoomType.PPPoker, ...)` o `repoint(ip, port)` si ya existe; guarda el último servidor en prefs.
- `PPPMain.serverCount = 4000` (campo estático); `startProxy` devuelve `serverCount - 1` = **3999**.
- `PPPMITMProxy(int localPort, String remoteHost, int remotePort, RoomType, Logger)` (PPP-focus §3.2; decompilados en `output/analysis/ppp/MITM/`): `PPPMITMServer` (Netty `ServerBootstrap`, `NioServerSocketChannel`, pipeline `PPPPackageEncoder` + `PPPPackageDecoder`) escucha en el puerto local; `PPPMITMClient` (Netty `Bootstrap`, `CONNECT_TIMEOUT_MILLIS=5000`, `IdleStateHandler(20, 0, 0)`, reintento cada 5 s mientras haya clientes, buffer de hasta 1000 paquetes).
- `PPPMITMProxy.sendPkgToServer` / `sendPkgToClient`: pasan por los interceptores (`PPPMain.onClientRequest` / `onServerResponse`); si un interceptor devuelve `null`, el paquete se descarta (así se consume `ShowCaptchaRSP` y `RunItMultiTimesPush`/`Waiting`).
- Formato de cable verificado (`PPPPackage.updateRaw`/`parseRaw`): `[int32 pkg_len][int16 proto_name_len][proto_name][int32 table_id][proto_body]`.

**Valor actual verificado.** Puerto local del servidor MITM: **4000** (PPP-focus §3.2). Valor devuelto por `startProxy`: **3999** (`serverCount - 1`). **Discrepancia sin resolver** (checklist §3): ¿escucha realmente en 4000 o en 3999? **A confirmar en vivo.**

**Qué habría que cambiar y cómo.** Para apuntar al servidor propio de Hugo: **nada en el DEX en principio** — el destino remoto (`ip`, `port`) llega como argumento de `startProxy` desde el JSON de 16633 o desde la caché. Si el juego propio de Hugo usa otro esquema, el cambio sería en el llamador de `startProxy` (el JSON que envía el cliente local) o en las prefs cacheadas. Si se quisiera mover el puerto local del proxy: cambiar el literal `4000` en `startProxy` (smali) **y** el puerto al que el juego se conecta al proxy (fuera del APK). La discrepancia 4000/3999 hay que resolverla en vivo antes de cambiar nada (si el juego se conecta a 3999 y el servidor escucha en 4000, no hay tráfico).

**Qué no se puede cambiar por estático.** El host/puerto reales del servidor del juego (llegan en vivo); el puerto efectivo de escucha (4000 o 3999).

**Riesgo si se cambia mal.** Mover el puerto local sin mover el juego deja el proxy sin clientes y, por diseño, el proxy **solo conecta al servidor real cuando el juego está conectado al proxy local** (`channelActive` arranca el cliente MITM). Sin juego conectado, no hay tráfico y no hay feed. Cambiar el destino remoto a un servidor que no hable el protocolo `shell/ppp` rompe el parseo (`PPPPackage.getClassByPkg` / `parseFrom`).

**Dificultad: media** (el cambio en sí es un literal; lo difícil es confirmar en vivo cuál puerto escucha y que el juego lo use).

---

## 4. `PPPGameConnector` — puerto 18999

**Qué es y para qué sirve.** Servidor Netty local al que el cliente del juego PPP se conecta y por el que envía mensajes base64. **Solo los registra** (`Utils.base64_decodeS(str)`); no los reenvía a `sendTraffic`. No alimenta el feed del cerebro.

**Dónde vive exactamente.** `PPPMain.<init>`: `new PPPGameConnector(18999, mApp, lo, pkgsLo)` (PPP-focus §3.1; puente §1.2). Mismo patrón `NettyServer` que GG 8852, pero su `onServerMessageReceived` no reenvía a `Session.sendTraffic` (puente §1.2).

**Valor actual verificado.** Puerto `18999` (`const/16 18999` en `PPPMain.<init>`; addendum §2.4). Los otros dos conectores 18999 (`PokerManGameConnector`, `XPokerGameConnector`) no son PPP.

**Qué habría que cambiar y cómo.** Cambiar el `const/16 18999` en smali si el cliente del juego propio usa otro puerto. **Para el prototipo PPP no hace falta cambiarlo**: no alimenta el feed; solo es log local del módulo.

**Qué no se puede cambiar por estático.** Nada relevante: su contenido no va al cerebro.

**Riesgo si se cambia mal.** Bajo: solo se pierde el log local del conector. Si se cambia sin cambiar el cliente del juego, el conector queda sin clientes (silencioso).

**Dificultad: fácil.**

---

## 5. `Session.sendTraffic` → canal 17770 (el feed hacia el cerebro)

**Qué es y para qué sirve.** El canal por el que todo el tráfico de mesa (`toLogString` JSON) sale del proceso del juego hacia el proceso PokerX, y de ahí al cerebro. Es el cable del extractor: el lector en vivo (`feeder/ppp_live.py`) ya lo consume en loopback.

**Dónde vive exactamente.**
- `com.example.hhpokerx.callback.Session.sendTraffic(String)` (decisión §3.2; clics `Session.java`): construye `PkgLocal{tag:"traffic", msg:str}` y, si `AppLoader.ip` no está vacío, añade `,"ip":"..."` al JSON; lo envía por `AppLoader.conn.sendMessage(PkgLocal.serialize(...))`.
- `AppLoader.<clinit>` (puente §1.2): `new NetClientLocal(Deobfuscator.getString(...), NetCommon.defaultPort)` — host ofuscado, puerto 17770.
- `NetCommon.defaultPort` = **17770** (`public static int`, valor inicial en el DEX; addendum §2.4).
- `MyService.onCreate()` (decisión §2.6): `new NetServerLocal(NetCommon.defaultPort)` → `localServer.start()` (log: `"Netty local server started at port 17770"`).
- `MyService.onServerMessageReceivedFromClient`: deserializa `PkgLocal` por `tag`: `broadcast` → `EventBus.post(JSONObject)`; `traffic` → `onTrafficReceived(msg)`; `init_room` → `Overlay.inited = true`; `input` → `Input.tap(x, y)` o `Input.swipe(...)`.
- Otros `tag` por el mismo canal: `traffic`, `cc`, `broadcast`, `input`, `init_room` (decisión §3.2).

**Valor actual verificado.** Host `127.0.0.1` (Paranoid long `-1587271578304801570` en `AppLoader.<clinit>`, resuelto; desofuscación §4.1), puerto **17770**. Framing: `NetClientLocal` usa `BytesEncoder`/`BytesDecoder` (bytes crudos, sin `LengthFieldBasedFrameDecoder`); `PkgLocal.serialize` **no está decompilado** — el framing exacto de 17770 **no está verificado estáticamente** (checklist §3.1). El lector en vivo lleva dos modos (`line` por defecto, `length-prefix` alternativo) y el checklist dice probar primero `line`.

**Qué habría que cambiar y cómo.** Para el prototipo, **en principio nada en el APK**: el lector en vivo (`feeder/ppp_live.py`) se conecta a `127.0.0.1:17770` y traduce en vivo; el receptor es el cerebro de Hugo (`--receiver http://<IP-cerebro>:8765 --allow-remote-receiver`). Solo si se quisiera que el tráfico saliera directo del APK al servidor de Hugo sin pasar por el lector local, habría que cambiar el host/puerto de `NetClientLocal` (smali + re-ofuscar el `const-wide` Paranoid — **a confirmar**, ver punto 2) o el puerto `NetCommon.defaultPort` (smali, un entero). Si el framing real resulta no ser `line` ni `length-prefix`, el cambio es en el lector, no en el APK (guardar captura cruda con `--log` y analizarla en el laboratorio).

**Qué no se puede cambiar por estático.** El framing real de 17770; si `PkgLocal.serialize` añade algún envoltorio binario.

**Riesgo si se cambia mal.** Cambiar el puerto sin cambiar ambos extremos (`NetClientLocal` y `NetServerLocal`) rompe el canal entero: no llega ni `traffic` ni `cc` ni `input` (el APK queda mudo hacia el proceso PokerX). Cambiar el host a no-loopback expone el canal a la red.

**Dificultad: media** (el puerto es un entero en smali; el host exige re-ofuscar; el framing solo se confirma en vivo).

---

## 6. Canal CC / `SCAction` / `DelayedActions` — cómo ejecuta el cerebro

**Qué es y para qué sirve.** La cadena que convierte una orden ya decidida del cerebro en una acción en el juego. No evalúa la mesa: ejecuta lo que le llega.

**Dónde vive exactamente.**
- `Messages.SCAction` (protobuf, `com.example.hhpokerx.cc.Messages$SCAction`; decisión §2.5): `getType()` (`ACTION`), `getSubtype()` (int), `getAmount()` (float), `getArguments()` (String JSON), `getDelay()` (int), `getDeviceId()`, `getLifetime()` (int), `getMessage()` (String). Enum `ACTION`: `BET(1) CHECK(2) FOLD(3) RAISE(4) CALL(5) … PREFOLD(29) CAPTCHA(30) RUN_TWICE(31)`.
- `CCBroadcastReceiver` (base, `decision/jadx/CCBroadcastReceiver.java`, 295 líneas; decisión §2.5; clics §1): `playActTypes = [CALL, FOLD, BET, RAISE, OFCPUT, CHECK, OFCPUT]` (con `OFCPUT` duplicado), `isSemiAutomatic = true`, `isActEnabled` (preferencia `actions_enabled`, por defecto `true`), `overlay`.
- Flujo verificado (clics §1): si `type == 4` (`SCAction`) y es acción de juego → `showMessageAct(...)` (overlay **antes** de ejecutar); si `!isActsEnabled()` → log `"Bot moves disabled …"` y **no ejecuta**; si no → `delayedActions.addAction(new DelayedActions.ActionItem(delay, runnable, isPlayAction))`, con `delay = sCAction.getDelay()` en milisegundos.
- `DelayedActions` (`xp.DelayedActions`; clics §1): `DelayQueue` con hilo trabajador; `addAction` ejecuta de inmediato si el retardo ya venció y, si es acción de juego, ejecuta antes `clearPlayActions()`: **solo sobrevive la última acción de juego programada**.
- Cadena completa (decisión §3.1): servidor CC → `CCClient` → `CCServerController.onMessageReceived` → `EventBus.post(pkg)` → `MyService.onMessageEvent(CCPackage)` → `Session.sendCCMessage(pkg)` → `MyService.localServer.sendMessage(PkgLocal{tag:"cc"})` → `CCBroadcastReceiver.onClientMessageReceived` → intent `pokerx_cc_msg_received` → `onMessage` → `DelayedActions(delay)` → `onActionReceived(...)` → ejecución por plataforma.

**Valor actual verificado.** Todo lo anterior está verificado en los decompilados citados. El `amount` es `float` y **no tiene una unidad única**: cada receptor lo convierte según su plataforma (clics §4: p. ej. SwC ×100, varios `amount/100`).

**Qué habría que cambiar y cómo.** Para el prototipo, **el cambio es del lado del cerebro, no del APK**: el cerebro debe emitir `SCAction` con `type`/`amount`/`delay`/`subtype`/`arguments`/`message` correctos para PPP (vía el receptor PPP, punto 7). En el APK solo haría falta tocar algo si se quiere cambiar el comportamiento genérico: p. ej. el valor por defecto de `actions_enabled`, el `delay` mínimo, o `isSemiAutomatic`. Eso es smali en `CCBroadcastReceiver` (un booleano / una preferencia). **No tocar `DelayedActions`**: su semántica (solo sobrevive la última acción) es la que evita acciones duplicadas.

**Qué no se puede cambiar por estático.** Los cuerpos de los demás `*BroadcastReceiver.onActionReceived` distintos de `a888` no se habían decompilado en el informe de decisión (luego se decompilaron los 36 restantes en el informe de clics — ver punto 7 para PPP). Quién calcula el `SCAction` (qué servidor/regla decide BET/FOLD/RAISE) **no es confirmable en estático**: llega ya decidido por el canal CC (decisión §4).

**Riesgo si se cambia mal.** Tocar `DelayedActions` o `clearPlayActions` puede hacer que se ejecuten acciones viejas encoladas (doble apuesta) o que se pierdan acciones. Cambiar la unidad de `amount` sin cambiar el receptor PPP rompe los montos (apostar 100× o /100). Desactivar `isActsEnabled` por defecto deja el cerebro sin ejecutar nada (silencioso, con `"Bot moves disabled"` en log).

**Dificultad: media** (el protocolo hay que implementarlo bien en el cerebro; el APK apenas se toca).

---

## 7. Ejecución PPP — `PPPBroadcastReceiver` (de `SCAction` a paquete del juego)

**Qué es y para qué sirve.** El receptor que convierte la orden del cerebro en un paquete protobuf real que se envía al servidor del juego PPP por el proxy MITM. Es el actuador del prototipo PPP.

**Dónde vive exactamente.** `PPPBroadcastReceiver.onActionReceived` (`output/analysis/click/jadx/PPPBroadcastReceiver.java`; PPP-focus §2.4; clics addendum 2): construye y envía por `PPPMain.proxy.sendPkgToServer(new PPPPackage(<nombre ofuscado>, bytes, tableId))`. Los 24 nombres `pb.*` están desofuscados (desofuscación §4.3): `pb.ActionREQ`, `pb.PreActionREQ`, `pb.CaptchaREQ`, `pb.RunItMultiTimesREQ`, etc.

**Valor actual verificado (tabla completa en PPP-focus §2.4).** Resumen de lo que el cerebro puede pedir:

| Acción `SCAction` | Mensaje | Campos que fija |
|---|---|---|
| RAISE / BET | `ActionREQ` (`actionType` 1, `chips` 2) | `ACTION_RAISE` / `ACTION_BET`, `chips=(long) amount`; CALL fija `chips=0` |
| CHECK | `ActionREQ` | `ACTION_CHECK`, `chips=amount` |
| CALL | `ActionREQ` | `ACTION_CALL`, `chips=0` |
| FOLD | `ActionREQ` | `ACTION_FOLD`, `chips=amount` |
| CALLTIME | `CallTimeREQ` (vacío) | Vacío; `tableId` del JSON de argumentos |
| RUN_TWICE 1–3 | `RunItMultiTimesREQ` (`uid`, `times`) | `uid=gameData.uuid`, `times=subtype`; `appendInt32Field(bytes, 3, riskPoolId)` |
| RUN_TWICE 0 | `QuitRisk` (`uid`) | `uid=gameData.uuid`; `appendInt32Field(bytes, 2, riskPoolId)` |
| RUN_TWICE 4–5 | `RunItMultiTimesAcceptREQ` | `toUid=uuid`, `fromUid=amount` (o `riskFromUid` si amount=0), `isAccept=(subtype==4)` |
| PREFOLD | `PreActionREQ` (`type=PREFOLD_TYPE=1`, `chips=0`) | Prefold |
| SITIN | `SitDownREQ` (`chips`, `seatid`, `ip`, `gpsLat`, `gpsLon`) | Sentarse con fichas |
| SITOUT | `LeaveRoomREQ` (vacío) | Levantarse |
| EXIT | `LeaveRoomREQ` (vacío) | Salir |
| BUYIN 0/1/2 | `ExchangeChipsREQ` / `AddonREQ` / `RebuyREQ` | Comprar fichas / add-on / rebuy |
| OPENTABLE | `EnterRoomREQ` (`roomid`, `clubid`, `ip=gameData.ip`, `tid=-1`) | Entrar en mesa |
| SCANTABLES | `ClubRoomREQ` (`clubid`, `amount=1000`, …) | Buscar mesas |
| TAP_PLAYER | `UserTotalDataREQ` | Datos del jugador objetivo |

`appendInt32Field(bytes, fieldNo, value)` añade un campo varint protobuf al final del mensaje serializado (para `riskPoolId`, que no es campo declarado de esos REQ).

**Qué habría que cambiar y cómo.** Para el prototipo, **en principio nada**: el receptor ya sabe convertir `SCAction` → `ActionREQ`. El cambio es del lado del cerebro: emitir `SCAction` con el `type`/`amount`/`subtype` que el receptor espera (ojo: CALL lleva `chips=0` y CHECK/FOLD llevan `chips=amount` — es el comportamiento actual, no un bug). Solo habría que tocar el smali de `onActionReceived` si el cerebro nuevo quiere otra semántica de montos (p. ej. que CALL lleve el importe) o si se quiere añadir una acción nueva. También es aquí donde habría que tocar si se quiere que las órdenes del cerebro **no** pasen por el canal CC sino por otro canal (p. ej. directo por WS 16633 — **a confirmar** si `WSPppServer` acepta órdenes entrantes; en los informes solo se documenta que recibe `[PPP_SCENE]` y el JSON del servidor).

**Qué no se puede cambiar por estático.** Si `sendMultiTimes` se ejecuta de verdad: en el decompilado de `PPPMain.java` no se localizó ningún llamador (solo su definición, línea 251); el camino vivo de run-it-twice es el de consumo + `riskPoolId`/`riskFromUid` para que el receptor CC lo resuelva (PPP-focus §3.3). **No se afirma que `sendMultiTimes` se ejecute.**

**Riesgo si se cambia mal.** Cambiar `chips` en CALL/CHECK/FOLD rompe el importe que llega al servidor del juego (apostar de más o de menos). Cambiar el `tableId` usado en `sendPkgToServer` manda la acción a otra mesa. Tocar `appendInt32Field` (campo 2/3 de `riskPoolId`) rompe el run-it-twice.

**Dificultad: media** (smali en un método, con la tabla de arriba como especificación; lo delicado es la semántica de montos).

---

## 8. SmartFox IDN — DLLs .NET (lo más difícil; fuera del prototipo PPP)

**Qué es y para qué sirve.** La capa .NET del juego IDN (Dewa): `SmartfoxConnector` conecta al servidor SmartFox del juego y envía las acciones (`g_act`, `g_sit`, …). **No es PPP**: PPP no usa DLLs ni SmartFox. Se incluye porque el prototipo híbrido podría quererlo después, y porque es el punto más difícil de modificar.

**Dónde vive exactamente.**
- `SmartFox.SmartfoxConnector : Singleton<SmartfoxConnector>` en `Assembly-CSharpIDN.dll` (`output/analysis/ilspy/decompiled/SmartfoxConnector_IDN.cs`; profundo §1.3). Campos por defecto: `host = "127.0.0.1"`, `port = 9339`, `zone = "BasicExample"`, `TIMEOUT_SECONDS = 15`.
- Métodos: `ChangeServerInterface(type, host, port?, zone?)`, `ChangeServerYield(...)` (guarda `_oldHost`/`_oldPort`/`_oldZone`, `Disconnect()` si difiere, espera conexión con timeout, espera `GetSessionToken()`, luego `Login(userName, token, zone, loginData)`; si falla, `Disconnect()`), `Connect()` (usa `host`/`port`/`zone`), `Login(name, pass[, zone, data])`, `JoinRoom`, `LeaveRoom`, `GetSessionToken`.
- Estado: `IsConnected` / `IsLoggedIn` viven aquí (no en `DWGlobal`: `IsConnectionLost`/`IsLoggedIn`/`RoomID` **no existen** en `Dewa_DWGlobal.cs`, 579 líneas; addendum 2).
- `Dewa.DWApplicationResponse.SmartFoxServerInfo` (profundo §2.3): `SmartFoxInfo.Host = val2.GetString("ssrv")`, `Port = val2.GetUnstableNumberInt32("sport")`, `Zone = val2.GetString("sfzone")`. Parser legacy por texto (`host,port,zone`, puerto por defecto **9339** si el parseo falla). Fallback de torneo: `http://toursoc.devsuperteam.com:8080`.
- `DWListTableResponse.SmartFoxConnectionInfo` (`Host`, `Port`, `Zone`, `Version`): `OnJoinTable` toma `table.ConnectionInfo` y arranca `PreSuperJoinYield(host, port, zoneName, DWGlobal.Instance.UserId, DWGlobal.Instance.SessionId, table.TableId)`.
- `SmartFox2XIDN.dll`: SmartFoxServer 2X v1.7.5 (553 KB, 372 tipos). `Assembly-CSharpIDN.dll`: 3,0 MB, 2.601 tipos.

**Valor actual verificado.** Defaults `127.0.0.1:9339` / `BasicExample`. **Ningún host de producción está hardcodeado**: host/puerto/zona llegan en la respuesta de aplicación en tiempo de ejecución (claves `ssrv`/`sport`/`sfzone`). Los únicos literales de endpoint son el puerto por defecto 9339 y el fallback de torneo.

**Qué habría que cambiar y cómo.** Para apuntar al servidor propio de Hugo hay dos vías, y las dos son difíciles:
1. **Sin tocar la DLL**: que la respuesta de aplicación del servidor nuevo traiga `ssrv`/`sport`/`sfzone` con los valores de Hugo (el parser ya los lee). Es la vía limpia, pero exige que el servidor nuevo hable ese protocolo de aplicación.
2. **Tocando la DLL**: cambiar los defaults (`host`/`port`/`zone` en `SmartfoxConnector`) o el parser de `SmartFoxServerInfo`. Eso exige **recompilar** la DLL: `ilspycmd` 8.2.0.7535 **solo decompila, no recompila**. Las opciones serían dnSpyEx (no instalado, Windows, **a confirmar** si corre aquí), parcheo IL manual (ilasm/ildasm, no instalados, **a confirmar**), o reescribir el ensamblado desde el export de `ilspycmd -p` (6.119 archivos `.cs`; recompilarlos exige el SDK de Unity/Mono y las referencias originales — **no disponible en este VM**). Cambiar solo los defaults sin recompilar (parche binario de las cadenas) es frágil: las cadenas están en el heap de strings del ensamblado y su longitud importa.
- Nota de seguridad (solo estática): `Login(name, pass, zone, data)` registra nombre y contraseña en claro en `Debug.Log` cuando `Debug` está activo; `ChangeServerYield` también registra `host`, `port`, `zone`, `userName` y `token`.

**Qué no se puede cambiar por estático.** El host real de producción (llega en vivo); si el servidor nuevo acepta el login con `token` de sesión.

**Riesgo si se cambia mal.** Una DLL mal recompilada no carga en Unity (el juego no arranca o crashea al construir `SmartfoxConnector`). Cambiar `zone` sin cambiar el servidor rompe el login (`LOGIN_ERROR`). Tocar `ChangeServerYield` puede dejar el conector en `_changingServer` para siempre.

**Dificultad: difícil.** Es el punto más difícil del inventario. **Recomendación: fuera del prototipo PPP** (PPP no usa SmartFox ni DLLs).

---

## 9. `DaemonServerUrl` — control, daemon, pago y actualización

**Qué es y para qué sirve.** El enum que elige a qué servidor de control/daemon habla el módulo (login/logout, ping de daemon, creación de URL de pago, actualización). `MyService.startDaemon(int)` lo arranca al inicio.

**Dónde vive exactamente.**
- `com.example.hhpokerx.daemon.DaemonServerUrl` (enum; `output/analysis/broad/jadx/DaemonServerUrl.java`; desofuscación §4.2): `NONE`, `EUROPE`, `DBG`, `PAYMENT`, todos inicializados con `Deobfuscator.app.Release.getString(long)`.
- Métodos derivados: `getBaseUrl` = URL sin `/main/account/daemon-ping`; `getLoginUrl` = base + `/main/account/login`; `getLogoutUrl` = base + `/main/account/logout`; `getServer` = base sin `https://` y sin `:81`.
- `MyService.startDaemon(int i)`: `DaemonServerUrl.getUrlById(i)` → `new Daemon(this, url).start()`; `isEurope` según la URL. El `int` viene de la preferencia `daemon` (`SharedPreferences.getInt("daemon", …)`; broad-sweep §2.4).
- Clases asociadas (sin decompilar): `daemon.Daemon`, `daemon.LogsSender` (`collectAndSendLogs`), `daemon.Updater`, `auto.InstallationManager`, `auto.FileManager`.
- Logs: `assets/logback_main.xml` define `LOG_DIR = /sdcard/Pictures/logs/{android_id}` (`.all.log`, `.cc.log`, `.daemon.log`, `.error.log`, `.logs.log`, `.game.log`, `.mitm.log`); `LogsSender` los envía.

**Valor actual verificado** (desofuscación §4.2, con `long` exactos):

| Enum | `long` Paranoid | Texto |
|---|---|---|
| NONE | -1587241517828696866 | `none` |
| EUROPE | -1587241569368304418 | `https://admin.adv.sp.aishells.com/main/account/daemon-ping` |
| DBG | -1587241839951244066 | `http://5.135.36.6:8081/main/account/daemon-ping` |
| PAYMENT | -1587242080469412642 | `https://services.adv.sp.aishells.com/api/payment/create-url` |

**Qué habría que cambiar y cómo.** Dos vías:
1. **Sin recompilar**: cambiar la preferencia `daemon` (el `int` que elige el enum). Solo elige entre los 4 valores existentes; no apunta a un servidor nuevo.
2. **Recompilando**: cambiar una de las URLs por la del servidor nuevo de Hugo. Eso exige sustituir el `const-wide` Paranoid por el `long` que descifre a la URL nueva — es decir, **re-ofuscar** con el algoritmo Paranoid. El script `tools/deobfuscate_paranoid.py` solo descifra; no hay codificador verificado. **A confirmar** si el algoritmo es invertible (es determinista a partir de `long` + tabla `chunks`, pero invertirlo exige resolver el PRNG hacia atrás; no se ha intentado). Alternativa más simple: cambiar el `getString(long)` por un `const-string` en claro en smali (quitar la ofuscación solo en ese sitio) — funciona, pero deja la URL en claro en el DEX.
- El `Updater` / `SCUpdateRsp` (protobuf `shell/pokermaster`) es el canal de actualización del módulo: si el servidor nuevo no lo implementa, la actualización no funciona (o hay que desactivarla).

**Qué no se puede cambiar por estático.** Si el `Daemon` valida la firma o la versión contra el servidor; el intervalo de ping del daemon (`"Shedule daemon request. after {} secs."`).

**Riesgo si se cambia mal.** Apuntar el daemon a un servidor que no responde deja el módulo sin login/logout y sin ping (el `Daemon` puede reintentar en bucle). Cambiar `PAYMENT` sin implementar `create-url` rompe el pago. Quitar la ofuscación solo en ese sitio no rompe nada funcional, pero la URL queda visible.

**Dificultad: media** (cambiar la preferencia) a **difícil** (re-ofuscar una URL nueva; a confirmar si es invertible).

---

## 10. `getIpCheckUrl` y GPS — chequeo de IP y spoof

**Qué es y para qué sirve.** Al arrancar, `PPPMain.requestIpAndGps()` hace un GET para rellenar `gameData.ip` y el GPS (con spoof por preferencias). Esa IP/GPS se envía al conectar por WS y se usa en `SitDownREQ`/`EnterRoomREQ`.

**Dónde vive exactamente.**
- `PPPMain.getIpCheckUrl` (desofuscación §4.3): Paranoid long `-1587490518557682466` → `http://wwb.pppoker.club/poker/api/getip.php?need_gps=1`.
- `PPPMain.loadPreferences()`: `RemotePreferences`, `working_mode` (int, default 0), `spoof_gps_lat`/`spoof_gps_lon` (dobles parseados de strings con reemplazo de `,` por `.`).
- `requestIpAndGps()`: la respuesta JSON rellena `gameData.ip`, `gps_lat`, `gps_lon` (long).
- GPS por defecto en el spoof (broad-sweep): Bangkok 13.7563 / 100.5018; `XPokerLocationHelper` con 4 proveedores de zona horaria en claro (geojs, geotimezone, open-meteo, timeapi.io), zona por defecto `Asia/Bangkok`.

**Valor actual verificado.** URL de arriba; GPS spoof por preferencias.

**Qué habría que cambiar y cómo.** Para el prototipo con el juego propio de Hugo: si el juego propio no necesita ese chequeo, la opción más simple es **no tocar el DEX** y poner las preferencias de GPS con los valores de Hugo (el spoof ya es configurable). Si se quiere cambiar la URL: mismo problema que el punto 9 (re-ofuscar el `long` o poner el string en claro en smali). Si se quiere desactivar el chequeo: smali en `requestIpAndGps()` (p. ej. que no se llame desde el constructor) — **a confirmar** qué pasa si `gameData.ip` queda vacío (en `Session.sendTraffic` solo se añade `"ip"` si `AppLoader.ip` no está vacío; en `EnterRoomREQ`/`SitDownREQ` el `ip` iría vacío).

**Qué no se puede cambiar por estático.** Qué hace el servidor de `getip.php` con la respuesta (solo se sabe que rellena `ip`/`gps_lat`/`gps_lon`).

**Riesgo si se cambia mal.** Si `gameData.ip` queda vacío o es inválido, `EnterRoomREQ`/`SitDownREQ` pueden fallar en el servidor del juego. Si el GPS spoof no coincide con la IP, el juego puede detectar la incoherencia (eso es comportamiento del juego, no del APK).

**Dificultad: fácil–media** (preferencias) a **difícil** (re-ofuscar la URL).

---

## 11. Overlay y `showMessageAct` — lo que ve el usuario

**Qué es y para qué sirve.** El HUD flotante sobre el juego: muestra la instrucción del cerebro **antes** de ejecutarla (`showMessageAct`) y confirma después con `"Applied action: …"`. Es la parte visible del prototipo y la que a Hugo le gusta.

**Dónde vive exactamente.**
- `com.example.hhpokerx.service.Overlay` (broad-sweep §5.3): vista flotante con `WindowManager$LayoutParams` (`mParams`, `mParamsButtons`, `mParamsButtonsControl`, `mFloatingView`, `mFloatingViewControl`), `initOverlay()`, `openMenu()` / `closeMenu()`, `enableModes(String, String, String, JSONObject)`, `parseModes(JSONObject)`, `syncModes()` / `syncModesNew()`, `sendSettings()`, `updateActStatus()`, `showTableSelectMsg(int, String, boolean)`, `enableHud(boolean)`, `getNotification(String)`, `getSilentMode()`, `disableAllModes()`, `getDefaultColor(String)`; campo `gameModes: JSONObject`. Permiso `SYSTEM_ALERT_WINDOW`.
- `com.example.hhpokerx.callback.Session` (clics §1): `showMessageAct(context, mensaje, i)`, `showMessage`, `showError`, `showErrorAct`, `debugBtnAct`, `switchOverlay(context, on/off, mensaje)`, `showIngameBalance`, `initRoom`, `sendTraffic`, `sendInput`, `sendCCMessage`.
- `CCBroadcastReceiver$Overlay` y `service.HudHolder` / `HudItem`: piezas del mismo HUD.
- `MyService.onMessageEvent(CCPackage)`: si `type == 4` (`SCAction`) y `type == ALERT/INFO`, muestra el mensaje en overlay si contiene `call`/`fold`/`bet`/`raise`/`check`/`f:`/`b:`/`d:`/`m:`; `play`/`leave`/`observe` cambian `overlay.setSelectMode(1/2/3)`; `ingame_balance:` y `fuel_price:` actualizan el overlay. `onMessageEvent(JSONObject)`: despacha `pokerx_show_b_overlay`, `pokerx_show_message`, `pokerx_show_message_act`, `pokerx_show_ingame_balance`.
- `MyService.onServerMessageReceivedFromClient` (`tag:"init_room"`): `Overlay.inited = true`.

**Valor actual verificado.** Todo lo anterior está verificado en los decompilados citados. El mensaje que se muestra es `sCAction.getMessage()` (lo que el cerebro ponga en el `SCAction`).

**Qué habría que cambiar y cómo.** Para el prototipo, **en principio nada**: el texto del overlay lo pone el cerebro en `SCAction.message`. Solo habría que tocar el DEX si se quiere cambiar el aspecto (colores, modos, botones): `enableModes`/`parseModes` leen un `JSONObject` de modos (qué modos muestra y con qué color, `getDefaultColor`), y `enableHud(boolean)` lo enciende/apaga. Cambiar textos fijos del HUD sería buscar sus `const-string` (algunos pasan por Paranoid) en smali. Renombrar la app en el overlay (de PokerX a Chessai) sería cambiar esos strings — **a confirmar** cuáles son, porque no se extrajo una lista de strings del HUD en los informes.

**Qué no se puede cambiar por estático.** El aspecto exacto en pantalla (posiciones, colores) sin verlo en el emulador.

**Riesgo si se cambia mal.** Bajo-medio: tocar `WindowManager$LayoutParams` puede dejar el HUD fuera de pantalla o sin tocar; tocar `parseModes` con un JSON inválido puede dejar los modos apagados. El feed y la ejecución no dependen del overlay (es solo visual), salvo `Overlay.inited` (`init_room`).

**Dificultad: fácil–media.**

---

## 12. Cadena de arranque — `AppLoader` / `MyService` / `NetServerLocal`

**Qué es y para qué sirve.** El arranque del módulo: carga la librería nativa, levanta el servidor local 17770, lee las preferencias, conecta el CC y arranca el daemon. Todo lo demás cuelga de aquí.

**Dónde vive exactamente.**
- `com.example.hhpokerx.App` (`android:name="com.example.hhpokerx.App"` en el manifiesto; broad-sweep §5.4): aplicación del módulo.
- `AppLoader` (`<clinit>` estático): `new NetClientLocal(Deobfuscator.getString(-1587271578304801570L), NetCommon.defaultPort)` → host `127.0.0.1`, puerto 17770 (desofuscación §4.1; puente §1.2). `tryToLoadMemtrackLibraryWithoutRoot()`: `Runtime.loadLibrary("memtrack")` → `libmemtrack.so` (desofuscación §4.6; addendum §2.5: `JNI_OnLoad` único, sin `Java_*` ni `RegisterNatives`; no aporta puente DEX→DLL).
- `AppLoader.listFiles`: `"AnyHelper"` (las DLLs se listan por ese nombre).
- `MyService` (`com.example.hhpokerx.service.MyService`, `extends Service`, 658 líneas; decisión §2.6): campos `communicationMethod` (static int), `localServer` (`NetServerLocal`, static), `pingTime`, `inbound`/`outbound` (`AtomicLong`), `ccServer` (`CCServerController`), `daemon` (`Daemon`).
- `MyService.onCreate()`: `startForeground(1, notification "PokerX service")`; en un hilo: `shell.su()`; `new NetServerLocal(NetCommon.defaultPort)` → `localServer.start()`; lee prefs (`selected_room`, `config`, `daemon`, `cc_transfer_method` → `communicationMethod`, `show_traffic`, `show_ingame_balance`, `use_proxy`); si hay configuración CC válida, `new CCServerController(...)`; `startDaemon(prefs daemon)`.
- `BootReceiver` (`com.example.hhpokerx.auto.BootReceiver`, `exported=true`, `BOOT_COMPLETED`): arranque en boot.
- Manifiesto (puente §5.4): actividades `LoginActivity`, `MainActivity`, `WebViewSunCityActivity`, `WebViewQQPokerActivity`, `WebViewPokerKlasActivity`, `InstallSessionResultActivity`; servicio `MyService` (exportado, acción `MY_SERVICE`); proveedor `Prefs` (autoridad `com.example.hhpokerx`); meta-datos `xposedmodule=true`, `xposeddescription="Poker game helper"`.

**Valor actual verificado.** Todo lo anterior. `shell.su()` se ejecuta antes de levantar `NetServerLocal` (broad-sweep §5.5: el flujo exacto de quién llama a `ShellHelper.su()` ya se citó en el addendum).

**Qué habría que cambiar y cómo.**
- Cambiar el puerto 17770: `NetCommon.defaultPort` (un entero en el DEX, smali) — hay que cambiarlo en los dos extremos (`NetClientLocal` en `AppLoader` y `NetServerLocal` en `MyService`), porque los dos usan el mismo campo. Si se cambia solo en uno, el canal se rompe (punto 5).
- Cambiar el nombre del paquete (`com.example.hhpoker` → otro): **no recomendado en el prototipo**. Exige renombrar en el manifiesto, en todas las clases smali, en la autoridad del proveedor `Prefs`, y en el permiso propio `com.example.hhpoker.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (`protectionLevel=signature`). Además los hooks Xposed se registran por paquete del **juego**, no del módulo, pero el módulo se identifica por su paquete ante LSPosed/Xposed (`xposedmodule=true`). Es el cambio con más superficie de todo el inventario.
- Cambiar `versionName`/`versionCode` (1.0.0030 / 100030): en el manifiesto (`apktool d` → editar → `apktool b`). Hay que subirlo para distinguir el prototipo del original; el `CSLogin` manda `tweakVersion=BuildConfig.VERSION_NAME` y el `fileId` es el MD5 del APK (cambia solo al recompilar).
- `shell.su()`: si el prototipo corre en un emulador sin root, el `su()` falla — **a confirmar** si `MyService` lo tolera (en los informes no se documenta qué pasa si `su()` falla; el log y el arranque posterior no se verificaron en ese caso).

**Qué no se puede cambiar por estático.** Si el módulo arranca sin root; si LSPosed acepta el módulo re-firmado con otra clave (la firma cambia; ver punto 15).

**Riesgo si se cambia mal.** Tocar `AppLoader.<clinit>` rompe el arranque entero (el módulo no levanta ni el canal 17770). Renombrar el paquete sin renombrar todo deja clases sin resolver (`ClassNotFoundException` al arrancar). Cambiar `NetCommon.defaultPort` en un solo extremo deja el canal mudo.

**Dificultad: media** (puerto/version) a **difícil** (renombrar el paquete).

---

## 13. Puente 8852 (GG) — fuera del prototipo PPP, se deja como está

**Qué es.** Servidor TCP local `127.0.0.1:8852` con framing de 4 bytes big-endian + UTF-8. Servidor DEX: `GGMonoConnector` sobre `NettyServer` (solo lo construye `GGPokerMain`; la única constante `8852` de todo el DEX está en `GGMonoConnector.<init>`). Clientes .NET: `Mod.AnyHelper` en `Assembly-CSharpGG.dll`, `ModIDN.AnyHelper` en `Assembly-CSharpIDN.dll`, `Mod.AnyHelper` en `Assembly-CSharpQQ.dll` y `ModIDN.AnyHelper` en `SmartFox2XIDN.dll` — los cuatro hacen `TcpClient.Connect("127.0.0.1", 8852)`.

**Dialectos (puente §3.3).** IDN: solo mensajes `CodeLib:ACCIÓN:cantidad[:...]` → `SFSObject{act:"r"/"c"/"f"}` y `g_act`/`g_sit`/… vía `AnyHelper2` (CLRSharp). GG: el mensaje se ejecuta como Lua (`LuaManager.DoLuaString`). QQ: solo registra y reenvía el mensaje (eco).

**Valor actual / qué cambiar.** Para PPP **no se toca**: PPP no usa 8852 ni DLLs. Si después se quisiera el prototipo GG: cambiar la constante `8852` en `GGMonoConnector.<init>` **y** en las 4 copias de `AnyHelper` (`TcpClient.Connect`). Para IDN/QQ no hay listener DEX en 8852 en este build (el canal está muerto: la conexión falla y `sendLog` descarta en silencio); habría que **crear** el listener (nuevo `NettyServer` en `IdnPokerMain`/`QQMain`), no solo cambiar un puerto.

**Riesgo.** Cambiar el puerto en un solo extremo deja el puente sin conexión (silencioso). Ejecutar Lua arbitrario por 8852 es el mecanismo GG tal cual: no se toca sin entenderlo.

**Dificultad: media** (GG) / **difícil** (crear listener IDN/QQ). **Fuera del prototipo PPP.**

---

## 14. `ScriptsManager` y el staging de `CodeLib.dll.file`

**Qué es.** Cómo se cargan las DLLs IDN: `ScriptsManager.Init(string filename = "CodeLib")` (en `Assembly-CSharpIDN.dll`; puente §3.4) crea `CLRSharp_Environment`, lee `Application.persistentDataPath + "/resources/files/" + filename + ".dll.file"` y `".pdb.file"` con `File.ReadAllBytes`, y ejecuta `env.LoadModule(...)` (o `Assembly.Load` si `useSystemAssm`). Después crea `ThreadContext` y `Register()`.

**Valor actual / qué cambiar.** El DEX **no conoce** esa ruta (0 cadenas `CodeLib.dll.file` / `resources/files` / `dll.file` en los 16 DEX; puente §1.1). **No es confirmable estáticamente** quién coloca `CodeLib.dll.file` / `CodeLib.pdb.file` (y, en su caso, el `Assembly-CSharp*.dll` modificado) en `persistentDataPath/resources/files/` del juego; pertenece presumiblemente al bundle de instalación/hook excluido del análisis.

**Implicación para la modificación.** Si el prototipo toca las DLLs IDN, no basta con modificar la DLL: hay que volver a dejar el `.dll.file` (y su `.pdb.file`) en esa ruta del juego, por el mismo mecanismo que las puso ahí (fuera de alcance, **a confirmar** con Hugo cómo se instalan hoy). Sin ese paso, el juego carga la DLL original.

**Dificultad: difícil / a confirmar.** Fuera del prototipo PPP.

---

## 15. Manifiesto, paquete y firma — lo que cambia sí o sí al recompilar

**Qué es.** El envoltorio del APK: paquete, versión, componentes, permisos y firma.

**Valor actual verificado.**
- Paquete `com.example.hhpoker`, `versionCode=100030`, `versionName="1.0.0030"` (informe base §1).
- Manifiesto: `App`, `LoginActivity`, `MainActivity`, WebViews por plataforma, `MyService` (exportado, `MY_SERVICE`), proveedor `Prefs` (autoridad `com.example.hhpokerx`), `BootReceiver`, `xposedmodule=true`, `xposeddescription="Poker game helper"`, permiso propio `com.example.hhpoker.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (`protectionLevel=signature`).
- `META-INF` del APK desempaquetado: **no se observan archivos `MANIFEST.MF` / `.SF` / `.RSA` en `unpacked/META-INF/`** (solo archivos de versiones de librerías y `services/`). **A confirmar** con `apksigner verify` sobre el APK original (sin modificar nada) qué esquema de firma trae (v1/v2/v3) y con qué clave; no se afirma aquí que el APK esté sin firmar.
- `fileId = Utils.MD5(MD5 del APK)` en `CSLogin` (punto 1): cambia al recompilar.

**Qué habría que cambiar y cómo.** Cualquier cambio en el DEX/DLLs obliga a **re-firmar** el APK (la firma original ya no vale). Pasos en principio: `apktool d` → modificar smali → `apktool b` → `zipalign` → firmar con la PK de Hugo (`apksigner` o `jarsigner`) → instalar. El `versionCode`/`versionName` conviene subirlos para distinguir el prototipo. El nombre del paquete **no** se cambia en el prototipo (punto 12).

**Riesgo si se cambia mal.** Firmar con otra clave distinta a la original cambia la identidad del módulo: el permiso propio (`protectionLevel=signature`) solo lo pueden usar apps firmadas con la misma clave; LSPosed/Xposed y el `Daemon`/`Updater` pueden rechazar el módulo re-firmado (**a confirmar** en el emulador). Si la firma es v1 y se firma solo v2 (o al revés), el instalador puede rechazarlo según la versión de Android del emulador.

**Dificultad: media** (re-firmar es rutinario si la PK está; lo delicado es que la identidad del módulo cambia).

---

## 16. Lo que NO hay que cambiar para el prototipo PPP

- **El feeder, el lector, el traductor, el mock PPP y el lector en vivo** (`feeder/`, `mock/`): ya son piezas limpias, probadas en loopback (75 pruebas en total: `test_ppp_live` 11/11, `test_ppp_translator` 11/11, `test_ppp_log` 17/17, `test_mock_ppp` 9/9, `test_smoke` 9/9, `test_adapter` 18/18). El prototipo los reutiliza tal cual; el cambio es el cerebro real como receptor (`--receiver http://<IP-cerebro>:8765 --allow-remote-receiver`).
- **El formato del log `toLogString`**: `PacketId` real del cable, `PacketDirection`, `PacketData` base64, `Json` parseado (PPP-focus §1.2). No se toca.
- **Los nombres de mensaje `pb.*`**: vienen del cable y de la desofuscación; no se renombran.
- **Las URLs de zona horaria** (geojs, geotimezone, open-meteo, timeapi.io) y el GPS spoof por defecto: no intervienen en el feed.
- **`libmemtrack.so`**: no aporta puente ni feed; no se toca.

---

## 17. Herramientas para modificar / recompilar / re-firmar — estado en este VM

Verificado hoy (2026-11-30) con `command -v` y `--version`, **sin instalar nada**:

| Herramienta | Estado | Versión / nota |
|---|---|---|
| Java / `javac` | ✅ Presente | OpenJDK 25.0.5.1 (default `java` es 25) |
| `apktool` | ✅ Presente | 2.7.0-dirty |
| `baksmali` / `smali` | ✅ Presente | 2.5.2.git2771eae-debian |
| `jarsigner` / `keytool` | ✅ Presente | JDK 25 (firma JAR/v1) |
| `aapt` / `aapt2` | ✅ Presente | Debian (aapt2 2.19-debian, según informe base) |
| `dotnet` SDK | ✅ Presente | SDK 8.0.134, runtime 8.0.34 (`DOTNET_ROLL_FORWARD=LatestMajor` para herramientas .NET 6) |
| `ilspycmd` | ✅ Presente | 8.2.0.7535 (`~/.dotnet/tools/ilspycmd`) — **solo decompila, no recompila** |
| JADX | ✅ Presente | 1.5.7 (`tools/jadx/bin/jadx`, OpenJDK 25) — solo decompila |
| Ghidra | ✅ Presente | 12.2 (`tools/ghidra/ghidra_12.2_PUBLIC/`) — solo nativo; no aporta aquí |
| Androguard | ✅ Presente | 4.1.4 solo en `tools/venv-androguard` |
| `apksigner` | ❌ **Falta** | No está en PATH ni en el SDK (`/usr/lib/android-sdk/` solo trae `build-tools/debian`) |
| `zipalign` | ❌ **Falta** | Idem |
| `adb` | ❌ **Falta** | No hay `platform-tools`; no se puede instalar/probar el APK desde aquí |
| Gradle / `sdkmanager` | ❌ **Falta** | Sin Android SDK (`ANDROID_HOME`/`ANDROID_SDK_ROOT` vacíos) |
| dnSpyEx / ilasm / ildasm | ❌ **Falta** | No hay forma verificada de recompilar DLLs .NET en este VM |
| Codificador Paranoid | ❌ **Falta** | `tools/deobfuscate_paranoid.py` solo descifra; invertir el algoritmo **a confirmar** |
| Keystore / PK de Hugo | ❌ **No está aquí** | No se encontró ningún `.keystore`/`.jks` en `~` (búsqueda superficial, maxdepth 3). Hugo dice que tiene la PK. |

**Consecuencia práctica.** En este VM se puede hoy: decompilar (JADX/ilspycmd), editar smali (baksmali/smali) y reconstruir con `apktool b`, y firmar v1 con `jarsigner` (si se tuviera el keystore). **No se puede hoy** en este VM: firmar con `apksigner` (v2/v3), alinear con `zipalign`, instalar/probar con `adb`, ni recompilar DLLs .NET. La modificación real se haría en la computadora de Hugo (donde están la PK, el emulador y, presumiblemente, el SDK) o instalando aquí lo que falta — eso último no se hizo en este pase (no autorizado).

---

## 18. Datos que faltan de Hugo para poder modificar

| # | Dato | Para qué | Estado |
|---|---|---|---|
| 1 | **IP y puerto reales del cerebro** | Receptor del feed (`--receiver http://<IP-cerebro>:8765`) y destino del lector en vivo | ☐ Falta — sigue como placeholder en el contrato |
| 2 | **Dirección del servidor nuevo** (host:puerto, y `deviceId`/`password` si usa CC) | Preferencia `config` del canal CC (punto 1); o el servidor de juego propio si se cambia la vía PPP | ☐ Falta |
| 3 | **La PK / keystore para re-firmar** | Firmar el APK modificado (punto 15) | ☐ Falta — **la PK NO se manda por chat**: va por vía segura cuando Hugo lo indique (p. ej. él firma en su computadora, o la aporta por el canal seguro que él elija). No se le pide aquí el archivo ni la contraseña. |
| 4 | **Cómo se instala hoy el APK en el emulador** (qué bundle/hook pone `CodeLib.dll.file`, si aplica a PPP) | Saber si hay que re-estagiar algo tras modificar (punto 14) | ☐ A confirmar — solo relevante si se tocan DLLs |
| 5 | **Emulador y cuenta PPP de prueba** | Probar el prototipo (checklist del emulador §0) | ☐ Falta (ya pedido en el checklist) |
| 6 | **Decisión: ¿el cerebro habla CC (`SCAction`) o solo recibe el feed y ejecuta por la vía PPP?** | Define si hay que implementar el emisor CC (punto 6) o basta el receptor del feed | ☐ Falta |

Sin los datos 1–3 no se puede modificar ni probar el prototipo apuntado al servidor nuevo; sin el 6 no se sabe si el cerebro solo observa o también ejecuta.

---

## 19. Plan ordenado (prototipo híbrido)

**Fase 0 — Decisión y datos (sin tocar el APK).**
0.1. Hugo confirma este inventario y aporta los datos 1, 2 y 6 del §18 (la PK solo cuando él indique la vía segura).
0.2. Confirmar en vivo lo marcado "a confirmar": puerto real del proxy MITM (4000 o 3999), framing real de 17770 (`line` o `length-prefix`), y esquema de firma del APK original (`apksigner verify`, sin modificar nada).

**Fase 1 — Sin modificar el APK (configuración + lado servidor).**
1.1. Poner la preferencia `config` con el servidor nuevo de Hugo (punto 1) y verificar que el CC conecta (`SCLogin`, ping cada 3 s, overlay `"server connected"`).
1.2. Levantar el cerebro de Hugo como receptor del feed y conectar el lector en vivo (`feeder/ppp_live.py`) a 17770 con `--allow-remote-receiver` (checklist del emulador).
1.3. Implementar en el cerebro el emisor de órdenes: `SCAction` con `type`/`amount`/`delay`/`subtype`/`arguments`/`message` para PPP (puntos 6–7), probado primero contra el mock (sin emulador) y luego en vivo.
1.4. Resolver en el emulador el codec de cartas PPP con la plantilla de correlación (`mock/ppp_codec_correlation_template.csv`) y validar `hand_id`, montos y `SeatStatus.status` (checklist §6–§7).

**Fase 2 — Modificación mínima del APK (solo si la Fase 1 no basta).**
2.1. Solo los puntos que la Fase 1 demuestre necesarios, en este orden: puerto del proxy si el juego propio usa otro (punto 3) → `WSPppServer` solo si el cliente local cambia de puerto (punto 2) → `DaemonServerUrl`/IP-check solo si el servidor nuevo lo exige (puntos 9–10).
2.2. Cada cambio: `apktool d` → editar smali → `apktool b` → `zipalign` → re-firmar con la PK de Hugo → subir `versionCode`/`versionName` → instalar en el emulador y probar una mano.
2.3. **No tocar en la Fase 2:** el paquete (`com.example.hhpoker`), `DelayedActions`, las DLLs .NET (punto 8), el puente 8852 (punto 13) ni el staging de `CodeLib.dll.file` (punto 14).

**Fase 3 — Chessai limpio (en paralelo, sin prisa).**
3.1. Seguir construyendo las piezas limpias (`feeder/` ya hecho) hasta que Chessai propio reemplace al prototipo modificado.
3.2. Cuando Chessai esté listo, el prototipo modificado se retira; el inventario de este documento queda como mapa de lo que se aprendió de PokerX, no como dependencia.

## 20. Criterio de éxito del prototipo

- [ ] Una mano PPP completa llega al cerebro de Hugo con `last_seq` continuo, sin resync y sin `stopped`: `snapshot` 1, `hand_start` 1, `hero_cards` 1, `action` ≥ 2, `board` 3, `hand_end` 1 (en laboratorio: 11 eventos, `last_seq=11`).
- [ ] `GET /api/feed/state?table=N` en el cerebro muestra el estado con stacks que cuadran con los posteos y el call, y `source_active: true`.
- [ ] El cerebro emite una orden (`SCAction`) y el APK la ejecuta en el juego (se ve en el overlay con `showMessageAct` antes de ejecutarse y `"Applied action: …"` después).
- [ ] Si se da una bomba: `hand_kind="bomba"` en `hand_start`, sin acciones voluntarias preflop (en laboratorio: 12 eventos, `last_seq=12`).
- [ ] Si se da doble board: `board` con `boards: [[...], [...]]` y `descriptor.boards=2` (en laboratorio: 11 eventos, `last_seq=11`).
- [ ] Captura cruda guardada (`--log`) y mapa de codec real construido, o como mínimo la plantilla de correlación empezada.
- [ ] Anotado el modo de framing que funcionó en 17770 y el puerto real del proxy MITM (4000 o 3999).

---

*Fin del inventario. Solo inventario y plan: no se modificó el APK ni ningún informe anterior. Referencias: informe profundo, addendum, decisión, brain-feed, broad-sweep, contrato, clics + addendums 1–3, puente DEX ↔ DLL, PPP-focus, desofuscación Paranoid y checklist del emulador, todos en `~/workspace/apk_lab/output/`.*
