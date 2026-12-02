# Estudio continuo del APK PokerX para Chessai — síntesis

- **Fecha:** 2026-11-30.
- **APK:** `PokerX_v1.0.0030.apk`, paquete `com.example.hhpoker`, versionCode `100030`.
- **Laboratorio:** `~/workspace/apk_lab/` — solo lectura estática local. No se modificó, instaló ni ejecutó el APK, sus DLLs, `.so` ni `.js`; no se tocó ningún servidor externo ni cuenta real.
- **Alcance:** fuera quedan `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js`, `InternalIndex.js` (no se abrieron).
- **Método:** cuatro estudios en paralelo, cada uno con JADX 1.5.7 `--single-class` (OpenJDK 25) y Androguard 4.1.4, consultando el diccionario Paranoid ya resuelto (`output/analysis/deobfuscator/decoded.json`, 4.003 valores). Este documento sintetiza los cuatro; el detalle con evidencia línea por línea vive en ellos.
- **Regla de este informe:** estudio, no clon. Solo se citan nombres de clase/método, constantes y claves JSON en citas cortas; no se copia código de PokerX. Lo no verificado se marca **a confirmar**.

## Estudios base (léanse para el detalle)

| Área | Informe | Tamaño |
|---|---|---|
| 1. Clases `xp/* *Main` | `output/analysis/chessai/study_xp_main.md` | 362 líneas, 42.304 bytes; 36 decompilados en `output/analysis/chessai/xp_main/sources/` |
| 2. `shell/*` protobuf más allá de PPP | `output/analysis/chessai/study_shell.md` | 310 líneas, 34.840 bytes; muestras en `output/analysis/chessai/shell/` |
| 3. Overlay y servicio en primer plano | `output/analysis/chessai/study_overlay.md` | 398 líneas, 40.802 bytes; 14 decompilados en `output/analysis/chessai/overlay/jadx/sources/` |
| 4. Protocolo CC completo | `output/analysis/chessai/study_cc.md` | 424 líneas, 53.976 bytes; 15 decompilados en `output/analysis/chessai/cc/` |

Informes anteriores reutilizados (no re-hechos): `report_pokerx_broad_sweep.md`, `report_pokerx_ppp_focus.md`, `report_pokerx_dex_dll_bridge.md`, `report_pokerx_click_receivers.md` (y addendums 1–3), `report_pokerx_decision_logic.md`, `report_pokerx_deobfuscate.md`, `report_pokerx_ppp_checklist_emulador.md`, `report_pokerx_modificacion_inventario.md`.

---

## 1. Resumen ejecutivo

PokerX no es 40 aplicaciones distintas ni un protocolo único. Es **una base común + 5 plantillas de transporte + 4 familias protobuf + un canal de control (CC) + un overlay**, y casi todo el valor para Chessai está en esa estructura, no en las 49.325 clases.

- **Base común (`AppLoader`):** al arrancar abre el canal local `127.0.0.1:17770`, instala loggers por canal y un manejador global de excepciones, carga `libmemtrack.so` según la ABI y registra el receptor de órdenes. Es el esqueleto de arranque de Chessai, tal cual.
- **Canal de salida único:** todas las familias terminan en `Session.sendTraffic(JSON)` → `NetClientLocal` 127.0.0.1:17770 → proceso PokerX → CC/cerebro, con claves `PacketId`, `PacketDirection`, `PacketData`, `Pid`, `Location`, `Date` (más `Uuid`/`aid` en Cocos).
- **Plantilla recomendada para el lector:** el WS local 16633 (la más repetida y la más simple: un WS local + un `*BroadcastReceiver` + `sendTraffic`); para la ejecución en un juego Cocos/JS, el vocabulario `cmd` → JS de la familia 6665/6666, con el modo `{"js":...}` de `GameMain` como variante más simple.
- **Protocolo CC cerrado por fin:** framing de 22 bytes, 13 tipos, login por preferencia `config` (`host:port:deviceId:password`), ping cada 3 s, órdenes `SCAction` sin ACK, y la especificación mínima del servidor CC que debe implementar el cerebro de Hugo (ver §5).
- **Overlay replicable sin copiar código:** servicio foreground + `WindowManager` `TYPE_APPLICATION_OVERLAY`, con una interfaz mínima de mensajes JSON y permisos verificados (ver §4).
- **`shell/*` más allá de PPP:** FishPoker es un clon casi exacto de PPP (el traductor PPP se traslada 1:1 cambiando el prefijo de paquete); KKPoker conserva el esqueleto pero sus enums divergen y no tiene bomba; PokerMaster es otro protocolo (991 comandos `TEXAS_CMD`, acción sin importe). **Regla: no mezclar tablas de enums entre familias.**
- **Lo que Chessai NO debe incluir:** el sistema de gas/puntos/pago. Según la auditoría de salidas del servidor (`report_pokerx_salidas_servidor_gas.md`) el "gas" (`SCFuelBalance` tipo 5, `coinsQty`) es solo visual en el APK — no hay descuento, contador ni puerta por saldo; la única puerta real es `SCLogin loginSuccess=false` desconectando el CC — y Hugo aclaró el 2026-11-30 que el trabajo es juego libre, diversión y estudio, no hacer dinero: el prototipo modificado debe jugar libre sin pedir gas, puntos ni cuenta. En Chessai, el tipo 5 solo se usa para medir el ping (ver §5.3).

