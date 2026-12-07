# Justificación de la arquitectura y costos

**Nombre del estudiante:** Ignacio David Sariego Sepúlveda
**Empresa y rubro (EP1):** Clínica NovaSalud — Rubro: `Clinica`

---

## 1. Declaración de uso de IA

En el desarrollo de esta Evaluación Final Transversal se utilizó inteligencia artificial generativa únicamente como apoyo puntual en tareas técnicas acotadas, manteniendo el diseño, despliegue y validación empírica de forma directa sobre el entorno de laboratorio:

* **Herramienta utilizada:** Google Gemini.
* **Propósito:** Apoyo exclusivo en la optimización de consultas PromQL, la documentación comentada de los archivos de configuración (`prometheus.yml`, `docker-compose.yml` y la tabla explicativa de `agente.json`) y la verificación de cálculos de costos, ROI y proyecciones financieras FinOps.
* **Prompts representativos utilizados:**
  1. *"Optimiza tres consultas PromQL para monitorear descriptores de archivo abiertos, latencia p95 por endpoint y porcentaje de errores HTTP 5xx del rubro Clinica."*
  2. *"Comenta línea por línea `prometheus.yml` y `docker-compose.yml` explicando la lógica técnica de cada ajuste, y redacta la tabla explicativa de claves para `agente.json`."*
  3. *"Verifica los cálculos de costo mensual y anual del entorno de observabilidad en `us-east-1` con una instancia `t3.small`, su contraste frente a las pérdidas anuales del rubro Clinica y el ahorro mensual estimado por apagado programado en Desarrollo."*

---

## 2. Herramienta por función

| Función | Herramienta | Indicador de la pauta | Por qué esta herramienta |
|---|---|---|---|
| Métricas de infraestructura | CloudWatch Agent (memoria y disco en `SRELab/EC2`) y métrica nativa de EC2 (`AWS/EC2` CPU) para la instancia; Prometheus (`localhost:8000/metrics`) con el simulador para consultas PromQL | 1, 3, 4 | Separa con precisión la saturación del host frente a la del proceso: las métricas nativas de EC2 + CloudWatch Agent demuestran que la máquina mantiene CPU, disco (~24 %) y memoria (~22 %) estables, mientras Prometheus con scraping cada 15 s captura la fuga temprana de descriptores de archivo (`>500`), hilos (`>60`) y latencia p95 (`>1 s`) antes de que el error 5xx impacte a los pacientes. |
| Visualización técnica y de negocio | Grafana (contenerizado en `grafana:10.0.3` conectado a Prometheus y CloudWatch) | 13 | Centraliza en un solo plano tres vistas con lenguajes diferenciados y semaforización basada en SLA/SLO: técnica para SRE (*Infraestructura*), ejecutiva de impacto clínico (*Negocio*) y financiera (*Costos FinOps*), integrando tanto series de 15 s de Prometheus como series históricas de 13 días de CloudWatch. |
| Logs de la aplicación | CloudWatch Agent y Amazon CloudWatch Logs (`/sre-lab/transacciones`) | 6, 14 | Desacopla el almacenamiento de `sre_transactions.log` de la instancia EC2 mediante envío en tiempo real con retención acotada de 7 días (control FinOps), garantizando trazabilidad auditable y consultas agregadas con Logs Insights incluso si el proceso o el servidor se reinician. |
| Métrica personalizada desde logs | Filtro métrico de CloudWatch (`SRELab/Incidente` → `EventosIncidente`) | 6, 7, 14 | Transforma eventos JSON de error (`ERROR` / HTTP 5xx) en una serie numérica contada por minuto directamente en el pipeline de ingesta de AWS, permitiendo evaluar matemáticamente el SLO de $\le 1\text{ \%}$ (12 errores/min a 20 RPS) sin depender de consultas manuales. |
| Alarma y notificación | CloudWatch Alarms (`alarma-errores-incidente-eft`) y Amazon SNS (`Alertas-Criticas-SRE`) | 7, 10 | Elimina la detección reactiva por reclamos de pacientes (minuto 7 en el post-mortem): evalúa la métrica personalizada cada 60 s y dispara un correo automatizado a soporte apenas se supera el umbral SLO, reduciendo el MTTD a ~1–2 minutos. |
| Costos | Telemetría de costos (`inyector_telemetria_finops.py`) leída desde CloudWatch (`FinOpsLab/Costos` → `UnblendedCost`) | 9, 15, 16 | Permite modelar y analizar 13 días de gasto horario por ambiente (`Produccion` y `Desarrollo`) y servicio (`RDS`, `EC2`, `S3`, `Lambda`, `APIGateway`, `CloudWatch`) dentro de las restricciones de permisos de AWS Academy (`labrole`), haciendo visible la anomalía de RDS (`$3.20/h` el 29/11) y el uso 24/7 en Desarrollo. |
| Atribución de gastos | Etiquetas (`tags`) de AWS estandarizadas (`Project`, `Rubro`, `Environment`, `Owner`) | 8 | Estandariza la imputación exacta de gastos operativos sobre el 100 % de los recursos desplegados (EC2, EBS, Security Group, Log Group, SNS y ambas alarmas), evitando recursos huérfanos sin centro de costo y habilitando auditorías automatizadas vía `resourcegroupstaggingapi`. |
| Control de presupuesto de costos | Alarma de CloudWatch (`alarma-costo-eft`) sobre `UnblendedCost`, con periodo diario y umbral igual al presupuesto diario (presupuesto mensual ÷ 30) | 9, 16 | Establece un control preventivo frente a desvíos financieros (como el pico de `$3.20/h` en RDS Producción o consumos sostenidos fuera de presupuesto), notificando vía SNS antes de cerrar el ciclo mensual de facturación. |

