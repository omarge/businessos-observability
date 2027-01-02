# Manual de Observabilidad BusinessOS

Manual operativo del stack de observabilidad de BusinessOS/Kashbit: métricas, logs, trazas, dashboards, alertas y despliegue. Estado verificado en UAT el **2026-12-30**. Este manual describe lo que está desplegado y comprobado; lo que aún no está activado se marca explícitamente.

## 1. Arquitectura

Stack LGTM (Loki, Grafana, Tempo, Mimir/Prometheus) con recolección por Alloy y OpenTelemetry Collector:

```mermaid
flowchart LR
  subgraph Engines["Engines BusinessOS (11)"]
    E1[Merchant / Payment / Fraud / Routing]
    E2[Subledger / Settlement / Treasury]
    E3[Reconciliation / Chargeback / Security / Aggregator]
  end
  subgraph Collect["Recolección"]
    AL[Grafana Alloy<br/>logs de contenedores]
    OT[OTel Collector<br/>OTLP 4317/4318]
  end
  subgraph Store["Almacenamiento"]
    PR[Prometheus<br/>métricas]
    LO[Loki<br/>logs]
    TE[Tempo<br/>trazas]
  end
  GR[Grafana<br/>dashboards]
  AM[Alertmanager]
  E1 & E2 & E3 -->|/actuator/prometheus o /metrics| PR
  E1 & E2 & E3 -->|javaagent OTel, trazas| OT --> TE
  AL -->|push logs| LO
  PR --> AM
  PR & LO & TE --> GR
```

| Componente | Imagen | Función |
|---|---|---|
| Prometheus | `prom/prometheus:v2.55.1` | Scrape de métricas, recording rules y reglas de alerta |
| Grafana | `grafana/grafana:11.3.1` | Dashboards y Explore (métricas, logs, trazas) |
| Loki | `grafana/loki:3.2.1` | Logs (schema tsdb v13) |
| Tempo | `grafana/tempo:2.6.1` | Trazas distribuidas |
| Alloy | `grafana/alloy:v1.4.2` | Recolección de logs de contenedores Docker → Loki |
| OTel Collector | `otel/opentelemetry-collector-contrib:0.111.0` | Recepción OTLP → Tempo |
| Alertmanager | `prom/alertmanager:v0.28.0` | Enrutamiento de alertas (receptores **sin activar**, ver §7) |
| node-exporter | `prom/node-exporter:v1.8.2` | Métricas del host |
| cAdvisor | `gcr.io/cadvisor/cadvisor:v0.49.1` | Recursos por contenedor |
| kafka-exporter | `danielqsj/kafka-exporter:v1.8.0` | Lag y estado de Kafka |
| postgres-exporter | `prometheuscommunity/postgres-exporter:v0.15.0` | Estado de Postgres |

## 2. Métricas por engine

Cada engine expone métricas Prometheus en su puerto de management, solo dentro de la red interna Docker (sin publicar al host, salvo Grafana). Prometheus scrapea cada 15 s por nombre DNS del contenedor.

| Engine | Job Prometheus | Endpoint | Notas |
|---|---|---|---|
| Merchant | `businessos-merchant` | `:8081/actuator/prometheus` | Management loopback→`0.0.0.0`, exposición `health,prometheus` |
| Payment | `businessos-payment` | `:8081/actuator/prometheus` | Ídem |
| Fraud | `businessos-fraud` | `:8081/actuator/prometheus` | Ídem |
| Routing | `businessos-routing` | `:8081/actuator/prometheus` | Ídem |
| Reconciliation | `businessos-reconciliation` | `:8081/actuator/prometheus` | Ídem |
| Treasury | `businessos-treasury` | `:8586/actuator/prometheus` | Puerto propio 8586 |
| Settlement | `businessos-settlement` | `:8081/actuator/prometheus` | `BUSINESSOS_METRICS_PORT=8081`, `web-application-type=servlet`, `server.port=-1` |
| Chargeback | `businessos-chargeback` | `:8081/actuator/prometheus` | `BUSINESSOS_METRICS_PORT=8081` |
| Subledger | `businessos-subledger` | `:8081/actuator/prometheus` | Actuator+registry agregados en PR #70 de su repo |
| Aggregator | `businessos-aggregator` | `:8081/metrics` | Runtime custom, `METRICS_PORT=8081`; ver §2.2 |
| Security | `businessos-security` | `https://security:8444/actuator/prometheus` | HTTPS+mTLS con certificado, ver §2.1 |
| Payout | `businessos-payout` | `:8081/actuator/prometheus` | `BUSINESSOS_METRICS_PORT=8081`; job añadido al scrape UAT 2027-01-02 |

