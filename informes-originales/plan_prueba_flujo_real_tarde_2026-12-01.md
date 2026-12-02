# Plan — prueba de flujo real, tarde del martes 2026-12-01

Estado a las 06:30 (America/Mexico_City). Hugo dijo el 2026-12-01: "Ya en la tarde quiero hacer eso" — conectar a un flujo real con datos reales.

## Lo que ya está listo (verificado)

- **Panel v2.11 en vivo** en 45.32.207.189:8765: `/salud` ok, `/panel` 200, `/api/feed/state` 401 sin llave (lo esperado).
- **Repo local en e99c4a4** (Super Panel v2.11), sin cambios nuevos después de ese commit.
- **Logins de prueba verificados y cerrados:** jugador1, jugador2 y jugador3 entraron con 200 y Nena cerró cada sesión (`{"ok": true}`), así que **ninguna letra quedó tomada**.
- **Mesas de prueba creadas en el servidor:** mesa **2** "Mesa de prueba PLO5", bb 20; mesa **3** "Mesa de prueba PLO6", bb 10; ambas con fuente externa activa.
- **Toolchain resuelto:** Android SDK en `~/workspace/apk_lab/tools/android-sdk/` (build-tools 35.0.0, aapt2, zipalign, apksigner); la prueba de control recompiló una copia fresca del APK original con `apktool b` (exit 0, 16 DEX). El APK original sigue intacto (MD5 b66864a96956b178206577de04e9972a).
- **Vultr:** cargos del mes $0.03, crédito restante $4.97. Hugo dijo que no quiere agregar fondos ahora.

## El hueco que hay que corregir antes de compilar (importante)

El smali preparado del Camino B (`~/workspace/apk_lab/mod/decoded/smali/com/example/hhpokerx/daemon/DaemonServerUrl.smali`, línea 71) todavía dice:

```
const-string v4, "http://45.32.207.189:__PUERTO_LOGIN__/main/account/daemon-ping"
```

Dos cosas cambiaron desde que se preparó:

1. **El puerto ya se conoce: 8765.** Es el puerto único para todo (feed + login). El marcador `__PUERTO_LOGIN__` ya se puede sustituir por `8765`.
2. **El endpoint ya no es el del operador.** Ese smali apunta a `/main/account/login` (JSON `partner_name` / `partner_password`, respuesta con `credentials` host:port:deviceId:password para un canal CC). La arquitectura decidida por Hugo es otra: **no hay canal CC**, el login es `POST /panel/api/login` con JSON `{"usuario", "password"}` (+ `table` opcional) y devuelve token de sesión + letra + modelo; el consejo viaja en la respuesta del feed. Adaptar el login de la APK a esa ruta es un cambio mayor que solo rellenar el puerto: cambia la URL, el JSON que se manda y lo que se hace con la respuesta (token, no `credentials` CC). **No compilar el Camino B con el smali tal como está.**

Además, verificado en el repo local (e99c4a4): `feed_server.py` sigue siendo `ThreadingHTTPServer` plano, sin `ssl` (línea 1218). El HTTPS todavía no está en el código del servidor.

## Prueba 1 — flujo completo sin APK modificada (se puede hacer hoy, antes del certificado)

No necesita la APK ni el certificado: el feed actual sigue en HTTP y el login del panel ya está en vivo. Secuencia, con la mesa 2 (PLO5, bb 20):

1. `POST http://45.32.207.189:8765/panel/api/login` con `{"usuario": "jugador1", "password": "<contraseña de prueba>", "table": 2}` → esperar 200, token de sesión y `asignaciones` con letra asignada automáticamente (A, por orden de conexión).
2. Correr el script listo `~/workspace/apk_lab/prueba1_flujo_real.py` (verificado en `--dry-run` el 2026-12-01): hace login, manda la mano completa de 6 eventos en orden (snapshot seq 1, hand_start, post SB 10, post BB 20, hero_cards As Ah Kd Qc Js, call +10 del rival) con `source_screen` = letra asignada, y cierra sesión siempre al final. **Un snapshot solo no devuelve consejo**: el consejo llega en la respuesta del evento seq 6, el que deja al héroe por actuar (docs/ejemplo_mano.md). Si el servidor rechaza por `expected_seq`, la mesa ya tenía eventos y hay que ajustar la sesión.
3. `GET /api/feed/state` con el mismo token → comprobar que la mesa 2 refleja el evento.
4. `POST /panel/api/logout` con `{"token": "<token>"}` → esperar `{"ok": true}`. **Obligatorio al final: libera la letra.**
5. Repetir con jugador2 (mesa 2 o 3) y jugador3 solo si hace falta; cada uno con su logout.