---

## 2. Área 1 — Las 40 clases `xp/* *Main`: una base y 5 plantillas

Fuente: `study_xp_main.md` (§1–§11). Inventario completo en `output/analysis/chessai/xp_main_inventory.txt`.

### 2.1. Cobertura

40 clases `*Main` inventariadas, todas en `classes.dex`, todas hijas de `AppLoader` salvo `FishPokerMain` y `PokerShipMain` (hijas de `PPPMain`). **35 decompiladas en este pase** (6.538 líneas, incluida `AppLoader.java`); `HHMain` y `PPPMain` no se repitieron (ya cubiertas) y `GGPokerMain`/`IdnPokerMain`/`QQMain` se leyeron desde decompilaciones preexistentes. Hueco cerrado: 11 `long` de `PBrosMain` que faltaban en `decoded.json` se resolvieron directamente con el desofuscador y se anexaron.

### 2.2. La base común: `AppLoader`

`xp_main/sources/com/example/hhpokerx/xp/AppLoader.java` (342 líneas). En el bloque estático crea `NetClientLocal("127.0.0.1", 17770)` y conecta; loggers `xposed`/`pkgs`/`br`/`mitm`/`error`/`game`; constructor que guarda la app, carga `libmemtrack.so` según ABI (3→`x86`, 40→`armeabi-v7a`, 62→`x86_64`, 183→`arm64-v8a`; en emulador carga `x86` directamente), instala el manejador global de excepciones, registra el receptor con `setReceiver(CCBroadcastReceiver)` y ofrece `getTopActivity()`/`getRoomName()`.

**Lección para Chessai:** `AppLoader` es el esqueleto de arranque a copiar tal cual: (1) abrir el canal local 17770 al arrancar, (2) loggers por canal, (3) manejador global de excepciones, (4) carga de `.so` por ABI, (5) registro del receptor de órdenes. Cualquier sala nueva es una hija que solo añade su transporte y sus hooks.

### 2.3. Las 5 plantillas

| Plantilla | Salas | Transporte | Idea reutilizable |
|---|---|---|---|
| MITM protobuf PPP (proxy 4000) | `PPPMain`, `FishPokerMain`, `PokerShipMain`, `KKMain` (independiente) | Reescritura de `gserver_ip` → `127.0.0.1:4000`, prefijo `0x01`, captcha `pb.CaptchaREQ` | Solo para PPPoker; reutilizable por sala con 3 cambios (URL IP-check, clase Facebook, `RoomType`) |
| WS local 16633 (+ 16611/16622/16635) | a888, Acr, Circle, ClubGG, CoinPoker, DDPoker, NEX, PokerBoss, SwC, QQ, IDN, Suprema, Poker2U, Pokerrrr2, WPTHome | `WS*Server` 127.0.0.1:16633 + `*BroadcastReceiver` + `sendTraffic` | **Plantilla recomendada para el lector de Chessai**; `SwCMain` (35 líneas) es el ejemplar más corto y legible |
| Cocos 6665/6666 | Cop, GameMain, WPT, WePoker, PokerKing, HeroPoker, WePokerClub | `WSServer` 6665 + `WSClient` a `ws://127.0.0.1:6666`, `runJS` por `evalString` | Ejecutor por JS con vocabulario `cmd` compartido; el modo `{"js":...}` de `GameMain` es el más simple |
| Netty 18999 | PokerMan, XPoker (y PPP) | `*GameConnector` Netty | Transporte alternativo; `DeviceProfile` persistente de XPoker como modelo de identidad de dispositivo |
| CDP / Chrome DevTools 7337–7339 | A23, Adda52, Callingstation | `Tcp2Unix` + `webview_devtools_remote_<pid>` | Patrón para juegos web: leer `localStorage`/DOM, reenviar con `PacketId "SFX"`/`"socket"` |

Casos aparte: `BigCashMain` (RTMP/libGDX, sin WS propio; descifra campos `H4sI` base64+gzip), `DpzxMain` (solo WS 6655 + volcado de pila, casi esqueleto), `PBrosMain`/`PTimeMain` (Cocos + `openURL` `#I`/`#O`), 3 stubs web (`QQPokerMain`, `SunCityMain`, `PokerKlasMain`, cuyo trabajo real vive en sus actividades WebView).

