# Plan de red

## 1. Direccionamiento

| Elemento | CIDR | Direcciones | Utilizables |
|---|---|---|---|
| VPC `aulaviva` | `10.0.0.0/16` | 65.536 | — |
| Subred pública | `10.0.1.0/24` | 256 | 251 |
| Subred privada | `10.0.2.0/24` | 256 | 251 |

AWS reserva cinco direcciones por subred: la de red, el router de la VPC, el servidor DNS, una reservada para uso futuro y la de difusión. Por eso una `/24` tiene 251 utilizables y no 254. Se usa `/24` y no la `/20` que propone el asistente porque con una instancia sobran direcciones.

> Los CIDR de las subredes son una propuesta. Hay que confirmar los que se crearon en la consola y corregir esta tabla si difieren.

## 2. Reglas del grupo de seguridad `sg-aulaviva-web`

| Sentido | Tipo | Puerto | Origen | Justificación |
|---|---|---|---|---|
| Entrada | HTTP | 80 | `0.0.0.0/0` | Los estudiantes deben llegar a la aplicación |
| Entrada | SSH | 22 | IP del administrador (*My IP*) | Solo un equipo conocido administra el servidor |
| Entrada | — | 3000 | **Sin regla** | La API no debe existir para internet |
| Entrada | — | 5432 | **Sin regla** | La base de datos no debe existir para internet |
| Salida | Todo | Todo | `0.0.0.0/0` | Descargar imágenes de Docker y actualizaciones |

## 3. Redes de Docker dentro de la instancia

| Red | `internal` | Contenedores | Sentido |
|---|---|---|---|
| `publica` | no | proxy | Única con salida a internet y con puerto publicado |
| `aplicacion` | **sí** | proxy, api | El proxy llega a la API. Sin ruta hacia afuera |
| `datos` | **sí** | api, db | Solo la API llega a la base. El proxy no comparte red con ella |

## 4. Dos barreras para la base de datos

1. **Grupo de seguridad:** no hay regla de entrada para el 5432.
2. **Docker:** el servicio `db` no tiene `ports`, así que ningún puerto del contenedor se publica en el host.

Si se quitara solo la primera, el puerto seguiría sin publicarse y nadie llegaría. Si se quitara solo la segunda, el grupo de seguridad seguiría bloqueando el 5432. Se necesita fallar en las dos para exponer la base. Esa redundancia es el argumento de este diseño.

## 5. Pruebas que lo demuestran

| Prueba | Resultado esperado |
|---|---|
| `curl -i http://IP/api/health` | `200` |
| `curl -m 5 http://IP:3000/api/health` | Agota el tiempo |
| `Test-NetConnection IP -Port 5432` | `TcpTestSucceeded : False` |
| `docker compose exec proxy nc -zv -w 3 db 5432` | Falla: el proxy no comparte red con la base |
