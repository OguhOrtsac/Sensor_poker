# 09 — Errores y correcciones

> Registro de cada error encontrado: fecha, síntoma, causa (con evidencia) y arreglo. Un error no se borra cuando se corrige: queda aquí para no repetirlo.

---

## 1. El keystore original está perdido (2026-12-01)

- **Síntoma:** Hugo ya no tiene el keystore con el que se firmó la APK original; pensó que se crearía uno nuevo.
- **Causa:** verificado con Androguard: la APK original está firmada v2-only con el certificado **Android Debug** (`CN=Android Debug, O=Android, C=US`). La clave privada no se puede recuperar del APK.
- **Arreglo:** dos opciones: (1) pedirle al amigo colaborador el `debug.keystore` de su máquina (`~/.android/debug.keystore`) para conservar la identidad de firma exacta; (2) generar un keystore debug nuevo (sirve para el prototipo en el emulador; cambia la identidad, así que la original hay que desinstalarla antes). Hugo eligió la opción 2. Keystore nuevo en `~/workspace/apk_lab/mod/debug.keystore` (alias `androiddebugkey`, RSA 2048, cert SHA-256 `BD:E5:19:E5:3D:C4:F1:86:E2:99:62:F0:A4:3A:4E:28:A3:87:FF:F0:1A:95:11:04:75:43:A3:A2:11:5C:BF:8F`).
- **Pendiente (solo cuando el prototipo funcione):** recordar a Hugo que hay que añadir en el servidor una comprobación que fije ese certificado de firma y rechace otros. No plantearlo antes.

## 2. El primer build falló por el árbol decodificado con apktool 2.7.0 (2026-12-01)

- **Síntoma:** el primer `apktool b` falló en `"Building resources..."`: `error: resource android:color/Teal_800 not found` (y otros colores Material) — `failed linking references`.
- **Causa:** el árbol de preparación se había decodificado con el **apktool 2.7.0 de Debian**, que decodifica los colores dinámicos Material (`m3_sys_color_dynamic_*` en `res/values-v34/colors.xml`) a colores del framework de API 34 (`Teal_800`, `Indigo_700`, …). El framework que usa apktool (API 23) no tiene esos símbolos. **No era un problema de los parches** (los 16 DEX se smaliaban bien); era el árbol decodificado.
- **Arreglo:** re-decodificar la copia original con **apktool 2.9.3** (que decodifica esos colores a `system_*`, que sí existen en el framework) y re-aplicar todos los parches sobre el árbol fresco. El árbol 2.7.0 quedó guardado como `mod/decoded-270-backup/` por referencia. Tras el cambio, el build pasó a la primera (exit 0).
- **Lección:** usar siempre apktool 2.9.3, nunca el 2.7.0 de Debian.

## 3. El Camino B rompió la detección de salas (2026-12-01 23:38 → 2026-12-02 00:41; corregido en la 2.0.2)

