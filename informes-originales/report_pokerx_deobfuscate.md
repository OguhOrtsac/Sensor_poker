# Desofuscación estática Paranoid — PokerX

Fecha: 2026-11-30. Solo análisis estático y reimplementación en Python,
en `~/workspace/apk_lab/`. No se ejecutó el APK, ni sus DLLs, ni `.so`,
ni `.js`; no se instaló nada; no se tocó ningún servidor externo ni
cuenta real. Las URLs y hosts que aparecen abajo son cadenas
recuperadas del DEX en el laboratorio; no se estableció conexión
con ninguna de ellas.

## Resumen ejecutivo

**Sí se pudo quitar la ofuscación, por completo y por vía estática.**
La librería es `io.michaelrocks.paranoid`: cada cadena ofuscada es un
`long` en el DEX y `Deobfuscator.app.Release.getString(long)` lo
convierte en texto en runtime. El algoritmo y la tabla de cadenas
están enteros dentro del DEX, así que se reimplementó el algoritmo
en Python (solo stdlib) y se resolvieron **4.003 de 4.004** call sites
de `getString` en los 16 DEX. El único no resuelto es la propia
delegación interna de `Release.getString` a `DeobfuscatorHelper`
(su argumento viene de un parámetro, no de una constante).

Resultados clave:

- **Todos los servidores WS locales son `127.0.0.1`.** Los hosts
  ofuscados de `WSPppServer` (16633), `WSIdnPokerServer` (16635) y
  de los demás `WS*Server` resuelven a `127.0.0.1`. El host de
  `NetClientLocal` (`AppLoader.<clinit>`) también es `127.0.0.1`.
  Queda cerrado el punto "hosts de WS 16633/16635" del informe del
  puente: son loopback, no hay host remoto ahí.
- **Nombre de librería:** `tryToLoadMemtrackLibraryWithoutRoot`
  carga `memtrack` (→ `libmemtrack.so`).
- **DaemonServerUrl, cerrado:** NONE=`none`,
  EUROPE=`https://admin.adv.sp.aishells.com/main/account/daemon-ping`,
  DBG=`http://5.135.36.6:8081/main/account/daemon-ping`,
  PAYMENT=`https://services.adv.sp.aishells.com/api/payment/create-url`.
- **Nombres de paquete PPP, cerrados:** 24 nombres `pb.*`
  (`pb.ActionREQ`, `pb.PreActionREQ`, `pb.CaptchaREQ`, …) que el
  informe de receptores de clic marcaba como ofuscados.
- **Puerto de `WSQQpokerServer`, cerrado por otro lado:** la clase
  no usa Paranoid en absoluto — su host es el literal `"localhost"`
  en claro y su puerto llega como parámetro — y **no tiene ningún
  llamador en el DEX**: no se instancia en este build. El puerto no
  es determinable estáticamente porque nadie lo construye.
- **No se encontró ningún host de producción del juego.** Los únicos
  hosts externos recuperados son de control/daemon, pago, chequeo
  de IP y zona horaria (ver §5). Ninguno es un servidor SmartFox o
  de mesas.

## 1. El algoritmo extraído

Clase tabla en `classes9.dex`
(`io.michaelrocks.paranoid.Deobfuscator$app$Release`), decompilada
con JADX 1.5.7 (`--single-class`) a
`output/analysis/deobfuscator/Deobfuscator$app$Release.java`
(267.626 bytes, 10 líneas; la tabla `chunks` ocupa sola la línea 5):

```java
private static final String[] chunks = { "...", ... };   // linea 5
public static String getString(long j) {                  // lineas 7-8
    return DeobfuscatorHelper.getString(j, chunks);
}
```

La tabla tiene **10 trozos, 81.367 caracteres en total**, cada uno
de como máximo 8.191 caracteres (`MAX_CHUNK_LENGTH`, línea 5 de
`DeobfuscatorHelper.java`). Verificación independiente: el
`<clinit>` de la clase contiene exactamente 10 instrucciones
`const-string`, una por trozo. La extracción del `.java` coincide
con el DEX.

`DeobfuscatorHelper.getString(long j, String[] strArr)`
(`output/analysis/deobfuscator/DeobfuscatorHelper.java`, líneas 10-23):

