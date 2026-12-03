# Spec · Folio del pedido

Contrato: `FolioFormatter.FormatearFolio(int numero, string sucursal)` devuelve `PED-{SUCURSAL}-{NUMERO}`.

Cada criterio fija el valor del parámetro que no está bajo prueba (`numero` válido = `7`, `sucursal` válida = `"STGO"`) para que un solo test verifique una sola regla.

## Criterios

```
R1
Dado un número 0, -5 o 1000000
Cuando se formatea el folio con sucursal "STGO"
Entonces se lanza ArgumentOutOfRangeException
(los números 1 y 999999 son válidos y no lanzan excepción)
```

```
R2
Dado un número 45
Cuando se formatea el folio con sucursal " stgo " (espacios al inicio y al final, minúsculas)
Entonces el resultado es "PED-STGO-000045"
(con "stgo" o "  STGO" el folio también usa STGO)
```

```
R3
Dado un número 7
Cuando se formatea el folio con sucursal null, "", "   ", "S", "SANTI", "ÑUÑO", "ST1" o "ST GO"
Entonces se lanza ArgumentException o una derivada (ArgumentNullException es válida para null)
(las sucursales "CO" y "STGO" son válidas y no lanzan excepción)
```

```
R4
Dado una sucursal "STGO"
Cuando se formatea el folio con número 1, 123 o 999999
Entonces el número del folio mide siempre 6 dígitos con ceros a la izquierda: "PED-STGO-000001", "PED-STGO-000123" y "PED-STGO-999999"
```

```
R5
Dado un número 0 y una sucursal "S", ambos inválidos a la vez
Cuando se formatea el folio
Entonces se lanza ArgumentOutOfRangeException (la de numero, no la de sucursal)
```
