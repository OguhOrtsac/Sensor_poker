# 04 — Login y servidor

> Plantilla: Qué es / Cómo funciona / Dónde está / Estado / Qué falta.

## Qué es

El login es cómo cada jugador entra con su usuario y contraseña al sistema, y cómo la APK queda apuntada al servidor propio de Hugo en vez de al del operador. El servidor es una instancia Vultr donde viven el cerebro, el panel del superadministrador y el puente CC.

## Cómo funciona

### El servidor

| Dato | Valor |
|---|---|
| Instancia | `cerebro-omaha`, Vultr, Dallas, Ubuntu 24.04, 1 vCPU / 1 GB / 25 GB, creada 2026-12-01 06:42 UTC |
| IP | `45.32.207.189` |
| Puerto único | **8765** para todo (feed + login + panel), **HTTPS** |
| Servicio | systemd `cerebro` (mismo proceso sirve el feed y el puente CC) |
| Archivos en el servidor | `/opt/cerebro/` (código, base de datos, certificado y llave TLS, `feed_keys.json`) |
| Salud | `GET https://45.32.207.189:8765/salud` → `{"ok": true, "servidor": "feed"}` |
| Panel | https://45.32.207.189:8765/panel (aviso de certificado autofirmado la primera vez, se acepta) |
| Repo del cerebro | https://github.com/OguhOrtsac/Cerebro_Omaha — head de `main`: `e0fb3dbf` |

### HTTPS y la huella fijada

- HTTPS cubre **todo** (feed, login, panel) en el puerto 8765. El HTTP plano en 8765 está muerto (verificado: HTTPS `/salud` 200, HTTP `RemoteDisconnected`).
- El servidor usa un **certificado autofirmado** (es una IP sin dominio). La huella la entregó Hugo con tres lecturas idénticas:
  - SHA-256: `A4:5D:AE:5F:61:33:6E:05:D8:81:31:66:24:42:25:16:05:35:4E:3B:F8:9F:67:EF:CA:BD:56:39:B4:F3:FB:39`
  - Pin SPKI (alternativo, no usado en la APK): `KTia+EdHvpR8rYvo2CstbHwD3dCb1vHHgo+M6XvnQu0=`
- La APK modificada fija la huella con un `PinnedTrustManager` nuevo (compara el SHA-256 hex de cada certificado presentado con la constante). No se usó `CertificatePinner` de OkHttp: con un certificado autofirmado, la verificación de confianza del sistema corre antes y falla.
- **Limitación honesta:** desde la VM del laboratorio no se puede verificar la huella de forma independiente — el proxy de salida del sandbox re-cifra el TLS. Las tres lecturas de Hugo son la fuente de verdad. Los guiones de prueba usan contexto SSL sin verificar por ese motivo; el fijado de verdad vive en la APK, que habla directo con el servidor.
- Punto abierto: se asume que el certificado lleva SAN IP `45.32.207.189` (el verificador de hostname es el de OkHttp por defecto). Si el handshake fallara por hostname, el arreglo es un `HostnameVerifier` propio.

### El login (qué hace la APK modificada)

`POST https://45.32.207.189:8765/panel/api/login` con `{"usuario", "password"}` (+ `"table"` solo si la pref `panel_table` > 0). La respuesta trae el token de sesión y las asignaciones. La APK guarda: `panel_token`, `panel_letra`/`panel_modelo`/`panel_table`, `login`/`password`/`serial` (auto-login), y escribe:

| Pref | Valor |
|---|---|
| `config` | `"45.32.207.189:19001:<usuario>:cc"` (contraseña fija `"cc"`, NO la del panel) |
| `use_cc` | `true` |
| `cc_transfer_method` | `"0"` |
| `actions_enabled` | `true` |
| `daemon` | `0` (NONE) |
| `selected_room` | `2` (PPP) |

Notas:
- La clave del panel **no** viaja por el canal CC (que va en claro): la contraseña del `config` es la cadena fija `"cc"`.
- La clave del panel **sí** se sigue logando en logcat por la línea preexistente `HTTP_LOGIN_REQ` (no es un cambio nuevo, pero conviene saberlo al depurar).
- El login **no** es obligatorio para que el módulo funcione: sin `config` válida, `MyService` registra `"CC configuration not found!"` y sigue (17770 y overlay funcionan, sin órdenes).
- El login original (operador) exigía `status == "SUCCESS"` + `credentials` + el objeto `rooms` (que desocultaba las salas). La reescritura del login perdió ese desocultado — ese fue el bug de la Prueba 2, corregido en la 2.0.2 (ver `docs/09-errores-y-correcciones.md`).
- El login de partner original fijaba `daemon=1` tras cada login; el login modificado fija `daemon=0`. El panel del login debe servirse por HTTPS porque las contraseñas viajan en el POST.

