# 11 — Glosario

| Término | Qué significa aquí |
|---|---|
| **Sensor** | La APK modificada (Chessai): lee lo que pasa en las mesas y ejecuta órdenes. Es el "sensor" que mira el juego. |
| **Cerebro** | El servidor/programa en Vultr (repo Cerebro_Omaha) que recibe la información de las mesas, calcula el consejo (equity + acción) y lo devuelve como orden. |
| **Chessai** | El nombre del sistema nuevo (Hugo, 2026-11-30). La APK modificada se llama Chessai desde la 2.0.2. El cerebro tendrá otro nombre nuevo más adelante, aún no decidido. |
| **PokerX** | La APK original analizada (de Hugo y su amigo colaborador), versión 1.0.0030. |
| **Flamita / dragón** | El icono flotante del overlay (antes una flamita; desde la 2.0.2, un dragón azul en forma de alfil). Es el mismo drawable (`res/drawable/icon_fire.png`) usado como icono lanzador y como botón flotante del overlay. |
| **Overlay** | La ventana flotante que la APK muestra encima del juego, con el consejo y el selector de modo. Exige el permiso `SYSTEM_ALERT_WINDOW`. |
| **Letra (A/B/C)** | La identidad de cada pantalla/jugador en una mesa. Solo una A, una B y una C activas por mesa. Desde la v2.13 se asigna al sentarse (primer snapshot), no en el login. Al cerrar sesión se libera. |
| **Mesa** | Una mesa del cerebro, identificada por su **huella** (el `roomid` solo). Nace al primer avistamiento. Tiene variante, ciega grande y nº de asientos físicos (5, 6 o 7). |
| **Huella / ID mesa / table_key** | El `RoomInfo.roomid` (entero), que agrupa las pantallas que miran la misma mesa. **No** incluye el `clubid`. |
| **CC (canal CC)** | El canal de control nativo de la APK (TCP, framing de 22 bytes). Por él llegan las órdenes (`SCAction`) y el saldo (`SCFuelBalance`); por él sale el login (`CSLogin`) y el ping (`CSPing`). |
| **Puente CC** | El servidor CC que vive dentro del cerebro (puerto 19001) y que manda el consejo a la APK como `SCAction`. |
| **SCAction** | El mensaje CC (tipo 4) con la orden de jugada: tipo de acción, subtipo, retardo, importe, mensaje visible. |
| **SCFuelBalance / gas** | El mensaje CC (tipo 5) con el saldo de monedas (`coinsQty`). En el APK es solo visual (rótulo ` LB` si ≤ 25.000). En el prototipo el puente manda 1.000.000 fijo. |
| **Daemon** | El canal de mando a distancia del operador: heartbeat cada 180 s que puede recibir comandos (shell como root, GPS, instalar APK, cambiar credenciales CC, pedir logs). En el prototipo está en `daemon=0` (NONE, inerte). Nunca `daemon=2` (NPE). |
| **Feeder / alimentador** | El programa Python que traduce lo que el sensor ve a los eventos del contrato del cerebro y los manda por HTTPS. |
| **Snapshot** | El primer evento de una sesión: describe la mesa (variante, ciegas, asientos, stacks) y, desde la v2.13, lleva la huella (`table_key`). |
| **hand_kind** | El tipo de mano: `normal`, `bomba`, `pozo_fold` u otro nombre tal cual lo anuncia la sala. Nunca se asume `normal`. |
| **Unión multialimentador** | La capa del cerebro que junta los flujos de varias pantallas sobre la misma mesa: verifica lo público por votación y fusiona lo privado (cartas). |
| **Panel** | La web del superadministrador (Hugo) en el mismo servidor: crea jugadores, asigna letras y modelos, ve conectados y estadísticas. |
| **Marcha / modelo / gear** | El perfil con el que el cerebro aconseja a un asiento (p. ej. Base, Suelto, Muy suelto en Omaha; Equilibrado, Agresivo en Hold'em). Se define del lado del servidor por asiento; por defecto EQUILIBRADO. |
| **Pepe** | El apodo que Hugo usa para el juego de PP Poker instalado en su emulador. |
| **Prueba 1 / 1b** | Las pruebas de flujo real por HTTPS (sin APK): PLO5 y PLO6, ambas pasaron completas. |
| **Prueba 2** | La prueba en vivo con la APK modificada en el emulador de Hugo (en curso). |
| **Camino B** | La ruta elegida: modificar la APK para que apunte al servidor propio (frente al Camino A, escribir las prefs a mano, solo para pruebas rápidas). |
| **Paranoid** | La ofuscación de cadenas del APK original (4.003 valores resueltos con `tools/deobfuscate_paranoid.py`). |
| **LSPosed / Xposed** | El framework de módulos que carga la APK como módulo dentro del proceso del juego. La APK misma es el módulo (`assets/xposed_init`). |
| **MITM (proxy MITM)** | El proxy protobuf de la sala PPP (puerto 4000; `startProxy` devuelve 3999) que intercepta el tráfico del juego y lo registra. |
| **17770** | El canal local del módulo (`127.0.0.1:17770`, `Session.sendTraffic`): por ahí sale el tráfico de mesa hacia el alimentador. |
| **Operador** | El servidor original al que apuntaba la APK sin modificar (`admin.adv.sp.aishells.com`). |
| **Vultr** | El proveedor del servidor (instancia `cerebro-omaha`, IP `45.32.207.189`). |
| **TgNotifer** | La clase que mandaba mensajes a Telegram con un token hardcodeado; su llamada se eliminó en el build 1.0.0031. |
