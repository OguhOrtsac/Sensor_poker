# Barrido amplio — PokerX v1.0.0030 (todo lo demás interesante)

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático local, sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`; sin peticiones de red, sin resolver ni contactar hosts, sin cuentas reales.
- **Alcance:** quedan fuera, como se pidió, `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; **no se abrieron ni se analizan aquí**. Las menciones a esos nombres en este informe son solo cadenas o nombres de clase encontrados en los DEX / en el manifiesto, no análisis de esos archivos.
- **Prioridad:** BAJA. Este barrido se hizo en paralelo al reporte brain-feed de otro subagente, sin bloquearlo y sin escribir en `report_pokerx_brain_feed.md` ni en `~/workspace/apk_lab/mock/feed_*`.
- **Fecha:** 2026-11-30.

## Método y herramientas

Lectura de los informes previos antes de buscar nada nuevo, para no repetir lo cubierto. Después, herramientas ligeras sobre copias locales:

| Herramienta | Uso en este informe |
|---|---|
| `grep` sobre `dex_classes.txt` (49.325 líneas) y `types_*.txt` | Inventario de clases/tipos por nombre, sin cargar el DEX |
| `strings` sobre los 16 `classes*.dex` (632.996 líneas en `/tmp/broad/all_strings.txt`, efímero) | Cadenas literales: URLs, IPs, puertos, mensajes de log, nombres de clase |
| Androguard 4.1.4 (venv) | Métodos/campos de 12 clases puntuales (`VpnPro`, `IpifyService`, `NetworkUtils`, `XPokerLocationHelper`, `CommonHooks`, `CommonPropsChanger`, `AppLoader`, `Prefs`, `App`, `Overlay`, `BootReceiver`, `ShellHelper`) |
| JADX 1.5.7 `--single-class` | Solo 5 clases puntuales: `XPokerLocationHelper`, `VpnPro`, `NetworkUtils`, `DaemonServerUrl` y `TgNotifer` (esta última se inspeccionó pero **no se copió** al workspace, ver §5.4) |
| `aapt2` (manifiesto ya volcado) | `output/analysis/manifest_aapt2.txt` (159 líneas), releído completo |

Comandos representativos:

```bash
grep -iE 'proxy|socks|vpn|location|gps' ~/workspace/apk_lab/output/analysis/dex_classes.txt
for f in ~/workspace/apk_lab/unpacked/classes*.dex; do strings "$f"; done > /tmp/broad/all_strings.txt
grep -oE 'https?://[A-Za-z0-9._:/?&=%#@-]+' /tmp/broad/all_strings.txt | sort -u
~/workspace/apk_lab/tools/venv-androguard/bin/python /tmp/broad/methods.py   # métodos de 12 clases
jadx --single-class com.example.hhpokerx.xp.xpoker.XPokerLocationHelper -d /tmp/broad/jadx_xpoker ~/workspace/apk_lab/unpacked/classes.dex
```

Artefactos nuevos de este barrido (sin sobrescribir nada anterior):

| Archivo | Contenido |
|---|---|
| `output/analysis/broad/jadx/XPokerLocationHelper.java` | Decompilado puntual de `com.example.hhpokerx.xp.xpoker.XPokerLocationHelper` |
| `output/analysis/broad/jadx/VpnPro.java` | Decompilado puntual de `com.example.hhpokerx.xp.VpnPro` |
| `output/analysis/broad/jadx/NetworkUtils.java` | Decompilado puntual de `com.example.hhpokerx.xp.NetworkUtils` |
| `output/analysis/broad/jadx/DaemonServerUrl.java` | Decompilado puntual de `com.example.hhpokerx.daemon.DaemonServerUrl` |
| `output/analysis/broad/strings_proxy.txt` | Cadenas de proxy/SOCKS/VPN extraídas de los 16 DEX |

> Nota sobre credenciales: en `TgNotifer.java` hay un token de bot de Telegram hardcodeado en claro. **No se reproduce su valor en este informe ni se copió el archivo al workspace**; se describe solo como hallazgo (ver §2.5 y §5.4).

---

## 1. Inventario: lo ya cubierto vs. lo no cubierto

### 1.1. Tamaño del material

| Capa | Conteo | Fuente |
|---|---|---|
| Clases DEX totales | 49.325 | `dex_classes.txt` |
| Clases `com.example.hhpokerx` | 1.026 | `dex_hhpoker.txt` |
| Clases `shell/*` (protobuf de juegos) | 30.900 | `dex_classes.txt` (ver §1.3) |
| Tipos .NET totales (5 DLLs) | 8.422 | `types_*.txt` |
| `SmartFox2XIDN.dll` | 372 | `types_SmartFox2XIDN.txt` |
| `Assembly-CSharpGG.dll` | 3.924 | `types_Assembly-CSharpGG.txt` |
| `Assembly-CSharpIDN.dll` | 2.601 | `types_Assembly-CSharpIDN.txt` |
| `Assembly-CSharpQQ.dll` | 614 | `types_Assembly-CSharpQQ.txt` |
| `CodeLib.dll` | 1.511 | `types_CodeLib.txt` |
| Archivos en `res/` | 728 XML + imágenes | `unpacked/res/` (sin revisar) |
| Archivos en `assets/` (sin contar excluidos) | DLLs, `CodeLib.pdb`, `dexopt/baseline.prof*`, `logback_main.xml`, `logback_xp.xml` | `unpacked/assets/` |

### 1.2. Lo ya cubierto en los informes anteriores (no se repite aquí)