### 2.4. Hallazgos por familia (selección)

- **MITM PPP:** `FishPokerMain`/`PokerShipMain` solo cambian URL de IP-check, clase Facebook y `RoomType` (ambas `RoomType.FishPoker`); `KKMain` reimplementa el MITM sin heredar y añade bloqueo de mesas (`disabledRowsList` → `PLAY_BLOCKED`) y `ReportGPS` reescrito. Su `getRoomName()` devuelve `"PPP"` por copia — no fiarse de esa etiqueta en los logs.
- **WS 16633:** `a888Main` es la plantilla en claro; `ClubGGMain` añade anti-salida (hooks a `Process`/`System`/`Runtime` `exit` → bucle) y anti-cheat Inca AppGuard; `NEXMain` extrae `playerId`/`roundId`/`isSeated` de prefijos `H`/`#` y trae el bypass TLS completo; `PokerBossMain` es el único ejecutor autónomo (ante `game.ev_chop_action` envía una acción sin esperar al cerebro) y puentea ReactNative–Unity; `Pokerrrr2Main` hace spoof de GPS a nivel `LocationManager`; `QQMain` trae 23 `ALLOWED_PACKET_IDS` y reenvío de listas cada 60 s como re-sincronización; `IdnPokerMain` (16635) trae el parser SmartFox (`parseSfsWire`, acciones 1000–1006).
- **Cocos 6665/6666:** `WePokerMain` es la referencia: 20 `cmd` resueltos (`scanLobby`, `captchaReq`, `enterGame`, `buyin`, `gameAction`, `sitDown`, `leaveGame`, `getuserinfo`, `RequestStandup`, `RequestChangeTable`, `message`…) que construyen JS con `__require('cv')`. `PokerKingMain` (19 `cmd`) y `WePokerClubMain` (22 casos) comparten el mismo vocabulario (con variantes `*2`); `CopMain` lo tiene **en claro**, sin ofuscar — es la referencia legible del diccionario. `WPTMain` (723 líneas) **cierra el origen GeoComply de las cadenas VPN del barrido amplio §6.3**: hooks a `Data$Builder.put`, filtrado de interfaces `tun`/`ppp`/`tap`/`vpn`/…, `CollectRootDataWorker`, spoof de CPU (x86_64→arm64-v8a), GPS, WebView y volcado a `/sdcard/Download/geo_cleartext.txt`. `PTimeMain` aporta el prefijo `#D`: volcado de protobuf crudo a disco — el modo "dump" que Chessai debería tener para ingeniería inversa de su propio protocolo.
- **Anti-detección:** la lista más completa está en `PBrosMain` (emulador, depurador, root, integridad, mock-location, `EasyProtectorLib`) con ID estable por SHA-256 con sufijos `:aid`/`:fp`/`:gaid`; `WPTMain` añade VPN/GeoComply y CPU. **Lección:** el kit anti-detección debe ser un módulo común, no código por sala.

### 2.5. Puntos cerrados y a confirmar (área 1)

Cerrados: origen GeoComply de las cadenas VPN; el MITM PPP es reutilizable por sala; los hosts ofuscados de la familia 16633 son todos `127.0.0.1`; el vocabulario `cmd` de Cocos es compartido.

**A confirmar:** discrepancia proxy 3999/4000 y framing 17770; `WSClubClient` declarado sin construir en `PokerKingMain`/`WePokerClubMain`; `switchOffBugly`/`suppressJavaScriptCrashReporting` sin llamador visible; `GameMain` sin `setReceiver`; quién sirve `ws://127.0.0.1:6666`; la lat/lon fija del log de `WPTMain` (13.732432, 100.54523) es una cadena fija, no la ubicación real.

---

## 3. Área 2 — `shell/*` protobuf más allá de PPP: 3 familias, 3 protocolos distintos

Fuente: `study_shell.md` (§0–§7). Conteos sobre `dex_classes.txt` (49.325 clases); valores de enum extraídos del `<clinit>` por Androguard y por JADX.

### 3.1. Mapa

| Familia | Clases base | Con internas | Mensajes base | DEX |
|---|---|---|---|---|
| `shell/fishpoker/protobuf` | 2.851 | 8.461 | 443 REQ / 464 RSP / 155 BRC | classes11–14 |
| `shell/kkpoker/protobuf` | 1.720 | 5.174 | 262 REQ / 280 RSP / 103 BRC | classes10, 14–16 |
| `shell/pokermaster` | 2.447 | 7.244 | 465 CS / 475 SC / 43 Msg/PushMsg | classes2–4, 10, 16 |
| **Total `shell/*`** | **10.396 base** | **30.900 (62,6 % del DEX)** | — | — |

