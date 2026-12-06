# Guía paso a paso · EFT

Lee antes la guía general (`README.md`). Este documento indica qué hacer en cada paso y qué evidencia guardar. Entre paréntesis aparece el indicador de la pauta que cada paso evidencia.

Todo lo que necesitas está en la carpeta `10_Evaluacion_Final_Transversal/`. Ejecuta los comandos desde esa carpeta, salvo que se indique otra. Donde aparezca `<TU-REGION>`, usa la región de tu laboratorio (por ejemplo, `us-east-1`).

Usa `tmux` para mantener cada proceso en su propia sesión. Usa la **misma región** de AWS y el **mismo rubro** en todos los pasos.

**Evidencias.** Guarda en tu computador todas las capturas y los GIFs, en una carpeta `evidencias/` con las subcarpetas que indica cada paso. No los dejes solo en la instancia: el paso 18 los sube al repositorio público desde tu computador.

**Valores de referencia del curso.** Están definidos en `post-mortem-eft.md` y `escenario_eft.json`:
- SLA de disponibilidad: 99 % mensual. Equivale a un SLO de respuestas 5xx de 1 % por minuto.
- Régimen normal: 0,5 % de 5xx, unos 6 eventos ERROR por minuto con 20 peticiones por segundo.
- Umbral de referencia para la alarma del paso 8: 12 eventos por minuto (1 % de 1 200 peticiones).
- Umbral de referencia para la alerta de Grafana del paso 12: 1 %.

Puedes usar otros valores si los justificas con el SLA/SLO de tu EP1.

---

## Paso 0 · Preparar la instancia

1. En Learner Lab, pulsa **Start Lab** y espera a que el círculo se ponga verde.
2. Lanza una instancia en **EC2 → Launch instance** con estos valores:
   - **AMI:** Ubuntu Server 24.04 LTS.
   - **Tipo:** `t3.small`.
   - **Almacenamiento:** 20 GiB gp3 o más.
   - **Par de claves:** crea uno nuevo y descarga el `.pem`. Nunca lo subas al repositorio.
   - **Perfil de instancia IAM** (en *Advanced details*): `LabInstanceProfile`. Sin este perfil, CloudWatch rechaza las métricas y los logs.
3. **Grupo de seguridad:** abre SSH (22), Grafana (3000) y Prometheus (9090) **solo para "My IP"**. No los abras a `0.0.0.0/0` ni abras ningún otro puerto. El simulador (8000) no se abre: escucha solo dentro de la instancia.
4. Conéctate desde tu computador:

```bash
chmod 400 tu-clave.pem
ssh -i tu-clave.pem ubuntu@<IP-PUBLICA>
```

5. Instala las herramientas base, Docker incluido:

```bash
sudo apt-get update
sudo apt-get install -y git python3-venv python3-pip unzip tmux docker.io docker-compose-v2
sudo usermod -aG docker $USER
```

Cierra la sesión SSH y vuelve a entrar, porque el cambio de grupo necesita una sesión nueva. Luego verifica:

```bash
docker run --rm hello-world
docker compose version
```

