# Informe profundo — PokerX v1.0.0030 (análisis estático)

- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`
- **Laboratorio:** `~/workspace/apk_lab/` — solo análisis estático, sin instalar ni ejecutar nada, sin peticiones de red, sin resolver ni contactar hosts, sin cuentas reales.
- **Alcance:** arquitectura general y `SmartFox2XIDN.dll` junto con las DLLs de `assets/` (`Assembly-CSharpGG.dll`, `Assembly-CSharpIDN.dll`, `Assembly-CSharpQQ.dll`, `CodeLib.dll` + `CodeLib.pdb`). Quedan fuera, como se pidió, `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Informe base (reutilizado):** `~/workspace/apk_lab/output/report_pokerx.md`
- **Fecha de este informe:** 2026-11-30 (análisis estático; las rutas y nombres son los que aparecen en el código decompilado).

## Herramientas y comandos usados

| Herramienta | Versión / ubicación | Uso en este informe |
|---|---|---|
| ilspycmd | 8.2.0.7535 en `~/.dotnet/tools/ilspycmd` | Decompilación de tipos .NET de las DLLs de `assets/` |
| dotnet SDK | 8.0.134, `DOTNET_ROLL_FORWARD=LatestMajor`, `PATH="$PATH:$HOME/.dotnet/tools"` | Entorno de ilspycmd |
| Androguard | 4.1.4, venv `~/workspace/apk_lab/tools/venv-androguard/bin/python` | Clases DEX, firmas y cadenas |
| `strings` (binutils) | sistema | Búsqueda de cadenas en `classes*.dex` |
| JADX | 1.5.7 en `~/workspace/apk_lab/tools/jadx/bin/jadx` | Solo clases puntuales; no práctico para el APK completo (timeout 120 s por clase) |

Comandos representativos (todos de solo lectura, sobre copias locales):

```bash
export PATH="$PATH:$HOME/.dotnet/tools"
export DOTNET_ROLL_FORWARD=LatestMajor
ilspycmd -t Sfs2X.Entities.Data.SFSObject ~/workspace/apk_lab/unpacked/assets/SmartFox2XIDN.dll
ilspycmd -t Dewa.WebSocketAPI.Game.DWLobbyWebSocketController ~/workspace/apk_lab/unpacked/assets/CodeLib.dll
ilspycmd -t Dewa.API.Response.DWListTableResponse ~/workspace/apk_lab/unpacked/assets/CodeLib.dll
ilspycmd -t DWNetworkSettings ~/workspace/apk_lab/unpacked/assets/Assembly-CSharpIDN.dll
ilspycmd -t CodeLib.Controller.Games.PokerHoldem.Model.DWPokerHoldemSeatModel ~/workspace/apk_lab/unpacked/assets/CodeLib.dll
ilspycmd -t SmartFox.OnConnectionDelegate ~/workspace/apk_lab/unpacked/assets/Assembly-CSharpIDN.dll
# Re-verificación de referencias a DLLs en los DEX (16 archivos classes.dex … classes16.dex):
for f in ~/workspace/apk_lab/unpacked/classes*.dex; do
  strings "$f" | grep -iE "\.dll|Assembly-CSharp|CodeLib|SmartFox2X" | sort -u
done | sort -u | wc -l   # resultado: 0
```

## Artefactos nuevos de este informe

En `~/workspace/apk_lab/output/analysis/ilspy/decompiled/deep/` (además de los ya existentes de la fase anterior):

| Archivo | Contenido |
|---|---|
| `SFSObject.cs` (379 líneas) | `Sfs2X.Entities.Data.SFSObject` |
| `SFSArray.cs` (396 líneas) | `Sfs2X.Entities.Data.SFSArray` |
| `SFSDataWrapper.cs` (26 líneas) | `Sfs2X.Entities.Data.SFSDataWrapper` |
| `SFSDataType.cs` (28 líneas) | `Sfs2X.Entities.Data.SFSDataType` |
| `SFSEvent.cs` (122 líneas) | `Sfs2X.Core.SFSEvent` (constantes de evento) |
| `SFSRoomManager.cs` (318 líneas) | `Sfs2X.Entities.Managers.SFSRoomManager` |
| `SFSUserManager.cs` (150 líneas) | `Sfs2X.Entities.Managers.SFSUserManager` |
| `LoginRequest.cs` (97 líneas) | `Sfs2X.Requests.LoginRequest` |
| `DWLobbyWebSocketController.cs` (568 líneas) | `Dewa.WebSocketAPI.Game.DWLobbyWebSocketController` |
| `DWSocketDataModel.cs` (261 líneas) | `CodeLib.Controller.Lobby.Model.DWSocketDataModel` |
| `DWAssetLoaderManager_IDN.cs` (444 líneas) | `AssetManager.DWAssetLoaderManager` (en `Assembly-CSharpIDN.dll`, no en `CodeLib.dll`) |
| `DWPokerHoldemLobbyController2X.cs` (176 líneas) | `Dewa.Controller.Lobby.DWPokerHoldemLobbyController2X` |
| `DWPokerOmahaLobbyController2X.cs` (167 líneas) | `Dewa.Controller.Lobby.DWPokerOmahaLobbyController2X` |
| `DWPokerAllInLobbyController2X.cs` (159 líneas) | `Dewa.Controller.Lobby.DWPokerAllInLobbyController2X` |
| `DWLobbyNetworkControllerBase.cs` (202 líneas) | `Dewa.Controller.Lobby.DWLobbyNetworkControllerBase` |
| `DWLobbySocketController.cs` (149 líneas) | `Dewa.Controller.Lobby.DWLobbySocketController` |
| `DWGlobalUserInfo.cs` (120 líneas) | `CodeLib.Dewa.View.DWGlobalUserInfo` |
| `DWLoginResponse.cs` (174 líneas) | `Dewa.API.Response.DWLoginResponse` |
| `DWCurrencyResponse.cs` (200 líneas) | `Dewa.API.Response.DWCurrencyResponse` |
| `DWApplicationResponse.cs` (222 líneas) | `Dewa.API.Response.DWApplicationResponse` |
| `DWListTableResponse.cs` (2 629 líneas) | `Dewa.API.Response.DWListTableResponse` y todas sus `*TableInfo` |
| `DWNetworkSettings.cs` (25 líneas) | `DWNetworkSettings` (namespace global, en `Assembly-CSharpIDN.dll`) |
| `DWPokerHoldemSeatModel.cs` (165 líneas) | `CodeLib.Controller.Games.PokerHoldem.Model.DWPokerHoldemSeatModel` |
| `delegates_SmartFox.txt` | Firmas de los delegados `SmartFox.On*Delegate` |

Decompilados reutilizados de la fase anterior (en `~/workspace/apk_lab/output/analysis/ilspy/decompiled/`): `Sfs2X_SmartFox.cs`, `SystemController.cs`, `ExtensionController.cs`, `BitSwarmClient.cs`, `SFSRoom.cs`, `SFSUser.cs`, `SmartfoxConnector_IDN.cs`, `SmartFox2XInterface_IDN.cs`, `SFSInterface_IDN.cs`, `Dewa_DWGlobal.cs`, `Dewa_DWSettings.cs`, `Dewa_SmartFoxServerInfo.cs`, `SmartFoxController_CodeLib.cs`, `WebSocketController2.cs`, `SocketConnector_GG.cs`, `SessionSocketConnector_GG.cs`. Nota: `WebSocketController_CodeLib.cs` contiene solo un error de ilspycmd (FQN incorrecto `Dewa.WebSocketAPI.WebSocketController`); el tipo correcto es `Dewa.Dewa.WebSocketAPI.WebSocketController` y está en `WebSocketController2.cs`.

---
## BLOQUE 1 — Eventos y datos en SmartFox 2X / IDN (.NET)

DLLs: `SmartFox2XIDN.dll` (553 KB, 372 tipos, SmartFoxServer 2X v1.7.5) y `Assembly-CSharpIDN.dll` (3,0 MB, 2 601 tipos, capa de integración `SmartFox.*`).

### 1.1. Cliente SmartFox 2X: `Sfs2X.SmartFox`

Archivo: `decompiled/Sfs2X_SmartFox.cs`. Campos relevantes:

| Campo | Tipo / valor |
|---|---|
| `socketClient` | `BitSwarmClient` |
| `sessionToken` | `string` |
| `lastJoinedRoom` | `Room` |
| `mySelf` | `User` |
| `userManager` | `IUserManager` |
| `roomManager` | `IRoomManager` |
| `buddyManager` | `BuddyManager` |
| `config` | `ConfigData` |
| `currentZone` | `string` |
| `dispatcher` | `EventDispatcher` |
| `eventsQueue` | cola de eventos |
| `isConnecting`, `inited`, `debug`, `threadSafeMode` | `bool` |
| `useBlueBox` | `bool`, por defecto `true` |
| `useWebSocket` | `bool` |
| `lagMonitor` | `LagMonitor` |
| `majVersion` / `minVersion` / `subVersion` | `1` / `7` / `5` |
| `clientDetails` | `string`, `"Unity"` |
| `DEFAULT_HTTP_PORT` | `8080` |

Métodos exactos de conexión, envío, recepción y despacho:

| Método | Firma (según decompilado) |
|---|---|
| `Connect` | `public void Connect(string host, int port)` |
| `Connect` | `public void Connect()` |
| `Connect` | `public void Connect(string host)` |
| `Connect` | `public void Connect(ConfigData cfg)` |
| `Disconnect` | `public void Disconnect()` |
| `KillConnection` | `public void KillConnection()` |
| `Send` | `public void Send(IRequest request)` |
| `AddEventListener` | `public void AddEventListener(string eventType, EventListenerDelegate listener)` |
| `RemoveEventListener` | `public void RemoveEventListener(string eventType, EventListenerDelegate listener)` |
| `RemoveAllEventListeners` | (presente en el decompilado) |
| `DispatchEvent` | `public void DispatchEvent(BaseEvent evt)` (vía `dispatcher`) |
| `EnqueueEvent` | (presente en el decompilado) |
| `ProcessEvents` | `public void ProcessEvents()` |
| `HandleHandShake` | `public void HandleHandShake(BaseEvent evt)` |
| `HandleLogin` | `public void HandleLogin(BaseEvent evt)` |
| `HandleLogout` | (presente en el decompilado) |
| `HandleClientDisconnection` | (presente en el decompilado) |
| `HandleReconnectionFailure` | (presente en el decompilado) |
| `GetRoomById` | `public Room GetRoomById(int id)` |
| `GetRoomByName` | `public Room GetRoomByName(string name)` |
| `GetRoomListFromGroup` | (presente en el decompilado) |
| `InitUDP` | `public void InitUDP(string udpHost, int udpPort)`; sobrecargas `InitUDP()`, `InitUDP(string udpHost)` |
| `InitCrypto` | (presente en el decompilado) |
| `LoadConfig` | sobrecargas (presentes en el decompilado) |
| `EnableLagMonitor` | `public void EnableLagMonitor(bool enabled, int interval, int queueSize)`; sobrecargas `EnableLagMonitor(bool enabled)`, `EnableLagMonitor(bool enabled, int interval)` |
| `GetReconnectionSeconds` / `SetReconnectionSeconds` | (presentes en el decompilado) |