| Área | Informe |
|---|---|
| Manifiesto básico, 16 DEX, `libmemtrack.so`, herramientas | `report_pokerx.md` |
| SmartFox 2X / IDN: `Sfs2X.SmartFox`, `BitSwarmClient`, `SystemController`, `ExtensionController`, `SFSRoom`/`SFSUser`/`SFSObject`/`SFSArray`, delegados `On*`, eventos `SFSEvent` | `report_pokerx_deep.md` §1 |
| `CodeLib.dll`: `DWGlobal`, `DWSettings`, `SmartFoxServerInfo`, `DWNetworkSettings`, `DWLobbyWebSocketController`, `DWTableInfo`, `DWPokerHoldemSeatModel`, flujo `JoinTable` | `report_pokerx_deep.md` §2 |
| Puentes DEX: `App`, `MyService`, `NetServerLocal`, `CCServerController`, `HHMain`, `PPPMain`, módulos `xp/*`, MITM PPP | `report_pokerx_deep.md` §3, `report_pokerx_decision_logic.md` §2 |
| Omaha / All-In / Torneo: modelos y `Parse` comparados con Hold'em | `report_pokerx_deep_addendum.md` §1 |
| Mapa de puertos locales (17770, 5026, 16633, 16635, 18999) y Ghidra sobre `libmemtrack.so` | `report_pokerx_deep_addendum.md` §2 |
| Mocks locales SFS (9339) y lobby WS (8080) | `report_pokerx_deep_addendum.md` §3, `~/workspace/apk_lab/mock/` |
| Lógica de decisión: sin estrategia local; órdenes externas (`SCAction`, TCP 8852 `CodeLib:…`, `game_action`) | `report_pokerx_decision_logic.md` |
| Esquema JSON para el motor ("cerebro") | Otro subagente, en curso (`report_pokerx_brain_feed.md`) |

### 1.3. Lo NO cubierto: el agujero grande es `shell/*`

El conteo por paquete de `dex_classes.txt` muestra que la mayor parte del APK no es `hhpokerx` ni librerías conocidas:

| Paquete | Clases | Estado |
|---|---|---|
| `shell/ppp` | 10.021 | Sin revisar. Clases protobuf del protocolo PPP (ej. `optJackPotFee`, `optJackPotFeeConfig`, `newJackPotConfig`, `iUpdateClubPushMsgREQ`, cada una con `Builder`, `OrBuilder`, `-IA`) |
| `shell/fishpoker/protobuf` | 8.461 | Sin revisar. Protocolo FishPoker (incl. `ReportGPS`, ver §3) |
| `shell/pokermaster` | 7.244 | Sin revisar. Protocolo PokerMaster (incl. `NickNameLocation`, `CSSetClubLocation`, `SCUpdateRsp`) |
| `shell/kkpoker/protobuf` | 5.174 | Sin revisar. Protocolo KKPoker (incl. `ReportGPSREQ`/`RSP`, `GPSStatusReport`, `IllegalGPSIPRSP`) |
| `com.example.hhpokerx` | 1.026 | Parcial: cubiertos `master`, `ppp`, `cc`, `net`, `service`; sin decompilar la mayoría de los ~40 módulos `xp/*` |
| Librerías (OkHttp 116, Netty ~600, Guava, RxJava, Kotlin, AndroidX, Glide, Retrofit, protobuf) | ~17.000 | Código de terceros; no es lógica propia, salvo sus usos |
| **Total `shell/*`** | **30.900 (62,6 % de las clases DEX)** | **Sin revisar en ningún informe** |

Los módulos `xp/*` tienen 40 clases `*Main` (una por plataforma), de las cuales solo se han decompilado en profundidad `HHMain` (master) y `PPPMain` / `FishPokerMain` / `PokerShipMain` (ppp). Las 36 restantes — `AcrMain`, `A23PokerMain`, `a888Main`, `Adda52PokerMain`, `BigCashMain`, `CallingstationMain`, `CircleMain`, `ClubGGMain`, `CoinPokerMain`, `CopMain`, `DDPokerMain`, `DpzxMain`, `GameMain`, `GGPokerMain`, `HeroPokerMain`, `IdnPokerMain`, `KKMain`, `NEXMain`, `PBrosMain`, `Poker2UMain`, `PokerBossMain`, `PokerKingMain`, `PokerKlasMain`, `PokerManMain`, `Pokerrrr2Main`, `PTimeMain`, `QQPokerMain`, `QQMain`, `SunCityMain`, `SupremaMain`, `SwCMain`, `WePokerMain`, `WePokerClubMain`, `WPTMain`, `WPTHomeMain`, `XPokerMain` — solo están confirmadas por nombre en `dex_classes.txt`.

En .NET, sin revisar en profundidad: los juegos de `CodeLib.dll` distintos del póker Hold'em/Omaha/All-In (ver §5.6), `Nsus.Malibu` y `Agora.Rtc` en `Assembly-CSharpGG.dll`, y `BestHTTP` / BouncyCastle en `Assembly-CSharpIDN.dll` (ver §2.6 y §5.6). En `res/` (728 XML + imágenes) no se ha revisado nada.

---

## 2. Conectividad / proxy / red

### 2.1. El "Android algo así": hay tres capas de proxy/VPN, no una

El usuario mencionó conectividad con un proxy y "Android algo así". En el código aparecen tres cosas distintas, y conviene no mezclarlas:

**a) `VpnPro` — hook a un cliente VPN SSTP (vacío en la práctica)**

Clase `com.example.hhpokerx.xp.VpnPro` (decompilada en `broad/jadx/VpnPro.java`):

| Método | Qué hace (según decompilado) |
|---|---|
| `hookVpn(XC_LoadPackage.LoadPackageParam)` | Hace hook de `Application.onCreate` y, al dispararse, guarda `mApp`/`mLpparam` y llama a `hook()` |
| `hook()` | Hace hook del constructor y de un método de la clase `it.colucciweb.sstpvpn.cv` (cliente SSTP VPN, paquete `it.colucciweb.sstpvpn`), con `XC_MethodHook` cuyos `beforeHookedMethod` **solo llaman a `super` y no hacen nada más** |
| Campos | `mApp: Application`, `mLpparam: XC_LoadPackage.LoadPackageParam` |

Veredicto parcial: el hook existe y apunta a un cliente VPN SSTP concreto, pero en el código decompilado los hooks son no-op. No se encontró en este barrido qué se pretendía modificar ahí (los cuerpos están vacíos); queda como punto a revisar (ver §6, punto 3).

**b) Detección / evasión de VPN (solo cadenas, sin clase localizada)**

Cadenas literales en los DEX, sin clase propietaria identificada en este barrido:

- `[*] *** VPN DETECTION INTERCEPTED ***`
- `[*] *** VPN INTERFACE SPOOFED ***`
- `[*] *** VPN INTERFACE FILTERED OUT ***`
- `[*] *** FILTERED_VPN_INTERFACE: `
- `[*] *** END VPN NETWORK SCAN ***`

