# Práctica 2 — Observabilidad integral de una aplicación

## 1. Introducción

Este proyecto implementa una plataforma de observabilidad para TechSolutions, una aplicación de gestión de citas médicas desarrollada con FastAPI y PostgreSQL.

El objetivo es monitorizar el funcionamiento de la aplicación mediante las tres señales principales de observabilidad:

- **Métricas:** Prometheus y Grafana.
- **Logs:** Fluent Bit, Loki y Grafana.
- **Trazas distribuidas:** OpenTelemetry y Jaeger.

Además, se implementan alertas automáticas mediante Prometheus Alertmanager y un receptor webhook.

La infraestructura se despliega mediante Docker Compose.

## 2. Arquitectura del sistema

La aplicación está formada por un Gateway, un Backend y una base de datos PostgreSQL.

El Gateway recibe las peticiones HTTP y las reenvía al Backend, que procesa las operaciones sobre las citas médicas y accede a PostgreSQL.

La infraestructura de observabilidad funciona de la siguiente manera:

| Componente | Función |
|---|---|
| Gateway | Entrada HTTP de la aplicación |
| Backend | Lógica de negocio y acceso a PostgreSQL |
| PostgreSQL | Almacenamiento de citas |
| Prometheus | Recogida y almacenamiento de métricas |
| Node Exporter | Métricas de CPU, memoria y sistema |
| cAdvisor | Métricas de los contenedores |
| Grafana | Dashboards y consultas |
| Loki | Almacenamiento centralizado de logs |
| Fluent Bit | Recogida y envío de logs |
| Jaeger v2 | Visualización de trazas distribuidas |
| Alertmanager | Gestión y distribución de alertas |
| Alert Webhook | Recepción de notificaciones de alertas |

Las métricas se obtienen mediante los endpoints `/metrics`, los logs JSON se envían a Loki y las trazas de OpenTelemetry se exportan mediante OTLP a Jaeger.

## 3. Requisitos

Para ejecutar la aplicación se necesita:

- Docker Desktop o Docker Engine.
- Docker Compose.
- Git para descargar el repositorio.
- Un navegador web.

El proyecto se ha desarrollado y probado utilizando Windows, PowerShell y Docker Desktop.

## 4. Instalación y ejecución

### 4.1. Descargar el repositorio

```powershell
git clone https://github.com/Jmas101/practica2-observabilidad.git
cd practica2-observabilidad
```

### 4.2. Configurar las variables de entorno

Crear el archivo `.env` a partir del ejemplo:

```powershell
Copy-Item .env.example .env
```

Editar `.env` y sustituir las contraseñas de ejemplo por valores seguros.

Las variables principales son:

| Variable | Descripción |
|---|---|
| POSTGRES_DB | Nombre de la base de datos |
| POSTGRES_USER | Usuario de PostgreSQL |
| POSTGRES_PASSWORD | Contraseña de PostgreSQL |
| APP_ENV | Entorno de ejecución |
| ERROR_RATE | Porcentaje de errores simulados |
| LATENCY_MS | Latencia artificial en milisegundos |
| GRAFANA_ADMIN_PASSWORD | Contraseña del administrador de Grafana |

Los valores normales de simulación son `ERROR_RATE=0` y `LATENCY_MS=0`.

El archivo `.env` contiene credenciales y no debe subirse al repositorio.

### 4.3. Arrancar la infraestructura

```powershell
docker compose up -d --build
```

Docker Compose construye las imágenes de los componentes propios, inicia los servicios y crea los volúmenes correspondientes.

### 4.4. Comprobar los contenedores

```powershell
docker compose ps -a
```

Se esperan 12 servicios en ejecución, con los healthchecks del Gateway, Backend y PostgreSQL correctos.

### 4.5. Detener la aplicación

```powershell
docker compose stop
```

Para detener y eliminar los contenedores manteniendo los volúmenes:

```powershell
docker compose down
```

No utilizar `docker compose down -v` salvo que se quiera eliminar también la información persistente.

## 5. Acceso a los servicios

