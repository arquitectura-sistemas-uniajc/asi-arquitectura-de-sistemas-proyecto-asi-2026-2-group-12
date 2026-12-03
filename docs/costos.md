# Costos

Estimación mensual del sistema **completo** (todo lo que exige el enunciado) en AWS, región us-east-2 (Ohio), con los números de la [hoja de estimación](hoja-de-estimacion.docx). Fecha de consulta de precios: 28/11/2026.

## 1. Tres presupuestos que no deben confundirse

| Concepto | Valor | Qué cubre |
|---|---|---|
| **Techo del RNF-8** | 50 USD/mes (supuesto del equipo, por confirmar con el cliente) | El costo mensual del sistema completo en operación, escenario base |
| **Presupuesto de evidencias** | ≤ 1 USD (MANUAL.md) | Solo las horas de la instancia `t3.micro` del taller y las capturas. Sale de los créditos del plan gratuito de AWS |
| **Crédito del curso** | 100 USD (hoja de estimación, punto 13) | Todo el semestre: pruebas de carga, demostraciones y ensayos |

El dólar del MANUAL **no es el costo del sistema**: es lo que se gasta en tomar las evidencias con tres contenedores. El costo del sistema completo está en las secciones 3 a 5.

## 2. Qué incluye el sistema completo

Los componentes obligatorios del enunciado: frontend, API (2 instancias), PostgreSQL con volumen y respaldo, Redis, Nginx, red segmentada, Prometheus y Grafana. El pipeline (GitHub Actions), Terraform y el escaneo de imagen (Trivy) no generan costo en AWS. La prueba de carga con k6 se ejecuta desde un portátil.

**No incluye:** dominio propio, créditos de CPU adicionales de las T3 (0,05 USD por vCPU-hora por encima de la base) ni impuestos.

## 3. Precios usados

| Concepto | Precio | Nota |
|---|---|---|
| EC2 `t3.micro` / `t3.small` / `t3.medium` / `t3.2xlarge` | 0,0104 / 0,0208 / 0,0416 / 0,3328 USD/h | us-east-2, Linux |
| EC2 `t3a.medium` | 0,0376 USD/h | us-east-2 |
| IPv4 pública | 0,005 USD/h | Se cobra por cada dirección en uso |
| EBS gp3 | 0,08 USD/GB-mes | Se cobra aunque la instancia esté detenida |
| Snapshot de EBS | 0,05 USD/GB-mes | |
| Transferencia de salida | 100 GB/mes gratis; luego 0,09 USD/GB | |
| Application Load Balancer | 0,0225 USD/h + 0,008 USD por LCU-hora | Precio de us-east-1 |
| RDS `db.t4g.micro` PostgreSQL, una zona | 0,016 USD/h | us-east-2 |
| RDS almacenamiento, 20 GB | ≈ 0,115 USD/GB-mes | **No verificado en esta consulta** |
| ElastiCache `cache.t4g.micro`, Redis OSS | 0,016 USD/h | Precio de us-east-1 |
| Fargate Linux x86 | 0,04048 USD/vCPU-h y 0,004446 USD/GB-h | Precio de us-east-1 |
| CloudWatch (panel y alarmas) | ≈ 3 USD/mes | **Supuesto del equipo** |

Los precios de us-east-1 suelen coincidir con los de us-east-2, pero hay que confirmarlo en la calculadora. Un mes tiene 730 horas, como en calculator.aws.

## 4. Opción A: todo en una instancia (recomendada)

Una EC2 `t3.medium` (2 vCPU, 4 GiB) con Docker Compose: Nginx, 2 API, PostgreSQL, Redis, Prometheus y Grafana. Se elige `t3.medium` y no `t3.small` porque la memoria estimada de todos los contenedores es ≈ 1,5 GB (supuesto 12 de la hoja; se verifica con `docker stats`).

### Escenario base: 200 usuarios simultáneos en el pico

| Concepto | 24 × 7 (730 h) | Encendido programado (26 h) |
|---|---|---|
| EC2 `t3.medium` | 30,37 USD | 1,08 USD |
| EBS gp3 20 GB | 1,60 USD | 1,60 USD |
| IPv4 pública | 3,65 USD | 0,13 USD |
| Snapshots de respaldo | 1,00 USD | 1,00 USD |
| Transferencia de salida (≈ 8 GB) | 0 USD | 0 USD |
| **Total mensual** | **36,62 USD** | **3,81 USD** |
| **Total anual** | **439 USD** | **46 USD** |

### Escenario alto: 1.000 usuarios simultáneos en el pico

Pico = 1.000 ÷ (0,3 + 10) = 97 pet/s. Utilizable por núcleo = 21. Núcleos por capacidad = 5, más 1 por fallos = 6 API. Instancia `t3.2xlarge` (8 vCPU, 32 GiB).

