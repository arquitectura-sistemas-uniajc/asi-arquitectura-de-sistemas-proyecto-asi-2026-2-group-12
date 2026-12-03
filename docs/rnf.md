# Requerimientos no funcionales

Los números de este documento son los de la [hoja de estimación](hoja-de-estimacion.docx). Cada supuesto (S) tiene su rango y su plan de verificación en el punto 9 de esa hoja.

## 1. Supuestos

| Supuesto | Valor | Origen |
|---|---|---|
| Pico semanal | 4 h de 168 h (≈ 2,4 %) | D: enunciado |
| Distribución del pico | 2 franjas de 2 h | S |
| Estudiantes | 1.000 (rango 500 a 5.000) | S |
| Usuarios simultáneos en el pico | **Base: 200. Alto: 1.000** | S. Se verifican con el calendario de evaluaciones y con k6 |
| Peticiones al mes (base) | 224.000 = 1.000 × 8 sesiones × 28 peticiones | C |
| Pico (base) | 200 ÷ (0,3 + 10) = 19,4 pet/s | C |
| Capacidad por núcleo | 30 pet/s (rango 15 a 60) | S. Se mide con k6 contra una sola instancia |
| Instancias de la API | 2 en el base (1 por capacidad + 1 por fallos); 6 en el alto | C |
| Cómputo del sistema completo | EC2 `t3.medium` con Docker Compose (base); `t3.2xlarge` (alto) | Decisión, ADR-0010 |
| Cómputo del taller | EC2 `t3.micro`, tres contenedores | MANUAL.md |

## 2. Los ocho RNF

Cada RNF tiene cinco partes: atributo, métrica, umbral numérico, condición de carga y verificación.

| # | Atributo | Métrica | Umbral | Condición de carga | Verificación | Estado |
|---|---|---|---|---|---|---|
| RNF-1 | Disponibilidad | % de peticiones `200` a `/api/health` | ≥ 99,5 % (≈ 5 min de caída al mes, sobre ≈ 17 h de pico) | Durante las franjas de examen, con 200 usuarios simultáneos | Prometheus (`up`) y sondeo de `/api/health` | Pendiente |
| RNF-2 | Rendimiento | Percentil 95 de latencia de `POST /api/registros` y tasa de error | p95 < 500 ms y error < 0,5 % | 200 usuarios simultáneos, cada uno con 10 s de reflexión | Prueba de carga con k6 | Pendiente |
| RNF-3 | Escalabilidad | Usuarios simultáneos que cumplen el RNF-2 | 1.000 usuarios, agregando API y cambiando el tamaño de la máquina, sin cambiar el diseño | Rampa de 200 a 1.000 usuarios, con 2 y con 6 instancias de la API | k6 | Pendiente |
| RNF-4 | Seguridad de red | Puertos de la instancia que responden desde internet | Solo el 80 (y el 443 cuando haya TLS); 3000 y 5432 no responden | Instancia encendida, probado desde una máquina fuera de la VPC | `curl IP:3000` agota el tiempo; `Test-NetConnection IP -Port 5432` da `False` | Definido, falta evidencia en AWS |
| RNF-5 | Seguridad de la aplicación | Secretos en el repositorio, contenedores con root y vulnerabilidades críticas | 0 secretos, 0 contenedores con root, 0 vulnerabilidades críticas | En el repositorio y en la imagen que construye el pipeline | `git log -S`, `docker compose exec api whoami`, escaneo de la imagen | Parcial: faltan escaneo, autenticación y cifrado en tránsito |
| RNF-6 | Recuperación | RTO y RPO de la base de datos | RTO ≤ 15 min; RPO ≤ 5 min para inscripciones ya confirmadas | Base con un mes de datos (≈ 160.000 registros); se detiene `db` y se restaura el respaldo | `pg_dump`, restauración en otra base y comparación de conteos; tiempo medido | Pendiente |
| RNF-7 | Observabilidad | Tiempo para detectar un incidente | < 2 min (scrape cada 15 s, alerta tras 1 min sostenido) | Con 200 usuarios simultáneos, se detiene una instancia de la API | Alerta de Grafana disparada en la demostración | Pendiente |
| RNF-8 | Costo | Gasto mensual del sistema completo | ≤ 50 USD/mes (opción A: 36,62 USD). Evidencias del taller con ≤ 1 USD | Escenario base de 200 simultáneos, 730 h al mes, us-east-2 | Hoja de estimación, `costos.md`, calculator.aws y Billing | Estimado, falta calculator.aws |

El techo de 50 USD es un supuesto del equipo (pregunta 3 de la hoja de estimación). El dólar del MANUAL es el presupuesto de las evidencias, no el costo del sistema. Detalle en [costos.md](costos.md).

## 3. Por qué el costo empuja al escalado programado

| Estrategia | Horas al mes | Base | Alto |
|---|---|---|---|
| Instancia siempre encendida | 730 | 36,62 USD | 251,79 USD |
| Encendida solo en las franjas, con 30 min de margen | 26 | 3,81 USD | 13,98 USD |
| Ahorro | | −90 % | −94 % |

Las 26 h salen de 2 franjas × 3 h × 52 semanas ÷ 12 meses. A cambio, fuera de las franjas la plataforma no está disponible. El contexto (`contexto.md`) acepta que fuera del examen la caída casi no duele, pero el cliente debe confirmarlo (pregunta 2) y la decisión queda en el [ADR-0006](adr/0006-escalado-programado-para-el-pico.md).
