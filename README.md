# Sistema Integral de Observabilidad y FinOps · Clínica NovaSalud (EFT ADY1103)

**Estudiante:** Ignacio David Sariego Sepúlveda  
**Asignatura:** Observabilidad y FinOps (`ADY1103`) — Evaluación Final Transversal (EFT)  
**Empresa y rubro (EP1):** Clínica NovaSalud (`Rubro: Clinica`)  
**Región de despliegue:** AWS `us-east-1` (Norte de Virginia)

---

## 1. Declaración de uso de IA

En el desarrollo de esta Evaluación Final Transversal se utilizó inteligencia artificial generativa como asistente técnico y de redacción, manteniendo validación empírica directa sobre todos los despliegues, métricas, capturas y cálculos entregados:

* **Herramienta utilizada:** Google Gemini.
* **Propósito:** Revisión de estructura del informe frente a los 16 indicadores de la pauta, optimización de consultas PromQL, validación de umbrales de semaforización en Grafana y apoyo en la documentación comentada de configuraciones (`prometheus.yml`, `docker-compose.yml` y tabla explicativa de `agente.json`) y análisis financiero FinOps.
* **Prompts representativos utilizados:**
  1. *"Valida la correlación entre las señales tempranas de infraestructura (descriptores de archivo, hilos, latencia p95) y los errores HTTP 5xx del post-mortem para definir umbrales de alerta alineados al SLO de 1 %."*
  2. *"Revisa las capturas de los dashboards de Infraestructura, Negocio y Costos FinOps en Grafana para verificar que los umbrales estén en modo Absolute y coincidan con los SLA/SLO definidos."*
  3. *"Comenta línea por línea `prometheus.yml` y `docker-compose.yml` explicando la lógica técnica de cada parámetro de retención, red y recolección."*
  4. *"Calcula el costo mensual teórico del entorno de observabilidad en `us-east-1` con una instancia `t3.small` y contrástalo con las pérdidas anuales del rubro Clinica y una medida concreta de optimización en Desarrollo."*

---

## 2. Introducción

**Clínica NovaSalud** es una institución prestadora de servicios de salud ambulatoria y de urgencia (`Rubro: Clinica`) cuya operación diaria depende de una plataforma transaccional crítica que gestiona la **autenticación de pacientes y personal clínico (`/api/auth`)** y el **triage y registro de atenciones (`/api/triage`)**, integrándose en tiempo real con un proveedor externo de autorizaciones médicas y previsionales.

En el rubro clínico, cada interrupción en el flujo transaccional no solo produce pérdidas directas por atenciones no completadas (ticket promedio de **USD 120**) y penalidades contractuales, sino que también degrada la oportunidad de atención al paciente y la continuidad operativa del recinto. Este informe documenta la implementación, validación y defensa financiera de una arquitectura unificada de observabilidad y FinOps diseñada para eliminar la ceguera operativa evidenciada tras un incidente crítico de Nivel 1.

---

## 3. Planteamiento del problema

El análisis del post-mortem de referencia (`post-mortem-eft.md`) y su reproducción controlada mediante el simulador de incidentes (`escenario_eft.json`, tráfico nominal de `20 RPS` = `1.200 peticiones/min`) evidenciaron un fallo en cascada de Nivel 1 con una ventana crítica de **8 minutos**:

| Minuto | Comportamiento observado |
|---|---|
| **0 a 3** | Operación normal. Tasa base de errores 5xx cercana a `0,5 %` (~6 errores/min), DNS entre `1` y `15 ms`, descriptores abiertos entre `150` y `200`. |
| **3** | La resolución DNS hacia el proveedor externo de autorizaciones se degrada de `1–15 ms` a `150–400 ms`. |
| **3 a 5** | Los procesos ejecutan reintentos sin límite, acumulando descriptores de archivo (`+900` FDs hasta `~1.090`) e hilos activos (`+60` hilos hasta `~79`). Los errores HTTP 5xx comienzan a escalar. |
| **5** | Punto máximo del incidente: **`35 %` de respuestas 5xx** (~420–442 errores/min) y **50 % de peticiones lentas** con latencia p95 entre `2` y `5 s` (`4,61 s` medido en `/api/triage`). |
| **7** | **Fallo de visibilidad:** soporte recién se entera del problema por reclamos directos de los pacientes/clientes, al no existir dashboards ni alarmas activas. |
| **9 a 13** | Se identifica la causa raíz (minuto 9), se ejecuta un reinicio controlado de procesos (minuto 11) y el servicio vuelve a régimen normal (minuto 13). |