Si el paso 1 no asigna letra, revisar en el panel si la asignación automática corrió o si hay que asignarla manual desde `/panel` con la cuenta de superadmin.

## Prueba 2 — con la APK modificada (después del certificado)

Solo cuando Hugo entregue la huella del certificado:

1. Confirmar si el HTTPS cubre **solo el login o también el feed** (pendiente de Hugo). Si también el feed, el alimentador debe hablar HTTPS con la huella fijada.
2. Reescribir el login de la APK contra `/panel/api/login` (URL, JSON y manejo del token), rellenar el puerto 8765 y fijar la huella del certificado en la app.
3. Recompilar con apktool + aapt2 35.0.0, zipalign y re-firmar con el keystore debug nuevo (`~/workspace/apk_lab/mod/debug.keystore`, alias `androiddebugkey`). **Desinstalar la APK original antes de instalar la modificada** (firma distinta).
4. En el emulador: login con jugador1, sentarse en la mesa 2, verificar que el consejo aparece en el overlay y que la acción se ejecuta; logout al terminar para liberar la letra.

## Lo que falta de Hugo (nada más)

- [ ] La huella SHA-256 del certificado HTTPS (está trabajando en ello).
- [ ] Confirmar si HTTPS cubre solo el login o también el feed.
- [ ] Dar el visto bueno para correr la Prueba 1 hoy (no toca la APK ni el certificado).

## Lo que NO hay que hacer hoy

- No agregar fondos a Vultr (Hugo dijo que no).
- No recordar todavía lo de fijar la firma de la APK en el servidor: Hugo pidió recordarlo **cuando el prototipo ya funcione**, no antes.
- No usar las contraseñas de prueba fuera de la prueba; son de prueba y Hugo las cambiará para lo real.

## Resultados de la corrida (2026-12-01 ~11:02-11:20 CST)

- **Prueba 1b (mesa 3, PLO6, jugador2): PASO COMPLETA.** Login 200, letra A (BASE), 6/6 eventos aplicados, consejo en la respuesta: equity 0.358, decision CALL 10.0, state 200, logout ok (letra liberada).
- **Prueba 1 (mesa 2, PLO5, jugador1): parcial.** Login 200, letra A (BASE), fuente externa activada (ver abajo), 5/6 eventos aplicados en la primera corrida; consejo verificado por GET /api/feed/advice: available true, equity 0.405, decision CALL 20.0, posicion BTN. Logout ok en todas las corridas.
- **Hallazgo 1 — la fuente estaba en manual:** la primera corrida fallo con 409 FUENTE_NO_ACTIVA en el snapshot. La mesa se creo con fuente externa, pero tras el reinicio/despliegue del servidor la fuente quedo en "manual". Se activo con POST /api/feed/source {"table": N, "mode": "externa"} (200) para las mesas 2 y 3. Ojo: cada reinicio del servicio puede volver a dejarla en manual; conviene activar la fuente al arrancar o dejarla persistida.
- **Hallazgo 2 — bug del guion seq 6 (turno):** el guion mandaba el call del asiento 2, pero tras las ciegas actua el heroe (asiento 1, BTN en mesa de 3): 409 FUERA_DE_TURNO. Corregido: seq 6 es el call del heroe (+20 mesa 2, +10 mesa 3). El consejo llega en la respuesta de seq 5 (hero_cards), no de seq 6.
- **Hallazgo 3 — la union acumula flujos y pide mayoria:** los reintentos con sesiones nuevas (sonda + 2 recorridas) dejaron 4 flujos en la mesa 2; con >2 flujos un evento publico necesita 2 votos (mayoria) para aplicarse, asi que hand_start quedo "pending" (200 applied=False) y hero_cards fallo con SIN_MANO. En juego real cada pantalla tiene UNA sesion, asi que no es un fallo del juego; es artefacto de mis pruebas. Para recorrer limpio la mesa 2: reiniciar el servicio (limpia la union en memoria; las mesas persisten en sqlite) y correr una sola vez, o votar el mismo evento desde una segunda pantalla.
- **No compilar el Camino B tal como esta:** el smali sigue apuntando al login viejo del operador; falta reescribirlo contra /panel/api/login + huella del certificado.
