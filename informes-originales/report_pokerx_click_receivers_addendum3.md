# Addendum 3 al reporte de receptores de clic — disparador de `ButtonExtractor` y tabla completa QQPoker, con JADX

Fecha: 2026-11-30 (verificación en `~/workspace/apk_lab/`, solo análisis estático local, sin tocar servidores externos ni cuentas reales).
Método: JADX 1.5.7 (`tools/jadx`, con OpenJDK 25 — Java sí está disponible en esta VM, al contrario de lo que decía el addendum 2) sobre `unpacked/classes.dex`, opción `--single-class` para las dos actividades. Decompilados guardados en `output/analysis/click/jadx/WebViewSunCityActivity.java` (1.044 líneas) y `output/analysis/click/jadx/WebViewQQPokerActivity.java` (612 líneas). Con esto quedan cerrados los dos pendientes que el addendum 2 dejó explícitamente para JADX/smali.

## 1. SunCity — disparador exacto de `ButtonExtractor`, resuelto

En `WebViewSunCityActivity.executeAction` (JADX, líneas 242–261), la condición es literal:

```java
if (sCAction.getType().getNumber() == 4 || sCAction.getType().getNumber() == 1 || sCAction.getType().getNumber() == 12) {
    jSONObject.put("subtype", ButtonExtractor(sCAction.getArguments()));
}
```

Con la numeración de `ACTION` ya verificada en el addendum 2 (BET=1, RAISE=4, EXIT=12): **`ButtonExtractor` solo se ejecuta para BET, RAISE y EXIT**. Para cualquier otro tipo, el `subtype` que viaja en el JSON es el `subtype` original de la acción. Ojo: EXIT también pasa por aquí, así que un EXIT con `arguments.button` lleva el `subtype` sobrescrito por el código del botón.

## 2. SunCity — corrección: la tabla del addendum 2 era el índice interno, no el valor de retorno

El addendum 2 publicó `quaterpot=0, halfpot=1, fullpot=2, allin=3, move=4`. Eso es el índice interno `b` del `switch` sobre el hash del string, **no** lo que devuelve `ButtonExtractor` ni lo que se escribe en `"subtype"`. El valor de retorno real (`i`, inicializado en 4) según JADX (líneas 188–240) es:

| `button` (minúsculas) | valor que se escribe en `"subtype"` |
|---|---|
| `"quaterpot"` (así, con una sola `r`) | 2 |
| `"halfpot"` | 3 |
| `"fullpot"` | 4 |
| `"allin"` | 1 |
| `"move"` | 2 |
| desconocido o error de parseo | 0 |

Dos rarezas del código original, tal cual se decompila:

- `"move"` devuelve 2 **pero además imprime `Unknown button type: move`**: la rama cae en el `else` que imprime ese log para todo `b` distinto de 3. Es un log engañoso, no un fallo de ejecución.
- `"fullpot"` devuelve 4 porque `i` ya vale 4 al entrar y ninguna rama lo cambia para ese caso; `"allin"` devuelve 1, no 3.

Para el feeder esto importa: el `subtype` que recibe el servidor local de SunCity (puerto 5026) en un BET/RAISE/EXIT es este valor de retorno (1–4, o 0 si no hay botón válido), no el índice 0–4 del addendum 2. Hay que corregir esa tabla donde se haya copiado.

## 3. QQPoker — tabla completa subtipo → `kind`, resuelta

En `WebViewQQPokerActivity.executeAction` (JADX, líneas 172–309), con el `switch` por ordinal ya verificado en el addendum 2 (1=USER_DATA … 16=SCANTABLES). Todas las ramas pasan por `cmd(kind, args, 0)` y `WsTrafficLogger.act`, salvo donde se indica lo contrario:

| Tipo | `subtype` | `kind` / efecto |
|---|---|---|
| USER_DATA (1) | — | nada |
| FOLD (2) | 2 | `foldswitch`; si no, `fold` |
| PREFOLD (3) | — | `prefold` |
| CHECK (4) | — | `check` |
| CALL (5) | 1 | `allin`; si no, `call` |
| BET (6) / RAISE (7) | 1 | `allin`; si no, `betUI` con `amount: <float>` |
| BUYIN (8) | 0 | `bring` con `amount: Math.round(amount)` |
| BUYIN (8) | 1 | `mttRebuy` |
| BUYIN (8) | 2 | `bringConfirm` |
| INSURANCE (9) | 0 | `insSkip` |
| INSURANCE (9) | 1 | `insBuy` |
| EXIT (10) | 0 | `leave` |
| EXIT (10) | 1 | `spnCancel` |
| EXIT (10) | 2 | `leaveTable` con `tableId: '<arguments.tableId>'` |
| EXIT (10) | 3 | `quitAll` |
| RUN_TWICE (11) | — | `runtwice` con `times: <subtype>` |
| RETURN_BALANCE (12) | 0 | `evSkip` |
| RETURN_BALANCE (12) | 1 | `evBuy` |
| SITOUT (13) | — | `sitout` |
| INFO (14) | 1 | solo `WsTrafficLogger.setGrabber(true)` (sin `cmd`); log `INFO sub=1: grabber enabled` |
| INFO (14) | 2 | `records` con `sub: 2` |
| INFO (14) | 3 | `records` con `sub: 3, roundId: '<longToDecimal(arguments.roundId)>'` |
| INFO (14) | 4 | `records` con `sub: 4, roundId: '…', matchId: <int>` |
| INFO (14) | 0 u otro | nada |
| OPENTABLE (15) | 0, 6, 7, 8, 9 | solo log `(HHgrabber) — на паузе, пропуск`; no se envía nada |
| OPENTABLE (15) | 1 | `randomJoin` |
| OPENTABLE (15) | 2 | `enterTable` con `index: <arguments.Number>` |
| OPENTABLE (15) | 3 | `matchDetail` con `matchId` y `matchMapId` |
| OPENTABLE (15) | 4 | `enterMatchTable` con `matchId`, `matchMapId` y `tableIndex` |
| OPENTABLE (15) | 5 | `spnApply` |
| OPENTABLE (15) | otro | nada |
| SCANTABLES (16) | — | solo log `SCANTABLES — читайте QUQAN.log`; no se envía nada |

Detalles que el addendum 2 no tenía y JADX sí muestra:

- **CALL con `subtype==1` es `allin`**, igual que BET/RAISE. El addendum 2 decía solo que CALL es `"call"`.
- `longToDecimal` convierte el `roundId` (objeto `{low, high}`) a decimal sin signo: `(low & 0xFFFFFFFF) | (high << 32)`.
- El `delay` que llega a `cmd` en todas estas ramas es 0; el retardo real lo aplica `DelayedActions` antes, como ya documenta el reporte base.

## Lo que sigue abierto

De los 7 puntos no confirmados del informe profundo, con este addendum solo quedan abiertos: el puente DEX ↔ DLL, los hosts reales de producción, y el comportamiento en runtime / tráfico vivo. El punto de las claves JSON de SunCity/QQPoker queda ahora cerrado del todo, incluida la corrección de la tabla de `ButtonExtractor`.

## Estado del laboratorio (verificado hoy, 2026-11-30)

- `python3 -m feeder.test_smoke`: **9/9 OK**. `python3 -m feeder.test_adapter`: **18/18 OK**. Sin regresiones.
- Ningún mock corriendo.
- No se modificó `feeder/` ni `mock/` en este pase; solo se añadió este addendum y los dos decompilados JADX en `output/analysis/click/jadx/`.
