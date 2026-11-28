# ADR-0001: Docker Compose en una instancia EC2

- **Estado:** Aceptada
- **Fecha:** 2026-11-28

## Contexto
El grupo debe desplegar, aislar y operar la aplicación en AWS con un presupuesto de 1 USD. El paquete base del curso ya trae un `docker-compose.yml` que describe el despliegue completo. El objetivo del curso es la arquitectura, no la programación.

## Decisión
Ejecutar la aplicación con Docker Compose en una instancia EC2 `t3.micro` (Ubuntu 24.04) dentro de una VPC propia. El mismo `docker-compose.yml` corre en el portátil y en la nube; solo cambia el `.env` (`PUERTO_WEB=8080` local, `80` en EC2). Docker se instala con `infra/nube/user-data.sh` en el primer arranque.

## Alternativas descartadas
- **ECS Fargate + ALB + RDS + ElastiCache + SQS:** es la arquitectura habitual de producción, pero el balanceador y la base administrada cobran por hora aunque no haya tráfico y no caben en 1 USD si se dejan encendidos más de unas pocas horas. Esta fue la dirección de la primera versión de estos documentos y se abandonó al revisar el paquete real.
- **Kubernetes (EKS):** costo fijo y complejidad que no se justifican con tres contenedores.

## Consecuencias
- (+) Reproducible: el entorno completo sale de un archivo.
- (+) Costo del orden de centavos si la instancia se detiene al terminar.
- (-) Una sola instancia es un punto único de falla: no hay alta disponibilidad entre zonas.
- (-) Escalar significa más contenedores en la misma máquina, limitados por una `t3.micro`.
- (-) Hay que operar a mano el sistema operativo, Docker y los respaldos.
