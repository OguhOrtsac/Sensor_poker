# Android SDK — instalado en esta VM para el camino B

- **Fecha de instalación:** 2026-12-01.
- **Autorizado por:** Hugo (2026-12-01, "instalando en tu máquina el SDK").
- **Propósito:** poder compilar (`apktool b`) la APK modificada del camino B. Antes de esta instalación el bloqueo era: `apktool b` fallaba en el empaquetado de recursos (aapt v1 `res/navigation`; aapt2 2.19-debian con nombres `$mtrl_*` inválidos), y faltaban `zipalign` y `apksigner`.

## Qué se instaló y dónde

| Componente | Versión | Ruta |
|---|---|---|
| Android SDK (raíz) | — | `~/workspace/apk_lab/tools/android-sdk/` (294 MB) |
| cmdline-tools (Google, `commandlinetools-linux-11076708_latest.zip`) | latest | `~/workspace/apk_lab/tools/android-sdk/cmdline-tools/latest/` |
| build-tools | **35.0.0** (`Pkg.Revision=35.0.0`, `source.properties`) | `~/workspace/apk_lab/tools/android-sdk/build-tools/35.0.0/` |
| aapt2 | 2.19-11948202 (`aapt2 version`) | `.../build-tools/35.0.0/aapt2` |
| zipalign | Zip alignment utility (build-tools 35.0.0) | `.../build-tools/35.0.0/zipalign` |
| apksigner | 0.9 (`apksigner --version`) | `.../build-tools/35.0.0/apksigner` (necesita `java` en el PATH) |
| OpenJDK Temurin | **17.0.21.1+2** | `~/workspace/apk_lab/tools/jdk17/` (319 MB) |
| apktool | **2.9.3** (smali/baksmali 3.0.3) | `~/workspace/apk_lab/tools/apktool/apktool.jar` + wrapper `apktool` (23 MB) |

## Variables de entorno

```bash
export JAVA_HOME=~/workspace/apk_lab/tools/jdk17
export ANDROID_HOME=~/workspace/apk_lab/tools/android-sdk
export ANDROID_SDK_ROOT=~/workspace/apk_lab/tools/android-sdk
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/build-tools/35.0.0:$PATH"
```

Ojo: `java` NO está en el PATH del sistema (la VM se reinició y perdió el JDK/apt anterior). Siempre hay que exportar `JAVA_HOME` y el PATH del JDK antes de usar `apktool`, `apksigner` o `sdkmanager`.

## Cómo se instaló

1. **JDK sin apt:** el `apt-get update` del arranque de la VM tenía el lock tomado, así que el JDK se descargó como tarball oficial de Adoptium (`api.adoptium.net`, Temurin 17) y se extrajo en `tools/jdk17/`. `apt` no se usó para nada en esta instalación.
2. **cmdline-tools:** descarga oficial de Google (`dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip`), extraída en `cmdline-tools/latest/`.
3. **build-tools 35.0.0:** `sdkmanager` NO funcionó — falla con `java.util.NoSuchElementException` en `HttpURLConnection.doTunneling` por el proxy de salida de la VM. Solución: descarga directa del zip oficial `build-tools_r35_linux.zip` desde `dl.google.com` (nombre exacto sacado de `repository2-1.xml`; el nombre `build-tools_r35-linux.zip` con guion da 404). Extraído en `build-tools/35.0.0/` (el zip trae `android-15/`, no `android-14/`).
4. **apktool 2.9.3:** jar oficial de Bitbucket (`iBotPeaches/apktool/downloads/apktool_2.9.3.jar`) + wrapper de su repo. apktool 2.9.3 usa su propio aapt2 empaquetado; el aapt2 del SDK (35.0.0) se verificó por separado con `aapt2 dump badging` sobre la APK reconstruida.

## Prueba de control (2026-12-01): `apktool b` del APK original, SIN modificar

- Copia fresca del APK original en un directorio temporal de prueba (`tools/sdk-test/`, **no** en `mod/`), MD5 verificado `b66864a96956b178206577de04e9972a` antes y después.
- `apktool d` → decodificado limpio, 819 MB, exit 0, sin avisos.
- `apktool b -f -o rebuilt.apk decoded` → **exit 0, `I: Built apk into: rebuilt.apk`**, 73.227.379 bytes, 1.027 archivos, los 16 DEX presentes.
- Verificación del reconstruido: `aapt2 dump badging` lee `package: name='com.example.hhpoker' versionCode='100030' versionName='1.0.0030'`, igual que el original. **Nada se firmó** en este pase.
- **Resultado: el bloqueo del entorno queda RESUELTO.** El `apktool b` que antes fallaba con aapt2 2.19-debian ahora compila con apktool 2.9.3 + build-tools 35.0.0.
- El directorio de prueba se borró después de verificar (decodificado + reconstruido, ~900 MB). Solo queda esta documentación.

## Detalles y trampas encontradas

- **`/tmp` es un tmpfs de 512 MB y se llena:** el primer intento de `apktool d` en `/tmp` falló con "No space left on device" y archivos saltados. Todo el trabajo de apktool debe hacerse bajo `~/workspace/` (disco de 150 GB) y con `-Djava.io.tmpdir=<dir-en-workspace>` para que Java no use `/tmp`.
- **Memoria:** la VM tiene ~6 GB; `apktool d/b` se corrió con `-Xmx1024m` y funcionó. No subir el heap sin necesidad.
- **sdkmanager roto por el proxy:** si en el futuro hace falta instalar más paquetes del SDK (p. ej. `platform-tools` con `adb`, o una `platform` android-34), la vía es la descarga directa del zip desde `dl.google.com` usando `repository2-1.xml` para el nombre exacto, no `sdkmanager`.
- **El `aapt2 version` del SDK 35.0.0 reporta `2.19-11948202`:** es la versión propia de aapt2, no la de build-tools; no confundir con el aapt2 2.19-debian que fallaba.

## Qué falta (no instalado en este pase)

- `platform-tools` (adb/fastboot) y `platforms/android-34`: no hacen falta para compilar; se instalan por descarga directa cuando se necesiten (adb solo haría falta para probar en un emulador/dispositivo, y el emulador está en la computadora de Hugo, no en esta VM).
- `sdkmanager` sigue sin funcionar por el proxy; no es un bloqueo, ver arriba.
- Gradle: no instalado; no hace falta para el camino B (apktool + zipalign + apksigner bastan).
- El APK original sigue intacto: MD5 `b66864a96956b178206577de04e9972a`, verificado antes y después de toda la instalación y de la prueba de control.
