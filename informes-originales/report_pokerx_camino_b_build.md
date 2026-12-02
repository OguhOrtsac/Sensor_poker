# Camino B — Build de la APK modificada (login contra el panel del cerebro)

**Fecha:** 2026-12-01 ~12:00 CST
**Entrega:** `~/workspace/apk_lab/mod/PokerX_v1.0.0031_mod.apk`
**Informe:** `~/workspace/apk_lab/output/report_pokerx_camino_b_build.md`
**Origen:** copia de trabajo `~/workspace/apk_lab/mod/PokerX_v1.0.0030_orig_copy.apk`
(MD5 `b66864a96956b178206577de04e9972a`, igual que el original, intacto — ver §5)

## 0. Resumen

La APK modificada hace login contra el panel del cerebro (`POST
https://45.32.207.189:8765/panel/api/login`) con la huella SHA-256 del
certificado autofirmado fijada en el cliente HTTP del login, guarda el token
y la asignación de letra/modelo/mesa en `SharedPreferences`, escribe además
la configuración del canal CC para que `MyService` conecte con el servidor
CC que vive **dentro del cerebro (Vultr, puerto 19001)**, y deja el daemon
en 0 (NONE). No se tocó el canal CC en sí, ni el proxy MITM 4000, ni
`WSPppServer` 16633, ni `PPPGameConnector` 18999, ni el canal 17770, ni
`DelayedActions`, ni Payment/gas (queda dormido), ni las DLL .NET.

**Puente consejo → SCAction (decisión de Hugo 2026-12-01):** es el canal CC,
externo, **sin modificar la APK para el puente**. La APK ya habla CC de
fábrica; el servidor CC en Python lo construye Hugo aparte dentro del
cerebro. El mapeo de tags 17770 que se pidió en un primer momento quedó
cancelado por esa decisión y **no se hizo** (no hacía falta para el build).

## 1. Cambios smali exactos

Árbol de trabajo: `~/workspace/apk_lab/mod/decoded/` — **re-decodificado con
apktool 2.9.3** (ver §4: el árbol anterior, de apktool 2.7.0, no compilaba).
Fuentes de los parches, por si hay que re-aplicarlos:
`~/workspace/apk_lab/mod/patches/` (`lambda_doLogin2.smali.txt`,
`lambda_onResponse1.smali.txt`, `PinnedTrustManager.smali`).

### 1.1 `smali/com/example/hhpokerx/daemon/DaemonServerUrl.smali`

**EUROPE, líneas 66–72.** Antes (código viejo del operador):

```smali
const-wide v4, -0x160703cc3aee6b22L
invoke-static {v4, v5}, Lio/michaelrocks/paranoid/Deobfuscator$app$Release;->getString(J)Ljava/lang/String;
move-result-object v4
```
(= `https://admin.adv.sp.aishells.com/main/account/daemon-ping`)

Después:

```smali
# CAMINO B v2.12 (2026-12-01): EUROPE re-apuntado al servidor nuevo de Hugo.
const-string v4, "https://45.32.207.189:8765/main/account/daemon-ping"
```
El placeholder `__PUERTO_LOGIN__` de la preparación quedó eliminado. El
daemon queda inerte (daemon=0 tras el login), así que esta URL no se usa en
el prototipo; se deja consistente para `getBaseUrl()`/`getLogoutUrl()`.

**`getLoginUrl()`, líneas 264–272 — método reescrito entero.** Antes:
`base + Deobfuscator.getString(...)` = `base + "/main/account/login"`
(el endpoint del operador). Después:

```smali
.method public getLoginUrl()Ljava/lang/String;
    .locals 1
    const-string v0, "https://45.32.207.189:8765/panel/api/login"
    return-object v0
.end method
```
Único llamador: `LoginActivity.lambda$doLogin$2`. `getLogoutUrl()` y
`getBaseUrl()` sin tocar (el logout de `SettingsFragment` dará 404 en el
cerebro, no fatal; el daemon-ping no se emite con daemon=0).

### 1.2 `smali/com/example/hhpokerx/ui/login/LoginActivity.smali`

