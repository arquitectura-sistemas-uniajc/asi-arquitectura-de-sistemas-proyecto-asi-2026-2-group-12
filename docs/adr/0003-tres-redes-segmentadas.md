# ADR-0003: Tres redes segmentadas

- **Estado:** Aceptada
- **Fecha:** 2026-11-28

## Contexto
La base de datos no debe ser alcanzable desde fuera y hay que demostrarlo. Las tres capas del sistema equivalen a las tres capas de subredes de una VPC.

## Decisión
Tres redes de Compose:

| Red | `internal` | Contenedores |
|---|---|---|
| `publica` | no | proxy |
| `aplicacion` | sí | proxy, api |
| `datos` | sí | api, db |

El proxy y la base no comparten red. `api` y `db` no tienen `ports`.

## Alternativas descartadas
- **Una sola red:** un proxy comprometido llegaría a la base.
- **Publicar el 5432 para administrar la base:** contradice el requisito; se administra con `docker compose exec`.

## Consecuencias
- (+) El proxy no puede hablar con la base de datos.
- (+) La API no tiene salida a internet, lo que reduce el daño si se compromete.
- (-) La API tampoco puede descargar nada de internet.
- (-) Depurar exige entrar a los contenedores.
- (-) Es aislamiento lógico dentro de una máquina: no sustituye al grupo de seguridad (ADR-0007).