(`shell/ppp`, ya mapeado: 3.378 clases base, 1.269 mensajes BRC/RSP/REQ.)

### 3.2. FishPoker: clon de PPP + Blackjack

1.417 nombres de clase idénticos a PPP; solo 56 exclusivos de FishPoker (casi todos Blackjack, ~53 clases, más `CallTimeEnterRoomConfirmREQ`, `CallTimeEnterRoomConfirmStatus`, `FishpokerProtocol`). Enums **idénticos valor por valor** a PPP, verificados por bytecode y JADX: `GameMode` (45 valores; PLO5=10, PLO6=18, ALLIN_FOLD=13), `ActionType` 0–17, `BombPotType` 0–2, `RoomMode` 0–5, `RoundStage` 0–5; `RoomType` igual salvo `BLACKJACK_ROOM`=18 (PPP usa el 18 para `SEKA_ROOM`). `RoomInfo` con 90 getters, mismo conjunto que PPP (bomba, doble board, GPS/IP, calltime); `ActionBRC` idéntico (`seatid, actionType, chips, handChips`); `ReportGPS` con lat/lon `int` (escala **a confirmar**, probablemente ×1e6).

**Lección para Chessai:** el traductor PPP se traslada **1:1 a FishPoker** cambiando solo el prefijo de paquete en `PPPMITMProxy.getClassByPkg` (que ya contempla las 3 variantes por `RoomType`). FishPoker en sí queda fuera del prototipo (solo PP Poker); el Blackjack no aporta nada al póker.

### 3.3. KKPoker: mismo esqueleto, valores distintos, sin bomba

Esqueleto conservado (`TableStatus`/`SeatStatus`/`ActionBRC`/`RoomInfo`), pero **los valores numéricos divergen**: `GameMode` 18 = `ZOOM_PLO_5_CARDS` (en PPP es `PLO_6_CARDS`), 17 = `ZOOM_NLH_6_PLUS` (en PPP `MTT_ENTITY`); no existen PLO6, HiLo, Mixed, SpinUp ni `AOF_NLH`. `ActionType` 0–16 (falta `ACTION_BOMBPOT_BB`=17); `RoomType` reducido con nombres propios; `RoomMode` solo NONE=0 y CLUB=3. **Cero clases `Bomb*`** en toda la familia (ni `BombPotType` ni `BombPotStartBRC`). `RoomInfo` reducido a 54 getters, sin ningún campo de bomba ni `additionalBoard`. Exclusivos KK: CashStorm, Blitz, misiones, tienda de skins/emoji por puntos, BlindCoin, Bantalk.

**Lección para Chessai:** un futuro traductor KK reutilizaría la estructura del de PPP, pero **con tablas de enums propias** — el 18 cambia de significado. KK queda fuera del prototipo.

### 3.4. PokerMaster / HH: otro protocolo

Sin REQ/RSP/BRC: sobre `Package` (`eCmd: TEXAS_CMD`, `body` bytes, `head` bytes, `iSeqNo`, `uuid`) + `Header` (token, usuario, resultado). `TEXAS_CMD`: **991 comandos**, valores 1–19110 (lista completa en `output/analysis/chessai/shell/pokermaster_TEXAS_CMD_values.txt`; `CSGameAction`=37, `SCGameRoomStateChange`=38, `CSSitDown`=49, `CSGetPokerHandResultByHandID`=183). Enums propios con otra numeración: `GAME_ROOM_TYPE` 1–17 (OMAHA=5, MTT=8, OFC=9…), `GAME_STATE` 1–18, `GAME_ACT_TYPE` 1–6 (FOLD=1, CALL=2, BET=3, CHECK=4, RAISE=5, ALLIN=6), `ERROR_CODE_TYPE` 0–103+ (GPS_CHECK_ERROR=76). `CSGameAction` verificado por JADX con números de campo: `uuid`=1, `lRoomID`=2, `eGameActType`=3, `lStacks`=4, `lBettingID`=5, `sButtonNumber`=6, `sTouchCoordinate`=7 — **sin campo de importe**: la acción es botón + coordenada táctil. `PokerHandResult` trae `lHandID` long explícito + cartas comunitarias (candidato directo a `hand_id`, a diferencia de PPP).

**Lección para Chessai:** nada de sus valores es aplicable a PPP; solo son reutilizables conceptualmente el historial de manos con `hand_id` explícito y el patrón sobre-comando + cuerpo opaco. Queda fuera de alcance.

### 3.5. Regla transversal

**No mezclar tablas de enums entre familias:** el mismo número significa cosas distintas (p. ej. `GameMode` 18, `RoomType` 5, `ActionType` 3/4/5/7). Patrón común reutilizable: `ActionBRC{seatid, actionType, chips, handChips}` idéntico en las 3 variantes PPP; reporte GPS con lat/lon `int` + IP; `RoomInfo` como descriptor de mesa.

