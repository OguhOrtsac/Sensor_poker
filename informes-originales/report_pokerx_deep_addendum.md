# Addendum — Informe profundo PokerX v1.0.0030 (puntos no confirmados + mock local)

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático y mocks locales en `127.0.0.1`. Sin instalar ni ejecutar el APK, sus DLLs, `.so` ni `.js`; sin peticiones de red externas, sin cuentas reales.
- **Informes previos (reutilizados):** `~/workspace/apk_lab/output/report_pokerx.md` (base) y `~/workspace/apk_lab/output/report_pokerx_deep.md` (profundo, 801 líneas; su Bloque 4 listaba 7 puntos no confirmados / no localizados).
- **Fecha de este addendum:** 2026-11-30.
- **Alcance:** igual que antes. Quedan fuera `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.

## Nota de entorno (incidencia registrada)

Al iniciar este pase la VM se había reiniciado y **ya no estaban instalados** `.NET` ni `Java` (el `dotnet` y el `java` del pase anterior habían desaparecido del sistema; `~/workspace/` estaba intacto). Un proceso del sistema (`apt-get`, replay de intent de paquetes) estaba restaurando paquetes en segundo plano; al terminar, el entorno quedó de nuevo completo sin intervención manual adicional:

| Herramienta | Estado verificado en este pase |
|---|---|
| dotnet SDK | `8.0.134` (`/usr/lib/dotnet/dotnet --version`), runtime `Microsoft.NETCore.App 8.0.34` |
| ilspycmd | `8.2.0.7535` (`~/.dotnet/tools/ilspycmd`), con `DOTNET_ROLL_FORWARD=LatestMajor` |
| Java | OpenJDK 21 y 25 (`/usr/lib/jvm/java-21-openjdk-amd64`, `java-25-openjdk-amd64`) |
| Ghidra | 12.2 en `~/workspace/apk_lab/tools/ghidra/ghidra_12.2_PUBLIC/`, con `JAVA_HOME` JDK 25 |
| Androguard | 4.1.4 en venv `~/workspace/apk_lab/tools/venv-androguard/bin/python` |
| Python | 3.12.3 (sistema) |

## Artefactos nuevos de este addendum

| Archivo | Contenido |
|---|---|
| `output/analysis/ilspy/decompiled/deep/DWPokerOmahaSeatModel.cs` (2 641 B) | `CodeLib.Controller.Games.PokerOmaha.Model.DWPokerOmahaSeatModel` |
| `output/analysis/ilspy/decompiled/deep/DWPokerAllInSeatModel.cs` (2 514 B) | `CodeLib.Controller.Games.PokerAllIn.Model.DWPokerAllInSeatModel` |
| `output/analysis/ilspy/decompiled/deep/DWPokerTournamentSeatModel.cs` (2 726 B) | `CodeLib.Controller.Lobby.Model.Model.DWPokerTournamentSeatModel` (namespace confirmado con doble `Model`) |
| `output/analysis/dex_bridge.txt` (12 815 líneas) | Barrido de cadenas + referencias a métodos/tipos + 905 call sites en los 16 DEX |
| `output/analysis/dex_callsites.txt` (365 líneas) | 18 call sites con ventana de 40 instrucciones previas (instanciación de servidores locales) |
| `output/analysis/ghidra_memtrack.txt` | Resultado del análisis Ghidra headless de `libmemtrack.so` (ver §2.5) |
| `mock/mock_sfs.py` | Mock TCP SmartFox 2X lógico en `127.0.0.1:9339` |
| `mock/mock_lobby_ws.py` | Mock WebSocket de lobby en `ws://127.0.0.1:8080/dwLobby/` |
| `mock/README.md` | Cómo arrancar y verificar ambos mocks, y sus límites |

Comandos representativos (todos de solo lectura sobre copias locales, salvo los mocks que solo escuchan en loopback):

```bash
export PATH="$PATH:$HOME/.dotnet/tools:/usr/lib/dotnet"
export DOTNET_ROLL_FORWARD=LatestMajor
ilspycmd -t CodeLib.Controller.Games.PokerOmaha.Model.DWPokerOmahaSeatModel \
  ~/workspace/apk_lab/unpacked/assets/CodeLib.dll
~/workspace/apk_lab/tools/venv-androguard/bin/python /tmp/bridge_scan.py   # -> dex_bridge.txt
~/workspace/apk_lab/tools/venv-androguard/bin/python /tmp/callsites.py     # -> dex_callsites.txt
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
~/workspace/apk_lab/tools/ghidra/ghidra_12.2_PUBLIC/support/analyzeHeadless \
  ~/workspace/apk_lab/output/analysis/ghidra_proj Memtrack \
  -import ~/workspace/apk_lab/unpacked/lib/arm64-v8a/libmemtrack.so \
  -scriptPath /tmp/ghidra_scripts -postScript "DumpJniOnLoad"
```

---
## 1. Modelos de Omaha, All-In y Torneo en `CodeLib.dll`

Decompilados con `ilspycmd -t <FQN> CodeLib.dll` (exit 0 en los tres casos, sin errores). Los tres tipos **existen** con los FQN dados en la tarea, incluido el namespace con doble `Model` del torneo: `CodeLib.Controller.Lobby.Model.Model.DWPokerTournamentSeatModel`.

### 1.1. Comparación campo por campo con `DWPokerHoldemSeatModel`

Verificación por `diff` con normalización solo de los nombres de tipo (`DWPokerHoldem/Omaha/AllIn/Tournament` → `GAME`). Resultado:

| Miembro | Hold'em | Omaha | All-In | Torneo | Veredicto |
|---|---|---|---|---|---|
| `Model` | `DWPokerHoldemModel` | `DWPokerOmahaModel` | `DWPokerAllInModel` | `DWPokerTournamentModel` | Compartido (tipo renombrado por juego) |
| `seatNo` | `int` | `int` | `int` | `int` | Compartido |
| `userId` | `string` | `string` | `string` | `string` | Compartido |
| `userName` | `string` | `string` | `string` | `string` | Compartido |
| `avatar` | `string` | `string` | `string` | `string` | Compartido |
| `chips` | `double` | `double` | `double` | `double` | Compartido |
| `callChips` | `double` | `double` | `double` | `double` | Compartido |
| `balance` | `double` | `double` | `double` | `double` | Compartido |
| `isTurn` | `bool` | `bool` | `bool` | `bool` | Compartido |
| `sitOut` | — | — | — | `bool` | **Solo torneo** |
| `sitOutInHand` | — | — | — | `bool` | **Solo torneo** |
| `status` | `StatusEnum` | `StatusEnum` | `StatusEnum` | `StatusEnum` | Compartido |
| `StatusEnum` | `None, Empty, Waiting, Playing, SB, BB, Ante, Check, Call, Bet, Raise, AllIn, Fold, Win, Lose` (15 valores, mismo orden) | idéntico | idéntico | idéntico | Compartido |
| `dealHoles` | `List<STCardData>` (`Frameworks.Casino.STCardData`) | `List<STCardData>` | `List<STCardData>` | `List<STCardData>` | Compartido |
| `Controller` | `DWPokerHoldemApplication` (`Model.Controller`) | `DWPokerOmahaApplication` | `DWPokerAllInApplication` | `DWPokerTournamentApplication` | Compartido (tipo renombrado) |
| `IsEmpty` | `string.IsNullOrEmpty(userId)` | idéntico | idéntico | idéntico | Compartido |
| `IsMe` | compara `userId` con `DWGlobal.Instance.UserId` (`StringComparison.CurrentCultureIgnoreCase`) | idéntico | idéntico | idéntico | Compartido |
| `SeatView` | `DWPokerHoldemSeatView`, `Controller.View.Seats[seatNo - 1]` | `DWPokerOmahaSeatView` | `DWPokerAllInSeatView` | `DWPokerTournamentSeatView` | Compartido (tipo renombrado) |
| `SeatViewActive` | get/set sobre `SeatView.gameObject.activeSelf` | idéntico | idéntico | idéntico | Compartido |
| `PlayerView` | `DWPokerHoldemPlayerView`, `Controller.View.Players[seatNo - 1]` | `DWPokerOmahaPlayerView` | `DWPokerAllInPlayerView` | `DWPokerTournamentPlayerView` | Compartido (tipo renombrado) |
| `PlayerViewActive` | get/set sobre `PlayerView.gameObject.activeSelf` | idéntico | idéntico | idéntico | Compartido |
| `EnemyCardActive` | set → `PlayerView.ActiveEnemyCard = value` | idéntico | **AUSENTE** | idéntico | **Diferente: falta en All-In** |
| Constructor | `DWPokerHoldemSeatModel(DWPokerHoldemModel _model, int _seatId)`; `Model = _model; seatNo = _seatId;` | idéntico (tipos renombrados) | idéntico | idéntico | Compartido |
| `AddHole(STCardData holeCard)` | crea la lista si es `null` y hace `Add` | idéntico | idéntico | idéntico | Compartido |
| `ClearHoles()` | crea la lista si es `null` y hace `Clear` | idéntico | idéntico | idéntico | Compartido |
| `ToString()` | `"[{GetType().Name}] seatNo={seatNo}, userName={userId}, NickName={userName}, Chips={chips}, CallChips={callChips}, Balance={balance}"` | idéntico | idéntico | idéntico | Compartido |

**Conclusiones del punto 1.1 (resuelto):**

- **Omaha es estructuralmente idéntico a Hold'em**: el `diff` normalizado no muestra ninguna diferencia. Misma plantilla de clase, solo cambian los tipos `DWPokerOmahaModel` / `DWPokerOmahaApplication` / `DWPokerOmahaSeatView` / `DWPokerOmahaPlayerView`.
- **All-In es idéntico a Hold'em salvo una ausencia**: no tiene la propiedad `EnemyCardActive` (set de solo escritura que delega en `PlayerView.ActiveEnemyCard`). Todo lo demás —campos, `StatusEnum`, `AddHole`/`ClearHoles`, `ToString()`— es igual. (Nota: en una primera lectura pareció tenerla; el `diff` normalizado y `grep -c EnemyCardActive` = 0 en el archivo lo desmienten; el archivo en disco manda.)
- **Torneo es Hold'em más dos campos**: añade `bool sitOut` y `bool sitOutInHand` (ausente en mesa, ausente en mano). Todo lo demás es idéntico, con namespace `CodeLib.Controller.Lobby.Model.Model` y vistas en `CodeLib.Controller.Lobby.Model.View`.
- **Vistas asociadas confirmadas por nombre** en `types_CodeLib.txt`: `DWPokerOmahaHoleCardView`, `DWPokerOmahaPlayerView`, `DWPokerOmahaSeatView`; `DWPokerAllInHoleCardView`, `DWPokerAllInPlayerView`, `DWPokerAllInSeatView`; `DWPokerTournamentHoleCardView`, `DWPokerTournamentPlayerView`, `DWPokerTournamentSeatView`. El tipo de carta es `Frameworks.Casino.STCardData` en los cuatro modelos.