Exporters: `node`, `cadvisor`, `kafka`, `postgres` y `prometheus` (self-scrape). Estado verificado 2027-01-02: **17/17 targets en `up=1`** (12 engines BusinessOS incluyendo Payout + 5 infra/exporters).

### 2.1 Security: scrape con certificado

El management de Security está forzado por diseño en HTTPS 8444 con mTLS; no acepta HTTP plano ni cambios por configtree. El scrape usa un certificado cliente de una CA de monitoreo dedicada:

- SAN autorizado en el configtree: `spiffe://businessos-uat1/monitoring/prometheus` (clave `businessos.security.management.metrics.allowed-san-uris`).
- La CA de monitoreo se importó al truststore de management de Security (alias `businessos-monitoring-ca`, con respaldo previo del truststore).
- Certificado y llave de Prometheus viven en UAT en `~/businessos-observability-uat/monitoring-ca/`; la llave tiene permisos `600` y dueño `nobody:nogroup` (Prometheus corre como `nobody`; no cambiar su `--user` sin revisar el ownership del volumen de datos).
- El target es `security:8444` con `scheme: https`, `tls_config` (CA de Security + certificado cliente) y `server_name: security`. El contenedor de Security lleva **alias DNS `security`** en la red; si se recrea hay que conservar ese alias. Usar el nombre del contenedor como Host devuelve `400 Invalid SNI`.

### 2.2 Aggregator: métricas de integración

El Aggregator es un runtime custom (sin Spring/Actuator). `MetricsExporter` levanta `/metrics` solo si `METRICS_PORT` está definida. Desde el PR #19 de `businessos-aggregator-integration` (`main` `ba673b2`) registra al arrancar las familias `businessos.integration.*` (security, reliability, reconciliation, treasury CDC) y métricas JVM, con tags `engine=aggregator`, `application=aggregator-engine`. Antes `/metrics` respondía vacío cuando `TREASURY_CDC_ENABLED=false`, porque solo Treasury registraba métricas.

Compilar ese repo exige un checkout de Security en el SHA fijado por `security-contract.lock` (CEPR-08): usar un worktree en ese SHA y `SECURITY_ENGINE_CHECKOUT=<worktree> gradle installDist`. No modificar el pin.

### 2.3 Familias de métricas disponibles

Inventario verificado en Prometheus (UAT, 2026-12-30): ~1,266 nombres de métrica.

| Prefijo | Origen | Ejemplos |
|---|---|---|
| `businessos_payment_*` | Payment | `authorized_total`, `captured_total`, `failed_total`, `refunded_total`, latencias `_count/_sum/_max` |
| `businessos_fraud_*` | Fraud | `approved_total`, `declined_total`, `evaluated_total`, `review_total` |
| `businessos_settlement_*` | Settlement | `total`, `completed_total`, `failed_total` |
| `businessos_treasury_liquidity_*` | Treasury | Reservas y posición de liquidez |
| `businessos_reconciliation_*` | Reconciliation | `break_total`, `matched_total`, `pending_total`, `run_total` |
| `businessos_chargeback_*` | Chargeback | `opened_total`, `won_total`, `lost_total`, `pending_total` |
| `businessos_master_account_*` | Payment/Merchant | Snapshots, lecturas y fallos de cuenta maestra |
| `businessos_integration_*` | Aggregator | Security allowed/denied, inbox/outbox, quarantine, CDC treasury |
| `jvm_*`, `process_*`, `system_*` | Todos | Heap, GC, threads, CPU del proceso |
| `hikaricp_*`, `tomcat_*`, `spring_*`, `logback_events_total` | Spring Boot | Pool de conexiones, HTTP, Kafka listener/template, logs por nivel |
| `kafka_*` | kafka-exporter | `kafka_consumergroup_lag` por grupo/topic/partición |
| `pg_*` | postgres-exporter | Conexiones, transacciones, tamaños |
| `node_*` | node-exporter | CPU, memoria, disco y red del host |
| `container_*` | cAdvisor | CPU/memoria/red por contenedor |

