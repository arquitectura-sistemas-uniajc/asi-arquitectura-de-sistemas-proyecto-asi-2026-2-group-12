# Requerimientos funcionales

## 1. Alcance

AulaViva publica evaluaciones en línea con cupo limitado. La aplicación es deliberadamente mínima: la prioridad es la arquitectura. Este documento describe lo que la aplicación hace **hoy**; lo que aún no existe está en la sección 5.

## 2. Usuarios

| Rol | Uso actual |
|---|---|
| Estudiante | Consulta evaluaciones y se inscribe. No hay inicio de sesión: la persona escribe su nombre en el formulario |
| Docente, coordinador académico | Roles del dominio (ver `contexto.md`). Sin funciones propias en la aplicación base |

## 3. Requerimientos funcionales implementados

| ID | Requerimiento | Endpoint |
|---|---|---|
| RF-01 | Listar las evaluaciones con su horario, asignatura y cupos libres | `GET /api/items` |
| RF-02 | Inscribirse en una evaluación. Descuenta un cupo y guarda la inscripción en una sola transacción; si no quedan cupos responde 409 | `POST /api/registros` |
| RF-03 | Consultar los totales: número de evaluaciones, cupos libres e inscripciones | `GET /api/resumen` |
| RF-04 | Consultar las últimas 15 inscripciones | `GET /api/registros` |
| RF-05 | Entregar los textos del dominio para que el frontend se dibuje solo | `GET /api/info` |
| RF-06 | Informar la salud de la API y de su conexión con la base | `GET /api/health` |

## 4. Restricciones

- La API expone pocos endpoints; no se agregan funciones para sobrecargar la aplicación.
- Solo Nginx publica un puerto. La API y la base de datos no son alcanzables desde fuera.
- La configuración llega por variables de entorno; el `.env` no se sube al repositorio.
- **Pico conocido:** 4 h semanales de las 168 (≈2,4 %). No se paga capacidad alta las 168 h.
- **Durabilidad:** una inscripción confirmada al estudiante nunca se pierde.

## 5. Fuera de la aplicación base (diseño o hitos posteriores)

| Elemento | Estado |
|---|---|
| Material del curso (subida y descarga) | No implementado |
| Presentar examen con temporizador y registrar respuestas | No implementado |
| Autenticación | No implementado |
| Validar matrícula con el sistema académico y enviar correo | Diseño en `pregunta_problema.md` |
| Caché Redis, `/metrics`, Prometheus y Grafana | Hitos 2 y 3 |
