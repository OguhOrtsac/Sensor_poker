# Builds — historial de la APK modificada

## ⚠️ La APK NO va por push normal de archivos

La APK pesa **~73 MB** y el push de archivos a GitHub desde el laboratorio tiene un **límite de 16 MiB** por push. Por eso la APK **no** está en este repo como archivo: cuando el repo exista, hay que subirla como **asset de un Release de GitHub** (p. ej. Release `v2.0.2` con el archivo `PokerX_v1.0.0032_mod.apk` adjunto). Los documentos de este repo describen cada build con su MD5, tamaño y firma para poder verificar el asset descargado.

La APK original (`PokerX_v1.0.0030.apk`, 71,6 MB) **tampoco** va al repo: queda en el laboratorio (`apk_raw/`), intacta, MD5 `b66864a96956b178206577de04e9972a`.

---

## Historial

### 2.0.2 — Chessai (actual, 2026-12-02 ~00:50 CST)

| Dato | Valor |
|---|---|
| Archivo | `PokerX_v1.0.0032_mod.apk` (el archivo se sigue llamando PokerX; la app dentro es **Chessai 2.0.2**) |
| Tamaño | 73.278.979 bytes |
| MD5 | `e2494d0e909efb4a2630c9086306984e` |
| Paquete | `com.example.hhpoker` (sin tocar) |
| versionCode / versionName | 100032 / **2.0.2** |
| Etiqueta | **Chessai** (también en ruso y chino) |
| Firma | v2-only, keystore debug (`mod/debug.keystore`, alias `androiddebugkey`); cert SHA-256 `BD:E5:19:E5:3D:C4:F1:86:E2:99:62:F0:A4:3A:4E:28:A3:87:FF:F0:1A:95:11:04:75:43:A3:A2:11:5C:BF:8F` |
| Informe | `informes-originales/report_pokerx_camino_b_build_0032.md` |

**Qué cambió respecto a la 1.0.0031 (dos cosas, nada más):**

