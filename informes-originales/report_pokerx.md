# Informe técnico — Análisis estático acotado del APK PokerX

**Archivo:** `PokerX_v1.0.0030.apk`
**Fecha del análisis:** 2026-11-30
**Alcance:** solo lo permitido por Hugo — `AndroidManifest.xml`, `classes.dex`–`classes16.dex`, `assets/SmartFox2XIDN.dll`, `assets/Assembly-CSharpGG.dll`, `assets/Assembly-CSharpIDN.dll`, `assets/Assembly-CSharpQQ.dll`, `assets/CodeLib.dll` y `CodeLib.pdb`.
**Fuera de alcance (no abierto, no analizado, no reportado en detalle):** `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js`, `InternalIndex.js` y cualquier otro archivo fuera de la lista permitida.
**Método:** solo análisis estático. No se instaló ni se ejecutó el APK, ni DLLs, ni `.so`, ni `.js`.

**Rutas de trabajo:**
- APK: `~/workspace/apk_lab/apk_raw/PokerX_v1.0.0030.apk` (71,6 MB)
- Desempaquetado: `~/workspace/apk_lab/unpacked/` (1.092 archivos)
- Herramientas: `~/workspace/apk_lab/tools/`
- Artefactos de este análisis: `~/workspace/apk_lab/output/analysis/` (manifiesto, listas de clases/tipos, decompilaciones ilspycmd)
- Estado de herramientas (sesión previa): `~/workspace/apk_lab/output/tools_status.md`

---

## Resumen ejecutivo

1. **No es un build Unity IL2CPP estándar.** No hay `libil2cpp.so`, no hay `libunity.so`, no hay `global-metadata.dat` y no hay `assets/bin/Data/`. En `lib/` solo está `libmemtrack.so` por arquitectura. Por eso **Il2CppDumper no aplica** en este caso (ver §1).
2. **La app Java/Kotlin es un contenedor/host, no el cliente de póker en sí.** Paquete `com.example.hhpoker`, versión `1.0.0030` (versionCode `100030`). Arranca en `LoginActivity`, tiene `MainActivity`, un servicio en primer plano `MyService` (exportado) y actividades WebView por plataforma (QQPoker, SunCity, PokerKlas). Los dex contienen 49.325 clases; 1.026 son de `com.example.hhpokerx`, organizadas sobre todo en `xp/*` (un módulo `*Main` + `*BroadcastReceiver` + servidor WebSocket local `WS*Server` por cada plataforma de póker).
3. **El cliente de juego real vive en las DLLs .NET de `assets/`.** Son ensamblados Mono/.NET legibles, **no ofuscados**: `CodeLib.dll` (cliente Dewa/IDN, 1.511 tipos), `Assembly-CSharpIDN.dll` (2.601 tipos), `Assembly-CSharpGG.dll` (3.924 tipos, cliente Malibu/GGPoker), `Assembly-CSharpQQ.dll` (614 tipos, Go-Stop) y la librería compartida `SmartFox2XIDN.dll` (372 tipos, cliente SmartFoxServer 2X, versión 1.7.5).
4. **SmartFox es el corazón de la comunicación de juego en la variante IDN/Dewa.** `Sfs2X.SmartFox` gestiona conexión (TCP / WebSocket / UDP / BlueBox HTTP), `SFSObject`/`SFSArray` serializan los mensajes (binario o JSON), `SystemController` despacha eventos (`LOGIN`, `ROOM_JOIN`, `USER_ENTER_ROOM`, `EXTENSION_RESPONSE`, etc.) y `SFSRoomManager`/`SFSUserManager` mantienen el estado de salas y usuarios. Encima, `SmartfoxConnector` (IDN) expone host/puerto/zona y delegados de conexión/login/sala, y `CodeLib` añade `SmartFoxServerInfo{Host, Port, Zone}`, `DWGlobal` (singleton de sesión) y controladores de lobby por juego (`*LobbyNetworkSFS1X/2X`).
5. **No se verificó un cargador directo DEX → DLL.** En los 16 dex no hay ninguna referencia de cadena a `Assembly-CSharp`, `CodeLib`, `SmartFox2X` ni `.dll`. Las DLLs están empaquetadas en `assets/`, pero el mecanismo por el que se cargan o se usan en tiempo de ejecución **no quedó verificado** en este análisis estático (ver §6, limitaciones).
6. **No se encontró ningún host de producción hardcodeado en las muestras decompiladas.** Los valores por defecto son locales (`127.0.0.1:9339`, zona `BasicExample`). Los endpoints de servidor (`SmartFoxServerInfo`, `GameServerInfo`) son estructuras que se rellenan en tiempo de ejecución (desde configuración / `DWAssetLoaderManager.NetworkSettings` / `APIDomains`).

---

## 1. Estado y utilidad práctica de cada herramienta en este caso

| Herramienta | Versión / ruta | Estado en este caso | Utilidad real aquí |
|---|---|---|---|
| OpenJDK | 25.0.5.1 (por defecto), 21.0.13.1 también instalado — `/usr/lib/jvm/` | ✅ Funciona | Necesario para JADX y Ghidra 12.2 (que exige JDK 25). |
| JADX | 1.5.7 — `~/workspace/apk_lab/tools/jadx/bin/jadx` | ⚠️ Funciona en pruebas pequeñas, **no práctico en este APK** | `--version`/`--help` OK; descompiló un `hello.jar` de prueba en la sesión de preparación. En este APK (71,6 MB, 16 dex, 49.325 clases) cada intento `--single-class` (p. ej. `com.example.hhpokerx.App`, con `-r`) superó el timeout de 120 s, salida 124, 0 bytes. Se canceló el trabajo. En esta VM (1,5 CPU compartida, ~6 GB RAM) JADX no es viable para decompilar este APK completo; el fallback fue Androguard. |
| Androguard | 4.1.4 — `~/workspace/apk_lab/tools/venv-androguard/bin/python` (venv, no pip del sistema) | ✅ Funciona, la más útil para DEX | Escaneo completo de los 16 dex en ~30 s: 49.325 clases, paquetes, clases `hhpokerx` (1.026), métodos/campos de las 6 clases clave de arranque (6/6 encontradas). La API `DEX` necesita bytes (`DEX(open(f,'rb').read())`), no la ruta. |
| aapt2 | 2.19-debian — `/usr/bin/aapt2` | ✅ Funciona | `aapt2 dump xmltree <apk> --file AndroidManifest.xml` → manifiesto completo en 159 líneas. Nota: `tools_status.md` decía que aapt2 no estaba instalado; en esta sesión sí estaba y funcionó. |
| apktool | 2.7.0-dirty — `/usr/bin/apktool` | ✅ Disponible, no necesario | No hizo falta: aapt2 bastó para el manifiesto. No se usó `apktool d`. |
| ilspycmd | **8.2.0.7535** — `~/.dotnet/tools/ilspycmd` | ✅ Funciona (con trabajo previo) | La herramienta clave para las DLLs. Ver instalación abajo. Listó y decompiló tipos de las 5 DLLs a C# legible. |
| dotnet SDK / runtime | SDK **8.0.134**, runtime 8.0.34 — `/usr/lib/dotnet` | ✅ Funciona | Necesario para ilspycmd. Al inicio solo había runtime 8.0.34, sin SDK. |
| dnfile / pefile | dnfile **0.18.0**, pefile — venv `/tmp/dnvenv` | ✅ Funciona | Conteo de `TypeDef`/`MethodDef`/`Field` y namespaces por DLL, antes de ilspycmd. API: usar `row.TypeNamespace` / `row.TypeName` (no `row.Namespace`). |
| Ghidra | 12.2 — `~/workspace/apk_lab/tools/ghidra/ghidra_12.2_PUBLIC/` | ✅ Verificado en preparación, **alcance mínimo aquí** | `analyzeHeadless --help` e importación de prueba (`/bin/true`) OK en la sesión previa. En este caso solo era relevante para `libmemtrack.so`; se hizo solo una comprobación rápida con `file`/`readelf`/`strings` (ver §5.4). No se hizo análisis profundo con Ghidra. |
| Il2CppDumper | 6.7.46 — `~/workspace/apk_lab/tools/il2cppdumper/Il2CppDumper.dll` | ✅ Arranca, **no aplica** | Con `DOTNET_ROLL_FORWARD=LatestMajor dotnet Il2CppDumper.dll` imprime el uso y sale 0. No se ejecutó sobre el APK porque no existe `libil2cpp.so` ni `global-metadata.dat`. Forzarlo sería un error. |

### 1.1 Instalación de ilspycmd (lo que pidió Hugo)

