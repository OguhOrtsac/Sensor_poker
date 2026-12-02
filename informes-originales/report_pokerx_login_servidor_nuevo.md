# Login del APK PokerX — ¿se puede mandar al servidor nuevo de Hugo?

- **Fecha:** 2026-12-01.
- **APK:** `PokerX_v1.0.0030.apk`, 71,6 MB, paquete `com.example.hhpoker`, versionCode `100030`, versionName `1.0.0030`.
- **Servidor nuevo de Hugo:** `45.32.207.189` (Vultr, mismo servidor donde vive el cerebro). El cerebro es el repo `Cerebro_Omaha` (contrato v2.10, commit `d50d262`, con ICM).
- **Laboratorio:** `~/workspace/apk_lab/` — solo lectura estática local. **No se modificó el APK, no se recompiló, no se re-firmó, no se instaló ni ejecutó el APK, sus DLLs, `.so` ni `.js`; no se tocó ningún servidor externo ni cuenta real.**
- **Alcance:** SOLO PP Poker (PPPoker) para el prototipo. Quedan fuera, como siempre, `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js` e `InternalIndex.js`; no se abrieron ni se analizan aquí.
- **Método:** relectura de `LoginActivity.java` y `Daemon.java` (ya decompilados en la auditoría de salidas) más decompilación nueva con JADX 1.5.7 en este pase (`HttpClient.java`, `RoomApkLinkResolver.java`, `LoginViewModel.java`, `LoginDataSource.java`, `AutoStartService.java`, en `output/analysis/login/`), valores Paranoid resueltos con `tools/deobfuscate_paranoid.py`, y manifiesto leído con Androguard. Veredictos: **verificado** / **no localizado** / **a confirmar**. Lo no verificado se marca como tal; nada inventado.
- **Regla de secretos:** en este informe **no se reproduce ningún token, clave, contraseña ni dirección de pago real**.

## Veredicto (resumen)

**Sí, se puede. Y hay dos caminos, no uno:**

1. **Sin modificar el APK (recomendado para el prototipo): escribir la `config` directamente en las preferencias de la app.** El servicio (`MyService`) arranca con la `Application`, sin pasar por la pantalla de login, y lee la `config` de prefs. Con `config` válida, `selected_room=2` (PPP), `daemon=0` y `use_cc=true`, el módulo conecta al CC del cerebro sin que el login del servidor original intervenga nunca. No hace falta recompilar ni la PK. Exige acceso root/adb al emulador para escribir las prefs, y tiene los límites del §4.
2. **Modificando el APK (Fase 2, con recompilación y la PK de Hugo): cambiar la URL base del login en `DaemonServerUrl`** para que `getLoginUrl()` apunte a `http://45.32.207.189:<puerto>/main/account/login`, y servir ese endpoint en el servidor nuevo con la respuesta exacta del §3.3. Así el login de partner —el que ya trae construido el APK y el que usará el panel del superadministrador— funciona contra el servidor propio, y cada jugador entra con su usuario y contraseña.

**Lo que NO funciona solo:** servir `/main/account/login` en el servidor nuevo sin cambiar nada en el APK. La URL del login está fijada al servidor original (`https://admin.adv.sp.aishells.com`) y el APK no la lee de ninguna preferencia. Un desvío por DNS/`hosts` tampoco funciona, porque el login usa el cliente HTTP **seguro** (`getSafeOkHttpClient`, TLS 1.2 con validación normal): el certificado del servidor nuevo no coincidiría con el dominio original y el handshake fallaría. Ver §3.1.

**Y lo que falta del lado del cerebro, en los dos caminos:** el login de partner entrega una `config` (`host:port:deviceId:password`) que apunta al **servidor CC (TCP, framing de 22 bytes)**, no al feed HTTP del cerebro (puerto 8765). Hoy el cerebro no tiene escucha CC: ese es el ejecutor/servidor CC que todavía no existe ni en el cerebro ni en el alimentador. Sin él, el login puede tener éxito pero no habrá órdenes. Ver §3.4.

---

## 1. Flujo completo del login en el APK

### 1.1 Puerta de entrada: `LoginActivity` es la activity principal

Verificado con Androguard sobre el APK original:

| Dato | Valor verificado |
|---|---|
| Paquete | `com.example.hhpoker` |
| Activity principal (launcher) | `com.example.hhpokerx.ui.login.LoginActivity` |
| Activities declaradas | `LoginActivity`, `MainActivity`, `WebViewQQPokerActivity`, `WebViewSunCityActivity`, `WebViewPokerKlasActivity`, `PermissionsActivity`, `InstallSessionResultActivity` |
| Servicio | `com.example.hhpokerx.service.MyService` |

