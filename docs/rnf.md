# Requerimientos no funcionales

## 1. Supuestos

| Supuesto | Valor | Nota |
|---|---|---|
| Pico semanal | 4 h de 168 h (≈2,4 %) | Enunciado |
| Distribución del pico | 2 franjas de 2 h | Dos evaluaciones por semana |
| Usuarios simultáneos en el pico | **Base: 200. Alto: 1.000** | Supuesto a validar con la prueba de carga. Con una `t3.micro` y 1 USD de presupuesto no es realista planear 2.000 o 10.000 |
| Cómputo | 1 instancia EC2 `t3.micro`, Docker Compose | MANUAL.md |
| Presupuesto | 1 USD del grupo | MANUAL.md |
| Costo de referencia | ≈0,01 USD/h la instancia + ≈0,005 USD/h la IP pública | MANUAL.md, orden de magnitud |

Todos los valores de capacidad son hipótesis hasta medirlas con la prueba de carga (Hito 3).

## 2. Los ocho RNF

| # | Atributo | Métrica | Meta | Cómo se verifica | Estado |
|---|---|---|---|---|---|
| RNF-1 | Disponibilidad | % de peticiones `200` a `/api/health` en las franjas de examen | 99,5 % durante el pico (≈5 min de caída tolerada al mes, sobre ≈17 h de pico) | Prometheus, `up` y sondeo de `/api/health` | Pendiente |
| RNF-2 | Rendimiento | Percentil 95 de latencia de `POST /api/registros` | < 500 ms con 200 usuarios simultáneos; error < 0,5 % | Prueba de carga con k6 | Pendiente |
| RNF-3 | Escalabilidad | Usuarios simultáneos soportados | Llegar a 1.000 agregando réplicas de la API, sin cambiar el diseño | k6 con 1 y con N réplicas | Pendiente |
| RNF-4 | Seguridad de red | Puertos alcanzables desde internet | Solo el 80 (y 443 cuando haya TLS). Los puertos 3000 y 5432 no responden | `curl IP:3000` agota el tiempo; `Test-NetConnection IP -Port 5432` da `False` | Definido, falta evidencia en AWS |
| RNF-5 | Seguridad de la aplicación | Secretos en el repositorio; contenedores con root; vulnerabilidades críticas en la imagen | 0 secretos; 0 contenedores con root; 0 críticas | `git log -S` sobre el repositorio, `docker compose exec api whoami`, escaneo de la imagen | Parcial: `.env` ignorado y API sin root. Faltan escaneo y cifrado en tránsito |
| RNF-6 | Recuperación | RTO y RPO de la base de datos | RTO ≤ 15 min; RPO ≤ 5 min para inscripciones ya confirmadas | Respaldo con `pg_dump`, restauración en otra base y comparación de conteos | Pendiente |
| RNF-7 | Observabilidad | Tiempo para detectar un incidente | < 2 min: alerta tras 1 min de condición sostenida, con scrape cada 15 s | Alerta disparada en la demostración | Pendiente |
| RNF-8 | Costo | Gasto en AWS | ≤ 1 USD en total; instancia detenida al terminar cada sesión | Billing y panel de EC2 con 0 instancias en ejecución | En curso |

## 3. Por qué el costo empuja al escalado programado

Con 0,015 USD/h (referencia del MANUAL):

| Estrategia | Horas al mes | Costo aproximado |
|---|---|---|
| Instancia siempre encendida | 720 | ≈ 10,80 USD |
| Encendida solo en las franjas, con 30 min de margen por franja | 26 | ≈ 0,39 USD |

La segunda cabe en el presupuesto; la primera lo excede diez veces. A cambio, fuera de las franjas la plataforma no está disponible. El contexto (`contexto.md`) acepta que fuera del examen la caída casi no duele, pero esa decisión debe quedar justificada en el ADR-0006.

## 4. Pendiente de confirmar

La plantilla del taller pide "ocho RNF de cinco partes". Esta tabla tiene cinco partes por RNF (atributo, métrica, meta, verificación y estado), pero hay que confirmar con el profesor cuáles son las cinco partes que espera.