6. Instala AWS CLI v2, configura la región y confirma tu identidad:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
aws configure set region <TU-REGION>
aws sts get-caller-identity
```

7. Clona el repositorio del curso y entra a la carpeta de la EFT:

```bash
git clone <URL-DEL-REPOSITORIO-DEL-CURSO>
cd <nombre-del-repositorio>/10_Evaluacion_Final_Transversal
```

---

## Paso 1 · Telemetría de costos (indicadores 9 y 15)

1. Crea el entorno virtual de Python y instala las dependencias. Este entorno sirve para el inyector y para el simulador:

```bash
python3 -m venv ~/venv-eft
source ~/venv-eft/bin/activate
pip install -r requirements-eft.txt
```

2. Inyecta la telemetría de costos. Usa el número de tu rubro (1 Banco, 2 Clinica, 3 Fintech, 4 Ecommerce, 5 Contabilidad) y el nombre exacto de tu empresa de la EP1:

```bash
python3 inyector_telemetria_finops.py --rubro <1-5> --empresa "<nombre exacto de tu empresa de la EP1>" --region <TU-REGION>
```

3. Usa siempre el mismo `--empresa` y el mismo rubro. Cambiarlos genera otra telemetría. Si el inyector indica que ya existe telemetría para ese rubro, no la repitas. Revisa lo que hay en CloudWatch con `--resumen`:

```bash
python3 inyector_telemetria_finops.py --rubro <1-5> --empresa "<nombre exacto de tu empresa de la EP1>" --region <TU-REGION> --resumen
```

El resumen muestra una fila por cada combinación de ambiente, servicio y región. Guarda esa tabla: la usarás en el paso 15.

No uses `--forzar`: CloudWatch no permite borrar datos métricos y los totales quedarían duplicados. Tampoco cambies el namespace para saltarte ese aviso: los pasos 11 y 15 leen `FinOpsLab/Costos`.

4. Confirma en la consola de CloudWatch la métrica `UnblendedCost` en el namespace `FinOpsLab/Costos`, con las dimensiones `Rubro`, `Environment`, `Service` y `Region`. Los valores van sin tilde (`Produccion`, `Desarrollo`). El inyector incluye una anomalía de sobreconsumo en uno de sus servicios, de 4 a 8 horas de duración. Búscala graficando cada serie de `UnblendedCost` en CloudWatch (periodo de 1 hora, rango de 2 semanas) y comparando cada bloque con el patrón diario de su serie. La tabla de `--resumen` no la destaca de forma fiable.

---

## Paso 2 · Simulador de incidente de la EFT

El simulador genera, en un solo proceso, las métricas de Prometheus, los logs JSON y, con `--cloudwatch`, las métricas de API de CloudWatch.

1. Inicia el simulador en una sesión de `tmux` llamada `simulador-eft`. Usa el mismo número de rubro que en el paso 1:

```bash
tmux new -s simulador-eft
source ~/venv-eft/bin/activate
python3 simulador_incidente_eft.py --rubro 1 --escenario escenario_eft.json --cloudwatch --region <TU-REGION>
```

Para dejar el simulador corriendo y salir de `tmux`, presiona `Ctrl+B` y luego `D`. Para volver: `tmux attach -t simulador-eft`.

**La ventana del incidente.** Cada ejecución corre el escenario una sola vez: 3 minutos de régimen normal, 8 minutos de incidente (la intensidad sube durante los primeros 2) y 3 minutos de recuperación (la intensidad baja durante los primeros 2). Después, régimen normal hasta que lo detengas. Para reiniciar, usa `Ctrl+C` y vuelve a ejecutar el mismo comando. Si al arrancar aparece un error de puerto ocupado, la ejecución anterior sigue viva: deténla primero. Los logs se acumulan en `sre_transactions.log`, así que las capturas deben corresponder a la ejecución que usas.

**Regla de los 5 minutos.** Las consultas `rate` de 5 minutos de Prometheus mezclan datos de la ejecución anterior. Reinicia el simulador solo cuando hayan pasado al menos 5 minutos desde el fin del incidente anterior (minuto 13 de esa ejecución). Así la línea base y la alerta no reciben el residuo de otro incidente.

| Paso | Qué necesita | Cómo preparar la ejecución |
|---|---|---|
| 8 | Alarma en `ALARM` y luego en `OK` | Reinicia el simulador antes de la prueba |
| 11 | Paneles con el incidente | Reinicia antes del paso y captura entre los minutos 3 y 13 |
| 12 | Línea base (primeros 3 minutos) y alerta en `Firing` (minuto 5 o 6) | Reinicia antes del paso; ambas mediciones salen de la misma ejecución |
| 14 | Métrica graficada y alarma en `ALARM` (capturas 04 y 05) | No reinicies: usa la ejecución del paso 8 y ajusta el rango de tiempo de CloudWatch a esa ventana |
| 16 | GIFs del incidente | Reinicia antes del paso y graba entre los minutos 3 y 13 |

---

## Paso 3 · Verificación del simulador

1. Confirma que el endpoint de métricas responde:

```bash
curl -s http://localhost:8000/metrics | grep http_requests_total | head -5
```

2. Confirma que `sre_transactions.log` crece. Ese archivo queda en la carpeta desde donde ejecutas el simulador. Cada línea es un evento JSON con los campos `timestamp`, `level`, `message`, `trx_id`, `client_id`, `rubro`, `endpoint`, `status_code`, `duration_ms` y `business_data`:

```bash
tail -n 2 sre_transactions.log
```

3. Confirma que `ApiLatency`, `ApiErrors` y `ApiAvailability` llegan a CloudWatch, en el namespace `SRELab/BusinessAPI`. La primera publicación ocurre al terminar el primer minuto.
4. Ten presente la línea de tiempo del escenario de referencia:
   - Los primeros **3 minutos** son de régimen normal. Las respuestas 5xx rondan el 0,5 %.
   - El incidente empieza a los 3 minutos. La intensidad sube durante 2 minutos hasta su máximo, a los **5 minutos**, con cerca del 35 % de respuestas 5xx.
   - Desde el minuto 11 la intensidad baja durante 2 minutos y vuelve a régimen normal hacia el minuto 13.
   - Después de eso, el simulador sigue en régimen normal hasta que lo detengas con `Ctrl+C`.

---

## Paso 4 · Prometheus y Grafana: targets e ingesta (indicadores 3 y 5)

1. Valida la sintaxis de `prometheus.yml`. Debe terminar con `SUCCESS`:

```bash
docker run --rm \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  --entrypoint promtool prom/prometheus:v2.45.0 \
  check config /etc/prometheus/prometheus.yml
