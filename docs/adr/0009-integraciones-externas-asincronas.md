# ADR-0009: Integraciones externas asíncronas

- **Estado:** Propuesta (no implementada en la aplicación base)
- **Fecha:** 2026-11-28

## Contexto
El dominio depende de un sistema académico (matrícula) y de un servicio de correo. Ninguno debe bloquear una inscripción ni un examen.

## Decisión
- La matrícula se carga localmente antes de la franja de examen. Durante el examen no se consulta el sistema académico en línea.
- El correo y la sincronización de notas se encolan y un trabajador los procesa con reintentos y una cola de mensajes fallidos.
- La cola se decide al implementarla: **Redis** (que ya se pide como caché en el Hito 2) o **RabbitMQ** en un contenedor.

## Alternativas descartadas
- **Llamadas síncronas:** un sistema externo lento bloquea al estudiante.
- **Colas administradas (SQS, Amazon MQ):** costo por hora y dependencia de servicios que empujan el total por encima del techo del RNF-8 (ADR-0010).

## Consecuencias
- (+) La caída del correo o del sistema académico no afecta la inscripción.
- (-) Consistencia eventual: las notas y correos pueden llegar tarde.
- (-) Un contenedor más en una `t3.micro` de 1 GiB.
- (-) Hay que monitorear el tamaño de la cola y los mensajes fallidos.

## RNF que la justifica
RNF-1 (disponibilidad en el pico) y RNF-2 (latencia).

## Evento que obligaría a revertirla
Si el sistema académico ofrece una API estable con p95 < 100 ms y el cliente acepta la dependencia síncrona, o si la cola no cabe en la memoria de la instancia.
