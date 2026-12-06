# Evaluación Final Transversal (EFT) · Guía general

Como **Ingeniero de Observabilidad e Infraestructura**, debes levantar el sistema de monitoreo para el incidente de Nivel 1 de la empresa que definiste en la EP1, diagnosticarlo con dashboards y alertas, y defender la solución ante la gerencia.

Esta EFT tiene **una sola instrucción**: integras en un mismo sistema las herramientas vistas durante el semestre. Esa solución permite evidenciar los **16 indicadores de la pauta**.

Todo el material que necesitas está en esta carpeta. No requieres archivos de otras evaluaciones: el post-mortem de referencia está en `post-mortem-eft.md`.

Los pasos están en `guia-paso-a-paso.md`. Esta guía explica qué entregas, cómo se organiza el informe y dónde se evidencia cada indicador.

---

## 1. Qué entregas

| Parte | Formato | Contenido | Ponderación |
|---|---|---|---|
| **Parte I: Encargo técnico** | Repositorio **público** de GitHub | `README.md` como informe técnico, configuraciones comentadas, capturas de alarmas y alertas disparadas, y GIFs o videos de los dashboards | 30 % |
| **Parte II: Presentación** | Defensa oral de 10 a 15 minutos, modalidad reunión ejecutiva, en PowerPoint | Apoyo visual con los GIFs, capturas y métricas de tu repositorio. **Sin consola en vivo.** | 70 % |

El `README.md` tiene estas secciones, en este orden:

1. **Declaración de uso de IA:** al inicio del informe. Indica si usaste IA, qué herramienta, para qué propósito y los prompts utilizados.
2. **Introducción:** modelo de negocio y rubro de tu empresa.
3. **Planteamiento del problema:** análisis del post-mortem y del comportamiento anómalo simulado. Indica qué **acuerdos de servicio (SLA)** e **indicadores de nivel de servicio (SLO)** de tu EP1 se afectaron.
4. **Objetivos de la observabilidad:** qué quieres lograr frente a esos problemas.
5. **Desarrollo de la solución:** arquitectura integral y las subsecciones de la sección 6 de esta guía.
6. **Conclusiones:** argumentación reflexiva sobre el impacto de la observabilidad implementada y cómo tu modelo habría detectado el incidente de forma temprana.

---

## 2. Componentes de esta carpeta

| Componente | Archivo | Pasos de la guía |
|---|---|---|
| Simulador de incidente (también actúa como exporter propio) | `simulador_incidente_eft.py`, `escenario_eft.json`, `requirements-eft.txt` | 1, 2, 3, 8, 12, 16 |
| Stack de Prometheus y Grafana | `docker-compose.yml`, `prometheus.yml` | 4, 5, 10, 11, 12 |
| CloudWatch Agent (logs, memoria y disco) | `file_amazon-cloudwatch-agent.json` | 6, 7, 9, 11, 14 |
| Telemetría de costos | `inyector_telemetria_finops.py` | 1, 11, 15, 16 |
| Post-mortem de referencia | `post-mortem-eft.md` | 11, 15 |
| Plantilla de justificación | `plantilla-justificacion-arquitectura.md` | 15, 17 |

---

## 3. Arquitectura de la solución

```
Simulador de incidente EFT (simulador_incidente_eft.py)
   ├─► /metrics (localhost:8000) ──► Prometheus (:9090) ──► Grafana (:3000)
   │                          ├─ Dashboard Infraestructura (métricas del proceso)
   │                          ├─ Dashboard Negocio
   │                          ├─ Dashboard Costos/Pérdidas ◄── CloudWatch (FinOpsLab/Costos)
   │                          └─ Alerta visual (Firing)
   ├─► sre_transactions.log ──► CloudWatch Agent ──► Grupo de logs /sre-lab/transacciones
   │                              ├─► Filtro métrico ──► Métrica personalizada ──► Alarma ──► SNS (correo)
   │                              └─► Dashboard unificado de CloudWatch (Logs Insights)
   └─► put_metric_data (--cloudwatch) ──► SRELab/BusinessAPI

Instancia EC2 ──► CPU (AWS/EC2, nativa) y memoria y disco (CloudWatch Agent, SRELab/EC2) ──► CloudWatch ──► Grafana (Dashboard Infraestructura)
Inyector de costos (inyector_telemetria_finops.py) ──► CloudWatch (FinOpsLab/Costos)
Etiquetas (tags) en todos los recursos AWS desplegados
```