**`doLogin(String, String)`, líneas 100–~160 — daemon forzado a 0.**
Antes: `const/4 v0, 0x3` (usuario con `debug$`) o `const/4 v0, 0x1`
(resto) → se escribía la pref `daemon` = 3 (DBG) o 1 (EUROPE). Después,
líneas 145 y 150: ambas ramas son `const/4 v0, 0x0` → `daemon` = 0 (NONE).
Nunca 2 (`getUrlById(2)` devuelve null → NPE en `MyService.startDaemon`).
El resto de `doLogin` sin tocar: sigue detectando `debug$` para `isDebug`
y sigue lanzando el hilo `"login-request"` con `lambda$doLogin$2`.

**`lambda$doLogin$2` (método sintético, líneas 571–~793) — reescrito entero**
(fuente en `mod/patches/lambda_doLogin2.smali.txt`). Antes: construía el
JSON `{partner_name, partner_password, serial, apkRoot}`, lo POSTeaba con
`HttpClient.getSafeOkHttpClient()` a `DaemonServerUrl.getLoginUrl()`, y
logaba `HTTP_LOGIN_REQ` con el cuerpo completo. Después:

- Cliente: `HttpClient.getPinnedOkHttpClient()` (línea 593, ver §2).
- JSON: `{"usuario": <usuario sin el prefijo "debug$">, "password": <clave>}`
  (+ `"table"` si la pref `panel_table` > 0). Ya no se mandan `serial` ni
  `apkRoot`; se quita la lógica del prefijo `$` de test (el panel no la usa).
- Se mantiene la escritura de la pref `is_root` y la línea de log
  `HTTP_LOGIN_REQ` (igual que el original — ver §6: sigue logando la clave
  en logcat).
- La respuesta la sigue procesando `LoginActivity$6` (callback sin tocar,
  salvo su `lambda$onResponse$1`).

### 1.3 `smali/com/example/hhpokerx/ui/login/LoginActivity$6.smali`

**`lambda$onResponse$1` (líneas 87–~402) — reescrito entero**
(fuente en `mod/patches/lambda_onResponse1.smali.txt`). Antes: exigía HTTP
200, `getString("status") == "SUCCESS"`, parseaba `rooms` (cada uno con
`icon` y `credentialServer`) y `getString("credentials")` validado por
`Utils.parseAndValidateSettings` (4 partes por `:`) — si no, lanzaba
`"Received bad credentials!"` — y guardaba `config`, `selected_room`,
`serial`, `login`, `password`, `update_version`, `update_url`.

Después:

- HTTP != 200 → excepción `"HTTP error: <código>"` → toast (mismo
  comportamiento de error que antes).
- `getString("token")` obligatorio; se guarda en la pref `panel_token`
  (línea 144). `login`, `password` y `serial` se guardan como antes
  (auto-login en el próximo arranque).
- `optJSONArray("asignaciones")` → primer elemento → prefs `panel_letra`
  (líneas ~307), `panel_modelo` (~313) y `panel_table` (~319), con
  `optString`/`optInt` (sin `asignaciones` — login sin mesa — se entra
  igual y la letra se asigna después por el panel o por un heartbeat con
  mesa).
- **Sin chequeo de `credentials`, sin canal CC que crear en la APK.**
- `daemon` = 0, `selected_room` = 2 (PPP).
- **Config CC (decisión de Hugo 2026-12-01, corrección final: el servidor
  CC va dentro del cerebro, en Vultr — no en la computadora de Hugo):**
  se construye con `StringBuilder` (líneas ~194–227) la cadena
  `"45.32.207.189:19001:" + <usuario> + ":cc"` y se guarda en la pref
  `config` (línea 204). Además se escriben `use_cc` = true (línea 230),
  `cc_transfer_method` = `"0"` (línea 238, trama en claro, codec directo)
  y `actions_enabled` = true (línea 246). La cadena cumple
  `parseAndValidateSettings` (4 partes, puerto > 0). La clave del panel
  **no** viaja por el canal CC: la password del config es la fija `"cc"`
  (el servidor CC acepta cualquier contraseña y solo la registra).
  `CCServerController`/`CCClient` no se tocaron: solo se les alimenta la
  config, que `MyService` lee al arrancar.
- Al final arranca `MainActivity`, como antes. Cualquier excepción →
  `printStackTrace` + Toast (igual que antes).

### 1.4 `smali/com/example/hhpokerx/net/HttpClient.smali`

