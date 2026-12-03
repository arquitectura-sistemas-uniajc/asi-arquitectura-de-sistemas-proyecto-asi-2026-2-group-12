# ADR-0001: Docker Compose en una instancia EC2

- **Estado:** Aceptada
- **Fecha:** 2026-11-28

## Contexto
El grupo debe desplegar, aislar y operar la aplicación en AWS con créditos limitados del plan gratuito (el taller se ejecuta con ≤ 1 USD) y un techo de costo mensual de 50 USD para el sistema completo (RNF-8). El paquete base del curso ya trae un `docker-compose.yml` que describe el despliegue completo. El objetivo del curso es la arquitectura, no la programación.

## Decisión
Ejecutar la aplicación con Docker Compose en una instancia EC2 `t3.micro` (Ubuntu 24.04) dentro de una VPC propia. El mismo `docker-compose.yml` corre en el portátil y en la nube; solo cambia el `.env` (`PUERTO_WEB=8080` local, `80` en EC2). Docker se instala con `infra/nube/user-data.sh` en el primer arranque.

## Alternativas descartadas
- **ECS Fargate + ALB + RDS + ElastiCache:** es la arquitectura habitual de producción, pero cuesta ≈ 102,51 USD/mes en el escenario base frente a 36,62 USD de una sola instancia, y supera el techo de 50 USD (ver `costos.md` y ADR-0010). Esta fue la dirección de la primera versión de estos documentos y se abandonó al revisar el paquete real.
- **Kubernetes (EKS):** costo fijo y complejidad que no se justifican con tres contenedores.

## Consecuencias
- (+) Reproducible: el entorno completo sale de un archivo.
- (+) Costo del taller del orden de centavos; sistema completo ≈ 36,62 USD/mes, o ≈ 3,81 USD con encendido programado.
- (-) Una sola instancia es un punto único de falla: no hay alta disponibilidad entre zonas.
- (-) Escalar significa más contenedores en la misma máquina, limitados por una `t3.micro`.
- (-) Hay que operar a mano el sistema operativo, Docker y los respaldos.

## RNF que la justifica
RNF-8 (costo ≤ 50 USD/mes) y RNF-4 (un solo puerto expuesto).

## Evento que obligaría a revertirla
Si el cliente exige disponibilidad frente a la caída de la máquina o de la zona, o si el escenario alto supera el techo de costo: se pasa a servicios gestionados (ADR-0010).