### SLA y SLO afectados (EP1)

| Acuerdo / Indicador | Objetivo comprometido | Comportamiento durante el incidente | Impacto operativo |
|---|---|---|---|
| **SLA de disponibilidad mensual** | `>= 99 %` (presupuesto de error: `432 min/mes`) | Caída sostenida hasta `~64,5 %` de disponibilidad instantánea en la ventana crítica | Consumo acelerado del presupuesto de error mensual y activación de penalidades contractuales. |
| **SLO de respuestas HTTP 5xx** | `<= 1 %` por minuto (`<= 12 errores/min` a `20 RPS`) | Incumplido del minuto 3 al 13; alcanzó **`35 %`** en el máximo | Rechazo masivo en `/api/auth` y `/api/triage`, bloqueando el ingreso de pacientes. |
| **SLO de latencia p95** | `<= 1 s` | Superado durante toda la falla; mitad de las peticiones entre `2` y `5 s` (`4,61 s` p95) | Congestión en ventanillas y saturación por reintentos del lado del cliente. |

### Impacto financiero registrado (Rubro `Clinica`)

Aplicando la fórmula oficial del post-mortem ($\text{Pérdida total} = \text{transacciones no completadas} \times \text{ticket promedio} + \text{penalidades SLA} + \text{horas de recuperación} \times 4\text{ personas} \times \text{USD } 60/\text{h}$):

* **Transacciones no completadas:** $260 \times \text{USD } 120 = \mathbf{\text{USD } 31.200}$
* **Penalidades SLA:** $\mathbf{\text{USD } 6.000}$
* **Costo de recuperación (4 h × 4 ingenieros × USD 60/h):** $\mathbf{\text{USD } 960}$
* **Pérdida total por incidente:** **USD 38.160**
* **Exposición anual proyectada (frecuencia histórica de 3 incidentes/año):** **USD 114.480 / año** (**USD 9.540 / mes**).

---

## 4. Objetivos de la observabilidad

1. **Reducir drásticamente el tiempo medio de detección (MTTD):** pasar de una detección reactiva por reclamos de clientes en el minuto 7 a alertas automáticas en **1 a 2 minutos** basadas en los SLO reales de Clínica NovaSalud.
2. **Aislar síntomas de infraestructura del proceso frente al host:** instrumentar métricas de granularidad fina (15 s en Prometheus) junto a telemetría de servidor (CloudWatch) para distinguir una fuga de descriptores/hilos de un agotamiento de CPU, disco o memoria de la instancia EC2.
3. **Garantizar trazabilidad auditable de punta a punta:** transformar logs estructurados de aplicación en métricas personalizadas, dashboards unificados y notificaciones automatizadas al equipo SRE mediante AWS CloudWatch y SNS.
4. **Habilitar la toma de decisiones ejecutivas y FinOps:** consolidar vistas adaptadas a audiencias técnicas y gerenciales (Infraestructura, Negocio y Costos), asegurando atribución del 100 % de los recursos mediante etiquetas AWS y justificando económicamente la arquitectura frente a las pérdidas del post-mortem.

---

## 5. Desarrollo de la solución

### Arquitectura integral

La arquitectura integra observabilidad open-source (**Prometheus + Grafana** en contenedores Docker sobre una instancia EC2 `t3.small` en `us-east-1`) con servicios nativos administrados de AWS (**CloudWatch Agent, CloudWatch Logs, Metric Filters, CloudWatch Alarms, CloudWatch Dashboards y Amazon SNS**), separando la telemetría de alta frecuencia local del almacenamiento duradero de logs, alarmas críticas y gobierno FinOps:

