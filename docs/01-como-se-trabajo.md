# 01 — Cómo se trabajó

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

Este documento explica el método con el que se hizo todo el trabajo del laboratorio, para que cualquiera pueda repetirlo o continuarlo sin adivinar nada. La regla madre, puesta por Hugo el primer día: **trabajo estático y local, sobre copias, con el original intacto, sin tocar servidores externos ni cuentas reales**.

## Cómo funciona

### Reglas del laboratorio (fijas desde 2026-11-29)

1. **Solo análisis estático y local** dentro de `~/workspace/apk_lab/`. No se instala ni se ejecuta el APK, sus DLLs, sus `.so` ni sus scripts. No se toca ningún servidor externo ni cuenta real. La única excepción autorizada después: el trabajo contra el servidor propio de Hugo (Vultr) y su repo del cerebro, y las pruebas en vivo en el emulador de Hugo.
2. **Trabajo sobre copias.** El APK original nunca se modifica. Si una copia se rompe, se descarta y se vuelve a copiar. El original se verifica por MD5 antes y después de cada trabajo.
3. **Alcance del análisis:** arquitectura general del APK + `SmartFox2XIDN.dll` + las DLLs de `assets/` (`Assembly-CSharpGG/IDN/QQ.dll`, `CodeLib.dll` + pdb). Excluidos desde el inicio: `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js`, `InternalIndex.js`.
4. **Solo PP Poker (PPPoker).** Es la plataforma que más se parece al juego de Hugo; GG, IDN y QQ quedan fuera del prototipo.
5. **Juego libre.** El trabajo es laboratorio, diversión y estudio. El gas / puntos / pago **no** se incluye: la APK modificada debe jugar libre sin pedir gas, puntos ni cuenta.
6. **Secretos por vía segura, nunca por chat.** Contraseñas y llaves no se escriben en informes ni en el repo.
7. **Después de entrar al panel con una cuenta de prueba, siempre cerrar sesión**, para liberar la letra asignada.

### Flujo de trabajo (análisis → parche → build → verificación → prueba en vivo)

1. **Análisis:** se decompila con JADX / apktool / Androguard y se lee el código. Cada hallazgo se marca **verificado** (con ruta y línea), **no localizado** o **a confirmar**. Lo no verificado se escribe como tal; no se inventa nada.
2. **Informe:** cada estudio termina en un informe en `output/` con veredicto, evidencia y puntos abiertos. Los informes originales están en `informes-originales/`.
3. **Parche:** los cambios a la APK se hacen sobre el árbol decodificado con apktool (`mod/decoded/`), en smali, y las fuentes de los parches se guardan en `mod/patches/` para poder re-aplicarlos.
4. **Build:** `apktool b` → `zipalign` → `apksigner` (v2-only, mismo keystore debug). Ver `builds/README.md`.
5. **Verificación independiente:** después de cada build, la APK final se verifica por separado (firma, `aapt2 dump badging`, contenido del DEX, MD5 del original intacto). La verificación la hace quien no construyó, o se rehace desde cero.
6. **Prueba en vivo:** en el emulador de Hugo, con su internet y su juego. Cada prueba deja registro de qué pasó, qué funcionó y qué falta.

### Cómo se documenta un error

Cada error va a `docs/09-errores-y-correcciones.md` con: fecha, síntoma, causa (con evidencia), arreglo y qué quedó pendiente. Un error no se borra de la historia cuando se corrige: queda registrado para no repetirlo.

## Dónde está

