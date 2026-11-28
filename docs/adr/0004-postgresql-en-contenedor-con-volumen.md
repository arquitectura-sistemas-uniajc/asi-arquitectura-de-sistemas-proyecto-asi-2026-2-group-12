# ADR-0004: PostgreSQL en contenedor con volumen persistente

- **Estado:** Aceptada
- **Fecha:** 2026-11-28

## Contexto
Las inscripciones y los cupos exigen integridad transaccional. El enunciado pide PostgreSQL en contenedor, con volumen persistente y respaldo restaurado y verificado.

## Decisión
`postgres:17-alpine` con el volumen nombrado `datos`. El esquema sale de `src/db/init.sql`, que solo corre con el volumen vacío. Restricción `CHECK (cantidad >= 0)` sobre los cupos. Contraseña desde `DB_PASSWORD` en `.env`. `healthcheck` con `pg_isready`; la API espera a que la base esté sana.

## Alternativas descartadas
- **Amazon RDS:** costo fijo por hora fuera del presupuesto (ADR-0001).
- **Base NoSQL:** el modelo es relacional y el descuento de cupo necesita transacciones.

## Consecuencias
- (+) Los datos sobreviven a recrear el contenedor.
- (+) Esquema reproducible desde código.
- (-) Cambiar `init.sql` no cambia una base existente: hace falta migración o `docker compose down -v`, que **borra los datos**.
- (-) Si cambia `DB_PASSWORD` después del primer arranque, la API queda `unhealthy`.
- (-) Sin respaldo automático: el respaldo con `pg_dump` y su restauración verificada están pendientes.