```text
Simulador de incidente EFT (simulador_incidente_eft.py · Rubro: Clinica)
   ├──► /metrics (localhost:8000) ──► Prometheus (:9090, scrape 15s, retención 15d)
   │                                       └──► Grafana (:3000)
   │                                             ├── Dashboard Infraestructura (Proceso + Host EC2)
   │                                             ├── Dashboard Negocio (Disponibilidad y Fallos)
   │                                             ├── Dashboard Costos FinOps ◄── CloudWatch (FinOpsLab/Costos)
   │                                             └── Alerta visual en estado Firing (> 5 % fallos)
   ├──► sre_transactions.log ──► CloudWatch Agent ──► Log Group /sre-lab/transacciones (retención 7d)
   │                               ├──► Filtro métrico (errores-5xx-eft)
   │                               │      └──► SRELab/Incidente :: EventosIncidente
   │                               │             └──► Alarma (>= 12/min) ──► SNS (Alertas-Criticas-SRE) ──► Correo
   │                               └──► Dashboard Unificado CloudWatch (Logs Insights + Métricas + Alarmas)
   └──► put_metric_data (--cloudwatch) ──► CloudWatch (SRELab/BusinessAPI: ApiErrors, ApiAvailability, ApiLatency)

Instancia EC2 (t3.small · us-east-1)
   ├──► CPU nativa (AWS/EC2 :: CPUUtilization) ─────────────────────────► Grafana (Dashboard Infraestructura)
   └──► Memoria y Disco (CloudWatch Agent :: SRELab/EC2) ──────────────► Grafana (Dashboard Infraestructura)

Inyector FinOps (inyector_telemetria_finops.py)
   └──► CloudWatch (FinOpsLab/Costos :: UnblendedCost · 13 días)
          ├──► Grafana (Dashboard Costos FinOps)
          └──► Alarma presupuesto diario (alarma-costo-eft) ──► SNS (Alertas-Criticas-SRE)

Gobierno FinOps: Etiquetas estandarizadas (Project, Rubro, Environment, Owner) en todos los recursos AWS.
```

**Flujo de integración entre capas:**
1. **Capa de infraestructura y proceso:** El servidor EC2 envía su CPU de forma nativa a `AWS/EC2` y su memoria/disco a `SRELab/EC2` cada 60 s vía CloudWatch Agent; en paralelo, Prometheus recolecta cada 15 s las métricas internas del proceso (`localhost:8000/metrics`).
2. **Capa de aplicación y negocio:** El servicio emite logs estructurados JSON (`sre_transactions.log`) y publica métricas de API (`SRELab/BusinessAPI`). CloudWatch Agent centraliza los logs en `/sre-lab/transacciones`, donde un filtro métrico extrae automáticamente `EventosIncidente` y alimenta la alarma operativa y el dashboard unificado.
3. **Capa financiera (FinOps):** La telemetría de costos (`FinOpsLab/Costos`) y el etiquetado integral de recursos permiten correlacionar anomalías de consumo horario (`RDS` Producción y Desarrollo) con presupuestos diarios y con el impacto económico de cada caída del servicio.

---

### 6.1 Métricas de infraestructura

La recolección de infraestructura combina dos fuentes complementarias configuradas en [`docker-compose.yml`](docker-compose.yml) y [`prometheus.yml`](prometheus.yml) (ambos comentados línea por línea con la lógica de red, volúmenes y retención de 15 días):

* **Métricas del host EC2 (AWS CloudWatch):** `CPUUtilization` desde el namespace nativo `AWS/EC2`, y `mem_used_percent` junto a `used_percent` (partición raíz `/`) recolectadas cada 60 s por el CloudWatch Agent bajo el namespace `SRELab/EC2`. Durante el incidente, el host se mantuvo estable (~`2 %` CPU, `~24 %` disco y `~22 %` memoria), descartando saturación física del servidor.
* **Métricas del proceso (Prometheus):** `prometheus` (`localhost:9090`) y `simulador_negocio` (`localhost:8000/metrics`) configurados con `scrape_interval: 15s` y `network_mode: host`, verificados en estado **UP** y con ingesta activa.

| Validación de Prometheus | Evidencia |
|---|---|
| Targets `prometheus` y `simulador_negocio` en estado **UP** | ![Targets UP](evidencias/prometheus/01_targets_up.png) |
| Ingesta efectiva de series de tráfico (`http_requests`) | ![Ingesta Prometheus](evidencias/prometheus/02_ingesta_http_requests.png) |

#### Consultas PromQL optimizadas para detección temprana de fallas

1. **Detección de fuga de descriptores de archivo (síntoma temprano del proceso):**
   ```promql
   process_open_fds{rubro="Clinica"}
   ```
   Permite detectar en los primeros segundos de la rampa el salto desde la línea base (`150–200 FDs`) por encima de los umbrales de advertencia (`300`) y crítico (`500`), llegando a `~1.090 FDs` durante el incidente.
   ![PromQL FDs](evidencias/prometheus/03_promql_fds.png)

2. **Latencia p95 por endpoint (validación del SLO `<= 1 s`):**
   ```promql
   histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket{rubro="Clinica"}[5m])))
   ```
   Calcula el percentil 95 sobre ventanas deslizantes de 5 minutos desagregado por `endpoint` (`/api/auth` y `/api/triage`), evidenciando la degradación desde la línea base hasta `4,61 s` (más de 4 veces el SLO).
   ![PromQL Latencia p95](evidencias/prometheus/04_promql_latencia_p95.png)