1. **SDK:** al inicio solo había dotnet-runtime 8.0.34, sin SDK (`dotnet --list-sdks` vacío). Se instaló con apt:
   `apt-get install -y dotnet-sdk-8.0` → SDK **8.0.134** (`dotnet --list-sdks` → `8.0.134 [/usr/lib/dotnet/sdk]`).
2. **Primer intento (falla documentada):** `dotnet tool install -g ilspycmd` (última versión) falló:
   > `The settings file in the tool's NuGet package is invalid: Format version is higher than supported. This tool may not be supported in this SDK version. Update your SDK.`
   > `Tool 'ilspycmd' failed to install.`
3. **Versión fijada (éxito):** `dotnet tool install -g ilspycmd --version 8.2.0.7535` → `Tool 'ilspycmd' (version '8.2.0.7535') was successfully installed.`
4. **Runtime (segundo obstáculo):** ilspycmd 8.2 exige .NET **6.0.0**; solo estaba 8.0.34:
   > `You must install or update .NET to run this application. Framework: 'Microsoft.NETCore.App', version '6.0.0'`
   Solución sin instalar .NET 6 (no está en apt de Ubuntu 24.04): roll-forward:
   `DOTNET_ROLL_FORWARD=LatestMajor ilspycmd --help` → funciona.
   Verificación: `ilspycmd --version` → `ilspycmd: 8.2.0.7535 / ICSharpCode.Decompiler: 8.2.0.7535`.
   PATH usado: `export PATH="$PATH:$HOME/.dotnet/tools"` y `export DOTNET_ROLL_FORWARD=LatestMajor`.
5. **PDB:** el flag correcto es `--use-varnames-from-pdb` (no `--usepdb`, que da `Unrecognized option '--usepdb'`). Con el flag correcto, `ilspycmd --use-varnames-from-pdb -t Dewa.DWGlobal CodeLib.dll` terminó con exit 0 (579 líneas) y el diff contra la decompilación sin PDB fue de solo **8 líneas**: el PDB se carga y es compatible, pero **casi no aporta nombres de variables nuevos**. Su valor principal es el inventario de archivos fuente (ver §4.3).

### Comandos usados (resumen)

```bash
# Manifiesto
aapt2 dump xmltree ~/workspace/apk_lab/apk_raw/PokerX_v1.0.0030.apk --file AndroidManifest.xml
# DEX (Androguard, venv)
~/workspace/apk_lab/tools/venv-androguard/bin/python /tmp/dex_scan2.py
~/workspace/apk_lab/tools/venv-androguard/bin/python /tmp/key_classes.py
# DLLs (dnfile)
 /tmp/dnvenv/bin/python /tmp/dn_scan3.py
# DLLs (ilspycmd, con roll-forward)
export PATH="$PATH:$HOME/.dotnet/tools"; export DOTNET_ROLL_FORWARD=LatestMajor
ilspycmd -l c <dll>                                   # listar clases
ilspycmd -t <Tipo.Completo> <dll>                     # decompilar un tipo
ilspycmd --use-varnames-from-pdb -t Dewa.DWGlobal CodeLib.dll
# .so (solo lectura)
file lib/arm64-v8a/libmemtrack.so; readelf -h -d lib/arm64-v8a/libmemtrack.so; strings lib/arm64-v8a/libmemtrack.so
```

---

## 2. Mapa de arquitectura

```
[Android OS / ART]
  LoginActivity (LAUNCHER, exportada)
    -> MainActivity + HomeViewModel
    -> App (Application: com.example.hhpokerx.App)
         -> watcher de servicio -> MyService (foreground, exportado)
              -> NetServerLocal (Netty) + CCServerController + Daemon
              -> ShellHelper, Overlay, useProxy
         -> selectedRoom (RoomItem), DbgWSClient / DbgWSServer, LogsServer
  WebView por plataforma (no exportadas)
    WebViewQQPokerActivity, WebViewSunCityActivity, WebViewPokerKlasActivity
    (+ JSInterface, LocalSocks5AuthForwarder en varias)
  xp/*Main por plataforma (cada una: *Main + *BroadcastReceiver + WS*Server local)
    PPP, XPoker, QQPoker/QQPoker2, SunCity, PokerKlas, WPT, KKPoker,
    WePoker/WePokerClub, PokerKing, PokerBoss, Spartan, Suprema, SwC, ...
         |
         |  SIN VERIFICAR: no hay evidencia en los dex de un cargador
         |  de las DLLs de assets/ (0 referencias a .dll / CodeLib /
         |  SmartFox2X en cadenas de los dex). Ver §3.4.
         v
[Cliente de juego .NET / Unity-Mono, en assets/ — NO IL2CPP]
  Assembly-CSharpIDN.dll + CodeLib.dll        (cliente Dewa / IDN)
    SmartfoxConnector (127.0.0.1:9339, zona BasicExample)
      -> SmartFox.V2X.SmartFox2XInterface -> Sfs2X.SmartFox 1.7.5
           -> BitSwarmClient (TCP / WebSocket / UDP / BlueBox HTTP)
           -> SFSProtocolCodec / WSProtocolCodec
                (SFSObject / SFSArray, binario o JSON)
           -> SystemController / ExtensionController
                -> SFSEvent -> SFSRoomManager / SFSUserManager
      -> SmartFoxController (abstracto) -> *LobbyNetworkSFS1X/2X por juego
      -> DWGlobal (singleton de sesión) / DWSettings (PlayerPrefs)
      -> SmartFoxServerInfo {Host, Port, Zone}
      -> WebSocketController -> WebSocketConnector (API WebSocket paralela)
  Assembly-CSharpGG.dll                        (cliente Malibu / GGPoker)
    SocketConnector (MonoBehaviour)
      -> MalibuTcpSocket / MalibuTcpSslSocket / MalibuWebSocket
      -> ProtocolDispatcher / ProtocolPackage (correlación con Lua)
  Assembly-CSharpQQ.dll                        (Go-Stop)
    GostopCommands.*Strategy (patrón comando/estrategia)
  SmartFox2XIDN.dll                            (librería SFS2X compartida)
[Servidor — rellenado en tiempo de ejecución, no hardcodeado]
  SmartFoxServerInfo.Host:Port/Zone
  GameServerInfo {Address, Port, IsSecured}
  APIDomains (DWAssetLoaderManager.NetworkSettings.listWebServerUrl)
```

**Aclaración central:** a pesar de llamarse “APK de Unity”, en este paquete **no hay motor Unity nativo**: no hay `libunity.so`, no hay `libil2cpp.so`, no hay `global-metadata.dat` ni `assets/bin/Data/`. El código Unity está presente como ensamblados Mono/.NET en `assets/`. La única librería nativa es `libmemtrack.so` (ver §5.4).

---

## 3. Manifiesto y capa Android (punto 1 de Hugo)

### 3.1 Manifiesto — datos base

- **Paquete:** `com.example.hhpoker`
- **Versión:** `versionCode=100030`, `versionName="1.0.0030"`
- **SDK:** `compileSdkVersion=34` (Android 14), `minSdkVersion=28`, `targetSdkVersion=28`
- **Aplicación:** `android:name="com.example.hhpokerx.App"`, `allowBackup=true`, `supportsRtl=true`, `extractNativeLibs=false`, `usesCleartextTraffic=true`, `appComponentFactory="androidx.core.app.CoreComponentFactory"`, `roundIcon` / `icon` `@0x7f0800db`, `theme` `@0x7f130257`
- **Archivo:** `~/workspace/apk_lab/unpacked/AndroidManifest.xml` (12 KB, binario) — volcado completo en `~/workspace/apk_lab/output/analysis/manifest_aapt2.txt` (159 líneas).

### 3.2 Permisos (13 + 1 propio)