---

## 3. Umbrales de alerta

| Indicador | SLO o SLA de la EP1 | Umbral elegido | Justificación | Dónde se alerta (Grafana / CloudWatch) |
|---|---|---|---|---|
| Errores 5xx (alarma de CloudWatch, paso 8) | SLO de errores 5xx $\le 1\text{ \%}$ por minuto (y protección del SLA de disponibilidad mensual de $99\text{ \%}$) | $\ge 12\text{ eventos/min}$ en `EventosIncidente` (periodo de 1 minuto) | Con un tráfico nominal de `20 RPS` (`1.200 peticiones/min` según `escenario_eft.json`), el régimen normal de $0{,}5\text{ \%}$ genera ~6 errores/min y el límite exacto del SLO ($1\text{ \%}$) corresponde a **12 errores/min**. Disparar en `>= 12` separa limpiamente el ruido normal del inicio de la rampa del incidente (que alcanza 35 % / ~420 errores/min), reduciendo el MTTD de 7 minutos a menos de 2 minutos. | CloudWatch (`alarma-errores-incidente-eft`) → notificación SNS (`Alertas-Criticas-SRE`) |
| Errores 5xx (alerta de Grafana, paso 12) | SLO de errores 5xx $\le 1\text{ \%}$ por minuto (advertencia) y severidad crítica en $> 5\text{ \%}$ (consumo acelerado del error budget de 432 min/mes) | Advertencia visual en $1\text{ \%}$; estado crítico `Firing` al superar $5\text{ \%}$ en tasa de atenciones fallidas | Mantiene visibilidad temprana en el panel desde la violación del SLO ($1\text{ \%}$ amarillo) y activa la alerta visual `Firing` al cruzar el $5\text{ \%}$ (rojo), evitando falsos positivos ante micro-fluctuaciones transitorias y confirmando un incidente real con impacto directo en `/api/auth` y `/api/triage`. | Grafana (Regla de alerta visual en estado `Firing` + semaforización en Dashboard de Negocio) |
| Presupuesto diario de costo (alarma, paso 15) | Gobierno FinOps y control de desviación presupuestaria mensual de infraestructura cloud | Umbral diario equivalente al presupuesto mensual ÷ 30 (`$30 USD/día` para presupuesto base de `$900 USD/mes` en RDS Producción, complementado con umbral horario visual de `$1.50/h` amarillo y `$1.86/h` rojo) | La línea base de RDS Producción promedia `~$1.00/h` (`~$24 USD/día`, con `$326 USD` acumulados en 13 días). Fijar la alerta sobre el tope diario detecta desvíos sostenidos o picos anómalos (como el evento del 29/11 que escaló a `$3.20/h`) sin esperar al cierre de factura mensual. | CloudWatch (`alarma-costo-eft` → SNS) y Grafana (Dashboard Costos FinOps con líneas de `$1.50/h` y `$1.86/h`) |

---

## 4. Costos y relación costo-beneficio