3. **Porcentaje de errores HTTP 5xx (validación del SLO `<= 1 %`):**
   ```promql
   (sum(rate(http_requests_total{rubro="Clinica", status=~"5.."}[5m])) / sum(rate(http_requests_total{rubro="Clinica"}[5m]))) * 100
   ```
   Normaliza el volumen de respuestas fallidas respecto al tráfico total por ventana móvil, aislando la violación del SLO (`> 1 %`) y el pico crítico de `35,4 %`.
   ![PromQL Tasa 5xx](evidencias/prometheus/05_promql_tasa_5xx.png)

---

### 6.2 Instrumentación, logs y trazabilidad en AWS

El servicio transaccional simulado escribe cada evento en formato JSON en `/home/ubuntu/eft-observabilidad-ady1103-Ignacio-Sariego/sre_transactions.log` y publica métricas de negocio (`ApiErrors`, `ApiAvailability`, `ApiLatency`) hacia `SRELab/BusinessAPI`. Por su parte, `inyector_telemetria_finops.py` registra 13 días de telemetría horaria en `FinOpsLab/Costos` (`UnblendedCost`) segmentada por `Rubro`, `Environment`, `Service` y `Region`.

#### Documentación clave por clave de [`agente.json`](agente.json)

Dado que el formato JSON no admite comentarios en línea, se documenta la lógica técnica de cada parámetro configurado en `agente.json`:

| Clave en `agente.json` | Valor configurado | Lógica técnica y justificación |
|---|---|---|
| `agent.metrics_collection_interval` | `60` | Define una cadencia global de 60 s para métricas del host (resolución estándar de CloudWatch, evitando cargos de alta resolución de 1 s). |
| `agent.run_as_user` | `"root"` | Garantiza permisos de lectura sobre contadores del kernel (`/proc`) y sobre el archivo de logs de la aplicación sin errores de acceso. |
| `metrics.namespace` | `"SRELab/EC2"` | Agrupa las métricas personalizadas del sistema operativo en un espacio de nombres dedicado y separado de `AWS/EC2`. |
| `metrics.append_dimensions.InstanceId` | `"${aws:InstanceId}"` | Etiqueta automáticamente cada punto métrico con el ID de la instancia (`i-01594f2a4cec76eab`) para habilitar filtros en Grafana y CloudWatch. |
| `metrics.metrics_collected.mem.measurement` | `["mem_used_percent"]` | Expone el porcentaje de RAM utilizada, métrica que AWS EC2 no recolecta de forma nativa desde el hipervisor. |
| `metrics.metrics_collected.disk.measurement` | `["used_percent"]` | Monitorea el llenado del sistema de archivos para prevenir caídas por saturación de logs o base TSDB. |
| `metrics.metrics_collected.disk.resources` | `["/"]` | Acota el monitoreo al volumen raíz EBS (`20 GB gp3`) evitando métricas innecesarias de sistemas de archivos virtuales (`/tmpfs`, `/dev`). |
| `logs...collect_list[0].file_path` | `"/home/ubuntu/eft-observabilidad-ady1103-Ignacio-Sariego/sre_transactions.log"` | Ruta absoluta exacta desde donde el agente realiza lectura continua (*tail*) de los eventos JSON del servicio. |
| `logs...collect_list[0].log_group_name` | `"/sre-lab/transacciones"` | Grupo de logs centralizado en CloudWatch Logs que alimenta tanto Logs Insights como el filtro métrico `errores-5xx-eft`. |
| `logs...collect_list[0].log_stream_name` | `"{instance_id}"` | Crea un flujo independiente por instancia EC2 para mantener trazabilidad clara en entornos multi-nodo. |
| `logs...collect_list[0].retention_in_days` | `7` | Política FinOps de expiración automática a 7 días para impedir crecimiento ilimitado de almacenamiento en CloudWatch Logs. |

#### Dashboard unificado en CloudWatch (`Dashboard-Unificado-EFT-NovaSalud`)

El dashboard unificado ([`dashboards/cloudwatch_unificado.json`](dashboards/cloudwatch_unificado.json)) integra en un solo tablero el procesamiento directo de logs vía **Logs Insights** (`stats count(*) as errores by bin(1m)`, pico de `442 errores/min`), la métrica personalizada **`EventosIncidente`** contrastada contra la línea de umbral SLO (`12/min`), las métricas de negocio **`SRELab/BusinessAPI`** (correlacionando errores, caída de disponibilidad y latencia de hasta `2,1 s`) y el widget de estado de ambas alarmas:

![Dashboard Unificado CloudWatch](evidencias/dashboards/04_dashboard_unificado_cloudwatch.png)

#### Trazabilidad completa de la métrica personalizada (6 pasos numerados)

Secuencia verificada desde la emisión del error en la instancia hasta la notificación al equipo de soporte:

| Paso | Etapa de trazabilidad | Evidencia |
|---|---|---|
| **1** | **Origen del log:** registro JSON con `"level": "ERROR"` generado en `sre_transactions.log` durante el incidente. | ![Paso 1 - Log de error](evidencias/trazabilidad/01_log_error.png) |
| **2** | **Ingesta al Log Group:** CloudWatch Agent activo enviando eventos en tiempo real hacia `/sre-lab/transacciones`. | ![Paso 2 - Log Group](evidencias/trazabilidad/02_log_group_agent.png) |
| **3** | **Filtro métrico:** regla `errores-5xx-eft` con patrón `{ $.level = "ERROR" }` transformando cada coincidencia en `1` unidad (`default_value = 0`). | ![Paso 3 - Filtro métrico](evidencias/trazabilidad/03_filtro_metrico.png) |
| **4** | **Métrica personalizada:** serie numérica `SRELab/Incidente :: EventosIncidente` cuantificando la suma de errores por minuto. | ![Paso 4 - Métrica personalizada](evidencias/trazabilidad/04_metrica_personalizada.png) |
| **5** | **Evaluación y disparo de alarma:** `alarma-errores-incidente-eft` pasando a estado **In alarm** al cruzar `>= 12 eventos/min`. | ![Paso 5 - Alarma en ALARM](evidencias/trazabilidad/05_alarma_alarm.png) |
| **6** | **Notificación al soporte:** correo automático despachado por el tópico SNS `Alertas-Criticas-SRE`. | ![Paso 6 - Correo SNS](evidencias/trazabilidad/06_correo_sns.png) |

---

### 6.3 Alarmas, notificaciones y umbrales

#### Diferencia conceptual aplicada en el diseño
* **Métrica:** medición numérica cruda recolectada en el tiempo (ej.: `EventosIncidente` en eventos/min o porcentaje de respuestas 5xx).
* **SLO (Service Level Objective):** meta interna de confiabilidad acordada para proteger el SLA con el cliente (ej.: mantener los errores 5xx `<= 1 %` por minuto y la latencia p95 `<= 1 s`).
* **Umbral de alerta:** valor límite evaluado sobre una métrica durante una ventana específica que dispara una notificación o cambio visual antes o al momento de violar el SLO (ej.: `>= 12 eventos/min` en CloudWatch o `> 5 %` crítico en Grafana).

#### Matriz de umbrales fundamentados en línea base y SLA/SLO

| Alarma / Regla | Plataforma | Línea base normal | Umbral configurado | Fundamento técnico (SLA/SLO) |
|---|---|---|---|---|
| `alarma-errores-incidente-eft` | CloudWatch → SNS (`Alertas-Criticas-SRE`) | `~6 errores/min` (`0,5 %` de `1.200 req/min`) | `>= 12 eventos/min` (periodo `60 s`, 1 evaluación) | Coincide exactamente con el **SLO de `1 %` de errores 5xx** a `20 RPS`, eliminando falsos positivos del ruido base y reduciendo el MTTD de 7 min a `< 2 min`. |
| Regla de alerta de errores clínicos (`Firing`) | Grafana (Dashboard Negocio) | `~0,5 %` fallos (`~99,5 %` disponibilidad) | Advertencia visual `1 %` (amarillo); alerta **`Firing` en `> 5 %`** (rojo) | Avisa visualmente al equipo desde la violación del SLO (`1 %`) y escala a alerta crítica `Firing` cuando la tasa de fallo compromete severamente el presupuesto de error mensual (`432 min/mes`). |
| `alarma-costo-eft` | CloudWatch → SNS (`Alertas-Criticas-SRE`) | `~$24 USD/día` en RDS Producción (`~$1,00/h`) | Presupuesto diario (`presupuesto mensual ÷ 30`, periodo `86.400 s`) + líneas visuales `$1,50/h` y `$1,86/h` | Detecta de forma preventiva desvíos financieros diarios y anomalías horarias como el pico de `$3,20/h` registrado en RDS el 29/11. |

#### Evidencias de disparo de alertas