### 1.2. Transporte: `Sfs2X.Bitswarm.BitSwarmClient`

Archivo: `decompiled/BitSwarmClient.cs`.

| Miembro | Detalle |
|---|---|
| `socket` | `ISocketLayer` |
| `lastHost` | `string` |
| `lastTcpPort` | `int` |
| `udpManager` | `UDPManager` |
| `bbClient` | cliente BlueBox (HTTP) |
| `useBlueBox` | `bool`, por defecto `false` |
| `connectionMode` | modo de conexión |
| `Connect()` / `Connect(string, int)` | conexión TCP/WebSocket |
| `Send(IMessage)` | envío de mensajes |
| `Disconnect()` / `Disconnect(string)` | desconexión |
| `ForceBlueBox(bool)` | fuerza BlueBox |
| `EnableBlueBoxDebug(bool)` | depuración BlueBox |
| `Connected`, `ConnectionHost`, `ConnectionPort`, `ConnectionMode`, `UdpManager`, `Socket` | propiedades |

### 1.3. Envoltorio IDN: `SmartFox.SmartfoxConnector`

Archivo: `decompiled/SmartfoxConnector_IDN.cs`. Clase `SmartFox.SmartfoxConnector : Singleton<SmartfoxConnector>`.

Campos públicos con valores por defecto (¡no son el servidor de producción; se rellenan en tiempo de ejecución, ver Bloque 2):

| Campo | Valor por defecto |
|---|---|
| `host` | `"127.0.0.1"` |
| `port` | `9339` |
| `zone` | `"BasicExample"` |
| `TIMEOUT_SECONDS` | `15` (constante privada) |
| `_connectionType` | `SFSInterface` (`[SerializeField]`) |
| `_connectionInterface` | `ISmartfoxInterface` |
| `_changingServer` | `bool` |
| `_timeoutAt` | `float` |
| `_debug` | `bool` |

Propiedades de estado (delegan en `_connectionInterface`): `Debug`, `ConnectionType`, `IsChangingServer`, `IsInitialized`, `IsConnected`, `IsConnecting`, `IsJoining`, `IsLogging`, `IsLoggedIn`, `Version` (`"Unknown"` si no hay interfaz).

Métodos:

| Método | Firma |
|---|---|
| `ChangeServerInterface` | `public virtual void ChangeServerInterface(SFSInterface type, string host, int? port = null, string zone = null)` |
| `ChangeServerYield` | `public IEnumerator ChangeServerYield(SFSInterface type, string host, int? port, string zone, string userName, string token, object loginData = null)` |
| `Reset` | `public void Reset()` |
| `Send` | `public void Send(ISmartfoxRequest request)` |
| `SendPrivateMessage` | `public void SendPrivateMessage(string message, int recipientId)`; sobrecarga `(string message, int recipientId, int roomId)` |
| `SendPublicMessage` | `public void SendPublicMessage(string message)`; sobrecarga `(string message, int roomId)` |
| `Connect` | `public void Connect()` (usa los campos `host`, `port`, `zone`; registra `Connect: host={host}, port={port}, zone={zone}`) |
| `Disconnect` | `public void Disconnect()` |
| `Login` | `public void Login(string name, string pass)`; `public void Login(string name, string pass, string zone, object data)` |
| `Logout` | `public void Logout()` |
| `JoinRoom` | `public void JoinRoom(object newRoom)`; sobrecargas `(object newRoom, string pword)`, `(object newRoom, string pword, bool isSpectator)`, `(object newRoom, string pword, bool isSpectator, bool dontLeave)`, `(object newRoom, string pword, bool isSpectator, bool dontLeave, int oldRoom)` |
| `LeaveRoom` | `public void LeaveRoom(int roomId)` |
| `GetCurrentActiveRoomId` | `public int GetCurrentActiveRoomId()` (`-1` si no hay interfaz) |
| `GetCurrentActiveRoomName` | `public string GetCurrentActiveRoomName()` |
| `GetUserName` | `public string GetUserName()` |
| `GetSessionToken` | `public string GetSessionToken()` |

Observación de seguridad (solo estática, no explotada): `Login(string name, string pass, string zone, object data)` registra en `Debug.Log` la cadena `$"[...] Login: name={name}, pass={pass}, zone={zone}"`, es decir, nombre y contraseña en claro en el log cuando `Debug` está activo. `ChangeServerYield` también registra `host`, `port`, `zone`, `userName` y `token` en `Debug.Log`.

`ChangeServerYield` es el flujo de cambio de servidor: guarda `_oldHost`/`_oldPort`/`_oldZone`, calcula `isDiff`, hace `Disconnect()` si difiere, llama a `ChangeServerInterface(type, host, port, zone)`, espera la conexión con timeout, espera el token de sesión (`GetSessionToken()`), y finalmente llama a `Login(userName, token, zone, loginData)`; si falla en algún paso, hace `Disconnect()`.

#### Delegados `SmartFox.On*Delegate` (namespace `SmartFox`, en `Assembly-CSharpIDN.dll`)

Todos son campos públicos `[NonSerialized]` de `SmartfoxConnector`, inicializados con un delegado vacío (`delegate { }`), salvo `OnRandomKey` (sin inicializar). Firmas exactas (ver `deep/delegates_SmartFox.txt`):

| Delegado | Firma |
|---|---|
| `OnInitDelegate` | `public delegate void OnInitDelegate(SmartfoxConnector connector)` |
| `OnSFS1XExtensionResponseObjectDelegate` | `public delegate void OnSFS1XExtensionResponseObjectDelegate(SFSObject data)` |
| `OnSFS1XExtensionResponseJSONDelegate` | `public delegate void OnSFS1XExtensionResponseJSONDelegate(JsonData data)` |
| `OnSFS1XExtensionResponseStringDelegate` | `public delegate void OnSFS1XExtensionResponseStringDelegate(string data)` |
| `OnSFS2XExtensionResponseDelegate` | `public delegate void OnSFS2XExtensionResponseDelegate(string cmd, SFSRoom room, SFSObject data, long packetId)` |
| `OnConnectionDelegate` | `public delegate void OnConnectionDelegate(bool success, string error)` |
| `OnConnectionLostDelegate` | `public delegate void OnConnectionLostDelegate(string reason)` |
| `OnLoginDelegate` | `public delegate void OnLoginDelegate(bool success, string username, object data, string error)` |
| `OnLogoutDelegate` | `public delegate void OnLogoutDelegate()` |
| `OnJoinRoomDelegate` | `public delegate void OnJoinRoomDelegate(bool success, string error, int errorCode, int roomId)` |
| `OnUserEnterRoomDelegate` | `public delegate void OnUserEnterRoomDelegate(int roomId, string user, bool isMe)` |
| `OnUserLeaveRoomDelegate` | `public delegate void OnUserLeaveRoomDelegate(int roomId, string user, bool isMe)` |
| `OnUserCountChangeDelegate` | `public delegate void OnUserCountChangeDelegate(int roomId, int userCount, int spectatorCount)` |
| `OnPlayerToSpectatorDelegate` | `public delegate void OnPlayerToSpectatorDelegate(bool success, int roomId, string user)` |
| `OnSpectatorToPlayerDelegate` | `public delegate void OnSpectatorToPlayerDelegate(bool success, int roomId, string user)` |
| `OnPublicMessageDelegate` | `public delegate void OnPublicMessageDelegate(string message, string user, int roomId, object data)` |
| `OnPrivateMessageDelegate` | `public delegate void OnPrivateMessageDelegate(string message, string user, object data)` |
| `OnModeratorMessageDelegate` | `public delegate void OnModeratorMessageDelegate(string message, string user, object data)` |
| `OnRandomKeyDelegate` | `public delegate void OnRandomKeyDelegate(string key)` |

Campos delegados en `SmartfoxConnector` (mismo nombre que el delegado, sin el sufijo `Delegate`): `OnInit`, `On1XObjectExtensionResponse`, `On1XJSONExtensionResponse`, `On1XStringXExtensionResponse`, `On2XExtensionResponse`, `OnConnection`, `OnConnectionLost`, `OnLogin`, `OnLogout`, `OnJoinRoom`, `OnUserEnterRoom`, `OnUserLeaveRoom`, `OnUserCountChange`, `OnPlayerToSpectator`, `OnSpectatorToPlayer`, `OnPublicMessage`, `OnPrivateMessage`, `OnModeratorMessage`, `OnRandomKey`.

#### `SmartFox.V2X.SmartFox2XInterface : ISmartfoxInterface`

Archivo: `decompiled/SmartFox2XInterface_IDN.cs`. `CreateClient()` registra listeners de `Sfs2X.SmartFox` para: `CONNECTION`, `CONNECTION_LOST`, `EXTENSION_RESPONSE`, `LOGIN`, `LOGIN_ERROR`, `LOGOUT`, `ROOM_JOIN`, `ROOM_JOIN_ERROR`, `SPECTATOR_TO_PLAYER` (+ `_ERROR`), `PLAYER_TO_SPECTATOR` (+ `_ERROR`), `USER_COUNT_CHANGE`, `USER_ENTER_ROOM`, `USER_EXIT_ROOM`, `PUBLIC_MESSAGE`, `PRIVATE_MESSAGE`, `MODERATOR_MESSAGE`. Manejadores: `_OnConnection`, `_OnConnectionLost`, `_OnLogin`, `_OnLoginError`, `_OnLogout`, `_OnExtensionResponse`, `_OnJoinRoom`, `_OnJoinRoomError`, etc., que leen `evt.Params["success"]`, `["reason"]`, `["errorMessage"]`, `["cmd"]`, `["message"]` y reenvían a los delegados `On*` de `SmartfoxConnector`.

### 1.4. Constantes de evento: `Sfs2X.Core.SFSEvent`

Archivo: `deep/SFSEvent.cs`. Son `public static readonly string` con estos valores exactos (selección completa de las constantes de sala/usuario/variables/extensión):