| Permiso | Nota |
|---|---|
| `INTERNET` | Red general |
| `ACCESS_NETWORK_STATE` | Estado de red |
| `ACCESS_FINE_LOCATION` | GPS preciso (coherente con `hookGps`/`hookLocation` en `HHMain`) |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Almacenamiento |
| `FOREGROUND_SERVICE` | Para `MyService` |
| `READ_PHONE_STATE` | Estado del teléfono / identidad del dispositivo |
| `CAMERA` | Cámara (+ `uses-feature android.hardware.camera` y `camera.autofocus`) |
| `RECEIVE_BOOT_COMPLETED` | Arranque en boot (`BootReceiver`) |
| `SYSTEM_ALERT_WINDOW` | Ventanas sobre otras apps (overlay) |
| `QUERY_ALL_PACKAGES` | Enumerar paquetes instalados |
| `REQUEST_INSTALL_PACKAGES` | Instalar paquetes |
| `DUMP` | Permiso de sistema (también lo usa `ProfileInstallReceiver`) |
| `com.example.hhpoker.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Permiso propio, `protectionLevel=0x00000002` (signature) |

**Seguridad de red:** `usesCleartextTraffic=true` a nivel de aplicación y también en `WebViewSunCityActivity` y `WebViewQQPokerActivity`. No se encontró ningún archivo `network_security_config` en `res/` (no existe `res/xml/`). Es decir: el tráfico en claro está permitido por manifiesto, sin una política de red propia que lo restrinja.

### 3.3 Componentes

**Actividades (7):**
- `com.example.hhpokerx.ui.login.LoginActivity` — **MAIN / LAUNCHER, `exported=true`** (única exportada de arranque)
- `com.example.hhpokerx.MainActivity` — `exported=false`
- `com.example.hhpokerx.xp.suncity.WebViewSunCityActivity` — `exported=false`, `usesCleartextTraffic=true`
- `com.example.hhpokerx.xp.qqpoker.WebViewQQPokerActivity` — `exported=false`, `usesCleartextTraffic=true`
- `com.example.hhpokerx.xp.pokerklass.WebViewPokerKlasActivity` — `exported=false`
- `com.example.hhpokerx.utils.xapk.InstallSessionResultActivity` — `exported=false`
- `com.nabinbhandari.android.permissions.PermissionsActivity` — librería de permisos

**Servicios (1):**
- `com.example.hhpokerx.service.MyService` — `enabled=true`, **`exported=true`**, `isolatedProcess=false`, intent-filter `com.example.hhpokerx.MY_SERVICE`

**Receivers (2):**
- `com.example.hhpokerx.auto.BootReceiver` — `exported=true`, `BOOT_COMPLETED`
- `androidx.profileinstaller.ProfileInstallReceiver` — `exported=true`, permiso `DUMP`, acciones `INSTALL_PROFILE` / `SKIP_FILE` / `SAVE_PROFILE` / `BENCHMARK_OPERATION`

**Providers (3):**
- `com.example.hhpokerx.Prefs` — **`exported=true`**, `authorities="com.example.hhpokerx"`
- `androidx.core.content.FileProvider` — `exported=false`, `authorities="com.example.hhpoker.provider"`, `grantUriPermissions=true`
- `androidx.startup.InitializationProvider` — `exported=false`, `authorities="com.example.hhpoker.androidx-startup"` (inicializadores EmojiCompat, ProcessLifecycle, ProfileInstaller)

**Meta-datos del manifiesto (se reportan por ser parte del manifiesto, sin analizar los archivos de hooking fuera de alcance):**
- `xposedmodule = true`
- `xposeddescription = "Poker game helper"`
- `xposedminversion = 50`

### 3.4 DEX — inventario y clases de arranque

- **16 dex:** `classes.dex` (8,8 MB) a `classes16.dex` (4,4 MB); tamaños individuales: `classes2.dex` 4,5 MB, `classes3.dex` 5,0 MB, `classes9.dex` 6,9 MB, `classes10.dex` 7,7 MB, resto 2,4–4,9 MB.
- **Total: 49.325 clases** (Androguard, lista completa en `~/workspace/apk_lab/output/analysis/dex_classes.txt`).
- **Top de paquetes (primeros 2 segmentos):** `fishpoker/protobuf` 8.461, `kkpoker/protobuf` 5.174, `google/common` 1.983, `reactivex/internal` 1.467, `google/android` 1.282, `example/hhpokerx` 1.027, `netty/handler` 970, `google/protobuf` 679, `bumptech/glide` 653, `apache/commons` 503, `qos/logback` 460, `netty/channel` 353, `netty/util` 279, `google/gson` 217.
- **`com.example.hhpokerx`: 1.026 clases** (lista en `~/workspace/apk_lab/output/analysis/dex_hhpoker.txt`). Subpaquetes principales: `xp/master` 107, `xp/ppp` 54, `xp/xpoker` 34, `ui/dialog` 27, `ui/home` 25, `ui/settings` 24, `xp/qqpoker` 23, `xp/wpt` 21, `xp/kkpoker` 21, `xp/suncity` 18, `xp/pokerklass` 17, `ui/login` 17, `xp/qqpoker2` 16, `xp/wepokerclub` 13, `xp/nex` 13, `xp/clubgg` 12, `xp/spartan` 11, `xp/wepoker` 10, `xp/pokerrrr2` 10, `xp/bigcash` 10, resto 3–8 por plataforma.
- **No hay clases SmartFox en DEX: 0.** SmartFox vive solo en las DLLs .NET (§4).
- **Librerías de red en DEX:** Netty (`handler`/`channel`/`util`/`buffer`/`bootstrap`/`resolver`), OkHttp3 (carpeta `okhttp3/` en la raíz del APK y clases `okhttp3/Call`/`Response` referenciadas en `PPPMain`), RxJava, Gson, Protobuf (FishPoker/KKPoker, 13.635 clases generadas entre ambas), Logback.

**Clases clave (Androguard, 6/6 encontradas; métodos/campos por firma, sin decompilación JADX — ver limitación en §2):**

| Clase | Métodos / campos | Qué hace (por firma) |
|---|---|---|
| `com.example.hhpokerx.App` | 17 m / 12 f | `onCreate()`, `onTerminate()`, `getInstance()`, `getSelectedRoom()/setSelectedRoom(RoomItem)`, `runServiceWatcher()`, `memoryControl()`, `OutOfMemoryException()` (handler de excepciones no capturadas). Campos: `selectedRoom`, `dbgWsc` (`DbgWSClient`), `dbgWss` (`DbgWSServer`), `logsServer` (`LogsServer`), `prefs`, `serviceStartInProgress`, `lastServiceStartAttemptMs`. |
| `ui.login.LoginActivity` | 18 m / 6 f | `onCreate()`, `doLogin(String,String)`, `showLoginFailed()`, `updateUiWithUser(LoggedInUserView)`, `logLongDebug()`, `hasSystemAlertPermissionInManifest()`, `requestDrawOnSystemLayerPermission()`. Campo `isDebug`. |
| `MainActivity` | 7 m / 5 f | `onCreate(Bundle)`, `isXposedActive()`, `hasSystemAlertPermissionInManifest()`, `requestDrawOnSystemLayerPermission()`, `onMessageEvent(CCPackage)`. Campos: `shell` (`ShellHelper`), `homeViewModel`, `binding`, `prefs`. |
| `service.MyService` | 22 m / 29 f | `onCreate()`, `onStartCommand()`, `onBind()`, `onDestroy()`, `onTrafficReceived(String)`, `onServerMessageReceivedFromClient(ChannelHandlerContext, byte[])` (Netty), `onMessageEvent(CCPackage)` y `onMessageEvent(JSONObject)`, `restartCurrentRoom()`, `startDaemon(int)`, `getCcServer()`, `getPid()`, `getTopActivityPkg()`. Campos: `localServer` (`NetServerLocal`), `ccServer` (`CCServerController`), `daemon`, `shell`, `overlay`, `useProxy`, `inbound`/`outbound` (`AtomicLong`), `balance`, `currentRoomNum`, `config`. |
| `xp.master.HHMain` | 35 m / 25 f | Constructor `(Application, XC_LoadPackageParam)`. `hookGps()`, `hookLocation()`, `hookDomainAndPrefs()`, `hookSysLibLoad(LoadPackageParam)`, `hookver1()/hookver2()`, `loadLibs()`, `loadPreferences()`, `decryptBody()/decryptBody2()`, `decryptArrayData(String)`, `processBeforeSend()/processAfterReceive()` (y variantes `2`), `processGameLog()`, `getKey()`, `getRoomName()`, `onClientConnected()`, `disableXGPush()/restoreXGPush()`, `preventExitCrash()/preventLoginCrash()`. Campos: `_domain`, `_gps_lat/_gps_lon`, `_proxy`, `_srv`, `_ver`, `mCmdParser` (`MainCmdParser`), `mGameManager` (`ModGameManager`), `mSpoofer`, `mSpooferAdv`, `broadcastReceiver`, `profile` (`JSONObject`). |
| `xp.ppp.PPPMain` | 18 m / 15 f | `startProxy(String,String)`, `onClientRequest(PPPPackage)`, `onServerResponse(PPPPackage)`, `processClubRoomRSP(PPPPackage)`, `sendCaptcha(PPPPackage)`, `sendMultiTimes(PPPPackage)`, `requestIpAndGps()`, `getIpCheckUrl()`, `getGps()`, `getRoomName()`, `getRoomType()`. Campos: `proxy` (`PPPMITMProxy`), `wss` (`WSPppServer`), `gameConnector` (`PPPGameConnector`), `gameData`, `serverCount`, `working_mode`. |

**Módulos `xp/*` por plataforma (patrón repetido):** cada plataforma tiene su `*Main`, su `*BroadcastReceiver` y su servidor WebSocket local `WS*Server` — p. ej. `PPPMain`/`PPPBroadcastReceiver`/`WSPppServer`, `QQPokerMain`/`QQPokerBroadcastReceiver`/`WSQQpokerServer`, `SunCityMain`/`SunCityBroadcastReceiver`/`WSSunCityServer`, `PokerKingMain`/`WSKingServer`, `PokerBossMain`/`WSPokerBossServer`, `WePokerMain`/`WSServer`, `WPTMain`/`WSWPTServer`, `SwCMain`/`WSSwCServer`, `SupremaMain`/`WSSupremaServer`, `SpartanPoker`, `PokerManMain`/`PokerManGameConnector`, `XPokerMain`/`XPokerGameConnector`, `FishPokerMain`, `PokerShipMain`. El subpaquete `xp/ppp/MITM` contiene `PPPMITMClient`, `PPPMITMServer`, `PPPMITMProxy`, `PPPMITMInterceptor`, `PPPPackage` y `PPPPackageDecoder/Encoder`.

**Cadenas encontradas en los dex (muestreo por `strings`, no URLs verificadas como servidores de juego):**
- `http://wwb.fishpoker.net/poker/api/getip.php?need_gps=1`
- `http://wwb.pokership.net/poker/api/getip.php?need_gps=1`
- `http://wwb.pppoker.club/poker/api/getip.php?need_gps=1`
- `https://api.ipify.org`
- `https://api.telegram.org/bot%s/sendMessage?chat_id=%s&text=%s`
- `https://indigogm.com/`, `https://qt35.ca3qy2.cloud/index.html?rb=6S2VFSxU&l=3`, `https://wildgaming.net/main/index`, `https://www.pokerklas683.com/`
- `http://127.0.0.1:`, `http://localhost/`
- Patrones WebView: `...com/Wild/Webholdem/\w+/assets/main/index.js` y `.../assets/internal/index.js`
- Referencias SmartFox solo como cadenas: `sfs2x.client.controllers.SystemController`, `sfs2x.client.controllers.ExtensionController`, `com.smartfoxserver.v2.entities.data.SFSArray`, `com.smartfoxserver.v2.entities.data.SFSObject`, `sfs2x.client.bitswarm.IMessage`

**Cómo se enlaza DEX con `assets/` — hallazgo negativo, importante:**
En los 16 dex, las cadenas **no contienen ninguna referencia** a `Assembly-CSharp`, `CodeLib`, `SmartFox2X` ni `.dll` (0 coincidencias). Las únicas cadenas de `assets/` son `assets/logback.xml` y los patrones WebHoldem `index.js` de arriba. Es decir: **no se verificó ningún cargador DEX → DLL** en este análisis. Las DLLs están empaquetadas en `assets/`, pero el mecanismo de carga/uso en tiempo de ejecución no quedó demostrado por vía estática y no debe darse por hecho.

---

## 4. DLLs .NET y SmartFox (punto 2 de Hugo)

Todas son `PE32 executable (DLL) (console) Intel 80386 Mono/.Net assembly, 3 sections`. **Código legible, no ofuscado** (ver §4.4).

| DLL | Tamaño | TypeDefs | Métodos | Campos | AssemblyRefs principales |
|---|---|---|---|---|---|
| `SmartFox2XIDN.dll` | 553 KB (565.760 B) | 372 | 4.044 | 2.221 | mscorlib, System.Core, System, UnityEngine |
| `Assembly-CSharpGG.dll` | 6,0 MB (6.238.720 B) | 3.924 | 33.931 | 13.422 | 50 refs: UnityEngine.*, Newtonsoft.Json, DOTween, Firebase.Analytics/App/Crashlytics, BouncyCastle.Crypto, etc. |
| `Assembly-CSharpIDN.dll` | 3,0 MB (3.073.536 B) | 2.601 | 19.085 | 13.101 | 13 refs, incl. `SmartFox2X` |
| `Assembly-CSharpQQ.dll` | 661 KB (676.352 B) | 614 | 4.178 | 4.049 | 17 refs, incl. UnityEngine.*, `Assembly-CSharp-firstpass` |
| `CodeLib.dll` | 2,4 MB (2.489.856 B) | 1.511 | 17.516 | 10.115 | 9 refs: mscorlib, `Assembly-CSharp`, `SmartFox2X`, UnityEngine, UnityEngine.UI, System, System.Core, DOTween, DOTween46 |

Listas completas de tipos en `~/workspace/apk_lab/output/analysis/types_*.txt`; decompilaciones ilspycmd en `~/workspace/apk_lab/output/analysis/ilspy/decompiled/`.

### 4.1 `SmartFox2XIDN.dll` — cliente SmartFoxServer 2X (punto 3 de Hugo)

Namespaces principales (por nº de tipos): `(global)` 71, `WebSocketSharp.Net` 43, `Sfs2X.Requests` 39, `SFSLitJson` 23, `WebSocketSharp` 22, `Sfs2X.Core` 15, `Sfs2X.Bitswarm` 15, `ComponentAce.Compression.Libs.zlib` 14, `Sfs2X.Util` 13, `Sfs2X.Entities.Variables` 13, `Sfs2X.Entities` 11, `Sfs2X.Core.Sockets` 11, `WebSocketSharp.Server` 10, `Sfs2X.Entities.Data` 10, `Sfs2X.Entities.Match` 8, `Sfs2X.Requests.Buddylist` 7, `Sfs2X.Entities.Managers` 7, `Sfs2X.Requests.Game` 6, `Sfs2X.Requests.MMO` 4, `Sfs2X.Protocol.Serialization` 4.

**`Sfs2X.SmartFox` (878 líneas decompiladas) — clase central de conexión:**
- Versión del cliente: `majVersion=1`, `minVersion=7`, `subVersion=5` → `Version = "1.7.5"`; `clientDetails = "Unity"`.
- `DEFAULT_HTTP_PORT = 8080`; `useBlueBox = true` por defecto; `useWebSocket` nullable; `threadSafeMode = true`.
- Estado: `socketClient` (`ISocketClient`), `sessionToken` (string), `lastJoinedRoom` (`Room`), `mySelf` (`User`), `userManager` / `roomManager` / `buddyManager`, `config` (`ConfigData`), `currentZone`, `dispatcher` (`EventDispatcher`), `eventsQueue` (`Queue<BaseEvent>`), `isConnecting`, `inited`, `debug`, `lagMonitor` (`ILagMonitor`).
- API pública (verificada en el decompilado): `Connect(string host, int port)`, `Connect()`, `Connect(string host)`, `Connect(ConfigData cfg)`, `Disconnect()`, `Send(IRequest request)`, `AddEventListener(string, EventListenerDelegate)`, `RemoveEventListener(...)`, `GetRoomById(int)`, `GetRoomByName(string)`, `IsConnected`, `Version`, `HttpUploadURI` → `"http://" + config.Host + ":" + config.HttpPort + "/BlueBox/SFS2XFileUpload?sessHashId=" + sessionToken`.

**Transporte — `Sfs2X.Bitswarm.BitSwarmClient` (616 líneas):**
- Modos: `ConnectionModes.SOCKET` (TCP) frente a `ConnectionModes.HTTP` (BlueBox). `useBlueBox = false` al inicio; `ForceBlueBox(bool)`, `EnableBlueBoxDebug(bool)`, `BlueBoxPollingRate` por defecto 750 ms (`bbClient.PollSpeed`).
- `lastTcpPort`, `lastHost`, `socket.Connect(lastHost, lastTcpPort)`, `UdpManager` / `NextUdpPacketId()`, `WebSocketClient` (en `Sfs2X.Bitswarm`), `TCPSocketLayer` / `UDPSocketLayer` / `WebSocketLayer` (en `Sfs2X.Core.Sockets`), `SFSIOHandler` / `WSIOHandler`, `SFSProtocolCodec` / `WSProtocolCodec`, `DefaultPacketEncrypter` / `IPacketEncrypter`, `PacketHeader`.

**Eventos y mensajes — `Sfs2X.Controllers.SystemController` (1.198 líneas) y `ExtensionController` (45 líneas):**
- `SystemController` convierte paquetes en eventos `SFSEvent` y los despacha con `sfs.DispatchEvent(...)`. Eventos verificados en el código: `HANDSHAKE`, `LOGIN`, `LOGIN_ERROR`, `LOGOUT`, `ROOM_ADD`, `ROOM_CREATION_ERROR`, `ROOM_JOIN`, `ROOM_JOIN_ERROR`, `ROOM_REMOVE`, `ROOM_NAME_CHANGE` (+`_ERROR`), `ROOM_CAPACITY_CHANGE` (+`_ERROR`), `ROOM_PASSWORD_STATE_CHANGE` (+`_ERROR`), `ROOM_VARIABLES_UPDATE`, `USER_VARIABLES_UPDATE`, `USER_ENTER_ROOM`, `USER_EXIT_ROOM`, `USER_COUNT_CHANGE`, `ROOM_GROUP_SUBSCRIBE`/`UNSUBSCRIBE` (+`_ERROR`), `ROOM_FIND_RESULT`, `USER_FIND_RESULT`, `INVITATION`, `INVITATION_REPLY` (+`_ERROR`), `SPECTATOR_TO_PLAYER` / `PLAYER_TO_SPECTATOR` (+`_ERROR`), `PING_PONG`, `PROXIMITY_LIST_UPDATE`, `MMOITEM_VARIABLES_UPDATE`, `PUBLIC_MESSAGE`, `PRIVATE_MESSAGE`, `MODERATOR_MESSAGE`, `ADMIN_MESSAGE`, `OBJECT_MESSAGE`, `BUDDY_MSG` / `GENERIC_MSG` (`PUBLIC_MSG`, `PRIVATE_MSG`, `BUDDY_MSG`, `MODERATOR_MSG`, `ADMIN_MSG`, `OBJECT_MSG`).
- `ExtensionController` es una capa fina sobre el mismo mecanismo para respuestas de extensión del servidor.

**Entidades y estado — `Sfs2X.Entities.*`:**
- `SFSRoom`: `Id` (int), `Name` (string), `GroupId`, `IsGame` (bool), `UserCount`, `MaxUsers`, `GetVariables()` / `GetVariable(string)`, `GetUserByName(string)` / `GetUserById(int)`, `UserList` (vía `userManager`).
- `SFSUser`: `Id`, `Name`, `PlayerId` (según `LastJoinedRoom`), `PrivilegeId`, `IsPlayer` (`PlayerId > 0`), `IsItMe`.
- Managers: `SFSRoomManager` / `IRoomManager`, `SFSUserManager` / `IUserManager`, `SFSGlobalUserManager`, `SFSBuddyManager` / `IBuddyManager`.
- Variables: `SFSRoomVariable` / `RoomVariable`, `SFSUserVariable` / `UserVariable`, `BuddyVariable`, `ReservedRoomVariables` / `ReservedBuddyVariables`, `VariableType`.
- Invitaciones y matchmaking: `Invitation` / `SFSInvitation` / `InvitationReply`, `RoomProperties` / `UserProperties`, `MatchExpression` / `BoolMatch` / `NumberMatch` / `StringMatch`.
- Requests (en `Sfs2X.Requests`): `LoginRequest`, `JoinRoomRequest`, `LeaveRoomRequest`, `CreateRoomRequest`, `FindRoomsRequest`, `FindUsersRequest`, `SetRoomVariablesRequest`, `SetUserVariablesRequest`, `SubscribeRoomGroupRequest` / `UnsubscribeRoomGroupRequest`, `BanUserRequest`, `KickUserRequest`, `ChangeRoomName/Capacity/PasswordStateRequest`, `QuickJoinGameRequest`, `InviteUsersRequest`, `JoinRoomInvitationRequest`, `ManualDisconnectionRequest`, `AdminMessageRequest`, `MMO.SetUserPositionRequest`, `MMO.MMORoomSettings`.
- Datos: `SFSObject` (`Dictionary<string, SFSDataWrapper> dataHolder`, `ISFSDataSerializer serializer = DefaultSFSDataSerializer.Instance`, `NewFromBinaryData(ByteArray)`, `NewFromJsonData(string)`, `NewInstance()`), `SFSArray`, `ISFSObject` / `ISFSArray`, `SFSDataType` (17 = `SFSArray`, 18 = `SFSObject`, resto tipos primitivos), `SFSDataWrapper`, `Vec3D`, `DefaultSFSDataSerializer` (`Binary2Object` / `Json2Object`), `SFSObjectLite` / `SFSArrayLite`.
- Otros: `SFSWebClient` (`Sfs2X.Http`, `HttpResponseDelegate`), `Logger` / `LogLevel` (`Sfs2X.Logging`), `SFSCodecError` / `SFSError` / `SFSValidationError`, `FiniteStateMachine` (`Sfs2X.FSM`), `LagMonitor`.

### 4.2 `CodeLib.dll` — lógica compartida Dewa (cliente IDN)

Namespaces principales: `(global)` 940 (muchos son corrutinas generadas `<...>d__*` y controladores sin namespace), `Dewa.API.Response` 32, `Dewa.Dialog` 22, `CodeLib.Comparers` 17, `CodeLib.Controller.Games.*.View` (DominoQQ 16, SuperTen 15, PokerOmaha 15, PokerHoldem 15, PokerAllIn 14, Capsa 14, PokerRazz 14…), `Dewa.API` 13, `CodeLib.Controller.Lobby.Model.View` 13, `Dewa.Controller.Games.*.View` (DominoQQ, Chinese, Ceme, NiuNiu, Capsa, QQSpirit, etc.).

**Clases de sesión y conexión (decompiladas con ilspycmd):**
- **`Dewa.SmartFoxServerInfo`** (22 líneas, `[Serializable]`): `Host` (string), `Port` (int), `Zone` (string), `FullHostName => Host + ":" + Port`, `ToString() => "[SmartFoxServerInfo: Host=…, Port=…, Zone=…]"`. Es solo un contenedor de endpoint; no hay host hardcodeado.
- **`SmartFoxConnectionInfo`** (global): campos `Host`, `Port`, `Zone`, `ServerId`, `RoomType`, `ListServer`, `ConnectionInfo`.
- **`Dewa.DWGlobal`** (579 líneas, singleton): `Instance`, `MAIN_CURRENCY_CODE = "CHIP"`, `NETWORK_DELAY_TIME = 3`, `MaxRequestTime = 10f`, `AutoRefreshUserBalance`, `TimerRefreshUserBalance`, `_applicationInfo` (`DWApplicationResponse`), `_loginInfo` (`DWLoginResponse`), `_currencyInfo` (`DWCurrencyResponse`), `_globalUserInfo` (`DWGlobalUserInfo`), `ListPromotionTexture`, `validShowPromo`, `_globalCacheObject` (`Dictionary<string, Object>`). `APIDomains` se obtiene de `DWAssetLoaderManager.Instance.NetworkSettings.listWebServerUrl`; `DewaNetworkIdentifer` de `NetworkSettings.serverInputType` o `"local"`.
- **`Dewa.DWSettings`** (160 líneas, singleton): `listNameConfigure` / `listConfigureInfo` (`Dictionary<SettingName, string>`); `SettingName`: `SoundEffect`, `BGM`, `PushNotification`, `AutoLogin`, `Vibrate`, `Language`, `Version`, `VersionPatchCode`, `LoginId`, `UpdateNote`. `GetDefaultValue`: `VersionPatchCode => "39"`, `LoginId => ""`, `AutoLogin => false`, resto `true` salvo idioma (idioma del dispositivo) y versión (`DWVersion.FullVersionCode`). Persistencia en `PlayerPrefs` (`Load()` / `SaveAllSetting()` / `SaveValueWithKey()` / `GetConfigureInfo()` / `GetConfigAsBool()`).
- **`SmartFox.SmartFoxController`** (abstracta, 54 líneas): `Connector => Singleton<SmartfoxConnector>.Instance`, `ConnectionType` (`SFSInterface` enum: `SFS1X` / `SFS2X`), `IsValid` (connector no nulo y versión coincidente), `Send(ISmartfoxRequest)` (si no es válido, `DW.Error("Cant send: request due to invalid sfs version")`), `SubscribeEvents()` / `UnSubscribeEvents()` virtuales, `OnDestroy()`.
- **`Dewa.Dewa.WebSocketAPI.WebSocketController`** (abstracta, 56 líneas; el nombre correcto lleva doble `Dewa`): `Connector => Singleton<WebSocketConnector>.Instance`, `Send(IWebSocketRequest)`, `SetPingTimeout(float _pingTimeout = 60f)`, `SubscribeEvents()` / `UnSubscribeEvents()` virtuales. Paralela a `SmartFoxController`, pero para la API WebSocket propia (`DWLobbyWebSocketController`, `DWBaseSocketResponse`, `DWSocketListTableResponse`, `DWDataTableResponse`).
- **Lobby y salas:** `CodeLib.Controller.DWLobbyController`, `DWTournamentLobbyController`, `CodeLib.Controller.Lobby.DWLobbyTournamentController`, `DWLobbyNetworkControllerBase`, `DWLobbySocketController`, `SocketIOController`, modelos `DWLobbyTourModel`, `DWPokerTournamentModel`, `DWPokerTournamentSeatModel`, `DWSocketDataModel`, vistas `DWPokerTournamentView` / `…PlayerView` / `…SeatView` / `…HoleCardView` / `…ChatView` / `…HistoryDialogView`, etc.
- **Controladores por juego (patrón `*LobbyNetworkSFS1X` / `*LobbyNetworkSFS2X` y `*LobbyController1X/2X`):** `DWPokerHoldemLobbyController1X/2X`, `DWPokerAllInLobbyController2X`, `DWCemeLobbyController1X/2X`, `DWDominoQQLobbyController1X/2X`, `DWBlackJackLobbyController1X/2X`, `DWCapsaLobbyController1X/2X`, `DWCKLobbyController1X/2X`, `DWCasinowar…`, `DWPokerNiuNiu…`, `DWPokerOmaha…`, `DWPokerRazz…`, `DWPokerTournament…`, `DWSamgong…`, `DWSuperTen…`, además de `CapsaLobbyNetworkSFS2X`, `CemeLobbyNetworkSFS1X/2X`, `DominoQQLobbyNetworkSFS2X`, `NiuNiuLobbyNetwork`, `PokerDiceLobbyNetworkSFS2X`, `QQSpiritLobbyNetworkSFS2X`, etc. Cada juego tiene su `*RoomView` (p. ej. `CapsaRoomView`, `CemeRoomView`, `DominoQQRoomView`, `NiuNiuRoomView`, `PokerDiceRoomView`).
- **Respuestas API:** `Dewa.API.Response.DWCheckSessionResponse`, `DWGlobalNewsResponse`, `DWApplicationResponse`, `DWLoginResponse`, `DWCurrencyResponse`.

### 4.3 `CodeLib.pdb` — qué aporta

- Archivo: `CodeLib.pdb`, 7,0 MB, `MSVC program database ver 7.00` (`Microsoft C/C++ MSF 7.00`).
- `strings` revela **1.616 rutas `.cs` únicas**, con raíz: `D:\DELL\Work\Dewa\Unity\dewa-mobile-client-origin\CodeLib\`
- Directorios principales (por nº de archivos): `Controller` 898, `Dewa` 154, `Dialog` 10, `Base` 8. Ejemplos: `Controller\Games\BlackJack\Network\DWBlackJackLobbyController1X.cs`, `Controller\Games\OldCapsa\Network\DWCapsaLobbyController1X.cs`, `Dewa\Network\SmartFoxController.cs`, `Dewa\Network\SmartFoxDataExtension1X.cs` / `2X.cs`, `Dewa\WebSocketAPI\WebSocketController.cs`, `Dewa\WebSocketAPI\Response\DWBaseSocketResponse.cs`, `Dewa\WebSocketAPI\Game\DWLobbyWebSocketController.cs`, `Dewa\SmartFoxServerInfo.cs`, `Dewa\DWGlobal.cs`, `Dewa\DWSettings.cs`, `Dewa\DWVersion.cs`, `CCConst.cs`, `DW.Logger.cs`, `DW.Utils.cs`.
- **Con ilspycmd:** `--use-varnames-from-pdb -t Dewa.DWGlobal CodeLib.dll` → exit 0, 579 líneas, diff de solo **8 líneas** frente a la decompilación sin PDB. Conclusión: el PDB es compatible y se carga, pero **casi no mejora la decompilación** (los nombres ya estaban en los metadatos). Su valor es el inventario de fuentes, no mejores nombres de variables.

### 4.4 `Assembly-CSharpIDN.dll` — envoltura SmartFox 1X/2X

- **`SmartFox.SmartfoxConnector`** (616 líneas, `Singleton<SmartfoxConnector>`): valores por defecto `host = "127.0.0.1"`, `port = 9339`, `zone = "BasicExample"`, `TIMEOUT_SECONDS = 15`. Delegados públicos: `OnInit`, `OnConnection`, `OnConnectionLost`, `OnLogin`, `OnLogout`, `OnJoinRoom`, `OnUserEnterRoom`, `OnUserLeaveRoom`, `OnUserCountChange`, `OnPublicMessage`, `OnPrivateMessage`, `OnModeratorMessage`, `OnSFS1XExtensionResponseObject/JSON/String`, `OnSFS2XExtensionResponse`, `OnPlayerToSpectator`, `OnSpectatorToPlayer`, `OnRandomKey`, etc. Métodos: `Connect()` (loguea `host/port/zone` y delega en `_connectionInterface.Connect()`), `Disconnect()`, `Login(string name, string pass)` (**loguea nombre y contraseña en Debug** — observación de seguridad, ver §6), `Send(...)`, `JoinRoom(...)`, etc.
- **`SmartFox.V2X.SmartFox2XInterface`** (629 líneas, `ISmartfoxInterface`): `CreateClient()` → `new SmartFox()`, `UseBlueBox = false`, y registra listeners: `CONNECTION`, `CONNECTION_LOST`, `EXTENSION_RESPONSE`, `LOGIN`, `LOGIN_ERROR`, `LOGOUT`, `ROOM_JOIN`, `ROOM_JOIN_ERROR`, `SPECTATOR_TO_PLAYER` (+`_ERROR`), `PLAYER_TO_SPECTATOR` (+`_ERROR`), `USER_COUNT_CHANGE`, `USER_ENTER_ROOM`, `USER_EXIT_ROOM`, `PUBLIC_MESSAGE`, `PRIVATE_MESSAGE`, `MODERATOR_MESSAGE`. (Algunas líneas muestran comentarios `Unknown result type (might be due to invalid IL or missing references)` por referencias ausentes, no por ofuscación.)
- **`SmartFox.V1X.SmartFox1XInterface`** y **`SmartFoxClientAPI`** (`SmartFoxClient`, `SFSEvent`, `Data.Room/User/Zone/SFSObject`, `Handlers.SysHandler/ExtHandler`, `Http.HttpConnection`, `Util.SFSObjectSerializer`): cliente SmartFox 1X paralelo al 2X.
- Otros namespaces notables: `Mono.Cecil` (120 tipos) y `Microsoft.Cci.Pdb` (206) embebidos, `Org.BouncyCastle.*` (TLS/cripto, 100+ tipos), `BestHTTP` / `BestHTTP.SignalR` (22+15), `LitJson` (21), `CLRSharp` (43), `I2.Loc` (73, localización), `Frameworks.MVC` (22) / `Frameworks.Casino` (17).

### 4.5 `Assembly-CSharpGG.dll` — cliente Malibu / GGPoker

- **`Nsus.Malibu.*` (NSUS / GGPoker):** `Manager` (467 tipos en `Agora.Rtc` aparte): `GameManager`, `GameSceneManager`, `LoginSceneManager`, `FlowManager`, `IAPManager`, `ResourceManager`, `AddressableAssetsManager`, `AnalyticsManager`, `AppStatusManager`, `CameraManager`, `InputManager`, `LanguageManager`, `PopupManager`, `SoundManager`, `TestManager`, `ThirdPartyManager`, `VibrationManager`, etc. `DataModel`: `GameServerInfo { Address: string, Port: int, IsSecured: bool }`, `ExportServerInfo`, `MalibuConfig*Data`, `ImageData`, etc.
- **`MalibuNet.MalibuSocket`:** `IMalibuSocket`, `MalibuTcpSocket`, `MalibuTcpSslSocket`, `MalibuWebSocket`, `SocketConnector` (MonoBehaviour, 589 líneas): `host` / `port` / `isSecured` / `bufferSize`, `socket` (`IMalibuSocket`), `ProtocolDispatcher`, `ProtocolPackage`, `replyCorrelator` (`Dictionary<int, LuaFunction>`), `luaParseReplyCorrelator`, `Connect`/`Reconnect` por corrutinas, `abortReasons = { 1044 }`, `DispatchProtocol`, `GZip`/`ZipCompressFilter`/`ZipExtractFilter`, `PacketDefaultHeader` / `FixedPacketExtractor`, `SessionSocketConnector : SocketConnector` (subclase vacía, solo `[CustomLuaClass]`).
- Otros: `Agora.Rtc` 467 tipos (voz/vídeo), `UnityEngine.UI.Extensions` 134, `SuperScrollView` 100, `SLua` 85, `SDev.GiphyAPI` 46, `Nsus.Malibu.UI` 55, `Nsus.Malibu.Manager` 45, `Coffee.UIExtensions` 22, `Branch.io` 18, `IngameDebugConsole` 15, `Unity.IO.Compression` 27.

### 4.6 `Assembly-CSharpQQ.dll` — Go-Stop

- 614 tipos; `(global)` 573, `GostopCommands` 40, `Mod` 1.
- `GostopCommands.*Strategy` (patrón comando/estrategia): `CmdContext`, `EmptyStrategy`, `GostopAddOpenCardStrategy`, `GostopAnteMoneyStrategy`, `GostopBind9CardStrategy`, `GostopChatStrategy`, `GostopClearStrategy`, `GostopDecideBossStrategy`, `GostopDeleteOpenCardStrategy`, `GostopExitStrategy`, `GostopGameGiveupInfoStrategy`, `GostopHostStrategy`, `GostopJackpotStrategy`, `GostopMadeEventPrizeStrategy`, `GostopMadeEventResultStrategy`, `GostopMessageStrategy`, `GostopMissionStrategy`, etc. Es el cliente más pequeño y el más especializado (un solo juego).

### 4.7 ¿Ofuscado, cifrado o legible?

**Legible. No hay evidencia de ofuscación ni cifrado en las DLLs analizadas.**

Evidencia:
- Nombres de tipos descriptivos y completos en las 5 DLLs (`SmartFoxServerInfo`, `DWPokerHoldemLobbyController2X`, `MalibuTcpSslSocket`, `GostopAnteMoneyStrategy`…).
- Conteo de nombres cortos (≤2 caracteres) por DLL: GG 2, IDN 2, QQ 0, CodeLib 1, SmartFox 0 (de 8.422 tipos en total). Los nombres con `<...>` (GG 723, CodeLib 771, IDN 180, QQ 118, SmartFox 52) son estado de corrutinas/iteradores generados por el compilador C#, no ofuscación.
- ilspycmd 8.2 decompila a C# limpio y compilable en estructura (namespaces, clases, métodos, campos, propiedades con `get`/`set`), con comentarios de IL solo puntuales por referencias ausentes.
- Las cadenas (`strings`) son legibles: nombres de host/zona, rutas de archivos, mensajes de log.
- No se observaron blobs de cadenas cifradas ni secciones cifradas en las muestras inspeccionadas. (No se hizo un análisis de entropía de secciones; ver limitaciones.)

---

## 5. Flujo de datos y arquitectura (punto 3 de Hugo)

### 5.1 Mapa de comunicación — SmartFox 2X (variante IDN/Dewa)

```
SmartfoxConnector (IDN, host/port/zone, TIMEOUT 15s)
  Connect() -> _connectionInterface.Connect()
    SmartFox2XInterface.CreateClient()
      new Sfs2X.SmartFox()  [v1.7.5, clientDetails "Unity", UseBlueBox=false]
      AddEventListener(CONNECTION, LOGIN, ROOM_JOIN, USER_ENTER_ROOM, ...)
    Sfs2X.SmartFox.Connect(host, port)
      BitSwarmClient.Connect(host, port)
        TCP socket (SOCKET)  |  WebSocket (WebSocketClient / WSIOHandler)
        |  UDP (UDPManager)  |  BlueBox HTTP polling 750 ms (si ForceBlueBox)
      SFSProtocolCodec / WSProtocolCodec
        serializa SFSObject / SFSArray  <->  binario | JSON
        (DefaultSFSDataSerializer: Binary2Object / Json2Object)
      SystemController.HandleMessage()
        -> SFSEvent (HANDSHAKE, LOGIN, ROOM_JOIN, USER_ENTER_ROOM, ...)
        -> EventDispatcher -> listeners registrados
        -> SFSRoomManager / SFSUserManager actualizan SFSRoom / SFSUser
      ExtensionController.HandleMessage()
        -> SFSEvent.EXTENSION_RESPONSE -> On2XExtensionResponse
  Requests (cliente -> servidor):
    LoginRequest, JoinRoomRequest, LeaveRoomRequest, CreateRoomRequest,
    FindRooms/UsersRequest, SetRoom/UserVariablesRequest,
    Subscribe/UnsubscribeRoomGroupRequest, QuickJoinGameRequest, ...
  Respuestas de extensión (servidor -> cliente):
    OnSFS2XExtensionResponseDelegate (SFSObject con cmd + params)
```

**Clases que gestionan conexión/eventos en `SmartFox2XIDN.dll` (resumen):**
- Conexión: `Sfs2X.SmartFox`, `Sfs2X.Bitswarm.BitSwarmClient`, `Sfs2X.Bitswarm.WebSocketClient`, `Sfs2X.Core.Sockets.{TCPSocketLayer, UDPSocketLayer, WebSocketLayer, BaseSocketLayer, ISocketLayer}`, `Sfs2X.Core.SFSIOHandler`, `Sfs2X.Core.WSIOHandler`, `Sfs2X.Bitswarm.BBox.BBClient`.
- Eventos: `Sfs2X.Core.EventDispatcher`, `Sfs2X.Core.BaseEvent`, `Sfs2X.Core.SFSEvent`, `Sfs2X.Controllers.SystemController`, `Sfs2X.Controllers.ExtensionController`, `Sfs2X.Controllers.BaseController`, `Sfs2X.Bitswarm.BitSwarmEvent`.
- Sesión/salas/usuarios: `Sfs2X.Entities.SFSRoom` / `Room`, `Sfs2X.Entities.SFSUser` / `User`, `Sfs2X.Entities.Managers.{SFSRoomManager, SFSUserManager, SFSGlobalUserManager, SFSBuddyManager}`, `Sfs2X.Entities.Variables.{SFSRoomVariable, SFSUserVariable, BuddyVariable}`.
- Mensajes/datos: `Sfs2X.Entities.Data.{SFSObject, SFSArray, SFSDataWrapper, SFSDataType}`, `Sfs2X.Protocol.Serialization.DefaultSFSDataSerializer`, `Sfs2X.Core.{SFSProtocolCodec, WSProtocolCodec, PacketHeader, DefaultPacketEncrypter}`.
- En la envoltura IDN: `SmartFox.SmartfoxConnector`, `SmartFox.V2X.SmartFox2XInterface`, `SmartFox.V1X.SmartFox1XInterface`, `SmartFox.SFSInterface` (enum `SFS1X`/`SFS2X`).
- En CodeLib: `SmartFox.SmartFoxController` (abstracto), `Dewa.SmartFoxServerInfo`, `SmartFoxConnectionInfo`, `Dewa.DWGlobal`, `Dewa.DWSettings`, `Dewa.Dewa.WebSocketAPI.WebSocketController`, `DWLobbyWebSocketController`, `DWLobbySocketController`, `SocketIOController`.

**Estructuras de estado (cómo se representan):**
- **Servidor:** `SmartFoxServerInfo { Host: string, Port: int, Zone: string }` y `GameServerInfo { Address: string, Port: int, IsSecured: bool }` — contenedores simples, sin lógica, rellenados en tiempo de ejecución.
- **Sesión global:** `DWGlobal` (singleton) — `_loginInfo`, `_globalUserInfo`, `_currencyInfo`, `_applicationInfo`, `SessionId` / `UserId` / `RoomID` (campos vistos en `dnfile`), `WebTokenId`, `IsConnectionLost`, `GlobalUserInfo`.
- **Sala:** `SFSRoom { Id, Name, GroupId, IsGame, UserCount, MaxUsers, Variables }` + `DWSocketDataModel` / `DWLobbyTourModel` / `DWPokerTournamentModel` + `DWPokerTournamentSeatModel` en CodeLib.
- **Usuario:** `SFSUser { Id, Name, PlayerId, PrivilegeId, IsPlayer, IsItMe }` + `DWGlobalUserInfo` (avatar, balance, `LbUserId`, `LbRoomTitle` en las vistas).
- **Mensaje:** `SFSObject` = `Dictionary<string, SFSDataWrapper>` con tipo por valor (`SFSDataType`); `SFSArray` = lista tipada equivalente. Las respuestas de extensión del servidor llegan como `SFSObject` con comando + parámetros, y las respuestas WebSocket propias como `DWBaseSocketResponse` / `DWSocketListTableResponse` / `DWDataTableResponse`.

### 5.2 Flujo Java → .NET (lo verificado y lo no verificado)

Verificado:
- La capa Java arranca la app, mantiene `MyService` en primer plano con un servidor local Netty (`NetServerLocal`) y un controlador `CCServerController`, y lanza WebViews por plataforma.
- Cada plataforma `xp/*` tiene su propio servidor WebSocket local (`WS*Server`) y su `*Main` con lógica de intercepción/procesado de paquetes (`PPPMITMProxy`, `PPPPackageDecoder/Encoder`, `MainCmdParser`, `ModGameManager`).
- Las DLLs .NET contienen el cliente de juego completo (SmartFox, lobby, vistas por juego) y son legibles.

No verificado:
- **No hay evidencia estática de cómo (o si) el código Java carga las DLLs de `assets/`.** Cero referencias de cadena en los dex. Es posible que las DLLs se carguen por el reproductor Unity de la app objetivo al ser interceptada, o que sirvan como referencia para parsear tráfico, pero eso es una hipótesis, no un hallazgo. No debe asumirse una carga directa.
- No se verificó en tiempo de ejecución qué host/puerto/zona se usan realmente (los valores por defecto son locales y de ejemplo).
- No se verificó el contenido real de los mensajes SmartFox en vivo (solo la estructura de serialización y los tipos de eventos).

### 5.3 Capa Java/ART frente a capa .NET/DLLs

| Capa | Qué hace | Dónde vive |
|---|---|---|
| Java/ART (DEX) | Arranque, login UI, servicio en primer plano, servidor local Netty, WebViews por plataforma, módulos `xp/*` por plataforma con su servidor WS local y su `*Main` | `classes.dex`–`classes16.dex` (49.325 clases) |
| .NET / Mono (DLLs en `assets/`) | Cliente de juego: SmartFox 2X, lobby, salas, vistas por juego, WebSocket propio, configuración de sesión | `assets/*.dll` (8.422 tipos en total entre las 5 DLLs) |
| Nativa (`.so`) | Solo `libmemtrack.so` por arquitectura | `lib/*/libmemtrack.so` |
| Sin capa | No hay motor Unity nativo ni IL2CPP | — (ausencia verificada) |

### 5.4 `libmemtrack.so` — comprobación rápida

- `arm64-v8a/libmemtrack.so`: 6,0 MB, `ELF 64-bit LSB shared object, ARM aarch64, stripped`, `BuildID[sha1]=f975baae1bb1d2b47efb99abc7b0f40ac930c59e`, `Entry 0xb9cfc`, 26 secciones, `NEEDED: liblog.so, libm.so, libdl.so, libc.so`, `SONAME: libmemtrack.so`.
- `strings`: 24.882 líneas, mayormente datos binarios; se ven `__android_log_print`, `dlopen_ext`, `clock_gettime(CLOCK_MONOTONIC) failed`, `.note.android.ident` y la cadena `communityRules`. No se hizo análisis con Ghidra (alcance mínimo, bajo valor para el objetivo del informe; el `.so` no es Unity/IL2CPP).
- Otras arquitecturas: `armeabi-v7a` 4,8 MB, `x86` 5,5 MB, `x86_64` 5,5 MB — mismo nombre de archivo en las 4.

---

## 6. Limitaciones — lo que NO se pudo verificar

1. **JADX no descompiló este APK en esta VM.** `--single-class` superó 120 s por clase (exit 124, 0 bytes) y se canceló. El análisis DEX se hizo con Androguard (clases/métodos/campos por firma) y `strings`, no con código Java decompilado. No se leyó el cuerpo de `App.onCreate()`, `MyService.onCreate()` ni de los `*Main`, solo sus firmas.
2. **Sin ejecución ni tráfico real.** No se instaló ni se corrió el APK, no hay captura de red, no hay validación dinámica de `Connect`/`Login`/`JoinRoom`, ni de qué host/puerto se usa en la práctica.
3. **Enlace DEX → DLL no verificado** (ver §3.4). No afirmar que Java carga las DLLs.
4. **Hosts de producción no verificados.** Solo se vieron valores por defecto locales y endpoints `getip.php` / `api.ipify.org` en cadenas. No se resolvió ni se contactó ningún servidor.
5. **Il2CppDumper no aplica** (sin `libil2cpp.so` / `global-metadata.dat`). No se intentó forzar.
6. **Ghidra solo de forma superficial** en `libmemtrack.so` (sin análisis de funciones).
7. **PDB:** aporta inventario de fuentes, no mejores variables en ilspycmd (diff de 8 líneas).
8. **Muestreo .NET:** se decompilaron con ilspycmd los tipos clave listados en §4 (SmartFox, BitSwarmClient, SFSRoom/User, System/ExtensionController, SmartfoxConnector, SmartFox2XInterface, DWGlobal, DWSettings, SmartFoxServerInfo, SmartFoxController, WebSocketController, SocketConnector, GameServerInfo), no las 8.422 clases completas. Los conteos por DLL son de `dnfile` (TypeDef/MethodDef), no de decompilación total.
9. **Alcance acotado:** los archivos fuera de la lista permitida no se abrieron ni se analizaron; cualquier conclusión sobre ellos queda fuera de este informe.
10. **Observación de seguridad (sin explotarla):** `SmartfoxConnector.Login(name, pass)` registra nombre y contraseña en log de depuración (`Debug.Log(... Login: name=..., pass=...)`), y el manifiesto permite tráfico en claro (`usesCleartextTraffic=true`) y `allowBackup=true`. Son hallazgos de auditoría, no instrucciones de uso.

---

## 7. Siguientes pasos recomendados (entorno aislado)

1. **JADX en una máquina con más recursos** (o `jadx-gui` por paquetes) para decompilar `com.example.hhpokerx.App`, `MyService`, `HHMain` y `PPPMain` y confirmar el arranque y el servidor local. Alternativa en esta VM: `baksmali`/`smali` por dex o Androguard con `get_source()` por clase.
2. **Servidor SmartFox simulado (mock) en laboratorio:** levantar un servidor SFS2X local (o un stub TCP/WebSocket que hable el protocolo `SFSObject`/`SFSArray`) y probar `Connect`/`Login`/`JoinRoom` con el cliente decompilado, sin tocar servidores reales ni cuentas reales.
3. **Rastrear el origen de `SmartFoxServerInfo` / `GameServerInfo`:** buscar en el código decompilado dónde se asignan `Host`/`Port`/`Zone`/`Address` (p. ej. `DWAssetLoaderManager.NetworkSettings`, `APIDomains`, respuestas `DWApplicationResponse`/`DWLoginResponse`) y qué valores llegan en tiempo de ejecución.
4. **Validación de red en emulador aislado (sin cuentas ni dinero real):** lanzar `LoginActivity`, observar puertos locales de `MyService`/`NetServerLocal` y de los `WS*Server`, y capturar solo tráfico hacia el mock local. No capturar tráfico de producción.
5. **Análisis de `libmemtrack.so` con Ghidra** (`analyzeHeadless`, JDK 25) solo si se necesita entender su papel; es el único `.so` y no es Unity.
6. **Revisión de `DWGlobal` / `DWSettings` en tiempo de ejecución:** confirmar `SessionId`, `WebTokenId`, `RoomID` y `APIDomains` reales en el mock, y revisar el log de depuración de `Login` (§6, punto 10).
7. **Si se quiere decompilación .NET completa:** usar ilspycmd 8.2 con `--project` por DLL en una máquina con más disco/RAM, o ILSpy GUI; los tipos ya están listados en `output/analysis/types_*.txt` y `output/analysis/ilspy/list_*.txt`.

---

## Archivos de evidencia

- `~/workspace/apk_lab/output/analysis/manifest_aapt2.txt` — volcado aapt2 del manifiesto (159 líneas)
- `~/workspace/apk_lab/output/analysis/dex_classes.txt` — 49.325 clases DEX
- `~/workspace/apk_lab/output/analysis/dex_hhpoker.txt` — 1.026 clases `com.example.hhpokerx`
- `~/workspace/apk_lab/output/analysis/types_SmartFox2XIDN.txt` — 372 tipos
- `~/workspace/apk_lab/output/analysis/types_CodeLib.txt` — 1.511 tipos
- `~/workspace/apk_lab/output/analysis/types_Assembly-CSharpGG.txt` — 3.924 tipos
- `~/workspace/apk_lab/output/analysis/types_Assembly-CSharpIDN.txt` — 2.601 tipos
- `~/workspace/apk_lab/output/analysis/types_Assembly-CSharpQQ.txt` — 614 tipos
- `~/workspace/apk_lab/output/analysis/ilspy/list_*.txt` — listas de clases ilspycmd
- `~/workspace/apk_lab/output/analysis/ilspy/decompiled/` — `Sfs2X_SmartFox.cs` (878 líneas), `BitSwarmClient.cs` (616), `SystemController.cs` (1.198), `SFSRoom.cs` (398), `SFSUser.cs` (245), `SmartfoxConnector_IDN.cs` (616), `SmartFox2XInterface_IDN.cs` (629), `SocketConnector_GG.cs` (589), `Dewa_DWGlobal.cs` (579), `Dewa_DWSettings.cs` (160), `Dewa_SmartFoxServerInfo.cs` (22), `SmartFoxController_CodeLib.cs` (54), `WebSocketController2.cs` (56), etc.
- `~/workspace/apk_lab/output/tools_status.md` — estado de herramientas (sesión de preparación)
