# C4 Nivel 3: Componentes de la API

Contenedor detallado: **API** (`src/api/src`, Node.js + Express).

![C4 nivel 3: componentes de la API](c3-componentes.png)

Fuente editable: [`c3-componentes.drawio`](c3-componentes.drawio) (abrir en [diagrams.net](https://app.diagrams.net)).

| Componente | Responsabilidad | Decisión |
|---|---|---|
| Ruta de salud | `SELECT 1` contra la base. Responde `200` con el nombre del contenedor o `503`. La usan el `HEALTHCHECK` del Dockerfile y el `depends_on` de Compose | ADR-0001 |
| Ruta de información | Entrega `dominio.json` para que el frontend se dibuje con los textos de AulaViva | — |
| Rutas de lectura | Catálogo de evaluaciones, totales y últimas 15 inscripciones. Candidatas a caché | ADR-0004 |
| Ruta de inscripción | Valida entrada, y en una transacción descuenta un cupo (`cantidad > 0`) e inserta el registro. `201` solo tras `COMMIT` | ADR-0005 |
| Módulo de conexión | Pool de `pg`. La cadena de conexión viene de una variable de entorno | ADR-0008 |
