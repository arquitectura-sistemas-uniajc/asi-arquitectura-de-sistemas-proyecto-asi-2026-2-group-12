# ADR-0006: Escalado programado para el pico conocido

- **Estado:** Propuesta (por validar con la prueba de carga del Hito 3)
- **Fecha:** 2026-11-28

## Contexto
El pico es de 4 h semanales de 168 (≈ 2,4 %), en franjas conocidas. Según `costos.md`, una `t3.medium` encendida todo el mes cuesta 36,62 USD con todo el sistema; encendida solo en las franjas, con 30 min de margen (26 h al mes), cuesta 3,81 USD. En el escenario alto la diferencia es de 251,79 a 13,98 USD.

## Decisión
- **Capacidad:** más réplicas de la API con `docker compose up -d --scale api=N` antes de la franja, y menos después. Tras escalar se recarga Nginx (`nginx -s reload`) para que vea las nuevas direcciones. Base: 2 API (1 por capacidad y 1 por disponibilidad). Alto: 6 API.
- **Encendido:** la instancia se enciende antes de la franja y se detiene después, con una tarea programada (por ejemplo, Amazon EventBridge Scheduler) o a mano mientras el grupo no la automatice. Solo se aplica si el cliente acepta que la plataforma esté apagada fuera de las franjas (pregunta 2 de la hoja de estimación).
- El número de réplicas y el costo real se miden con k6 en el Hito 3 antes de darlos por buenos.

## Alternativas descartadas
- **Solo reactivo:** tarda minutos en responder y los estudiantes entran en el mismo minuto.
- **Capacidad pico permanente 24 × 7:** paga las 168 h por un uso de 4 h. Cabe en el techo de 50 USD en el escenario base (36,62 USD), pero no en el alto (251,79 USD).

## Consecuencias
- (+) Ahorro de ≈ 90 % (base) a ≈ 94 % (alto) frente a 24 × 7.
- (+) La capacidad está lista antes de que llegue la carga.
- (-) Fuera de las franjas la plataforma está apagada. El contexto acepta que casi nadie sufre esa caída, pero hay que decirlo en la sustentación.
- (-) Si cambia el horario del examen, hay que cambiar la programación.
- (-) Las réplicas comparten los vCPU de una sola máquina: el escalado dentro de una instancia tiene techo y obliga a cambiar el tamaño de la instancia en el escenario alto.

## RNF que la justifica
RNF-8 (costo) y RNF-3 (escalabilidad).

## Evento que obligaría a revertirla
Si el cliente exige la plataforma disponible 24 × 7 (pregunta 2), o si k6 muestra que las réplicas en una sola máquina no alcanzan: se deja la capacidad pico permanente o se agrega una segunda instancia.