**Nuevo método `getPinnedOkHttpClient()`, líneas 305–~370** (insertado
antes de `getUnsafeOkHttpClient()`). Ver §2. `getSafeOkHttpClient()` y
`getUnsafeOkHttpClient()` sin tocar; solo el login usa el cliente fijado.

### 1.5 `smali/com/example/hhpokerx/net/PinnedTrustManager.smali` (nuevo)

Clase nueva (fuente también en `mod/patches/PinnedTrustManager.smali`).
Ver §2.

### 1.6 `smali/com/example/hhpokerx/xp/master/handlers/CSGameActionHandler.smali`

Línea 56: la llamada `invoke-static {p2}, .../net/TgNotifer;->sendMessage(...)`
sustituida por un comentario (decisión de Hugo 2026-11-30). Los archivos
`net/TgNotifer.smali` y `net/TgNotifer$1.smali` están **borrados** del árbol.
El mensaje formateado en `p2` queda como código muerto inofensivo.
(Re-aplicado en el árbol 2.9.3; era parte de la preparación previa.)

### 1.7 `apktool.yml`

`versionCode: 100030 → 100031`, `versionName: 1.0.0030 → 1.0.0031`
(líneas 15–16). Paquete sin tocar: `com.example.hhpoker`.

### 1.8 No tocado (verificado)

Nombre de paquete, Payment/gas (dormido), DLLs .NET, proxy MITM 4000,
`WSPppServer` 16633, `PPPGameConnector` 18999, canal 17770,
`DelayedActions`, canal CC en sí. La URL vieja del operador
`admin.adv.sp.aishells.com` no aparece en ningún DEX del APK construido
(ver §5); la URL de Payment (`services.adv.sp.aishells.com`, constante
ofuscada Paranoid, dormida) sigue intacta como antes.

## 2. Cómo quedó implementado el pin de huella

Huella fijada (entregada por Hugo 2026-12-01, tres lecturas idénticas del
certificado servido):

- SHA-256: `A4:5D:AE:5F:61:33:6E:05:D8:81:31:66:24:42:25:16:05:35:4E:3B:F8:9F:67:EF:CA:BD:56:39:B4:F3:FB:39`
- Pin SPKI alternativo (no usado, ver abajo):
  `KTia+EdHvpR8rYvo2CstbHwD3dCb1vHHgo+M6XvnQu0=`

**Por qué no `CertificatePinner` de OkHttp:** con un certificado autofirmado,
la verificación de confianza del sistema corre antes y falla; el pin tiene
que vivir en el `TrustManager`.

**Implementación (dos piezas):**

1. `net/PinnedTrustManager.smali` (nuevo, implementa `X509TrustManager`):
   - `checkServerTrusted(X509Certificate[], String)`: calcula el SHA-256
     de cada certificado presentado (`MessageDigest.getInstance("SHA-256")`
     + `getEncoded()`), lo convierte a hexadecimal en mayúsculas sin `:`
     y lo compara con la constante de la línea 33:
     `A45DAE5F61336E05D88131662442251605354E3BF89F67EFCABD5639B4F3FB39`.
     Si coincide, acepta; si no, lanza `CertificateException`.
   - `checkClientTrusted`: no-op (el servidor no pide certificado de cliente).
   - `getAcceptedIssuers`: devuelve un array vacío (igual que el
     `HttpClient$3` existente, el TrustManager "unsafe" del código original).
2. `net/HttpClient.getPinnedOkHttpClient()` (nuevo, líneas 305–~370):
   parte de `getSafeOkHttpClient()` (TLS 1.2 + CLEARTEXT) y construye
   `newBuilder().sslSocketFactory(ctx.getSocketFactory(), tm).build()` con
   un `SSLContext` de tipo `TLS` inicializado con el `PinnedTrustManager`.
   Si algo falla al construir el cliente fijado, el `catch` devuelve el
   cliente seguro tal cual: el login falla limpio con error TLS, sin
   crashear. Solo el login usa este cliente.

**Verificación en el APK construido:** la huella en hexadecimal aparece 1
vez en `classes.dex` y la clase `PinnedTrustManager` aparece 2 veces
(clase + referencia desde `HttpClient`). El hostname verifier es el de
OkHttp por defecto: se asume que el certificado v2.12 lleva SAN IP
`45.32.207.189` (ver §6, punto abierto para la Prueba 2).

