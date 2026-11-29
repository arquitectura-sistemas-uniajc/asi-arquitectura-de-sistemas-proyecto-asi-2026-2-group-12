# AulaViva · Plataforma educativa con evaluaciones en línea

**Arquitectura de Sistemas · UNIAJC · Grupo 1**
Integrantes:
- Alexander Baos · GitHub: `abm-uniajc`
- Jhon Zamora · GitHub: `JhonZamora02`
- Manuel Luna · GitHub: `ManuelBeltranLuna`

> Cada evaluación con su cupo, sin caídas el día del parcial.

## Qué es

Aplicación base (frontend, API y base de datos) que el grupo **ejecuta, segmenta en red, despliega en AWS y defiende**. El trabajo evaluado es la arquitectura, no la cantidad de código.

## Arquitectura candidata

Un navegador entra por **Nginx**, el único componente con puerto publicado. Nginx sirve el frontend estático y reenvía `/api/` a una **API Node.js + Express** que vive en una red interna sin puertos publicados. La API escribe en **PostgreSQL 17**, que vive en otra red interna y guarda sus datos en un volumen. Las tres capas se separan con tres redes de Docker Compose (`publica`, `aplicacion`, `datos`), el equivalente a las tres capas de subredes de una VPC.

En AWS corre en **una instancia EC2 `t3.micro` dentro de una VPC propia**, con un grupo de seguridad que solo abre HTTP (80) y SSH desde la IP del administrador. El mismo `docker-compose.yml` sirve en el portátil y en la nube.

El reto del proyecto es un **pico conocido de 4 h semanales de las 168 h**: se dimensiona para ese pico sin pagar capacidad alta toda la semana, y una inscripción confirmada nunca se pierde (ver ADR-0005 y ADR-0006).

## Cómo ejecutarlo

```bash
cp .env.example .env        # cambie DB_PASSWORD
docker compose up -d --build
docker compose ps           # api y db en (healthy)
```

Abra http://localhost:8080. En EC2 se usa `PUERTO_WEB=80`. Guía completa: [MANUAL.md](MANUAL.md).

## Documentación

| Documento | Contenido |
|---|---|
| [Contexto](docs/contexto.md) | El problema, quién lo sufre y qué pasa si el sistema cae |
| [Requerimientos funcionales](docs/requerimientos.md) | Lo que hace la aplicación hoy |
| [Requerimientos no funcionales](docs/rnf.md) | Ocho RNF cuantificados |
| [Hoja de estimación](docs/hoja-de-estimacion.docx) · [Costos](docs/costos.md) | Cálculo de carga, almacenamiento y costo mensual del sistema completo en AWS |
| [Preguntas problema](docs/pregunta_problema.md) | Decisiones de diseño del dominio |
| [C1 Contexto](docs/arquitectura/c1-contexto.md) · [C2 Contenedores](docs/arquitectura/c2-contenedores.md) · [C3 Componentes](docs/arquitectura/c3-componentes.md) | Diagramas C4 |
| [Diagrama de despliegue](docs/arquitectura/despliegue.md) · [Red](docs/arquitectura/red.md) | VPC, subredes, grupo de seguridad y redes de Docker |
| [ADR](docs/adr/) | Registros de decisión |
| [Evidencia de despliegue](docs/despliegue.md) | Capturas del taller en AWS |

## Estructura

```
docker-compose.yml   .env.example   MANUAL.md
src/web/   frontend estático
src/api/   API Node.js + Express (Dockerfile multi-stage, usuario no root)
src/db/    init.sql
infra/nginx/nginx.conf   infra/nube/user-data.sh
docs/      documentación y evidencias
```