| Concepto | 24 × 7 (730 h) | Encendido programado (26 h) |
|---|---|---|
| EC2 `t3.2xlarge` | 242,94 USD | 8,65 USD |
| EBS gp3 40 GB | 3,20 USD | 3,20 USD |
| IPv4 pública | 3,65 USD | 0,13 USD |
| Snapshots de respaldo | 2,00 USD | 2,00 USD |
| Transferencia de salida (≈ 40 GB) | 0 USD | 0 USD |
| **Total mensual** | **251,79 USD** | **13,98 USD** |
| **Total anual** | **3.022 USD** | **168 USD** |

Las 26 horas son las franjas del pico más 30 minutos de margen antes y después: 2 franjas × 3 h × 52 semanas ÷ 12 meses.

## 5. Opción B: servicios gestionados (escenario base, 24 × 7)

ALB, 2 tareas de ECS Fargate (0,5 vCPU y 1 GB) más 1 en el pico, RDS PostgreSQL, ElastiCache Redis y CloudWatch. Sin NAT Gateway.

| Concepto | USD/mes |
|---|---|
| ALB, horas (730 × 0,0225) | 16,43 |
| ALB, 1 LCU (730 × 0,008) | 5,84 |
| Fargate: 2 tareas × 18,02 + 1 tarea extra 26 h | 36,68 |
| RDS `db.t4g.micro` (730 × 0,016) | 11,68 |
| RDS almacenamiento 20 GB | 2,30 |
| ElastiCache `cache.t4g.micro` (730 × 0,016) | 11,68 |
| IPv4 públicas (2 del ALB + 2 de las tareas) | 14,60 |
| CloudWatch | 3,00 |
| ECR y S3 | 0,30 |
| **Total mensual** | **≈ 102,51** |
| **Total anual** | **≈ 1.230** |

La opción B no usa Prometheus ni Grafana: el enunciado los exige, y correrlos en Fargate sumaría otras dos tareas.

## 6. Comparación y decisión

| | Opción A (24 × 7) | Opción A (programado) | Opción B |
|---|---|---|---|
| Mensual | 36,62 USD | 3,81 USD | 102,51 USD |
| ¿Cabe en el techo de 50 USD? | Sí | Sí | **No** |
| ¿Cabe en 100 USD de crédito? | Sí | Sí | No |
| Disponibilidad | Una máquina, una zona | Apagada fuera de las franjas | Dos tareas, dos zonas |

La opción B incumple el RNF-8. Según la hoja, no se corrige el costeo sino que se cambia la arquitectura o el requerimiento, con un ADR: ver [ADR-0010](adr/0010-una-instancia-frente-a-servicios-gestionados.md).

## 7. Propuesta de optimización cuantificada

| Medida | Ahorro mensual | Condición |
|---|---|---|
| Encendido programado en las franjas | 32,81 USD (−90 %) en el escenario base; 237,81 USD (−94 %) en el alto | El cliente acepta que la plataforma esté apagada fuera de las franjas (pregunta 2 de la hoja) |
| `t3a.medium` en lugar de `t3.medium` | 2,92 USD (−8 %) | Las imágenes deben funcionar en AMD64; verificar con la prueba de carga |
| Terminar los recursos de pruebas al cerrar cada sesión | Evita ≈ 0,80 USD/mes de disco ocioso por cada 10 GB | Disciplina del equipo |

## 8. Costo de tomar las evidencias (taller)

| Concepto | Cálculo | Costo |
|---|---|---|
| 12 h de `t3.micro` con IP pública y 10 GiB | 12 × (0,0104 + 0,005 + 0,0011) | ≈ 0,20 USD |
| 2 h de prueba de carga en `t3.medium` | 2 × (0,0416 + 0,005 + 0,0022) | ≈ 0,10 USD |
| Instancia **detenida** (solo disco, 10 GiB) | 10 × 0,08 por mes | 0,80 USD/mes |

Detener la instancia deja de cobrar el cómputo y la IP pública autoasignada, pero **el disco se sigue cobrando**. Si la instancia queda detenida un mes completo, el disco solo ya consume 0,80 USD del dólar de evidencias.

## 9. Pendiente

Reproducir ambas opciones en [calculator.aws](https://calculator.aws) con esta configuración y guardar en `docs/costos/` los enlaces públicos y el PDF de cada una. El enlace no se actualiza si cambia la estimación y caduca al año, por eso el PDF va al repositorio.

| Opción | Configuración |
|---|---|
| A | EC2 `t3.medium`, Linux, On-Demand, 100 % de uso (o 26 h/mes); EBS gp3 20 GB; 1 IPv4 pública; salida de datos 8 GB |
| B | ALB; ECS Fargate (2 tareas, 0,5 vCPU, 1 GB); RDS PostgreSQL `db.t4g.micro`, 20 GB; ElastiCache `cache.t4g.micro`; CloudWatch; 4 IPv4 públicas |

Los totales de este documento son un cálculo previo con precios públicos y pueden diferir unos centavos de la calculadora.
