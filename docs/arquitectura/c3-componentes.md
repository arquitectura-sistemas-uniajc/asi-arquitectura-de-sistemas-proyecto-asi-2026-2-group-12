# C4 Nivel 3: Componentes de la API

Contenedor detallado: **API** (`src/api/src`, Node.js + Express).

```mermaid
flowchart TB
    nginx["Proxy Nginx<br/>reenvía /api/"]

    subgraph api["Contenedor: API (Express)"]
        salud["Ruta de salud<br/>GET /health<br/>GET /api/health"]
        info["Ruta de información<br/>GET /api/info"]
        lect["Rutas de lectura<br/>GET /api/items<br/>GET /api/resumen<br/>GET /api/registros"]
        insc["Ruta de inscripción<br/>POST /api/registros<br/>Validación y transacción"]
        dom["Reglas del dominio<br/>dominio.json<br/>textos y modo de la acción"]
        pool["Módulo de conexión<br/>db.js · pool de pg<br/>DATABASE_URL por entorno"]
    end

    pg[("PostgreSQL<br/>tablas items y registros")]

    nginx --> salud
    nginx --> info
    nginx --> lect
    nginx --> insc
    info --> dom
    insc --> dom
    salud --> pool
    lect --> pool
    insc --> pool
    pool --> pg
```

| Componente | Responsabilidad | Decisión |
|---|---|---|
| Ruta de salud | `SELECT 1` contra la base. Responde `200` con el nombre del contenedor o `503`. La usan el `HEALTHCHECK` del Dockerfile y el `depends_on` de Compose | ADR-0001 |
| Ruta de información | Entrega `dominio.json` para que el frontend se dibuje con los textos de AulaViva | — |
| Rutas de lectura | Catálogo de evaluaciones, totales y últimas 15 inscripciones. Candidatas a caché | ADR-0004 |
| Ruta de inscripción | Valida entrada, y en una transacción descuenta un cupo (`cantidad > 0`) e inserta el registro. `201` solo tras `COMMIT` | ADR-0005 |
| Módulo de conexión | Pool de `pg`. La cadena de conexión viene de una variable de entorno | ADR-0008 |
