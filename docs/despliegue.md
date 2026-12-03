# Despliegue en AWS

- **Región:** us-east-2 (Ohio), zona us-east-2c
- **Fecha del despliegue:** 2026-11-24
- **Recursos:** `aulaviva-vpc`, `sg-aulaviva-web`, `demo-aulaviva` (t3.micro, `i-0d10aa0b56085f8b7`)
- **Estado actual:** detenida (la IP pública cambia cada vez que se enciende)

> Los nombres de la VPC y del grupo de seguridad están por confirmar contra la consola. La instancia aparece en la consola como `demo-aulaviva`.

## Arquitectura de despliegue

![Diagrama de despliegue](arquitectura/despliegue.png)

Fuente editable: [despliegue.drawio](arquitectura/despliegue.drawio). Plan de red y justificación de cada regla: [red.md](arquitectura/red.md).

La instancia está en la subred pública y ejecuta con Docker Compose tres contenedores: `proxy` (Nginx, puerto 80), `api` (Node.js, puerto 3000 sin publicar) y `db` (PostgreSQL 17, puerto 5432 sin publicar). La subred privada existe y está vacía.

## Grupo de seguridad

| Tipo | Puerto | Origen | Justificación |
|---|---|---|---|
| HTTP | 80 | 0.0.0.0/0 | Los estudiantes deben llegar a la aplicación. Es el único puerto que el proxy publica |
| SSH | 22 | IP del administrador | Solo un equipo conocido administra el servidor. Abierto a internet invitaría a ataques de fuerza bruta |
| — | 3000 | Sin regla | La API no debe existir para internet; solo el proxy llega a ella por la red `aplicacion` |
| — | 5432 | Sin regla | La base de datos no debe existir para internet; solo la API llega a ella por la red `datos` |

## Prueba de aislamiento

Todas las capturas muestran la IP de la instancia en el comando.

| Prueba | Resultado esperado | Resultado obtenido | Captura |
|---|---|---|---|
| `curl http://<IP>/api/health` | 200 OK | *(completar)* | ![](despliegue/prueba-health.png) |
| `curl <IP>:3000` | timeout | *(completar)* | ![](despliegue/prueba-3000.png) |
| `Test-NetConnection <IP> -Port 5432` | False | *(completar)* | ![](despliegue/prueba-5432.png) |

## Evidencia

- Resource map de la VPC: ![](despliegue/resource-map.png)
- `docker compose ps`: ![](despliegue/compose-ps.png)
- Instancia detenida: ![](despliegue/stopped.png)

## Costo

Precios públicos de us-east-2 consultados el 28/11/2026. Un mes tiene 730 horas. Detalle y fuentes en [costos.md](costos.md).

| Estado | Cálculo | USD/mes |
|---|---|---|
| Encendida 24 × 7 | `t3.micro` 730 × 0,0104 = 7,59 + IPv4 pública 730 × 0,005 = 3,65 + disco gp3 10 GiB × 0,08 = 0,80 | **12,04** |
| **Detenida** | Solo el disco: 10 GiB × 0,08. El cómputo no se cobra y la IP pública autoasignada se libera | **0,80** |

**Comparación con el RNF de costo (RNF-8).** El RNF-8 fija un techo de 50 USD/mes para el sistema completo en el escenario base. Este despliegue es la versión del taller (tres contenedores en una `t3.micro`) y encendido todo el mes cuesta 12,04 USD, el 24 % del techo. El sistema completo (con Redis, Prometheus, Grafana y dos API) correría en una `t3.medium` por 36,62 USD/mes, también dentro del techo. Detenida cuesta 0,80 USD/mes.

Las evidencias del taller se toman con un presupuesto de ≤ 1 USD: 12 h encendida cuestan ≈ 0,20 USD. Un mes entero detenida cuesta 0,80 USD solo por el disco.

## Verificación de reinicio y gasto

- [ ] Se encendió la instancia, se obtuvo la IP nueva y se abrió la aplicación.
- [ ] Se detuvo otra vez (estado *Detenida*, no *Terminada*). La VPC no se borró.
- [ ] Gasto acumulado de la cuenta (Billing → Bills): *(completar)* USD.
