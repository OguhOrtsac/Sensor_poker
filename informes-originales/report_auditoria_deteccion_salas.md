# Auditoría estática — ¿rompió el Camino B la detección de salas?

**Fecha:** 2026-12-02 ~00:35 CST
**Original:** `~/workspace/apk_lab/apk_raw/PokerX_v1.0.0030.apk` (MD5 `b66864a96956b178206577de04e9972a`, intacto, verificado)
**Modificada:** `~/workspace/apk_lab/mod/PokerX_v1.0.0031_mod.apk` (MD5 `2f45434d8b9f011b8467b7e8363bc9ab`)
**Método:** decodificación del original con apktool 2.9.3 en `~/workspace/apk_lab/audit_room_detection/decoded_orig/` y diff completo contra el árbol del build `~/workspace/apk_lab/mod/decoded/` (también 2.9.3). Comparación de manifiestos con aapt2, de archivos/hashes de ambas APK, y lectura directa del smali. Solo lectura; no se modificó ningún APK.

## 1. Veredicto: SÍ — hay un cambio nuestro que rompe la detección de salas

La lista de salas de la pantalla principal queda **vacía siempre** con la APK modificada, porque la reescritura del login eliminó el único código de toda la app que desoculta las salas. No es el internet, ni el juego, ni el módulo: aunque todo lo demás estuviera perfecto, la lista estaría vacía.

Cadena completa, verificada en el smali:

1. **Todas las salas nacen ocultas.** `Room.<init>` (`mod/decoded/smali/com/example/hhpokerx/Room.smali`, línea 48) hace `const/4 p1, 0x1` + `iput-boolean p1, Room;->hidden:Z` — es incondicional, no depende de ningún parámetro. Cada `Room` de `Rooms.roomsList` se crea con `hidden=true`. La sala PPP (clase `PPPMain`, id 2, `Rooms.smali` líneas ~126-178) nace oculta, con `isSkin=false` (los tres booleanos se ponen a `0x0` en `Rooms.smali` líneas 64-68).
2. **La pantalla principal solo lista salas no ocultas.** `HomeFragment` (`mod/decoded/smali/com/example/hhpokerx/ui/home/HomeFragment.smali`, línea ~3134) recorre `Rooms.roomsList` desde el índice 1 y solo añade la sala si `!isHidden() && !isSkin()`.
3. **El único código que desoculta salas era el login original.** En el original, `LoginActivity$6.lambda$onResponse$1` (`audit_room_detection/decoded_orig/smali/com/example/hhpokerx/ui/login/LoginActivity$6.smali`) es el **único** llamador de `setHidden` en toda la app:
   - línea 326: `setHidden(true)` — oculta TODAS las salas (primer bucle);
   - línea 411: `setHidden(false)` — desoculta las salas presentes en el objeto `"rooms"` de la respuesta del operador (se busca por `Room.getName()` → `getJSONObject(nombre)`; por cada una además se fijan `apkIcon`, `apkLink` vía `RoomApkLinkResolver` y `credentialServer`);
   - línea 727: `setHidden(false)` — desoculta todas si `isDebug`.
4. **El login modificado no toca las salas.** `grep` global en el árbol modificado: **cero** llamadas a `setHidden`, y la nueva `lambda$onResponse$1` no referencia `Rooms`/`Room` en absoluto. Tras un login correcto contra el panel, todas las salas siguen `hidden=true` → la lista principal se construye vacía → Pepe no puede aparecer.

Esto explica exactamente el síntoma en vivo: login OK, módulo LSPosed cargado (XPosed=true), flamita OK con internet, y lista de salas vacía. Y aclara un punto que se discutió anoche: el gris `#545454` de `RoomAppsAdapter` (líneas ~300-311) solo se aplica a salas que **ya están** en la lista cuando el juego no está instalado (`AppUtils.isAppInstalled` con el `packageId`, PPP = `com.lein.pppoker.android`); no tiene que ver con que la sala no aparezca.

## 2. Inventario completo de diferencias original → modificada