```

2. Levanta Prometheus y Grafana:

```bash
docker compose up -d
docker compose ps
```

Los dos servicios deben aparecer como `running`. El `docker-compose.yml` usa `network_mode: host`, así que los contenedores se referencian como `localhost`. La opción `--storage.tsdb.retention.time=15d` define la rotación de datos de Prometheus: borra lo que tenga más de 15 días.

3. Copia `docker-compose.yml` y `prometheus.yml` a tu repositorio público y comenta cada línea de configuración de los dos archivos, explicando por qué tiene ese valor. La pauta pide comentarios línea por línea, no solo en el encabezado. Los comentarios no cambian la configuración.
4. Abre `http://<IP-PUBLICA>:9090/targets`. Los jobs `prometheus` y `simulador_negocio` deben estar en **UP**. Si `simulador_negocio` aparece **DOWN**, el simulador no está corriendo o no responde en el puerto 8000.
5. Confirma la ingesta: en `http://<IP-PUBLICA>:9090/graph`, ejecuta `http_requests_total`. Debe devolver series con las etiquetas `rubro`, `endpoint` y `status_code`.
6. Guarda las capturas de la página de targets y de la consulta en `evidencias/prometheus/`.

---

## Paso 5 · Consultas PromQL de fallas de infraestructura (indicador 4)

Incluye en tu informe **al menos tres consultas que identifiquen fallas de infraestructura**, con su captura de ejecución en Prometheus, guardada en `evidencias/prometheus/`. Las consultas deben usar funciones agregadas y ventanas de `rate` de al menos 1 minuto (cuatro veces el intervalo de recolección de 15 s), para que sean estables.

| Qué detecta | Consulta PromQL |
|---|---|
| Descriptores de archivo abiertos (suben con la fuga) | `max by (rubro) (max_over_time(process_fds_open[5m]))` |
| Latencia p95 por endpoint | `histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m])))` |
| Hilos activos | `max by (rubro) (process_threads)` |
| Resolución DNS | `max by (rubro) (network_dns_resolution_ms)` |
| Tasa de errores 5xx por rubro | `sum by (rubro) (rate(http_requests_total{status_code=~"5.."}[5m])) / sum by (rubro) (rate(http_requests_total[5m]))` |
| CPU del proceso | `avg by (rubro) (process_cpu_usage_percent)` |

Las métricas de la instancia EC2 (CPU, memoria y disco) no están en Prometheus. Se leen desde CloudWatch en los pasos 6 y 11.

---

## Paso 6 · CloudWatch Agent: logs y métricas de la instancia (indicadores 1, 5, 6 y 14)

1. Instala el CloudWatch Agent:

```bash
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
```

2. Genera la configuración `agente.json` con la ruta absoluta del log. Ejecuta el comando desde la misma carpeta donde corre el simulador, para que la ruta coincida:

```bash
sed "s|RUTA_ABSOLUTA_AL_LOG|$(pwd)/sre_transactions.log|" file_amazon-cloudwatch-agent.json > agente.json
cat agente.json
```

La configuración tiene tres bloques. `agent` fija el intervalo de recolección en 60 segundos. `metrics` envía a `SRELab/EC2` la memoria usada y el uso de disco de la raíz (`/`), con la dimensión `InstanceId`. `logs` envía el archivo del simulador al grupo `/sre-lab/transacciones`.

