# Evidencia de despliegue en AWS

Región us-east-2 · instancia `t3.micro` · Docker Compose. Las imágenes van en `docs/despliegue/`.

| Evidencia | Archivo | Qué debe verse |
|---|---|---|
| Mapa de recursos de la VPC | `despliegue/resource-map.png` | VPC, subred pública, subred privada, Internet Gateway y tablas de rutas |
| Contenedores | `despliegue/compose-ps.png` | `proxy`, `api` y `db`; `api` y `db` en `(healthy)`; solo `proxy` con puerto publicado |
| Salud por el proxy | `despliegue/prueba-health.png` | `curl http://IP/api/health` con `200` y la IP visible |
| API sin acceso directo | `despliegue/prueba-3000.png` | `curl IP:3000` agota el tiempo |
| Base sin acceso | `despliegue/prueba-5432.png` | `Test-NetConnection IP -Port 5432` con `TcpTestSucceeded : False` |
| Instancia detenida | `despliegue/stopped.png` | Estado `Detenida` (no terminada) |

## Reglas del grupo de seguridad

Ver la tabla con la justificación de cada regla en [arquitectura/red.md](arquitectura/red.md).

## Costo de la sesión

| Concepto | Valor |
|---|---|
| Horas encendida | (completar) |
| Costo estimado | (completar) |
| Instancia al terminar | Detenida / terminada (completar) |
