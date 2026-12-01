# Informe del incidente — TechSolutions

**Práctica 2: Observabilidad integral de una aplicación**

**Fecha:** 1 de diciembre de 2026  
**Entorno:** Desarrollo local con Docker Compose  
**Aplicación:** TechSolutions — Gestión de citas médicas  
**Tipo:** Simulación controlada de errores HTTP 500 y latencia elevada

---

## 1. Objetivo del incidente

El objetivo de esta prueba fue comprobar la capacidad de la infraestructura de observabilidad para detectar, analizar y diagnosticar un fallo en una aplicación distribuida.

Se provocaron errores HTTP 500 y un retraso artificial en las respuestas del Backend.

La prueba permitió comprobar el funcionamiento conjunto de las métricas de Prometheus, los dashboards de Grafana, los registros centralizados de Loki y las trazas distribuidas de Jaeger.

El incidente se ejecutó en un entorno de desarrollo y no afectó a usuarios reales.

## 2. Arquitectura del sistema

La aplicación está formada por tres componentes principales:

- Gateway: recibe las peticiones HTTP de los clientes.
- Backend: procesa las operaciones de gestión de citas.
- PostgreSQL: almacena la información de las citas médicas.

Los servicios están desplegados mediante Docker Compose.

Para observar el comportamiento del sistema se utilizan Prometheus, Grafana, Fluent Bit, Loki, OpenTelemetry, Jaeger y Alertmanager.

## 3. Situación inicial

Antes de realizar la simulación se comprobó que la aplicación funcionaba correctamente.

La petición HTTP GET a `/citas` devolvía una respuesta 200 y permitía consultar las citas almacenadas.

También se habían comprobado los contenedores, los targets de Prometheus y las conexiones de Grafana.

En condiciones normales no se producían errores simulados.

La configuración de referencia era:

| Variable | Valor |
|---|---|
| APP_ENV | development |
| ERROR_RATE | 0 |
| LATENCY_MS | 0 |

## 4. Simulación del fallo

Para provocar el incidente se modificaron temporalmente las variables de entorno del Backend:

```powershell
$env:ERROR_RATE="100"
$env:LATENCY_MS="800"
```

Después se recreó el contenedor del Backend:

```powershell
docker compose up -d --force-recreate --no-deps backend
```

Esta configuración estableció una probabilidad del 100 % de errores simulados en el endpoint `/citas` y añadió aproximadamente 800 milisegundos de retraso.

Para comprobar que las variables se habían aplicado se utilizó:

```powershell
docker compose exec backend python -c "import os; print('ERROR_RATE:', os.getenv('ERROR_RATE')); print('LATENCY_MS:', os.getenv('LATENCY_MS'))"
```

La configuración aplicada se comprobó antes de continuar con las pruebas.

## 5. Generación de tráfico

Se realizaron peticiones HTTP al Gateway mediante el siguiente comando:

```powershell
curl.exe -i --max-time 15 http://127.0.0.1:8080/citas
```

La petición devolvió HTTP 500, confirmando que el fallo simulado estaba activo.

Para generar más registros del incidente se ejecutó:

```powershell
1..30 | ForEach-Object {
    curl.exe -s -o NUL -w "HTTP %{http_code}`n" http://127.0.0.1:8080/citas
}
```

Este procedimiento generó peticiones que atravesaron el Gateway y llegaron al Backend.

## 6. Detección mediante métricas

Prometheus recoge las métricas del Backend desde su endpoint `/metrics`.

Las métricas principales utilizadas para analizar el fallo fueron:

| Métrica | Utilidad |
|---|---|
| http_requests_total | Contabilizar peticiones y respuestas HTTP |
| http_request_duration_seconds | Medir la duración de las peticiones |
| up | Comprobar la disponibilidad de los servicios |

Los paneles de Grafana permiten visualizar el tráfico, el porcentaje de errores HTTP 5xx y los percentiles de latencia p50, p95 y p99.

Las reglas de Prometheus incluyen `HighErrorRate`, que detecta porcentajes de errores superiores al 5 %, y `HighLatency`, que detecta una latencia p95 superior a 500 ms.

Estas reglas fueron probadas por el equipo durante las pruebas de alertas. Se conservaron capturas de Prometheus, Alertmanager y las notificaciones recibidas por el webhook.

Las capturas de las alertas corresponden a las pruebas realizadas por la Persona 2, anteriores a la simulación final de la Persona 3.

## 7. Análisis de los logs con Loki

El Backend genera registros estructurados en formato JSON.

Fluent Bit recoge los registros de Docker y los envía a Loki, desde donde pueden consultarse utilizando Grafana Explore.

Se utilizó la siguiente consulta LogQL:

```logql
{app="backend"} | json | status >= 500
```

Esta consulta permitió localizar los errores HTTP 500 asociados al incidente.

Los registros encontrados mostraban información como:

| Campo | Resultado |
|---|---|
| service | backend |
| level | ERROR |
| route | /citas |
| status | 500 |
| msg | simulated_backend_failure |
| trace_id | Identificador de la traza |
| span_id | Identificador del span |

Durante la comprobación se observaron registros de error en Grafana Explore.

La evidencia se encuentra en:

`docs/04_loki_explore.png`

Esta información permitió confirmar que el error procedía de la simulación activada en el Backend.

## 8. Análisis de las trazas con Jaeger

La aplicación utiliza OpenTelemetry para instrumentar las peticiones HTTP.

Jaeger permite visualizar la propagación de las peticiones entre Gateway y Backend, así como los spans generados durante su procesamiento.

Se comprobó que una petición podía identificarse a lo largo de los servicios mediante un mismo `trace_id`.

La visualización de la cascada de spans ayudó a identificar qué servicios participaban en la petición.

La evidencia se encuentra en:

`docs/05_traza_jaeger.png`

## 9. Correlación entre logs y trazas

Una de las comprobaciones principales fue relacionar los registros de Loki con las trazas de Jaeger.

Desde Grafana Explore se seleccionó un log de error HTTP 500.

En el detalle del registro se localizó el campo `trace_id` y el enlace `Ver traza en Jaeger`.

Al pulsar el enlace se abrió correctamente la traza correspondiente.

Este procedimiento permite pasar desde un registro de error hasta el recorrido de la petición que generó ese registro.

Las evidencias se encuentran en:

- `docs/06_correlacion_grafana.png`
- `docs/06_correlacion_jaeger.png`

Las dos capturas muestran la relación entre el log y su traza correspondiente.

## 10. Causa del incidente

La causa del fallo fue una configuración temporal introducida intencionadamente para realizar pruebas de observabilidad.

La variable `ERROR_RATE=100` provocó que las peticiones al endpoint `/citas` generaran errores simulados.

La variable `LATENCY_MS=800` añadió un retraso artificial a su procesamiento.

El Backend registró el evento con el mensaje:

`simulated_backend_failure`

No se identificó un fallo de PostgreSQL como causa de este incidente.

## 11. Recuperación del servicio

El procedimiento de recuperación consiste en desactivar la simulación mediante estas variables:

```powershell
$env:ERROR_RATE="0"
$env:LATENCY_MS="0"
```

Después se recrea el Backend:

```powershell
docker compose up -d --force-recreate --no-deps backend
```

Para confirmar la recuperación se comprueban los valores aplicados:

```powershell
docker compose exec backend python -c "import os; print('ERROR_RATE:', os.getenv('ERROR_RATE')); print('LATENCY_MS:', os.getenv('LATENCY_MS'))"
```

Los valores esperados son `ERROR_RATE=0` y `LATENCY_MS=0`.

Finalmente, se realiza una petición:

```powershell
curl.exe -i --max-time 15 http://127.0.0.1:8080/citas
```

La respuesta esperada es `HTTP/1.1 200 OK`.

La recuperación debe considerarse verificada únicamente cuando se confirme esta respuesta y ambos servicios aparezcan saludables.

## 12. Medidas preventivas y mejoras

A partir del incidente se identificaron las siguientes medidas de mejora:

1. Mantener las simulaciones de errores desactivadas por defecto.
2. Permitir las simulaciones únicamente en entornos de desarrollo.
3. Mantener activas las alertas de errores, latencia y disponibilidad.
4. Utilizar logs estructurados para facilitar el diagnóstico.
5. Conservar la correlación entre logs y trazas mediante `trace_id`.
6. Comprobar la recuperación del servicio después de cualquier incidente.

También sería recomendable implementar pruebas automatizadas de recuperación y establecer un procedimiento de respuesta a incidentes para entornos de producción.

## 13. Evidencias

Las evidencias de la práctica se encuentran en el directorio `docs`.

| Archivo | Contenido |
|---|---|
| 01_targets_up.png | Targets UP de Prometheus |
| 02_golden_signals.png | Dashboard de métricas y logs |
| 03_alerta_prometheus.png | Alertas activadas en Prometheus |
| 03_alerta_alertmanager.png | Alertas recibidas en Alertmanager |
| 03_webhook_recibido.png | Notificaciones entregadas al receptor |
| 03_alertas_resueltas.png | Resolución de alertas |
| 04_loki_explore.png | Registros HTTP 500 |
| 05_traza_jaeger.png | Cascada de trazas |
| 06_correlacion_grafana.png | Enlace del log a Jaeger |
| 06_correlacion_jaeger.png | Traza correspondiente |

Las capturas documentan las pruebas realizadas en las diferentes fases de implementación del sistema.

## 14. Conclusiones

La simulación permitió comprobar la utilidad de disponer de métricas, logs y trazas distribuidas dentro de una misma infraestructura.

Prometheus permitió recoger información cuantitativa del comportamiento del Backend.

Grafana facilitó la visualización del tráfico, los errores y la latencia.

Loki permitió localizar los registros de errores HTTP 500 y conocer el motivo del fallo simulado.

Jaeger permitió analizar la petición distribuida y relacionar sus diferentes spans.

La correlación desde Grafana Explore hasta Jaeger demostró que los logs y las trazas pueden utilizarse conjuntamente para investigar incidentes.

La prueba confirma que el entorno implementado proporciona herramientas para detectar, investigar y diagnosticar fallos de una aplicación distribuida.