| Alerta operativa CloudWatch (`In alarm`) | Notificación SNS recibida | Alerta visual Grafana (`Firing`) |
|---|---|---|
| ![Alarma CloudWatch](evidencias/alertas/01_alarma_cloudwatch_alarm.png) | ![Correo SNS](evidencias/alertas/02_correo_sns_alarma.png) | ![Alerta Grafana Firing](evidencias/alertas/03_alerta_grafana_firing.png) |

---

### 6.4 Estrategia FinOps

> **Declaración de alcance del laboratorio:** El rol de ejecución de AWS Academy (`LabRole`) restringe el acceso a AWS Billing y Cost Explorer. Por ello, el monitoreo de consumo utiliza la telemetría estandarizada inyectada en CloudWatch (`FinOpsLab/Costos`), la atribución se audita mediante `resourcegroupstaggingapi` en AWS CloudShell y el análisis financiero se fundamenta en tarifas públicas On-Demand vigentes de AWS en `us-east-1`.

#### 1. Etiquetado integral de recursos AWS (Indicador 8)
El **100 % de los recursos desplegados** (instancia EC2 `i-01594f2a4cec76eab`, volumen EBS `vol-09fe0e98104d0218c`, Security Group `sg-055ad5a4e808cb17b`, Log Group `/sre-lab/transacciones`, tópico SNS `Alertas-Criticas-SRE` y las alarmas `alarma-errores-incidente-eft` y `alarma-costo-eft`) cuenta con la taxonomía obligatoria `Environment=Produccion`, `Owner=Ignacio-Sariego`, `Project=ADY1103-EFT` y `Rubro=Clinica`, auditada directamente desde AWS CloudShell:

![Tags FinOps AWS CloudShell](evidencias/costos/03_tags_finops_aws.png)

*(Nota: los dashboards de CloudWatch y los filtros métricos no admiten etiquetado nativo de recursos en AWS; su trazabilidad se vincula mediante convención de nombres y el Log Group etiquetado).*

#### 2. Dimensiones de costo (Tiempo, Producto y Región)
* **Tiempo:** Gobierna el costo de cómputo continuo (`730 h/mes` en operación 24/7) y el volumen de almacenamiento por retención (`15 días` en Prometheus TSDB y `7 días` en CloudWatch Logs). Ajustar el scraping local a `15 s` y CloudWatch a `60 s` logra detección sub-2 minutos sin pagar sobrecostos por métricas de alta resolución (`1 s`).
* **Producto (servicio):** El gasto de Producción acumulado en 13 días se concentra en servicios con estado —**RDS (`$326`, rojo)** y **EC2 (`$200`, amarillo)**—, frente a componentes de menor peso como **S3 (`$83,2`)**, **Lambda (`$40,0`)**, **API Gateway (`$33,3`)** y **CloudWatch (`$26,5`)**. Adoptar Prometheus + Grafana open-source en una `t3.small` elimina licencias SaaS por host/métrica.
* **Región:** Operar el plano de observabilidad en **`us-east-1`** reduce entre `25 %` y `35 %` el costo unitario frente a `sa-east-1`, sin afectar la latencia del tráfico clínico productivo.

#### 3. Costo teórico del entorno vs. proyección del post-mortem

| Componente del entorno de observabilidad (`us-east-1`, 24/7) | Supuesto técnico | Costo mensual (USD) | Costo anual (USD) |
|---|---|---:|---:|
| Instancia EC2 (`t3.small`, 2 vCPU / 2 GiB RAM) | `730 h × USD 0,0208/h` | `15,18` | `182,16` |
| Volumen EBS raíz (`gp3`, 20 GB) | `20 GB × USD 0,08/GB` (TSDB 15 d) | `1,60` | `19,20` |
| CloudWatch Logs (`/sre-lab/transacciones`) | `~2 GB/mes`, retención `7 d`, Logs Insights | `1,13` | `13,56` |
| Métricas personalizadas CloudWatch | `~15` métricas (`SRELab/*` y `FinOpsLab/Costos`) | `4,50` | `54,00` |
| Alarmas y Dashboard CloudWatch | `2` alarmas (`$0,20`) + `1` dashboard (`$3,00`) | `3,20` | `38,40` |
| Notificaciones Amazon SNS (Email) | `< 1.000` correos/mes (capa gratuita) | `0,00` | `0,00` |
| **Total entorno de observabilidad** | **Operación continua 24/7** | **USD 25,61** | **USD 307,32** |

