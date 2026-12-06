# Justificación de la arquitectura y costos

> Completa esta plantilla y colócala en tu repositorio como `justificacion-arquitectura.md`. Incluye un resumen en la sección Desarrollo de tu `README.md` (punto 6.7 de la guía general).
>
> Cada decisión debe apoyarse en un SLA/SLO de tu EP1, en un dato de tu simulación o en un costo concreto. No escribas solo "es más fácil" o "es más moderno".

**Nombre del estudiante:** ____________________
**Empresa y rubro (EP1):** ____________________

---

## 1. Problema que la arquitectura debe resolver

Describe en tres o cuatro líneas el problema operativo del post-mortem. Incluye el SLA o SLO afectado y el impacto económico registrado.

> ...

---

## 2. Herramienta por función

Para cada función de la arquitectura, indica la herramienta, el indicador de la pauta que evidencia y por qué la elegiste.

| Función | Herramienta | Indicador de la pauta | Por qué esta herramienta |
|---|---|---|---|
| Métricas de infraestructura | CloudWatch Agent (memoria y disco) y métrica nativa de EC2 (CPU) para la instancia; Prometheus con el simulador para consultas PromQL | 1, 3, 4 | |
| Visualización técnica y de negocio | Grafana | 13 | |
| Logs de la aplicación | CloudWatch Agent y CloudWatch Logs | 6, 14 | |
| Métrica personalizada desde logs | Filtro métrico de CloudWatch | 6, 7, 14 | |
| Alarma y notificación | CloudWatch Alarms y SNS | 7, 10 | |
| Costos | Telemetría de costos (`inyector_telemetria_finops.py`) leída desde CloudWatch | 9, 15, 16 | |
| Atribución de gastos | Etiquetas (tags) de AWS | 8 | |
| Control de presupuesto de costos | Alarma de CloudWatch sobre `UnblendedCost`, con periodo diario y umbral igual al presupuesto diario (presupuesto mensual ÷ 30) | 9, 16 | |

---

## 3. Umbrales de alerta

Para cada umbral, relaciónalo con el SLA o SLO de tu EP1.

| Indicador | SLO o SLA de la EP1 | Umbral elegido | Justificación | Dónde se alerta (Grafana / CloudWatch) |
|---|---|---|---|---|
| Errores 5xx (alarma de CloudWatch, paso 8) | | | | |
| Errores 5xx (alerta de Grafana, paso 12) | | | | |
| Presupuesto diario de costo (alarma, paso 15) | | | | |

---

## 4. Costos y relación costo-beneficio

- **Costo mensual estimado del entorno de observabilidad:** ______
- **Supuestos del cálculo** (instancia, CloudWatch, SNS, periodo de retención): ______
- **Dimensiones de costo (tiempo, producto y región) y su relación con el desempeño:** ______
- **Pérdidas registradas en el post-mortem (usa la fila de tu rubro en `post-mortem-eft.md`):** ______
- **Proyección para el mismo período:** ______
- **Medida de optimización propuesta y ahorro mensual estimado:** ______
- **Conclusión del análisis costo-beneficio:** ______

---

## 5. Limitaciones y riesgos

| Limitación o riesgo | Impacto en el monitoreo | Probabilidad (baja, media, alta) | Mitigación o declaración |
|---|---|---|---|
| Sin acceso a Billing ni Cost Explorer (rol `labrole`) | | | |
| Costos simulados por el inyector, no facturación real | | | |
| | | | |

---

## 6. Conclusión

Responde en tres frases: qué detecta tu arquitectura, qué decisión permite tomar a la gerencia y qué condición cambiaría tu diseño.

> ...
