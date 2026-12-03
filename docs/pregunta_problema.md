# Preguntas problema de AulaViva

Cada respuesta indica si ya existe en el sistema o es una decisión de diseño pendiente.

## 1. ¿Qué pasa si el sistema académico se demora o el correo se cae?

**Estado: diseño. La aplicación base no llama a ninguno de los dos.**

Si fueran llamadas síncronas, un sistema externo lento bloquearía las inscripciones. La decisión es separar lo que el estudiante espera de lo que ocurre en segundo plano:

| Síncrono (el estudiante espera) | Asíncrono (en segundo plano) |
|---|---|
| Descontar el cupo y guardar la inscripción en PostgreSQL | Correo de confirmación |
| Validar la matrícula contra datos ya cargados localmente | Sincronización de notas con el sistema académico |

La matrícula se carga antes de la franja de examen y durante el examen no se consulta en línea. El correo se encola y se reintenta. La cola puede ser Redis (listas) o un contenedor de RabbitMQ; se decide cuando se implemente (ver ADR-0009).

## 2. ¿El material pesado va en la base de datos o en almacenamiento de objetos?

**Estado: decisión de diseño, no implementada.**

En almacenamiento de objetos. En PostgreSQL solo viviría la referencia. Los archivos pesados inflan la base y los respaldos, y las descargas competirían con las conexiones que necesitan las inscripciones durante el pico. Con el presupuesto de 1 USD, el almacenamiento de objetos sería Amazon S3 (cobro por uso, pocos centavos) o un directorio en un volumen del servidor si no se llega a implementar.

## 3. ¿Escalado programado o reactivo? ¿Cuál sirve para un pico conocido?

**Estado: decisión de diseño, pendiente de medir.**

Programado. El pico es predecible: 4 h de 168 (≈2,4 %). El escalado reactivo tarda minutos y todos los estudiantes entran en el mismo minuto. Se sube la capacidad antes de la franja (más réplicas de la API y la instancia encendida) y se baja después. Cálculo de costo en `rnf.md`, sección 3. Ver ADR-0006.

## 4. Si la API cae justo cuando un estudiante envía su inscripción, ¿qué pasa?

**Estado: parcialmente implementado.**

Lo que ya hace el sistema:
- La inscripción se escribe en una transacción (`BEGIN`, descontar cupo, insertar, `COMMIT`). La API responde `201` solo después del `COMMIT`.
- Si la API cae antes del `COMMIT`, PostgreSQL deshace todo: no queda un cupo descontado sin inscripción.
- Si la API cae después del `COMMIT` pero antes de responder, la inscripción existe aunque el estudiante no lo sepa.

Lo que falta: en ese último caso, si el estudiante reintenta, **se crea una segunda inscripción y se descuenta otro cupo**, porque la petición no lleva un identificador que permita reconocer el reintento. La corrección está descrita en el ADR-0005. Mientras no se implemente, esta pregunta se responde con esa limitación dicha de frente.

Con una sola instancia de la API, mientras esté caída el sistema no responde. Con dos instancias detrás de Nginx, la otra atiende (requisito del Hito 2).