```java
long next = RandomHelper.next(RandomHelper.seed(4294967295L & j));
long j2 = (next >>> 32) & 65535;
long next2 = RandomHelper.next(next);
int i = (int) (((j >>> 32) ^ j2) ^ ((next2 >>> 16) & (-65536)));
long charAt = getCharAt(i, strArr, next2);
int i2 = (int) ((charAt >>> 32) & 65535);
char[] cArr = new char[i2];
for (int i3 = 0; i3 < i2; i3++) {
    charAt = getCharAt(i + i3 + 1, strArr, charAt);
    cArr[i3] = (char) ((charAt >>> 32) & 65535);
}
return new String(cArr);
```

`getCharAt` (líneas 25-27): toma el carácter ofuscado
`strArr[i / 8191].charAt(i % 8191)`, lo sube 32 bits y le hace XOR
con el siguiente valor del generador. Cada carácter de la cadena
final es `(charAt >>> 32) & 0xFFFF`; el primer carácter leído es la
longitud.

`RandomHelper` (`output/analysis/deobfuscator/RandomHelper.java`):

- `seed(long)` (líneas 9-12): mezcla los 32 bits bajos con dos
  multiplicaciones por constantes
  (`7109453100751455733` y `-3808689974395783757`) y desplazamientos
  de 33 y 28 bits; devuelve los 32 bits altos del producto final.
- `next(long)` (líneas 17-22): generador de 32 bits de estado a
  partir de dos `short` (bits 0-15 y 16-31), con rotaciones de 9, 10
  y 13 bits (`rotl`, líneas 5-7, que opera sobre `int` de 32 bits
  y trunca a `short`).
- No hay clave externa, ni estado en runtime, ni código nativo:
  todo es determinista a partir del `long` y de la tabla `chunks`.
  Por eso la reimplementación estática es completa.

## 2. El script

`tools/deobfuscate_paranoid.py` (Python stdlib, documentado). Lee la
tabla `chunks` del `.java` de JADX, reimplementa `seed`/`next`/
`getString` con semántica Java exacta (aritmética de 64 bits con
desbordamiento, `>>>` lógico, extensiones de signo) y descifra
constantes `long` en decimal o hexadecimal.

```bash
cd ~/workspace/apk_lab
python3 tools/deobfuscate_paranoid.py --self-test
python3 tools/deobfuscate_paranoid.py -1587490406888532770
python3 tools/deobfuscate_paranoid.py --file constantes.txt
python3 tools/deobfuscate_paranoid.py -1587241569368304418 --json
```

`--self-test` comprueba tres constantes conocidas
(`127.0.0.1`, `127.0.0.1`, `memtrack`) y sale con código 0 si las
tres coinciden. Verificado: **3/3 OK**.

Método de recolección de call sites (solo lectura): Androguard 4.1.4
(API baja de DEX, sin análisis) sobre los 16 dex. Por cada
`invoke-static` a `Deobfuscator$app$Release.getString(J)` se buscó
hacia atrás el último escritor del registro argumento (ventana de
80 instrucciones, con seguimiento de `move-wide`); si era un
`const-wide`, la constante quedó resuelta. Resultado guardado en
`output/analysis/deobfuscator/callsites.json` (4.004 entradas) y la
tabla descifrada completa en
`output/analysis/deobfuscator/decoded.json` (4.003 valores únicos).

## 3. Cobertura y validación

| Concepto | Cantidad |
|---|---|
| Call sites de `getString` en los 16 DEX | 4.004 |
| Resueltos con `const-wide` | 4.003 |
| No resueltos | 1 (la delegación interna `Release` → `Helper`) |
| Valores `long` únicos | 4.003 (cada call site usa un long distinto) |
| Textos no vacíos y legibles | 3.860 |
| Textos vacíos `""` (legítimos: valores por defecto) | 143 |
| Textos con caracteres de control o error de descifrado | 0 |

Validaciones cruzadas (ningún resultado se aceptó solo por el
script):

- Los tres `self-test` coinciden con lo esperado.
- `DaemonServerUrl.java` (ya decompilado en el barrido amplio)
  muestra los cuatro `getString(-158724…L)` del enum; los valores
  descifrados encajan con sus métodos (`getBaseUrl` quita
  `/main/account/daemon-ping`; `getServer` quita `https://` y `:81`).
- `PPPMain.java` línea 70 (ya decompilado):
  `new WSPppServer(new InetSocketAddress(getString(-1587490406888532770L), 16633), …)`
  — esa constante descifra a `127.0.0.1`, así que
  `WSPppServer = 127.0.0.1:16633`.
