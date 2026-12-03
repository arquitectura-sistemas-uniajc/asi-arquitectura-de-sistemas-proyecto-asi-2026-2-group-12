# ADR-0008: Secretos fuera del repositorio y contenedores sin root

- **Estado:** Aceptada, parcial
- **Fecha:** 2026-11-28

## Contexto
El enunciado exige secretos fuera del repositorio, contenedores sin usuario root, imagen escaneada, autenticación y cifrado en tránsito.

## Decisión
- `DB_PASSWORD` y `PUERTO_WEB` viven en `.env`, que está en `.gitignore`. El repositorio solo trae `.env.example`. Compose falla con un mensaje claro si `DB_PASSWORD` no está definida.
- La API corre como `app`, un usuario sin privilegios, en una imagen multi-stage de Node Alpine con `NODE_ENV=production` y `HEALTHCHECK`.
- `DATABASE_URL` llega por variable de entorno, así que la misma imagen sirve en local y en la nube.

## Pendiente
| Requisito | Estado |
|---|---|
| Imagen escaneada | Falta (por ejemplo, Trivy en el pipeline) |
| Cifrado en tránsito | Falta: Nginx solo escucha en el 80 |
| Autenticación | Falta |
| `.gitignore` con `*.pem` y `node_modules/` | Falta |

## Alternativas descartadas
- **Contraseñas dentro de `docker-compose.yml`:** quedan en Git.
- **Gestor de secretos (AWS Secrets Manager):** correcto en producción, pero cobra por secreto.

## Consecuencias
- (+) Ningún secreto en el historial de Git.
- (-) El `.env` en texto plano sigue siendo débil: en EC2 cualquiera con acceso SSH lo lee.
- (-) Cada integrante y cada servidor crea su propio `.env`.
- (-) Un `.env` o una llave `.pem` subidos por error quedan en el historial aunque se borren.

## RNF que la justifica
RNF-5 (0 secretos en el repositorio y 0 contenedores con root).

## Evento que obligaría a revertirla
Si se sube un secreto al repositorio o el repositorio se hace público: se rota la clave y se pasa a un gestor de secretos.