| Constante | Valor |
|---|---|
| `HANDSHAKE` | `"handshake"` |
| `CONNECTION` | `"connection"` |
| `CONNECTION_LOST` | `"connectionLost"` |
| `LOGIN` | `"login"` |
| `LOGIN_ERROR` | `"loginError"` |
| `LOGOUT` | `"logout"` |
| `ROOM_ADD` | `"roomAdd"` |
| `ROOM_REMOVE` | `"roomRemove"` |
| `ROOM_JOIN` | `"roomJoin"` |
| `ROOM_JOIN_ERROR` | `"roomJoinError"` |
| `USER_ENTER_ROOM` | `"userEnterRoom"` |
| `USER_EXIT_ROOM` | `"userExitRoom"` |
| `USER_COUNT_CHANGE` | `"userCountChange"` |
| `ROOM_VARIABLES_UPDATE` | `"roomVariablesUpdate"` |
| `USER_VARIABLES_UPDATE` | `"userVariablesUpdate"` |
| `ROOM_GROUP_SUBSCRIBE` | `"roomGroupSubscribe"` |
| `ROOM_GROUP_SUBSCRIBE_ERROR` | `"roomGroupSubscribeError"` |
| `ROOM_GROUP_UNSUBSCRIBE` | `"roomGroupUnsubscribe"` |
| `ROOM_GROUP_UNSUBSCRIBE_ERROR` | `"roomGroupUnsubscribeError"` |
| `ROOM_NAME_CHANGE` | `"roomNameChange"` |
| `ROOM_NAME_CHANGE_ERROR` | `"roomNameChangeError"` |
| `ROOM_PASSWORD_STATE_CHANGE` | `"roomPasswordStateChange"` |
| `ROOM_PASSWORD_STATE_CHANGE_ERROR` | `"roomPasswordStateChangeError"` |
| `ROOM_CAPACITY_CHANGE` | `"roomCapacityChange"` |
| `ROOM_CAPACITY_CHANGE_ERROR` | `"roomCapacityChangeError"` |
| `ROOM_FIND_RESULT` | `"roomFindResult"` |
| `USER_FIND_RESULT` | `"userFindResult"` |
| `INVITATION` | `"invitation"` |
| `INVITATION_REPLY` | `"invitationReply"` |
| `INVITATION_REPLY_ERROR` | `"invitationReplyError"` |
| `SPECTATOR_TO_PLAYER` | `"spectatorToPlayer"` |
| `SPECTATOR_TO_PLAYER_ERROR` | `"spectatorToPlayerError"` |
| `PLAYER_TO_SPECTATOR` | `"playerToSpectator"` |
| `PLAYER_TO_SPECTATOR_ERROR` | `"playerToSpectatorError"` |
| `PING_PONG` | `"pingPong"` |
| `PROXIMITY_LIST_UPDATE` | `"proximityListUpdate"` |
| `MMOITEM_VARIABLES_UPDATE` | `"mmoItemVariablesUpdate"` |
| `PUBLIC_MESSAGE` | `"publicMessage"` |
| `PRIVATE_MESSAGE` | `"privateMessage"` |
| `MODERATOR_MESSAGE` | `"moderatorMessage"` |
| `ADMIN_MESSAGE` | `"adminMessage"` |
| `OBJECT_MESSAGE` | `"objectMessage"` |
| `EXTENSION_RESPONSE` | `"extensionResponse"` |
| `ROOM_CREATION_ERROR` | `"roomCreationError"` |

(Eventos de buddy en `Sfs2X.Core.SFSBuddyEvent`: `BUDDY_LIST_INIT`, `BUDDY_ADD`, `BUDDY_REMOVE`, `BUDDY_BLOCK`, `BUDDY_ONLINE_STATE_UPDATE`, `BUDDY_VARIABLES_UPDATE`, `BUDDY_MESSAGE`, `BUDDY_ERROR`.)

### 1.5. Despacho en `SystemController` y `ExtensionController`

Archivo: `decompiled/SystemController.cs` (`Sfs2X.Controllers.SystemController : BaseController`). Cada `HandleMessage` construye un `Hashtable` y llama a `sfs.DispatchEvent(new SFSEvent(SFSEvent.<X>, hashtable))`. Eventos despachados, verificados en el archivo:

`HANDSHAKE`, `LOGIN`, `LOGIN_ERROR`, `ROOM_ADD`, `ROOM_CREATION_ERROR`, `ROOM_JOIN`, `ROOM_JOIN_ERROR`, `USER_ENTER_ROOM`, `USER_COUNT_CHANGE`, `USER_EXIT_ROOM`, `ROOM_REMOVE`, `ROOM_VARIABLES_UPDATE`, `USER_VARIABLES_UPDATE`, `ROOM_GROUP_SUBSCRIBE`, `ROOM_GROUP_SUBSCRIBE_ERROR`, `ROOM_GROUP_UNSUBSCRIBE`, `ROOM_GROUP_UNSUBSCRIBE_ERROR`, `ROOM_NAME_CHANGE`, `ROOM_NAME_CHANGE_ERROR`, `ROOM_PASSWORD_STATE_CHANGE`, `ROOM_PASSWORD_STATE_CHANGE_ERROR`, `ROOM_CAPACITY_CHANGE`, `ROOM_CAPACITY_CHANGE_ERROR`, `LOGOUT`, `SPECTATOR_TO_PLAYER`, `SPECTATOR_TO_PLAYER_ERROR`, `PLAYER_TO_SPECTATOR`, `PLAYER_TO_SPECTATOR_ERROR`, `ROOM_FIND_RESULT`, `USER_FIND_RESULT`, `INVITATION`, `INVITATION_REPLY`, `INVITATION_REPLY_ERROR`, `PING_PONG`, `PROXIMITY_LIST_UPDATE`, `MMOITEM_VARIABLES_UPDATE`, más los de buddy (`SFSBuddyEvent`) y los mensajes genéricos del final del archivo: `case GenericMessageType.PUBLIC_MSG` → `SFSEvent.PUBLIC_MESSAGE`; `PRIVATE_MSG` → `PRIVATE_MESSAGE`; `BUDDY_MSG` → `SFSBuddyEvent.BUDDY_MESSAGE`; `MODERATOR_MSG` → `HandleModMessage(sfso, SFSEvent.MODERATOR_MESSAGE)`; `ADMIN_MSG` → `HandleModMessage(sfso, SFSEvent.ADMIN_MESSAGE)`; `OBJECT_MSG` → `SFSEvent.OBJECT_MESSAGE`.

Archivo: `decompiled/ExtensionController.cs` (`Sfs2X.Controllers.ExtensionController : BaseController`). Constantes y despacho:

| Miembro | Detalle |
|---|---|
| `KEY_CMD` | `"c"` |
| `KEY_PARAMS` | `"p"` |
| `KEY_ROOM` | `"r"` |
| `HandleMessage(IMessage)` | lee `content.GetUtfString(KEY_CMD)`, `content.GetSFSObject(KEY_PARAMS)`, y `content.GetInt(KEY_ROOM)` si `ContainsKey(KEY_ROOM)`; rellena el hashtable con `["cmd"]`, `["params"]`, `["sourceRoom"]`, `["room"]` (vía `sfs.GetRoomById`) y `["packetId"]` si `message.IsUDP`; despacha `SFSEvent.EXTENSION_RESPONSE` |

### 1.6. Datos: `SFSObject`, `SFSArray`, `SFSDataWrapper`, `SFSDataType`

Archivos: `deep/SFSObject.cs`, `deep/SFSArray.cs`, `deep/SFSDataWrapper.cs`, `deep/SFSDataType.cs`. Namespace `Sfs2X.Entities.Data`.

**`SFSDataType` (enum, en este orden):** `NULL`, `BOOL`, `BYTE`, `SHORT`, `INT`, `LONG`, `FLOAT`, `DOUBLE`, `UTF_STRING`, `BOOL_ARRAY`, `BYTE_ARRAY`, `SHORT_ARRAY`, `INT_ARRAY`, `LONG_ARRAY`, `FLOAT_ARRAY`, `DOUBLE_ARRAY`, `UTF_STRING_ARRAY`, `SFS_ARRAY`, `SFS_OBJECT`, `CLASS`, `TEXT`.

**`SFSDataWrapper`:** campos `Type` (`int`) y `Data` (`object`).

**`SFSObject : ISFSObject`** — lectura por clave:

| Método | Firma |
|---|---|
| `NewFromBinaryData` | `public static SFSObject NewFromBinaryData(ByteArray ba)` |
| `NewFromJsonData` | `public static ISFSObject NewFromJsonData(string js)` |
| `GetData` | `public SFSDataWrapper GetData(string key)` |
| `GetBool` / `GetByte` / `GetShort` / `GetInt` / `GetLong` / `GetFloat` / `GetDouble` / `GetUtfString` / `GetText` | `public virtual <tipo> Get<Tipo>(string key)` |
| `GetBoolArray` / `GetByteArray` / `GetShortArray` / `GetIntArray` / `GetLongArray` / `GetFloatArray` / `GetDoubleArray` / `GetUtfStringArray` | `public virtual <tipo>[] Get<Tipo>Array(string key)` |
| `GetSFSArray` | `public virtual ISFSArray GetSFSArray(string key)` |
| `GetSFSObject` | `public virtual ISFSObject GetSFSObject(string key)` |
| `GetClass` | `public virtual object GetClass(string key)` |
| `PutNull` / `PutBool` / `PutByte` / `PutShort` / `PutInt` / `PutLong` / `PutFloat` / `PutDouble` / `PutUtfString` / `PutText` | `public void Put<Tipo>(string key, <tipo> val)` |
| `PutBoolArray` / `PutByteArray` / `PutShortArray` / `PutIntArray` / `PutLongArray` / `PutFloatArray` / `PutDoubleArray` / `PutUtfStringArray` | `public void Put<Tipo>Array(string key, <tipo>[] val)` |
| `PutSFSArray` / `PutSFSObject` / `PutClass` / `Put` | `PutSFSArray(string key, ISFSArray val)`, `PutSFSObject(string key, ISFSObject val)`, `PutClass(string key, object val)`, `Put(string key, SFSDataWrapper val)` |
| `ContainsKey` | `public bool ContainsKey(string key)` |
| `GetKeys` | `public string[] GetKeys()` |
| `RemoveElement` | (presente en el decompilado) |
| `Size` | `public int Size()` |
| `GetDump` / `GetHexDump` / `ToJson` | `public string GetDump(bool format)`, `GetDump()`, `GetHexDump()`, `ToJson()` |

**`SFSArray : ISFSArray`** — acceso por índice, con los mismos tipos: `GetBool(int)`, `GetByte(int)`, `GetShort(int)`, `GetInt(int)`, `GetLong(int)`, `GetFloat(int)`, `GetDouble(int)`, `GetUtfString(int)`, `GetText(int)`, variantes `Get*Array(int)`, `GetSFSArray(int)`, `GetSFSObject(int)`, `GetClass(int)`, `AddBool`/`AddByte`/…/`AddUtfString`/`AddSFSArray`/`AddSFSObject`/`AddClass`, `GetWrappedElementAt(int)`, `GetElementAt(int)`, `RemoveElementAt(int)`, `Size()`.

**`LoginRequest` (`Sfs2X.Requests.LoginRequest`, `deep/LoginRequest.cs`):** petición de login con `zone`, usuario y contraseña; es el `IRequest` que `SmartFox.Send` transmite al hacer login.

### 1.7. Entidades: `SFSRoom`, `SFSUser`, `SFSRoomManager`, `SFSUserManager`

**`SFSRoom` (`Sfs2X.Entities.SFSRoom : Room`, `decompiled/SFSRoom.cs`).** Campos protegidos: `id`, `name`, `groupId`, `isGame`, `isHidden`, `isJoined`, `isPasswordProtected`, `isManaged`, `variables`, `properties`, `userManager`, `maxUsers`, `maxSpectators`, `userCount`, `specCount`, `roomManager`. Propiedades: `Id`, `Name`, `GroupId`, `IsGame`, `IsHidden`, `IsJoined`, `IsPasswordProtected`, `IsManaged`, `MaxSpectators`, `Properties`, `UserCount`, `MaxUsers`, `Capacity`, `SpectatorCount`, `UserList`, `PlayerList`, `SpectatorList`, `RoomManager`. Métodos: `GetVariables()`, `GetVariable(string)`, `GetUserByName(string)`, `GetUserById(int)`, `AddUser(User)`, `RemoveUser(User)`, `ContainsUser(User)`, `SetVariable(RoomVariable)`, `SetVariables(List<RoomVariable>)`, `ContainsVariable(string)`, `Merge(Room)`, `FromSFSArray(ISFSArray)` — que lee los índices 0–8 en este orden: `GetInt(0)` (id), `GetUtfString(1)` (name), `GetUtfString(2)` (groupId), `GetBool(3)` (isGame), `GetBool(4)` (isHidden), `GetBool(5)` (isPasswordProtected), `GetShort(6)` (maxUsers), `GetShort(7)` (maxSpectators), `GetSFSArray(8)` (variables).

