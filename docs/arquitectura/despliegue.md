# Diagrama de despliegue (AWS)

![Diagrama de despliegue en AWS](despliegue.png)

Fuente editable: [`despliegue.drawio`](despliegue.drawio) (abrir en [diagrams.net](https://app.diagrams.net)).

## Qué es cada pieza

| Pieza | Valor | Origen |
|---|---|---|
| Región y zona | us-east-2 · us-east-2c | Consola EC2 (`instancia_AWS.png`) |
| Instancia | `t3.micro`, Ubuntu Server 24.04 LTS, 10 GiB gp3 | MANUAL.md, E3 |
| Arranque | `infra/nube/user-data.sh` instala Docker Engine y Compose | Repositorio |
| Subred pública | Tiene la ruta `0.0.0.0/0 → igw`. Es lo que la hace pública | MANUAL.md, E1 |
| Subred privada | Sin esa ruta. Hoy no aloja nada | MANUAL.md, E1 |
| NAT Gateway | Ninguno: cobra por hora | ADR-0007 |

## Lo que el diagrama no promete

La instancia está en la subred pública y los tres contenedores comparten esa máquina. Dentro de ella, lo que aísla a la API y a la base son las redes de Docker (`internal: true`) y la falta de puertos publicados. Fuera de ella, lo que protege es el grupo de seguridad. Son **dos barreras independientes** (ver `red.md`).