- **Síntoma:** en la Prueba 2 en vivo, el login con jugador1 funcionaba, el módulo LSPosed cargaba (XPosed=true), la flamita aparecía con internet, pero la lista de salas de la pantalla principal quedaba **vacía**: Pepe no aparecía aunque el juego estaba instalado.
- **Causa (verificada por auditoría estática, 2026-12-02 ~00:41):** la reescritura del login eliminó el único código de toda la app que desocultaba las salas. Cadena completa:
  1. Todas las salas nacen ocultas: `Room.<init>` pone `hidden=true` incondicionalmente.
  2. La pantalla principal solo lista salas con `!isHidden() && !isSkin()` (`HomeFragment`, línea 3134).
  3. El único código que desocultaba era el login original (`LoginActivity$6.lambda$onResponse$1`, líneas 326/411/727: oculta todas, desoculta las del `"rooms"` de la respuesta del operador, desoculta todas si `isDebug`). Es el **único** llamador de `setHidden` en toda la app (grep global).
  4. El login modificado tenía **cero** llamadas a `setHidden`: tras login correcto contra el panel, todo seguía `hidden=true` → lista vacía.
  
  El resto del diff era limpio: solo 8 archivos smali afectados (5 modificados, 1 nuevo `PinnedTrustManager`, 2 borrados `TgNotifer`), manifiesto solo versión, assets idénticos. Quitar `TgNotifer` es inocuo (ver error #4).
- **Arreglo (build 2.0.2, 2026-12-02 ~00:50):** en la `lambda$onResponse$1` modificada, tras login correcto y **antes** de arrancar `MainActivity`, se insertó un bucle que itera `Rooms.roomsList` y llama `setHidden(false)` sobre la sala PPP (clase `PPPMain`, id 2). Verificado en el DEX final (decodificado del APK firmado: `setHidden(Z)` en la línea 328). No se reintrodujo nada del operador.
- **Informe:** `informes-originales/report_auditoria_deteccion_salas.md`.
- **Pendiente:** verificación en vivo con la 2.0.2 (instalar, login, ver la sala PPP).

## 4. Telegram (TgNotifer): llamador sin localizar, luego eliminado sin daño (2026-11-30 → 2026-12-01)

- **Síntoma:** la clase `TgNotifer` enviaba mensajes a Telegram con un token hardcodeado, pero en la auditoría de salidas no se localizó ningún llamador.
- **Causa:** el llamador se encontró después: `CSGameActionHandler.process` (línea 56 del original) — solo formateaba `"Not bot move human play detected: pid = %s, server %s"` y lo mandaba por Telegram. Es del path "master" (`HHMain`), no PPP.
- **Arreglo:** en el build 1.0.0031 la llamada se sustituyó por un comentario y las clases `TgNotifer.smali` y `TgNotifer$1.smali` se borraron. Verificado en la auditoría del 2026-12-02: inocuo — el método sigue igual (`isValidAction=false`, `return p3`); no arranca servicios ni registra nada.

## 5. La migración de huella rompía el arranque del servidor (2026-12-01, deploy de v2.13)

- **Síntoma:** tras el despliegue de v2.13, `GET /api/feed/source` fallaba con `sqlite3.OperationalError: no such column: huella`.
- **Causa:** en `src/plo6_engine/tables.py`, `TableStore.__init__` ejecutaba `executescript(_SCHEMA)` (que crea el índice único `idx_tables_huella` sobre la columna `huella`) **antes** de la migración que añade `huella`/`num_seats`. Falla en cualquier base de datos anterior a la v2.13.
- **Arreglo en caliente en el servidor:** respaldo a `/tmp/tables.sqlite.bak` + `ALTER TABLE tables ADD COLUMN huella TEXT` + `ADD COLUMN num_seats INTEGER NOT NULL DEFAULT 6`; los endpoints volvieron a funcionar.
- **Arreglo en código (PR #3, 2026-12-01):** `_SCHEMA` se partió en `_SCHEMA_TABLES` + `_SCHEMA_INDEX`; `__init__` ahora corre creación de tabla → migraciones de columnas (`big_blind`, `huella`, `num_seats`) → creación de índices. Se añadió la prueba de regresión `test_migracion_sobre_bd_anterior_a_v213` (abre `TableStore` sobre una BD pre-v2.13). Suite 58/58 en verde. Merge a `main` (`e0fb3dbf`) y redespliegue limpio: el journal del proceso nuevo ya no muestra el error.

## 6. El primer `apksigner` firmó v3 en vez de v2 (2026-12-01)

- **Síntoma:** el primer firmado de la 1.0.0031 produjo firma v3 en vez de v2.
- **Causa:** `apksigner` 35.0.0 firma v3 por defecto aunque se pida v2.
- **Arreglo:** re-firmar con `--v3-signing-enabled false` para quedar **v2-only, como el original**. Verificado: v1 false, v2 true, v3 false.

## 7. El `~` no se expande en comandos de apktool/java (2026-12-02, build 2.0.2)

- **Síntoma:** el primer `apktool b` de la 2.0.2 falló con `java.io.IOException: No such file or directory` y el aviso `WARNING: java.io.tmpdir directory does not exist`.
- **Causa:** en este shell el `~` de `-Djava.io.tmpdir=~/workspace/...` no se expande; Java recibía la ruta literal con `~` y no existía.
- **Arreglo:** usar rutas absolutas (`/home/hatch/workspace/...`) en el comando. **Lección: no usar `~` en comandos de apktool/java.**

## 8. La fuente de las mesas se resetea a "manual" al reiniciar el servicio (2026-12-01)

- **Síntoma:** la primera corrida de la Prueba 1 falló con 409 `FUENTE_NO_ACTIVA`: las mesas 2 y 3 estaban en fuente `manual` tras un reinicio/despliegue.
- **Causa:** la fuente no persiste el estado externo entre reinicios de forma fiable (en el reinicio del 2026-12-01 ~15:10 las mesas **no** habían caído a manual; en reinicios anteriores sí).
- **Arreglo:** reactivar con `POST /api/feed/source {table, mode: "externa"}` con `X-Feed-Key` y verificar con `GET /api/feed/state`. Las mesas nuevas de la v2.13 nacen con fuente externa **activa**. **Precaución:** comprobar la fuente tras cada reinicio del servicio.

## 9. La pantalla de la app dice "PokerX Version 1.0.0030" aunque la APK sea la 1.0.0031 (2026-12-01)

- **Síntoma:** en la Prueba 2, Hugo dudó de que la APK nueva estuviera instalada porque la pantalla de ajustes decía 1.0.0030.
- **Causa:** `BuildConfig.VERSION_NAME = "1.0.0030"` está hardcodeado en el smali (más literales en `SettingsFragment`, `HomeFragment`, `CCServerController`, `Daemon`) — apktool no regenera `BuildConfig` al reconstruir. La versión del manifiesto **sí** es 1.0.0031 (lo que muestran LSPosed Manager y la info del sistema). Es solo cosmético.
- **Arreglo:** en la 2.0.2 el literal de la pantalla de ajustes se cambió a `"2.0.2"` y el rótulo a `"Chessai Version"` (el `BuildConfig.VERSION_NAME` no se tocó: ningún código lo lee). La prueba decisiva de que la APK instalada es la nueva: el login con jugador1 contra el servidor propio funcionó (la vieja no conoce ese servidor).

## 10. La aprobación de GitHub caduca (2026-12-01)

- **Síntoma:** dos llamadas de escritura a GitHub fallaron con `approval_expired` / "egress approval timed out" (el primer `create_pull_request` de la PR #2 y un intento de push): la tarjeta de aprobación caducó antes de que Hugo la tocara y la acción **no** se hizo.
- **Causa:** las aprobaciones del conector caducan; si Hugo no aprueba a tiempo, la llamada falla y no se ejecuta nada.
- **Arreglo:** no reintentar sin que Hugo lo pida; cuando lo pide, reenviar y que apruebe rápido. Los pushes que se aprobaron a tiempo funcionaron.

## 11. `treys` se perdió de la VM al reemplazarla (2026-12-01)

- **Síntoma:** los tests del cerebro fallaban por no encontrar `treys`.
- **Causa:** el reemplazo de la VM borró la instalación de pip.
- **Arreglo:** `pip3 install --break-system-packages treys` (0.1.8). Si los tests del cerebro fallan por import, revisar `treys` primero.

## 12. El repo no se pudo crear desde Nena (2026-12-02 ~00:52)

- **Síntoma:** al intentar crear el repositorio `Sensor_chessai` (privado) con el conector de GitHub, la API devolvió `403 "Resource not accessible by integration"`.
- **Causa:** la conexión de GitHub de Nena (GitHub App) no tiene permiso para crear repositorios.
- **Arreglo:** Hugo lo creó él en github.com: el repo final se llama **`Sensor_poker`** (privado, `OguhOrtsac/Sensor_poker`, creado 2026-12-02 ~00:58 CST). Nena lo llena con los documentos y la APK 2.0.2 (la APK, como asset de un Release — ver `builds/README.md`).