## 3. Verificación del build y del firmado

### 3.1 Build

```text
$ java -Djava.io.tmpdir=~/workspace/apk_lab/mod/build-tmp -Xmx2048m \
    -jar ~/workspace/apk_lab/tools/apktool/apktool.jar b --use-aapt2 \
    -o ~/workspace/apk_lab/mod/PokerX_v1.0.0031_mod-unsigned.apk decoded
I: Built apk into: /home/hatch/workspace/apk_lab/mod/PokerX_v1.0.0031_mod-unsigned.apk
EXIT:0   (73.226.944 bytes)
```

### 3.2 Zipalign + firma

```text
$ zipalign -f 4 PokerX_v1.0.0031_mod-unsigned.apk PokerX_v1.0.0031_mod-aligned.apk
ZIPALIGN-OK
$ apksigner sign --ks debug.keystore --ks-pass pass:android --key-pass pass:android \
    --ks-key-alias androiddebugkey \
    --v1-signing-enabled false --v2-signing-enabled true --v3-signing-enabled false \
    --out PokerX_v1.0.0031_mod.apk PokerX_v1.0.0031_mod-aligned.apk
SIGN-OK
$ zipalign -c 4 PokerX_v1.0.0031_mod.apk
ALIGN-OK
```

Nota: el primer firmado (sin `--v3-signing-enabled false`) produjo firma
**v3** en vez de v2 — apksigner 35.0.0 firma v3 por defecto aunque se pida
v2. Se re-firmó con v3 desactivado para quedar **v2-only, como el original**.

### 3.3 Verificación

```text
$ apksigner verify --verbose PokerX_v1.0.0031_mod.apk
Verifies
Verified using v1 scheme (JAR signing): false
Verified using v2 scheme (APK Signature Scheme v2): true
Verified using v3 scheme (APK Signature Scheme v3): false
Number of signers: 1
Signer #1 certificate DN: CN=Android Debug, O=Android, C=US
Signer #1 certificate SHA-256 digest: bde519e53dc4f186e29962f0a43a4e28a387fff01a9511047543a3a2115cbf8f

$ aapt2 dump badging PokerX_v1.0.0031_mod.apk
package: name='com.example.hhpoker' versionCode='100031' versionName='1.0.0031'
launchable-activity: name='com.example.hhpokerx.ui.login.LoginActivity'

$ md5sum PokerX_v1.0.0031_mod.apk
2f45434d8b9f011b8467b7e8363bc9ab

$ unzip -l PokerX_v1.0.0031_mod.apk | grep -c "classes.*\.dex"
16
```

Contenido del DEX construido (búsqueda sobre `classes*.dex` extraídos del
APK final):

| Búsqueda | Resultado |
|---|---|
| `https://45.32.207.189:8765/panel/api/login` | 1 ocurrencia (`classes.dex`) |
| Huella `A45DAE5F…F3FB39` | 1 ocurrencia (`classes.dex`) |
| `PinnedTrustManager` | 2 ocurrencias |
| `45.32.207.189:19001:` (config CC) | 1 ocurrencia |
| `admin.adv.sp.aishells.com` (operador viejo) | **0 ocurrencias** |
| `10.0.2.2` (alias viejo, superseded) | **0 ocurrencias** |
| `__PUERTO_LOGIN__` / `__PUERTO_CC__` | 0 ocurrencias |

## 4. Diagnóstico del fallo del primer build (resuelto)

El primer intento de `apktool b` sobre el árbol de la preparación falló en
`"Building resources..."` con `java.io.IOException: No such file or directory`
y, al ver la salida completa, con errores de aapt2:

```text
W: decoded/res/values-v34/colors.xml:33: error: resource android:color/Teal_800 not found.
W: ... Indigo_700, Blue_800, Purple_700, Pink_700, Teal_700, Red_700, ...
W: error: failed linking references.
```