- La tabla `chunks` se verificó por dos vías independientes
  (parseo del `.java` y `const-string` del `<clinit>`): 10 trozos
  en ambas.

## 4. Constantes clave resueltas

### 4.1 Hosts de los servidores WS locales (todos loopback)

Cada `*Main.<init>` construye su `WS*Server` con `127.0.0.1`:

| Sitio | Long | Texto |
|---|---|---|
| `PPPMain.<init>` → `WSPppServer` :16633 | -1587490406888532770 | `127.0.0.1` |
| `IdnPokerMain.<init>` → `WSIdnPokerServer` :16635 | -1587361849927428898 | `127.0.0.1` |
| `AcrMain.<init>`, `ClubGGMain.<init>`, `CoinPokerMain.<init>`, `DDPokerMain.<init>`, `HeroPokerMain.<init>`, `PokerKingMain.<init>`, `Pokerrrr2Main.<init>`, `SupremaMain.<init>`, `WePokerMain.<init>`, `WePokerClubMain.<init>`, `WPTHomeMain.<init>` | (17 valores distintos en total, uno por servidor) | `127.0.0.1` |
| `AppLoader.<clinit>` → `NetClientLocal` :17770 | -1587271578304801570 | `127.0.0.1` |
| `Utils.isVpnLocal` | -1587266858135743266 | `127.0.0.1` |
| `PPPMain.startProxy` (dos comparaciones de host local) | -1587491691083754274, -1587491734033427234 | `127.0.0.1` |

Además `WePokerMain.<init>` trae el literal completo
`ws://127.0.0.1:6666` (long -1587502767804410658).

### 4.2 DaemonServerUrl (enum de control/daemon)

| Enum | Long | Texto |
|---|---|---|
| NONE | -1587241517828696866 | `none` |
| EUROPE | -1587241569368304418 | `https://admin.adv.sp.aishells.com/main/account/daemon-ping` |
| DBG | -1587241839951244066 | `http://5.135.36.6:8081/main/account/daemon-ping` |
| PAYMENT | -1587242080469412642 | `https://services.adv.sp.aishells.com/api/payment/create-url` |

Derivados: `getBaseUrl` = URL sin `/main/account/daemon-ping`;
`getLoginUrl` = base + `/main/account/login`;
`getLogoutUrl` = base + `/main/account/logout`;
`getServer` = base sin `https://` y sin `:81`.

### 4.3 PPP: nombres de paquete y URLs

24 nombres `pb.*` únicos recuperados (antes ofuscados en
`PPPBroadcastReceiver` y `PPPMain`):

`pb.ActionREQ`, `pb.AddonREQ`, `pb.CallTimeREQ`, `pb.CaptchaREQ`,
`pb.CaptchaRSP`, `pb.ClubRoomREQ`, `pb.ClubRoomRSP`,
`pb.EnterRoomREQ`, `pb.ExchangeChipsREQ`, `pb.JoinWaitListREQ`,
`pb.LeaveRoomREQ`, `pb.PineActionREQ`, `pb.PreActionREQ`,
`pb.QuitRisk`, `pb.RebuyREQ`, `pb.RefuseSitDownREQ`,
`pb.RunItMultiTimesAcceptREQ`, `pb.RunItMultiTimesPush`,
`pb.RunItMultiTimesREQ`, `pb.RunItMultiTimesWaiting`,
`pb.ShowCaptchaRSP`, `pb.ShowRabbitCardREQ`, `pb.SitDownREQ`,
`pb.UserTotalDataREQ`.

Y en `PPPMain`:

| Sitio | Long | Texto |
|---|---|---|
| `getIpCheckUrl` | -1587490518557682466 | `http://wwb.pppoker.club/poker/api/getip.php?need_gps=1` |
| `getFacebookApiClassNAme` | -1587490754780883746 | `com.pppoker.app.FacebookApi` |
| `getSDKClassName` | -1587493220092111650 | `org.cocos2dx.lib.SdkUtils` |
| `onClientRequest` | -1587492069040876322 / -1587492124875451170 / -1587492142055320354 | `UserLoginREQ` / `uid` / `BookSeatREQ` |
| `onServerResponse` | -1587493902991911714 / -1587493980301323042 / -1587494199344655138 | `pb.ShowCaptchaRSP` / `pb.CaptchaRSP` / `pb.RunItMultiTimesPush` |