`LoginActivity.onCreate` (`output/analysis/salidas/sources/com/example/hhpokerx/ui/login/LoginActivity.java`):

1. **Puerta de permiso de overlay, antes que nada:** si `Settings.canDrawOverlays()` es falso, abre `ACTION_MANAGE_OVERLAY_PERMISSION` y hace `finish()`. Sin `SYSTEM_ALERT_WINDOW` no hay ni login. (Coherente con el estudio del overlay.)
2. **Spinner de servidor:** dos opciones, `"Europe"` y `"Debug"`. Al elegir, escribe la preferencia `daemon` con el índice (0 = Europe, 1 = Debug); al arrancar pone la selección en 0 (escribe `daemon=0`).
3. **Auto-login:** si las prefs `login` y `password` ya existen, llama directamente a `doLogin(usuario, clave)` sin mostrar el formulario.
4. **Formulario:** usuario (`binding.username`) y contraseña (`binding.password`); el botón solo se activa si ambos no están vacíos (`LoginViewModel.loginDataChanged`). El botón llama a `doLogin` directamente.
5. **Tecla Enter en la contraseña:** llama a `loginViewModel.login(...)`, **otro camino distinto** — ver §1.5, es un login falso.

### 1.2 `doLogin`: qué se manda y a dónde

`LoginActivity.doLogin(usuario, clave)` y `lambda$doLogin$2`:

- **Elección del servidor por el nombre de usuario:**
  - Si el usuario contiene `debug$` → `DaemonServerUrl.DBG` y pref `daemon=3`.
  - Si no → `DaemonServerUrl.EUROPE` y pref `daemon=1`.
  - Es decir, **cada login normal vuelve a poner `daemon=1` (EUROPE)** — la trampa ya reportada en la auditoría de salidas. El spinner del punto anterior queda anulado por el login.
- **Petición:** POST con `HttpClient.getSafeOkHttpClient()` (ver §1.4) a `daemonServerUrl.getLoginUrl()`, en un hilo llamado `"login-request"`, con cuerpo JSON:

```json
{
  "partner_name": "<usuario>",
  "partner_password": "<clave>",
  "serial": "<AndroidID>",
  "apkRoot": true
}
```

- **Reglas del nombre de usuario (verificadas en el código):**
  - Si contiene `$`, se parte por `$` y se manda solo la parte después del `$` como `partner_name`. Si la parte anterior contiene `"test"`, se ponen las prefs `is_test=true` y `test_prefix=<parte anterior>` — y luego la `config` se reescribe de forma especial (ver §1.3). **Para el prototipo no se usan nombres con `test…$`: ensucian la `config`.**
  - Si no contiene `$`, se manda el usuario tal cual, quitando `"debug$"` si lo tenía.
  - `apkRoot` es el resultado de `ShellUtil.checkRootPermission()`; también se guarda en la pref `is_root`.
- **La petición se registra en logcat** con el cuerpo completo (`Log.d("HTTP_LOGIN_REQ", ... body=...)`): la contraseña viaja en el JSON y queda en los logs del módulo. Ver §5.

**Cómo se construye la URL** (`DaemonServerUrl`, `output/analysis/broad/jadx/DaemonServerUrl.java`, valores resueltos en este pase con el desofuscador):

| Constante | Valor resuelto |
|---|---|
| `NONE` | `"none"` |
| `EUROPE` | `"https://admin.adv.sp.aishells.com/main/account/daemon-ping"` |
| `DBG` | `"http://5.135.36.6:8081/main/account/daemon-ping"` |
| `PAYMENT` | `"https://services.adv.sp.aishells.com/api/payment/create-url"` |
| `getBaseUrl()` | `getDaemonUrl()` quitando `"/main/account/daemon-ping"` → EUROPE: `"https://admin.adv.sp.aishells.com"` |
| `getLoginUrl()` | `getBaseUrl() + "/main/account/login"` → EUROPE: `"https://admin.adv.sp.aishells.com/main/account/login"` |
| `getLogoutUrl()` | `getBaseUrl() + "/main/account/logout"` |

**La URL no viene de ninguna preferencia ni de ningún archivo de configuración: está fijada en el enum, con las cadenas ofuscadas con Paranoid.** Por eso servir el endpoint en otro servidor no basta por sí solo: hay que cambiar la URL (smali, §3.2) o no pasar por el login (prefs, §3.1).

### 1.3 La respuesta: qué exige el APK y qué guarda

`LoginActivity$AnonymousClass6` (callback de OkHttp; `onResponse` → `m1216x4568ae12`). Todo esto es código verificado, no inferencia:

1. **Código HTTP:** si no es `200`, lanza `"HTTP error: <código>"` → toast, no arranca nada.
2. **Cuerpo JSON, campos obligatorios (con `getString`, si faltan hay excepción → toast, no arranca nada):**
   - `status`: tiene que ser exactamente `"SUCCESS"`. Si no, lanza `"Login error: " + getString("code")` (ojo: si tampoco hay `"code"`, la excepción es por el campo que falta).
   - `credentials`: la cadena `host:port:deviceId:password`.
3. **Salas (`rooms`, opcional):** si existe, es un objeto cuyas claves son **nombres de sala** (`Rooms.roomsList.get(i).getName()`; para PPP el nombre es `"Ppp"`, sala 2, bundle `"pppoker"`, paquete del juego `com.lein.pppoker.android`). Para cada sala presente en el JSON:
   - Se marca como no oculta; las demás quedan ocultas.
   - `icon`: **obligatorio** (`getString("icon")`).
   - `credentialServer`: **obligatorio** (`getString("credentialServer")`).
   - Opcionales: `credentialServerProxy`, `apkProxy`, `apkNoRoot`, `apkNoRootProxy`, `iconProxy`.
   - `apkLink`: se resuelve con `RoomApkLinkResolver.resolveApkLink` (`output/analysis/login/RoomApkLinkResolver.java`, decompilado en este pase): usa solo `optString`, así que **ningún campo de enlace es obligatorio** — si falta, queda en `""`.
   - Si `status == "SUCCESS"`, el JSON de `rooms` se guarda tal cual en la pref `PREF_LOGIN_ROOMS_JSON`.
   - `allowNoRootApk` (nivel superior, opcional): se aplica a `Settings`.
4. **Elección de sala:** `selected_room` es la pref guardada (por defecto 0). Si la sala guardada no existe, es 0, está oculta o es la primera de la respuesta, se usa la **primera sala encontrada en el JSON** (su índice en `roomsList`). Si la sala guardada existe y no está oculta, se usa esa y su `credentialServer`/`proxyServer` si no están vacíos. Si la pref `use_proxy` es `true` y hay `proxyServer`, el `credentialServer` se sustituye por el proxy.
5. **Credenciales finales:**
   - Si la respuesta trae `deviceCredentials`, la cadena final es `credentialServer + ":" + deviceCredentials`. Es decir, `deviceCredentials` debe ser `"puerto:deviceId:password"` (3 partes) si `credentialServer` es solo el host, o la cadena completa se puede mandar directamente en `credentials` y no mandar `deviceCredentials`.
   - La cadena final **tiene que validar** con `Utils.parseAndValidateSettings` (`output/analysis/chessai/cc/Utils.java:448`, verificado en este pase): se parte por `":"` (separador resuelto con el desofuscador), tiene que tener **exactamente 4 partes** y la segunda (el puerto) tiene que ser un entero **> 0**. Si no valida → excepción `"Received bad credentials!"` → toast, no arranca nada.
6. **Si todo valida, el APK guarda en la pref `main` y arranca `MainActivity`:**

| Pref | Valor |
|---|---|
| `config` | la cadena `host:port:deviceId:password` |
| `selected_room` | índice de la sala elegida (2 para PPP) |
| `serial` | AndroidID |
| `login` | usuario escrito |
| `password` | contraseña escrita |
| `update_version` | `lastVersion` de la respuesta, o `BuildConfig.VERSION_NAME` si no viene |
| `update_url` | `lastVersionUrl` de la respuesta, o `""` si no viene |

7. **Modo test:** si la pref `is_test` es `true` (usuario `test…$partner`), la `config` se reescribe con el `test_prefix` delante del host. No aplica al prototipo.

**Qué pasa si el login falla:** toast con el mensaje (`"Login error: <code>"`, `"Received bad credentials!"`, `"HTTP error: <código>"`, `"Network Exception: <mensaje>"` o el mensaje de la excepción), y el usuario se queda en la pantalla de login. No arranca `MainActivity`. Pero ojo: **el servicio no depende de esta pantalla** (ver §1.6).

### 1.4 El cliente HTTP: qué TLS acepta

`HttpClient.java` (`output/analysis/login/HttpClient.java`, decompilado en este pase):

- El login usa `getSafeOkHttpClient()`: TLS 1.2 moderno (`ConnectionSpec.MODERN_TLS` con lista cerrada de ciphers) **más `ConnectionSpec.CLEARTEXT`**. Traducción:
  - **HTTP plano funciona** (el cliente acepta `http://` sin TLS).
  - **HTTPS funciona solo con un certificado válido** según el almacén del sistema Android. Un certificado autofirmado **fallará** el handshake.
  - Existe también `getUnsafeOkHttpClient()` (acepta cualquier certificado y cualquier host), pero **el login no lo usa** — lo usan el daemon de logs, el IP-check y el `Updater`.