3. Carga la configuración e inicia el agente:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -c file:$(pwd)/agente.json -s

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

El estado debe ser `"status": "running"`. Si el agente no envía datos, revisa `sudo tail -n 50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log`.

4. Confirma que el grupo `/sre-lab/transacciones` recibe eventos:

```bash
aws logs describe-log-streams --log-group-name /sre-lab/transacciones \
  --order-by LastEventTime --descending --max-items 1
```

5. Espera unos 2 minutos y confirma que las métricas de memoria y disco llegan a CloudWatch:

```bash
aws cloudwatch list-metrics --namespace SRELab/EC2 --metric-name mem_used_percent
aws cloudwatch list-metrics --namespace SRELab/EC2 --metric-name disk_used_percent
```

6. Copia `agente.json` a tu repositorio y documenta cada clave en una tabla dentro de tu `README.md`. El JSON no admite comentarios.

---

## Paso 7 · Filtro métrico: de log a métrica personalizada (indicadores 6, 7 y 14)

1. Crea el filtro métrico sobre el grupo de logs:

```bash
aws logs put-metric-filter \
  --log-group-name "/sre-lab/transacciones" \
  --filter-name "errores-5xx-eft" \
  --filter-pattern '{ $.level = "ERROR" }' \
  --metric-transformations metricName=EventosIncidente,metricNamespace=SRELab/Incidente,metricValue=1,defaultValue=0
```

También puedes crearlo desde la consola: **CloudWatch → Log groups → /sre-lab/transacciones → Metric filters → Create metric filter**.

2. El patrón debe coincidir con un campo real de `sre_transactions.log`. Con el simulador de la EFT, los errores 5xx tienen `"level": "ERROR"`. Revisa un evento y ajusta el patrón si hace falta.
3. Documenta en tu `README.md` el namespace (`SRELab/Incidente`) y el nombre de la métrica (`EventosIncidente`), o los que hayas elegido.
4. Verifica que la métrica aparece en CloudWatch y que su gráfico responde a los eventos del incidente.

Esta métrica es la que alimenta la alarma del paso 8 y el dashboard unificado del paso 9.

---

## Paso 8 · Alarma y notificación SNS (indicadores 2, 7 y 10)

1. Crea el tema de SNS y suscribe tu correo:

```bash
aws sns create-topic --name Alertas-Criticas-SRE
aws sns subscribe --topic-arn <ARN-DEL-TOPICO> \
  --protocol email --notification-endpoint <tu-correo>
```

Abre el correo que llega de AWS y **confirma la suscripción**. Sin confirmarla, no recibirás notificaciones.

2. Crea la alarma sobre la **métrica del paso 7**. El umbral lo defines tú:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "alarma-errores-incidente-eft" \
  --namespace SRELab/Incidente \
  --metric-name EventosIncidente \
  --statistic Sum --period 60 --evaluation-periods 1 \
  --threshold <TU-UMBRAL> \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions <ARN-DEL-TOPICO-SNS>
```

3. Define el umbral, el periodo y las evaluaciones, y justifícalos en tu `README.md`. Esta alarma cuenta eventos por minuto, así que su umbral depende del tráfico. Con el escenario de referencia, el régimen normal genera unos **6 eventos ERROR por minuto** (0,5 % de 1 200 peticiones). El valor de referencia del curso es **12 eventos por minuto**, que equivale al 1 % del tráfico, el límite del SLO de 99 %. Explica por qué tu valor respeta el SLO de tu EP1 y por qué queda por encima de la línea base.
4. Reinicia el simulador (paso 2), respetando la regla de los 5 minutos, justo antes de esta prueba. Con el arranque, la alarma debe pasar a **ALARM** al empezar el incidente, hacia el minuto 3 o 4 del simulador, y volver a **OK** hacia el minuto 13, cuando la tasa de errores baja. Si no cambia de estado, revisa primero el patrón del filtro del paso 7 y después el umbral. Si está en ALARM desde el inicio, el umbral está por debajo de la línea base.
5. Guarda dos capturas en `evidencias/alertas/` de tu computador: la alarma en `ALARM`, con su gráfico y su umbral visibles, y el correo de notificación recibido.

---

## Paso 9 · Dashboard unificado en CloudWatch (indicador 6)

Crea un dashboard en **CloudWatch → Dashboards → Create dashboard** que centralice las métricas críticas obtenidas del procesamiento de los logs del incidente. Incluye al menos tres widgets de tipos distintos:

- **Logs Insights** sobre `/sre-lab/transacciones`, con una consulta que muestre el incidente.
- **Línea** con la métrica del paso 7.
- **Línea** con `ApiLatency`, `ApiErrors` y `ApiAvailability` del namespace `SRELab/BusinessAPI`.
- **Estado de alarma** del paso 8: verde en OK y rojo en ALARM.

Como punto de partida para el widget de Logs Insights, cuenta los errores por minuto:

```
fields @timestamp, level, endpoint, status_code | filter level = "ERROR" | stats count(*) as errores by bin(1m)
```

Cada widget debe tener título, ejes etiquetados y unidades.

---

## Paso 10 · Conectar Grafana (indicadores 3 y 13)

Abre `http://<IP-PUBLICA>:3000`. El usuario inicial es `admin` con contraseña `admin`; Grafana te pedirá cambiarla. Luego ve a `Connections > Data sources > Add data source`:

1. **Prometheus:** elige Prometheus, escribe la URL `http://localhost:9090` y pulsa **Save & test**. Debe aparecer el mensaje *Successfully queried the Prometheus API*.
2. **CloudWatch:**
   - **Authentication Provider:** `AWS SDK Default`. Usa las credenciales del `LabInstanceProfile` de tu EC2.
   - **Default Region:** `<TU-REGION>`.
   - Pulsa **Save & test** y confirma que la conexión es exitosa.

---

## Paso 11 · Tres dashboards en Grafana (indicadores 1, 12, 13 y 15)

Cada dashboard debe tener al menos tres paneles de tipos distintos, con título, ejes etiquetados, unidades y colores por umbral según tu SLO. Captura los paneles durante la ventana del incidente (paso 2): reinicia el simulador (respetando la regla de los 5 minutos) y toma las capturas entre el minuto 3 y el 13, guardadas en `evidencias/dashboards/`. El rango de tiempo de Grafana debe incluir esos minutos.

Para los paneles de costos, usa un rango de **2 semanas**. El inyector publica 13 días de historia; con un rango más corto no verás la serie completa.

### Infraestructura (lenguaje técnico)

| Panel | Visualización | Fuente |
|---|---|---|
| CPU del proceso | Serie de tiempo, *percent* | Prometheus: `process_cpu_usage_percent` |
| Descriptores de archivo | Serie de tiempo | Prometheus: consulta del paso 5 |
| Latencia p95 | Serie de tiempo, *seconds* | Prometheus: consulta del paso 5 |
| Hilos activos | Medidor | Prometheus: consulta del paso 5 |
| CPU de la instancia EC2 | Serie de tiempo, *percent* | CloudWatch: `AWS/EC2` `CPUUtilization`, dimensión `InstanceId` |
| Memoria de la instancia EC2 | Medidor, *percent* | CloudWatch: `SRELab/EC2` `mem_used_percent`, dimensión `InstanceId` |
| Disco raíz de la instancia | Medidor, *percent* | CloudWatch: `SRELab/EC2` `disk_used_percent`, dimensiones `InstanceId` y `path="/"` |

### Negocio (lenguaje ejecutivo)

| Panel | Visualización | Fuente |
|---|---|---|
| Transacciones intentadas, exitosas y mermas | Barras | Prometheus: `business_transactions_total` por `status` |
| Tasa de conversión | Estadística, *percent* | `sum by (rubro) (rate(business_transactions_total{status="exitosas"}[5m])) / sum by (rubro) (rate(business_transactions_total{status="intentadas"}[5m]))` |
| Tasa de errores 5xx por rubro | Medidor con umbral de 1 % (SLO) | Consulta del paso 5 |

### Costos y pérdidas (lenguaje ejecutivo)

| Panel | Visualización | Fuente |
|---|---|---|
| Costo por servicio | Barras | CloudWatch: `FinOpsLab/Costos`, `UnblendedCost`, agrupado por `Service` |
| Costo total del período | Estadística | CloudWatch: `FinOpsLab/Costos`, `UnblendedCost` |
| Mermas acumuladas frente a la pérdida del post-mortem | Estadística con texto de referencia | `sum by (rubro) (increase(business_transactions_total{status="mermas"}[1h]))` y la pérdida total de tu rubro en `post-mortem-eft.md`, sección 5 |