---

## 4. Indicadores de la pauta y dónde se evidencian

| # | Peso | Indicador de la pauta | Paso de la guía |
|---|---|---|---|
| 1 | 3 % | Integra infraestructura, aplicación y costos en el plan de mejora, justificando su correlación | 11, 15 y sección 6.7 de esta guía |
| 2 | 3 % | Umbrales de alerta fundamentados en los SLA/SLO de tu EP1 | 8, 12 y plantilla de arquitectura, sección 3 |
| 3 | 5 % | Orígenes de datos y targets configurados en Prometheus, con ingesta efectiva | 4 |
| 4 | 3 % | Al menos 3 consultas PromQL optimizadas que identifiquen fallas de infraestructura | 5 |
| 5 | 2 % | Archivos de configuración comentados, con la lógica técnica de cada ajuste | 4, 6 |
| 6 | 5 % | Dashboard unificado en CloudWatch con métricas críticas obtenidas del procesamiento de logs | 7, 9, 16 |
| 7 | 5 % | Alarma en CloudWatch ligada a la métrica personalizada, con notificación SNS al soporte | 7, 8 |
| 8 | 2 % | Etiquetas en todos los recursos AWS desplegados | 13 |
| 9 | 2 % | Proyección de gastos del entorno con datos del post-mortem | 15 |
| 10 | 9 % | Justificación de la configuración de alertas durante la defensa | 8, 12, 17 |
| 11 | 9 % | Demostración de la eficacia de la arquitectura frente al incidente | 14, 16, 17 |
| 12 | 9 % | Discurso técnico-gerencial adaptado a la audiencia | 11, 17 |
| 13 | 9 % | Dashboards y alertas visuales de Grafana | 11, 12, 16 |
| 14 | 18 % | Trazabilidad de la métrica personalizada dentro de AWS, desde el log hasta la alarma | 14 |
| 15 | 8 % | Dashboard de costos con evidencias visuales | 1, 11, 15, 16 |
| 16 | 8 % | Defensa de la estrategia FinOps | 13, 15, 17 |

---

## 5. Requisitos mínimos de los dashboards

- Al menos **3 paneles** por dashboard, con tipos de visualización distintos (serie de tiempo, estadística, medidor, tabla, barras).
- **Lenguaje adaptado:** técnico en Infraestructura, ejecutivo en Negocio y Costos/Pérdidas.
- **Gráficos autoexplicativos:** título, ejes etiquetados y unidades de medida.
- **Semaforización:** umbrales con colores basados en los SLA/SLO de tu EP1.

---

## 6. Desarrollo de la solución: qué debe contener

Antes de las subsecciones, incluye la **arquitectura integral**: el diagrama de tu solución y una explicación técnica de cómo se conectan sus componentes.

Después, incluye estas subsecciones, en las que explicas la configuración y su lógica:

- **6.1 Métricas de infraestructura:** cómo se extraen las métricas de la instancia EC2 (CPU nativa de EC2 y memoria y disco con el CloudWatch Agent), cómo se extraen las del proceso (Prometheus sobre el simulador) y tus consultas PromQL.
- **6.2 Instrumentación y logs:** cómo el simulador de incidente genera los logs y las métricas de negocio, cómo el CloudWatch Agent los envía y cómo el inyector registra los costos.
- **6.3 Alarmas, notificaciones y umbrales:** diferencia entre métrica, umbral y SLO; los umbrales fundados en tu SLA/SLO y en la línea base medida en régimen normal; la alarma de CloudWatch con su notificación SNS y la alerta visual de Grafana.
- **6.4 Estrategia FinOps:** etiquetado de recursos, dimensiones de costo (tiempo, producto y región), análisis de costos teórico, umbral de presupuesto, proyección frente a las pérdidas del post-mortem y una medida de optimización con su ahorro estimado. El laboratorio no permite consultar Billing ni Cost Explorer, así que esta parte se basa en la telemetría del inyector y en precios públicos de AWS.
- **6.5 Evidencias dinámicas:** GIF o video de los dashboards reaccionando al incidente simulado.
- **6.6 Requisitos mínimos de los dashboards:** cómo cumple cada dashboard los requisitos de la sección 5 de esta guía.
- **6.7 Justificación de la arquitectura:** resumen de `plantilla-justificacion-arquitectura.md`, con la correlación entre infraestructura, aplicación y costos, argumentada a partir del post-mortem y de la lógica del servicio.