Esto sugiere que hay código que intercepta la detección de VPN del juego y filtra o falsifica interfaces de red. **No confirmado**: no se localizó la clase/método que emite esos logs en este pase. Se marca como sugerido por cadena, no como confirmado.

**c) Proxy SOCKS5 local + proxy WebView**

- `com.example.hhpokerx.xp.pokerklass.WebViewPokerKlasActivity$LocalSocks5AuthForwarder`, `com.example.hhpokerx.xp.qqpoker.LocalSocks5AuthForwarder` y `com.example.hhpokerx.xp.suncity.WebViewSunCityActivity$LocalSocks5AuthForwarder`: reenviadores SOCKS5 locales con autenticación, uno por plataforma WebView.
- Cadena: `Local SOCKS forwarder started on 127.0.0.1:` y `socks5://127.0.0.1:`.
- Netty trae el stack completo: `io.netty.handler.codec.socksx.*` (Socks4/Socks5, `SocksPortUnificationServerHandler`), `io.netty.handler.proxy.ProxyHandler`, `io.netty.handler.codec.haproxy.*`.
- WebView: `androidx.webkit.ProxyController`, `androidx.webkit.ProxyConfig$Builder`, `androidx.webkit.ProxyConfig$ProxyRule`, cadenas `WebView PROXY_OVERRIDE not supported` y `clearWebViewStorageIfProxyChanged`. Cadena suelta: `setHttpProxy`.
- **No encontrado:** ninguna clase `VpnService` (0 en `dex_classes.txt`), ninguna clase `SocksProxy` (0), `ProxySelector` solo 1 ocurrencia y es `java.net.ProxySelector` (librería). No hay un `AndroidProxy` con ese nombre.

### 2.2. Red local (loopback) — confirmado

| Punto | Puerto / dirección | Origen |
|---|---|---|
| `NetServerLocal` (Netty) | 17770 (`NetCommon.defaultPort`, vía `MyService.lambda$onCreate$1`) | Informe addendum §2 |
| `NetClientLocal` | `127.0.0.1:` (cadena `NetClientLocal start to 127.0.0.1:`) | Cadenas DEX |
| `WSSunCityServer` | 5026, bind `localhost` | Addendum §2 |
| `WSPppServer` / `WSClubGGServer` / `WSDDPokerServer` | 16633 | Addendum §2 |
| `WSIdnPokerServer` | 16635 | Addendum §2 |
| `PPPGameConnector` | 18999 | Addendum §2 |
| `.NET AnyHelper` (TCP) | `127.0.0.1:8852` | `report_pokerx_decision_logic.md` §2 |
| `ShellSocketReceiver` | `ws://localhost:{}/ws/` (cadena; **la clase no aparece en `dex_classes.txt`**, solo el mensaje de log `ShellSocketReceiver -> onMessage Error` y `ShellSocketReceiver proxy listening on ws://localhost:{}/ws/)`) | Cadenas DEX |
| `ws://127.0.0.1:6666` | 6666 (cadena literal, contexto no identificado) | Cadenas DEX |
| MITM PPP | 4000 | Informe de decisión |
| `MyService.startDaemon(int)` | Puerto desde `SharedPreferences.getInt("daemon", …)` | Addendum §2 |

Clases de red local no cubiertas antes: `com.example.hhpokerx.net.NettyClient` / `NettyServer` (con `ClientHandler` / `ServerHandler`, `ClientInitializer` / `ServerInitializer`), `net.Tcp2Unix` (+ `Transmit`), `net.PkgLocal`, `net.BytesDecoder` / `BytesEncoder`, `net.JavaPing`, `net.HttpClient`, `helpers.ChromeView` / `ChromeViewWS` (+ `ChromeViewWS$Message`), `dbg.DbgWSClient` / `DbgWSServer`, `logger.LogsClient` / `LogsServer` (con `ClientHandler`/`ServerHandler`, `NetLogAppender`, `LogsPB`, `LogsEncoder`/`LogsDecoder`). Sus puertos no se confirmaron en este barrido.

### 2.3. Red remota: IP pública y geolocalización por IP

- `com.example.hhpokerx.xp.NetworkUtils` (decompilado en `broad/jadx/NetworkUtils.java`): `BASE_URL = "https://api.ipify.org"`, `getExternalIp(Callback)` construye un `Retrofit` con `ScalarsConverterFactory` y llama a `IpifyService.getExternalIp(): Call`.
- `com.example.hhpokerx.xp.IpifyService`: un solo método, `getExternalIp(): retrofit2.Call`.
- Geolocalización por IP en los juegos (ver §3): `http://wwb.fishpoker.net/poker/api/getip.php?need_gps=1`, `http://wwb.pokership.net/poker/api/getip.php?need_gps=1`, `http://wwb.pppoker.club/poker/api/getip.php?need_gps=1`.

### 2.4. Servidor "daemon" / control (URLs ofuscadas)

- `com.example.hhpokerx.daemon.DaemonServerUrl` (enum, decompilado en `broad/jadx/DaemonServerUrl.java`): valores `NONE`, `EUROPE`, `DBG`, `PAYMENT`, todos inicializados con `Deobfuscator.app.Release.getString(long)` — **las URLs reales no se leen en claro** y no se resolvieron en este barrido.
- Métodos: `getUrlById(int)` (0→`NONE`, 1→`EUROPE`, 3→`DBG`; otro valor→`null`), `getDaemonUrl()`, `getBaseUrl()` (reemplaza un segmento ofuscado por otro), `getLoginUrl()`, `getLogoutUrl()`, `getServer()`.
- Clases asociadas sin decompilar: `daemon.Daemon`, `daemon.LogsSender` (con `lambda$collectAndSendLogs$0`), `daemon.Updater`, `auto.InstallationManager`, `auto.FileManager`.
- Cadenas de log del daemon: `Daemon request: url {} string {}`, `Daemon response: {}`, `Shedule daemon request. after {} secs.` (sic), `SCUpdateRsp` (protobuf `shell/pokermaster`).

### 2.5. Telegram: notificador con credencial hardcodeada (valor redactado)