---

## Paso 12 · Alerta visual de Grafana (indicadores 2, 10 y 13)

1. Mide la línea base de la consulta de errores 5xx mientras el simulador está en régimen normal: durante los primeros 3 minutos tras reiniciarlo (si respetaste la regla de los 5 minutos), o a partir del minuto 18 si dejas correr el simulador después del incidente. No la midas durante el incidente. Debe rondar el 0,5 %.

2. Crea la regla en `Alerting > Alert rules > New alert rule`:
   - **Data source:** Prometheus.
   - **Query A:** la consulta de tasa de errores 5xx del paso 5.
   - **Expression:** `Reduce` con función `Last`, y `Threshold` con la condición `IS ABOVE 0.01` (1 %, el SLO de referencia). Si tu SLO de la EP1 es distinto, usa tu valor y justifícalo.
   - **Evaluation group:** intervalo de `1m`.
   - **Pending period:** `2m`, para evitar alarmas por un solo pico.

> **Revisa la coherencia con tu SLO.** Con el escenario de referencia, la línea base de 5xx es 0,5 %. Si tu SLO de disponibilidad es más exigente que 99,5 %, la alerta quedará disparada en régimen normal. Ajusta el umbral a tu SLO y justifícalo en tu informe.

3. Reinicia el simulador (paso 2) y captura la alerta en estado **Firing**, que suele aparecer hacia el minuto 5 o 6, con su consulta y su umbral visibles. Guárdala en `evidencias/alertas/`.

Esta alerta de Grafana no reemplaza la alarma de CloudWatch del paso 8. Un contact point de Grafana es opcional.

---

## Paso 13 · Etiquetado de recursos (indicador 8; IL 4.2)

Etiqueta todos los recursos AWS que desplegaste: la instancia EC2, el grupo de seguridad, el grupo de logs, el tema de SNS y las alarmas. Usa estas claves:

| Clave | Valor | Origen |
|---|---|---|
| `Project` | `ADY1103-EFT` | Fijo |
| `Rubro` | `Banco`, `Clinica`, `Fintech`, `Ecommerce` o `Contabilidad` | El mismo rubro que usaste con el inyector |
| `Environment` | `Produccion` | Uno de los valores del inyector: `Produccion` o `Desarrollo`, sin tilde |
| `Owner` | Tu nombre o identificador | Fijo |

Usa el mismo rubro y ambiente que el inyector para que tus recursos y la telemetría de costos compartan categorías. Las etiquetas son de organización: el inyector no lee tus etiquetas.

**Cómo etiquetar.** En la consola de EC2, selecciona la instancia, abre la pestaña **Tags** y pulsa **Manage tags**. Para el grupo de logs, el tema de SNS, las alarmas y el grupo de seguridad, busca la sección de etiquetas (*Tags*) de cada recurso. También puedes usar la CLI, por ejemplo:

```bash
aws ec2 create-tags --resources <ID-DE-LA-INSTANCIA> \
  --tags Key=Project,Value=ADY1103-EFT Key=Rubro,Value=<rubro> Key=Environment,Value=Produccion Key=Owner,Value=<tu-identificador>
```

Revisa el resultado con `aws ec2 describe-tags --filters Name=resource-id,Values=<ID-DE-LA-INSTANCIA>`.

Si algún recurso no admite etiquetas, como el filtro métrico, decláralo en tu justificación.

No podrás activar las etiquetas de asignación de costos en Billing, porque el rol `labrole` no tiene acceso a Billing. Decláralo en tu justificación: las etiquetas quedan aplicadas en los recursos, pero no alimentan un reporte de costos de AWS.

---

## Paso 14 · Trazabilidad de la métrica personalizada (indicador 14)

Demuestra el flujo completo con seis capturas numeradas en `evidencias/trazabilidad/`, en este orden:

1. `01`: el evento en `sre_transactions.log`, visible en CloudWatch Logs.
2. `02`: el grupo `/sre-lab/transacciones` recibiendo eventos desde el CloudWatch Agent.
3. `03`: el filtro métrico del paso 7 con su patrón.
4. `04`: la métrica personalizada graficada durante el incidente.
5. `05`: la alarma del paso 8 pasando a `ALARM`.
6. `06`: el correo de notificación de SNS recibido.

