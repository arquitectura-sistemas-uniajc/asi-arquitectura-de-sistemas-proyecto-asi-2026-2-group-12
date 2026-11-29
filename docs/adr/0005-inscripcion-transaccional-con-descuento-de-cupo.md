# ADR-0005: Inscripción transaccional con descuento de cupo

- **Estado:** Aceptada, con una limitación por resolver
- **Fecha:** 2026-11-28

## Contexto
Reto del proyecto: una inscripción confirmada nunca debe perderse, y un cupo no puede venderse dos veces cuando muchos estudiantes entran a la vez.

## Decisión
`POST /api/registros` ejecuta en una transacción: `BEGIN`, `UPDATE items SET cantidad = cantidad - 1 WHERE id = $1 AND cantidad > 0`, `INSERT INTO registros` y `COMMIT`. Si el `UPDATE` no afecta ninguna fila, se hace `ROLLBACK` y se responde `409`. Solo se responde `201` después del `COMMIT`. El `CHECK (cantidad >= 0)` de la base es la última barrera.

## Alternativas descartadas
- **Leer el cupo y luego descontarlo en dos pasos:** dos peticiones simultáneas leerían el mismo valor y venderían el mismo cupo.
- **Confirmar y escribir después, o escribir en una cola:** una confirmación podría perderse antes de persistirse.

## Consecuencias
- (+) No se sobrevenden cupos, aunque haya concurrencia.
- (+) Si la API cae antes del `COMMIT`, no queda nada a medias.
- (-) **Limitación:** la petición no lleva identificador. Si la API cae después del `COMMIT` y antes de responder, el estudiante reintenta y se **crea una segunda inscripción y se descuenta otro cupo**.
- (-) Corrección propuesta: el cliente genera un identificador por inscripción y la tabla `registros` lo guarda con `UNIQUE`; el reintento responde `200` sin duplicar. Alternativa más simple: `UNIQUE (item_id, persona)`.
- (-) La latencia de la respuesta incluye la escritura en la base.

## RNF que la justifica
RNF-6 (RPO ≤ 5 min: una inscripción confirmada no se pierde) y RNF-2 (p95 < 500 ms).

## Evento que obligaría a revertirla
Si el p95 de `POST /api/registros` supera 500 ms por la transacción, o si el sistema pasa a recibir respuestas de examen: se añade un identificador de solicitud único y, de ser necesario, una cola.
