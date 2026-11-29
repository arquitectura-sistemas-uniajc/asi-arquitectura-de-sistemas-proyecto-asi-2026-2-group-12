# ADR-0010: Una instancia frente a servicios gestionados

- **Estado:** Aceptada
- **Fecha:** 2026-11-28

## Contexto
El RNF-8 fija un techo de 50 USD/mes para el sistema completo en el escenario base. La hoja de estimación comparó dos opciones en us-east-2 (detalle en `costos.md`):

| | Opción A: todo en una instancia | Opción B: servicios gestionados |
|---|---|---|
| Composición | EC2 `t3.medium` con Docker Compose | ALB, Fargate, RDS, ElastiCache y CloudWatch |
| Mensual (24 × 7) | 36,62 USD | ≈ 102,51 USD |
| Anual | 439 USD | ≈ 1.230 USD |

La opción B no cabe en el techo ni en los 100 USD de crédito del curso. Según la hoja, si no cabe se cambia la arquitectura o el requerimiento, con un ADR.

## Decisión
Se mantiene la **opción A** y se deja el techo de 50 USD. El sistema completo corre en una sola instancia, como en el paquete base, y se enciende solo en las franjas si el cliente lo acepta (ADR-0006).

## Alternativas descartadas
- **Opción B:** cumple mejor la disponibilidad, pero cuesta casi el triple.
- **Subir el techo a 110 USD:** cambiaría el requerimiento solo para acomodar una arquitectura que el curso no pide.

## Consecuencias
- (+) El costo cabe en el techo y en el crédito del curso.
- (+) El mismo `docker-compose.yml` sirve en el portátil y en la nube.
- (-) Una sola máquina y una sola zona: la caída de la instancia deja el sistema fuera hasta restaurar. Dos instancias de la API cubren la caída de un contenedor, no la de la máquina.
- (-) El RNF-1 (99,5 % en el pico) se cumple frente a fallas de contenedor, pero no frente a fallas de la máquina o de la zona.
- (-) Si el cliente exige alta disponibilidad real, hay que reabrir este ADR: el cálculo de la opción B y su costo ya están hechos.

## RNF que la justifica
RNF-8 (costo ≤ 50 USD/mes).

## Evento que obligaría a revertirla
Si el cliente sube el techo a 110 USD o más, o exige alta disponibilidad frente a la falla de una zona: se adopta la opción B, cuyo cálculo ya está en `costos.md`.