Los campos de los mensajes (`chips`, `tableId`, `clubid`,
`poolid`, `is_rebuy`, `rebuy_multiple`, `addon_multiple`,
`room_name`, `roomid`, `code`) también quedaron en claro en
`PPPBroadcastReceiver.onActionReceived`.

### 4.4 HHMain: nombres de clase y método del juego

`HHMain` tenía 249 call sites; entre ellos, los nombres del juego
objetivo que el informe de decisión marcaba como no legibles:

- `com.illuminate.hhpoker/`, `com.illuminate.texaspoker.view.LoadingDialog`
- Librerías del juego: `/data/app/com.illuminate.hhpoker/lib/arm/libcocos2dlua.so`,
  `libconcealjni.so`, `libobjectbox.so`, `libtpnsSecurity.so`,
  `libweibosdkcore.so`, `libxguardian.so`
- Comandos: `Cmd_CSLogin`, `Cmd_CSLoginThirdParty`,
  `Cmd_CSRegisterV2`, `Cmd_CSRegisterByEmail`, `Cmd_CSGetCaptcha`,
  `Cmd_CSUploadVerifyCode`, `Cmd_CSRegetVerifyCodeV2`,
  `Cmd_CSResetPwdUploadPhonenumberV2`, `Cmd_CSResetPwdVerifyCode`,
  `Cmd_CSHello`, `Cmd_CSHelloGame`, `Cmd_CSReconnect`,
  `Cmd_SCGetFrontPageInfoV4Rsp`, `GetFlashPageInfos`,
  `GetGlobalDefaultSetting`, `Reconnect`
- Dominio en `HHMain$1.run` (log de red): `and-didyma.lala6666.com`
  (long -1587370916603390754)

### 4.5 XPokerLocationHelper: proveedores de zona horaria

URLs base completas (antes ofuscadas): `https://get.geojs.io/v1/v/timezone/`,
`https://api.geotimezone.com/public/timezone?latitude=`,
`https://api.open-meteo.com/v1/forecast?latitude=`,
`https://timeapi.io/api/timezone/coordinate?latitude=`,
más `https://nominatim.openstreetmap.org/reverse?format=jsonv2&addressdetails=1&zoom=3&lat=`
(en `XPokerMain.getCountryCodeHttp`). Claves JSON del spoof:
`{"latitude":"`, `","longitude":"`, `","is_mock":"false"}`.
Zona por defecto: `Asia/Bangkok`. User-Agent: `hhpokerx/1.0`.

### 4.6 AppLoader y carga de librerías

- `tryToLoadMemtrackLibraryWithoutRoot`: `memtrack`
  (long -1587268863885470498) → `libmemtrack.so`.
- `loadMemtrackLibrary`: `libmemtrack_`, `.so`, `lspatch`,
  `lspatch/com.example.hhpoker`, `/lib/`, `/libmemtrack.so`,
  `libcocos2d`, `COCOS loaded: machine:{}, abi:{}, arch:{}`.
- `listFiles`: `AnyHelper` (las DLLs se listan por ese nombre).
- `<clinit>`: `127.0.0.1` y `""` (host y valor por defecto del
  `NetClientLocal`).

## 5. Hosts externos encontrados (solo cadenas, sin conexión)

| Host / URL | Dónde | Uso |
|---|---|---|
| `admin.adv.sp.aishells.com` (EUROPE, daemon-ping) | `DaemonServerUrl` | Control/daemon |
| `5.135.36.6:8081` (DBG, daemon-ping) | `DaemonServerUrl` | Control/daemon (debug) |
| `services.adv.sp.aishells.com` (PAYMENT, create-url) | `DaemonServerUrl` | Pago |
| `wwb.pppoker.club` (`/poker/api/getip.php?need_gps=1`) | `PPPMain.getIpCheckUrl` | Chequeo de IP/GPS de PPPoker |
| `and-didyma.lala6666.com` | `HHMain$1.run` | Log de info de red (PokerMaster) |
| `get.geojs.io`, `api.geotimezone.com`, `api.open-meteo.com`, `timeapi.io`, `nominatim.openstreetmap.org` | `XPokerLocationHelper`, `XPokerMain` | Zona horaria / geocodificación |