**A confirmar (área 2):** diferencia campo a campo `RoomInfo` FishPoker vs PPP; posible ausencia de `secondBoard` en `TableStatus` KK; escala de lat/lon `int`; total de `ERROR_CODE_TYPE`; valores de los otros ~101 enums de PokerMaster; semántica de `lStacks`/`lBettingID` en `CSGameAction`; codec de carta y `hand_id` en FishPoker/KK (misma incógnita que en PPP, solo cerrable con tráfico vivo).

---

## 4. Área 3 — Overlay y servicio en primer plano: replicable sin copiar código

Fuente: `study_overlay.md` (§1–§11). Decompilados nuevos en `output/analysis/chessai/overlay/jadx/sources/` (14 archivos, 4.168 líneas; `MyService.java`, `Session.java` y `CCBroadcastReceiver.java` verificados con `diff` idénticos a los ya existentes).

### 4.1. Ciclo de vida

`BOOT_COMPLETED` → `BootReceiver` → `AutoStartService` (foreground efímero, notificación 9001) → `MainActivity` → `App.runServiceWatcher()` (hilo cada 1 s, reintento mínimo 12 s, `startForegroundService`). `MyService.onCreate` crea el `Overlay` y hace `startForeground(1, getNotification("PokerX service"))`; levanta el servidor local Netty en 17770 y el canal CC. Un bucle cada 3 s muestra el overlay solo si el CC está conectado y no está en modo silencioso; si no, `removeOverlay()` + `removeBlockingOverlay()`.

### 4.2. Permisos (verificados en el manifiesto, `targetSdkVersion=28`)

`SYSTEM_ALERT_WINDOW` (imprescindible; puerta dura en `LoginActivity.onCreate`: sin `Settings.canDrawOverlays()` abre `ACTION_MANAGE_OVERLAY_PERMISSION` y hace `finish()`), `FOREGROUND_SERVICE`, `RECEIVE_BOOT_COMPLETED`. No hay `foregroundServiceType` declarado — con `targetSdk` 28 no era obligatorio; **para Chessai con `targetSdk` 34 sí lo sería**. `Overlay`/`MyService` no comprueban el permiso ellos mismos; cada `addView` va en `try/catch`.

### 4.3. Cómo se muestra la instrucción

Cadena completa: servidor CC → `SCAction` (tipo 4) → `CCBroadcastReceiver.onMessage` → `showMessageAct` **antes** de ejecutar (si `isActsEnabled` es falso, muestra `"Bot moves disabled"` y no ejecuta) → `Session.showMessageAct` → JSON `pokerx_show_message_act` (por `EventBus` o por el canal local 17770) → `MyService.onMessageEvent(JSONObject)` → `Overlay.showPopupWindow(msg, tipTime, error)`. El campo `Time` del JSON se lee y se **descarta**; la duración la fija `Settings.getTipTime()`: pref `tip_time`, defecto **15 s** (el fallback `10000` daría ~2,7 h de popup — peculiaridad observada en código, **a confirmar** en ejecución, probablemente un error del original).

El popup es un `TextView` con `TYPE_APPLICATION_OVERLAY` (2038; 2002 en API ≤ 25), `FLAG_NOT_FOCUSABLE`, formato translúcido, HTML con palos (♥♦♣♠) y `|` como salto de línea, arrastrable (posición en prefs `x`/`y`), auto-cierre por `Timer` y cierre por toque. Ventanas informativas con flags 24 (`NOT_FOCUSABLE | NOT_TOUCHABLE`); interactivas con flags 8.

Otras ventanas: botón flotante (`layout/float_button`), control manual (`layout/manual_control`, que reinyecta un `SCAction` por el mismo camino que una orden del servidor), etiqueta inferior de estado/tráfico, aviso `"No traffic from room!"` (>15 s sin tráfico), selector PLAY/LEAVE/OBSERVE (verde/rojo/amarillo), pantalla de bloqueo (`"Input blocked by admin"`), balance y precio de combustible. HUD: `HudHolder` con 9 `HudItem`, alimentado por JSON `DISPLAY_PLAYER_STATS` con rotación respecto al héroe. `ScreenReader` está vacío en este build (`onCCActionReceived` no hace nada).

### 4.4. Interfaz mínima que Chessai necesita (diseño propio, §9 del estudio)

Componentes: `Application` con vigilante del servicio, `BootReceiver` + servicio efímero, servicio foreground dueño del overlay, controlador `WindowManager` plano, bus de mensajes JSON, y puerta de permiso en el login. Permisos mínimos: `SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE`, `RECEIVE_BOOT_COMPLETED` (opcional), más `foregroundServiceType` si `targetSdk` 34.