Notas de labels: las series de dominio traen `job`, `instance` y en algunos engines `application`/`engine`. **No hay label `tenant`** en las series actuales; no agrupar por `tenant`. Las latencias de dominio son summaries `_count/_sum/_max` **sin buckets `le`**; no usar `histogram_quantile` sobre ellas, usar latencia promedio `rate(_sum)/rate(_count)`.

### 2.4 Recording rules

Definidas en `configs/prometheus/recording-rules.yml`. Las que tienen datos reales en UAT:

- `businessos:payment_authorized:rate5m`, `businessos:payment_failed:rate5m`, `businessos:payment_error_ratio:rate5m`
- `businessos:fraud_approved:rate5m`, `businessos:fraud_declined:rate5m`, `businessos:fraud_decline_ratio:rate5m`
- `businessos:settlement_completed:rate5m`
- `businessos:payout_completed:rate5m` (Payout Engine scrapeado desde 2027-01-02)
- `businessos:reconciliation_break:rate5m`
- `businessos:chargeback_opened:rate5m`
- `businessos:jvm_heap_ratio`

Otras reglas del archivo (`security_denied`, `*_latency:p95`, `http_error_ratio`) dependen de métricas o labels que no se emiten con esos nombres; quedan sin datos hasta instrumentarlas. Los dashboards usan las métricas reales equivalentes (Spring Security, summary `_sum/_count` y HTTP metrics directas) y no las presentan como si fueran p95/denials inexistentes.

## 3. Logs (Loki + Alloy)

- Alloy descubre contenedores por el socket Docker y empuja sus logs a Loki.
- Labels reales en Loki: **`container`**, `service`, `service_name`. **No hay label `job`** y los logs llegan en texto plano (no JSON): consultar con `{container="businessos-r23-uat-payment"}` y filtrar con regex (`|~ "(?i)error|exception"`), sin `| json`.
- Config de Loki: schema **tsdb v13** (Loki 3.x). La config 2.x (boltdb-shipper v11) no arranca en Loki 3.
- Uso: Grafana → Explore → Loki, o dashboard *Errors & Logs*.
- **Hora y locale de logs (UAT):** logs de engines en `America/Mexico_City` y locale `es-MX` por configuración (Logback en Spring Boot; JVM/SimpleLogger en aggregator), sin cambios de código y manteniendo PostgreSQL en UTC. En engines Spring Boot se agrega el archivo real de configtree `logging.pattern.dateformat` con `yyyy-MM-dd'T'HH:mm:ss.SSSXXX, America/Mexico_City, es-MX` (Logback `DateConverter` acepta patrón, zona y locale; la propiedad existe en Spring Boot). El aggregator (SLF4J SimpleLogger, sin configtree) usa en su contenedor `TZ=America/Mexico_City` y `JAVA_TOOL_OPTIONS` con `-Duser.timezone=America/Mexico_City -Duser.language=es -Duser.country=MX -Dorg.slf4j.simpleLogger.showDateTime=true -Dorg.slf4j.simpleLogger.dateTimeFormat="yyyy-MM-dd'T'HH:mm:ss.SSSXXX"`. Los dashboards de Grafana llevan `timezone: America/Mexico_City` y `locale: es-MX` versionados en `configs/grafana/dashboards/`.

## 4. Trazas (OTel + Tempo)

- Los 11 engines corren con el **javaagent de OpenTelemetry** montado de solo lectura, sin cambios de código:
  - `JAVA_TOOL_OPTIONS=-javaagent:/opt/otel/opentelemetry-javaagent.jar`
  - `OTEL_SERVICE_NAME=<engine>-engine`
  - `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318`, protocolo `http/protobuf`
  - Solo trazas: `OTEL_METRICS_EXPORTER=none`, `OTEL_LOGS_EXPORTER=none`
  - `OTEL_RESOURCE_ATTRIBUTES=engine=<engine>,deployment.environment=uat`
