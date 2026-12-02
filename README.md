# Sensor_poker — documentación del laboratorio

**Qué es este repo:** el respaldo completo del trabajo de Hugo y Nena (desde el 2026-11-29) para construir **Chessai**: un sistema que lee lo que pasa en las mesas de PP Poker (PPPoker) en un emulador, manda esa información a un cerebro que decide qué jugar, y ejecuta la decisión en el juego. La APK modificada es el **sensor** (lee las mesas y ejecuta órdenes); el **cerebro** vive en un servidor propio y es quien piensa.

**Por qué existe este repo:** si se borra la conversación, cualquiera que lo abra debe poder retomar el trabajo solo con esto. Por eso está todo documentado: cómo se trabajó, cómo está estructurado cada pieza, qué errores se encontraron y cómo se corrigieron, qué falta por verificar en vivo y qué ideas quedan para el futuro.

**Alcance (límite del proyecto):** laboratorio de juego libre, diversión y estudio, sobre el juego que Hugo creó y en el emulador. No es para ganar ventaja contra jugadores reales. Solo PP Poker (PPPoker); GG, IDN y QQ quedan fuera del prototipo.

---

## Mapa del repo (índice)

| Documento | Qué dice |
|---|---|
| `README.md` | Este archivo: qué es, mapa, estado actual y cómo retomar. |
| `docs/01-como-se-trabajo.md` | Metodología y reglas del laboratorio (estático y local, trabajo sobre copias, original intacto), herramientas y flujo de trabajo. |
| `docs/02-arquitectura.md` | Mapa del sistema completo, dónde vive cada cosa, puertos y diagrama en texto. |
| `docs/03-la-apk.md` | Qué es PokerX/Chessai, qué hace y qué NO hace, DLLs, módulo Xposed/LSPosed, la flamita (ahora dragón) y sus tres modos. |
| `docs/04-login-y-servidor.md` | Login contra el servidor propio, HTTPS y huella fijada, panel y letras, servidor Vultr. |
| `docs/05-puente-cc.md` | El puente CC (puerto 19001): cómo llega el consejo del cerebro a la APK como orden de jugada. |
| `docs/06-mesas-dinamicas.md` | ID mesa (roomid solo), letras al sentarse, crecimiento de mesas, asientos físicos 5/6/7. |
| `docs/07-alimentador.md` | El feeder: qué lee, traductor PPP, mocks y cómo probarlo en local. |
| `docs/08-pruebas-en-vivo.md` | Prueba 1 y 1b (pasaron) y Prueba 2 (en curso: qué se verificó y qué falta). |
| `docs/09-errores-y-correcciones.md` | Registro de cada error encontrado: fecha, síntoma, causa y arreglo. |
| `docs/10-pendientes-e-ideas.md` | Pendientes de verificación en vivo e ideas futuras (NO implementadas). |
| `docs/11-glosario.md` | Términos del proyecto. |
| `docs/12-decisiones.md` | Registro de decisiones: qué se decidió, cuándo, quién y por qué. |
| `builds/README.md` | Historial de builds (1.0.0031 y 2.0.2), verificaciones y cómo reconstruir. La APK (73 MB) NO va por push normal: se sube como asset de un Release de GitHub. |
| `CHANGELOG.md` | Bitácora por fecha (2026-11-29 a hoy) con los hitos. |
| `informes-originales/` | Copias íntegras de los informes del laboratorio y de los docs del cerebro citados. Aquí vive el detalle; los docs de arriba son la síntesis. |

**Plantilla uniforme de cada documento:** cada uno sigue, en lo que aplica, el esquema **Qué es / Cómo funciona / Dónde está / Estado / Qué falta**. Si un documento dice "verificado", es que hay evidencia (informe, prueba o lectura de código) citada; si dice "pendiente / no confirmado", solo se cierra con tráfico en vivo y está listado en `docs/10-pendientes-e-ideas.md`.

---

## Estado actual (2026-12-02)

