# Plan de red

## 1. Diagrama

![Plan de red de la VPC](red.png)

Fuente editable: [`red.drawio`](red.drawio) (abrir en [diagrams.net](https://app.diagrams.net)).

La ruta `0.0.0.0/0 → Internet Gateway` es lo único que distingue una subred pública de una privada. La subred privada no la tiene.

## 2. Direccionamiento (a partir de `ipcider.txt`)

El número de direcciones de un bloque es 2^(32 − prefijo). Con los prefijos que calcularon en `ipcider.txt`:

| Prefijo | Cálculo | Direcciones | Utilizables en AWS (−5) | Uso aquí |
|---|---|---|---|---|
| `/8` | 2^24 | 16.777.216 | — | Referencia, es el bloque `10.0.0.0/8` completo |
| `/16` | 2^16 | 65.536 | — | **VPC `10.0.0.0/16`** |
| `/20` | 2^12 | 4.096 | 4.091 | Tamaño que propone el asistente de la VPC |
| `/24` | 2^8 | 256 | 251 | **Subredes pública y privada** |
| `/28` | 2^4 | 16 | 11 | La subred más pequeña posible en AWS |

### Plan de subredes

| Subred | CIDR | Rango | Estado |
|---|---|---|---|
| Pública | `10.0.1.0/24` | `10.0.1.0` – `10.0.1.255` | Se crea. Aloja la instancia |
| Privada | `10.0.2.0/24` | `10.0.2.0` – `10.0.2.255` | Se crea. Vacía |
| Reservadas | `10.0.3.0/24`, `10.0.4.0/24` | — | No se crean. Quedan para una segunda zona de disponibilidad |
| Libre | resto de `10.0.0.0/16` | — | Crecimiento |

Se usa `/24` y no la `/20` del asistente porque una instancia no necesita 4.091 direcciones. Usar bloques pequeños deja espacio en la VPC para crecer sin solapar.

### Las 5 direcciones que AWS reserva en cada subred

Ejemplo con `10.0.1.0/24`:

| Dirección | Para qué |
|---|---|
| `10.0.1.0` | Dirección de red |
| `10.0.1.1` | Router de la VPC |
| `10.0.1.2` | Servidor DNS |
| `10.0.1.3` | Reservada para uso futuro |
| `10.0.1.255` | Difusión (broadcast). AWS no la permite, pero la reserva |

Por eso una `/24` da 251 utilizables y no 254: 256 − 5 = 251. La instancia recibe una dirección privada del rango `10.0.1.4` – `10.0.1.254`.

> En `ipcider.txt` la quinta dirección aparece como "5ta broadcast". Es la **última** de la subred (`.255`), no la quinta contando desde el inicio.

> `ipcider.txt` también usa `10.1.14.10/16`, que pertenece a la red `10.1.0.0/16`. La VPC del MANUAL es `10.0.0.0/16`. Los CIDR de las subredes (`10.0.1.0/24` y `10.0.2.0/24`) se confirmaron en la consola al crear la VPC `vpc-0581f95a3891a182b`.

## 3. Reglas del grupo de seguridad `aulaviva-web`

| Sentido | Tipo | Puerto | Origen | Justificación |
|---|---|---|---|---|
| Entrada | HTTP | 80 | `0.0.0.0/0` | Los estudiantes deben llegar a la aplicación |
| Entrada | SSH | 22 | IP del administrador (*My IP*) | Solo un equipo conocido administra el servidor |
| Entrada | — | 3000 | **Sin regla** | La API no debe existir para internet |
| Entrada | — | 5432 | **Sin regla** | La base de datos no debe existir para internet |
| Salida | Todo | Todo | `0.0.0.0/0` | Descargar imágenes de Docker y actualizaciones |

## 4. Redes de Docker dentro de la instancia

| Red | `internal` | Contenedores | Sentido |
|---|---|---|---|
| `publica` | no | proxy | Única con salida a internet y con puerto publicado |
| `aplicacion` | **sí** | proxy, api | El proxy llega a la API. Sin ruta hacia afuera |
| `datos` | **sí** | api, db | Solo la API llega a la base. El proxy no comparte red con ella |

Equivalencia con la VPC: `publica` ≈ subred pública, `aplicacion` ≈ subred privada de aplicación, `datos` ≈ subred privada de datos. Hoy las tres viven dentro de una sola instancia; la subred privada de la VPC está vacía.

## 5. Dos barreras para la base de datos

1. **Grupo de seguridad:** no hay regla de entrada para el 5432.
2. **Docker:** el servicio `db` no tiene `ports`, así que ningún puerto del contenedor se publica en el host.

Si se quitara solo la primera, el puerto seguiría sin publicarse y nadie llegaría. Si se quitara solo la segunda, el grupo de seguridad seguiría bloqueando el 5432. Hay que fallar en las dos para exponer la base.

## 6. Pruebas que lo demuestran

| Prueba | Resultado esperado |
|---|---|
| `curl -i http://IP/api/health` | `200` |
| `curl -m 5 http://IP:3000/api/health` | Agota el tiempo |
| `Test-NetConnection IP -Port 5432` | `TcpTestSucceeded : False` |
| `docker compose exec proxy nc -zv -w 3 db 5432` | Falla: el proxy no comparte red con la base |