- Tempo recibe los 11 servicios (`merchant-engine`, `payment-engine`, …, `aggregator-engine`, `security-engine`).
- Uso: Grafana → Explore → Tempo, buscar por servicio; una traza muestra el recorrido completo de una operación entre engines con tiempos por tramo.
- Efecto colateral conocido: el javaagent alarga el arranque de los engines a ~100 s. Un `up=0` inmediato tras recrear un engine suele ser arranque, no fallo: esperar y verificar logs/endpoint.

## 5. Dashboards

20 dashboards provisionados en la carpeta **BusinessOS** de Grafana (archivos en `configs/grafana/dashboards/`, actualización cada 30 s). Datasources con UID fijos: `prometheus`, `loki`, `tempo` y los PostgreSQL de solo lectura `bospg-payment`, `bospg-subledger`, `bospg-settlement`, `bospg-treasury`, `bospg-reconciliation`, `bospg-fraud`, `bospg-aggregator`, `bospg-payout`, `bospg-chargeback` y `bospg-merchant` (si el provisioning no fija el UID, Grafana asigna aleatorios y los paneles muestran *datasource not found*). Los datasources PostgreSQL se crean por API en UAT con roles dedicados de solo lectura (`default_transaction_read_only=on`, `statement_timeout=15s`, sin escritura); sus contraseñas viven solo en Grafana/UAT y nunca en el repo ni en reportes.

| Archivo | Dashboard | Uso |
|---|---|---|
| `businessos-overview.json` | Overview | Vista general de engines y salud |
| `businessos-executive-summary.json` | Executive Summary | KPIs de negocio para dirección |
| `businessos-multitenant-overview.json` | Multi-Tenant Overview | Vista por tenant/engine |
| `businessos-domain-metrics.json` | Domain Metrics | Métricas de dominio de todos los engines |
| `businessos-slo-overview.json` | SLO Overview | Objetivos de nivel de servicio |
| `businessos-engine-payment.json` | Payment Engine | Cargos, errores y latencia de Payment |
| `businessos-engine-fraud.json` | Fraud Engine | Decisiones antifraude |
| `businessos-engine-treasury.json` | Treasury & Liquidity | Liquidez y reservas |
| `businessos-engine-settlement-payout-recon.json` | Settlement / Payout / Reconciliation | Liquidación y conciliación |
| `engines-payment-settlement-payout.json` | Payment/Settlement/Payout Engines | Vista combinada del flujo de dinero |
| `businessos-kafka-reliability.json` | Kafka & Reliability | Lag de consumidores y confiabilidad de eventos |
| `reliability.json` | Reliability (Outbox/Inbox) | Outbox/inbox, cuarentena y reintentos |
| `businessos-audit.json` | Audit Trail | Auditoría y decisiones de seguridad |
| `businessos-security-compliance.json` | Security & Compliance | Denegaciones y cumplimiento |
| `security.json` | Security Decisions | Allowed vs denied |
| `businessos-errors-logs.json` | Errors & Logs | Errores y logs (Loki) |
| `businessos-traces.json` | Distributed Traces | Trazas (Tempo) |
| `businessos-money-mxn.json` | Money MXN (UAT) | Montos, fee neto, IVA real desde asiento contable (`TAX_COMPONENT_ACCRUED`), payout VALIDATED, reconciliación (PostgreSQL solo lectura) |
| `businessos-operations-latency.json` | Operación y Latencia (UAT) | Percentiles reales por DB, HTTP/TPS, outbox y latencias |
| `businessos-infrastructure.json` | Infraestructura (UAT) | PostgreSQL, Kafka, Temporal app-side, nodo y contenedores |

Los dashboards están adaptados a las métricas que los engines realmente emiten. No se usan labels inexistentes como `tenant` en Prometheus (se eliminaron de variables y consultas); el desglose por merchant de Payment/Settlement/Payout se obtiene de PostgreSQL solo lectura. Donde una métrica no existe se usa la señal real equivalente o se retira el panel, sin inventar series. Para tablas de listado, las filas se ordenan de la más reciente a la más antigua y los montos se formatean con 2 decimales/miles. El IVA de comisión se muestra desde el **asiento contable real** de Subledger en la cuenta existente `TAX_COMPONENT_ACCRUED` (capturas futuras y reversas total/parcial); los journals históricos anteriores al asiento no se reescriben y no contienen IVA separado.