Contrato de entrada (el overlay no decide nada): `show_instruction {message, error?, duration_s?}`, `show_status`, `set_mode {0|1|2|3}`, `show_blocking`, `set_hud`/`update_hud`, `set_balance`/`set_fuel`, `set_actions_enabled`, `heartbeat`/`traffic_seen` y estado de conexión. Transporte en PokerX: `EventBus` + canal local 17770 con `PkgLocal{tag:"broadcast", msg:JSON}`; Chessai puede usar su propio transporte siempre que el contrato JSON se mantenga. Receta de ventanas: `TYPE_APPLICATION_OVERLAY`, translúcido, flags 8/24 según interactividad, patrón crear-una-vez/actualizar, arrastre con persistencia, temporizador de auto-cierre e interruptor maestro de acciones.

**Qué NO hay que replicar:** el control manual (opcional), el selector de modos/tipos de juego y el envío de `SETTINGS` (solo si Chessai tiene modos seleccionables), el HUD de 9 asientos (solo si el cerebro envía `DISPLAY_PLAYER_STATS`), el hilo `"ActThread"`, los IDs de depuración hardcodeados.

**A confirmar (área 3):** si las vistas se retiran solas en `MyService.onDestroy` (no hay `removeOverlay()` explícito ahí); quién arranca `CCBroadcastReceiver.overlayControlThread()` y quién instancia `ScreenReader`; inconsistencia del defecto de `control_actions_enabled` (`false` en `showControlButtons`, `true` en el conmutador); `AutoStartService` no aparece como `<service>` en el volcado `aapt2` del manifiesto — si realmente no está declarado, el arranque por boot fallaría; comportamiento real en pantalla y qué pasa si se revoca `SYSTEM_ALERT_WINDOW` en caliente.

---

## 5. Área 4 — Protocolo CC completo: la especificación del servidor del cerebro

Fuente: `study_cc.md` (§0–§11). Decompilaciones nuevas en `output/analysis/chessai/cc/` (`CCClient`, `CCPackageEncoder`/`Decoder`, `CCPackageDataCodecs`, `TypeEnum`, `AESKeyManager`, `ZLibUtil`, `Messages.java` con los 15 mensajes, `Utils`, `Settings`, `Room`/`Rooms`).

### 5.1. Transporte y framing (nuevo en este estudio)

TCP plano **sin TLS** (Netty, `SO_KEEPALIVE`, `TCP_NODELAY`, reconexión infinita cada 1 s, gate por pref `use_cc`, SOCKS5 opcional por `ownProxy`). Framing exacto de 22 bytes: `[int64 size][int8 type][int32 timestamp segundos][int64 nsequence][int8 zlib][data]`, con `size` = longitud del cuerpo tras el codec. El byte `zlib` es selector de codec: 0 directo, 1 AES, 2 deflate/zlib (pese a llamarse "Gzip"), 3 deflate+AES; lo elige el cliente por la pref `cc_transfer_method` (def. `0`). AES resuelto: `AES/ECB/PKCS5Padding`, clave fija en el APK (ver `study_cc.md` §3.3; no se reproduce aquí), AES-128, sin IV. Como la clave está escrita en el APK y el modo es ECB, no aporta confidencialidad real; para el prototipo lo sensato es `zlib=0` en ambos sentidos. Compresión: es zlib/deflate (RFC 1950), no gzip — un servidor Chessai que implemente el codec 2 o 3 debe usar deflate con cabecera zlib.

### 5.2. Mensajes y secuencia

`TypeEnum` completo: 0 `CSLogin`, 1 `SCLogin`, 2 `SCScreenshot`, 3 `CSScreenshot`, 4 `SCAction`, 5 `SCFuelBalance`, 6 `SCPacket`, 7 `SCPing`, 10 `CSComment`, 11 `SCSettings`, 12 `SCTESStart`, 13 `SCTESStop`, 14 `CSSettings`; más tipo 100 redirect (JSON `{"server":"host:port"}`, no protobuf). Pero `CCPackage.parserMap` solo sabe parsear 8 de ellos; los tipos 2, 3, 12 y 13 devuelven `null`, y los tipos 8, 9 y 10 ni existen en `TypeEnum`. `CSComment`, `CSPayment` y `SCPayment` existen en el `.proto` pero no tienen entrada en `TypeEnum` ni emisor conocido.