- **Costo mensual estimado del entorno de observabilidad:** **USD 25,61 / mes** (**USD 307,32 / año**).
- **Supuestos del cálculo** (precios públicos On-Demand en `us-east-1`, operación continua 24/7 = 730 h/mes):
  - **Cómputo EC2 (`t3.small`, 2 vCPU / 2 GiB RAM para Prometheus + Grafana + Agente):** $730\text{ h} \times \text{USD } 0{,}0208/\text{h} = \mathbf{\text{USD } 15{,}18/\text{mes}}$.
  - **Almacenamiento EBS (`gp3`, 20 GB con rotación TSDB a 15 días):** $20\text{ GB} \times \text{USD } 0{,}08/\text{GB} = \mathbf{\text{USD } 1{,}60/\text{mes}}$.
  - **CloudWatch Logs (`/sre-lab/transacciones`, ingesta ~2 GB/mes + retención 7 días + consultas Logs Insights):** $\mathbf{\text{USD } 1{,}13/\text{mes}}$.
  - **Métricas personalizadas en CloudWatch (~15 métricas activas en `SRELab/*` y `FinOpsLab/Costos` a USD 0,30 c/u):** $\mathbf{\text{USD } 4{,}50/\text{mes}}$.
  - **CloudWatch Alarms y Dashboard (2 alarmas estándar × USD 0,10 + 1 dashboard × USD 3,00):** $\mathbf{\text{USD } 3{,}20/\text{mes}}$.
  - **Amazon SNS (notificaciones por correo electrónico `< 1.000/mes`, cubiertas en capa gratuita):** $\mathbf{\text{USD } 0{,}00/\text{mes}}$.
- **Dimensiones de costo (tiempo, producto y región) y su relación con el desempeño:**
  - **Tiempo:** Determina tanto el costo de cómputo continuo (730 h/mes en instancias 24/7) como la retención de telemetría (15 días en Prometheus y 7 días en CloudWatch Logs). A mayor retención o granularidad (p. ej., métricas de alta resolución de 1 s en CloudWatch), crece el costo sin mejora proporcional en el diagnóstico operativo; mantener 15 s en Prometheus local y 60 s en CloudWatch equilibra precisión y gasto.
  - **Producto (servicio):** El gasto se concentra en servicios administrados con estado como **RDS (`$326` en 13 días, 46 % del gasto de Producción)** y **EC2 (`$200`, 28 %)**, mientras que servicios serverless o auxiliares (**S3 `$83,2`**, **Lambda `$40,0`**, **API Gateway `$33,3`**, **CloudWatch `$26,5`**) representan una fracción menor. Usar Prometheus y Grafana open-source sobre una única instancia `t3.small` evita licencias SaaS por host/métrica y mantiene CloudWatch acotado a logs, alarmas críticas y telemetría FinOps.
  - **Región:** Desplegar en **`us-east-1` (Norte de Virginia)** ofrece la tarifa más competitiva de AWS (aproximadamente 25 % a 35 % más económica que regiones sudamericanas como `sa-east-1` en cómputo y almacenamiento), aceptando una latencia de red ligeramente mayor solo en el plano de monitoreo, sin afectar el plano de datos clínico.
- **Pérdidas registradas en el post-mortem (rubro `Clinica` en `post-mortem-eft.md`):**
  - 260 transacciones no completadas × USD 120 ticket promedio = **USD 31.200**
  - Penalidades SLA = **USD 6.000**
  - Recuperación (4 horas × 4 personas × USD 60/h) = **USD 960**
  - **Pérdida total por incidente = USD 38.160**