* **Contraste frente al post-mortem (`Rubro: Clinica`):** El costo anual del stack (**USD 307,32**) representa el **`0,81 %`** de un solo incidente (**USD 38.160**) y el **`0,27 %`** de las pérdidas anuales proyectadas por 3 incidentes (**USD 114.480**). Evitar un único incidente al año entrega un retorno neto de **USD 37.852,68** ($\text{ROI} = \mathbf{12.317\text{ \%}}$).

#### 4. Alarma de presupuesto y medida de optimización concreta
* **Control de presupuesto:** La alarma `alarma-costo-eft` monitorea `UnblendedCost` en ventanas de 24 horas contra el presupuesto diario (`presupuesto mensual ÷ 30`), complementada en Grafana con umbrales horarios (`$1,50/h` amarillo y `$1,86/h` rojo) que capturaron el pico anómalo de **`$3,20/h`** en RDS Producción el `29/11`.
* **Medida de optimización propuesta (apagado programado de RDS Desarrollo):** El dashboard *Costos FinOps* demuestra que mientras **EC2 Desarrollo** ya se detiene fuera de horario laboral y fines de semana, **RDS Desarrollo** opera **24/7** consumiendo un promedio de **`USD 0,38/h`** (**`~USD 277,40/mes`**). Programar su apagado automático mediante **EventBridge + Lambda (AWS Instance Scheduler)** para operarlo únicamente 10 h/día de lunes a viernes (`50 h/semana` frente a `168 h/semana`, equivalentes a `~513 horas apagadas/mes`) genera un ahorro estimado de:
  $$513\text{ h/mes} \times \text{USD } 0{,}38/\text{h} = \mathbf{\text{USD } 194{,}94/\text{mes}} \quad (\mathbf{\text{USD } 2.339{,}28/\text{año}})$$
  Este ahorro **autofinancia 7,6 veces** el costo completo de la plataforma de observabilidad (**USD 25,61/mes**), generando un saldo neto positivo de **+USD 169,33/mes** incluso antes de contabilizar la prevención de incidentes.

| Dashboard FinOps en Grafana | Alarma de presupuesto diario en CloudWatch |
|---|---|
| ![Dashboard FinOps](evidencias/costos/01_dashboard_finops_grafana.png) | ![Alarma Costo CloudWatch](evidencias/costos/02_alarma_costo_cloudwatch.png) |

---

### 6.5 Evidencias dinámicas y dashboards exportados

Los tres dashboards de Grafana fueron exportados en formato JSON y validados en tiempo real frente al incidente simulado y a la serie histórica de 13 días de FinOps:

| Dashboard | Evidencia dinámica (Video `.mp4`) | Captura de respaldo | Archivo JSON exportado | Comportamiento validado en vivo |
|---|---|---|---|---|
| **Infraestructura** | [Ver `01_demo_infraestructura.mp4`](evidencias/dashboards/01_demo_infraestructura.mp4) | ![Infraestructura](evidencias/dashboards/01_dashboard_infraestructura.png) | [`dashboards/infraestructura.json`](dashboards/infraestructura.json) | En `Last 15 minutes (5s)`: CPU del proceso rompe `85 %` (`93,7 %`), FDs saltan a `1.09 K` (`> 500`), Latencia p95 alcanza `4,61 s` (`> 1 s`) e Hilos entran en rojo (`77`), mientras Disco (`24,1 %`) y Memoria (`21,5 %`) del host siguen en verde. |
| **Negocio** | [Ver `02_demo_negocio.mp4`](evidencias/dashboards/02_demo_negocio.mp4) | ![Negocio](evidencias/dashboards/02_dashboard_negocio.png) | [`dashboards/negocio.json`](dashboards/negocio.json) | En `Last 15 minutes (5s)`: Disponibilidad cae a zona roja (`64,5 %`), Porcentaje de atenciones fallidas escala de `1,66 %` a `35,4 %` (`> 5 %`) y Atenciones fallidas/min saltan a `154/min` (`> 12/min`). |
| **Costos FinOps** | [Ver `03_demo_costos_finops.mp4`](evidencias/dashboards/03_demo_costos_finops.mp4) | ![Costos FinOps](evidencias/dashboards/03_dashboard_costos_finops.png) | [`dashboards/costos_finops.json`](dashboards/costos_finops.json) | En `Last 14 days`: Barras acumuladas semaforizadas (`EC2 $200` amarillo, `RDS $326` rojo), tooltip del pico del `29/11` en `$3,20/h` cruzando `$1,86/h` y gasto continuo 24/7 en RDS Desarrollo (`~$0,38/h`). |

---

### 6.6 Requisitos mínimos de los dashboards