## 6. Acceso y uso diario

- **Grafana UAT:** https://grafana.uat.kashbit.bond (Caddy con HTTPS automático → `127.0.0.1:3000` en el host). Usuario `admin`; la contraseña vive solo en UAT en `~/businessos-observability-uat/grafana-admin.env` (permisos 600), nunca en el repo ni en chats.
- Prometheus no se expone público: se consulta desde Grafana (Explore → Prometheus) o por la red interna.
- Consultas útiles:
  - Salud general: `up` (todos los jobs deben valer 1).
  - Errores de pago: `businessos:payment_error_ratio:rate5m`.
  - Lag de Kafka: `kafka_consumergroup_lag`.
  - Logs de un engine: `{container="businessos-r23-uat-<engine>"} |~ "(?i)error|exception"`.
  - Trazas: Explore → Tempo → servicio `<engine>-engine`.

## 7. Alertas

Reglas definidas en `configs/prometheus/alert-rules.yml` (20 alertas):

| Alerta | Severidad | Qué detecta |
|---|---|---|
| `LivenessLoss` | critical | Engine sin responder |
| `PostgresDown` | critical | Postgres caído |
| `TenantIsolationViolationSuspected` | critical | Posible violación de aislamiento entre tenants |
| `KafkaDown` | high | Kafka caído |
| `ReconciliationLag` | high | Atraso de conciliación |
| `SecurityDenialRateHigh` | high | Tasa alta de denegaciones de seguridad |
| `QuarantineSpike` | high | Pico de eventos en cuarentena |
| `PaymentErrorRatioHigh` | high | Ratio de errores de pago alto |
| `LatencySLOBreach` | high | Latencia fuera de SLO |
| `HttpErrorRatioHigh` | high | Ratio de errores HTTP alto |
| `LiquidityReservationFailureHigh` | high | Fallos de reserva de liquidez |
| `LiquidityFundingFailed` | high | Fondeo de liquidez fallido |
| `UnknownMoneyState` | medium | Estado de dinero desconocido |
| `OutboxPendingHigh` | warning | Outbox con pendientes altos |
| `SecurityDenialsSpike` | warning | Pico de denegaciones |
| `ComplianceAuditFailure` | warning | Fallo de auditoría de cumplimiento |
| `FraudDeclineRatioHigh` | warning | Ratio de declinaciones de fraude alto |
| `DomainLatencySpike` | warning | Pico de latencia de dominio |
| `LiquidityInsufficientSpike` | warning | Liquidez insuficiente |
| `LiquidityReservationLatencyHigh` | warning | Latencia de reserva de liquidez alta |

Enrutamiento en `configs/alertmanager/alertmanager.yml`: agrupación por `alertname/severity/tenant/engine/job`, rutas por severidad (`critical`, `high`, `warning`) y ruta `security-compliance` para alertas `Security*|Compliance*|Tenant*`, con inhibición de warning/high por critical del mismo `alertname`+`tenant`.

> **Estado actual: alertas NO activadas.** Los receptores de Alertmanager están vacíos por decisión operativa (2026-12-30). Las reglas se evalúan en Prometheus y se pueden ver en Grafana/Prometheus, pero no se envía ninguna notificación. Para activarlas: definir receptores reales (webhook/Slack/email/PagerDuty) con los secretos en archivos `chmod 600` fuera del repo, validar con `amtool check-config` y enviar una alerta de prueba controlada.

## 8. Despliegue

### 8.1 Local (docker compose)