1. **Corrección de la detección de salas.** En `LoginActivity$6.smali`, `lambda$onResponse$1`, tras login correcto y antes de arrancar `MainActivity`, se insertó un bucle que itera `Rooms.roomsList` y llama `setHidden(false)` sobre la sala PPP (id 2, clase `PPPMain`). Sin esto, la lista principal quedaba vacía siempre (ver `docs/09-errores-y-correcciones.md` #3). Verificado en el DEX final (decodificado del APK firmado: `setHidden(Z)` en la línea 328). Parche guardado en `mod/patches/lambda_onResponse1_v2013.smali.txt`.
2. **Cambio de imagen (solo estética).** Nombre visible `PokerX` → **Chessai** (`app_name` en valores por defecto, ruso y chino). Versión visible 2.0.2 (el rótulo "PokerX Version" → **"Chessai Version"** y su valor literal en `SettingsFragment` pasó de "1.0.0030" a "2.0.2"). Icono: la flamita vivía en un solo drawable, `res/drawable/icon_fire.png` (56×56), usado como icono lanzador **y** como botón flotante del overlay — sustituido por el **dragón azul en forma de alfil** (192×192 PNG), así que cambia en todas partes. Solo se sustituyó el archivo de imagen; ninguna referencia ni lógica cambió.

**Verificaciones (APK final):** `apksigner verify` v2 true, v1/v3/v3.1/v4 false, 1 firmante; `aapt2 dump badging` paquete/version/etiqueta correctos; DEX (16): URL de login nueva 1×, huella `A45DAE5F…F3FB39` 1×, `PinnedTrustManager` 2×, `45.32.207.189:19001:` 1×, `admin.adv.sp.aishells.com` **0×**, `10.0.2.2` **0×**, `setHidden` 1×. Original intacto (MD5 verificado tras el firmado).

**Detalles menores dejados como estaban:** el toast "Activating PokerX in LSPosed…" y el `BuildConfig.VERSION_NAME` "1.0.0030" (ningún código lo lee). El icono/enlace de la sala quedan los de fábrica; no se fija `credentialServer` por sala (no afecta a que aparezca ni al feed/CC).

**Pendiente:** prueba en vivo (Prueba 2): desinstalar la 1.0.0031, instalar esta 2.0.2, reactivar el módulo en LSPosed + reiniciar, login con jugador1, verificar que aparece la sala PPP.

### 1.0.0031 — Camino B, primer build modificado (2026-12-01 ~12:00 CST)

| Dato | Valor |
|---|---|
| Archivo | `PokerX_v1.0.0031_mod.apk` |
| Tamaño | 73.254.403 bytes |
| MD5 | `2f45434d8b9f011b8467b7e8363bc9ab` |
| Paquete | `com.example.hhpoker` |
| versionCode / versionName | 100031 / 1.0.0031 |
| Firma | v2-only, mismo keystore debug (cert SHA-256 `BD:E5:…:8F`) |
| Informe | `informes-originales/report_pokerx_camino_b_build.md` |

**Qué cambió respecto a la original:**

- `DaemonServerUrl`: EUROPE re-apuntado a `https://45.32.207.189:8765/main/account/daemon-ping` (inerte con daemon=0); `getLoginUrl()` reescrito: devuelve `https://45.32.207.189:8765/panel/api/login`.
- `LoginActivity.doLogin`: daemon forzado a 0 en ambas ramas (nunca 2).
- `lambda$doLogin$2` reescrito: cliente `getPinnedOkHttpClient()`, JSON `{"usuario", "password"}` (+ `"table"` si `panel_table` > 0). Ya no se mandan `serial` ni `apkRoot`.
- `lambda$onResponse$1` reescrito: exige HTTP 200 + `token`; guarda `panel_token`, `panel_letra`/`panel_modelo`/`panel_table`, `login`/`password`/`serial`; `daemon=0`, `selected_room=2`; escribe `config = "45.32.207.189:19001:<usuario>:cc"` + `use_cc=true`, `cc_transfer_method="0"`, `actions_enabled=true`. **Sin chequeo de `credentials`, sin desocultar salas (ese fue el bug corregido en la 2.0.2).**
- `net/PinnedTrustManager` (nuevo) + `HttpClient.getPinnedOkHttpClient()` (nuevo): fija la huella SHA-256 del certificado del servidor (`A4:5D:AE:5F:61:33:6E:05:D8:81:31:66:24:42:25:16:05:35:4E:3B:F8:9F:67:EF:CA:BD:56:39:B4:F3:FB:39`).
- `CSGameActionHandler`: llamada a `TgNotifer.sendMessage` eliminada; clases `TgNotifer.smali` y `TgNotifer$1.smali` borradas.
- `apktool.yml`: versionCode 100030 → 100031, versionName 1.0.0030 → 1.0.0031.

**No tocado:** nombre de paquete, Payment/gas (dormido), DLLs .NET, proxy MITM 4000, `WSPppServer` 16633, `PPPGameConnector` 18999, canal 17770, `DelayedActions`, canal CC en sí. URL vieja del operador: **0 ocurrencias** en los DEX.

**Incidente resuelto:** el primer `apktool b` falló porque el árbol se había decodificado con apktool 2.7.0 (colores Material); se re-decodificó con 2.9.3 y se re-aplicaron los parches (ver `docs/09-errores-y-correcciones.md` #2).

---

## Cómo reconstruir (desde el laboratorio)

Herramientas: Android SDK en `~/workspace/apk_lab/tools/android-sdk/` (build-tools 35.0.0), Temurin JDK 17 en `tools/jdk17/`, apktool **2.9.3**. Hay que exportar `JAVA_HOME` y el PATH del JDK antes de usar `apktool`/`apksigner`. **No usar `/tmp`** (tmpfs de 512 MB): todo bajo `~/workspace/` con `-Djava.io.tmpdir=<dir-en-workspace>` y **rutas absolutas** (el `~` no se expande en comandos de apktool/java).

```bash
cd ~/workspace/apk_lab/mod
export JAVA_HOME=/home/hatch/workspace/apk_lab/tools/jdk17
export PATH="$JAVA_HOME/bin:/home/hatch/workspace/apk_lab/tools/android-sdk/build-tools/35.0.0:$PATH"

# 1. Reconstruir desde el árbol decodificado (con los parches ya aplicados)
java -Djava.io.tmpdir=/home/hatch/workspace/apk_lab/mod/build-tmp -Xmx2048m \
  -jar /home/hatch/workspace/apk_lab/tools/apktool/apktool.jar b --use-aapt2 \
  -o PokerX_v1.0.0032_mod-unsigned.apk decoded

# 2. Alinear y firmar v2-only con el keystore debug
zipalign -f 4 PokerX_v1.0.0032_mod-unsigned.apk PokerX_v1.0.0032_mod-aligned.apk
apksigner sign --ks debug.keystore --ks-pass pass:android --key-pass pass:android \
  --ks-key-alias androiddebugkey \
  --v1-signing-enabled false --v2-signing-enabled true --v3-signing-enabled false \
  --out PokerX_v1.0.0032_mod.apk PokerX_v1.0.0032_mod-aligned.apk
zipalign -c 4 PokerX_v1.0.0032_mod.apk

# 3. Verificar
apksigner verify --verbose PokerX_v1.0.0032_mod.apk   # v2 true, v1/v3 false
aapt2 dump badging PokerX_v1.0.0032_mod.apk | grep -E "package:|application-label"
md5sum PokerX_v1.0.0032_mod.apk
md5sum ../apk_raw/PokerX_v1.0.0030.apk   # debe seguir b66864a96956b178206577de04e9972a
```

**Para re-aplicar los parches desde cero:** fuentes en `~/workspace/apk_lab/mod/patches/` (`lambda_doLogin2.smali.txt`, `lambda_onResponse1.smali.txt`, `lambda_onResponse1_v2013.smali.txt`, `PinnedTrustManager.smali`). El árbol de trabajo se decodifica de una copia del original con apktool 2.9.3 (nunca 2.7.0).

**Para instalar en el emulador:** desinstalar la versión anterior antes (la firma es distinta: debug nueva vs. original), instalar la nueva, reactivar el módulo en LSPosed Manager y reiniciar el emulador, dar el permiso de overlay (Ajustes → Apps → Chessai → mostrar sobre otras apps), y entrar con el usuario del panel.