| Dashboard | Cantidad de paneles (`>= 3`) | Tipos de visualización distintos | Lenguaje adaptado a la audiencia | Gráficos autoexplicativos | Semaforización basada en SLA/SLO (`Absolute`) |
|---|---|---|---|---|---|
| **Infraestructura - Clínica NovaSalud** | 7 paneles | Serie de tiempo (`Time series`) y Medidores (`Gauge`) | **Técnico (SRE):** CPU proceso/EC2, FDs, hilos, latencia p95, disco y memoria | Títulos claros, ejes con unidades (`%`, `s`, conteo) y leyendas por endpoint/rubro | CPU proceso (`70 %` / `85 %`), FDs (`300` / `500`), Latencia p95 (`0,8 s` / `1 s`), CPU EC2 (`75 %` / `85 %`) y gauges semaforizados |
| **Negocio - Clínica NovaSalud** | 4 paneles | Medidor (`Gauge`) y Series de tiempo (`Time series`) | **Ejecutivo-clínico:** Disponibilidad del servicio y atenciones exitosas/fallidas | Títulos de negocio, unidades (`%`, atenciones/min) y separación por flujo clínico | Disponibilidad (`99 %` SLA / `95 %` crítico), Fallos `%` (`1 %` SLO / `5 %` crítico) y Fallos/min (`12/min`) |
| **Costos FinOps - Clínica NovaSalud** | 4 paneles | Series de tiempo (`Time series`) y Barras semaforizadas (`Bar gauge`) | **Gerencial-financiero:** Gasto por hora, acumulado 13 días y anomalía vs. umbral | Ejes en USD (`$`), etiquetas de servicio/ambiente y fechas exactas | Acumulado Producción (`$150` amarillo / `$250` rojo) y anomalía RDS (`$1,50/h` / `$1,86/h`) |

---

### 6.7 Justificación de la arquitectura y correlación entre capas

El detalle completo de decisiones tecnológicas, supuestos de costos, umbrales y matriz de riesgos se documenta en [`justificacion-arquitectura.md`](justificacion-arquitectura.md).

**Correlación entre infraestructura, aplicación y costos:** El incidente de Clínica NovaSalud demuestra que las tres capas son causalmente inseparables. La degradación externa de DNS (`150–400 ms`) se manifiesta **primero en la capa de infraestructura del proceso** mediante una fuga acelerada de descriptores de archivo (`150 → 1.090`) e hilos (`23 → 79`) y un salto de latencia p95 (`> 1 s`), mientras el servidor EC2 mantiene holgura de disco y memoria. Minutos después, esa saturación impacta la **capa de aplicación y negocio**, disparando los errores HTTP 5xx hasta `35 %` (`~442/min`), derribando la disponibilidad clínica y generando pérdidas directas de **USD 38.160 por evento**. Finalmente, la **capa de costos (FinOps)** cierra el ciclo de gobierno: cuantifica tanto el riesgo de no monitorear (**USD 114.480/año**) como los desvíos propios de la nube (pico de `$3,20/h` en RDS Producción y operación 24/7 innecesaria en RDS Desarrollo), demostrando que un stack de **USD 25,61/mes** no solo protege los SLA clínicos sino que se autofinancia **7,6 veces** mediante optimización activa.

---

## 7. Conclusiones

La arquitectura implementada cierra de forma definitiva la brecha de visibilidad expuesta en el post-mortem de Clínica NovaSalud. Si este sistema hubiese estado operativo durante el incidente de Nivel 1, las gráficas de Prometheus habrían expuesto la fuga de descriptores de archivo y el aumento de latencia p95 en los primeros segundos posteriores al minuto 3, y la alarma de CloudWatch (`>= 12 errores/min`) habría despachado el correo SNS al equipo SRE antes del minuto 5 —al menos dos minutos antes de que el primer paciente llamara a soporte en el minuto 7— permitiendo ejecutar el reinicio controlado de manera temprana y contener la pérdida económica y el deterioro del SLA de `99 %`.

Desde la perspectiva gerencial, la integración de métricas técnicas, de negocio y financieras en un modelo gobernado por etiquetas y presupuestos diarios convierte a la observabilidad de un centro de gasto en un habilitador rentable: con una inversión de **USD 25,61/mes** y un ahorro inmediato de **USD 194,94/mes** por apagado programado de RDS Desarrollo, Clínica NovaSalud obtiene protección auditable frente a pérdidas potenciales de **USD 114.480 anuales** y una base escalable para evolucionar hacia servicios gestionados multi-AZ conforme crezca su demanda transaccional.