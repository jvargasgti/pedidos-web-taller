# Intención · Folio del pedido

## Qué

Generar el folio de un pedido con el formato `PED-{SUCURSAL}-{NUMERO}`, por ejemplo `PED-STGO-000123`.

## Por qué

El folio aparece en la factura, en el correo al cliente y en las búsquedas del portal. El cliente debe poder encontrar sus pedidos antiguos con el mismo código que figura en su factura, así que el portal nuevo tiene que generarlo exactamente igual que el sistema legado.

## Por qué R3 rechaza la Ñ

El legado guarda el código de sucursal en un campo ASCII de 4 caracteres. La Ñ (igual que las tildes) no es ASCII, así que no cabe en ese campo tal como está definido. Un folio con Ñ no se podría representar en el legado y no coincidiría con los códigos antiguos. Por eso R3 acepta solo letras de la A a la Z, de 2 a 4 caracteres.

## Fuera de alcance

Cualquier otro formato de folio u otra regla distinta de R1 a R5 del contrato (README, sección «La función del taller»).
