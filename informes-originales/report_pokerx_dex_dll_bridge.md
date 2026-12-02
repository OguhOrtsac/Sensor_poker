# Puente DEX ↔ DLL — PokerX v1.0.0030

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático local. Sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`; sin peticiones de red externas, sin cuentas reales.
- **Fecha:** 2026-11-30.
- **Alcance:** igual que antes. Quedan fuera `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Punto que cierra:** el puente DEX ↔ DLL era el último punto abierto del informe profundo junto a hosts reales y runtime. Este informe lo cierra a nivel estático.

## Resumen ejecutivo — ¿hay puente directo? SÍ, pero no es el que se buscaba

**Sí existe un puente directo entre la capa DEX (Java) y la capa .NET (DLLs), pero no es un puente Unity/JNI ni una carga de DLLs desde Java.** Es un **canal TCP local en `127.0.0.1:8852` con framing de prefijo de longitud de 4 bytes big-endian + UTF-8**, con un extremo servidor en el DEX y un extremo cliente en las DLLs:

| Extremo | Lado | Clase exacta |
|---|---|---|
| Servidor TCP 8852 (escucha) | DEX | `com.example.hhpokerx.xp.ggpoker.GGMonoConnector` sobre `com.example.hhpokerx.net.NettyServer` (Netty, `LengthFieldBasedFrameDecoder` 4 bytes + `StringDecoder` UTF-8 + `LengthFieldPrepender` 4 bytes) |
| Cliente TCP 8852 (conecta) | .NET | `Mod.AnyHelper` en `Assembly-CSharpGG.dll`, `ModIDN.AnyHelper` en `Assembly-CSharpIDN.dll`, `Mod.AnyHelper` en `Assembly-CSharpQQ.dll` y `ModIDN.AnyHelper` en `SmartFox2XIDN.dll` — los cuatro hacen `TcpClient.Connect("127.0.0.1", 8852)` y usan exactamente el mismo framing (leen 4 bytes, `Array.Reverse`, `BitConverter.ToInt32`; escriben longitud big-endian + bytes UTF-8) |

**Matiz decisivo — el puente está completo solo para GGPoker.** El listener DEX en 8852 solo lo construye `GGPokerMain`. Para IDN y QQ existe el lado cliente en las DLLs, pero **no existe ningún listener DEX en 8852** en el DEX actual (barrido exhaustivo de referencias: solo 4 constructores de `NettyServer` en los 16 DEX, ninguno para IDN/QQ; la única constante `8852` de todo el DEX está en `GGMonoConnector.<init>`). En esas plataformas el canal 8852 es, en este build, un canal sin receptor: la conexión falla, se captura la excepción y `sendLog` descarta los mensajes en silencio. Sus vías vivas son otras (WS local 16633/16635 y hooks Xposed; ver §4).

**Y el sentido del puente es inverso a la intuición inicial.** Las DLLs no son código que el DEX cargue y ejecute: son los ensamblados Unity modificados de los clientes de juego (GGPoker, Dewa/IDN, QQ), que corren dentro del proceso de cada juego bajo su propio runtime Mono/Unity. El DEX (módulo Xposed, dentro de ese mismo proceso de juego) les abre el servidor local, y las DLLs se conectan a él. El DEX no invoca a las DLLs: las DLLs le envían telemetría y el DEX les devuelve órdenes.

**Lo que NO existe (verificado, no solo no localizado):** ninguna referencia literal en los 16 DEX a las DLLs ni a `.dll`, `Assembly-CSharp`, `CodeLib`, `SmartFox2X`, `UnityPlayer`, `com.unity3d`, `libunity`, `libil2cpp`, `global-metadata`, `Mono` (runtime), `Xamarin`, `IKVM`, `MAUI`; ningún `DexClassLoader` / `PathClassLoader` / `RegisterNatives`; ninguna llamada a `UnitySendMessage` (0 call sites); ninguna clase `com.facebook.react.*` ni `com.azesmway.*` (solo cadenas); ninguna clase `org.cocos2dx.*` (solo cadenas usadas como objetivos de `Class.forName` en hooks). Del lado .NET, **cero** referencias a `com.example`, `hhpokerx` o `PokerX` en los 6.119 archivos `.cs` del export completo de las 5 DLLs.

## Método y artefactos de este pase