| Servicio | URL |
|---|---|
| Aplicación | http://localhost:8080 |
| Gateway Health | http://localhost:8080/health |
| API de citas | http://localhost:8080/citas |
| Prometheus | http://localhost:9090 |
| Targets Prometheus | http://localhost:9090/targets |
| Alertmanager | http://localhost:9093 |
| Grafana | http://localhost:3000 |
| Loki | http://localhost:3100/ready |
| Jaeger | http://localhost:16686 |

El acceso a Grafana utiliza el usuario `admin` y la contraseña definida en `.env`.

## 6. API de citas médicas

La aplicación expone los siguientes endpoints a través del Gateway:

| Método | Endpoint | Función |
|---|---|---|
| GET | /health | Comprobar el Gateway |
| GET | /citas | Listar citas |
| GET | /citas/{id} | Consultar una cita |
| POST | /citas | Crear una cita |
| GET | /metrics | Consultar métricas del Backend |

Para probar la aplicación:

```powershell
curl.exe -i http://localhost:8080/citas
```

En funcionamiento normal debe devolver HTTP 200.

## 7. Monitorización con Prometheus

Prometheus consulta las métricas cada 15 segundos.

Se han configurado cuatro targets:

1. Backend.
2. Prometheus.
3. Node Exporter.
4. cAdvisor.

Las principales métricas de negocio y rendimiento son:

| Métrica | Descripción |
|---|---|
| http_requests_total | Contador de peticiones por método, ruta y estado |
| http_request_duration_seconds | Histograma de duración de peticiones HTTP |
| appointments_created_total | Número de citas creadas |

Las métricas permiten calcular tasas de tráfico, porcentajes de errores y percentiles de latencia.

## 8. Dashboard Golden Signals

Se ha creado el dashboard `TechSolutions - Golden Signals` en Grafana.

Contiene seis paneles:

1. Tráfico HTTP en peticiones por segundo.
2. Porcentaje de errores HTTP 5xx.
3. Latencia p50, p95 y p99.
4. Saturación de CPU y memoria RAM.
5. Logs del Gateway mediante Loki.
6. Errores HTTP 5xx del Backend mediante Loki.

El dashboard utiliza Prometheus como fuente de métricas y Loki como fuente de logs.

Los percentiles p50, p95 y p99 se calculan utilizando el histograma de duración de peticiones del Backend.

La saturación se calcula a partir de las métricas de Node Exporter. En Docker Desktop para Windows, estas métricas corresponden al entorno Linux monitorizado y no necesariamente al consumo completo del sistema Windows.

La configuración exportada del dashboard se encuentra en:

`grafana/dashboards/techsolutions-golden-signals.json`

El directorio `grafana/provisioning` contiene las configuraciones de las fuentes de datos y el proveedor de dashboards.

## 9. Sistema de alertas

Prometheus evalúa cuatro alertas configuradas en `prometheus/alert.rules.yml`.

| Alerta | Condición | Duración | Severidad |
|---|---|---|---|
| AppDown | Backend no disponible | 1 minuto | Critical |
| HighErrorRate | Más del 5 % de respuestas HTTP 5xx | 1 minuto | Critical |
| HighLatency | Latencia p95 superior a 500 ms | 1 minuto | Warning |
| HighSaturation | Memoria utilizada superior al 90 % | 2 minutos | Warning |

Las reglas incorporan un resumen del problema y recomendaciones de actuación.

Prometheus envía las alertas a Alertmanager.

Alertmanager agrupa las notificaciones por nombre y severidad y las entrega al receptor HTTP:

`http://alert-webhook:5001/alerts`

El receptor registra los avisos recibidos, incluyendo las activaciones y resoluciones.

Para consultar las notificaciones:

```powershell
docker compose logs alert-webhook
```

## 10. Centralización de logs

El Gateway y el Backend generan registros estructurados en formato JSON.

Los campos utilizados incluyen:

- `ts`: fecha y hora.
- `level`: nivel del registro.
- `service`: servicio de origen.
- `msg`: descripción del evento.
- `trace_id`: identificador de traza.
- `span_id`: identificador del span.
- `method`: método HTTP.
- `route`: ruta solicitada.
- `status`: código de respuesta.
- `duration_ms`: duración en milisegundos.

Fluent Bit recoge los registros de Docker, procesa los mensajes JSON y los envía a Loki.

Las etiquetas de Loki se mantienen con baja cardinalidad, utilizando principalmente `app` y `env`.

Los identificadores individuales `trace_id` y `span_id` se conservan dentro del contenido de los logs, pero no se utilizan como etiquetas.

Esto evita crear una serie diferente por cada petición.

Se evita registrar información personal de pacientes o datos clínicos en los registros de observabilidad.

### Consultas LogQL

Consultar logs del Gateway:

```logql
{app="gateway"} | json
```

Consultar logs del Backend:

```logql
{app="backend"} | json
```

Consultar errores HTTP 500:

```logql
{app="backend"} | json | status >= 500
```

## 11. Trazas distribuidas

La aplicación utiliza OpenTelemetry para instrumentar las peticiones.

El Gateway y el Backend exportan sus trazas a Jaeger v2 mediante OTLP HTTP.

La instrumentación permite seguir el recorrido de una petición desde el Gateway hasta el Backend, conservando el mismo identificador de traza.

Además de la instrumentación automática, se ha incluido un span manual para la creación de citas:

`appointments.create`

Los errores registrados en las operaciones instrumentadas pueden incorporarse a las trazas mediante `record_exception` y estados de error.

Jaeger permite visualizar los spans, su duración y la relación entre servicios.

## 12. Correlación entre logs y trazas

Grafana tiene configurada una relación entre Loki y Jaeger mediante el campo `trace_id`.

El proceso consiste en:

1. Consultar los registros en Grafana Explore.
2. Abrir un log de error del Backend.
3. Localizar su `trace_id`.
4. Pulsar el enlace `Ver traza en Jaeger`.
5. Abrir la traza correspondiente y comprobar los spans de Gateway y Backend.

Esto permite pasar desde un error de aplicación hasta el recorrido de la petición que lo provocó.

## 13. Simulación de incidentes

La aplicación dispone de mecanismos para provocar errores y latencia artificial en desarrollo.

Las simulaciones se controlan mediante:

- `ERROR_RATE`: porcentaje de errores HTTP simulados, de 0 a 100.
- `LATENCY_MS`: latencia adicional en milisegundos.
- `APP_ENV`: debe ser `development` para activar la simulación.

En PowerShell, una simulación puede iniciarse con:

```powershell
$env:ERROR_RATE="100"
$env:LATENCY_MS="800"
docker compose up -d --force-recreate --no-deps backend
```

Se pueden generar peticiones mediante:

```powershell
curl.exe -i http://localhost:8080/citas
```

Durante el incidente se esperan errores HTTP 500 y tiempos de respuesta superiores a los habituales.

El comportamiento puede observarse mediante:

- Prometheus: tasa de errores y latencia.
- Grafana: gráficos Golden Signals.
- Alertmanager: notificaciones de alertas.
- Loki: logs con `simulated_backend_failure`.
- Jaeger: trazas distribuidas con información del fallo.

### Restauración del servicio

Para desactivar la simulación:

```powershell
$env:ERROR_RATE="0"
$env:LATENCY_MS="0"
docker compose up -d --force-recreate --no-deps backend
```

Comprobar el resultado:

```powershell
curl.exe -i http://localhost:8080/citas
```

La respuesta esperada es HTTP 200.

El procedimiento y sus evidencias se documentan en `docs/incidente.md`.

## 14. Decisiones de diseño

### Cardinalidad

Las métricas HTTP utilizan etiquetas limitadas, como método, ruta normalizada y estado.

Se evitan identificadores de usuarios, citas y trazas como etiquetas de Prometheus.

En Loki se utilizan etiquetas estables como aplicación y entorno, manteniendo los identificadores de traza dentro de los registros.

### Retención

Prometheus está configurado con una retención de siete días.