- Clase `com.example.hhpokerx.net.TgNotifer`, método `sendMessage(String)`:
  - Lanza un `Thread` que hace `GET` a `https://api.telegram.org/bot<token>/sendMessage?chat_id=<chat>&text=<mensaje URL-encoded>`.
  - **El token de bot y el chat_id están hardcodeados en claro en el código decompilado. Sus valores no se reproducen en este informe** (ver nota al inicio).
  - Filtro: si el mensaje contiene la cadena `10.255.57.16`, no se envía (`return`).
  - Errores se registran con `LoggerFactory.getLogger(...).error("Err: ", e)`.
- **No trazado en este barrido:** quién llama a `TgNotifer.sendMessage` ni qué contenido se envía. Queda como investigación prioritaria (§6, punto 2).

### 2.6. Otras URLs y endpoints (solo cadenas, contexto no verificado)

| URL / cadena | Contexto en el barrido |
|---|---|
| `https://api.ipify.org` | Confirmado: `NetworkUtils.BASE_URL` |
| `https://api.telegram.org/bot%s/sendMessage?chat_id=%s&text=%s` | Confirmado: `TgNotifer.sendMessage` |
| `http://wwb.fishpoker.net/poker/api/getip.php?need_gps=1`, `http://wwb.pokership.net/poker/api/getip.php?need_gps=1`, `http://wwb.pppoker.club/poker/api/getip.php?need_gps=1` | Cadenas DEX; presumiblemente del juego, no verificadas por clase |
| `https://indigogm.com/#/` | Cadena suelta, sin contexto |
| `https://wildgaming.net/main/index` | Cadena suelta, sin contexto |
| `https://www.pokerklas683.com/` | Cadena suelta; hay módulo `xp/pokerklass` |
| `https://qt35.ca3qy2.cloud/index.html?rb=6S2VFSxU&l=3` | Cadena suelta con parámetros, sin contexto |
| `ws://live.lobbyplay.com:8080/dwLobby/`, `ws://103.249.162.223:8080/dwLobby/` | Fallbacks de lobby, ya cubiertos en el informe profundo §2.6 |
| `http://127.0.0.1:`, `http://localhost/` | Local, sin puerto en la cadena |

En .NET, `Assembly-CSharpIDN.dll` trae `BestHTTP` completo (`HTTPManager`, `HTTPConnection`, `HTTPRequest`/`HTTPResponse`, `HTTPProxy`, `HTTPMethods`) y 707 tipos `Org.BouncyCastle.*` (criptografía). Son librerías incluidas en la DLL, no lógica propia confirmada; su uso concreto por el juego no se revisó.

### 2.7. Lo buscado y no encontrado (red)

- `VpnService`: 0 clases. `SocksProxy`: 0. `FusedLocationProviderClient`: 0 (ver §3).
- `AndroidProxy` / `android.net.Proxy` como clase propia: no existe; solo `setHttpProxy` como cadena y `ProxyController` de AndroidX WebKit.
- Ninguna URL de los mocks del laboratorio (`127.0.0.1:9339`, `ws://127.0.0.1:8080/dwLobby/`) aparece como destino en el APK: son valores de laboratorio, no del código.

---

## 3. Ubicación / GPS y sensores

### 3.1. Respuesta corta

Sí hay GPS, y es de los hallazgos más claros de este barrido: **la ubicación se falsifica (spoof) y se reporta al juego**. No se encontró lectura de coordenadas reales del dispositivo en el código revisado; lo que se lee es una latitud/longitud guardada en preferencias (con un valor por defecto en Bangkok), y el juego recibe esas coordenadas como si fueran reales. El permiso `ACCESS_FINE_LOCATION` está declarado en el manifiesto.

### 3.2. `HHMain`: el GPS se inyecta desde `GameInfo`

En `output/analysis/decision/jadx/HHMain.java`:

| Elemento | Detalle exacto |
|---|---|
| Campos de origen | `_gps_lat`, `_gps_lon` (y `_gps_rnd`, `_device`, `_ver`), leídos en la inicialización |
| Asignación | `mGameManager.getGameInfo().setGps_lon(_gps_lon)` y `setGps_lat(_gps_lat)`; también `setDetails_deviceType`, `setDetails_sysVersion`, `setDetails_build` |
| `hookGps()` | Si `getGps_lat() == 0.0` o `getGps_lon() == 0.0`, no hace nada (`return`). Si no, reemplaza con `XC_MethodReplacement` dos métodos del juego (clase y método ofuscados con `Deobfuscator.app.Release.getString(long)`) para que devuelvan `Double.valueOf(getGps_lat())` y `Double.valueOf(getGps_lon())` |
| `hookLocation()` | **Nombre engañoso**: hace hook de `Activity.onCreate(Bundle)` y guarda `HHMain.location = <prefijo> + activity.getLocalClassName()`; es seguimiento de la pantalla/actividad actual, no del GPS |
| `hookDomainAndPrefs()`, `hookver1()` / `hookver2()` | Llaman a `hookGps()`, `hookLocation()`, `processBeforeSend`, `proceeAfterReceive`, `processGameLog`, `SpoofEmu.spoof`, `SpoofVersion.spoof` |

### 3.3. `XPokerLocationHelper`: coordenadas por defecto en Bangkok y zona horaria por IP

Clase `com.example.hhpokerx.xp.xpoker.XPokerLocationHelper` (decompilada en `broad/jadx/XPokerLocationHelper.java`, 23 KB). Métodos y campos principales:

| Método / campo | Qué hace |
|---|---|
| `DEFAULT_LAT = 13.7563`, `DEFAULT_LON = 100.5018` | **Bangkok, Tailandia** (13.7563 N, 100.5018 E). Valor por defecto si no hay coordenadas guardadas |
| `getLat()` / `getLon()` | Leen la coordenada de `RemotePreferences` (vía `readPrefs()`, autoridad `PREFS_AUTHORITY` ofuscada) con `parseCoord(..., DEFAULT_LAT/LON)` |
| `hasCoordinates()` | `false` si lat o lon son 0.0 |
| `readLatFromPrefs` / `readLonFromPrefs`, `hasValidGpsInPrefs` | Lectura/validación desde preferencias |
| `toSpoofJson()` | Construye un JSON con lat y lon (plantilla y claves ofuscadas con `Deobfuscator`) |
| `coordsMatch(double, double, double, double)` | Compara coordenadas con tolerancia `COORD_MATCH_EPS` |
| `getTimezoneId()` / `resolveTimezoneStrict` / `prefetchTimezoneAsync` / `saveTimezoneToPrefs` / `getCachedTimezoneFor` / `getSavedTimezoneId` / `clearSavedTimezoneId` / `invalidateTimezoneCache` | Resolución y caché de zona horaria a partir de las coordenadas |
| `fetchFromGeoJs` / `fetchFromOpenMeteo` / `fetchFromTimeApiIo` / `fetchFromGeoTimezone` / `fetchFromProvider` | Cadena de proveedores de zona horaria, en ese orden de fallback; cada uno hace `httpGet(url)` con lat/lon codificados |
| `httpGet(String)` | `HttpURLConnection`, `setRequestMethod("GET")`, timeouts de conexión/lectura, `disconnect()` |
| `SPOOF_GPS` | Cadena literal en los DEX (campo/flag de spoof de GPS) |
| Cadenas asociadas | `Timezone resolved before Xpoker start: `, `Timezone resolve in progress, please wait...`, `Resolving timezone, please wait...`, `Timezone lookup failed. Check internet and try again (` |

Las URLs base de esos cuatro proveedores están ofuscadas (`Deobfuscator.app.Release.getString(long)`), así que **no se identificaron en claro** en este barrido. Lo que sí es legible es la arquitectura: lat/lon falsificadas → zona horaria real de esas coordenadas, consultada por HTTP.

### 3.4. GPS en el protocolo de los juegos (`shell/*` protobuf)

Nombres de mensajes protobuf (clases generadas, no decompiladas) que muestran que el GPS es parte del protocolo del juego:

| Mensaje / campo | Familia |
|---|---|
| `ReportGPSREQ` / `ReportGPSRSP`, `ReportGPS` | `shell/kkpoker/protobuf`, `shell/fishpoker/protobuf`, `shell/ppp` |
| `GPSStatusReport`, `GPSStatus` | `shell/ppp`, `shell/kkpoker/protobuf` |
| `IllegalGPSIPRSP`, `UserLocationRSP` | `shell/ppp`, `shell/kkpoker/protobuf` |
| `CSSetClubLocation`, `SCGetClubsByLocationRsp`, `NickNameLocation` | `shell/pokermaster` |
| `getGpsLat` / `setGpsLat`, `getGpsLon` / `setGpsLon`, `hasGpsLat` / `hasGpsLon` | Campos de los mensajes protobuf |
| `gpsLimit_` / `gps_limit`, `bGPSLimit` / `BGPSLimit`, `BGpsLimit` | Límites de GPS en el protocolo |
| `ERROR_CODE_TYPE_GPS_CHECK_ERROR`, `ERROR_CODE_TYPE_GPS_CHECK_NOT_ENTIRELY` | Errores de verificación GPS |
| `USER_ROOM_ACTION_BREAK_GPSIP_RULE`, `USER_ROOM_ACTION_LACK_GPS_STAND` | Acciones de sala que rompen la regla GPS/IP |
| `locationX` / `locationY`, `mLocation` / `sLocation`, `"location":"` | Campos genéricos de ubicación |
| `com.amap.api.location.AMapLocation` | SDK de mapas chino AMap (1 ocurrencia en cadenas) |
| `Failed to get last known location` | Cadena de error; sugiere un intento de leer la última ubicación conocida en algún punto no localizado |

### 3.5. Lo buscado y no encontrado (ubicación)

- `FusedLocationProviderClient` / `FusedLocation`: 0. `Geocoder`: 0. Clases `Latitude` / `Longitude`: 0.
- No se encontró en el código revisado una lectura de coordenadas reales del dispositivo (GPS del sistema) que se envíe tal cual; la única lectura de ubicación del sistema sugerida es la cadena `Failed to get last known location`, sin clase localizada.
- No se encontraron coordenadas reales (lat/lon de un lugar concreto) salvo el default de Bangkok (13.7563, 100.5018) en `XPokerLocationHelper`. Ninguna otra coordenada literal apareció en las cadenas.

---

## 4. Android: manifiesto y clases propias

### 4.1. Manifiesto completo (`manifest_aapt2.txt`, 159 líneas)

Paquete `com.example.hhpoker`, `versionCode=100030`, `versionName=1.0.0030`, `compileSdkVersion=34` (Android 14), `minSdkVersion=28`, `targetSdkVersion=28`.

**Permisos (13 + 1 propio):**