- Barrido Androguard 4.1.4 (`tools/venv-androguard`) sobre los 16 `classes*.dex` (49.326 clases contadas en este pase): nombres de clase, string ids, referencias a métodos por bytecode y propietarios de `const-string` resueltos por índice. Salidas: `output/analysis/bridge2_raw.txt` (1.304 líneas), `output/analysis/bridge3_raw.txt`, `output/analysis/bridge4_raw.txt` (237 líneas, const-strings propietarios + refs `NettyServer`/`NetClientLocal` + constantes de puerto).
- Export completo con `ilspycmd 8.2.0.7535` (`-p`) de las 5 DLLs: **6.119 archivos `.cs`** (revisados por grep en `/tmp/dotnet_full/`; no se copiaron al lab, solo los puntuales).
- JADX 1.5.7 con OpenJDK 25, `--single-class`, para: `GGMonoConnector`, `GGPokerMain`, `NettyServer`, `NetClientLocal`, `Session`, `AppLoader`, `PPPGameConnector`, `PokerManGameConnector`, `XPokerGameConnector`, `IdnPokerMain`, `QQMain`.
- Decompilados guardados en `output/analysis/bridge/sources/` (Java) y `output/analysis/bridge/dotnet/` (C#: los 4 `AnyHelper`, `AnyHelper2`, `ScriptsManager`).
- `libmemtrack.so`: re-verificación por `strings` (no se re-ejecutó Ghidra; vale el resultado del addendum: `JNI_OnLoad` único, sin `Java_*` ni `RegisterNatives`).
- Manifiesto: `output/analysis/manifest_aapt2.txt` (ya existente, releído).

## 1. Lado DEX — tabla de referencias

### 1.1. Lo que NO hay (verificado por barrido exhaustivo)

| Patrón buscado | Resultado | Veredicto |
|---|---|---|
| `UnityPlayer`, `com.unity3d`, `libunity`, `libil2cpp`, `global-metadata`, `il2cpp` | 0 clases, 0 cadenas | **Verificado: no existe** |
| `Assembly-CSharp`, `SmartFox2XIDN`, `CodeLib`, `.dll` (como cadena) | 0 cadenas en los 16 DEX | **Verificado: no existe** |
| `DexClassLoader`, `PathClassLoader`, `RegisterNatives`, `JNI_OnLoad` | 0 call sites | **Verificado: no existe** |
| `UnitySendMessage` | 0 call sites (la cadena existe 1 vez, sin llamador) | **Verificado: no se usa** |
| `getJSModule`, `getReactInstanceManager`, `getCurrentReactContext`, `createReactContext`, `getNativeModule`, `TurboModule` | 0 call sites | **Verificado: no existe** |
| Clases `com.facebook.react.*` | 0 clases | **Verificado: no existe** (las 1.754 clases con "react" en el nombre son `io.reactivex`, `androidx` `ShareActionProvider`/`ReactiveGuide` y `PPPBroadcastReceiver$PreactionType`) |
| Clases `com.azesmway.*`, `com.unity3d.*` | 0 clases | **Verificado: no existe** (solo 3 cadenas `com.azesmwayreactnativeunity.*`, ver §5.1) |
| Clases `org.cocos2dx.*`, `cocos`, `il2cpp`, `xamarin`, `dotnet`, `ikvm`, `maui` | 0 clases | **Verificado: no existe** (cadenas `org.cocos2dx.*` sí existen, ver §5.2) |
| `System.loadLibrary` / `Runtime.loadLibrary` | 4 call sites, ninguno carga .NET (ver §1.3) | **Verificado: sin relación con DLLs** |
| `getAssets` (15 call sites) | Solo `FileManager.copyToCache`, `Utils.copyAssetFile`/`listAssetFiles`, `RSAManager.getKey`, `WsTrafficLogger.loadHook`, `WebViewSunCityActivity.readLocalScript`, más librerías (Glide, AppCompat, WebKit) | **Verificado: ningún acceso a las DLLs** |
| Referencias a `CodeLib.dll.file`, `resources/files`, `dll.file` | 0 cadenas en los 16 DEX | **Verificado: el DEX no conoce la ruta de staging de las DLLs** |

### 1.2. Lo que SÍ hay — los servidores locales (el puente real)

**`NettyServer`** (`com.example.hhpokerx.net.NettyServer`): servidor TCP Netty genérico. Constructor `NettyServer(Logger, int port)`; `run()` levanta `ServerBootstrap` con `NioServerSocketChannel`; pipeline: `LengthFieldBasedFrameDecoder(MAX, 0, 4, 0, 4)` + `StringDecoder(UTF_8)` + `LengthFieldPrepender(4)` + `StringEncoder(UTF_8)`; `sendToAll(String)` escribe a todos los canales activos; listeners `ServerMessagesListener` (`onServerConnected` / `onServerDisconnected` / `onServerMessageReceived`). Es **singleton estático** (`private static NettyServer instance`).

Constructores de `NettyServer` en los 16 DEX (barrido exhaustivo de referencias a `NettyServer.<init>`, 4 únicos):

| Constructor (listener) | Puerto | Construido por | Contraparte del otro lado |
|---|---|---|---|
| `GGMonoConnector` | **8852** (constante `const/16 8852` en su `<init>`, única en todo el DEX) | `GGPokerMain.<init>` | `Mod.AnyHelper` en `Assembly-CSharpGG.dll` → `TcpClient.Connect("127.0.0.1", 8852)` |
| `PPPGameConnector` | **18999** (parámetro `I` desde `PPPMain.<init>`, `const/16 18999`) | `PPPMain.<init>` | Cliente del juego PPP (Cocos/Java, fuera de este APK; no es .NET) |
| `PokerManGameConnector` | **18999** (desde `PokerManMain.<init>`, `const/16 18999`) | `PokerManMain.<init>` | Cliente del juego PokerMan (fuera de este APK) |
| `XPokerGameConnector` | **18999** (desde `XPokerMain.<init>`, `const/16 18999`) | `XPokerMain.<init>` | Cliente del juego XPoker (fuera de este APK) |

**`GGMonoConnector`** (`com.example.hhpokerx.xp.ggpoker.GGMonoConnector implements NettyServer.ServerMessagesListener`):

- Constructor: `new NettyServer(this.lo, 8852)`, `addListener(this)`, `server.run()`; log `"Mono server started!"`.
- `onServerConnected`: log `"Mono server connected!"`.
- `onServerMessageReceived(String)`: si el mensaje empieza por `"#"`, asigna `GGPokerMain.mLocation = str.substring(1)`; si no, `Session.sendTraffic(str)` y log a `pkgs`.
- `send(String)`: `server.sendToAll(str)`. Único llamador: `GGBroadcastReceiver.onActionReceived` (el camino de ejecución de la orden ya decidida, informe de clics).
- Campos `aid`, `location`, `uid = 0`, `pid = "pid0"` sin uso relevante en el puente.

**`PPPGameConnector` / `PokerManGameConnector` / `XPokerGameConnector`:** mismo patrón `NettyServer`, puerto por parámetro (18999). Diferencia con GG: su `onServerMessageReceived` **no** reenvía a `Session.sendTraffic` directamente (PPP solo registra el mensaje base64-decodificado; PokerMan/XPoker parsean el JSON base64, lo enriquecen con `pid`/`location`/`aid`/fecha, lo registran en `pkgs` y llaman `Session.sendTraffic(...)` solo cuando un flag interno `z` es true; XPoker además reenvía con retardo aleatorio vía `sendMessage` tras `Thread.sleep`). Las claves JSON que leen están ofuscadas con `Deobfuscator` (paranoid), así que los nombres de campo exactos **no son confirmables estáticamente**.

**El otro canal local (sin relación con las DLLs):** `NetClientLocal` (cliente Netty, `NetClientLocal.<init>(String host, int port)`) creado en el `<clinit>` estático de `AppLoader` como `new NetClientLocal(Deobfuscator.getString(...), NetCommon.defaultPort)` — host ofuscado (**no confirmable estáticamente**; `NetCommon.defaultPort` es 17770, verificado en el addendum), y en `WebViewSunCityActivity.initSunCityReceiverForWeb` y `WebViewPokerKlasActivity.initPokerKlasReceiverForWeb`. `Session.sendTraffic` / `sendBroadcastFromXposed` / `sendInput` / `initRoom` usan `NetClientLocal.sendMessage(byte[])`. Su servidor es `NetServerLocal` (17770, en `MyService`), con handlers `INetServerLocalHandler` y mensajes `byte[]` (no el framing de longitud de `NettyServer`). Es el canal proceso-de-juego → proceso-PokerX, distinto del puente 8852.

### 1.3. `loadLibrary`: 4 call sites, ninguno .NET

| Llamante | Detalle |
|---|---|
| `AppLoader.tryToLoadMemtrackLibraryWithoutRoot()` | `Runtime.loadLibrary(String)` con nombre ofuscado por `Deobfuscator.getString` (no recuperable estáticamente) |
| `HHMain$3.replaceHookedMethod`, `xp/mod$2.beforeHookedMethod` | `System.loadLibrary(String)` en hooks Xposed (nombre en registro, no literal) |
| `io.netty.util.internal.NativeLibraryLoader.load` | Carga de `netty-tcnative` (librería de Netty) |
| `WSDDPokerServer$1`, `WSQQpokerServer.-$$Nest$smisWsPathAllowed` | `System.loadLibrary(String)` (según el addendum; mismo patrón) |

### 1.4. Reflexión en el DEX: hooks Xposed, no carga de DLLs

`Class.forName` 221 call sites (mayoría `androidx`/`AppCompat`), `getMethod` 389, `getDeclaredMethod` 156, `newInstance` 310, `setAccessible` 188, `loadClass` 51. Los llamantes `hhpokerx` son hooks Xposed sobre las apps de juego (`XposedUtils.hookMethod`, `ModGameManager.collectDataHandler` / `getGameClassByNameShell`, `PPPPackage.getClassByPkg`, `GGPokerMain.hookJava`, `HHMain.decryptArrayData`, `WPTMain.hookAllMethods`, `SpartanBroadcastReceiver`, `BigCashBroadcastReceiver`), más utilidades (`Utils.getSystemProperty`, `Overlay.setSystemUiVisibility`). **Ninguno carga una DLL ni una clase .NET.**

`addJavascriptInterface`: solo 2 call sites (`WebViewPokerKlasActivity.ensureJsBridge`, `WsTrafficLogger.attach`). `evaluateJavascript`: 7 call sites, todos en las actividades WebView (PokerKlas, QQPoker/`WsTrafficLogger`). Son puentes WebView↔JS de esas plataformas, no DEX↔DLL.

## 2. Lado .NET — tabla de referencias

Export completo `ilspycmd -p` de las 5 DLLs: **6.119 archivos `.cs`**. Resultados por patrón (conteo de archivos que contienen el patrón):

| Patrón buscado | Archivos | Veredicto |
|---|---|---|
| `com.example`, `hhpokerx`, `PokerX` | **0** | **Verificado: las DLLs no conocen al DEX ni a PokerX** |
| `AndroidJava` (`AndroidJavaObject`/`AndroidJavaClass`) | 29 | Solo plugins Unity genéricos (ver §2.1) |
| `UnityPlayer` | 9 | Solo plugins Unity genéricos (ver §2.1) |
| `UnityEngine` | 3.246 | El propio motor Unity: las DLLs **son** código de juego Unity, no un complemento del DEX |
| `JNI` | 4 | `Lua_UnityEngine_AndroidJNI(.cs)`, `AndroidJNIHelper`, `PlatformManager`, `SLua/BindDll` — JNI de Unity/SLua, no puente con PokerX |
| `Intent`, `BroadcastReceiver` | 4 / 0 | `Intent` solo en plugins (compartir, `PackageManagerUtil`, `VersionController`); ningún `BroadcastReceiver` |
| `WebView` | 88 | `UniWebView` / `WebViewObject` (plugins de WebView de Unity) y `VersionController`; ningún WebView hacia PokerX |
| `React` | 27 | Falsos positivos (`React` como subcadena: `Reaction`, `Interactive`, etc.; sin React Native) |
| `127.0.0.1` | 11 | Ver §2.2 |
| `localhost` | 1 | `Sfs2X.Bitswarm.BBox/BBClient.cs` (fallback del cliente SmartFox BlueBox) |
| `DllImport` | 8 | Agora RTC, SLua `LuaDLL`, compresión (LZ4/brotli/lzip/lzma) — librerías nativas, no Java |
| `Assembly.Load` | 4 | `ScriptsManager` (ver §3), `DebugLogConsole`, `StringExtensions`, `Mono.Cecil` (librería) |
| `Process.Start` | 1 | Solo un test (`AsyncUtilTests.cs`) |
| `Socket` / `WebSocket` / `TcpClient` | 243 / 123 / 15 | Librerías de red (SmartFox, BestHTTP, SocketIO) + `AnyHelper` (ver §2.2) |

### 2.1. `AndroidJava*` / `UnityPlayer`: solo plugins Unity genéricos

Los 29 archivos con `AndroidJava` son: `Branch.io/BranchAndroidWrapper`, `GeoComply.Sdk/GeoComplyClientListener`, `IngameDebugConsole/DebugLogLogcatListener`, `JBiometricAndroidPlugin`, `Nsus.Malibu.*` (`PlatformManager`, `UnityHelper`, `PackageManagerUtil`, `TouchKeyboardUtil`), `Lua_UnityEngine_AndroidJava*` (bindings SLua), `NativeShare`, `SimpleDiskUtils/DiskUtils`, `UniWebViewInterface`, `WebViewObject`, `pingak9/MobileNative`, `AndroidBoard`, `DWAssetLoaderManager`, `I2.Loc/LocalizationManager`, `Kakera/PickerAndroid`, `VersionController`. Todos llaman a APIs Android estándar (`com.unity3d.player.UnityPlayer`, `currentActivity`, intents de compartir, biometría, geolocalización, teclado) o a clases de sus propios SDKs. **Ninguno referencia `com.example.hhpokerx` ni ninguna clase del DEX.**

### 2.2. `127.0.0.1` en .NET — el puente y los defaults

| Archivo | Contexto | Veredicto |
|---|---|---|
| `Assembly-CSharpGG/Mod/AnyHelper.cs:203` | `socketConnection.Connect("127.0.0.1", 8852)` | **Puente GG (cliente)** |
| `Assembly-CSharpIDN/ModIDN/AnyHelper.cs:48` | `socketConnection.Connect("127.0.0.1", 8852)` | **Puente IDN (cliente)** |
| `Assembly-CSharpQQ/Mod/AnyHelper.cs:46` | `socketConnection.Connect("127.0.0.1", 8852)` | **Puente QQ (cliente)** |
| `SmartFox2XIDN/ModIDN/AnyHelper.cs:46` | `socketConnection.Connect("127.0.0.1", 8852)` | **Puente (4ª copia, en la DLL SmartFox)** |
| `Assembly-CSharpIDN/SmartFox/SmartfoxConnector.cs:15-17` | `host = "127.0.0.1"`, `port = 9339`, `zone = "BasicExample"` | Default del conector SmartFox (no es el puente) |
| `Assembly-CSharpIDN/Network.SocketIO/SocketIOConnector.cs:78`, `Network.WebSocketIO/WebSocketConnector.cs:126` | Constructor por defecto `("http://127.0.0.1", "3000", "socket.io")` | Defaults de librería (no es el puente) |
| `CodeLib/Dewa.API/DewaAPI.cs:30` | `return new Uri("http://127.0.0.1")` si `_mainDomain == null` | Fallback de dominio (no es el puente) |
| `SmartFox2XIDN/Sfs2X.Bitswarm/BitSwarmClient.cs`, `WebSocketClient.cs`, `Sfs2X.Util/ConfigData.cs` | Defaults del cliente SmartFox | Librería (no es el puente) |

## 3. El puente, extremo a extremo

### 3.1. Protocolo (idéntico en ambos extremos, verificado)

- Transporte: TCP a `127.0.0.1:8852`.
- Framing: **prefijo de longitud de 4 bytes big-endian + payload UTF-8**.
  - DEX (`NettyServer`): `LengthFieldBasedFrameDecoder(MAX, 0, 4, 0, 4)` + `StringDecoder(UTF_8)` en recepción; `LengthFieldPrepender(4)` + `StringEncoder(UTF_8)` en envío.
  - .NET (`AnyHelper.SendMessage` / `ListenForData`, las 4 copias): envío escribe `BitConverter.GetBytes(len)` con `Array.Reverse` (big-endian) + bytes UTF-8; recepción lee 4 bytes, `Array.Reverse`, `BitConverter.ToInt32`, luego lee N bytes y `enc.GetString`.
- Inicio de la conexión: la DLL conecta (constructor de `AnyHelper` → `ConnectToTcpServer()`); el DEX escucha (constructor de `GGMonoConnector` → `new NettyServer(lo, 8852)` → `run()`). Reintento: `ListenForData` (DLL) reconecta en bucle ante excepción (salvo `ThreadAbortException`); `NetClientLocal` (DEX) tiene su propio reintento con límite, pero eso es el canal 17770, no este.
- Keepalive TCP: solo la copia QQ/SmartFox2XIDN configura `IOControlCode.KeepAliveValues` (1 s / 5 s / 5 s).

### 3.2. Dirección DLL → DEX (telemetría): `sendLog`

`AnyHelper.sendLog(direction, packetId, packetData)` → `SendMessage(JSON)`:

- **IDN** (`ModIDN.AnyHelper`, `Assembly-CSharpIDN.dll`): `{"PacketDirection":"ServerToClient"|"ClientToServer"|"internal", "PacketId":"...", "PacketData":...}`. Llamadores en `CodeLib.dll`: `DWPokerHoldemApplication` (p. ej. `"Location:Lobby"`, `"BetOption"`, `"CheckOrCall0"`, `"BetOrRaise0"`, `"Fold0"`), `MenuController`, `DWLobbyController` (`AnyHelper2.lobbyController = this`), `DWPokerHoldemNetworkController1X/2X` (`"SendCheckOrCall1/2"`, `"SendBetOrRaise1/2"`, `"SendFold1/2"`), `DWListTableResponse` (dirección 0, respuesta de mesas), `DWLoginResponse` (`"UserId:..."`), `UIManage`, y en `Assembly-CSharpIDN.dll` `SmartFox2XInterface` (constructor: `AnyHelper.getInstance().setI(this)` — así `AnyHelper.i` queda conectado al SmartFox vivo).
- **GG** (`Mod.AnyHelper`, `Assembly-CSharpGG.dll`): `{"PacketDirection":"...", "PacketId":"...", "cmd": <protocolId>, "PacketData":..., "location":"<scene>"}`. Llamadores: `MalibuNet.MalibuSocket/SocketConnector.cs:342,427` (ambas direcciones, con `ProtocolId`), `GameSceneManager.cs:115` (`setScene`), `SLua/LuaDLL.cs:186` (`DumpLua`).
- **QQ** (`Mod.AnyHelper`, `Assembly-CSharpQQ.dll`): `sendLog` llamado desde `zSocket.cs:312` (dirección 1, `cmds[0]`) y `GameCommand.cs:118` (dirección 0, `array[0]`).
- En el DEX, `GGMonoConnector.onServerMessageReceived` entrega cada mensaje a `Session.sendTraffic(str)` (y a log `pkgs`); los mensajes con prefijo `"#"` fijan `GGPokerMain.mLocation`.

### 3.3. Dirección DEX → DLL (órdenes): tres dialectos distintos

El DEX envía por `GGMonoConnector.send` → `NettyServer.sendToAll`. Lo que la DLL hace con el mensaje depende de la plataforma:

| Plataforma | `ProcessMessage` en `AnyHelper` | Efecto verificado |
|---|---|---|
| **IDN** (`ModIDN.AnyHelper.ProcessMessage`) | Solo procesa mensajes que empiezan por `"CodeLib"`, con formato `CodeLib:ACCIÓN:cantidad[:...]`. `BET`/`RAISE` → `SFSObject{act:"r", callAmount:N}` y `i.Send(Create("g_act", ...))`; `CHECK`/`CALL` → `act:"c"`; `FOLD` → `act:"f"`; `BUYIN` → `Create("g_sit", {seatNo, buyIn})`; `QUICKBUY` → `g_quickbuyin`; `TOPUP` → `g_topup`; `STANDUP` → `g_standup`; `GETROOMLIST` → `g_getroomlist`; `EXIT`/`REFRESH`/`OPENTABLE`/`CHANGEROOM` → reflexión CLRSharp sobre `ModCodeLib.AnyHelper2` (`exit` / `refresh` / `openTable(int)` / `changeRoom(int)`) con `env.GetType("ModCodeLib.AnyHelper2")` | **Verificado.** `i` es el `ISmartfoxInterface` vivo (puesto por `SmartFox2XInterface` ctor). `AnyHelper2` (en `CodeLib.dll`) ejecuta las acciones sobre `DWPokerHoldemApplication` / `DWLobbyController` (`RequestExitToLobby`, `JoinGame`, `OnRefreshRoomClicked`, `ChangeRoom`). |
| **GG** (`Mod.AnyHelper.ProcessMessage`) | `LuaManager.DoLuaString(message, "no_dump")` — el mensaje entrante **se ejecuta como código Lua** dentro del cliente GGPoker (xLua/SLua) | **Verificado.** Además `DumpLua` vuelca chunks Lua y, si el nombre contiene `"LuaMonoSplashScene"`, ejecuta un payload Lua (base64 en el código) que lee `/data/data/com.nsus.poker.prodggcom/files/cmd`, lo ejecuta como Lua y borra el archivo, en un temporizador de 0,3 s ("Cmd processor started!"). Es mecanismo del lado GG, no del feeder. |
| **QQ** (`Mod.AnyHelper.ProcessMessage`) | Solo registra `"MonoHelper: server message received as: ..."` y **reenvía el mismo mensaje** con `SendMessage(message)` (eco) | **Verificado.** No ejecuta ninguna acción de juego por este canal; las acciones QQ van por el puente WebView/JS (`QQPoker executeAction`/`cmd`, addendum 2-3). |

### 3.4. Cómo se cargan las DLLs (lado .NET, verificado)

- `CodeLib.dll` se carga como **módulo de scripting CLRSharp**, no como ensamblado .NET normal: `ScriptsManager.Init(string filename = "CodeLib")` (en `Assembly-CSharpIDN.dll`) crea `CLRSharp_Environment`, hace `AnyHelper.env = env`, lee `Application.persistentDataPath + "/resources/files/" + filename + ".dll.file"` y `".pdb.file"` con `File.ReadAllBytes`, y ejecuta `env.LoadModule(memoryStream, memoryStream2, new PdbReaderProvider())` (o `Assembly.Load(rawAssembly, rawSymbolStore)` si `useSystemAssm`). Después crea `ThreadContext` y `Register()`. `ScripteInstance` usa ese `env`/`context` para invocar métodos del módulo.
- `Assembly-CSharpIDN.dll` es el ensamblado principal del juego (cargado por Unity de forma normal); `ModIDN.AnyHelper` vive en él y se instancia la primera vez que algo llama `AnyHelper.getInstance()` — en particular el constructor de `SmartFox2XInterface` (`AnyHelper.getInstance().setI(this)`), es decir, al construirse la interfaz SmartFox del juego.
- **No confirmable estáticamente desde los archivos en alcance:** quién coloca los archivos `CodeLib.dll.file` / `CodeLib.pdb.file` (y, en su caso, el `Assembly-CSharp*.dll` modificado) en `persistentDataPath/resources/files/` del juego. El DEX no referencia esa ruta (0 cadenas) y el copiado no está en los archivos en alcance; pertenece presumiblemente al bundle de instalación/hook excluido del análisis. No se afirma aquí.

### 3.5. Flujo reconstruido (GG, el único completo en ambos extremos)

```
Proceso del juego GGPoker (Unity/Mono)                Proceso del juego (Java/Xposed)          Proceso PokerX
┌──────────────────────────────────┐                ┌──────────────────────────────┐         ┌─────────────────┐
│ Assembly-CSharpGG.dll            │  TCP 8852      │ GGPokerMain                  │         │ MyService       │
│  Mod.AnyHelper                   │ ──────────────▶ │  └─ GGMonoConnector         │         │  NetServerLocal │
│   sendLog(0/1, protocolId, data) │  JSON + len    │      └─ NettyServer :8852    │         │  :17770         │
│   ──► SendMessage                │  ◀──────────────│      └─ send() ← GGBroadcast│         │                 │
│   ◄── LuaManager.DoLuaString(msg)│  Lua / JSON    │      └─ onServerMessageRecv  │         │                 │
│                                  │                │          └─ Session.sendTraffic│ ──────▶ │ CC / cerebro    │
│ SocketConnector / GameSceneMgr   │                │             └─ NetClientLocal│ ──────▶ │ (vía 17770)     │
│  llaman sendLog / setScene      │                │                (host ofuscado)│         │                 │
└──────────────────────────────────┘                └──────────────────────────────┘         └─────────────────┘
```

Para IDN el mismo diagrama vale en el lado DLL (`ModIDN.AnyHelper` + `ModCodeLib.AnyHelper2` en `CodeLib.dll`, con órdenes `CodeLib:...` → `g_act`/`g_sit`/…), **pero el extremo DEX 8852 no existe en este build**: `IdnPokerMain` solo levanta `WSIdnPokerServer` (16635, host ofuscado) y su `IdnPokerBroadcastReceiver`; la vía viva IDN es el parseo de tráfico SFS por hooks (`parseSfsWire`, `SendTraffic`) y el WS local. Para QQ, el extremo DLL existe pero su `ProcessMessage` es un eco y no hay listener DEX en 8852; la vía viva QQ es `WSQQServer` (`127.0.0.1:16633`, literal en `QQMain`) + WebView/JS.

## 4. Arquitectura real alternativa (por plataforma)

No hay un único puente DEX↔DLL: hay **una familia de puentes locales por plataforma**, y las DLLs solo participan en uno:

| Plataforma | Puente vivo DEX ↔ juego | Papel de las DLLs | Estado |
|---|---|---|---|
| GGPoker | TCP 8852 `GGMonoConnector` ↔ `Mod.AnyHelper` (Lua + JSON) | `Assembly-CSharpGG.dll` conecta a 8852; recibe Lua, envía logs de paquetes | **Verificado, completo en ambos extremos** |
| IDN (Dewa) | WS 16635 `WSIdnPokerServer` + hooks SFS (`parseSfsWire`) + `Session.sendTraffic` | `ModIDN.AnyHelper` + `ModCodeLib.AnyHelper2` existen y conectan a 8852, **sin listener DEX** | **Parcial: lado DLL verificado, lado DEX ausente (canal muerto en este build)** |
| QQ | WS 16633 `WSQQServer` (`127.0.0.1` literal) + WebView JS (`cmd`/`run`) | `Mod.AnyHelper` existe, conecta a 8852 y hace eco | **Parcial: lado DLL verificado, sin listener DEX; vía viva es WS/WebView** |
| PPP / PokerMan / XPoker | TCP 18999 `*GameConnector` (NettyServer) ↔ cliente del juego (Cocos/Java, fuera de este APK) | Ninguno (no hay `AnyHelper` para estas plataformas; su cliente no es .NET) | **Verificado (DEX); contraparte fuera del APK, no confirmable aquí** |
| SunCity / QQPoker WebView | WS 5026 / WS local + JS (`executeAction`/`cmd`) | Ninguno | Verificado en addendums 1-3 |
| A23 / Acr / resto | WS 16633 genérico + DOM/JS/Lua/protobuf según plataforma | Ninguno | Verificado en el informe de clics |

El canal común a todas las plataformas es el segundo salto: `Session.sendTraffic` → `NetClientLocal` → `NetServerLocal:17770` (proceso PokerX) → CC/cerebro. El puente 8852 es solo el primer salto GG/IDN/QQ entre la DLL y el módulo Java.

## 5. Descartes: React Native–Unity, Cocos2d, libmemtrack, manifiesto, recursos

### 5.1. React Native–Unity: solo cadenas, sin código

Las 8 cadenas `Unity` de `classes.dex` son: `UnitySendMessage`, `com.azesmwayreactnativeunity.ReactNativeUnityViewManager`, `com.azesmwayreactnativeunity.UnityPreloadModule`, y 5 logs `"[PB] JS->Unity: {}"`, `"[PB] JS->Unity can't format json from object: {}"`, `"[PB] Unity->JS: {}"`, `"[PB] Unity->JS(preload): {}"`, `"[PB] Unity->JS: Can't format JSON object {}"`. Propietarios verificados (const-string por índice): `PokerBossMain$1.beforeHookedMethod` (`"[PB] JS->Unity: {}"`), `PokerBossMain$2.beforeHookedMethod` (`"[PB] Unity->JS: {}"`), `PokerBossMain.XposedHook` (`UPlayer`, `UnitySendMessage`, `ReactNativeUnityViewManager`, `UnityPreloadModule`). Es decir, son **cadenas dentro de hooks Xposed sobre la app PokerBoss** (su cliente React Native–Unity), no clases ni llamadas del DEX. `UnitySendMessage`: 0 call sites. **Veredicto: no es un puente de este APK; es vocabulario del juego PokerBoss.**

### 5.2. Cocos2d: solo nombres de clase como objetivos de hooks

10 cadenas `org.cocos2dx.*` en `classes.dex`, con propietarios verificados: `CopMain.<init>`/`runJS` y `GameMain.runJS` (`Cocos2dxHelper`, `Cocos2dxJavascriptJavaBridge` — el puente JS→Java estándar de Cocos Creator, usado con `evalString` desde el juego), `CopMain.fixDeviceId` (`DeviceUtils`), `GameMain.hookChecks` (`EmulatorCheckUtil`), `KKMain` (`SdkUtils`, `QuickHTTPInterface`), `FishPokerMain`/`PokerShipMain` (`QuickHTTPInterface`, `AndLuaUtils`), `AntiSim` (`SdkUtils`, `PSNative`), `FixUtils.fix` (`JumioKYCHandler`, `DeviceMgr`). Son `Class.forName`/hooks sobre las **apps de juego** (clientes Cocos), no clases en este DEX (0 clases `org.cocos2dx.*`). **Veredicto: no es un puente DEX↔DLL; es instrumentación de juegos Cocos.**

### 5.3. `libmemtrack.so`: nada nuevo para el puente

Re-verificación por `strings` sobre `lib/arm64-v8a/libmemtrack.so`: contiene `org/cocos2dx/lib/Cocos2dxHelper`, `libcocos2djs.so`, `COCOS`, `cOCOShELPER` y `"communityRules"`; **sin** `Unity`, `Mono`, `dotnet`, `.dll`, `il2cpp`, `libunity` ni `UnityPlayer`. Vale el resultado Ghidra del addendum (12.2 headless, 4.029 funciones, `JNI_OnLoad` único en `0x1b9f2c`, 372 bytes, llama solo a `FUN_001b9d60` y retorna `JNI_VERSION_1_6`; sin símbolos `Java_*` ni `RegisterNatives`). **Ghidra no aporta nada al puente**: el único `.so` no exporta métodos JNI estáticos y no menciona .NET. Su referencia a Cocos2dx es coherente con que el `.so` se inyecta en juegos Cocos, pero no establece ningún puente con las DLLs. **Veredicto: sin puente nativo.**

### 5.4. Manifiesto y recursos: sin componentes de puente

Manifiesto (`manifest_aapt2.txt`, releído): `android:name="com.example.hhpokerx.App"`, actividades `LoginActivity`, `MainActivity`, `WebViewSunCityActivity`, `WebViewQQPokerActivity`, `WebViewPokerKlasActivity`, `InstallSessionResultActivity`; servicio `MyService` (exportado, acción `MY_SERVICE`); proveedor `Prefs` (autoridad `com.example.hhpokerx`); `BootReceiver`; meta-datos `xposedmodule=true`, `xposeddescription="Poker game helper"`. **Ninguna actividad/servicio/proveedor Unity, React, Mono o Xamarin.** `resources.arsc`: sin cadenas de puente (solo falsos positivos `reactiveGuide_*` / `abc_shareactionprovider`). **Veredicto: el manifiesto no contiene ningún componente de puente.**

### 5.5. Cadenas sueltas sin propietario localizado

- `"ws://127.0.0.1:6666"`: existe como string id en `classes.dex`, sin propietario `const-string` localizado y sin ningún servidor que ate 6666 (ninguna constante 6666, ninguna clase `ShellSocketReceiver` en el DEX; la cadena `"ShellSocketReceiver proxy listening on ws://localhost:{}/ws/)"` es solo un mensaje de log en `WSQQpokerServer$1.onStart` y `WSSunCityServer$1.onStart`). **No localizado; no se afirma como endpoint.**
- `"Mono server connected!"` / `"Mono server started!"`: propietarios verificados, `GGMonoConnector.onServerConnected` / `<init>`. No es un servidor Mono/.NET genérico: es el nombre que el propio conector da a su servidor TCP 8852.

## 6. Tabla consolidada de referencias reales

### DEX → .NET (el DEX hacia las DLLs)

| # | Referencia | Clase / método DEX | Veredicto |
|---|---|---|---|
| 1 | Servidor TCP 8852 `NettyServer` | `GGMonoConnector.<init>` ← `GGPokerMain.<init>` | **Real.** Escucha 8852; su cliente es `Mod.AnyHelper` (GG) |
| 2 | Servidor TCP 18999 `NettyServer` | `PPPGameConnector.<init>` ← `PPPMain.<init>`; `PokerManGameConnector` ← `PokerManMain`; `XPokerGameConnector` ← `XPokerMain` | **Real**, pero la contraparte no es .NET (cliente Cocos/Java del juego, fuera del APK) |
| 3 | `NetClientLocal` → `NetServerLocal:17770` | `AppLoader.<clinit>` (host ofuscado, puerto 17770), `Session.sendTraffic` y otros | **Real**, pero es DEX→DEX (proceso de juego → proceso PokerX), no DEX→DLL |
| 4 | Referencias literales a DLLs / Unity / Mono / `DexClassLoader` / JNI | — | **0. Verificado que no existen** |
| 5 | `UnitySendMessage`, `getJSModule`, React Native | — | **0 call sites / 0 clases. Solo cadenas en hooks PokerBoss** |
| 6 | `Cocos2dxJavascriptJavaBridge`, `Cocos2dxHelper` | `CopMain.runJS`, `GameMain.runJS`, `KKMain`, `FishPokerMain`, `AntiSim`, `FixUtils` | **Real como objetivo de hook** en juegos Cocos; no es puente con las DLLs |
| 7 | `loadLibrary` (4), `getAssets` (15), reflexión (cientos) | Ver §1.3–§1.4 | **Sin relación con DLLs** |

### .NET → DEX / Java (las DLLs hacia Java)

| # | Referencia | Tipo / miembro .NET | Veredicto |
|---|---|---|---|
| 1 | `TcpClient.Connect("127.0.0.1", 8852)` | `Mod.AnyHelper` (GG), `ModIDN.AnyHelper` (IDN), `Mod.AnyHelper` (QQ), `ModIDN.AnyHelper` (SmartFox2XIDN) | **Real. El puente.** Framing idéntico al `NettyServer` |
| 2 | `sendLog` → JSON de paquetes | Llamadores en `CodeLib.dll` (IDN), `SocketConnector` (GG), `zSocket`/`GameCommand` (QQ) | **Real.** Telemetría DLL → DEX |
| 3 | `ProcessMessage` → `g_act`/`g_sit`/… + `AnyHelper2` por CLRSharp | `ModIDN.AnyHelper.ProcessMessage`, `ModCodeLib.AnyHelper2` (`exit`/`refresh`/`openTable`/`changeRoom`) | **Real (IDN).** Ejecución de órdenes dentro del juego |
| 4 | `ProcessMessage` → `LuaManager.DoLuaString` | `Mod.AnyHelper.ProcessMessage` (GG) | **Real (GG).** Las órdenes llegan como Lua |
| 5 | `ProcessMessage` → eco | `Mod.AnyHelper.ProcessMessage` (QQ) | **Real (QQ).** Sin efecto de juego por este canal |
| 6 | `AndroidJava*` / `UnityPlayer` / `Intent` | 29 / 9 / 4 archivos (plugins Unity) | **Real, pero genérico.** Ninguno apunta a `com.example.hhpokerx` |
| 7 | `com.example` / `hhpokerx` / `PokerX` | — | **0 archivos. Verificado que no existen** |
| 8 | `ScriptsManager.Init` → `env.LoadModule` desde `persistentDataPath/resources/files/CodeLib.dll.file` | `ScriptsManager` (`Assembly-CSharpIDN.dll`), `AnyHelper.env = env` | **Real.** Así se carga `CodeLib.dll` (CLRSharp); el copiado previo del archivo no está en alcance |
| 9 | `DllImport`, `Assembly.Load` (otros), `Process.Start` | Agora/SLua/compresión; `DebugLogConsole`/`StringExtensions`; 1 test | **Sin relación con el puente** |

**Conteo final de referencias reales al puente:** lado DEX, 1 listener con contraparte .NET (8852/GG) + 3 listeners con contraparte no-.NET (18999); lado .NET, 4 clases cliente TCP 8852 (una por DLL con `AnyHelper`, más la 4ª copia en `SmartFox2XIDN.dll`). Referencias literales directas DEX↔DLL (nombres de DLL, clases .NET, JNI): **0 por ambos lados** — el acoplamiento es solo por el protocolo TCP (puerto 8852 + framing + JSON/`CodeLib:`/Lua), no por símbolos compartidos.

## 7. Lo que queda abierto

De los 7 puntos no confirmados del informe profundo, tras este informe solo quedan abiertos: **hosts reales de producción** y **comportamiento en runtime / tráfico vivo**. El puente DEX ↔ DLL queda **cerrado a nivel estático**, con las salvedades siguientes:

| Pendiente | Por qué queda abierto | Qué lo cerraría |
|---|---|---|
| Host ofuscado de `NetClientLocal` (canal 17770) | `Deobfuscator.getString(-1587271578304801570L)` en `AppLoader.<clinit>`; sin ejecutar el desofuscador no se sabe si es `127.0.0.1` u otro | Desofuscación estática del algoritmo paranoid, o tráfico vivo en laboratorio |
| Hosts ofuscados de los WS 16633/16635 | Mismo motivo (`Deobfuscator.getString` con `const-wide`) | Igual que arriba |
| Puerto de `WSQQpokerServer` | Llega como parámetro; ningún `new WSQQpokerServer(int)` externo en los DEX | Tráfico vivo o instanciación por reflexión |
| Claves JSON exactas en `PokerMan`/`XPokerGameConnector.onServerMessageReceived` | Nombres de campo ofuscados con `Deobfuscator` | Desofuscación estática o tráfico vivo |
| Quién coloca `CodeLib.dll.file` / `Assembly-CSharp*.dll` modificados en `persistentDataPath/resources/files/` del juego | No está en los archivos en alcance (presumiblemente bundle de instalación/hook excluido) | Análisis del bundle excluido (fuera de alcance) o instalación observada en laboratorio |
| Si el canal IDN/QQ 8852 llega a tener receptor en alguna variante | En este DEX no lo tiene; la conexión falla y se descarta en silencio | Tráfico vivo con el juego IDN/QQ corriendo, o variante del APK |
| Hosts reales de producción / runtime | Por diseño, fuera del análisis estático | Tráfico vivo en laboratorio controlado |

## 8. Próximos pasos concretos (laboratorio, sin servidores reales ni cuentas reales)

1. **Mock del puente 8852 en el laboratorio:** un servidor TCP local en `127.0.0.1:8852` con el framing de 4 bytes big-endian + UTF-8 que emule a `GGMonoConnector` (acepte el `sendLog` JSON de la DLL y envíe órdenes `CodeLib:...` / Lua), y un cliente que emule a `AnyHelper`, para probar el protocolo sin el juego. Reutiliza `mock/` y el feeder existentes; no requiere el APK.
2. **Probar en el feeder la vía IDN:** el feeder ya traduce `g_act`/`g_sit`/etc.; documentar que, para IDN, la orden llega a la DLL por el canal 8852 solo si hay listener, y que en este build la vía viva es WS 16635 + hooks — el feeder no debe asumir 8852 para IDN.
3. **Desofuscar estáticamente `Deobfuscator.getString(long)`** (si el algoritmo está en el DEX): cerraría los hosts de `NetClientLocal`, WS 16633/16635 y las claves JSON de PokerMan/XPoker. Si no se encuentra, documentarlo como dependiente de ejecución.
4. **No reabrir:** Unity/IL2CPP/Mono/JNI/React Native como puente — verificado que no existen en este APK. Cualquier trabajo futuro sobre el puente debe partir del TCP 8852/18999 y del WS local, no de un runtime .NET en el DEX.

---

*Fin del informe. Todos los nombres, firmas, puertos y valores citados proceden de los archivos decompilados y del bytecode listados en cada sección; lo no localizado se marca explícitamente como tal. Los mocks y el feeder siguen siendo aproximaciones de laboratorio documentadas, no servidores reales.*