**`SFSUser` (`Sfs2X.Entities.SFSUser : User`, `decompiled/SFSUser.cs`).** Campos protegidos: `id = -1`, `privilegeId = 0`, `name`, `isItMe`, `variables`, `properties`, `isModerator`, `playerIdByRoomId`, `userManager`, `aoiEntryPoint`. Propiedades: `Id`, `Name`, `PlayerId`, `PrivilegeId`, `IsPlayer` (`PlayerId > 0`), `IsSpectator`, `IsItMe`, `UserManager`, `Properties`, `AOIEntryPoint`. Métodos: `GetPlayerId(Room)`, `SetPlayerId(int, Room)`, `RemovePlayerId(Room)`, `IsJoinedInRoom(Room)`, `IsGuest()`, `IsStandardUser()`, `IsModerator()`, `IsAdmin()`, `IsPlayerInRoom(Room)`, `IsSpectatorInRoom(Room)`, `GetVariables()`, `GetVariable(string)`, `SetVariable(UserVariable)`, `SetVariables(List<UserVariable>)`, `ContainsVariable(string)`, `FromSFSArray(ISFSArray, Room)`.

**`SFSRoomManager` (`Sfs2X.Entities.Managers.SFSRoomManager : IRoomManager`, `deep/SFSRoomManager.cs`).** Campos: `ownerZone` (`string`), `groups` (`List<string>`), `roomsById` (`Dictionary<int, Room>`), `roomsByName` (`Dictionary<string, Room>`), `smartFox` (protegido). Propiedades: `OwnerZone`, `SmartFoxClient`. Métodos: `AddRoom(Room)`, `AddRoom(Room, bool addGroupIfMissing)`, `ReplaceRoom(Room)`, `ChangeRoomName(Room, string)`, `ChangeRoomPasswordState(Room, bool)`, `ChangeRoomCapacity(Room, int, int)`, `GetRoomGroups()`, `AddGroup(string)`, `RemoveGroup(string)`, `ContainsGroup(string)`, `ContainsRoom(object)`, `ContainsRoomInGroup(object, string)`, `GetRoomById(int)`, `GetRoomByName(string)`, `GetRoomList()`, `GetRoomCount()`, `GetRoomListFromGroup(string)`, `RemoveRoom(Room)`, `RemoveRoomById(int)`, `RemoveRoomByName(string)`, `GetJoinedRooms()`, `GetUserRooms(User)`, `RemoveUser(User)`.

**`SFSUserManager` (`Sfs2X.Entities.Managers.SFSUserManager : IUserManager`, `deep/SFSUserManager.cs`).** Campos: `usersByName` (`Dictionary<string, User>`), `usersById` (`Dictionary<int, User>`), `room` (protegido), `sfs` (protegido). Propiedad: `UserCount` (`usersById.Count`), `SmartFoxClient`. Métodos: `ContainsUserName(string)`, `ContainsUserId(int)`, `ContainsUser(User)`, `GetUserByName(string)`, `GetUserById(int)`, `AddUser(User)`, `AddUserInternal(User)`, `RemoveUser(User)`, `RemoveUserById(int)`, `GetUserList()`, `ClearAll()`.

---
## BLOQUE 2 — Estado de sesión, endpoints y controladores en CodeLib.dll

DLL: `CodeLib.dll` (2,4 MB, 1 511 tipos) + `CodeLib.pdb` (7,0 MB). Complementos en `Assembly-CSharpIDN.dll` (`DWAssetLoaderManager`, `DWNetworkSettings`, `SmartfoxConnector`).

### 2.1. `Dewa.DWGlobal` — estado global de sesión

Archivo: `decompiled/Dewa_DWGlobal.cs`. Singleton (`Instance`). Constantes y campos:

| Miembro | Detalle |
|---|---|
| `MAIN_CURRENCY_CODE` | `"CHIP"` |
| `NETWORK_DELAY_TIME` | `3` |
| `MaxRequestTime` | `10f` |
| `AutoRefreshUserBalance`, `TimerRefreshUserBalance` | campos de refresco de saldo |
| `_globalCacheObject`, `_applicationInfo`, `_loginInfo`, `_currencyInfo`, `_globalUserInfo` | campos privados de estado |
| `ListPromotionTexture`, `validShowPromo`, `GlobalJackpot`, `UserOnline` | campos públicos |
| `Table` | `public DWListTableResponse.DWTableInfo Table { get; set; }` — mesa actual |
| `JoinDate` | `public string JoinDate { get; set; }` |
| `AvatarTexture` | `public Texture AvatarTexture { get; set; }` |
| `Internet_Available` | `public bool Internet_Available { get; set; }` |
| `LoginType` | `public DWLoginType LoginType` — `AGENT` si `LoginId` empieza por `"@"`, si no `NORMAL` |
| `GamesInformation` | `Dictionary<int, DWCurrencyResponse.DWGameInfo>` desde `CurrencyInfo.Games` |

Propiedades que delegan en los objetos de respuesta (ver §2.7):

| Propiedad | Origen |
|---|---|
| `DewaNetworkIdentifer` | `Singleton<DWAssetLoaderManager>.Instance.NetworkSettings.serverInputType`, con fallback `"local"` |
| `APIDomains` | getter/setter vía `NetworkSettings.listWebServerUrl` |
| `APISuffix` | vía `NetworkSettings.surfixWebServerUrl` |
| `ApplicationInfo` | `_applicationInfo` (`DWApplicationResponse`) |
| `LoginInfo` | `_loginInfo` (`DWLoginResponse`) |
| `CurrencyInfo` | `_currencyInfo` (`DWCurrencyResponse`) |
| `GlobalUserInfo` | `_globalUserInfo` |
| `LoginId` / `UserId` / `Password` / `SessionId` | delegan en `LoginInfo` |
| `Cookie` / `LiveLobby` / `TournamentLobbyApi` / `TournamentLobbySocket` / `TournamentLobbySocketPort` | delegan en `ApplicationInfo` |
| `SubwebId`, `WebTokenId` | propiedades de sesión |
| `Balance` | `CurrencyInfo.Balance` (0.0 si no hay `CurrencyInfo`) |
| `ExchangedBalance` | `CurrencyInfo.Balance` si `CurrencyCode == "CHIP"`; si no, `ExchangeCurrency(CurrencyInfo.Balance, CurrencyInfo.CurrencyDivide)` |
| `ExchangedCurrencyRate` | `CurrencyInfo.CurrencyDivide` |
| `CurrencyCode` | `(CurrencyInfo.CurrencyCode ?? "").ToUpper()` |

Métodos: `ExchangeCurrency(double source, double exchangeRate)` (estático), `GetAvatarUrl(string userId)` (estático).

**No localizado en `Dewa_DWGlobal.cs`:** no aparece ninguna propiedad/campo con los nombres `IsConnectionLost`, `IsLoggedIn` ni `RoomID` en el decompilado revisado. El estado de conexión SmartFox vive en `SmartfoxConnector.IsConnected` / `IsLoggedIn` (Bloque 1, §1.3), no en `DWGlobal`.

### 2.2. `Dewa.DWSettings` — ajustes locales

Archivo: `decompiled/Dewa_DWSettings.cs`. `SettingName` admite: `SoundEffect`, `BGM`, `PushNotification`, `AutoLogin`, `Vibrate`, `Language`, `Version`, `VersionPatchCode`, `LoginId`, `UpdateNote`. Métodos: `Load()`, `SaveAllSetting()`, `SaveValueWithKey(SettingName, string)`, `GetConfigureInfo(SettingName)`, `GetConfigAsBool(SettingName)`. Valores por defecto vistos: `VersionPatchCode = "39"`, `LoginId = ""`, `AutoLogin = false`.

### 2.3. `Dewa.DWApplicationResponse.SmartFoxServerInfo` — dónde se asigna Host/Port/Zone

Archivo: `decompiled/Dewa_SmartFoxServerInfo.cs` (tipo `Dewa.SmartFoxServerInfo`):

| Miembro | Detalle |
|---|---|
| `Host` | `string` |
| `Port` | `int` |
| `Zone` | `string` |
| `FullHostName` | propiedad |
| `ToString()` | representación del servidor |

La instancia vive en `DWApplicationResponse.SmartFoxInfo` (`public SmartFoxServerInfo SmartFoxInfo { get; set; }`, `deep/DWApplicationResponse.cs`) y se asigna en dos parsers:

1. **Parser JSON (`ParseJson(HTTPResponse _res)`):** lee `val["smart"]` y asigna
   - `SmartFoxInfo.Host = val2.GetString("ssrv")`
   - `SmartFoxInfo.Port = val2.GetUnstableNumberInt32("sport")`
   - `SmartFoxInfo.Zone = val2.GetString("sfzone")`
   En el mismo parser se leen: `Version` (`"version"`), `Cookie` (de la cabecera `set-cookie`; si está vacío, `base.ErrorCode = DWErrorCode.HTTP_WRONG_MIME`), `DownloadLink` (`"downloadlink"`), `AvatarServer` (`"avatarlink"`, con prefijo `"http://"` si no trae esquema), `TutorialLink` (`"tutoriallink"`), `NewsLink` (`"newslink"`), `LoginWebViewLink` (`"loginWebView"`), `IsMaintenance` (`"1".Equals(val.GetString("b"))`), `LiveLobby` (`"lobby"`), `TournamentLobbyApi` (`"tournament_lobby"`), `TournamentLobbySocket` (`"tournament_socket"`), `require_captcha` / `require_captcha_withdraw` → `TurnOnVerifyCapcha` / `DWGlobal.Instance.TurnOnVerifyCapchaWithdraw`. Si `TournamentLobbySocket` está vacío, fallback `"http://toursoc.devsuperteam.com:8080"`; después se separa en `TournamentLobbySocket` (host) y `TournamentLobbySocketPort` (puerto, `"80"` por defecto) dividiendo por `':'`.
2. **Parser legacy por texto:** parsea una cadena con formato `host,port,zone` separada por comas y `':'`; el puerto por defecto es `9339` (`int result = 9339;` si `int.TryParse` falla) y asigna `SmartFoxInfo = new SmartFoxServerInfo { Host = host, Port = result, Zone = zone }`.

Es decir: **ningún host de producción está hard-codeado en `SmartFoxServerInfo`**; host, puerto y zona llegan en la respuesta de aplicación en tiempo de ejecución (claves `ssrv` / `sport` / `sfzone`). Los únicos valores literales de endpoint en este flujo son el puerto por defecto `9339` y el fallback de torneo `http://toursoc.devsuperteam.com:8080`.

### 2.4. `DWNetworkSettings` y `AssetManager.DWAssetLoaderManager`

**`DWNetworkSettings`** (namespace global, `[Serializable] : ScriptableObject`, en `Assembly-CSharpIDN.dll`, archivo `deep/DWNetworkSettings.cs`):