Las capturas 04 y 05 no requieren un reinicio: tómalas de la ejecución del paso 8, ajustando el rango de tiempo de CloudWatch a esa ventana.

Escribe un párrafo en tu `README.md` por cada captura, explicando qué ocurre y por qué. Este párrafo es la base de tu defensa del indicador 14.

---

## Paso 15 · Costos, alarma de costo, proyección y FinOps teórico (indicadores 1, 9 y 16; IL 4.1 y 4.3)

El rol `labrole` del laboratorio no permite Billing ni Cost Explorer. Por eso esta parte es teórica: los costos reales de tu cuenta no se consultan. Usa la telemetría del inyector y precios públicos de AWS, y declara esta limitación en tu informe.

1. **Dimensiones de costo (tiempo, producto y región).** Con la tabla de `--resumen` del paso 1, describe en tu informe cómo cada dimensión aparece en la telemetría:
   - **Tiempo:** cada registro tiene una marca horaria. Los totales se agrupan por hora.
   - **Producto:** la dimensión `Service` (el servicio que consume el gasto).
   - **Región:** la dimensión `Region`.
   - Además, `Rubro` y `Environment` separan el gasto por negocio y ambiente.

   Explica la relación con el desempeño como mecanismo, no como correlación medida. La telemetría del inyector es histórica: la anomalía ocurrió entre 2 y 11 días antes de tu ejecución (depende de tu rubro y de tu empresa), así que no coincide con el incidente de tu simulador. En tu informe, explica qué servicio debería subir su costo si la latencia o los errores obligan a escalar o reintentar, y di que esa relación no está medida en los datos. Identifica la anomalía del inyector con el método del paso 1, punto 4.

2. **Sin Billing ni Cost Explorer.** No consultes el gasto real de la cuenta. El análisis de la telemetría del inyector (paso 15, punto 1) reemplaza el reporte de costos de AWS. Explica en tu informe qué no pudiste verificar en Billing.

3. **Presupuesto y alarma de costo (IL 4.3).** Define el presupuesto mensual en USD para el servicio que elijas, a partir del costo mensual del punto 4 y sus supuestos. AWS Budgets requiere Billing, así que el presupuesto se implementa como umbral de una alarma de CloudWatch sobre el costo que registra el inyector. La alarma compara una suma diaria, así que el umbral es el presupuesto diario: presupuesto mensual ÷ 30. Usa una combinación de dimensiones de la tabla de `--resumen`:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "alarma-costo-eft" \
  --namespace FinOpsLab/Costos --metric-name UnblendedCost \
  --dimensions Name=Rubro,Value=<rubro> Name=Environment,Value=Produccion Name=Service,Value=<servicio> Name=Region,Value=<region> \
  --statistic Sum --period 86400 --evaluation-periods 1 \
  --threshold <TU-PRESUPUESTO-DIARIO-USD> --comparison-operator GreaterThanThreshold \
  --alarm-actions <ARN-DEL-TOPICO-SNS>