### 1.2. `DWPokerOmahaTableInfo`, `DWPokerAllInTableInfo` y `DWPokerTournamentTableInfo` — `Parse`

Fuente: `output/analysis/ilspy/decompiled/deep/DWListTableResponse.cs` (ya decompilado en el pase anterior; se releyeron las clases completas en este pase). Base común: `DWListTableResponse.DWTableInfo` con `TableId` (`int`), `TableName`, `TableNameAsKey`, `TablePassword`, `PlayingPlayerCount`, `MaxPlayerCount`, `IsPasswordRequired`, `ConnectionInfo` (`DWConnectionInfo`), `ServerId`, `IsForbid`, `LimitBuyIn` (`double`), `IsFull` (`PlayingPlayerCount >= MaxPlayerCount`), `IsFast`, `IsConnectionValid`; sus `Parse(string)` y `Parse(DWDataTableResponse)` virtuales **tienen cuerpo vacío** (no-op).

Formato CSV de `Parse(string)` (compartido por Hold'em, Omaha y Torneo): `TableId,TableName,MinBuy,MaxBuy,SmallBlind/BigBlind,PlayingPlayerCount/MaxPlayerCount,Host:Port:Zone,LimitBuyIn`, con `IsFast` si el nombre contiene `"FAST"`/`"fast"` (y se eliminan `"FAST"`/`"fast"`/`"-"` del nombre), `Ante = 0.0` fijo, y `SmartFoxConnectionInfo` construido del campo 6 (`Host` = parte 0, `Port` = parte 1, `Zone` = parte 2).

| Aspecto | `DWPokerHoldemTableInfo` | `DWPokerOmahaTableInfo` | `DWPokerAllInTableInfo` | `DWPokerTournamentTableInfo` |
|---|---|---|---|---|
| `MODEL_NAME` | `"DWPokerHoldemTableInfo"` | `"DWPokerOmahaTableInfo"` | `"DWPokerAllInTableInfo"` | `"DWPokerTournamentTableInfo"` |
| Propiedades propias | `MinBuy`, `MaxBuy`, `SmallBlind`, `BigBlind`, `Ante` (`double`) | `MinBuy`, `MaxBuy`, `SmallBlind`, `BigBlind`, `Ante` (`double`) | `BuyIn`, `SmallBlind`, `BigBlind`, `Ante` (`double`) — **sin `MinBuy`/`MaxBuy`** | `MinBuy`, `MaxBuy`, `SmallBlind`, `BigBlind`, `Ante` (`double`) |
| `Parse(string)` | Sí (override) | Sí (override) | **No: sin override** — hereda el no-op de la base | Sí (override) |
| `Parse(DWDataTableResponse)` | Sí (override); copia `TableNameAsKey = dData.TableNameAsKey` | Sí (override); **no copia `TableNameAsKey`** | **No** | **No: sin override** |
| `Version` en `Parse(string)` | `(SFSInterface)1` si `Zone == "holdempoker"`, si no `(SFSInterface)0` | Siempre `(SFSInterface)1` (sin comprobar la zona) | — (no parsea) | Siempre `(SFSInterface)1` |
| Guarda de longitud en `Parse(string)` | `if (array.Length > 6)` para el campo de conexión | `if (array.Length > 6)` | — | `if (array.Length <= 6) return;` antes del campo de conexión |
| `Print()` | `"[DWPokerHoldemTableInfo: {base.Print()}, MinBuy=…, MaxBuy=…, SmallBlind=…, BigBlind=…, Ante=…]"` | `"[DWPokerTableInfo: {base.Print()}, MinBuy=…, MaxBuy=…, SmallBlind=…, BigBlind=…, Ante=…]"` (etiqueta genérica, no dice Omaha) | `"[{0}: {base.Print()}, BuyIn={2}, SmallBlind={3}, BigBlind={4}, Ante={5}]"` (el `{0}` es `""`, cadena vacía) | `"[DWPokerTableInfo: {base.Print()}, MinBuy=…, MaxBuy=…, SmallBlind=…, BigBlind=…, Ante=…]"` |

**Consecuencia para la lectura de datos (importante):** `DWPokerAllInTableInfo` **nunca rellena sus campos desde la cadena CSV** de la lista de mesas: al no tener `Parse(string)` ni `Parse(DWDataTableResponse)`, hereda los dos no-op de `DWTableInfo`, así que `BuyIn`/`SmallBlind`/`BigBlind`/`Ante` y su `ConnectionInfo` quedan en valores por defecto (`0` / `null`) salvo que se asignen por otra vía no vista en este pase. En Omaha y Torneo el parseo sí funciona, con las diferencias menores de la tabla (zona y `TableNameAsKey`).

**Punto 1: RESUELTO** (modelos de asiento de Omaha, All-In y Torneo; `Parse` de Omaha, All-In y Torneo).

---
## 2. Puente DEX ↔ DLL y puertos locales

Método (corregido durante el pase): script Androguard `bridge_scan.py` sobre los 16 `classes*.dex` — barrido de cadenas (string ids), referencias a métodos/tipos y call sites por bytecode — y `callsites.py` con ventana de 40 instrucciones previas para los sitios de instanciación. Salida en `output/analysis/dex_bridge.txt` (12 815 líneas, 905 call sites) y `output/analysis/dex_callsites.txt` (18 call sites).

**Corrección metodológica registrada:** la primera versión del script dio 0 call sites porque usaba `DEX.get_methods()`, que devuelve `MethodIdItem` (sin código). La versión corregida itera `DEX.get_classes()` → `cls.get_methods()` (`EncodedMethod`, con `get_code()`), y el conteo pasó a 905. El 0 inicial era un falso negativo del script, no del DEX; se documenta para no repetirlo.

### 2.1. Barrido de cadenas en los 16 DEX: no hay puente literal

| Patrón buscado | Cadenas distintas | Hallazgo |
|---|---|---|
| `UnityPlayer` | 0 | Sin referencias |
| `com.unity3d` | 0 | Sin referencias |
| `libunity` / `libil2cpp` / `il2cpp` / `global-metadata` / `xamarin` | 0 | Sin referencias |
| `.dll` / `Assembly-CSharp` / `CodeLib` / `SmartFox2X` / `SmartFox` | 0 | Sin referencias (re-verificación del informe profundo, mismo resultado) |
| `DexClassLoader` / `PathClassLoader` / `RegisterNatives` | 0 | Sin referencias |
| `System.load` | 0 | Sin referencias (como cadena; ver `loadLibrary` abajo) |
| `loadLibrary` | 1 | Solo el nombre del método (ver §2.4) |
| `Unity` | 8 | Solo cadenas de un puente React Native–Unity (ver §2.3) |
| `mono` | 5 | Falsos positivos: una cadena JS larga que contiene `monoui` / `klasui`, y CSS de log; no es Mono/.NET |
| `Mono` | 22 | Falsos positivos similares (subcadenas en JS/CSS y nombres de fuentes); no es Mono/.NET |
| `native` | 36 | Mayoritariamente Netty (`netty-tcnative`, `netty-transport-native-epoll`) y `nativeLibraryDir` / `nativeController` de JS; sin JNI propio |
| `assets/` | 3 | `\.com/Wild/Webholdem/\w+/assets/internal/index\.js`, `.../assets/main/index\.js` y `assets/logback.xml` (rutas de assets, no DLLs) |
| `PokerX` | 4 | `PokerX`, `PokerX service`, `name=AutoStart PokerX`, `>>> phase 4: enabling PokerX module in LSPosed` |

**Conclusión §2.1:** no existe ninguna referencia literal en los DEX a `UnityPlayer`, a `com.unity3d`, a librerías Unity/IL2CPP/Mono, a cargadores de clases dinámicos ni a las DLLs de `assets/`. El puente DEX ↔ DLL **sigue sin confirmarse** por análisis estático; no hay un `UnityPlayerActivity`, ni `MainActivity` Unity, ni actividad que inicie el motor.

### 2.2. Actividades y servicios que inician el juego (manifiesto + DEX)

Del manifiesto (`output/analysis/manifest_aapt2.txt`) y del DEX:

| Componente | Tipo | Detalle |
|---|---|---|
| `com.example.hhpokerx.App` | `android.app.Application` | `onCreate()`, `runServiceWatcher()`, `getSelectedRoom()` / `setSelectedRoom(RoomItem)`, `memoryControl(Application)`, `OutOfMemoryException(Application)` |
| `com.example.hhpokerx.ui.login.LoginActivity` | activity | Pantalla de login |
| `com.example.hhpokerx.MainActivity` | activity (`AppCompatActivity`) | Actividad principal; **no** es `UnityPlayerActivity` |
| `com.example.hhpokerx.xp.suncity.WebViewSunCityActivity` | activity | `usesCleartextTraffic=true` |
| `com.example.hhpokerx.xp.qqpoker.WebViewQQPokerActivity` | activity | `usesCleartextTraffic=true` |
| `com.example.hhpokerx.service.MyService` | service (`android.app.Service`) | Ver §2.4; `MY_SERVICE`, `startDaemon(int)` |
| `com.example.hhpokerx.auto.BootReceiver` | receiver | Arranque automático |
| `com.example.hhpokerx.utils.xapk.InstallSessionResultActivity` | activity | Instalación de XAPK |

Las clases `*Main` (`HHMain`, `PPPMain`, `ClubGGMain`, `DDPokerMain`, `IdnPokerMain`, `QQMain`, `WPTMain`, etc.) **extienden `com.example.hhpokerx.xp.AppLoader`** y sus constructores reciben `(Application, XC_LoadPackage$LoadPackageParam)`; son puntos de entrada por plataforma, no actividades Unity. `AppLoader` a su vez expone `tryToLoadMemtrackLibraryWithoutRoot()`, `appPreLoad(...)` y `appPostLoad(...)`.

### 2.3. Las únicas cadenas "Unity": puente React Native, no el motor

Las 8 cadenas con `Unity` están solo en `classes.dex` (3 menciones a la librería):

- `UnitySendMessage`
- `com.azesmwayreactnativeunity.ReactNativeUnityViewManager`
- `com.azesmwayreactnativeunity.UnityPreloadModule`
- `com.azesmwayreactnativeunity.UPlayer`
- `'[PB] JS->Unity: {}'`, `'[PB] JS->Unity can't format json from object: {}'`, `'[PB] Unity->JS: {}'`, `'[PB] Unity->JS(preload): {}'`, `"[PB] Unity->JS: Can't format JSON object {}"`

Es decir, hay **nombres de la librería React Native–Unity de azesmway** (`ReactNativeUnityViewManager`, `UnityPreloadModule`, `UPlayer`) y mensajes de log `[PB] JS<->Unity`, pero **ninguna clase `com.unity3d.player.UnityPlayer` ni `libunity.so` en el DEX ni en `lib/`**. No se puede afirmar que el motor Unity se cargue desde Java; solo que existen esas cadenas de un puente JS↔Unity. Cómo se carga realmente la capa .NET (si es vía WebView/Cocos/React Native) **sigue abierto**.

### 2.4. Puertos locales — mapa cerrado (parcialmente, con valores concretos)

Call sites con la constante `int` que se pasa al constructor / `start`:

| Servidor local | Instanciado / iniciado desde | Puerto (constante en bytecode) | Host (bind) | Evidencia |
|---|---|---|---|---|
| `NetServerLocal` (Netty TCP, `BytesDecoder`/`BytesEncoder`, `MyServerHandler`) | `MyService.lambda$onCreate$1$com-example-hhpokerx-service-MyService()` → `new NetServerLocal(sget NetCommon.defaultPort)` | **17770** | (bind Netty; host no literal en el call site) | `NetCommon.defaultPort` es `public static int` con valor inicial **17770** (campo `init_value` del DEX, `<clinit>` vacío). `NetServerLocal` guarda el puerto en el campo `private final int port` |
| `WSSunCityServer` (java-websocket) | `WebViewSunCityActivity.lambda$onCreate$0()` → `new WSSunCityServer(5026)` | **5026** | `localhost` | `const-string v0, "SunCityWebView"` + `const/16 v2, 5026`; `start(I)` crea `new InetSocketAddress("localhost", port)` |
| `WSPppServer` | `PPPMain.<init>(Application, LoadPackageParam)` → `new InetSocketAddress(host, 16633)` → `new WSPppServer(addr, lo, pkgsLo, this)`; luego `setReuseAddr(true)` y `start()` | **16633** | host ofuscado (ver abajo) | `const/16 v1, 16633` antes de `InetSocketAddress.<init>(String, I)` |
| `WSClubGGServer` | `ClubGGMain.<init>` → `new InetSocketAddress(host, 16633)` | **16633** | host ofuscado | `const/16 v4, 16633` |
| `WSDDPokerServer` | `DDPokerMain.<init>` → `new InetSocketAddress(host, 16633)` | **16633** | host ofuscado | `const/16 v2, 16633` |
| `WSIdnPokerServer` | `IdnPokerMain.<init>` → `new InetSocketAddress(host, 16635)` | **16635** | host ofuscado | `const/16 v2, 16635` |
| `WSQQpokerServer` | `WSQQpokerServer.<init>(I)` → `start(I)` → `new InetSocketAddress("localhost", port)` | **No localizado** (el puerto llega como parámetro `I`; ningún `new WSQQpokerServer(int)` externo aparece en los 16 DEX) | `localhost` | Solo referencias internas a la propia clase; sitio de instanciación **no localizado** |
| `PPPGameConnector` | `PPPMain.<init>` → `new PPPGameConnector(18999, context, lo, pkgsLo)` | **18999** | n/a (conector, no servidor WS) | `const/16 v3, 18999` |
| `MyService.startDaemon(int)` | `MyService.lambda$onCreate$1...` y `MyService.onSharedPreferenceChanged(...)` | **Depende de ejecución** | n/a | El argumento viene de `SharedPreferences.getInt("daemon", <defecto>)` (clave `"daemon"`); el valor por defecto no es una constante legible en el call site. También se leen en el mismo flujo las claves `"cc_transfer_method"` (defecto `"0"`), `"use_proxy"`, `"show_traffic"` y `"show_ingame_balance"` |

**Matices que deja el bytecode:**

- Los hosts de `WSPppServer` / `WSClubGGServer` / `WSDDPokerServer` / `WSIdnPokerServer` **no son literales**: se obtienen con `Deobfuscator$app$Release.getString(long)` (ofuscación de cadenas "paranoid", `io.michaelrocks.paranoid`), con constantes `const-wide` como `-1587490406888532770`. Sin ejecutar el desofuscador no se puede saber si el host es `localhost`, `127.0.0.1` u otro; queda como **dependiente de ejecución** (no se ejecuta código en este laboratorio estático).
- `WSQQpokerServer` y `WSSunCityServer` sí atan a `"localhost"` explícito en su `start(I)`.
- `NetServerLocal.start()` crea el pipeline Netty con `bossGroup = new NioEventLoopGroup(1)`, `workerGroup`, `ServerBootstrap`, `NioServerSocketChannel` y los handlers `BytesDecoder` / `BytesEncoder` / `MyServerHandler` (`channelRead` despacha a la lista estática `handlers` vía `INetServerLocalHandler`).
- `MyService.lambda$onCreate$1` también ejecuta `ShellHelper.su()` antes de crear el servidor local, y registra el listener de preferencias; `onSharedPreferenceChanged` reconstruye `CCServerController` con `Utils.parseAndValidateSettings(config)` y `Rooms.getRoomById(currentRoomNum)` cuando cambia la configuración guardada.

**Punto del mapa de puertos: PARCIALMENTE RESUELTO** — 6 puertos concretos confirmados (`17770`, `5026`, `16633` ×3 servidores, `16635`, `18999` conector); quedan abiertos el puerto de `WSQQpokerServer`, el host ofuscado de los 4 servidores `16633`/`16635` y el puerto de `startDaemon` (preferencias en ejecución).

### 2.5. Carga de librerías nativas y Ghidra sobre `libmemtrack.so`

Sitios `loadLibrary` encontrados en el DEX (método `System.loadLibrary` / `Runtime.loadLibrary`, argumento en registro):

| Llamante | Contexto |
|---|---|
| `AppLoader.tryToLoadMemtrackLibraryWithoutRoot()` | `Runtime.loadLibrary(String)`; la cadena viene de `Deobfuscator.getString(const-wide -1587268863885470498)` → nombre de librería ofuscado, no recuperable estáticamente |
| `WSDDPokerServer$1.<init>` | `System.loadLibrary(String)` |
| `xp/mod$2.beforeHookedMethod(...)` | `System.loadLibrary(String)` |
| `WSQQpokerServer.-$$Nest$smisWsPathAllowed(String)` | `System.loadLibrary(String)` |
| `Netty NativeLibraryLoader.load(String, ClassLoader)` | Carga de `netty-tcnative` (librería de Netty, no del juego) |

No hay `DexClassLoader` / `PathClassLoader` ni `RegisterNatives` como referencias en el DEX.

**Ghidra 12.2 headless sobre `lib/arm64-v8a/libmemtrack.so` (único `.so`, 6,0 MB, ELF 64-bit ARM aarch64, stripped, BuildID `f975baae1bb1d2b47efb99abc7b0f40ac930c59e`):**

- `readelf --dyn-syms`: 5 221 entradas. `nm -D`: miles de símbolos `.datadiv_decode<numero>` (tablas internas) más operadores C++ (`_Znwm`, `_ZdlPv`, `_ZdaPv`, ...).
- **Único punto de entrada JNI: `JNI_OnLoad` en `0xb9f2c` (símbolo `T`). No hay ningún símbolo `Java_*` exportado** — es decir, no hay métodos JNI estáticos; cualquier registro de métodos nativos tendría que hacerse dinámicamente dentro de `JNI_OnLoad` vía `RegisterNatives`.
- `strings` (24 882 líneas): `JNI_OnLoad`, `/libart.so`, `libc.so`, `libdl.so`, `liblog.so`, `libm.so`, `libmemtrack.so`, `libcocos2djs.so`, `/system/lib64/liblzma.so`, `clock_gettime(CLOCK_MONOTONIC) failed`, `"communityRules"`. **Sin** `libunity`, `il2cpp`, `mono`, `dotnet` ni `.dll`.
- Análisis Ghidra headless: proyecto `Memtrack` en `output/analysis/ghidra_proj/`, script `DumpJniOnLoad` (decompila `JNI_OnLoad` y vuelca sus llamadas y los símbolos `Java_*`/`RegisterNatives`); resultado en `output/analysis/ghidra_memtrack.txt`. Análisis completado en 254 s (EXIT=0): **4 029 funciones** tras el análisis; `JNI_OnLoad` en `0x1b9f2c`, tamaño 372 bytes, **llama solo a `FUN_001b9d60`** (con `param_1`, el `JavaVM*`) y retorna `0x10006` (`JNI_VERSION_1_6`). El decompilado muestra flujo de control ofuscado (predicados opacos con constantes mágicas, p. ej. `-0x1dab8a68`, `-0x5fbd1060`), así que qué registra `FUN_001b9d60` no se pudo determinar en este pase sin decompilarla a su vez. **Sin símbolos `Java_*` ni `RegisterNatives`** en la tabla de símbolos del programa.

**Conclusión §2.5:** `libmemtrack.so` no aporta un puente DEX→DLL: no exporta métodos `Java_*`, no menciona Unity/IL2CPP/Mono/.NET, y su única entrada JNI es `JNI_OnLoad`. El nombre sugiere seguimiento de memoria, no carga de la capa .NET.

**Punto del puente DEX ↔ DLL: SIGUE ABIERTO** (sin referencia literal en DEX, sin `UnityPlayer`, sin `DexClassLoader`, sin JNI estático en el único `.so`); lo que sí se cerró es el mapa de puertos y los sitios de instanciación.

---
## 3. Diseño y base del mock local en laboratorio

Archivos en `~/workspace/apk_lab/mock/`: `mock_sfs.py`, `mock_lobby_ws.py`, `README.md`. Ambos solo stdlib de Python 3, solo loopback (`127.0.0.1`; cualquier otro `--host` es rechazado con error), sin dependencias nuevas, sin cuentas reales, sin ejecutar el APK ni las DLLs.

### 3.1. `mock_sfs.py` — SmartFox 2X lógico en `127.0.0.1:9339`

- Transporte: TCP, un hilo por conexión (`ThreadedTCPServer`), framing **JSON por línea** (un objeto JSON por `\n`).
- Al conectar, el servidor envía `{"event":"handshake","cmd":"handshake","sessionToken":"mock-session-0001","data":{...,"apiVersion":"1.7.5",...}}`.
- Comandos del cliente: `{"cmd":"login","zone":"BasicExample","name":...,"pass":...}` → `{"event":"login","zone":...,"user":{...}}`; `{"cmd":"joinRoom","room":"MockRoom"}` → `{"event":"roomJoin","room":{id:1,name:"MockRoom",...}}` seguido de `{"event":"userEnterRoom","roomId":1,"user":{id:2,name:"mock_peer"}}`; `{"cmd":"extension","c":"joinRoomByTableId","p":{"tableId":101},"r":1}` → `{"event":"extensionResponse","cmd":...,"params":{"errorCode":0,"errorMessage":"","tableId":101,"roomId":1},"sourceRoom":1,"room":1,"packetId":N,"c":...,"p":...,"r":1}`; `{"cmd":"logout"}` → `logout`; `{"cmd":"ping"}` → `pingPong`.
- **Límite honesto (documentado en el propio archivo):** no emula el protocolo binario real SFS2X (`SFSObject.ToBinary` / `NewFromBinaryData`, codec de `BitSwarmClient.OnPacketWrite`, BlueBox/HTTP, criptografía de protocolo). El cliente real SFS2X v1.7.5 no habla directamente con este mock sin un adaptador de framing; el mock verifica la secuencia lógica de eventos y las claves `c`/`p`/`r` que el código espera.

### 3.2. `mock_lobby_ws.py` — Lobby WebSocket en `ws://127.0.0.1:8080/dwLobby/`

- WebSocket RFC 6455 implementado a mano con stdlib (`Sec-WebSocket-Accept` con SHA-1 + GUID, frames con máscara del cliente, ping→pong, close).
- `#handshake` (`{"event":"#handshake","data":{"authToken":""},"cid":1}`) → `{"event":"login","data":{"userId":"mock_user","sessionId":"mock-session-0001"}}`.
- `rpc` con `data.c == "lobby.servers"` → `{"event":"rpc","data":{"c":"lobby.servers","servers":[{"serverId":1,"host":"127.0.0.1","port":9339,"zone":"BasicExample","version":1}]}}` (esquema `SmartFoxConnectionInfo`).
- `rpc` con `data.c == "lobby.tables"` → 2 mesas ficticias (`tableId` 101 Hold'em y 102 Omaha, con `playersCount`, `maxPlayerCount`, `serverId`, `minBuy`/`maxBuy`, `smallBlind`/`bigBlind`).
- Mensaje `"#1"` ignorado, como hace `OnMessageReceived`.
- **Límite honesto:** el esquema JSON exacto de `lobby.servers`/`lobby.tables` del servidor real no se pudo confirmar por estático (el decompilado lee con `JsonMapper.ToObject`/`GetString` sin exponer el esquema literal); el usado es una aproximación coherente con `DWTableInfo` y `SmartFoxConnectionInfo`.

### 3.3. Prueba de humo (solo local, 2026-11-30)

Comando: `python3 /tmp/smoke_mock.py` (arranca ambos mocks como subprocesos, ejecuta los clientes de verificación del README y los detiene). Resultado:

```
== SFS mock (127.0.0.1:9339) ==
  OK handshake: event='handshake' keys=['cmd', 'data', 'event', 'sessionToken']
  OK login: event='login' keys=['data', 'event', 'user', 'zone']
  OK roomJoin: event='roomJoin' keys=['event', 'room']
  OK userEnterRoom: event='userEnterRoom' keys=['event', 'roomId', 'user']
  OK extensionResponse: event='extensionResponse' keys=['c', 'cmd', 'event', 'p', 'packetId', 'params', 'r', 'room', 'sourceRoom']
  OK logout: event='logout' keys=['event', 'zone']
  OK extensionResponse: c/p/r + packetId presentes, errorCode=0
== Lobby WS mock (ws://127.0.0.1:8080/dwLobby/) ==
  OK handshake HTTP 101 Switching Protocols
  OK login: {'userId': 'mock_user', 'sessionId': 'mock-session-0001', 'authToken': ''}
  OK lobby.servers: {'serverId': 1, 'host': '127.0.0.1', 'port': 9339, 'zone': 'BasicExample', 'version': 1}
  OK lobby.tables: 2 mesas, primera tableId=101

SMOKE TEST: SFS=OK LOBBY=OK
mock detenido: mock_sfs.py (exit=-15)
mock detenido: mock_lobby_ws.py (exit=-15)
```

(Los `exit=-15` son el `SIGTERM` con el que el propio test detiene los mocks al final; no es un fallo.) Los fallbacks literales del código (`ws://103.249.162.223:8080/dwLobby/`, `ws://live.lobbyplay.com:8080/dwLobby/`) no se usaron ni se contactaron en ningún momento.

**Punto 3: ENTREGADO** (mocks creados, verificados en local, documentados con sus límites).

---
## 4. Mapa consolidado actualizado

Actualización de la tabla del Bloque 4 del informe profundo (7 puntos pendientes):

| Punto pendiente (informe profundo) | Estado ahora | Evidencia nueva |
|---|---|---|
| Campos de asiento/carta de Omaha y All-In (`DWPokerOmahaSeatModel`, `DWPokerAllInSeatModel`) | **RESUELTO** | §1.1: Omaha idéntico a Hold'em; All-In idéntico salvo que le falta `EnemyCardActive`. Archivos nuevos en `deep/` |
| Campos `Parse` exactos de `DWPokerOmahaTableInfo` / `DWPokerAllInTableInfo` | **RESUELTO** | §1.2: Omaha `Parse(string)` y `Parse(DWDataTableResponse)` desglosados (Version siempre 1; no copia `TableNameAsKey`); All-In **sin ningún `Parse`** (hereda los no-op de la base); Torneo `Parse(string)` con guarda `array.Length <= 6` y sin `Parse(DWDataTableResponse)` |
| `IsConnectionLost` / `IsLoggedIn` / `RoomID` en `DWGlobal` | **Sigue abierto** | No se re-verificó en este pase (no era parte de los 4 puntos pedidos); sigue vigente lo del informe profundo: no aparecen en `Dewa_DWGlobal.cs` y el estado vive en `SmartfoxConnector` |
| Mapa puerto → servidor local (qué puerto usa cada `WS*Server` / `NetServerLocal`) | **PARCIALMENTE RESUELTO** | §2.4: confirmados `17770` (NetServerLocal), `5026` (SunCity), `16633` (PPP, ClubGG, DDPoker), `16635` (IDN), `18999` (PPPGameConnector). Abiertos: puerto de `WSQQpokerServer`, hosts ofuscados de `16633`/`16635`, puerto de `startDaemon` (preferencias) |
| Puente DEX ↔ DLL (cómo la capa Java invoca la capa .NET) | **SIGUE ABIERTO** | §2.1–§2.3, §2.5: 0 referencias literales en los 16 DEX; sin `UnityPlayer`/`com.unity3d`/`DexClassLoader`; único `.so` sin exports `Java_*` ni menciones Unity/.NET. Solo hay cadenas de un puente React Native–Unity y `libcocos2djs.so` como nombre en strings del `.so` |
| Hosts de producción reales de SmartFox / API | **SIGUE ABIERTO** | Por diseño: llegan en tiempo de ejecución desde respuestas de servidor; solo hay defaults (`127.0.0.1:9339`/`BasicExample`) y fallbacks literales. Los mocks locales no los necesitan ni los contactan |
| Comportamiento en ejecución (tráfico real, handshake real, valores de `SFSObject` en vivo) | **PARCIALMENTE RESUELTO (en laboratorio)** | §3: mocks locales verificados con smoke test; el flujo lógico de eventos es observable sin servidores reales. Sigue sin haber tráfico real del cliente SFS2X (requeriría adaptador de framing binario) |

### 4.1. Hallazgos de seguridad estática (documentados para revisión en laboratorio)

Confirmados de nuevo en este pase (con archivo y nombre exacto; son hallazgos de auditoría, no instrucciones de uso):

| Hallazgo | Ubicación exacta |
|---|---|
| `SmartfoxConnector.Login(string name, string pass, string zone, object data)` registra nombre y contraseña en claro en `Debug.Log`: `$"[...] Login: name={name}, pass={pass}, zone={zone}"` | `output/analysis/ilspy/decompiled/SmartfoxConnector_IDN.cs` (informe profundo §1.3) |
| `ChangeServerYield` registra `host`, `port`, `zone`, `userName` y `token` en `Debug.Log` | `SmartfoxConnector_IDN.cs` (§1.3) |
| Manifiesto: `usesCleartextTraffic=true` a nivel de aplicación y en `WebViewSunCityActivity` y `WebViewQQPokerActivity`; no existe `network_security_config` (sin `res/xml/`) | `AndroidManifest.xml` / `output/analysis/manifest_aapt2.txt` (líneas 53, 56, 73, 77) |
| Manifiesto: `allowBackup=true` | `manifest_aapt2.txt` línea 53 |
| Manifiesto: `xposedmodule = true`, `xposeddescription = "Poker game helper"` | `manifest_aapt2.txt` líneas 82–85 |
| `MyService.lambda$onCreate$1` ejecuta `ShellHelper.su()` antes de levantar `NetServerLocal` | `output/analysis/dex_callsites.txt` (call site de `NetServerLocal.<init>`) |
| Cadenas ofuscadas con `Deobfuscator$app$Release.getString(long)` (`io.michaelrocks.paranoid`) para hosts de los servidores WS y para el nombre de la librería nativa en `AppLoader.tryToLoadMemtrackLibraryWithoutRoot()` | `dex_callsites.txt`, `dex_bridge.txt` (p. ej. `const-wide -1587490406888532770`) |
| `libmemtrack.so` es un binario stripped de 6,0 MB con miles de símbolos `.datadiv_decode*` y un solo `JNI_OnLoad`; no hay forma estática de saber qué registra en JNI sin decompilarlo (ver §2.5) | `unpacked/lib/arm64-v8a/libmemtrack.so` |

### 4.2. Siguientes pasos concretos (laboratorio, sin servidores reales ni cuentas reales)

1. **Adaptador de framing binario SFS2X** (el paso que falta para conectar un cliente real al mock): implementar en Python la serialización `SFSObject.ToBinary` / `NewFromBinaryData` (tipos `SFSDataType`, 21 valores) y el codec de `BitSwarmClient` a partir de `deep/SFSObject.cs` y `BitSwarmClient.cs`, para que el mock hable el protocolo de verdad en vez de JSON por línea.
2. **Cerrar los puertos/hosts abiertos**: desofuscar estáticamente las cadenas `Deobfuscator.getString(long)` solo si se encuentra el algoritmo en el DEX (sin ejecutar código del APK); si no, documentar que requieren ejecución controlada. Lo mismo para el puerto de `WSQQpokerServer` y el valor por defecto de la preferencia `"daemon"`.
3. **Re-verificación pendiente**: exportar `CodeLib.dll` + `Assembly-CSharpIDN.dll` completos con `ilspycmd -p` y buscar `IsConnectionLost` / `IsLoggedIn` / `RoomID` en todas las DLLs, para cerrar el tercer punto de la tabla con evidencia de ausencia global (no solo en `DWGlobal`).
4. **Verificar en el mock los hallazgos de seguridad**: p. ej., comprobar que el flujo de login del mock nunca registra credenciales (el mock no valida ni guarda `pass`), y documentar que el cliente real sí lo hace en `Debug.Log`.

---

*Fin del addendum. Todos los nombres, firmas, puertos y valores citados proceden de los archivos decompilados y del bytecode listados en cada sección; lo no localizado se marca explícitamente como tal. Los mocks son aproximaciones lógicas documentadas, no servidores reales.*