El repo trae `docker-compose.yml` con todo el stack y targets pensados para engines locales (`host.docker.internal:8080-8090`). Variables en `.env` (ver `.env.example`): `KAFKA_BROKER`, `POSTGRES_HOST`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` y `GF_SECURITY_ADMIN_PASSWORD`.

### 8.2 UAT (despliegue verificado)

En UAT el stack corre como contenedores individuales en la red Docker interna `businessos-r23-uat-infra` (red `internal=true`: no publica puertos al host), junto a los engines, con configs sincronizadas desde este repo a `~/businessos-observability-uat/configs/` y un `prometheus-uat.yml` generado con targets por DNS interno (ver §2). El target `businessos-payout:8081` fue añadido y recargado el 2027-01-02; el repo local ya incluía el job `businessos-payout` en `configs/prometheus/prometheus.yml`. Puntos clave:

- **Grafana** publica `127.0.0.1:3000` en el host y además está conectada a la red `bridge` por defecto (la red interna no permite publicar puertos). Caddy apunta a `127.0.0.1:3000`. Al recrear Grafana hay que conservar el puerto publicado y la conexión a `bridge`.
- **Security** lleva alias DNS `security` en la red interna para el scrape mTLS (§2.1). Al recrearlo hay que conservar el alias.
- **Prometheus** corre como `nobody` con su volumen de datos; no recrearlo con otro `--user` sin revisar ownership.
- **Exporters** reusan identidades existentes de UAT leídas dentro del host (nunca impresas): kafka-exporter con SASL `scram-sha512` (ojo: `scram-sha-512` no es válido) contra `kafka:9093` con TLS; postgres-exporter contra Postgres 18 (su collector `stat_bgwriter` reporta error por columna inexistente en PG18, sin afectar el target).
- **cAdvisor** corre privilegiado con `/dev/kmsg`; sus warnings de layerdb son ruido conocido.
- Contraseñas y llaves viven solo en UAT con permisos 600 (`grafana-admin.env`, `monitoring-ca/`); nunca en el repo.

### 8.3 Producción

La carpeta `production/` trae la variante Kubernetes (DaemonSets de Alloy/OTel, object storage S3 para Loki/Tempo, javaagent para engines). No está desplegada; es la ruta de referencia para producción.

### 8.4 Cambios y sincronización

Flujo usado y recomendado: rama `fix/...` → cambio mínimo → sincronizar a UAT (`scp` de dashboards/configs) → verificar en Grafana/Prometheus → commit, push, PR y merge squash a `main`. Así el repo nunca revierte lo que corre en UAT. Historial reciente: PR #16 (Loki 3 + UID de dashboard), #17 (dashboards a métricas reales), #18 (latencia promedio sin buckets), #19 (UIDs de datasource), #20 (logs Loki por label `container`).

## 9. Problemas conocidos y diagnóstico

| Síntoma | Causa comprobada | Arreglo |
|---|---|---|
| Panel *datasource Prometheus not found* | Provisioning sin UID fijo | Fijar `uid: prometheus/loki/tempo` en datasources y reiniciar Grafana |
| Dashboard no provisiona | UID de dashboard > 40 caracteres | Acortar el UID en el JSON |
| Loki en restart loop | Config 2.x en Loki 3 | Config tsdb v13 (§3) |
| Paneles de logs vacíos | Consulta `{job=...}` + `\| json` | Usar label `container`, texto plano (§3) |
| Paneles de latencia vacíos | `histogram_quantile` sin buckets `le` | Latencia promedio `rate(_sum)/rate(_count)` |
| `up=0` tras recrear un engine | Arranque lento con javaagent (~100 s) | Esperar y verificar logs/endpoint |
| Security `400 Invalid SNI` | Host distinto de `security` | Target `security:8444` + alias DNS (§2.1) |
| Aggregator `/metrics` vacío | Solo Treasury registraba métricas | PR #19 de aggregator-integration (§2.2) |
| Grafana inaccesible tras recrear | Red interna no publica puertos | Puerto `127.0.0.1:3000` + red `bridge` (§8.2) |
| Prometheus en restart loop | Volumen de datos de otro usuario | Correr como `nobody`, llave legible por 65534 |

Verificación rápida de salud en UAT:

```bash
# Targets de Prometheus (todos en 1)
curl -s "http://<prometheus>:9090/api/v1/query?query=up"
# Grafana
curl -s https://grafana.uat.kashbit.bond/api/health
# Loki
curl -s http://<loki>:3100/ready
# Tempo: servicios con trazas en Grafana Explore → Tempo
```

## 10. Seguridad operativa

- Métricas de engines solo en la red interna; management sin publicar al host.
- Security con mTLS y CA de monitoreo dedicada; llaves solo en UAT (600).
- Grafana tras Caddy con HTTPS y login propio; Prometheus, Loki y Tempo sin exposición pública.
- Secretos nunca en el repo, en chats ni en logs: archivos `chmod 600` en el host.
- Alertas sin receptores hasta decisión explícita de activación (§7).
