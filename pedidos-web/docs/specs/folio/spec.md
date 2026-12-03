# Spec · Folio del pedido

Contrato: `FolioFormatter.FormatearFolio(int numero, string sucursal)` devuelve `PED-{SUCURSAL}-{NUMERO}`.

Cada criterio fija el valor del parámetro que no está bajo prueba (`numero` válido = `7`, `sucursal` válida = `"STGO"`) para que un solo test verifique una sola regla.

## Criterios

**R1.** Dado un `sucursal` válido (`"STGO"`), cuando `numero` es `0`, `-5` o `1000000`, entonces `FormatearFolio` lanza `ArgumentOutOfRangeException`. Cuando `numero` es `1` o `999999`, entonces no lanza excepción.

**R2.** Dado un `numero` válido (`45`), cuando `sucursal` es `" stgo "` (espacios al inicio y al final, minúsculas), entonces el resultado es `"PED-STGO-000045"`. Cuando `sucursal` es `"stgo"` o `"  STGO"`, el resultado también usa `STGO`.

**R3.** Dado un `numero` válido (`7`), cuando `sucursal` es `null`, `""`, `"   "`, `"S"`, `"SANTI"`, `"ÑUÑO"`, `"ST1"` o `"ST GO"`, entonces `FormatearFolio` lanza `ArgumentException` o una derivada (`ArgumentNullException` es válida para `null`). Cuando `sucursal` es `"CO"` (2 letras) o `"STGO"` (4 letras), no lanza excepción.

**R4.** Dado un `sucursal` válido, cuando `numero` es `1`, `123` o `999999`, entonces el número del folio mide siempre 6 dígitos con ceros a la izquierda: `"PED-STGO-000001"`, `"PED-STGO-000123"` y `"PED-STGO-999999"`.

**R5.** Dado un `numero` inválido (`0`) y un `sucursal` inválido (`"S"`) a la vez, cuando se llama a `FormatearFolio`, entonces lanza `ArgumentOutOfRangeException` (no la excepción de `sucursal`).