Causa raíz: el árbol de la preparación se había decodificado con el
**apktool 2.7.0 de Debian**, que decodifica los colores dinámicos Material
(`m3_sys_color_dynamic_*` en `res/values-v34/colors.xml`) a colores del
framework de API 34 (`Teal_800`, `Indigo_700`, …). El framework que usa
apktool (`/root/.local/share/apktool/framework/1.apk`, el empaquetado con
apktool 2.9.3, API 23: `minSdkVersion 23 / targetSdkVersion 23`) no tiene
esos símbolos, así que el enlace de recursos falla. **No era un problema de
mis parches** (los 16 DEX se smaliaban bien); era el árbol decodificado.

Solución: re-decodificar la copia original con **apktool 2.9.3** (que
decodifica esos mismos colores a `system_*`, p. ej.
`@android:color/system_background_dark`, que sí existen en el framework
empaquetado) y re-aplicar todos los parches sobre el árbol fresco. El árbol
2.7.0 quedó guardado como `~/workspace/apk_lab/mod/decoded-270-backup/`
por referencia; el framework viejo se guardó como
`~/workspace/apk_lab/mod/framework-1-old.apk`. Tras el cambio, el build
pasó a la primera (exit 0). Los 6 archivos smali tocados se habían
verificado antes con `smali assemble` (exit 0 cada uno).

## 5. APK entregado

- **APK firmado:** `~/workspace/apk_lab/mod/PokerX_v1.0.0031_mod.apk`
  (73.254.403 bytes, MD5 `2f45434d8b9f011b8467b7e8363bc9ab`)
- Intermedios: `PokerX_v1.0.0031_mod-unsigned.apk` (apktool),
  `PokerX_v1.0.0031_mod-aligned.apk` (zipalign), ambos en
  `~/workspace/apk_lab/mod/`.
- Keystore: `~/workspace/apk_lab/mod/debug.keystore` (alias
  `androiddebugkey`, certificado SHA-256
  `BD:E5:19:E5:3D:C4:F1:86:E2:99:62:F0:A4:3A:4E:28:A3:87:FF:F0:1A:95:11:04:75:43:A3:A2:11:5C:BF:8F`
  — coincide con el digest del firmante verificado arriba).
- **Original intacto:** `~/workspace/apk_lab/apk_raw/PokerX_v1.0.0030.apk`
  sigue con MD5 `b66864a96956b178206577de04e9972a` (verificado tras el
  firmado; la copia de trabajo tiene el mismo MD5).
- Log del build: `~/workspace/apk_lab/mod/build-log.txt`.

## 6. Lo que NO se pudo hacer / qué falta (para la Prueba 2 de Hugo)

1. **Sin prueba en vivo.** No se instaló ni ejecutó ninguna APK, no se hizo
   ningún login de prueba contra el panel (ni con usuarios de prueba) y no
   se tocó ningún servidor en vivo. La Prueba 2 (emulador de Hugo) es la
   que valida el login, el pin y la conexión CC.
2. **Suposición a verificar en la Prueba 2: el SAN del certificado.**
   El hostname verifier es el de OkHttp por defecto; se asume que el
   certificado v2.12 lleva SAN IP `45.32.207.189`. Si el handshake falla
   por hostname, el arreglo es un `HostnameVerifier` propio — no se añadió
   preventivamente.
3. **La letra en el login depende de la pref `panel_table`.** La APK solo
   manda `"table"` en el login si `panel_table` > 0; si no, `asignaciones`
   viene vacía y la letra hay que asignarla a mano en el panel o con un
   heartbeat con mesa. Para la prueba PLO5, dejar `panel_table` = 2
   (3 para PLO6) antes del login, o asignar la letra en el panel.
4. **La clave del panel sigue logándose en logcat.** La línea
   `HTTP_LOGIN_REQ` con el cuerpo completo (clave incluida) se mantuvo
   igual que en el código original. No es un cambio nuevo, pero conviene
   saberlo al depurar.
5. **El servidor CC (puerto 19001) aún se está construyendo en el repo
   del cerebro.** La APK ya escribe la config para conectar a él; si el
   servidor CC no está arriba cuando `MyService` arranque, el CC
   reintentará/fallará sin afectar al login ni al feed (el login no
   depende del CC).
6. **Recordatorio pendiente (solo cuando el prototipo funcione):** añadir
   en el servidor una comprobación que fije el certificado de firma de
   esta APK modificada (SHA-256 `BD:E5:…:8F`, el del keystore debug) y
   rechace otros certificados. No plantearlo antes de que el prototipo
   funcione.
