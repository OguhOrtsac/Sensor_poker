# 12 — Registro de decisiones

> Qué se decidió, cuándo, quién y por qué. Si una decisión cambia, se añade una entrada nueva (no se borra la anterior) con la fecha del cambio.

| # | Fecha | Decisión | Quién | Por qué / contexto |
|---|---|---|---|---|
| 1 | 2026-11-29 | Alcance del análisis: arquitectura general + `SmartFox2XIDN.dll` + DLLs de `assets/`. Fuera: `magisk.apk`, `lsposed.zip`, `socksdroid.apk`, `XposedFridaBridge.js`, `ws-hook.js`, `xposed_init`, `MainIndex.js`, `InternalIndex.js`. | Hugo | Acotar el trabajo a lo que sirve para el prototipo. |
| 2 | 2026-11-29 | Trabajo solo estático y local en `~/workspace/apk_lab/`; no instalar/ejecutar el APK, DLLs, `.so` ni scripts; no tocar servidores externos ni cuentas reales. | Hugo | Laboratorio controlado. |
| 3 | 2026-11-29 | Solo PP Poker (PPPoker) para el prototipo; GG/IDN/QQ fuera. | Hugo | PP Poker es la que más se parece a su juego. |
| 4 | 2026-11-30 | El sistema nuevo se llama **Chessai**. El cerebro tendrá otro nombre nuevo más adelante, aún no decidido. | Hugo | — |
| 5 | 2026-11-30 | El trabajo es juego libre, diversión y estudio, **no** para ganar ventaja contra jugadores reales. El gas/puntos/pago **no** se incluye. | Hugo | El juego del que se extrae es el que Hugo creó; él y sus pares compiten cada uno con su propio cerebro y su propia APK. |
| 6 | 2026-11-30 | **Ruta híbrida:** modificar PokerX ahora para un prototipo rápido apuntado al servidor propio y al cerebro nuevo, y en paralelo construir Chessai limpio desde cero (feeder, reader, translator, mock ya construidos). | Hugo | Prototipo rápido + sistema limpio a largo plazo. |
| 7 | 2026-11-30 | No analizar la APK ya terminada de un par (solo una nota para mucho más adelante). | Hugo | — |
| 8 | 2026-11-30 | **Camino B (modificar la APK) es definitivo**; el Camino A (escribir prefs a mano) queda solo como prueba rápida de humo. | Hugo | El flujo normal es el login del panel. |
| 9 | 2026-11-30 | Se quita la llamada a Telegram (`TgNotifer`) de la APK modificada. | Hugo | No dejar una credencial hardcodeada mandando mensajes al operador. |
| 10 | 2026-11-30 | Parar el estudio Chessai ronda 2 (no reanudar salvo que Hugo lo pida). | Hugo | — |
| 11 | 2026-12-01 | Servidor único en Vultr, IP `45.32.207.189`, **puerto 8765** para todo (feed + login + panel). Login por HTTPS (las contraseñas viajan). Certificado autofirmado con la huella fijada en la app. | Hugo / Nena | Una IP sin dominio no puede tener certificado público; la huella la entrega Hugo. |
| 12 | 2026-12-01 | **El puente CC es el canal de entrega del consejo**: el cerebro es el servidor CC (puerto 19001) y la APK ya habla CC de fábrica. Las opciones 17770/listener/proxy quedan canceladas. | Hugo | Aprovecha el canal nativo de la APK; no hace falta modificarla para el puente. |
| 13 | 2026-12-01 | La APK modificada escribe `config = "45.32.207.189:19001:<usuario>:cc"` (contraseña fija `"cc"`, no la del panel). | Hugo / Nena | La clave del panel no debe viajar en claro por el canal CC. |
| 14 | 2026-12-01 | La marcha/modo del cerebro es del lado del servidor por asiento (por defecto EQUILIBRADO, marchas firmadas en `gear_config.json`); no se añade al feed de la APK. | Hugo | Hugo definirá una marcha por defecto en el código para la prueba. |
| 15 | 2026-12-01 | Prototipo en PLO5/PLO6. Hold'em está en el motor pero el conector del feed solo sirve PLO5/PLO6: su integración viene después. | Hugo | — |
| 16 | 2026-12-01 | La firma nueva (debug) está bien; desinstalar la original e instalar la modificada. | Hugo | El keystore original está perdido (ver `docs/09-errores-y-correcciones.md` #1). |
| 17 | 2026-12-01 | Recordar lo del pin de firma de la APK en el servidor **solo cuando el prototipo funcione**, no antes. | Hugo | No distraer del prototipo. |
| 18 | 2026-12-01 | **Mesas dinámicas (v2.13):** la letra se asigna al sentarse (no en el login); el cerebro crea la mesa al primer avistamiento. Las 10 mesas pre-creadas se cancelan; las mesas 2 y 3 quedan para pruebas. | Hugo | Las mesas son de 5, 6 o 7 jugadores con variantes y ciegas distintas; no se pueden pre-crear todas. |
| 19 | 2026-12-01 | **La huella de mesa es SOLO el `roomid`, no `clubid + roomid`.** | Hugo (corrección) | Los jugadores pueden entrar a la misma mesa desde clubes distintos; el clubid partiría una mesa en varias. |
| 20 | 2026-12-01 | La mesa se define por su nº de **asientos físicos** (5/6/7), no por cuántos jugadores hay sentados. Si no se puede identificar el nº físico, la regla de la unión ("solo añadir asientos es un cambio de elenco") es el respaldo. | Hugo | Un jugador puede llegar primero y esperar a que lleguen más. |
| 21 | 2026-12-01 | No agregar fondos a Vultr. | Hugo | — |
| 22 | 2026-12-01 | Después de entrar al panel, **siempre cerrar sesión** para liberar la letra. | Hugo | — |
| 23 | 2026-12-02 | **La auditoría del build modificado:** Hugo pide revisar si algo de lo cambiado rompió la detección de salas. Resultado: sí, el login no desocultaba las salas (ver `docs/09-errores-y-correcciones.md` #3). | Hugo | — |
| 24 | 2026-12-02 | **Corrección + cambio de imagen en el mismo build:** la app se llama **Chessai** y el icono (app y flamita del overlay) es un **dragón azul en forma de alfil**; la flamita se quita del todo y el dragón la sustituye **en todas partes**. Solo estética: el paquete sigue siendo `com.example.hhpoker`. | Hugo | Con dos emuladores abiertos confundía las dos APK (mismo icono y nombre). |
| 25 | 2026-12-02 | Versión visible **2.0.2** (Hugo dudó entre 2.0.2 y 2.2; la dejó en 2.0.2). El versionCode interno se queda 100032. | Hugo | Corta, y es la segunda APK (versión 2). |
| 26 | 2026-12-02 | **Documentar todo en un repositorio** junto con la APK nueva, como respaldo por si se borra la conversación (este repo). Nombre: Hugo creó el repo como **Sensor_poker** (privado, `OguhOrtsac/Sensor_poker`, 2026-12-02 ~00:58 CST). | Hugo | Si se pierde la conversación, cualquiera retoma solo con el repo. |
| 27 | 2026-12-02 | El **gas como opción futura** queda documentado, no implementado: desde el cerebro, que autoriza y manda el saldo por jugador; si está en cero no deja jugar. Hugo cree que probablemente nunca lo pondrá así. | Hugo | Como la APK anterior de su amigo, que sí tiene gas. |