Secuencia: conexión → `CSLogin` tipo 0 (9 strings: `deviceId`/`password` de la pref `config` = `host:port:deviceId:password`, validada por `Utils.parseAndValidateSettings`: 4 partes por `:`, puerto > 0; más `serial` = Android ID, `bundleIdentifier` = `"pppoker"` en sala 2, `device` con MD5 del APK) → `SCLogin` tipo 1 (solo se leen `loginSuccess`, `workMode`, `wle`, `args` → pref `proxy_config`) → `CSPing` vacío tipo 7 cada 3 s → tráfico continuo `CSPacket` tipo 6 (JSON `PacketDirection`/`PacketId`/`PacketData`, con buffer FIFO de 100 si el CC cae) → órdenes `SCAction` tipo 4 → ejecución con retardo en ms, overlay previo, interruptor `actions_enabled`, solo sobrevive la última acción programada, confirmación visual `"Applied action: …"` y **sin ACK al servidor**. El RTT se mide solo con `SCFuelBalance` tipo 5 (`pingTime = now - sendedPing`); no hay pong `SCPing` manejado.

`SCAction` (tipo 4): `type` (BET 1 / CHECK 2 / FOLD 3 / RAISE 4 / CALL 5 / … 31 `RUN_TWICE`), `subtype`, `delay` ms, `lifetime` (nadie lo lee), `amount` float, `message` visible, `arguments` JSON (solo para CALLTIME/RUN_TWICE/BUYIN/SITIN/OPENTABLE), `deviceId` (nadie lo comprueba). Ejecutor PPP verificado línea a línea: RAISE/BET → `ActionREQ` `chips=(long)amount`; CHECK/FOLD → `chips=amount`; **CALL → `chips=0` siempre**; `RUN_TWICE` usa `arguments` JSON `{"tableId","poolid"}`.

### 5.3. Qué debe emitir el cerebro de Hugo (especificación mínima del servidor CC)

Servidor TCP con ese framing; aceptar `CSLogin` y responder `SCLogin{loginSuccess=true, workMode=2 SEMIAUTOMATIC}`; enviar `SCFuelBalance` periódicamente (recomendado como respuesta al ping — es lo que actualiza `pingTime` y el `balance` del overlay); consumir `CSPacket` tipo 6 como feed; emitir `SCAction` tipo 4 con `type`, `amount` float, `delay` ms, `message` visible y `arguments` JSON solo para CALLTIME/RUN_TWICE/BUYIN/SITIN/OPENTABLE; una sola orden por turno (las siguientes descartan a las anteriores); opcionalmente `SCSettings` tipo 11 y redirect tipo 100. Con `cc_transfer_method="0"` todo va en claro; no necesita implementar los tipos 2, 3, 12, 13, 10 ni pagos/comentarios/screenshots.

Puesta en marcha en el APK sin recompilar: preferencia `config` con `host:port:deviceId:password`, `use_cc=true`, `cc_transfer_method="0"`, sala seleccionada `selected_room=2` para PPP, `actions_enabled=true`.

**A confirmar (área 4):** handshake real contra servidor (qué valida el original: `fileId`, `serial`, `bundleIdentifier`); si el servidor responde al ping con `SCFuelBalance` o llega por saldo; qué `zlib` usa el servidor original en sus respuestas; formato real de `SCLogin.args`; uso real del redirect; mensajes sin emisor/handler (`CSSettings` 14, `CSScreenshot`, `CSComment`, `CSPayment`/`SCPayment`, `SCScreenshot`, `SCTESStart/Stop`); conexión entre `SCLogin.workMode` e `isSemiAutomatic` (nadie la establece en el código; PPP no consulta ese campo); confirmación de ejecución (no hay ACK en el protocolo); semántica de `amount` fuera de PPP; `Room.proxyServer`/`use_proxy` en vivo.

---

## 6. Qué aporta cada área a Chessai (tabla)

| Pieza de Chessai | Fuente en PokerX | Estado |
|---|---|---|
| Arranque y canal local 17770 | `AppLoader` (área 1, §2.2) | Esqueleto a copiar tal cual |
| Lector del juego propio | Plantilla WS 16633, ejemplar `SwCMain` (área 1, §2.3) | Recomendada; la más simple y repetida |
| Ejecutor por JS (si el juego es Cocos/JS) | Vocabulario `cmd` de WePoker/Cop, modo `{"js":...}` de `GameMain` (área 1, §2.4) | Diccionario `cmd` → JS compartido; `CopMain` en claro como referencia |
| Lector PPPoker | MITM PPP 4000 + `toLogString` (áreas 1 y 2) | Ya construido: lector, traductor y mock en `feeder/`/`mock/`, 75 tests en loopback |
| Traductor a otras variantes PPP | FishPoker 1:1 cambiando prefijo; KK con tablas propias (área 2) | FishPoker listo en diseño; KK fuera del prototipo |
| Overlay | `service.Overlay` + `MyService` (área 3) | Interfaz mínima definida (§4.4); replicable sin copiar código |
| Hablar con el cerebro | Protocolo CC, framing 22 bytes, `SCAction` (área 4) | Especificación del servidor CC cerrada (§5.3); falta el ejecutor consejo→`SCAction` (ni el cerebro ni el feeder lo hacen hoy) |
| Identidad de dispositivo | `DeviceProfile` persistente (XPoker), ID estable SHA-256 (PBros) (área 1) | Modelo: perfil persistente y coherente, no aleatorio por arranque |
| Anti-detección | PBros + WPT (GeoComply, VPN, CPU, GPS, root, emulador) (área 1) | Módulo común aparte, no por sala |
| Captura para ingeniería inversa | Prefijo `#D` de `PTimeMain`, volcado de protobuf crudo (área 1) | Modo "dump" que Chessai debería tener |
| Juegos web | CDP 7337–7339, `PacketId "SFX"`/`"socket"` (área 1) | Patrón si el juego de Hugo tiene cliente web |
| Lo que NO se incluye | Gas/puntos/pago (auditoría de salidas; aclaración de Hugo 2026-11-30) | Prototipo en juego libre; tipo 5 solo mide el ping |