| Pieza | Estado | Detalle |
|---|---|---|
| Análisis estático del APK original | ✅ Verificado | Veredicto: captura/empaqueta estado de mesa y ejecuta órdenes decididas fuera; no hay lógica de estrategia local. Informes en `informes-originales/`. |
| Cerebro (repo Cerebro_Omaha) en el servidor | ✅ En vivo | Vultr `45.32.207.189`, puerto 8765 HTTPS, servicio activo. Head de `main`: `e0fb3dbf`. |
| Puente CC (cerebro como servidor CC, puerto 19001) | ✅ Desplegado y verificado en vivo | Handshake CC en el servidor: OK. Falta verlo actuar con la APK en el emulador. |
| Mesas dinámicas (v2.13) | ✅ Desplegadas | Letras al sentarse, huella = roomid solo, mesas de 5/6/7 asientos, regla de crecimiento. Falta verificación en vivo de `roomid == tid` y de `seatNum` como asientos físicos. |
| Alimentador (feeder) | ✅ Construido, 91/91 pruebas en loopback | Falta conectarlo al tráfico real del emulador (codec de cartas PPP pendiente). |
| APK modificada Chessai 2.0.2 | ✅ Construida y verificada (estático) | Login contra el servidor propio, huella fijada, corrección de salas, nombre Chessai, dragón azul. **Pendiente la prueba en vivo (Prueba 2).** |
| Prueba 1 / 1b (flujo real por HTTPS, sin APK) | ✅ Pasaron completas | PLO5 y PLO6: 6/6 eventos aplicados, consejo en la respuesta (CALL). |
| Prueba 2 (APK en el emulador de Hugo) | 🟡 En curso, bloqueada | Login con jugador1 **sí funciona** en vivo. La sala no aparecía: era un bug nuestro (el login no desocultaba las salas), ya corregido en la 2.0.2. Falta: instalar la 2.0.2 con internet y Pepe actualizado y verificar que aparece la sala PPP y que se juega una mano completa. |
| Documentación (este repo) | ✅ Lista para subir | Repo ya creado por Hugo: **OguhOrtsac/Sensor_poker** (privado, creado 2026-12-02 ~00:58 CST; el nombre propuesto al inicio era `Sensor_chessai`). Falta subir esto + la APK como Release. |

---

## Cómo retomar el trabajo si se perdió la conversación

1. **Lee este README y `docs/02-arquitectura.md`** para el mapa general.
2. **Lee `docs/12-decisiones.md`** para no reabrir decisiones ya tomadas (ruta híbrida, puente CC, huella = roomid, gas fuera, etc.).
3. **Lee `docs/08-pruebas-en-vivo.md`** para saber dónde quedó la Prueba 2 y qué paso sigue.
4. **Lee `docs/10-pendientes-e-ideas.md`** para la lista de lo que solo se cierra con tráfico en vivo.
5. **Para el detalle de cualquier pieza**, abre el informe original en `informes-originales/` (cada doc indica cuál).
6. **Para reconstruir la APK**, sigue `builds/README.md`.
7. **Para el cerebro**, el repo canónico es https://github.com/OguhOrtsac/Cerebro_Omaha (este repo NO lo sustituye; solo documenta el trabajo del laboratorio).

---

## Qué NO hay en este repo (a propósito)

- **La APK original** (`PokerX_v1.0.0030.apk`, 71,6 MB): queda en el laboratorio (`apk_raw/`), intacta (MD5 `b66864a96956b178206577de04e9972a`). No se sube.
- **La APK modificada** (73 MB): por el límite de subida por archivos (16 MiB), se sube como **asset de un Release de GitHub** cuando el repo exista. Ver `builds/README.md`.
- **Secretos:** ninguna contraseña de jugador, llave de feed, token de sesión ni contenido de keystores. La huella SHA-256 del certificado del servidor y el SHA-256 del certificado de firma debug **sí** están (ya estaban en los informes y son datos de verificación, no secretos).
- **Los decompilados crudos** (`output/analysis/`, cientos de archivos): quedan en el laboratorio; los informes los citan con ruta y línea.

## Convenciones

- Fechas en hora de Ciudad de México (CST, America/Mexico_City), salvo que se indique UTC.
- "Hugo" = el Ingeniero (dueño del proyecto). "Nena" = la asistente.
- "El operador" = el servidor original al que apuntaba la APK sin modificar.
- "Pepe" = el apodo que Hugo usa para el juego de PP Poker instalado en su emulador.