| Área | Resultado |
|---|---|
| Manifiesto (aapt2 dump xmltree, diff normalizado sin números de línea) | **Solo** `versionCode 100030→100031` y `versionName "1.0.0030"→"1.0.0031"`. Permisos (incl. `QUERY_ALL_PACKAGES`, `SYSTEM_ALERT_WINDOW`), actividades, servicios, receivers, providers y meta-data `xposedmodule=true` idénticos. |
| DEX (16 archivos) | Los 16 cambian de hash (rebuild), pero el diff smali completo (49.326 archivos en el original, 49.325 en la modificada) muestra **solo 8 archivos afectados**: 5 modificados (`daemon/DaemonServerUrl.smali`, `net/HttpClient.smali`, `ui/login/LoginActivity.smali`, `ui/login/LoginActivity$6.smali`, `xp/master/handlers/CSGameActionHandler.smali`), 1 nuevo (`net/PinnedTrustManager.smali`) y 2 borrados (`net/TgNotifer.smali`, `net/TgNotifer$1.smali`). Neto: −1 archivo. Todo lo demás, byte a byte igual. |
| Assets | **Idénticos byte a byte** (incl. `assets/xposed_init` = `com.example.hhpokerx.xp.mod`, `MainIndex.js`, `InternalIndex.js`, `XposedFridaBridge.js`, `ws-hook.js`, `lsposed.zip`, `magisk.apk`). |
| lib / kotlin / unknown / original | Idénticos. |
| Recursos (res/) | **Cero archivos XML distintos** (ningún layout ni valor cambió; `room_item.xml` incluido). 110 archivos `.9.png` difieren solo en mi decodificación del original: apktool 2.9.3 no pudo decodificarlos (`"Could not decode file, replacing by FALSE value"`, salieron de 0 bytes) — artefacto de mi decodificación, no del build. A nivel APK, 225/230 hashes PNG idénticos; solo 5 PNG difieren, todos drawables genéricos de AppCompat re-codificados por aapt2 (`abc_list_focused_holo` en hdpi/mdpi/xhdpi/xxhdpi y `abc_menu_hardkey_panel_mtrl_mult` en xxhdpi), sin relación con salas. Los directorios `res/values-*/drawables.xml` presentes solo en mi decodificación del original son archivos generados que aapt2 no re-emite igual al reconstruir. |
| META-INF | Solo la firma (v2-only, keystore debug, cert SHA-256 `BD:E5:…:8F`) y que apktool elimina los `.version` de librerías al reconstruir. |
| apktool.yml | Solo `apkFileName` (nombre de la copia de trabajo), `versionCode` y `versionName`. |

## 3. Mecanismo por mecanismo: qué está intacto y qué no

- **Lista de salas (HomeFragment / RoomAppsAdapter / isAppInstalled):** el código está intacto (ninguno de esos archivos está en el diff), **pero su entrada está rota**: `Rooms.roomsList` ya nunca se desoculta. Es el fallo. El `packageId` de PPP (`com.lein.pppoker.android`, verificado en los strings deobfuscados) y el gris `#545454` solo controlan color/botón start de una sala que ya está listada.
- **Módulo Xposed:** intacto. Assets idénticos, `xposed_init` = `com.example.hhpokerx.xp.mod`, manifiesto `xposedmodule=true` idéntico. Coherente con el vivo: XPosed=true tras reiniciar.
- **MyService y daemon:** `MyService.smali` sin tocar. `daemon=0` → `DaemonServerUrl.getUrlById(0)` devuelve `NONE` (`DaemonServerUrl.smali` líneas 159-196, sin tocar) y `Daemon.runDaemonRequest()` retorna si `url == NONE` (`Daemon.smali` líneas ~1515-1520). El daemon es inerte; no tiene nada que ver con las salas. La URL EUROPE re-apuntada no se usa nunca con daemon=0.
- **Overlay / flamita:** intacto. `LoginActivity` sigue revisando `Settings.canDrawOverlays()` (línea 871, fuera de los hunks modificados), `Overlay.smali` sin tocar, y el login nuevo escribe `actions_enabled=true`. Coherente con el vivo: la flamita apareció cuando hubo internet.
- **Flujo tras el login:** se arranca `MainActivity` igual (`LoginActivity$6.smali` mod, líneas ~335-345) y el toast de error es el mismo. Lo único que se perdió en el flujo es el procesado de `"rooms"`/`"credentials"` del operador (ver §4).
- **Canal CC:** intacto como mecanismo. El login nuevo escribe `config = "45.32.207.189:19001:<usuario>:cc"` + `use_cc=true` + `cc_transfer_method="0"` (`LoginActivity$6.smali` mod, líneas ~194-250); `MyService` lee la pref `config` (líneas 761 y 2760, sin tocar) y `CCServerController` no se tocó. En vivo el handshake CC funciona.

## 4. Los dos puntos de mayor riesgo, revisados instrucción por instrucción

### 4a. Eliminación de TgNotifer — INOCUA

