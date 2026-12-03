# Observabilidad, monitoreo, métricas y health indicators

## ¿Por qué observabilidad en microservicios?

- **Monolito:** Una única app donde mirar.
- **Microservicios:** Cada petición cruza varios servicios.

## Monitoreo vs observabilidad

- **Monitoreo:** Responde preguntas ya conocidas.
- **Observabilidad:** Permite investigar preguntas desconocidas.

## Los tres pilares (y la correlación)

- **Métricas:** Números agregados en el tiempo.
- **Logs:** Eventos con detalle y contexto.
- **Trazas:** El recorrido de UNA petición.

## ¿Qué medir?: RED, USE y señales doradas

- **RED (servicios):** Rate (peticiones/s), Errors, Duration.
- **USE (recursos):** Utilization, Saturation, Errors: CPU, memoria, pool.
- **4 señales doradas:** Latencia, tráfico, errores y saturación (Google SRE).
- **SLI/SLO:** Indicador medido y objetivo.

## El mapa: quién hace qué

1. **App Spring Boot:** Genera métricas, trazas y logs.
2. **Micrometer:** API de instrumentación (metrics + tracing).
3. **OpenTelemetry:** Estándar y protocolo OTLP para enviar.
4. **Collector:** Recibe, procesa y reparte.
5. **Prometheus - Tempo:** Guardan métricas y trazas.
6. **Grafana:** Dashboard y exploración.

## Micrometer: instrumenta una vez

1. Nuestro código.
2. Micrometer:
   - Métricas → Prometheus/OTLP.
   - Trazas → OpenTelemetry.
   - Logs con `traceId`.

## Tipos de medidores

| Medidor | Comportamiento | Ejemplos |
|---|---|---|
| **Counter** | Solo sube | Peticiones, errores |
| **Gauge** | Sube y baja | Cola, memoria |
| **Timer** | Duración + conteo | Tiempo de respuesta |
| **DistributionSummary** | Tamaños, bytes, importes | Payloads, montos |

## La cardinalidad de las etiquetas

- **Baja cardinalidad:** tags de métrica.
- **Alta cardinalidad:** Solo en trazas.

> Cada combinación de etiquetas es una serie nueva.

## OpenTelemetry: el estándar abierto

- **Especificación:** Modelo de métricas, trazas y logs, neutral al proveedor.
- **OTLP:** Protocolo de envío.
- **Convenciones semánticas:** Nombres comunes.
- **SDK y Collector:** Librerías por lenguaje y un agente que procesa y enruta.

## El OpenTelemetry Collector

1. **Receivers:** OTLP, Prometheus.
2. **Processors:** batch, filtros, atributos.
3. **Exporters:** Tempo, Prometheus.
4. **Pipelines:** traces, metrics, logs.

## Spring Boot 4 y OpenTelemetry

- **`spring-boot-starter-opentelemetry`:** Un solo starter, OTLP para trazas y métricas.
- **Propiedad estándar:** `management.opentelemetry.*` y `OTEL_*` (variables de entorno).
- **Docker Compose:** Detecta `otel-collector` y `grafana/otel-lgtm` y se configura solo.
- **Actuator modular:** Cada módulo trae su autoconfiguración (`spring-boot-micrometer-*`).
- **Micrometer 1.17 / Tracing 1.7:** Boot 4.1; incluye instrumentación de Kafka y RabbitMQ.
- **Pruebas de observabilidad:** `@AutoConfigureObservability` y `ObservationRegistry` de test.

## Trazas distribuidas: trace y spans

- **Trace:** Todo el recorrido; comparte el `traceId`.
- **Span:** Una operación con inicio, duración y atributos.

## Propagación de contexto entre servicios

1. Usa el `RestClient.Builder` inyectado: así Spring añade `traceparent` solo.
2. Hilos propios: propaga el contexto.
3. Sampling: probability 1.0 en curso; 1–10 % en producción.

## Spring Boot Actuator

- **Health:** Estado UP/DOWN con detalles y grupos.
- **Info:** Datos de la app; nombre, versión, git, build.
- **Metrics:** Lista y consulta de medidas de Micrometer.
- **Prometheus:** Mismas métricas en formato de texto.

## Health: liveness y readiness

- **Liveness:** Indica si el proceso está vivo; si falla, reinicia el contenedor.
- **Readiness:** Señala si puede recibir tráfico; si no, lo retira del balanceador.

## Prometheus: pull y series de tiempo

1. **Pull (Prometheus pregunta):** Simple; ve si la app está caída (`up=0`).
2. **Push (OTLP al Collector):** Útil para jobs efímeros y firewalls.

> Ambos conviven: la app puede exportar por OTLP y, a la vez, Prometheus puede recibir por pull.

## PromQL esencial

- **`rate`:** Convierte un contador en tasa por segundo.
- **`sum by`:** Agrega por etiqueta, descarta el resto.
- **`histogram_quantile`:** Calcula percentiles desde los buckets.

## Grafana y Tempo

- **Dashboards:** Paneles RED: Rate, Errors, Duration (provisionados desde archivos).
- **Explore + Tempo:** Busca trazas por servicio, duración o error.
- **De métrica a traza:** Exemplars y `traceId` en los logs enlazan los tres pilares.
- **LGTM:** Loki, Grafana, Tempo, Mimir/Prometheus.

## Logs correlacionados

1. Copia el `traceId` del log: sale en cada línea.
2. Pégalo en Tempo: verás la traza completa.
3. Salta al span con error: y vuelve al código.

## Arquitectura del hands-on: cafe-api

1. `curl/load.sh`
2. `cafe-api:8080`
   - **Collector:** `4318`
     - Tempo
   - **Prometheus:** `9090`
     - Grafana

**Componentes:**

- `CoffeeService`: Observation + Counter propios.
- `MilkHealthIndicator`: readiness = leche > 0.
- `InventoryClient`: 2.º "servicio": traza con 2 saltos, 15 % de fallos.