| Permiso | Nota |
|---|---|
| `ACCESS_FINE_LOCATION` | GPS preciso (ver §3) |
| `INTERNET` | Red |
| `WRITE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE` | Escritura en `/sdcard/Pictures/logs/`, capturas (ver §5) |
| `FOREGROUND_SERVICE` | `MyService` en primer plano |
| `READ_PHONE_STATE` | Estado del teléfono / identificadores |
| `CAMERA` | Cámara (`uses-feature android.hardware.camera` y `camera.autofocus`) |
| `RECEIVE_BOOT_COMPLETED` | Arranque con el sistema |
| `SYSTEM_ALERT_WINDOW` | Overlay flotante (ver §5.3) |
| `ACCESS_NETWORK_STATE` | Estado de red (detección VPN, ver §2) |
| `QUERY_ALL_PACKAGES` | Ver paquetes instalados |
| `REQUEST_INSTALL_PACKAGES` | Instalar paquetes |
| `DUMP` | Permiso de sistema (también protege a `ProfileInstallReceiver`) |
| `com.example.hhpoker.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (propio, `protectionLevel=0x2`, signature) | Permiso para receptores dinámicos no exportados |

**Application:** `android:name=com.example.hhpokerx.App`, `allowBackup=true`, `usesCleartextTraffic=true`, `extractNativeLibs=false`, `supportsRtl=true`, `appComponentFactory=androidx.core.app.CoreComponentFactory`. Meta-datos Xposed: `xposedmodule=true`, `xposeddescription="Poker game helper"`, `xposedminversion=50`.

**Componentes:**

| Tipo | Nombre | Exportado | Intent-filter / nota |
|---|---|---|---|
| Activity (launcher) | `com.example.hhpokerx.ui.login.LoginActivity` | Sí | `MAIN` / `LAUNCHER` |
| Activity | `com.example.hhpokerx.MainActivity` | No | — |
| Activity | `com.example.hhpokerx.xp.suncity.WebViewSunCityActivity` | No | `usesCleartextTraffic=true` |
| Activity | `com.example.hhpokerx.xp.qqpoker.WebViewQQPokerActivity` | No | `usesCleartextTraffic=true` |
| Activity | `com.example.hhpokerx.xp.pokerklass.WebViewPokerKlasActivity` | No | — |
| Activity | `com.example.hhpokerx.utils.xapk.InstallSessionResultActivity` | No | Instalación de paquetes |
| Activity | `com.nabinbhandari.android.permissions.PermissionsActivity` | (librería) | Librería de permisos |
| Service | `com.example.hhpokerx.service.MyService` | **Sí** | Acción `com.example.hhpokerx.MY_SERVICE`, `enabled=true` |
| Receiver | `com.example.hhpokerx.auto.BootReceiver` | **Sí** | `BOOT_COMPLETED` |
| Receiver | `androidx.profileinstaller.ProfileInstallReceiver` | Sí | `INSTALL_PROFILE` / `SKIP_FILE` / `SAVE_PROFILE` / `BENCHMARK_OPERATION`, permiso `DUMP` |
| Provider | `com.example.hhpokerx.Prefs` | **Sí** | Authority `com.example.hhpokerx` |
| Provider | `androidx.core.content.FileProvider` | No | Authority `com.example.hhpoker.provider`, `grantUriPermissions=true` |
| Provider | `androidx.startup.InitializationProvider` | No | Authority `com.example.hhpoker.androidx-startup` |
| Uses-library | `androidx.window.extensions`, `androidx.window.sidecar` | `required=false` | — |

### 4.2. Clases Android propias no cubiertas antes (solo nombre/firma)

- **`com.example.hhpokerx.App`** (métodos vía Androguard): `onCreate()`, `onTerminate()`, `getInstance()`, `runServiceWatcher()`, `startForegroundService(Intent)` / `startService(Intent)`, `getSelectedRoom()` / `setSelectedRoom(RoomItem)`, `memoryControl(Application)`, `OutOfMemoryException(Application)` (handler de falta de memoria), `notifyServiceStartAttemptFinished()`. Campos: `dbgWsc`, `dbgWss`, `logsServer`, `prefs`, `selectedRoom`, `serviceStartInProgress`, `lastServiceStartAttemptMs`, `SERVICE_START_MIN_INTERVAL_MS`. Es decir: la app mantiene vivo el servicio en primer plano con un watcher y recuerda la sala seleccionada.
- **`com.example.hhpokerx.Prefs`**: `ContentProvider` (solo constructores en el listado de métodos); es el mecanismo `RemotePreferences` que usan `XPokerLocationHelper.readPrefs()` y otros módulos para compartir preferencias entre procesos. Exportado, authority `com.example.hhpokerx`.
- **Arranque automático:** `auto.BootReceiver`, `auto.AutoStartService`, `auto.BootJobService`, `auto.FileManager`, `auto.InstallationManager`, `auto.UiAutomatorHelper`, `auto.MagiskUIElements` (solo nombre de clase en DEX; el archivo empaquetado no se analizó).
- **UI / login:** `ui.login.LoginActivity`, `LoginViewModel`, `LoginViewModelFactory`, `LoginFormState`, `LoginResult`, `LoggedInUserView`; `data.LoginDataSource`, `data.LoginRepository`, `data.model.LoggedInUser`, `data.model.RoomItem`; `ui.home.HomeFragment` / `HomeViewModel`; `ui.settings.SettingsFragment` / `SettingsViewModel`; `ui.info.BonusTabItem`, `InfoTableItem`; `ui.dialog.CustomDialog`, `DownloadProgressDialog`, `PaymentDialog`, `SkinDialog`.
- **Salas (UI propia):** `Room`, `Rooms`, `RoomItem`, `RoomAppsAdapter` (con `OnSwitchChangedListener`, `OnSkinSelectionChangedListener`, `OnButtonClickListener`), `RoomApkLinkResolver`, `Settings`, `SettingsActivity`, `AccordionView`.
- **Servicios:** `service.MyService` (ya cubierto), `service.Overlay` (ver §5.3), `service.HudHolder` / `HudItem`, `service.ScreenReader`.
- **Utilidades:** `utils.ShellHelper` (+ `RootResponse`), `utils.xapk.InstallSessionResultActivity`, `helpers.ChromeView` / `ChromeViewWS`, `helpers.ImagesRec`, `helpers.Input`, `helpers.ScreenCap`, `helpers.Tcp2Unix`, `callback.Session`.

---

## 5. Otros hallazgos interesantes

### 5.1. Criptografía

- `com.example.hhpokerx.cc.CCPackageDataCodecs$AesDataCodec`, `$GzipAesDataCodec`, y (de informes previos) `DirectDataCodec` / `GzipDataCodec`: el canal CC cifra con AES y comprime con gzip.
- `com.example.hhpokerx.cc.utils.AESKeyManager`: gestor de claves AES del canal CC (nombre de clase; su contenido no se decompiló en este barrido).
- `javax.crypto.spec.SecretKeySpec` en cadenas; `decryptBody` / `decryptBody2` (métodos anidados en `HHMain`, ya citados en el informe de decisión).
- En .NET, `Assembly-CSharpIDN.dll` incluye 707 tipos `Org.BouncyCastle.*` (criptografía) y `BestHTTP` (ver §2.6).
- **No encontrado en este barrido:** ninguna clave AES literal ni vector de inicialización en las cadenas de los DEX.

### 5.2. Ofuscación

- `io.michaelrocks.paranoid.Deobfuscator.app.Release.getString(long)` en todo `hhpokerx`: nombres de clases, métodos, URLs y claves se resuelven por un `long` ofuscado. Es la razón por la que muchos valores (URLs del daemon, proveedores de zona horaria, nombres del juego en `HHMain`) no se leen en claro.
- `Deobfuscator` también se usa en `DaemonServerUrl` (§2.4) y en `XPokerLocationHelper` (§3.3).

### 5.3. Overlay, HUD y captura de pantalla

- **`com.example.hhpokerx.service.Overlay`** (métodos vía Androguard): vista flotante con `WindowManager$LayoutParams` (`mParams`, `mParamsButtons`, `mParamsButtonsControl`, `mFloatingView`, `mFloatingViewControl`), `initOverlay()`, `openMenu()` / `closeMenu()`, `enableModes(String, String, String, JSONObject)`, `parseModes(JSONObject)`, `syncModes()` / `syncModesNew()`, `sendSettings()`, `updateActStatus()`, `showTableSelectMsg(int, String, boolean)`, `enableHud(boolean)`, `getNotification(String)`, `getSilentMode()`, `disableAllModes()`, `getDefaultColor(String)`. Campo `gameModes: JSONObject`. Es el HUD flotante sobre el juego (permiso `SYSTEM_ALERT_WINDOW`).
- **`service.HudHolder` / `HudItem`**, **`xp.CCBroadcastReceiver$Overlay`**: piezas del mismo HUD.
- **Captura de pantalla:** `com.example.hhpokerx.cc.Messages$CSScreenshot` / `$SCScreenshot` (par request/response protobuf, con `Builder` y `OrBuilder`), `helpers.ScreenCap`, `service.ScreenReader`, `xp.master.ScreenReaderMaster`, cadena `/sdcard/Pictures/screenshot.png`, cadena `COMMAND_SCREENCAP`, `android.media.projection.MediaProjectionManager` (1 ocurrencia en cadenas).
- **Entrada simulada:** `simulateTap`, `MotionEvent.obtain`, `dispatchTouchEvent`, `performClick` (ya citados en el informe de decisión para `a888BroadcastReceiver`).
- **Accesibilidad:** solo cadenas de librería (`AccessibilityServiceInfo`, `getEnabledAccessibilityServiceList`, `accessibilityServiceEnabled`, `relying on AccessibilityService`). **No se encontró ninguna clase propia que implemente `AccessibilityService`** en `dex_classes.txt`; se marca como no encontrado como servicio propio.

### 5.4. Telegram (ver §2.5) y registro de logs en disco

- `TgNotifer.sendMessage` con credencial hardcodeada (valor redactado, archivo no copiado al workspace).
- **Logs en disco:** `assets/logback_main.xml` define `LOG_DIR = /sdcard/Pictures/logs/{android_id}` con appenders de archivo rotativo diario (`.zip`): `.all.log`, `.cc.log`, `.daemon.log`, `.error.log`, `.logs.log`, `.game.log`, `.mitm.log`; `logback_xp.xml` es el equivalente para los módulos `xp`. Los logs del juego, del MITM, del daemon y del canal CC quedan en el almacenamiento externo, bajo el ID de Android.
- **Envío de logs:** `daemon.LogsSender` (`collectAndSendLogs`), `logger.LogsClient` / `LogsServer`, `App.logsServer`, `DbgWSClient` / `DbgWSServer`.

### 5.5. Root / shell (solo nombres de clase y cadenas en DEX)

- `com.example.hhpokerx.utils.ShellHelper` (+ `ShellHelper$RootResponse`, `getShellHelper()`), `com.example.hhpokerx.auto.MagiskUIElements`.
- Cadenas en DEX: `magisk --sqlite "SELECT 1"`, `magisk --sqlite "UPDATE settings SET value=1 WHERE key='zygisk'"`, `magisk --sqlite "INSERT OR REPLACE INTO policies (uid,policy,until,logging,notification) VALUES(`, rutas `/data/adb/magisk`, `/sbin/magisk`, `/system/bin/magisk`, `copyMagiskToCache`, `runMagiskSqliteBinary`, `waitMagiskDaemon`, paquetes `com.topjohnwu.magisk`, `com.huskydg.magisk`, `com.github.topjohnwu.magisk`, `io.github.huskybg.maqisk`, `io.github.vvb2O6O.magisk`, `busybox mount -o remount,`, `#!/system/bin/sh`.
- Esto es lo que hay **en el código DEX**; los archivos empaquetados correspondientes no se abrieron (fuera de alcance). El flujo exacto (quién llama a `ShellHelper.su()`) ya se citó en el addendum: `MyService` ejecuta `ShellHelper.su()` antes de levantar `NetServerLocal`.

