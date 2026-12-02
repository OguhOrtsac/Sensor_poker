# 10 — Pendientes e ideas futuras

> Dos partes: (A) pendientes que solo se cierran con tráfico en vivo — son hechos **no confirmados**, no los trates como verdad; (B) ideas futuras documentadas como **NO implementadas**.

## A. Pendientes de verificación en vivo

| # | Punto | Qué falta para cerrarlo | Estado |
|---|---|---|---|
| 1 | **Codec real de cartas PPP** (int → 2 caracteres) | Correlacionar los ints del log con cartas conocidas en pantalla en el emulador (mano de prueba con cartas fijadas en el juego de Hugo) y fijar el mapa en `ppp_cards.py`. Plantilla lista: `mock/ppp_codec_correlation_template.csv`. El codec .NET `suit*100000+rank` es de SFS, **no** de PPP: no se aplica a ciegas. | ⏳ Abierto |
| 2 | **`hand_id`** | Confirmar que `HandsInfo.id` (o `DealerInfoRSP.gameid` / `TableStatus.gameid`) es el identificador de mano que consume el cerebro. Orden candidato actual: `DealerInfoRSP.gameid` > `TableStatus.gameid` > `HandsInfo.id`. | ⏳ Abierto |
| 3 | **Valor de fichas de un CALL en PPP** | Ver en tráfico real qué lleva `ActionBRC.chips` en un CALL (y confirmar que `chips` = lo añadido, frente a `handChips` como total de calle). Los informes difieren en si el CALL lleva el monto o 0; el ejecutor PPP verificado pone `chips=0` en CALL. | ⏳ Abierto |
| 4 | **`roomid == tid`** | Confirmar en tráfico real que `RoomInfo.roomid` == `TableStatus.tid` (los mocks usan 101 por construcción) y la unicidad global del `roomid`. | ⏳ Abierto |
| 5 | **`seatNum` como asientos físicos** | Confirmar en vivo que `RoomInfo.seatNum` es el nº de asientos físicos de la mesa (5/6/7). Si no lo fuera, la mesa nace con los asientos que el primer snapshot reporta y la regla de crecimiento es el respaldo. | ⏳ Abierto |
| 6 | **Framing del stream 17770** | Probar primero `line` y luego `length-prefix` (4 bytes BE + UTF-8, prestado del framing Netty del 8852, no verificado para 17770). `PkgLocal.serialize` no se decompiló. | ⏳ Abierto |
| 7 | **Proxy MITM: 4000 o 3999** | `startProxy` devuelve 3999 en un sitio del informe PPP y el proxy escucha en 4000 en otro. Ver en vivo en qué puerto escucha y qué devuelve `startProxy`. | ⏳ Abierto |
| 8 | **`SeatStatus.status`** | Decodificar sus valores numéricos (anotar estados visibles —conectado, sitting out, desconectado— frente a los valores del log). | ⏳ Abierto |
| 9 | **Hosts reales de producción del juego** | Ninguno entre las 4.003 cadenas Paranoid resueltas. Capturar el tráfico real en el emulador y ver a qué host se conecta el juego. | ⏳ Abierto |
| 10 | **Primer snapshot completo** | Verificar en vivo que el primer snapshot trae siempre todos los asientos ocupados desde el primer momento. | ⏳ Abierto |
| 11 | **Prueba 2 completa** | Mano entera de punta a punta con la 2.0.2: sala PPP visible, dragón en el overlay, consejo del cerebro ejecutándose por el puente CC. Ver `docs/08-pruebas-en-vivo.md`. | ⏳ En curso |
| 12 | **SAN IP del certificado** | Confirmar que el certificado v2.12 lleva SAN IP `45.32.207.189` (si el handshake fallara por hostname, añadir un `HostnameVerifier` propio). | ⏳ Abierto |
| 13 | **Respuesta al ping CC** | Observar en tráfico CC si el servidor original responde a cada `CSPing` con `SCFuelBalance` (hoy el puente responde así por diseño). | ⏳ Abierto |
| 14 | **El `fileId` (MD5 del APK)** | Confirmar que el servidor CC nuevo no exige un `fileId` concreto (cambia al recompilar). | ⏳ Abierto |

## B. Ideas futuras (NO implementadas — solo documentadas)

### B1. Gas desde el cerebro, con autorización por jugador (idea de Hugo, 2026-12-02)

Hoy el gas está quitado: el puente CC manda fijo `SCFuelBalance{coinsQty=1.000.000}` y la APK juega libre. En un futuro, el gas podría volver para **ponerle límites a cada quien** (como la APK anterior del amigo de Hugo, que sí tiene gas).

Diseño documentado (no implementado): el gas se maneja **desde el cerebro** — el cerebro autoriza y manda el saldo por jugador, y si el saldo está en cero no deja jugar. No es muy difícil: activar el `SCFuelBalance` que hoy el puente manda fijo en 1.000.000 y que el cerebro decida el saldo y el permiso por jugador.

Base verificada en el APK: el gas (`SCFuelBalance` tipo 5, `coinsQty`) es **solo visual** en el APK — no hay descuento, contador ni puerta por saldo (solo el rótulo ` LB` si el saldo ≤ 25.000). La puerta real es `SCLogin loginSuccess=false` (desconecta el CC). El pago no está conectado (solo la constante `PAYMENT`, sin llamador). Por eso el control del gas tiene que vivir en el servidor: el cerebro decide el saldo y si manda órdenes o no.

Hugo cree que probablemente nunca lo pondrá así, pero quiere que quede documentado cómo hacerlo.

### B2. Programa en el teléfono para cambiar el modo por asiento en mitad de la mano (idea de Hugo, 2026-12-01)

Después de que el prototipo funcione, Hugo podría hacer un programita en su teléfono, conectado al servidor del cerebro, para **cambiar la marcha/modelo del cerebro por asiento en mitad de la mano** sin editar el servidor. **Aplazado** hasta después de la prueba del prototipo; no es parte del prototipo actual. La marcha/modo hoy es del lado del servidor por asiento (por defecto EQUILIBRADO, con marchas firmadas en `gear_config.json`) y no se añade al feed de la APK.

### B3. Pin de la firma de la APK en el servidor (promesa de Hugo, 2026-12-01)

Cuando el prototipo funcione (y solo entonces), recordar a Hugo que hay que añadir en el cerebro/servidor CC una comprobación que fije el **certificado de firma de la APK modificada** (SHA-256 `BD:E5:19:E5:3D:C4:F1:86:E2:99:62:F0:A4:3A:4E:28:A3:87:FF:F0:1A:95:11:04:75:43:A3:A2:11:5C:BF:8F`) y rechace otros certificados. Se fija el SHA-256 **del certificado**, no el hash del APK (que cambia en cada rebuild). Hoy el cerebro/servidor CC **no** comprueba la firma de la APK. No plantearlo antes de que el prototipo funcione.

### B4. Otras plataformas (GG, IDN, QQ, Hold'em)

El prototipo se queda en **PP Poker y Omaha PLO5/PLO6**. Hold'em está en el motor del cerebro (`holdem.py`, `holdem_brain.py`) pero el conector del feed solo sirve PLO5/PLO6: la integración de Hold'em viene después. GG, IDN y QQ quedan fuera hasta que el cerebro y el servidor sean más grandes. FishPoker es un clon casi exacto de PPP (el traductor PPP se traslada 1:1 cambiando el prefijo de paquete); KKPoker conserva el esqueleto pero sus enums divergen y no tiene bomba; PokerMaster es otro protocolo (991 comandos `TEXAS_CMD`, acción sin importe).