| Campo | Tipo |
|---|---|
| `version` | `string` |
| `patchCode` | `string` |
| `SETTINGS_FILE_NAME` | `const string = "DWNetworkManager.asset"` |
| `surfixWebServerUrl` | `string` |
| `listWebServerUrl` | `List<string>` |
| `pingIP` | `string` |
| `serverInputType` | `string` |
| `sourceAssetBundleURLs` | `string[]` |

**`AssetManager.DWAssetLoaderManager`** (en `Assembly-CSharpIDN.dll`, archivo `deep/DWAssetLoaderManager_IDN.cs`). Propiedades: `NetworkSettings` (`DWNetworkSettings`; el getter lanza `NullReferenceException("DWNetworkSettings not found!")` si es nulo), `APIServerURL`, `SourceAssetBundleURL`, `ServerManifest`, `CLIENT_RESOURCE_FULLPATH`. Métodos: `TrySelectFirstFastAPI(Action<string>)`, `CheckingDomains`, `DoCheckAssetDomain`, `Start`. La URL de comprobación se construye como `{domain}{surfixWebServerUrl}/flash_connection.php?app={serverInputType}&version={version}` y se lee el campo JSON `["link"]` de la respuesta.

### 2.5. Controladores base: `SmartFoxController` y `WebSocketController`

**`Dewa.Controller.SmartFoxController`** (abstracta, `decompiled/SmartFoxController_CodeLib.cs`):

| Miembro | Detalle |
|---|---|
| `Connector` | `public SmartfoxConnector Connector => Singleton<SmartfoxConnector>.Instance` |
| `ConnectionType` | `public SFSInterface ConnectionType { get; private set; }` |
| `IsValid` | `Connector != null && Connector.ConnectionType == ConnectionType` |
| `SmartFoxController(SFSInterface _connectionType)` | constructor |
| `SubscribeEvents(SmartfoxConnector)` / `UnSubscribeEvents(SmartfoxConnector)` | virtuales protegidos |
| `Send(ISmartfoxRequest request)` | virtual |
| `Log(string)` | virtual |
| `OnDestroy()` | virtual |

**`Dewa.Dewa.WebSocketAPI.WebSocketController`** (abstracta, `decompiled/WebSocketController2.cs` — este es el FQN correcto; `WebSocketController_CodeLib.cs` es solo el error de ilspycmd por el FQN incorrecto `Dewa.WebSocketAPI.WebSocketController`):

| Miembro | Detalle |
|---|---|
| `Connector` | `public WebSocketConnector Connector => Singleton<WebSocketConnector>.Instance` |
| `IsValid` | `Connector != null` |
| `SubscribeEvents()` / `UnSubscribeEvents()` | virtuales protegidos |
| `Send(IWebSocketRequest request)` | virtual |
| `SetPingTimeout(float _pingTimeout = 60f)` | virtual |
| `Log(string)` | virtual |
| `OnDestroy()` | virtual |

### 2.6. Lobby por WebSocket: `Dewa.WebSocketAPI.Game.DWLobbyWebSocketController`

Archivo: `deep/DWLobbyWebSocketController.cs` (568 líneas), `DWLobbyWebSocketController : WebSocketController`.

Campos y propiedades:

| Miembro | Detalle |
|---|---|
| `Controller` | `public DWLobbyController Controller` |
| `TableResponseInfo` | `public DWSocketListTableResponse TableResponseInfo = null` |
| `_gameType` | `public int _gameType` |
| `_roomType` | `public string _roomType` |
| `_isRequesting`, `_serverListReceived`, `_serverListRequesting` | `bool` privados |
| `_currentInitTableTask` | `IEnumerator` privado |
| `TableInfos` | `public Dictionary<int, DWListTableResponse.DWTableInfo> TableInfos { get; private set; }` |
| `ListServer` | `public Dictionary<int, DWListTableResponse.DWTableInfo.DWConnectionInfo> ListServer { get; private set; }` |
| `DWLobbyWebSocketController(DWLobbyController _controller)` | constructor; inicializa `TableInfos` y `ListServer` |

**`Connect()` — endpoints literales en código (solo lectura estática; no se contactaron):**

```csharp
string text = DWGlobal.Instance.LiveLobby;                       // de ApplicationInfo.LiveLobby
string dewaNetworkIdentifer = DWGlobal.Instance.DewaNetworkIdentifer; // NetworkSettings.serverInputType
if (dewaNetworkIdentifer == "m_thanpoker" || dewaNetworkIdentifer == "m_development_tournament")
    text = "ws://103.249.162.223:8080/dwLobby/";
else if (string.IsNullOrEmpty(text))
    text = "ws://live.lobbyplay.com:8080/dwLobby/";
string text3 = $"{text}?user={DWGlobal.Instance.UserId}&token=<redacted>";
base.Connector.Connect(text3, 60f);
```

Es decir: la URL base viene de `DWGlobal.Instance.LiveLobby` (respuesta de aplicación, clave `"lobby"`); los fallbacks literales son `ws://103.249.162.223:8080/dwLobby/` (para los identificadores `m_thanpoker` y `m_development_tournament`) y `ws://live.lobbyplay.com:8080/dwLobby/` (si `LiveLobby` está vacío). La conexión lleva query `?user={UserId}&token=<redacted>` y timeout 60 s.

**Eventos y mensajes:**

| Método | Detalle |
|---|---|
| `SubscribeEvents()` / `UnSubscribeEvents()` | suscriben/des-suscriben en `WebSocketConnector`: `OnOpen` → `OnWebSocketOpen`, `OnMessageResponse` → `OnMessageReceived`, `OnClosed` → `OnWebSocketClosed`, `OnError` → `OnError` |
| `OnWebSocketOpen(WebSocket)` | envía handshake: `Send(new WebSocketRequest().Append("event", "#handshake").Append("data", {"authToken": ""}).Append("cid", 1))` |
| `OnWebSocketClosed(WebSocket, ushort code, string message)` | muestra `"RECONNECTING"` y llama a `Connect()` |
| `OnError(WebSocket, Exception)` | `DW.Exception(ex)`, diálogo `"An error occured: ..."`, `"RECONNECTING"`, `Connect()` si no está conectado |
| `OnMessageReceived(WebSocket, string message)` | ignora vacío y `"#1"`; `JsonMapper.ToObject(message)`; `val.GetString("event")` con casos: `"login"` → `RequestRoomList(_gameType, _roomType)`; `"session_timeout"` / `"login_failed"` → diálogo `"Session Timeout, please login again"`, `base.Connector.Disconnect()`, `DWNetworkLogin.BackToLogin()`, `UnloadScene("scene_lobby")`; `"rpc"` → `OnTableDataChanged(val)`; por defecto, si contiene `"rid"` → `OnSetPingTimeOut(val)` |
| `OnSetPingTimeOut(JsonData)` | lee `GetString("rid")` y `data["pingTimeout"]`; `base.Connector.PingTimeOut = num * 0.8f / 1000f` |
| `SendInfoLobby(string eventName, string gameType, int lobbyId)` | envía `WebSocketRequest` con `event = "rpc"`, `data = { c = eventName, d = { gameCode, lobbyId } }` |
| `RequestRoomList(int _gameType, string _roomType)` | si no hay lista de servidores, `SendInfoLobby("lobby.servers", DWGameType.GetCode(_gameType).ToLower(), 0)`; si la hay, `SendInfoLobby("lobby.tables", DWGameType.GetCode(_gameType).ToLower(), ConvertRoomType(_roomType))` |
| `OnServerListReceived` | construye `DWListTableResponse.SmartFoxConnectionInfo` con `Host`, `Port` y `Version` (`(SFSInterface)1` si no se indica) y lo guarda en `ListServer[serverId]` |
| `OnInitTableInfo(JsonData)` | crea `TableInfos` y asigna a cada `DWTableInfo` su `ConnectionInfo = ListServer[tableDetail.ServerId]`; `Controller.UpdateRoomList(new List<DWTableInfo>(TableInfos.Values))` |
| `OnUpdateTableAttributes` | actualiza `dWTableInfo.PlayingPlayerCount = tableInfo.GetUnstableNumberInt32("playersCount")`; lee `IsFull` e `IsForbid` |
| `ConvertRoomType(string)` | conversión del tipo de sala |
| `CancelInitTableTask()`, `SubcribeLobby()` | (presentes en el decompilado) |

### 2.7. Respuestas de API: sesión, saldo y aplicación

**`Dewa.API.Response.DWLoginResponse : DWBaseAPIResponse`** (`deep/DWLoginResponse.cs`). Campos: `NumberOfWrong`, `LoginId`, `Password`, `UserId`, `SessionId`, `IsVerifyPinCode`, `IsVerifyAccountOrPhoneNumber`. Método: `Parse(HTTPRequest, HTTPResponse)`.

**`Dewa.API.Response.DWCurrencyResponse`** (`deep/DWCurrencyResponse.cs`). Campos: `CurrencyCode`, `CurrencyDivide`, `Balance`; incluye el modelo anidado `DWGameInfo` y el diccionario `Games` (`Dictionary<int, DWGameInfo>`, expuesto vía `DWGlobal.GamesInformation`).

**`Dewa.API.Response.DWApplicationResponse`** (`deep/DWApplicationResponse.cs`). Campos: `Version`, `Cookie`, `Domain`, `LiveLobby`, `TournamentLobbyApi`, `TournamentLobbySocket`, `TournamentLobbySocketPort`, `SmartFoxInfo`, `DownloadLink`, `AvatarServer`, `TutorialLink`, `NewsLink`, `LoginWebViewLink`, `IsMaintenance`, `TurnOnVerifyCapcha`, `LastUpdatedAt`. Métodos: `Parse(HTTPRequest, HTTPResponse)` (elige `ParseJson` o el parser legacy), `ParseJson(HTTPResponse)`, `Print()`.

### 2.8. Mesas: `DWListTableResponse.DWTableInfo` y `SmartFoxConnectionInfo`

Archivo: `deep/DWListTableResponse.cs` (2 629 líneas). Clase base y subclases por juego: `DWBlackJackTableInfo`, `DWDominoKelilingTableInfo`, `DWPokerDiceTableInfo`, `DWPokerRazzTableInfo`, `DWQQSpiritTableInfo`, `DWChineseTableInfo`, `DWCapsaTableInfo`, `DWCasinowarTableInfo`, `DWCemeTableInfo`, `DWCKTableInfo`, `DWDominoQQTableInfo`, `DWPokerAllInTableInfo`, `DWPokerHoldemTableInfo`, `DWPokerOmahaTableInfo`, `DWPokerTournamentTableInfo`, `DWSamgongTableInfo`, `DWNiuNiuTableInfo`, entre otras.

**`DWListTableResponse.DWTableInfo`** (base):

| Miembro | Detalle |
|---|---|
| `TableId` | `int` |
| `TableName` | `string` |
| `TableNameAsKey` | `string` |
| `TablePassword` | `string` |
| `PlayingPlayerCount` | `int` |
| `MaxPlayerCount` | `int` |
| `IsPasswordRequired` | `bool` |
| `ConnectionInfo` | `DWConnectionInfo` |
| `ServerId` | `int` |
| `IsForbid` | `bool` |
| `LimitBuyIn` | `double` |
| `IsFull` | `PlayingPlayerCount >= MaxPlayerCount` |
| `IsFast` | `bool` (el nombre contiene `"FAST"`/`"fast"`) |
| `IsConnectionValid` | `ConnectionInfo != null && ConnectionInfo.IsValid()` |
| `Parse(string data)` / `Parse(DWDataTableResponse data)` | virtuales (la base no hace nada) |
| `GetModelName()` | `"DWTableInfo"` |
| `Print()` | `TableId=…, TableName=…, TablePass=…, PlayingPlayerCount=…, MaxPlayerCount=…, IsFast=…, ConnectionInfo=[…]` |

