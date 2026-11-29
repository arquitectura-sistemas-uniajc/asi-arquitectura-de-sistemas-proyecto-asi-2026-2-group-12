# C4 Nivel 2: Contenedores

```mermaid
flowchart TB
    est(["Estudiante<br/>[Persona]"])

    subgraph aulaviva["AulaViva [Sistema]"]
        direction TB
        proxy["Proxy<br/>[Nginx 1.27]<br/>Único punto de entrada.<br/>Reenvía /api/ y sirve la página"]
        web["Frontend<br/>[HTML, CSS y JavaScript estáticos]<br/>Cliente web, separado de la API"]
        api["API<br/>[Node.js 24 + Express 5]<br/>Evaluaciones, inscripciones<br/>y salud"]
        db[("Base de datos<br/>[PostgreSQL 17]<br/>Evaluaciones e inscripciones")]
        redis[("Caché<br/>[Redis]<br/>PLANIFICADO")]
        obs["Observabilidad<br/>[Prometheus + Grafana]<br/>PLANIFICADO"]
    end

    est -->|"HTTP :80 · páginas y JSON"| proxy
    proxy -->|"HTTP · archivos estáticos"| web
    proxy -->|"HTTP :3000 · JSON de /api/"| api
    api -->|"SQL · TCP :5432"| db
    api -.->|"RESP · TCP :6379<br/>lecturas frecuentes"| redis
    obs -.->|"HTTP · scrape de /metrics"| api

    classDef plan stroke-dasharray: 5 5
    class redis,obs plan
```

| Contenedor | Tecnología | Puerto al exterior |
|---|---|---|
| Proxy | Nginx 1.27 | **Sí**: el único. Puerto 80 en producción |
| API | Node.js 24 + Express 5 | No |
| Base de datos | PostgreSQL 17 | No |

Los contenedores punteados no existen todavía; son requisitos de los siguientes hitos. El despliegue sobre la instancia y las redes de contenedores se muestran en [despliegue.md](despliegue.md) y [red.md](red.md), no aquí.
