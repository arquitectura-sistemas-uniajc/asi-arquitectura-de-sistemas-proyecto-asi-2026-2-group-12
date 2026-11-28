# ADR-0006: Escalado programado para el pico conocido

- **Estado:** Propuesta (por validar con la prueba de carga del Hito 3)
- **Fecha:** 2026-11-28

## Contexto
El pico es de 4 h semanales de 168 (≈2,4 %), en franjas conocidas. Una instancia `t3.micro` encendida todo el mes cuesta ≈10,80 USD según los costos de referencia del MANUAL, diez veces el presupuesto del grupo. Encendida solo en las franjas, con 30 min de margen, son ≈26 h y ≈0,39 USD (ver `rnf.md`).

## Decisión
- **Capacidad:** más réplicas de la API con `docker compose up -d --scale api=N` antes de la franja, y menos después. Tras escalar se recarga Nginx (`nginx -s reload`) para que vea las nuevas direcciones.
- **Encendido:** la instancia se enciende antes de la franja y se detiene después, con una tarea programada (por ejemplo, Amazon EventBridge Scheduler) o a mano mientras el grupo no la automatice.
- El número de réplicas y el costo real se miden con k6 en el Hito 3 antes de darlos por buenos.

## Alternativas descartadas
- **Solo reactivo:** tarda minutos en responder y los estudiantes entran en el mismo minuto.
- **Capacidad pico permanente:** paga las 168 h por un uso de 4 h y no cabe en el presupuesto.

## Consecuencias
- (+) El costo cabe en el presupuesto.
- (+) La capacidad está lista antes de que llegue la carga.
- (-) Fuera de las franjas la plataforma está apagada. El contexto acepta que casi nadie sufre esa caída, pero hay que decirlo en la sustentación.
- (-) Si cambia el horario del examen, hay que cambiar la programación.
- (-) Un `t3.micro` tiene techo: las réplicas comparten sus 2 vCPU y 1 GiB, así que el escalado dentro de una máquina es limitado.