```

   El estado de esta alarma depende del gasto diario de la telemetría frente al umbral que elijas. Si queda en **ALARM**, explícalo como alerta de presupuesto; si queda en **OK**, explica cuánto margen tiene el umbral. En ambos casos, di en tu presentación que la alarma demuestra la configuración, y guarda su captura en `evidencias/costos/`.

4. **Costo del entorno (teórico).** Calcula el costo mensual con los precios públicos de AWS para tu región: la instancia EC2, CloudWatch (logs, métricas y alarmas) y SNS. Los contenedores de Prometheus y Grafana corren dentro de la instancia, así que no tienen costo propio. Escribe la fuente de los precios, la fecha de consulta y los supuestos de uso: horas encendida, GB de logs, número de métricas y de alarmas.

5. **Proyección frente al post-mortem.** Usa `post-mortem-eft.md`:
   - Pérdida total del incidente de tu rubro (sección 5).
   - Frecuencia histórica: 3 incidentes al año (sección 6).
   - Pérdida anual evitable = pérdida por incidente × 3, en la medida en que tu arquitectura detecte el incidente antes.
   - Compara esa cifra con el costo anual del entorno. Escribe la relación costo-beneficio y su supuesto principal.

6. **Correlación entre capas (indicador 1).** En tu informe, escribe un párrafo que relacione tres capas: infraestructura (descriptores, hilos, DNS y CPU del proceso), aplicación (errores 5xx y latencia) y costos (`UnblendedCost`). Explica qué señal aparece primero según el post-mortem (la infraestructura, antes que el negocio) y qué decisión de gerencia permite. Indica que la relación se fundamenta en el post-mortem y en la lógica del servicio, no en una medición conjunta.

7. **Optimización (indicador 16).** Propón al menos una medida para reducir el gasto, por ejemplo apagar en Desarrollo los servicios de cómputo fuera del horario laboral o reducir el tamaño de la instancia. La telemetría del inyector modela esa baja en Desarrollo fuera de horario: puedes verla en la serie de Desarrollo en CloudWatch y usarla como evidencia. Estima el ahorro mensual con supuestos explícitos y compáralo con el costo del punto 4.

Guarda la tabla de costos y la proyección en la plantilla (`plantilla-justificacion-arquitectura.md`, sección 4).

---

## Paso 16 · Evidencias dinámicas (indicadores 6 y 13)

Graba un GIF o un video corto de cada uno de estos dashboards mientras corre el simulador del paso 2, reiniciado según la ventana del incidente:

- Infraestructura, Negocio y Costos/Pérdidas en Grafana.
- El dashboard unificado de CloudWatch.

Graba durante la ventana del incidente, del minuto 3 al 13 del simulador, porque ahí se ven los dashboards reaccionando. Guárdalos en tu computador, en `evidencias/dashboards/`, con nombres descriptivos.

---

## Paso 17 · Presentación y ensayo de la defensa (indicadores 10, 11, 12 y 16)

Prepara la presentación en **PowerPoint**, dirigida a una audiencia mixta (técnico-gerencial), con los GIFs, capturas y métricas de tu repositorio. Dura de 10 a 15 minutos, como máximo. Practícala sin abrir AWS ni Grafana.

Habla al docente como si fuera la gerencia: tú eres el consultor. Tu objetivo es convencer de que la observabilidad se paga sola frente a las pérdidas del post-mortem.

Explica:

- El SLA y los SLO afectados, y cómo los umbrales de tus alertas los protegen.
- Por qué cada herramienta de la arquitectura está ahí y qué indicador evidencia.
- Cómo la trazabilidad lleva desde el log hasta la alarma.
- Qué información muestran los dashboards y cómo la alerta Firing detecta el incidente, apoyándote en los GIFs (indicador 13).
- Cómo se compara el costo del entorno con la pérdida del post-mortem, y qué medida de optimización propones.

---

## Paso 18 · Publicar el repositorio público

Es la entrega de la Parte I. Sigue estos pasos desde tu computador:

1. En GitHub, crea un repositorio **público** llamado `ADY1103-EFT-<tu-apellido>`.
2. Copia la carpeta de la EFT desde la instancia con `scp`. Ejecuta el comando en tu computador, desde la carpeta donde quieres el repositorio local:

```bash
scp -i tu-clave.pem -r ubuntu@<IP-PUBLICA>:<nombre-del-repositorio>/10_Evaluacion_Final_Transversal ./ADY1103-EFT-<tu-apellido>
```

3. Dentro de esa copia, deja la estructura de la sección 7 de la guía general: `README.md` con tu informe, `docker-compose.yml`, `prometheus.yml`, `agente.json`, `justificacion-arquitectura.md` y la carpeta `evidencias/`. Agrega allí las capturas y los GIFs que guardaste en tu computador.
4. Revisa que no se suban `.pem`, `.env`, credenciales ni `sre_transactions.log`. El `.gitignore` de la carpeta los excluye, pero revisa `git status` antes de confirmar.
5. Sube el repositorio con `git init`, `git add`, `git commit` y `git push`, o arrastra los archivos en la web de GitHub.
6. Abre el enlace en una ventana de incógnito. Debe verse sin iniciar sesión. Ese enlace es tu entrega de la Parte I.

## Paso 19 · Limpieza

Borra alarmas y dashboards de prueba que no formen parte de tu entrega. Detén el simulador con `Ctrl+C` y los contenedores con `docker compose down`. Termina la instancia cuando ya no la necesites y pulsa **End Lab** en el Learner Lab.