- **Consecuencia para el servidor nuevo:** se puede servir el login por `http://45.32.207.189:<puerto>/main/account/login` sin problema de TLS, o por HTTPS con un certificado público válido (Let's Encrypt). Con HTTP plano, `partner_password` viaja en claro por la red: para el panel del superadministrador, con cuentas reales de jugadores, **lo sensato es HTTPS con certificado válido**. Ver §5.

### 1.5 Hallazgo: el login falso del ViewModel (la tecla Enter)

`LoginViewModel.java` y `LoginDataSource.java` (`output/analysis/login/`, decompilados en este pase):

- La tecla Enter en el campo de contraseña llama a `loginViewModel.login(usuario, clave)` → `LoginRepository.login` → `LoginDataSource.login`, que es **una plantilla falsa**:

```java
public Result<LoggedInUser> login(String str, String str2) {
    try {
        return new Result.Success(new LoggedInUser("NaN"));
    } catch (Exception e) {
        return new Result.Error(new IOException("Error logging in", e));
    }
}
```

- Siempre devuelve éxito con el usuario `"NaN"`, **sin tocar la red**. El observador de `LoginActivity` ve el éxito y arranca `MainActivity` **sin haber validado nada contra ningún servidor y sin escribir ninguna `config`**.
- **Consecuencia:** pulsar Enter abre la app sin login de servidor. Pero sin `config`, `MyService` no crea el canal CC (ver §1.6): el módulo arranca "a ciegas" — extracción local sí, órdenes del cerebro no. Es un resto de la plantilla de Android Studio que quedó en el APK; el camino real es el botón, que llama a `doLogin` directamente.
- Para el prototipo esto no se usa como vía de entrada (dejaría al módulo sin CC), pero conviene saberlo: **la pantalla de login no es una barrera de seguridad real del módulo**.

### 1.6 Qué pasa después del login — y sin login

`MainActivity.onCreate` llama a `App.runServiceWatcher()`; y **`App.onCreate` (la `Application`) también lo llama** (`output/analysis/chessai/overlay/jadx/sources/com/example/hhpokerx/App.java:120`). El vigilante arranca `MyService` si no está corriendo. Además, la ruta de boot es `BOOT_COMPLETED → BootReceiver → AutoStartService → MainActivity` (`AutoStartService.java`, decompilado en este pase: `startActivity(MainActivity)` directamente, **sin pasar por `LoginActivity`**).

`MyService` (hilo de arranque, `output/analysis/chessai/overlay/jadx/sources/com/example/hhpokerx/service/MyService.java:148-182`):

1. Levanta el servidor local Netty en 17770 (`NetServerLocal`, `NetCommon.defaultPort`).
2. Lee la pref `config` (por defecto `""`) y la valida con `parseAndValidateSettings`:
   - Si valida → `new CCServerController(configArray, context, Rooms.getRoomById(selected_room))`.
   - Si no → solo registra `"CC configuration not found! Skipping connection to CC server"` y **sigue sin canal CC**.
3. Lee la pref `daemon` (por defecto 0) y llama a `startDaemon(i)`; lee `cc_transfer_method` (por defecto `"0"`) y `use_proxy`.
4. El cambio de la pref `config` en caliente también reconecta el CC (listener `onSharedPreferenceChanged`, caso `"config"`); el cambio de `use_cc` a `false` desconecta el CC (`setDisable(true)`).

`CCServerController` (`output/analysis/decision/jadx/CCServerController.java:135-148, 218-240`):

- Al conectar TCP, manda `CSLogin` (tipo 0) con `deviceId=config[2]`, `password=config[3]`, `serial=AndroidID`, `os="Android"`, `bundleIdentifier=room.getBundle()` (`"pppoker"` para PPP, sala 2), `tweakVersion=VERSION_NAME`, `lang`, `version` = versión del **juego instalado** (`com.lein.pppoker.android`) y `device` con `fileId = MD5(MD5 del APK)` (cambia al recompilar).
- Luego ping `CSPing` (tipo 7) cada 3 s.
- `handleLoginResponse`: si `SCLogin.loginSuccess` es falso → muestra el texto de credenciales incorrectas, `showMessageAct` 30 s y **desconecta**. Si es verdadero → guarda en prefs `work_mode`, `wle` y, si `args` empieza por un dígito, `proxy_config` (el servidor puede imponer el proxy).

**Conclusión del flujo:** el login de partner es la vía normal para obtener la `config`, pero **ni la pantalla de login ni el login en sí son obligatorios para que el módulo funcione**: el servicio arranca con la `Application` y solo necesita la `config` en prefs. La extracción local (17770) funciona incluso sin `config`; las órdenes (CC) solo existen si la `config` es válida y el servidor CC responde `loginSuccess=true`.

---

## 2. Qué depende del servidor original y qué es local

| Parte | Depende del servidor original | Es local / se puede poner a mano |
|---|---|---|
| URL del login (`.../main/account/login`) | Sí: fijada a `https://admin.adv.sp.aishells.com` en `DaemonServerUrl.EUROPE` | Solo cambiando el enum en smali (§3.2) |
| Usuario y contraseña del jugador | Se validan contra el servidor original | El servidor nuevo valida contra su propia tabla de usuarios (panel del superadministrador) |
| `rooms` (qué salas existen, sus iconos y `credentialServer`) | Sí: las entrega la respuesta del login | Se pueden omitir en la respuesta (§3.3) o escribir `selected_room=2` en prefs |
| `credentials` → pref `config` | Sí: las entrega la respuesta del login | **Se puede escribir directamente en prefs** (§3.1) |
| `deviceCredentials` | Sí: opcional en la respuesta | Se puede no mandar; mandar `credentials` completa |
| `lastVersion` / `lastVersionUrl` | Sí: opcionales en la respuesta | Se pueden omitir (el APK pone la versión propia y `""`) |
| Canal CC (`host:port` de la `config`) | Sí: el host es el servidor CC | Es la `config` misma; apunta al cerebro |
| `daemon` (1 = EUROPE tras cada login) | Sí: `doLogin` lo fija a 1 (o 3 con `debug$`) | Se puede volver a poner a 0 tras el login, o no pasar por el login |
| Pantalla de login en sí | No: es UI local | Existe y se puede usar contra el servidor nuevo si se cambia la URL |
| Arranque del servicio y de 17770 | No | `App.onCreate` + vigilante; no pasan por el login |

---

## 3. Puntos exactos de modificación

### 3.1 Camino A — sin modificar el APK: escribir las prefs (recomendado para el prototipo)

**Archivos implicados:** ninguno del APK. Solo las preferencias `main` de la app (`/data/data/com.example.hhpoker/shared_prefs/main.xml` en el emulador, con root/adb).

**Prefs a escribir antes de arrancar el módulo:**

| Pref | Valor | Para qué |
|---|---|---|
| `config` | `"<host CC>:<puerto CC>:<deviceId>:<password>"` | Dirección y credenciales del servidor CC del cerebro. 4 partes por `":"`, puerto > 0 |
| `selected_room` | `2` (int) | Sala PPP (`"Ppp"`, bundle `"pppoker"`) |
| `daemon` | `0` (int) | NONE: el `Daemon` no emite ninguna petición al servidor original |
| `use_cc` | `true` (bool) | Canal CC activo (es su valor por defecto) |
| `cc_transfer_method` | `"0"` (string) | Codec directo, sin AES ni deflate (es su valor por defecto) |
| `actions_enabled` | `true` (bool) | El interruptor local de ejecución (es su valor por defecto) |

**Por qué funciona sin tocar el login:** `App.onCreate` arranca el vigilante del servicio y `MyService` lee la `config` de prefs al arrancar (ver §1.6). La ruta de boot (`AutoStartService → MainActivity`) ni siquiera pasa por `LoginActivity`.

**Límites y riesgos de este camino:**
- **No hay que escribir las prefs `login` ni `password`.** Si existen, `LoginActivity` hace auto-login contra el servidor original al abrirse la app por el icono (POST a `https://admin.adv.sp.aishells.com/main/account/login`), que fallará con toast — y, peor, si algún día respondiera, **volvería a poner `daemon=1` y sobrescribiría la `config`**. Con `login`/`password` ausentes, la pantalla de login solo muestra el formulario y no contacta a nadie.
- Abrir la app por el icono deja al usuario en la pantalla de login (sin `config` no hay auto-login que hacer, pero tampoco hay botón que arranque el servicio: el servicio ya está corriendo por la `Application`). **A confirmar en el emulador:** que al abrir por icono con las prefs escritas el overlay y el servicio sigan activos aunque la pantalla de login esté delante.
- Escribir las prefs exige root en el emulador (o `adb run-as` con el APK debuggable, que no es el caso). En el emulador de Hugo, con root, es viable; en un teléfono sin root, no.
- Cada jugador (A, B, C) necesita su propia instalación con su propia `config` (`deviceId`/`password` distintos por pantalla). Es el mismo APK, tres instalaciones, igual que con las llaves del §1 del panel: la `config` hace el papel de credencial por pantalla.
- Si se borran los datos de la app, hay que volver a escribir las prefs.

**Dificultad:** fácil (sin recompilar, sin PK). Es el camino para probar primero si el clonado funciona.

### 3.2 Camino B — modificando el APK: cambiar la URL base del login

**Archivo:** `com.example.hhpokerx.daemon.DaemonServerUrl` (`output/analysis/broad/jadx/DaemonServerUrl.java`), en `classes.dex`.

**Punto exacto:** el enum tiene 4 valores cargados con `Deobfuscator.app.Release.getString(long)`. La modificación mínima en smali (apktool, sin tocar el código Java) es sustituir, en el `<clinit>` del enum, la llamada a `Deobfuscator` por una `const-string` con la URL nueva. Dos variantes:

| Variante | Qué se cambia | Efecto |
|---|---|---|
| B1 — cambiar `EUROPE` | La constante `EUROPE` pasa a ser `"http://45.32.207.189:<puerto>/main/account/daemon-ping"` (o `https://` con certificado válido) | Cambian a la vez el login (`getLoginUrl()` = base + `/main/account/login`), el logout y el daemon-ping. El login y el daemon apuntan al servidor nuevo. Es lo coherente con el panel: el mismo servidor sirve login, daemon y cerebro |
| B2 — cambiar solo `getLoginUrl()` | El método devuelve directamente `"http://45.32.207.189:<puerto>/main/account/login"` (const-string) | Solo el login cambia de servidor; el daemon seguiría en EUROPE salvo que `daemon=0`. Más quirúrgico, pero deja dos bases distintas |

**Dificultad:** media. Exige apktool + `zipalign` + **re-firmar con la PK de Hugo** + subir la versión (versionCode 100030 → siguiente). La PK va por vía segura, nunca por chat. Sin la PK no se puede re-firmar con la identidad original; con otra firma el módulo cambia de identidad (permiso de firma, LSPosed, actualizador). Ver el inventario de modificación (§15) para el resto de consecuencias de re-firmar.

**Nota:** no hace falta re-ofuscar nada con Paranoid: la cadena nueva va en claro en smali (`const-string`), igual que otras cadenas del APK. El `DaemonServerUrl` modificado deja de depender del desofuscador para esa constante.

### 3.3 Lo que el servidor nuevo debe devolver (formato mínimo y completo)

Endpoint: `POST /main/account/login` en `45.32.207.189:<puerto>`. El APK manda el JSON del §1.2 (`partner_name`, `partner_password`, `serial`, `apkRoot`) y exige HTTP `200` con un JSON con `status == "SUCCESS"` y `credentials` válida. **Respuesta mínima que el APK acepta:**

```json
{
  "status": "SUCCESS",
  "credentials": "45.32.207.189:<puerto CC>:<deviceId>:<password>"
}
```

Sin `rooms`, el APK pone `selected_room=0` (sala 0, sin clase de juego) — funciona para el CC, pero la sala no es PPP. **Respuesta recomendada para el prototipo (con la sala PPP):**

```json
{
  "status": "SUCCESS",
  "credentials": "45.32.207.189:<puerto CC>:<deviceId>:<password>",
  "rooms": {
    "Ppp": {
      "icon": "",
      "credentialServer": "45.32.207.189",
      "apkLink": "",
      "allowNoRootApk": false
    }
  },
  "lastVersion": "1.0.0030",
  "lastVersionUrl": ""
}
```

Notas sobre la respuesta:
- La clave de sala es el nombre exacto `"Ppp"`. Con una sola sala en el JSON, `selected_room` queda en 2 (PPP).
- `icon` y `credentialServer` son **obligatorios** por sala (`getString`); si faltan, el login entero falla con toast. `icon` puede ser `""` (se guarda, no se valida su contenido en el login).
- `apkLink` y demás enlaces son opcionales (`optString`): pueden ir vacíos.
- Si se manda `deviceCredentials`, la `credentials` final es `credentialServer + ":" + deviceCredentials`; lo más simple es mandar `credentials` completa y no mandar `deviceCredentials`.
- `status` distinto de `"SUCCESS"` → el APK muestra `"Login error: <code>"` y no entra. Si el usuario no existe o la contraseña no coincide, el servidor debe responder `status` distinto de `"SUCCESS"` con un `code` (por ejemplo `"INVALID_CREDENTIALS"`).
- La respuesta es JSON plano; el APK no exige ningún header especial ni cifrado en el cuerpo.

**Cómo encaja el panel del superadministrador:** el panel crea usuarios con contraseña (hash en el servidor). El login de partner es exactamente ese login: el APK manda `partner_name`/`partner_password`, el servidor nuevo busca al usuario en su tabla, y si coincide responde `SUCCESS` con las `credentials` del CC para esa pantalla. La letra (A/B/C) y el modelo los asigna el superadministrador en el panel, no el login: el login solo autentica y entrega la `config`. Las llaves repartidas (`X-Feed-Key`) ya no hacen falta para el APK; el feed del cerebro sigue necesitando identificar la pantalla, y eso ahora lo da el usuario del login (o la `config` por pantalla).

### 3.4 Lo que el login NO resuelve: el servidor CC

La `credentials` apunta a un **servidor CC por TCP** (protocolo del estudio CC: framing de 22 bytes, `CSLogin` tipo 0, `SCLogin` tipo 1, ping cada 3 s, `SCAction` tipo 4, sin ACK). No es el feed HTTP del cerebro (puerto 8765, `/api/feed/event`).

- El cerebro de Hugo, en el commit `d50d262` (v2.10), **no habla CC**: no hay `SCAction`, ni `CCPackage`, ni `CSLogin` en el paquete revisado. El ejecutor consejo→`SCAction` tampoco existe todavía.
- Por tanto, el servidor nuevo tiene que tener **dos escuchas**: el feed HTTP (8765, ya existe) y el CC TCP (puerto a elegir, por ejemplo el mismo host con otro puerto), o un proceso CC aparte que hable con el cerebro.
- El login de partner puede tener éxito y el CC conectar, pero si el servidor CC no responde `SCLogin{loginSuccess=true}`, el APK desconecta el canal y no llegan órdenes (la extracción local seguiría funcionando).
- **Respuesta mínima del CC al conectar:** `SCLogin` con `loginSuccess=true` y `workMode=2` (SEMIAUTOMATIC, ver estudio CC §5.3). El resto de campos (`wle`, `args`) son opcionales: si `args` no empieza por un dígito, simplemente no se guarda `proxy_config`.

### 3.5 Tabla de puntos de modificación

| # | Punto | Archivo / clase / método | Cambio | Dificultad |
|---|---|---|---|---|
| 1 | `config` por prefs | Prefs `main` de la app (sin tocar el DEX) | Escribir `config`, `selected_room=2`, `daemon=0`, `use_cc=true`, `cc_transfer_method="0"` | Fácil, sin recompilar ni PK |
| 2 | URL base del login | `DaemonServerUrl.<clinit>` (`classes.dex`) | `EUROPE` → base del servidor nuevo (smali, `const-string`) | Media, exige re-firmar con la PK |
| 3 | Solo la URL de login | `DaemonServerUrl.getLoginUrl()` (`classes.dex`) | Devolver directamente la URL del servidor nuevo | Media, exige re-firmar con la PK |
| 4 | Endpoint del login | Servidor nuevo, `POST /main/account/login` | Devolver el JSON del §3.3 con `status`, `credentials` y `rooms.Ppp` | Trabajo del servidor (Hugo), sin tocar el APK |
| 5 | Servidor CC | Servidor nuevo, escucha TCP | Hablar el protocolo CC (framing 22 bytes, `SCLogin` con éxito, `SCAction`) | Trabajo del servidor; es lo que falta por construir |
| 6 | `daemon` tras el login | Pref `daemon` | Volver a ponerla a `0` después de cada login de partner (o no pasar por el login) | Fácil, es solo una pref |
| 7 | Contraseña en claro | Servidor nuevo | Servir el login por HTTPS con certificado válido (Let's Encrypt) en vez de HTTP plano | Trabajo del servidor; recomendado por el panel |

---

## 4. Alternativa sin modificar el APK (camino A, en detalle)

Servir `/main/account/login` en el servidor nuevo **no basta por sí solo** (§3.1): el APK seguirá POSTeando al servidor original porque la URL está fijada en el enum. Las alternativas sin recompilar son:

**A1. Escribir las prefs (recomendada).** Ver §3.1. Es la vía para probar primero si el clonado funciona. El login de partner queda sin usar; el panel del superadministrador sigue teniendo sentido como gestión de usuarios y letras, pero la entrega de la `config` a cada jugador se hace escribiendo sus prefs (o, más adelante, por el camino B).

**A2. Desvío por DNS/`hosts` en el emulador.** Apuntar `admin.adv.sp.aishells.com` a `45.32.207.189` en el `hosts` del emulador o en su DNS. **No funciona para el login:** la URL es `https://` y el cliente es el seguro (`getSafeOkHttpClient`); el certificado del servidor nuevo no es válido para ese dominio y el handshake TLS falla antes de mandar nada. Solo funcionaría si Hugo tuviera un certificado válido para ese dominio, que no tiene. **Descartada para el login.** (Para el daemon-ping, que también es HTTPS, aplica lo mismo.)

**A3. Proxy MITM con certificado propio instalado en el emulador.** Técnicamente posible (instalar una CA propia en el emulador y terminar TLS), pero es frágil, exige tocar el almacén de certificados del emulador y no es lo que Hugo quiere para el prototipo. No se recomienda; el camino A1 es más simple y el B es el definitivo.

**Riesgos y límites del camino A1:**
- Sin login de partner, el panel no entrega la `config` solo: hay que escribir las prefs por jugador (A, B, C) a mano o con un script por adb.
- La pantalla de login sigue apareciendo al abrir por icono; no bloquea el servicio (que ya corre), pero es ruido para el jugador. **A confirmar en el emulador** que el overlay sigue activo con la pantalla de login delante.
- Si el jugador pulsa el botón de login con sus credenciales del panel, el POST va al servidor original y falla (toast) — y si algún día respondiera, sobrescribiría la `config` y pondría `daemon=1`. Para el prototipo, los jugadores no deben pulsar ese botón; con el camino B, ese botón ya apunta al servidor nuevo y es el flujo normal.
- El `fileId` del `CSLogin` es `MD5(MD5 del APK)`: con el APK sin modificar, es el original; el servidor CC nuevo no debe exigir un `fileId` concreto (no hay forma de saber qué validaba el original — **a confirmar** en vivo).

---

## 5. Veredicto

**Sí, se puede mandar el login al servidor nuevo de Hugo, y los puntos exactos están identificados:**

1. **Para probar ya, sin tocar el APK:** escribir las prefs (`config` con el host:puerto del CC del cerebro, `selected_room=2`, `daemon=0`). El servicio arranca solo y el login original no interviene. **No hace falta la PK.**
2. **Para el flujo definitivo con el panel del superadministrador:** cambiar la URL base en `DaemonServerUrl` (smali, apktool) para que el login apunte a `45.32.207.189`, servir `POST /main/account/login` con la respuesta del §3.3, y re-firmar con la PK de Hugo (por vía segura). El login que ya trae el APK pasa a ser el login del panel: usuario y contraseña del jugador, y el servidor devuelve la `config` del CC.
3. **Lo que falta, en los dos caminos:** el servidor CC del cerebro (escucha TCP con el protocolo del estudio CC) y el ejecutor consejo→`SCAction`. Sin eso, el login puede funcionar pero no llegan órdenes a la mesa.

**Qué necesita Nena de Hugo para hacerlo:**
- La IP y el puerto del servidor (ya dados: `45.32.207.189`, falta el puerto del CC y el del login si no es el 8765).
- Las credenciales CC por pantalla (`deviceId`/`password` para A, B y C), o que el servidor las genere al crear al usuario.
- La PK solo si se va por el camino B (re-firmar), por vía segura, cuando Hugo lo indique.
- Nada más: la variante, el big blind y la mesa los dará el juego mañana, como ya acordaron.

**Nota de seguridad (verificada en el código):** la contraseña del login viaja en el JSON del POST y queda registrada en logcat (`HTTP_LOGIN_REQ` con el cuerpo). Con HTTP plano también viaja en claro por la red. Para el panel, con cuentas reales, el login debe servirse por HTTPS con un certificado válido.

---

## 6. Puntos a confirmar (solo en vivo o con el servidor nuevo)

1. Que con las prefs escritas (camino A) el servicio, el overlay y el CC arranquen al iniciar la app, y que la pantalla de login delante no los apague.
2. Que el servidor CC nuevo acepte el `CSLogin` tal cual (qué valida de `deviceId`/`password`/`serial`/`bundleIdentifier`/`fileId`): el original no se puede observar sin tráfico real.
3. Si el servidor CC responde al ping con `SCFuelBalance` o si el tipo 5 llega por otro camino (ya listado en el estudio Chessai).
4. Que la respuesta mínima del §3.3 (con `rooms.Ppp`) deje `selected_room=2` y arranque el CC en el primer login real contra el servidor nuevo.
5. Que el `fileId` (MD5 del APK) no sea exigido por el servidor nuevo — con el APK sin modificar es el original; si se recompila, cambia.
6. Los ya conocidos: proxy MITM 4000 o 3999, framing 17770, codec PPP, `hand_id`, montos, `SeatStatus.status`.

---

## 7. Archivos producidos y verificación

- Este informe: `output/report_pokerx_login_servidor_nuevo.md`.
- Decompilados nuevos en este pase: `output/analysis/login/HttpClient.java`, `RoomApkLinkResolver.java`, `LoginViewModel.java`, `LoginDataSource.java` (JADX 1.5.7, `--single-class`, OpenJDK 25).
- Reutilizados sin tocar: `output/analysis/salidas/sources/.../LoginActivity.java`, `Daemon.java`, `output/analysis/broad/jadx/DaemonServerUrl.java`, `output/analysis/chessai/cc/Utils.java`, `Rooms.java`, `Room.java`, `output/analysis/decision/jadx/CCServerController.java`, `output/analysis/chessai/overlay/jadx/sources/.../MyService.java`, `App.java`.
- APK intacto y sin modificar; no se instaló ni ejecutó nada; sin contacto con servidores externos ni cuentas reales. Ningún informe anterior fue tocado.