Loki utiliza almacenamiento local TSDB con una política configurada de siete días.

PostgreSQL, Prometheus, Loki, Grafana y otros componentes utilizan volúmenes de Docker para conservar los datos correspondientes.

Jaeger utiliza su configuración de desarrollo con almacenamiento temporal; las trazas no deben considerarse persistentes después de reiniciar o recrear el servicio.

### Objetivos de servicio (SLO)

Como objetivos de referencia para un entorno de producción se proponen:

| Indicador | Objetivo |
|---|---|
| Disponibilidad del servicio | 99,5 % mensual |
| Peticiones sin errores HTTP 5xx | 99 % |
| Latencia p95 | Inferior a 500 ms |

Estos valores son objetivos propuestos, no resultados medidos ni garantías del sistema de desarrollo.

Las alertas actuales sirven para identificar situaciones graves, como una tasa de errores superior al 5 %.

### Muestreo de trazas

Durante las pruebas de desarrollo se utiliza muestreo del 100 % para facilitar la correlación entre logs y trazas.

En producción sería recomendable reducir el muestreo para controlar el volumen de datos y los recursos empleados.

### Seguridad

Las contraseñas se proporcionan mediante variables de entorno y no deben incluirse en el repositorio.

Grafana utiliza una contraseña de administrador configurada explícitamente en lugar de depender de una contraseña predeterminada.

Los puertos publicados y la ausencia de autenticación en algunos servicios de monitorización corresponden a un entorno local de prácticas, no a una configuración preparada para exposición pública.

## 15. Pruebas y evidencias

Las evidencias se almacenan en la carpeta `docs`.

Las seis categorías de capturas obligatorias son:

| Nº | Evidencia |
|---|---|
| 01 | Targets UP en Prometheus |
| 02 | Dashboard Golden Signals |
| 03 | Alertas en Prometheus y Alertmanager |
| 04 | Logs de error en Loki |
| 05 | Cascada de trazas en Jaeger |
| 06 | Correlación Loki → Jaeger |

Algunas evidencias incluyen varias capturas para mostrar el proceso completo.

Las pruebas permiten demostrar que el proyecto dispone de métricas, logs, trazas, alertas y correlación entre las señales.

## 16. Organización del proyecto

Los directorios principales son:

| Directorio | Contenido |
|---|---|
| app/backend | Backend FastAPI |
| app/gateway | Gateway FastAPI |
| database | Inicialización de PostgreSQL |
| prometheus | Configuración y reglas de alerta |
| alertmanager | Configuración de notificaciones |
| alert-webhook | Receptor HTTP de alertas |
| grafana | Provisioning y dashboard JSON |
| loki | Configuración del almacenamiento de logs |
| fluent-bit | Configuración del recolector |
| jaeger | Directorio reservado para configuración de trazas |
| docs | Capturas e informe del incidente |

El archivo `docker-compose.yml` define la infraestructura completa.

## 17. Distribución del trabajo

El proyecto se ha desarrollado en un equipo de tres personas.

| Responsable | Trabajo principal |
|---|---|
| Persona 1 | FastAPI, PostgreSQL, Gateway, Docker y OpenTelemetry |
| Persona 2 | Prometheus, Alertmanager, Node Exporter, cAdvisor y alertas |
| Persona 3 | Grafana, Loki, Fluent Bit, Jaeger, dashboards y documentación |

Los cambios se integran mediante ramas de Git y Pull Requests.

## 18. Conclusiones

La práctica permite comprobar el funcionamiento conjunto de las tres señales principales de observabilidad.

Prometheus ofrece información cuantitativa del rendimiento; Loki permite examinar los registros de la aplicación; y Jaeger facilita el seguimiento de las peticiones entre servicios.

La combinación de Grafana, Prometheus, Alertmanager, Loki y Jaeger permite detectar incidentes, investigar sus causas y comprobar la recuperación del sistema.

El proyecto constituye un entorno reproducible de aprendizaje sobre observabilidad de aplicaciones distribuidas mediante contenedores.