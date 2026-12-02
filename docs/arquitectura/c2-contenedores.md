# C4 Nivel 2: Contenedores

![C4 nivel 2: contenedores](c2-contenedores.png)

Fuente editable: [`c2-contenedores.drawio`](c2-contenedores.drawio) (abrir en [diagrams.net](https://app.diagrams.net)).

| Contenedor | Tecnología | Puerto al exterior |
|---|---|---|
| Proxy | Nginx 1.27 | **Sí**: el único. Puerto 80 en producción |
| API | Node.js 24 + Express 5 | No |
| Base de datos | PostgreSQL 17 | No |

Los contenedores punteados no existen todavía; son requisitos de los siguientes hitos. El despliegue sobre la instancia y las redes de contenedores se muestran en [despliegue.md](despliegue.md) y [red.md](red.md), no aquí.