---

## 7. Entregables del repositorio público

```
ADY1103-EFT-<tu-apellido>/
├── README.md                          # Informe técnico (estructura de la sección 1)
├── .gitignore                         # Excluye claves, logs y entornos (paso 18)
├── docker-compose.yml                 # Comentado (paso 4)
├── prometheus.yml                     # Comentado (paso 4)
├── agente.json                        # Configuración del agente, con tabla de claves en el README (paso 6)
├── justificacion-arquitectura.md      # Plantilla completada
└── evidencias/
    ├── prometheus/                    # Capturas de targets y consultas PromQL (pasos 4 y 5)
    ├── dashboards/                    # GIFs o videos de los dashboards y capturas de los paneles (pasos 11 y 16)
    ├── alertas/                       # Capturas de la alarma, el correo y la alerta Firing (pasos 8 y 12)
    ├── trazabilidad/                  # Capturas numeradas del paso 14
    └── costos/                        # Capturas de la alarma de costo y del dashboard de costos (paso 15)
```

Comenta línea por línea cada archivo de configuración. Si el formato no admite comentarios (como JSON), documenta cada clave en una tabla dentro de tu `README.md`.

Esta carpeta no es tu repositorio. Copia allí `docker-compose.yml`, `prometheus.yml` y `agente.json`, ya comentados o documentados, y sube todo al repositorio público.

---

## 8. Parte II: presentación (10 a 15 minutos)

Defiendes la solución en modalidad de reunión ejecutiva, sin abrir la consola de AWS ni Grafana. Dirígete al docente como si fuera la gerencia: tú eres el consultor. Usa una presentación en PowerPoint y solo los GIFs, capturas y métricas de tu repositorio. Orden sugerido:

1. Contexto, SLA y SLO afectados.
2. GIFs de los dashboards durante el incidente.
3. Alerta en Firing de Grafana y alarma de CloudWatch con el correo recibido.
4. Trazabilidad de la métrica personalizada, desde el log hasta la alarma.
5. Costos de la solución contrastados con las pérdidas del post-mortem.
6. Conclusión y decisiones que propones a la gerencia.

---

## 9. Checklist antes de entregar

- [ ] Repositorio **público**, accesible sin iniciar sesión, con su enlace entregado (paso 18).
- [ ] Declaración de uso de IA al inicio del `README.md`.
- [ ] Introducción, planteamiento con SLA/SLO afectados, objetivos, desarrollo (arquitectura integral y 6.1 a 6.7) y conclusiones.
- [ ] `docker-compose.yml`, `prometheus.yml` y `agente.json` comentados o documentados, sin claves `.pem`, credenciales ni `.env`.
- [ ] Targets de Prometheus en estado UP (`prometheus` y `simulador_negocio`), ingesta verificada y tres consultas PromQL de infraestructura con captura.
- [ ] Filtro métrico, alarma en estado ALARM y correo SNS recibido.
- [ ] Dashboard unificado en CloudWatch con widget de Logs Insights.
- [ ] Tres dashboards en Grafana con al menos 3 paneles cada uno, unidades, ejes etiquetados y colores por SLO.
- [ ] Alerta visual de Grafana en estado Firing con captura.
- [ ] Etiquetas en todos los recursos AWS desplegados (o declaración de los que no admiten etiquetas).
- [ ] Dimensiones de costo (tiempo, producto y región) explicadas, con captura de la alarma de costo (umbral de presupuesto) y una medida de optimización con su ahorro estimado. El análisis de costos es teórico: el laboratorio no permite Billing ni Cost Explorer.
- [ ] Trazabilidad completa en seis capturas numeradas.
- [ ] Proyección de costos contrastada con las pérdidas del post-mortem y párrafo de correlación entre capas.
- [ ] GIF o video de cada dashboard.
- [ ] Presentación en PowerPoint de 10 a 15 minutos para audiencia mixta, sin consola en vivo.

---

## 10. Limpieza

Al terminar, borra alarmas y dashboards de prueba que no formen parte de tu entrega. Detén el simulador con `Ctrl+C` y los contenedores, termina la instancia cuando ya no la necesites y pulsa **End Lab** en el Learner Lab.