### 5.6. .NET: juegos y librerías sin revisar

- **Juegos en `CodeLib.dll` además del póker** (conteo por namespace en `types_CodeLib.txt`): `Capsa` 20, `DominoQQ` 19, `Chinese` 19, `NiuNiu` 18, `Ceme` 18, `SuperTen` 18, `PokerOmaha` 18, `PokerHoldem` 18, `CemeKeliling` 17, `PokerRazz` 17, `PokerAllIn` 17, `QQSpirit` 16, `DominoKeliling` 17, `PokerDice` 15, `BlackJack` 14, `PokerNiuNiu` 14, `CK` 11, `Samgong` 8, `Casinowar` 8. Es decir, el mismo `DWGlobal`/`SmartFox` sirve a muchos juegos de cartas asiáticos, no solo al póker.
- **`Assembly-CSharpGG.dll`:** `Nsus.Malibu.*` (~200 tipos: `UI`, `Manager`, `Util`, `Settings`, `Events`, `CustomLuaHelper`, `DataModel`, `Lua`, `Common`) — un juego distinto ("Malibu") con Lua — y `Agora.Rtc.*` (voz/vídeo en tiempo real de Agora, cientos de tipos de enums y opciones de audio/vídeo).
- **`Assembly-CSharpIDN.dll`:** `Org.BouncyCastle.*` (707 tipos), `BestHTTP.*` (ver §2.6), `Mono.Cecil` / `Microsoft.Cci.Pdb` (206 tipos de símbolos PDB y 33 de Cecil — tooling .NET incluido en la DLL), `UnityEngine.UI.Extensions` (172 tipos).
- **`Assembly-CSharpQQ.dll`:** casi solo `GostopCommands.*` (estrategias de comandos) y `Mod.AnyHelper` (614 tipos en total, la mayoría no listados aquí).