- Única llamada en el original: `CSGameActionHandler.process(...)` (línea 56 del original), sustituida por un comentario en la modificada. Ese método solo formateaba el mensaje `"Not bot move human play detected: pid = %s, server %s"` y lo mandaba por Telegram con `TgNotifer.sendMessage`. Al quitar la llamada, el método sigue igual: pone `isValidAction=false` y devuelve `p3`. No arranca servicios, no registra nada, no toca salas.
- Además es del path "master" (`HHMain`), no del path PPP.
- Verificado en DEX: `TgNotifer` aparece 3 veces en `classes.dex` del original y **0 veces** en los 16 DEX de la modificada; las clases `TgNotifer.smali` y `TgNotifer$1.smali` no existen en el árbol modificado.

### 4b. Lambdas de login — aquí vive el daño (solo en `onResponse`)

**`lambda$doLogin$2` (petición):** solo cambió lo documentado — JSON `{partner_name, partner_password, serial, apkRoot}` (+ `is_test`/`test_prefix`) → `{"usuario", "password"}` (+ `"table"` si `panel_table > 0`), y cliente `getSafeOkHttpClient()` → `getPinnedOkHttpClient()`. La cola del método (construir el `Request`, `enqueue` con el callback `LoginActivity$6`) es idéntica salvo renumerado mecánico de etiquetas try/catch. Nada de lo eliminado (`serial`, `apkRoot`, `is_test`) alimenta la detección de salas.

**`lambda$onResponse$1` (respuesta):** reescrita entera, como documenta el informe del build. Lo que se perdió respecto al original:
- el bucle que oculta todas las salas y desoculta las del `"rooms"` de la respuesta (líneas 326/411/727 del original) — **esto es lo que rompe la lista**;
- el parseo de `"credentials"` y su validación con `Utils.parseAndValidateSettings` (sustituido por la config CC escrita directamente);
- `update_version`/`update_url`, y el `apkIcon`/`apkLink`/`credentialServer` por sala (estos últimos solo afectan al icono/link/descarga de cada sala, no a su visibilidad).

Todo lo demás del flujo se conserva: HTTP != 200 → excepción + toast; se guardan `login`/`password`/`serial` (auto-login), `panel_token`, `panel_letra`/`panel_modelo`/`panel_table`, `daemon=0`, `selected_room=2` (PPP, id 2, coherente con la sala PPP), y se arranca `MainActivity`.

## 5. La corrección exacta

En la `lambda$onResponse$1` modificada, tras un login correcto y **antes** de arrancar `MainActivity`, desocultar las salas que el panel autoriza. Mínimo viable para el prototipo (una sola sala, PPP):

- Iterar `Rooms.roomsList` y llamar `setHidden(false)` sobre la sala PPP (la de `className == com.example.hhpokerx.xp.PPPMain`, id 2). Alternativa espejo de la rama debug original (línea 727 del original): desocultar todas las salas — más simple, pero reabre salas que el panel no autoriza; para el prototipo, desocultar solo PPP es lo correcto.
- Opción a futuro (más fiel al diseño original): que el panel devuelva una lista de salas en la respuesta del login y desocultar esas por nombre, como hacía el operador.
- Notas: el icono/link de la sala quedarán los de fábrica (los del constructor, ofuscados), no los del operador; tampoco se fija `credentialServer` por sala — no afecta a que la sala aparezca ni al feed/CC, que ya no usan al operador. Tras el parche hay que reconstruir con apktool 2.9.3, re-firmar v2-only con el mismo `debug.keystore`, reinstalar (desinstalar antes, por la firma) y reactivar el módulo en LSPosed + reiniciar, igual que la primera vez.

## 6. Causas externas: qué queda y qué no

Con este bug, **la lista estaría vacía aunque el internet fuera perfecto, Pepe estuviera actualizado y corriendo, y el módulo en scope**. Por eso no apareció la sala aunque Hugo cerró y reabrió la app con el juego instalado. La falta de internet (se le acabaron los datos) y la actualización a medias de Pepe son problemas reales, pero **secundarios**: no explican la lista vacía. Una vez aplicado el parche, sí habrá que verificar en vivo con internet y Pepe corriendo que la sala aparece y que el proxy ve tráfico.

Descartado por esta auditoría: que el build tocara el código de detección (no está en el diff), el módulo Xposed (assets idénticos), el manifiesto (solo versión), los recursos de la lista (ningún XML distinto), el daemon (inerte con NONE) o el overlay (intacto).

## 7. Lo que NO se pudo verificar

- Comportamiento en vivo (no hay emulador en esta VM): la conclusión es estática, aunque la cadena es completa y el único llamador de `setHidden` está identificado por grep global.
- Qué salas listaba la respuesta del operador para la cuenta de Hugo (no se conserva ninguna respuesta real del operador): no afecta a la conclusión, porque con el login nuevo **ninguna** sala se desoculta.
- Si el panel debe devolver salas en el futuro: decisión de diseño pendiente, no necesaria para el parche mínimo (desocultar PPP).