### El panel del superadministrador

- Una sola APK para todos. El superadministrador (Hugo) crea perfiles de jugador (usuario/contraseña, con hash), puede restablecer contraseñas y desactivar cuentas.
- La identidad es el usuario del panel (ya no hay llaves de feed repartidas por pantalla; las llaves de feed siguen existiendo para `/api/feed/source`).
- **Letras:** solo una A, una B y una C activas por mesa. Desde la v2.13 la letra se asigna **al sentarse** (con el primer snapshot), no en el login. El superadministrador puede cambiar cualquier letra a mano; lo manual manda sobre lo automático. Al cerrar sesión, la letra se libera.
- **Modelos por letra**, filtrados por juego/variante: Omaha PLO5/PLO6: Base C1, Base, Suelto, Muy suelto; Hold'em: Equilibrado, Agresivo; Mata Ases: v3.
- El panel muestra quién está conectado, su letra y su modelo, y quién está conectado sin letra. Lleva estadísticas por perfil (manos, ganado/perdido en fichas y en ciegas por sesión y en total, modelo por tramo) que se quedan con el perfil aunque cambie la letra.
- El panel solo **muestra** la fuente de una mesa; no hay control de UI para cambiarla.

### Llaves de feed y reactivación de mesas

- Las llaves de feed viven en **`/opt/cerebro/feed_keys.json`** (ruta fijada por la variable `PLO6_FEED_KEYS` de la unidad systemd; hay 3 llaves). La ruta por defecto (`/opt/cerebro/app_local/feed_keys.json`) no existe.
- Las mesas de prueba 2 (PLO5, bb 20) y 3 (PLO6, bb 10) se reactivan a fuente `externa` con `POST /api/feed/source {table, mode: "externa"}` con cabecera `X-Feed-Key`, y se verifican con `GET /api/feed/state`. **Tras un reinicio del servicio hay que comprobar si siguen en `externa`**: en el reinicio del 2026-12-01 ~15:10 no habían caído a `manual`, pero en reinicios anteriores sí; es una precaución, no una regla segura.
- Regla: los valores de las llaves nunca se imprimen ni se registran; se leen en memoria en el servidor.

### Acceso al servidor (Vultr)

- La consola de Vultr se abre con **"Sign in with GitHub"** (Hugo Castro). No hace falta usuario/contraseña de Vultr.
- La consola noVNC en el navegador (Environment 2) funciona bien para este trabajo; el Environment 1 tiene mal historial.
- **Sin pagos:** Hugo dijo que no quiere agregar fondos. (Cargos del mes $0.03, crédito restante $4.97, verificados el 2026-12-01.)

## Dónde está

- Código del servidor: repo Cerebro_Omaha (`feed_server.py`, `app_local/panel_core.py`, `app_local/feed_keys.py`).
- Variables de la unidad systemd: `PLO6_FEED_KEYS`, `PLO6_TABLES_DB`, `PLO6_LINK_CONFIG`, `PLO6_TLS_CERT`, `PLO6_TLS_KEY` (todas bajo `/opt/cerebro/`).
- Informes: `informes-originales/report_pokerx_login_servidor_nuevo.md` (análisis del login original y los dos caminos), `informes-originales/brain_repo_docs/panel_administrador.md`.

## Estado

- HTTPS v2.12 en vivo; login con jugador1 **verificado en vivo** en la Prueba 2 (2026-12-01 ~23:38 CST).
- Panel en vivo (`/salud` ok, `/panel` 200).
- Mesas 2 y 3 en fuente `externa` (verificadas 2026-12-01 ~15:10 CST).

## Qué falta

- Confirmar en vivo con la 2.0.2 que el login sigue funcionando tras la corrección de salas (debería: no se tocó el login en la 2.0.2 salvo añadir el desocultado).
- Verificar el SAN IP del certificado si el handshake fallara por hostname.