Ninguno de ellos es un servidor de juego (SmartFox/mesas). No se
encontró ningún host de producción del juego en las 4.003 cadenas:
todos los canales de juego del módulo son locales (`127.0.0.1` /
`localhost`).

## 6. Lo que no se pudo resolver (y por qué)

- **1 call site:** la delegación `Release.getString(long)` →
  `DeobfuscatorHelper.getString(long, String[])` en `classes9.dex`.
  Su argumento es un parámetro, no una constante; no hay nada que
  resolver ahí. No afecta a ningún valor.
- **143 cadenas vacías `""`:** son valores legítimos (por defecto,
  separadores, prefijos vacíos), no fallos del descifrado. Ningún
  resultado contiene caracteres de control ni errores.
- **`WSQQpokerServer`, puerto:** no es un problema de Paranoid.
  Su host es el literal `"localhost"` en claro
  (`WSQQpokerServer.start`, `new InetSocketAddress("localhost", port)`),
  el puerto llega como parámetro, y **ninguna clase del DEX
  construye un `WSQQpokerServer`** (barrido de `<init>` en los 16
  dex, 0 llamadores). En este build la clase no se instancia; el
  puerto no es determinable estáticamente. La variante `qqpoker2`
  (`QQMain` → `WSQQServer`) sí se construye, con host ofuscado
  (`127.0.0.1`, ver §4.1) y puerto 16633 (`const/16 v9, 16633`).
- **PokerMan/XPoker, "claves JSON":** las cadenas de
  `PokerManMain`/`XPokerMain` son nombres de clases/métodos del
  juego y de spoofing (GPS, zona horaria, red, verificación), no
  claves de un JSON de acciones. Las claves JSON de sus
  `gameConnector.sendMessage` no pasan por Paranoid en el DEX
  revisado; siguen sin localizarse por esa vía.

## 7. Puntos abiertos que esto cierra (del informe profundo y del puente)

- Hosts de `WSPppServer` / `WSIdnPokerServer` y demás `WS*Server`:
  **cerrado** — todos `127.0.0.1` (§4.1).
- Host de `NetClientLocal` (canal 17770): **cerrado** —
  `127.0.0.1`.
- Nombre de librería en `AppLoader`: **cerrado** — `memtrack`.
- `DaemonServerUrl`: **cerrado** — 4 URLs (§4.2).
- Nombres de paquete PPP al enviar: **cerrado** — 24 nombres `pb.*`.
- Puerto de `WSQQpokerServer`: **cerrado como no instanciado** —
  sin llamador en el DEX (§6).
- Nombres de clase/método en `HHMain`: **cerrado** (§4.4).

Quedan abiertos solo los dos puntos ya conocidos: hosts reales de
producción del juego (no hay ninguno en las cadenas; haría falta
tráfico vivo) y comportamiento en runtime / tráfico vivo.

## 8. Próximos pasos

- **No hace falta harness JVM ni Frida para Paranoid.** El
  algoritmo es determinista y ya está reimplementado; cualquier
  constante nueva se resuelve con el script (§2).
- Si aparece otra variante de ofuscación (otra clase
  `Deobfuscator` en otro build), el mismo procedimiento aplica:
  decompilar, extraer tabla y algoritmo, reimplementar.
- Para el extractor PPP, los 24 nombres `pb.*` (§4.3) permiten
  clasificar los paquetes que `PPPBroadcastReceiver` envía, y el
  `PacketId` del log MITM ya venía en claro para los que llegan.
- No se tocó `feeder/` ni `mock/` ni los reportes anteriores en
  este pase; solo se añadieron el script, los decompilados, las
  tablas JSON y este informe.

## Archivos creados

- `tools/deobfuscate_paranoid.py` — script de desofuscación (stdlib).
- `output/analysis/deobfuscator/Deobfuscator$app$Release.java` — tabla `chunks`.
- `output/analysis/deobfuscator/DeobfuscatorHelper.java` — algoritmo.
- `output/analysis/deobfuscator/RandomHelper.java` — generador.
- `output/analysis/deobfuscator/Obfuscate.java` — anotación.
- `output/analysis/deobfuscator/callsites.json` — 4.004 call sites con su long.
- `output/analysis/deobfuscator/decoded.json` — 4.003 valores descifrados.
- `output/report_pokerx_deobfuscate.md` — este informe.