### 5.7. Recursos (`res/`) y resto de `assets/`

- `res/`: 728 archivos XML + imágenes, sin revisar. Los nombres son ofuscados (`--.xml`, `-A.xml`, `06.png`, `09.9.png`), así que un barrido por nombre no dice nada; haría falta `apktool`/`aapt2` por recurso.
- `assets/dexopt/baseline.prof` y `baseline.profm`: perfiles de optimización DEX.
- `assets/logback_main.xml` / `logback_xp.xml`: configuración de logs (ver §5.4).

---

## 6. Tabla priorizada de siguientes investigaciones

| # | Investigación | Por qué vale la pena | Herramienta | Tipo |
|---|---|---|---|---|
| 1 | `shell/*` protobuf: extraer los mensajes de PPP/FishPoker/KKPoker/PokerMaster (qué campos tiene cada `*REQ`/`*RSP`, en especial `ReportGPS`, `GpsStatus`, `UserLocation`, y los de mesa/mano) | Es el 62,6 % de las clases y el protocolo real del juego; sin esto el mapa de datos está incompleto | Androguard + `protoc`-like / JADX puntual por mensaje; el `.proto` no está en el APK, hay que reconstruirlo desde las clases generadas | Estático |
| 2 | Quién llama a `TgNotifer.sendMessage` y con qué contenido | Es el único canal de salida a un tercero identificado con credencial hardcodeada | Androguard: referencias a `TgNotifer` en los 16 DEX; JADX puntual de los llamantes | Estático |
| 3 | `VpnPro.hook()` y las cadenas de detección VPN: localizar la clase que emite `VPN DETECTION INTERCEPTED` / `VPN INTERFACE SPOOFED` | Cierra el "Android algo así" del usuario: qué se falsifica de la red además del GPS | `strings` + Androguard (buscar esas cadenas por clase/método); JADX puntual | Estático |
| 4 | `DaemonServerUrl`: resolver las URLs ofuscadas (NONE/EUROPE/DBG/PAYMENT) | Es el servidor de control/daemon; hoy solo se conocen los nombres | Desofuscación estática de `Deobfuscator.getString(long)` (Paranoid) o lectura en mock local | Estático (difícil) / mock |
| 5 | Los 36 módulos `xp/*Main` no decompilados (uno por plataforma) | Cada plataforma puede tener su propio MITM/proxy/GPS; hoy solo se conocen master y ppp | JADX `--single-class` por `*Main` + sus `*BroadcastReceiver`/`WS*Server`, en tandas pequeñas | Estático |
| 6 | `XPokerLocationHelper` completo: proveedores de zona horaria y `toSpoofJson` | Ya está decompilado; falta resolver las 4 URLs base ofuscadas y ver quién consume `toSpoofJson` | Desofuscación Paranoid; Androguard referencias a `toSpoofJson`/`getLat`/`getLon` | Estático |
| 7 | `Overlay` / HUD y `ScreenCap` / `ScreenReader`: qué se muestra y qué se captura | Es la interfaz visible del módulo auxiliar y la vía de captura de pantalla | JADX puntual de `Overlay`, `ScreenCap`, `ScreenReaderMaster` | Estático |
| 8 | `App` / `MyService` / `Daemon` / `Updater`: ciclo de vida, auto-arranque y actualización | Define cómo persiste el módulo en el emulador | JADX puntual; manifiesto ya cubierto | Estático |
| 9 | Juegos .NET distintos del póker (`Capsa`, `DominoQQ`, `Ceme`, `BlackJack`, `Nsus.Malibu`, Agora) | El mismo motor sirve a muchos juegos; puede haber más superficies de datos | `ilspycmd -t` por tipo, como se hizo con Omaha/All-In | Estático |
| 10 | Mock local ampliado: emular `ReportGPS`, `getip.php?need_gps=1` y el canal CC con `CSScreenshot` | Permite observar qué envía el módulo sin servidores reales | Adaptar `~/workspace/apk_lab/mock/` (SFS + lobby WS ya existen) | Mock local |
| 11 | `res/` (728 XML) y `assets/logback_*.xml` completos | Pueden esconder endpoints, claves o textos de UI | `apktool d` / `aapt2 dump xmltree` por recurso | Estático |

---

## 7. Resumen honesto: qué es sólido, qué es solo sugerido y qué no se encontró

**Sólido (confirmado en código decompilado o en listas/cadenas con clase localizada):** GPS falsificado con default en Bangkok (13.7563, 100.5018) y zona horaria por HTTP; proxy SOCKS5 local en 3 plataformas WebView; `VpnPro` hace hook a un cliente VPN SSTP; IP pública por `api.ipify.org`; notificador Telegram con credencial hardcodeada (valor redactado); logs en `/sdcard/Pictures/logs/{android_id}`; HUD flotante `Overlay` con `enableHud`; captura de pantalla por protobuf `CSScreenshot`/`SCScreenshot`; daemon con URLs ofuscadas; 40 plataformas `xp/*Main`; `shell/*` con 30.900 clases protobuf sin revisar; juegos .NET más allá del póker.

**Sugerido por cadena, sin clase localizada:** evasión de detección VPN (`VPN DETECTION INTERCEPTED`, `VPN INTERFACE SPOOFED/FILTERED OUT`); URLs sueltas (`indigogm.com`, `wildgaming.net`, `pokerklas683.com`, `qt35.ca3qy2.cloud`); `ws://127.0.0.1:6666`; `ShellSocketReceiver` (solo mensajes de log, la clase no está en `dex_classes.txt`).

**Buscado y no encontrado:** `VpnService` (0), `FusedLocationProviderClient` (0), `Geocoder` (0), clase propia `AccessibilityService` (0), clave AES literal (0), valores en claro de `DaemonServerUrl` (ofuscados), coordenadas reales del dispositivo en el código revisado, quién llama a `TgNotifer.sendMessage` (no trazado en este pase).

*Fin del barrido amplio. Todos los nombres, valores y conteos citados proceden de los archivos listados en el encabezado y en cada sección; lo no localizado se marca explícitamente como tal.*