- **Proyección para el mismo período:** Con una frecuencia histórica de **3 incidentes al año**, la exposición anual sin observabilidad es de **USD 114.480 / año** (promedio de **USD 9.540 / mes**), frente a un gasto de observabilidad de **USD 307,32 / año** (**USD 25,61 / mes**).
- **Medida de optimización propuesta y ahorro mensual estimado:** En el dashboard *Costos FinOps* se observa que mientras **EC2 Desarrollo** ya opera con encendido/apagado en horario hábil, **RDS Desarrollo** corre 24/7 a un promedio de **USD 0,38/h** (**~USD 277,40/mes**) incluso de madrugada y fines de semana sin actividad. Implementar apagado programado mediante **AWS Instance Scheduler (EventBridge + Lambda)** para mantener RDS Desarrollo activo solo 10 h/día de lunes a viernes (50 h/semana vs. 168 h/semana; ~513 horas apagadas al mes) genera un ahorro estimado de **$513\text{ h} \times \text{USD } 0{,}38/\text{h} = \mathbf{\text{USD } 194{,}94/\text{mes}}$** (**USD 2.339,28 / año**).
- **Conclusión del análisis costo-beneficio:** La inversión anual en observabilidad (**USD 307,32**) representa apenas el **0,81 %** del costo de un solo incidente (**USD 38.160**) y el **0,27 %** de las pérdidas anuales proyectadas (**USD 114.480**). Evitar aunque sea un único incidente al año entrega un retorno neto de **USD 37.852,68** ($\text{ROI} = 12.317\text{ \%}$), y al sumar la optimización de RDS Desarrollo (**USD 194,94/mes**), el ahorro FinOps **autofinancia 7,6 veces** el costo completo del stack de observabilidad (**USD 25,61/mes**), dejando un excedente operativo mensual de **+USD 169,33** incluso antes de contabilizar la mitigación de incidentes.

---

## 5. Limitaciones y riesgos

| Limitación o riesgo | Impacto en el monitoreo | Probabilidad (baja, media, alta) | Mitigación o declaración |
|---|---|---|---|
| Sin acceso a Billing ni Cost Explorer (rol `labrole`) | Impide consultar facturación real y reportes nativos de AWS Cost Explorer dentro del entorno de AWS Academy. | Alta | Se declara explícitamente el alcance teórico del análisis financiero; la atribución real se valida vía `resourcegroupstaggingapi` (CloudShell), el monitoreo de costos usa telemetría inyectada en `FinOpsLab/Costos` y la proyección utiliza tarifas públicas vigentes de AWS en `us-east-1`. |
| Costos simulados por el inyector, no facturación real | Las anomalías (`$3.20/h` en RDS el 29/11) y acumulados de 13 días representan un escenario controlado y no cargos reales en tarjeta corporativa. | Alta | En paso a producción se sustituye el inyector por AWS Cost Explorer API, AWS Budgets y reportes CUR (Cost and Usage Reports) en S3, conservando exactamente la misma taxonomía de tags (`Project`, `Rubro`, `Environment`, `Owner`) y umbrales FinOps. |
| Punto único de fallo en la instancia EC2 de observabilidad | Si la instancia EC2 que aloja Prometheus y Grafana cae, se pierde temporalmente el acceso a dashboards locales durante la recuperación. | Media | Los datos críticos de logs, métricas de negocio (`SRELab/BusinessAPI`), métricas de error (`EventosIncidente`) y alarmas SNS residen de forma desacoplada en AWS CloudWatch (servicio gestionado multi-AZ). Adicionalmente, los volúmenes Docker y `restart: unless-stopped` protegen la configuración tras reinicios. |
| Ventana de retención acotada (7 días en CloudWatch Logs y 15 días en Prometheus TSDB) | Limita análisis forenses históricos de largo plazo directamente sobre el almacenamiento caliente. | Baja | Mantiene bajo control el costo de almacenamiento EBS y CloudWatch; para cumplimiento normativo de largo plazo en Clínica NovaSalud se recomienda archivar logs automáticamente en Amazon S3 con políticas de ciclo de vida hacia S3 Glacier. |

---

## 6. Conclusión

> Esta arquitectura detecta en menos de dos minutos tanto los síntomas tempranos de infraestructura del proceso (fuga de descriptores de archivo, hilos y latencia p95) como su propagación a errores 5xx de negocio y anomalías financieras de nube, cerrando por completo la ceguera operativa del incidente de Nivel 1. Con esa trazabilidad unificada y el respaldo FinOps, la gerencia de Clínica NovaSalud puede aprobar con respaldo matemático una inversión de USD 25,61/mes —autofinanciable 7,6 veces mediante el apagado programado de RDS Desarrollo— para proteger hasta USD 114.480 anuales en ingresos, penalidades SLA y continuidad clínica. El diseño debería evolucionar hacia una topología de alta disponibilidad con Amazon Managed Prometheus/Grafana (o clúster dedicado multi-AZ) y AWS Budgets nativo si el volumen transaccional supera los 200 RPS, se incorporan múltiples cuentas AWS o el SLA regulatorio exige retención auditable superior a 90 días.