| Cosa | Ruta (laboratorio local) |
|---|---|
| APK original (intacto) | `~/workspace/apk_lab/apk_raw/PokerX_v1.0.0030.apk` (MD5 `b66864a96956b178206577de04e9972a`) |
| APKs modificadas | `~/workspace/apk_lab/mod/PokerX_v1.0.0031_mod.apk` y `~/workspace/apk_lab/mod/PokerX_v1.0.0032_mod.apk` |
| Árbol decodificado del build | `~/workspace/apk_lab/mod/decoded/` (apktool 2.9.3) |
| Fuentes de los parches | `~/workspace/apk_lab/mod/patches/` |
| Keystore debug | `~/workspace/apk_lab/mod/debug.keystore` (alias `androiddebugkey`; **no va al repo**) |
| Informes | `~/workspace/apk_lab/output/` (copiados en `informes-originales/`) |
| Análisis crudo (decompilados) | `~/workspace/apk_lab/output/analysis/` (no va al repo) |
| Alimentador (feeder) | `~/workspace/apk_lab/feeder/` |
| Mocks y scripts de prueba | `~/workspace/apk_lab/mock/`, `~/workspace/apk_lab/prueba1_flujo_real.py`, `~/workspace/apk_lab/prueba1b_flujo_real_plo6.py` |
| Herramientas Android | `~/workspace/apk_lab/tools/android-sdk/` (ver `informes-originales/README_android_sdk.md`) |
| Cerebro (repo) | https://github.com/OguhOrtsac/Cerebro_Omaha — clon local `~/workspace/brain_repo` |
| Revisión del paquete del cerebro | `~/workspace/brain_package/REVISION_CEREBRO.md` (copia en `informes-originales/`) |

## Herramientas y versiones

| Herramienta | Versión / detalle |
|---|---|
| apktool | **2.9.3** (NO el 2.7.0 de Debian: decodifica mal los colores Material y el build falla) |
| Android SDK | build-tools **35.0.0** (`aapt2`, `zipalign`, `apksigner`), cmdline-tools, en `tools/android-sdk/` |
| JDK | OpenJDK Temurin **17** (`tools/jdk17/`; hay que exportar `JAVA_HOME`, no está en el PATH del sistema) |
| JADX | 1.5.7 (decompilación Java) |
| Androguard | 4.1.4 (análisis de DEX, manifiesto, firma) |
| Ghidra | Solo para código nativo (`.so`); en este APK su valor es limitado (la única librería nativa es `libmemtrack.so`, sin `libil2cpp.so` ni `libunity.so`) |
| Il2CppDumper / ilspycmd | Para las DLLs .NET (desofuscación y tipos) |
| Python | 3.10+; el cerebro solo depende de `treys` + stdlib |
| `treys` | 0.1.8 (`pip3 install --break-system-packages treys`; si los tests del cerebro fallan por import, revisar esto primero) |
| `sdkmanager` | **Roto en esta VM** (falla por el proxy de salida); los paquetes del SDK se bajan como zips oficiales de Google |

### Trampas del entorno (anotadas para no repetirlas)

- **`/tmp` es un tmpfs de 512 MB y se llena:** todo el trabajo de apktool va bajo `~/workspace/` con `-Djava.io.tmpdir=<dir-en-workspace>`.
- **No usar `~` en comandos de apktool/java:** en este shell `~` no se expande dentro de `-Djava.io.tmpdir=~/...`; usar rutas absolutas (`/home/hatch/workspace/...`).
- **La VM pierde el JDK instalado por apt al reiniciarse:** por eso el JDK y el SDK viven dentro del workspace (`tools/`), no en el sistema.
- **`apksigner` 35.0.0 firma v3 por defecto** aunque se pida v2: hay que pasar `--v3-signing-enabled false` para quedar v2-only como el original.
- **GitHub desde esta VM:** `git push` plano no funciona (remoto HTTPS sin credenciales, `gh` sin login). Los cambios se suben con el conector de GitHub (`push-files`, commits de snapshot, límite 16 MiB por push). Los comandos de lectura del conector ignoran el parámetro de rama y leen `main`: para verificar la cabeza de una rama hay que usar `get_commit`.
- **Desde esta VM no se puede verificar la huella TLS del servidor** de forma independiente: el proxy de salida del sandbox re-cifra el TLS. Las lecturas de Hugo son la fuente de verdad.

## Estado

Metodología establecida y seguida en todo el trabajo. El registro de decisiones vive en `docs/12-decisiones.md`.

## Qué falta

Nada de método. Si el laboratorio se mueve a otra máquina, habrá que reinstalar el SDK/JDK siguiendo `informes-originales/README_android_sdk.md` y verificar la prueba de control (`apktool b` de una copia fresca del original).