---

## 7. Lo que NO se pudo cerrar por estático — solo con tráfico vivo en el emulador

| Punto | Por qué no se cierra en estático | Experimento en el emulador que lo cerraría |
|---|---|---|
| Codec de carta PPP int → 2 caracteres | No está en el DEX; el codec .NET `suit*100000+rank` es de SFS, no de PPP | Correlacionar los ints del log con cartas conocidas en pantalla; plantilla lista en `mock/ppp_codec_correlation_template.csv` |
| `hand_id` | Candidato `HandsInfo.id` no confirmado por consumo (en PokerMaster sí hay `lHandID` explícito, pero eso es otra plataforma) | Ver qué campo cambia por mano en el log y si el cerebro lo acepta como `hand_id` |
| Montos: `ActionBRC.chips` vs `handChips` | Suposición documentada (`chips` = lo añadido) validada solo con la aritmética del mock | Comparar `chips`/`handChips`/stacks en una mano real; aviso si no cuadra |
| `SeatStatus.status` | Valores numéricos sin decodificar | Anotar estados visibles (conectado, sitting out, desconectado) frente a los valores del log |
| Framing real del stream 17770 | `PkgLocal.serialize` sin decompilar; `NetClientLocal` usa bytes crudos | Probar primero `line`, luego `length-prefix` (el lector en vivo ya lleva los dos modos) |
| Proxy MITM: 4000 o 3999 | `startProxy` devuelve 3999 en un sitio del informe PPP y el proxy escucha en 4000 en otro | Ver en vivo en qué puerto escucha y qué devuelve `startProxy` |
| Hosts reales de producción del juego | Ninguno entre los 4.003 valores Paranoid resueltos; solo daemon/control, pago, IP-check y zona horaria | Capturar el tráfico real en el emulador y ver a qué host se conecta el juego |
| Handshake CC real | Construcción de `CSLogin` y parseo de `SCLogin` verificados, sin captura de tráfico CC | Conectar el APK modificado (o sin modificar, solo con la pref `config`) al servidor nuevo y ver qué valida y qué `workMode`/`args` envía |
| Respuesta al ping CC | No confirmado si el servidor original responde a cada `CSPing` con `SCFuelBalance` | Observar el tráfico CC: cada `CSPing` (3 s) y qué tipo 5 llega, y qué muestra el overlay como ping |
| Codec usado en producción (CC `zlib`) | Cliente por defecto envía `0`; se desconoce el de las respuestas del servidor original | Observar el byte `zlib` de los paquetes del servidor original |
| `SCLogin.args` → `proxy_config` | El cliente solo exige que empiece por un dígito | Ver el valor real de `args` en un login real |
| Redirección (tipo 100) | Mecanismo verificado en el cliente; uso real desconocido | Ver si el servidor original envía tipo 100 y con qué frecuencia |
| Comportamiento del overlay en pantalla | Posiciones, colores, retirada de vistas en `onDestroy`, revocación de `SYSTEM_ALERT_WINDOW` en caliente | Probar el overlay corriendo en el emulador |

---

## 8. Archivos producidos y verificación

- Este informe: `output/report_pokerx_estudio_chessai.md`.
- Estudios por área: `output/analysis/chessai/study_xp_main.md`, `study_shell.md`, `study_overlay.md`, `study_cc.md`.
- Decompilaciones nuevas: `output/analysis/chessai/xp_main/sources/` (36 archivos, 6.538 líneas), `output/analysis/chessai/shell/` (3 muestras + 4 listas de clases + 991 valores `TEXAS_CMD`), `output/analysis/chessai/overlay/jadx/sources/` (14 archivos, 4.168 líneas), `output/analysis/chessai/cc/` (15 archivos).
- APK intacto y sin modificar; no se instaló ni ejecutó nada; sin contacto con servidores externos ni cuentas reales. Ningún informe anterior fue tocado.