**`DWListTableResponse.SmartFoxConnectionInfo : DWTableInfo.DWConnectionInfo`:**

| Miembro | Detalle |
|---|---|
| `Host` | `string` |
| `Port` | `int` |
| `Zone` | `string` |
| `Version` | `SFSInterface` |
| constructor | `Host = string.Empty`, `Port = 9339`, `Version = (SFSInterface)0` |
| `IsValid()` | `!string.IsNullOrEmpty(Host) && Port > 0` |
| `Print()` | `Host={Host}, Port={Port}, Zone={Zone}, Version={Version}` |

El parseo de conexión en `DWNiuNiuTableInfo.Parse(string)` (patrón representativo) divide el campo de conexión por `':'`: `array3[0]` → `Host`, `array3[1]` → `Port`, y fija `Version = (SFSInterface)1`.

**`DWPokerHoldemTableInfo : DWTableInfo`:** añade `MinBuy` (`double`), `MaxBuy` (`double`), `Ante` (`double`) y `Blind` (`double`). `DWPokerOmahaTableInfo` y `DWPokerAllInTableInfo` siguen el mismo patrón de subclase (sus campos exactos de `Parse` no se desglosaron en este pase; ver §2.10).

### 2.9. Controladores de lobby 2X: Hold'em, Omaha, All-In

Clase base: **`Dewa.Controller.Lobby.DWLobbyNetworkControllerBase : SmartFoxController, DWLobbyControllerInterface`** (`deep/DWLobbyNetworkControllerBase.cs`).

| Miembro | Detalle |
|---|---|
| `_timeOut` | `DWGlobal.Instance.MaxRequestTime` |
| `_joiningCoroutine` | `IEnumerator` |
| `_joiningTable`, `_joinTableOk`, `_isJoining` | `bool` |
| `zoneName` | `string` |
| `LobbyController` | `DWLobbyController` |
| `TableModel` | `DWListTableResponse.DWTableInfo` |
| `JoinTable(DWListTableResponse.DWTableInfo model)` | valida con `IsValidTable(model)`; si no es válida, `OnJoinTableInvalid()` (diálogo `"Invalid table infomation"`); si es válida, `TableModel = model` y `OnJoinTable(model)` |
| `IsValidTable(DWListTableResponse.DWTableInfo)` | abstracto |
| `PreSuperJoinYield(string host, int? port, string zone, string userName, string token, int tableId)` | espera `ChangeServerYield(...)`, comprueba `Connector.IsConnected` e `IsLoggedIn`, registra `SuperJoinYield: host=…, port=…, zone=…, userName=…, token=…, tableId=…` |
| `SuperJoinYield(string host, int? port, string zone, string userName, string token, int tableId)` | abstracto |
| `Ping()` | virtual |
| `CancelJoinTable()` | |
| `OnJoinTable(DWListTableResponse.DWTableInfo)` | lee `table.TableId`, `table.TableName`, `table.IsPasswordRequired`; toma `table.ConnectionInfo as DWListTableResponse.SmartFoxConnectionInfo`; si `smartFoxConnectionInfo.Version == base.ConnectionType`, extrae `Host` y `Port` y arranca `PreSuperJoinYield(host, port, zoneName, DWGlobal.Instance.UserId, DWGlobal.Instance.SessionId, table.TableId)` |
| `OnJoinTableInvalid()`, `_failedConnection()`, `_failedConnectionTimeour()`, `_notLoggedIn()`, `_joinRoomFailed()`, `_joinRoomSuccess()`, `OnConnectionLost()` | manejadores de fallo/éxito |

Las tres subclases de póker (`deep/DWPokerHoldemLobbyController2X.cs`, `DWPokerOmahaLobbyController2X.cs`, `DWPokerAllInLobbyController2X.cs`) comparten esta estructura:

| Miembro | Detalle |
|---|---|
| `zoneName` | `string` (Hold'em lo declara además como `new string zoneName`) |
| `IsValidTable(DWListTableResponse.DWTableInfo)` | sobreescrito |
| `Ping()` | sobreescrito |
| `SubscribeEvents()` / `UnSubscribeEvents()` | suscriben `connector.On2XExtensionResponse` → `OnExtensionResponse`, `connector.OnLogin` → `OnLogin`, `connector.OnJoinRoom` → `OnJoinRoom` (vía `Delegate.Combine` / `Delegate.Remove`) |
| `OnLogin(bool, string, object, string)` | manejador de login |
| `OnJoinRoom(bool, string, int, int)` | manejador de entrada a sala |
| `OnExtensionResponse(string cmd, Room room, ISFSObject data, long packetId)` | si `cmd == "joinRoomByTableId"`: lee `data.GetUnstableNumberInt32("errorCode")` y `data.GetUtfString("errorMessage")`; `_joiningTable = false`; `_joinTableOk = (errorCode == 0)`; si hay error, oculta la carga y muestra `UIManage.ShowMessageDialog("Error", DWLocalizationManager.GetString(errorMessage))` |
| `SuperJoinYield(string host, int? port, string zone, string userName, string token, int tableId)` | sobreescrito |

**`Dewa.Controller.Lobby.DWLobbySocketController : SocketIOController`** (`deep/DWLobbySocketController.cs`): campo `Controller` (`DWLobbyTournamentController`); métodos `OnError`, `OnDisconnect`, `OnExtensionResponse`, `OnGetTourData`, `OnConnection`; suscribe `connector.OnConnection` en `SubscribeEvents` y lo quita en `UnSubscribeEvents`.

### 2.10. Modelos de datos de torneo y asientos

**`CodeLib.Controller.Lobby.Model.DWSocketDataModel`** (`deep/DWSocketDataModel.cs`). Modelos anidados con `Parse(Dictionary)` / `Parse(JsonData)` y claves literales:
- `DWPlayerTourModel`: `Rank`, `PlayerName`, `Chip`, `Prize` (claves `rank`, `playername`, `chip`, `prize`).
- `DWTableDetailModel`: `TableId`, `Rank`, `PlayerName`, `Chip`, `Encrypt` (claves `tabid`, `rank`, `playername`, `chip`, `encrypt`).
- `DWStatusTourModel`: `statusName`, `startTime`, `lateReg`, `remainingTime`, `startingChip`, `entrants`, `playerAmount`, `level`, `tourTime`, `nextLevel`, `timeLeft`, `nextBreak`, `timeBreak`, `endTime`, `playerWinner`, `startSec`, `openReg`.
- `DWPrizeTourModel`, `DWTableTourModel`; método estático `Parse(string, List<object>)`.

**Asientos de Hold'em — `CodeLib.Controller.Games.PokerHoldem.Model.DWPokerHoldemSeatModel`** (`deep/DWPokerHoldemSeatModel.cs`):

| Miembro | Detalle |
|---|---|
| `StatusEnum` | `None, Empty, Waiting, Playing, SB, BB, Ante, Check, Call, Bet, Raise, AllIn, Fold, Win, Lose` |
| `Model` | `DWPokerHoldemModel` |
| `seatNo` | `int` |
| `userId`, `userName`, `avatar` | `string` |
| `chips`, `callChips`, `balance` | `double` |
| `isTurn` | `bool` |
| `status` | `StatusEnum` |
| `dealHoles` | `List<STCardData>` — cartas propias |
| `IsEmpty` | `string.IsNullOrEmpty(userId)` |
| `IsMe` | `userId` igual a `DWGlobal.Instance.UserId` |
| `SeatView` / `PlayerView` | `DWPokerHoldemSeatView` / `DWPokerHoldemPlayerView`, indexados por `seats[seatNo - 1]` / `players[seatNo - 1]` |
| `SeatViewActive` / `PlayerViewActive` / `EnemyCardActive` | propiedades de visibilidad |
| `AddHole(STCardData)` / `ClearHoles()` | gestión de `dealHoles` |
| `ToString()` | `seatNo=…, userName={userId}, NickName={userName}, Chips={chips}, CallChips={callChips}, Balance={balance}` |

Tipos homólogos confirmados solo por nombre en la lista de tipos de `CodeLib.dll` (campos no decompilados en este pase — **no localizados**): `CodeLib.Controller.Games.PokerOmaha.Model.DWPokerOmahaSeatModel`, `CodeLib.Controller.Games.PokerAllIn.Model.DWPokerAllInSeatModel`, con sus vistas `DWPokerOmahaHoleCardView`, `DWPokerOmahaPlayerView`, `DWPokerOmahaSeatView`, `DWPokerAllInHoleCardView`, `DWPokerAllInPlayerView`, `DWPokerAllInSeatView`, y `CodeLib.Controller.Lobby.Model.Model.DWPokerTournamentSeatModel` con `DWPokerTournamentHoleCardView` / `DWPokerTournamentPlayerView` / `DWPokerTournamentSeatView`. El tipo de carta es `Frameworks.Casino.STCardData` (usado en `dealHoles`).

**`CodeLib.Dewa.View.DWGlobalUserInfo : UnityTransform`** (`deep/DWGlobalUserInfo.cs`): campos `UserInfoTransform`, `UserInfoAvatar`, `UserInfoDefaultAvatar`, `UserIdLabel`, `UserBalanceLabel`, `_tweenBalance`; métodos `InitTrans()`, `LoadAvatar()`, `UpdateUserBalance(double, bool, float, bool)`, `_UpdateBalanceLabel()`; el saldo se lee de `DWGlobal.Instance.CurrencyInfo.Balance`, el id de `DWGlobal.Instance.UserId` y el avatar vía `DWGlobal.GetAvatarUrl(DWGlobal.Instance.UserId)`.

---
## BLOQUE 3 — Puentes y servidores locales en Java/DEX

Fuente: `~/workspace/apk_lab/output/analysis/dex_deep.txt` (2 550 líneas, 169 clases con coincidencia) y `dex_deep2.txt`, generados con Androguard en el venv; manifiesto en `manifest_aapt2.txt`. No se decompiló el APK completo (JADX no es práctico aquí); se trabajó clase por clase. Las clases `xp/*` pertenecen a la capa de instrumentación del APK y quedan fuera del alcance de análisis detallado por petición del usuario en cuanto a los archivos excluidos, pero sus nombres de clase, métodos y firmas forman parte de la arquitectura local y se listan aquí tal como aparecen en el DEX.

### 3.1. Aplicación y servicio

**`com.example.hhpokerx.App`** (Application):

| Miembro | Detalle |
|---|---|
| `onCreate()`, `onTerminate()` | ciclo de vida |
| `getInstance()` | singleton |
| `getSelectedRoom()` / `setSelectedRoom(RoomItem)` | sala seleccionada |
| `runServiceWatcher()` | vigilancia del servicio |
| `memoryControl()` | control de memoria |
| `OutOfMemoryException` | manejo de OOM |
| `selectedRoom` | `RoomItem` |
| `dbgWsc` | `DbgWSClient` |
| `dbgWss` | `DbgWSServer` |
| `logsServer` | servidor de logs local |
| `prefs` | preferencias |
| `serviceStartInProgress`, `lastServiceStartAttemptMs`, `SERVICE_START_MIN_INTERVAL_MS` | control de arranque del servicio |

**`com.example.hhpokerx.service.MyService`** (servicio en primer plano exportado, según manifiesto):

| Miembro | Detalle |
|---|---|
| `onCreate()`, `onStartCommand()`, `onBind()`, `onDestroy()` | ciclo de vida |
| `onMessageEvent(CCPackage)` | recibe paquetes CC |
| `onMessageEvent(JSONObject)` | recibe JSON |
| `onServerMessageReceivedFromClient(ChannelHandlerContext, byte[])` | bytes del cliente local |
| `onTrafficReceived(String)` | tráfico |
| `restartCurrentRoom()` | reinicia la sala actual |
| `startDaemon(int)` | arranca daemon con puerto (int) |
| `getCcServer()`, `getPid()`, `getTopActivityPkg()` | |
| `localServer` | `NetServerLocal` |
| `ccServer` | `CCServerController` |
| `daemon`, `shell`, `overlay` | componentes |
| `useProxy` | `boolean` |
| `inbound` / `outbound` | `AtomicLong` (contadores) |
| `balance` | saldo local |
| `currentRoomNum` | número de sala actual |
| `config` | configuración |
| `collectedMessagesToCc`, `collectedMessagesToShell` | mensajes recogidos |

### 3.2. Servidor local Netty: `com.example.hhpokerx.net.NetServerLocal`

| Miembro | Detalle |
|---|---|
| `<init>(int)` | constructor con puerto (int) |
| `start()`, `stop()` | arranque/parada |
| `addHandler(INetServerLocalHandler)` / `removeHandler(INetServerLocalHandler)` | registro de manejadores |
| `sendMessage(ChannelHandlerContext, byte[])` / `sendMessage(byte[])` | envío de bytes |
| `port` | `int` |
| `bossGroup`, `workerGroup`, `executorGroup` | grupos Netty |
| `executorService` | |
| `channelGroup`, `handlers` | canales y manejadores |

Interfaz **`INetServerLocalHandler`**: `onClientConnectedToServer`, `onClientDisconnectedFromServer`, `onServerMessageReceivedFromClient`.

### 3.3. Controlador CC: `com.example.hhpokerx.cc.CCServerController`

| Miembro | Detalle |
|---|---|
| `<init>(String[], Context, Room)` | constructor |
| `sendLogin()`, `sendPing()` | login y ping |
| `sendPkg(int, byte[])` | envío de paquete |
| `sendMessage(byte, byte[])`, `sendMessage(String)` | envío de mensajes |
| `sendSettings(JSONObject)` | envío de ajustes |
| `setConfig(String[])`, `setRoom(Room)` | configuración |
| `handleLoginResponse(CCPackage)`, `handleRedirectMessage(CCPackage)` | respuestas |
| `onMessageReceived(CCPackage)` | recepción |
| `onConnected()`, `onDisconnected()`, `reconnect()` | estado |
| `isConnected()`, `isDisable()`, `setDisable()`, `stop()`, `getClient()` | |
| `client`, `config`, `room`, `seqNumber`, `sendedPing`, `scheduledFuture`, `executorService`, `messageHandlers`, `gson`, `fileId` | campos |

**`com.example.hhpokerx.cc.CCPackage`:** métodos `serialize(CCPackage)`, `deserialize(byte[])`, `parseData()`, `toString()`; campos `data`, `nsequence`, `size`, `timestamp`, `type`, `zlib`. Códecs relacionados: `CCPackageDecoder`, `CCPackageEncoder`, `CCPackageDataCodecs` con `AesDataCodec`, `DirectDataCodec`, `GzipAesDataCodec`, `GzipDataCodec`, e interfaz `ICCPackageDataCodec`.

### 3.4. Módulos `xp/*`: `*Main`, `*BroadcastReceiver`, `WS*Server`, MITM

Patrón por plataforma: cada plataforma tiene una clase `*Main` + un `*BroadcastReceiver` + un servidor WebSocket local `WS*Server`. Servidores WebSocket locales confirmados por nombre en `dex_deep.txt` (clases `WS*Server` / `WSServer`):

`WSDDPokerServer`, `WSQQpokerServer`, `WSSunCityServer`, `WSa888Server`, `WSAcrServer`, `WSCircleServer`, `WSClubGGServer`, `WSCoinPokerServer`, `WSServer` (cop, game, wepoker), `WSHeroPokerServer`, `WSIdnPokerServer`, `WSNEXServer`, `P2UWSServer`, `WSPokerBossServer`, `WSKingServer`, `WSPokerrrr2Server`, `WSPppServer`, `WSQQServer`, `WSSupremaServer`, `WSSwCServer`, `WSClubServer`, `WSWPTServer`, `WSWPTHomeServer`.

Métodos comunes de los `WS*Server`: `onOpen`, `onClose`, `onError`, `onMessage(WebSocket, String)`, `onStart`, `send(String)`; campos `clientConn`, `clients`, `playerId`, `appLoader`. `WSQQpokerServer` y `WSSunCityServer` además tienen `<init>(int)`, `start(int)`, `isWsPathAllowed(String)`, `safeSend(WebSocket, String)`, `sendJsonToLast(String)` y campo `lastClient`.

**`com.example.hhpokerx.xp.master.HHMain`** (constructor `(Application, XC_LoadPackageParam)`): métodos `hookGps`, `hookLocation`, `hookDomainAndPrefs`, `hookSysLibLoad`, `hookver1`, `hookver2`, `loadLibs`, `loadPreferences`, `decryptBody`, `decryptBody2`, `decryptArrayData`, `processBeforeSend`, `processBeforeSend2`, `proceeAfterReceive` (sic), `proceeAfterReceive2`, `processGameLog`, `processGameLog2`, `getKey`, `getRoomName`, `onClientConnected`, `disableXGPush`, `restoreXGPush`, `preventExitCrash`, `preventLoginCrash`, `appPreLoad`, `dumpProtoDesc`, `quit`; campos `_domain`, `_gps_lat`, `_gps_lon`, `_gps_rnd`, `_proxy`, `_srv`, `_ver`, `mCmdParser`, `mGameManager`, `mSpoofer`, `mSpooferAdv`, `broadcastReceiver`, `profile` (`JSONObject`).

**`com.example.hhpokerx.xp.ppp.PPPMain`**: métodos `loadPreferences`, `requestIpAndGps`, `sendMultiTimes(PPPPackage)`, `getGps`, `getIpCheckUrl`, `getRoomName`, `getRoomType`, `onClientRequest(PPPPackage)`, `onServerResponse(PPPPackage)`, `processClubRoomRSP(PPPPackage)`, `sendCaptcha`, `startProxy(String, String)` (devuelve `int`), `onFailure` / `onResponse` (OkHttp); campos `proxy` (`PPPMITMProxy`), `wss` (`WSPppServer`), `gameConnector` (`PPPGameConnector`), `gameData`, `serverCount`, `working_mode`, `PREF_IS_VALID_SERVER`, `PREF_LAST_IP`, `PREF_LAST_PORT`.

**MITM (`xp/ppp/MITM`):**
- `PPPMITMProxy`: constructor `(int, String, int, RoomType, Logger)`; métodos `InterceptorAdd`, `getMitmClient`, `getMitmServer`, `sendPkgToClient`, `sendPkgToServer`, `repoint(String, int)`, `run`, `lostConnectionWithServer`.
- `PPPMITMClient`: métodos `doConnect`, `resolveRemote`, `sendBuffer`, `send(PPPPackage)`, `repoint`, `isConnected`, `isConnecting`, `stop`, `run`; campos `remoteHost`, `remotePort`, `pinnedRemote`, `upstreamChannel`, `buffer`.
- `PPPMITMServer`: constructor `(PPPMITMProxy, Integer, Logger)`; métodos `run`, `send(PPPPackage)`, `disconnectAll`, `isRunning`; campos `localPort`, `bossGroup`, `workGroup`, `channels`, `channelsGroup`.
- `PPPMITMInterceptor`: métodos `onClientRequest(PPPPackage)`, `onServerResponse(PPPPackage)`.
- `PPPPackage`: métodos `parseRaw`, `setRaw(byte[])`, `updateRaw`, `getClassByPkg`, `getField`, `setField`, `msgToJson`, `toLogString`; campos `raw`, `proto_name`, `proto_name_len`, `proto_body`, `pkg_len`, `table_id`, `direction`, `date`, `msg`.
- `PPPMITMProxy$RoomType` (enum): `FishPoker`, `KKPoker`, `PPPoker`.

### 3.5. Puertos y rutas locales confirmados (solo lo verificado en código/cadenas)

| Elemento | Evidencia |
|---|---|
| `127.0.0.1` / `localhost` | 15 ocurrencias de cadenas en `classes.dex` (9), `classes10.dex` (2) y `classes9.dex` (4); incluye las cadenas `NetClientLocal start to 127.0.0.1:` y `Local SOCKS forwarder started on 127.0.0.1:` |
| `SmartfoxConnector` por defecto | `host = "127.0.0.1"`, `port = 9339`, `zone = "BasicExample"` (valores por defecto en `Assembly-CSharpIDN.dll`, no el servidor de producción) |
| `NetServerLocal.<init>(int)` | el puerto se pasa como argumento `int`; no hay un número de puerto hard-codeado en esa firma |
| `WS*Server.start(int)` | el puerto se pasa como argumento `int`; no hay un número de puerto hard-codeado en las firmas muestreadas |
| `MyService.startDaemon(int)` | puerto como argumento `int` |
| `PPPMITMServer.localPort` | campo de puerto local |
| `8080` / `9339` como cadenas | aparecen 1 vez cada una en `classes.dex` (cadenas sueltas, sin contexto de asignación verificado en este pase) |

**No confirmado en este pase:** no se encontró en las firmas/cadenas muestreadas un mapa completo puerto → servidor local (por ejemplo, qué puerto exacto usa cada `WS*Server` o `NetServerLocal` en ejecución); esos valores se pasan como `int` en tiempo de ejecución y no están hard-codeados en las firmas. Queda como punto sin confirmar (ver Bloque 4).

### 3.6. Verificación de referencias DEX → DLL (re-verificado)

Método exacto, ejecutado de nuevo sobre los 16 archivos `classes.dex` … `classes16.dex` de `~/workspace/apk_lab/unpacked/`:

```bash
for f in classes*.dex; do strings "$f" | grep -iE "\.dll|Assembly-CSharp|CodeLib|SmartFox2X" | sort -u; done | sort -u | wc -l
```

**Resultado: 0.** Ninguna cadena `.dll`, `Assembly-CSharp`, `CodeLib` ni `SmartFox2X` aparece en ningún DEX. Esto re-verifica el hallazgo del informe base: **no hay en el DEX ninguna referencia o enlace en código hacia las DLLs de `assets/`**. La capa Java/DEX y la capa .NET/Unity no se enlazan por nombre de DLL en el código DEX revisado; el puente entre ambas no quedó establecido por análisis estático (ver Bloque 4).

---
## BLOQUE 4 — Mapa consolidado de extracción y siguientes pasos

### 4.1. Tabla consolidada: confirmado vs. no confirmado

| Punto de extracción | Estado | Dónde está confirmado |
|---|---|---|
| Conexión SmartFox 2X: `Connect` (4 sobrecargas), `Disconnect`, `Send(IRequest)`, `AddEventListener` / `RemoveEventListener`, `DispatchEvent`, `ProcessEvents` | **Confirmado** | `Sfs2X.SmartFox` (§1.1) |
| Transporte TCP/WebSocket/UDP/BlueBox: `BitSwarmClient.Connect/Send/Disconnect/ForceBlueBox` | **Confirmado** | `Sfs2X.Bitswarm.BitSwarmClient` (§1.2) |
| Despacho de eventos de sala/usuario/variables/extensión en `SystemController` | **Confirmado** | `SystemController.cs`, lista en §1.5 |
| Despacho de extensión con claves `c`/`p`/`r` y `packetId` | **Confirmado** | `ExtensionController.cs` (§1.5) |
| Constantes de evento `SFSEvent` (valores `"handshake"`, `"login"`, `"roomJoin"`, `"extensionResponse"`, …) | **Confirmado** | `deep/SFSEvent.cs` (§1.4) |
| Lectura/escritura de datos: `SFSObject.Get*/Put*`, `ContainsKey`, `GetKeys`; `SFSArray` por índice; `SFSDataType` (21 valores) | **Confirmado** | `deep/SFSObject.cs`, `SFSArray.cs`, `SFSDataWrapper.cs`, `SFSDataType.cs` (§1.6) |
| Entidades `SFSRoom` / `SFSUser` y sus managers (diccionarios por id/nombre) | **Confirmado** | `SFSRoom.cs`, `SFSUser.cs`, `deep/SFSRoomManager.cs`, `SFSUserManager.cs` (§1.7) |
| Delegados `SmartFox.On*Delegate` con firmas exactas | **Confirmado** | `Assembly-CSharpIDN.dll`, `deep/delegates_SmartFox.txt` (§1.3) |
| `SmartfoxConnector`: defaults `127.0.0.1:9339` / `BasicExample`, `ChangeServerYield`, `Login`, `JoinRoom` | **Confirmado** | `decompiled/SmartfoxConnector_IDN.cs` (§1.3) |
| Sesión: `DWGlobal.LoginId/UserId/Password/SessionId`, `Balance`, `CurrencyCode`, `Table` | **Confirmado** | `decompiled/Dewa_DWGlobal.cs` (§2.1) |
| Saldo: `DWCurrencyResponse.Balance`, `CurrencyDivide`, `CurrencyCode` | **Confirmado** | `deep/DWCurrencyResponse.cs` (§2.7) |
| `SmartFoxServerInfo` (`Host`/`Port`/`Zone`) asignado desde JSON (`ssrv`/`sport`/`sfzone`) y parser legacy (puerto por defecto 9339) | **Confirmado** | `deep/DWApplicationResponse.cs` (§2.3) |
| Endpoints: `NetworkSettings.listWebServerUrl`, `serverInputType`, `surfixWebServerUrl`, `version`, `pingIP`, `sourceAssetBundleURLs` | **Confirmado** | `deep/DWNetworkSettings.cs` (§2.4) |
| Lobby WebSocket: URL base `LiveLobby`, fallbacks `ws://103.249.162.223:8080/dwLobby/` y `ws://live.lobbyplay.com:8080/dwLobby/`, query `?user=&token=`, handshake `#handshake`, eventos `login` / `session_timeout` / `login_failed` / `rpc`, `lobby.servers` / `lobby.tables` | **Confirmado** | `deep/DWLobbyWebSocketController.cs` (§2.6) |
| Mesas: `DWTableInfo` (`TableId`, `TableName`, `PlayingPlayerCount`, `MaxPlayerCount`, `ServerId`, `IsFull`, `IsForbid`, …) y `SmartFoxConnectionInfo` (`Host`/`Port`/`Zone`/`Version`, puerto por defecto 9339) | **Confirmado** | `deep/DWListTableResponse.cs` (§2.8) |
| Flujo de unión a mesa: `JoinTable` → `OnJoinTable` → `PreSuperJoinYield` → `ChangeServerYield` → `Login(userName, token)`; `OnExtensionResponse` con `cmd == "joinRoomByTableId"`, `errorCode`, `errorMessage` | **Confirmado** | `deep/DWLobbyNetworkControllerBase.cs`, `DWPokerHoldem/Omaha/AllInLobbyController2X.cs` (§2.9) |
| Asientos Hold'em: `DWPokerHoldemSeatModel` (`seatNo`, `userId`, `chips`, `callChips`, `balance`, `status`, `dealHoles: List<STCardData>`, `AddHole`/`ClearHoles`) | **Confirmado** | `deep/DWPokerHoldemSeatModel.cs` (§2.10) |
| Modelos de torneo: `DWSocketDataModel` (`DWPlayerTourModel`, `DWTableDetailModel`, `DWStatusTourModel`, …) | **Confirmado** | `deep/DWSocketDataModel.cs` (§2.10) |
| Servidores locales Java: `NetServerLocal` (Netty), `CCServerController`/`CCPackage`, `MyService`, `App`, `WS*Server` (patrón por plataforma), MITM PPP | **Confirmado** | `dex_deep.txt`, `dex_deep2.txt` (§3.1–§3.4) |
| Sin referencias DEX → DLL: 0 cadenas `.dll` / `Assembly-CSharp` / `CodeLib` / `SmartFox2X` en los 16 DEX | **Confirmado** | Re-verificación en §3.6 |
| Campos de asiento/carta de Omaha y All-In (`DWPokerOmahaSeatModel`, `DWPokerAllInSeatModel`) | **No confirmado** | Tipos confirmados por nombre en la lista de `CodeLib.dll`; campos no decompilados en este pase (§2.10) |
| Campos `Parse` exactos de `DWPokerOmahaTableInfo` / `DWPokerAllInTableInfo` | **No confirmado** | Subclases confirmadas por nombre; desglose de `Parse` no realizado en este pase (§2.8) |
| `IsConnectionLost` / `IsLoggedIn` / `RoomID` en `DWGlobal` | **No localizado** | No aparecen en `Dewa_DWGlobal.cs`; el estado de conexión vive en `SmartfoxConnector` (§2.1) |
| Mapa puerto → servidor local (qué puerto usa cada `WS*Server` / `NetServerLocal` en ejecución) | **No confirmado** | Los puertos se pasan como `int`; no están hard-codeados en las firmas muestreadas (§3.5) |
| Puente DEX ↔ DLL (cómo la capa Java invoca la capa .NET) | **No confirmado** | 0 referencias en DEX; no se estableció por análisis estático (§3.6) |
| Hosts de producción reales de SmartFox / API | **No confirmado** | Los endpoints se rellenan en tiempo de ejecución desde respuestas de servidor; solo hay defaults y fallbacks literales (§2.3, §2.6) |
| Comportamiento en ejecución (tráfico real, handshake real, valores de `SFSObject` en vivo) | **No confirmado** | Sin ejecución, por diseño del laboratorio |

### 4.2. Limitaciones

- **Sin ejecución:** no se instaló ni se ejecutó el APK, las DLLs, los `.so` ni los `.js`; no hay tráfico real ni valores en vivo. Todo lo anterior es estructura de código, no comportamiento observado.
- **Muestreo .NET:** se decompilaron los tipos relevantes para los cuatro bloques, no los 8 422 tipos totales de las DLLs (`SmartFox2XIDN.dll` 372 + `Assembly-CSharpGG.dll` 3 924 + `Assembly-CSharpIDN.dll` 2 601 + `Assembly-CSharpQQ.dll` 614 + `CodeLib.dll` 1 511). Pueden existir otros controladores de lobby/juego no revisados.
- **JADX limitado:** la decompilación completa del APK con JADX no fue práctica (timeout de 120 s por clase en una VM de 1,5 CPU / ~6 GB RAM); el DEX se trabajó con Androguard y decompilación acotada por clase.
- **PDB con poco valor añadido:** `CodeLib.pdb` (7,0 MB, 1 616 rutas `.cs` bajo `D:\DELL\Work\Dewa\…`) apenas cambió el decompilado (8 líneas en `DWGlobal` en la fase anterior); ilspycmd se usó con `--use-varnames-from-pdb` donde aplicaba.
- **Cadenas DEX:** la búsqueda de cadenas es un método de solo lectura sobre los DEX; no prueba ausencia de enlaces construidos dinámicamente en tiempo de ejecución (por ejemplo, nombres de clase/DLL ensamblados por concatenación).
- **Decompilación imperfecta:** algunos archivos contienen artefactos de ilspycmd (`Unknown result type`, `Expected O, but got Unknown`); las firmas y constantes citadas son las legibles y verificadas, no inferencias.

### 4.3. Siguientes pasos concretos en laboratorio (sin servidores reales ni cuentas reales)

1. **Mock local de SmartFox 2X:** levantar en la VM un servidor TCP/WebSocket local que hable el protocolo SFS2X (handshake `HANDSHAKE`, `LOGIN`, `ROOM_JOIN`, `EXTENSION_RESPONSE` con claves `c`/`p`/`r`) y alimentar `SmartfoxConnector` con `host = 127.0.0.1`, `port = 9339`, `zone = BasicExample` (los defaults confirmados), para observar el flujo `ChangeServerYield` → `Login` → `JoinRoom` sin tocar servidores reales. La lista de eventos a emular está en §1.4–§1.5.
2. **Mock de lobby WebSocket:** servidor WebSocket local en `ws://127.0.0.1:<puerto>/dwLobby/` que responda a `#handshake` y a `rpc` (`lobby.servers`, `lobby.tables`) con `ListServer`/`TableInfos`, para verificar el parseo de `SmartFoxConnectionInfo` (`Host`/`Port`/`Zone`/`Version`) sin usar los fallbacks literales del §2.6.
3. **Completar los no confirmados:** decompilar `DWPokerOmahaSeatModel`, `DWPokerAllInSeatModel`, `DWPokerOmahaTableInfo.Parse`, `DWPokerAllInTableInfo.Parse` y `DWPokerTournamentSeatModel` con ilspycmd, y buscar en el DEX los sitios de instanciación de `NetServerLocal` y `WS*Server` (constantes `int` en el bytecode) para cerrar el mapa de puertos locales.
4. **Buscar el puente DEX ↔ DLL:** rastrear en el DEX referencias a `UnityPlayer`, `System.loadLibrary`, `DexClassLoader` y a las clases `com.example.hhpokerx.*` que inicien la actividad Unity, para determinar cómo se carga la capa .NET sin referencia literal a DLL.
5. **Revisión de hallazgos de seguridad (solo estática):** documentar y, si se decide, verificar en el mock que `SmartfoxConnector.Login` registra la contraseña en `Debug.Log`, que el manifiesto permite `usesCleartextTraffic=true` y `allowBackup=true`, y que el manifiesto declara `xposedmodule=true` con `xposeddescription="Poker game helper"`.

---

*Fin del informe profundo. Todos los nombres, firmas y valores citados proceden de los archivos decompilados listados en el encabezado y en cada sección; lo no localizado se marca explícitamente como tal.*
