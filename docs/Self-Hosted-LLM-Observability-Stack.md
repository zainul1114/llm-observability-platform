# Self-Hosted LLM Observability Stack

A Docker Compose-based, self-hosted platform for serving LLMs and observing application requests, model inference, GPU/host/container health, logs, and distributed traces.

## Architecture at a glance

The platform is organized into six deployment phases:

1. Architecture diagram
2. Application layer — Streamlit and LiteLLM
3. Inference layer — vLLM
4. Persistent storage — PostgreSQL and Redis
5. Observability layer — OpenTelemetry, Jaeger, DCGM Exporter, Node Exporter, and cAdvisor
6. Centralized logging and visualization — Docker/application JSON logs, Grafana Alloy, Loki, Prometheus, and Grafana

## 1. Complete architecture diagram

The following diagram uses **raw HTML tables** with full-width layout, cell padding, borders, and background colors. Keep the HTML flush-left in the Markdown file: do not indent it and do not wrap it in triple backticks. Leave one blank line before `<table>` and one blank line after `</table>`.

<table width="100%" border="0" cellpadding="0" cellspacing="0">
<tr><td align="center" bgcolor="#f8fafc">
<table width="100%" border="1" cellpadding="12" cellspacing="0">
<tr><td align="center" bgcolor="#ffffff"><strong>Self-Hosted LLM Platform</strong></td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="10" cellspacing="0">
<tr><td bgcolor="#dbeafe"><strong>Application Layer</strong></td></tr>
<tr><td align="center" bgcolor="#eff6ff"><strong>Streamlit Application</strong><br><small>Chat UI · User requests · Responses</small></td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ HTTP API request</td></tr>
<tr><td align="center" bgcolor="#f8fafc"><strong>LiteLLM API Gateway</strong><br><small>Authentication · Routing · Rate limits · Token usage</small></td></tr>
</table>
</td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ OpenAI-compatible inference API</td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="10" cellspacing="0">
<tr><td colspan="2" bgcolor="#dcfce7"><strong>vLLM Inference Layer — NVIDIA RTX A4000 (16 GB VRAM)</strong></td></tr>
<tr>
<td width="50%" align="center" bgcolor="#e6f7f1"><strong>Qwen2.5-Coder 1.5B</strong><br><small>Text and code generation</small></td>
<td width="50%" align="center" bgcolor="#e6f7f1"><strong>BGE-M3</strong><br><small>Embeddings / pooling</small></td>
</tr>
<tr><td colspan="2" align="center" bgcolor="#ffffff"><small>Separate model endpoints · Validate concurrent GPU memory usage</small></td></tr>
</table>
</td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="10" cellspacing="0">
<tr><td colspan="2" bgcolor="#f1f5f9"><strong>Persistent Storage and Coordination</strong></td></tr>
<tr>
<td width="50%" align="center" bgcolor="#f8fafc"><strong>PostgreSQL</strong><br><small>LiteLLM persistent database</small></td>
<td width="50%" align="center" bgcolor="#f8fafc"><strong>Redis (optional)</strong><br><small>Cache / coordination</small></td>
</tr>
</table>
</td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="10" cellspacing="0">
<tr><td bgcolor="#ede9fe"><strong>Observability Layer — Traces and Telemetry</strong></td></tr>
<tr><td align="center" bgcolor="#f5f3ff"><strong>OpenTelemetry Instrumentation</strong><br><small>HTTP spans · Trace context · Application telemetry</small></td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ OTLP</td></tr>
<tr><td align="center" bgcolor="#f5f3ff"><strong>OpenTelemetry Collector</strong><br><small>Receive · Process · Batch · Export</small></td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ Trace export</td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="10" cellspacing="0">
<tr>
<td width="50%" align="center" bgcolor="#faf5ff"><strong>Jaeger</strong><br><small>Distributed tracing</small></td>
<td width="50%" align="center" bgcolor="#f0fdfa"><strong>Prometheus</strong><br><small>Metrics collection and storage</small></td>
</tr>
</table>
</td></tr>
<tr><td align="center" bgcolor="#f5f3ff"><strong>Infrastructure Metrics Exporters</strong></td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="9" cellspacing="0">
<tr>
<td width="33%" align="center" bgcolor="#f8fafc"><strong>DCGM Exporter</strong><br><small>GPU metrics</small></td>
<td width="34%" align="center" bgcolor="#f8fafc"><strong>Node Exporter</strong><br><small>Host metrics</small></td>
<td width="33%" align="center" bgcolor="#f8fafc"><strong>cAdvisor</strong><br><small>Container metrics</small></td>
</tr>
</table>
</td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ Scraped by Prometheus</td></tr>
<tr><td align="center" bgcolor="#dcfce7"><strong>Prometheus</strong><br><small>Time-series metrics · PromQL · Alert rules</small></td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ Alerts</td></tr>
<tr><td align="center" bgcolor="#f8fafc"><strong>Alertmanager</strong><br><small>Alert grouping · Routing · Notifications</small></td></tr>
</table>
</td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="10" cellspacing="0">
<tr><td bgcolor="#ffedd5"><strong>Centralized Logging</strong></td></tr>
<tr><td align="center" bgcolor="#fff7ed"><strong>Docker Containers + Application JSON Logs</strong><br><small>Streamlit · LiteLLM · vLLM · Supporting services</small></td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ Container log collection</td></tr>
<tr><td align="center" bgcolor="#f8fafc"><strong>Grafana Alloy</strong><br><small>Discovery · Collection · Parsing · Enrichment</small></td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ Loki push API</td></tr>
<tr><td align="center" bgcolor="#fff7ed"><strong>Loki</strong><br><small>Centralized log storage · LogQL</small></td></tr>
</table>
</td></tr>
<tr><td align="center" bgcolor="#ffffff">↓ Metrics · Logs · Traces</td></tr>
<tr><td>
<table width="100%" border="1" cellpadding="12" cellspacing="0">
<tr><td bgcolor="#ccfbf1"><strong>Unified Visualization</strong></td></tr>
<tr><td align="center" bgcolor="#e6fffa"><strong>Grafana</strong><br><small>Prometheus dashboards · Loki log exploration · Jaeger trace navigation · Log-to-trace correlation</small></td></tr>
</table>
</td></tr>
</table>
</td></tr>
</table>

**GitHub rendering note:** GitHub supports HTML tables, but sanitizes HTML attributes and does not guarantee every color, width, or border style in every view. `bgcolor` and `width` are included as presentation hints; rounded corners require CSS and are not reliably available in GitHub Markdown. If your repository still shows the tags literally, check that this block is not inside a fenced code block, blockquote, or indented code section.

### Architecture flow summary

- **Request path:** User → Streamlit → LiteLLM → vLLM → selected model → LiteLLM → Streamlit.
- **Trace path:** Instrumented services → OpenTelemetry Collector → Jaeger → Grafana.
- **Metrics path:** LiteLLM, vLLM, DCGM Exporter, Node Exporter, and cAdvisor → Prometheus → Grafana.
- **Log path:** Docker/application JSON logs → Grafana Alloy → Loki → Grafana.
- **Storage path:** LiteLLM → PostgreSQL; Redis is optional and used only when configured.
- **Alert path:** Prometheus alert rules → Alertmanager → configured notification destination.

## 2. Deployment phases and tool explanations

### Phase 1 — Architecture diagram

**Goal:** Define the services, their responsibilities, and the paths followed by requests and telemetry before writing Compose files.

The architecture separates the platform into application, inference, storage, observability, logging, and visualization responsibilities. This separation makes each service easier to configure, test, upgrade, and troubleshoot.

### Phase 2 — Application layer: Streamlit and LiteLLM

#### Streamlit

**What it does:** Streamlit provides the user-facing web application, such as a chat interface for submitting prompts and displaying model responses.

**Why it is important:**
- Provides a simple interface for users and testers.
- Manages the interaction flow and session-level UI state.
- Calls the gateway instead of connecting directly to individual model servers.
- Keeps model endpoint details out of the frontend.

**Typical connection:** Streamlit → LiteLLM API.

#### LiteLLM

**What it does:** LiteLLM acts as the central LLM API gateway and provides a consistent API interface for configured model providers and endpoints.

**Why it is important:**
- Provides one API endpoint for multiple models.
- Routes requests to the correct vLLM endpoint.
- Centralizes API-key authentication and access controls.
- Supports rate limits, budgets, retries, and usage tracking when configured.
- Makes it easier to change or add models without changing the frontend integration.

**Typical connection:** Streamlit → LiteLLM → vLLM. LiteLLM can also connect to PostgreSQL for persistent database-backed features.

### Phase 3 — Inference layer: vLLM

#### vLLM

**What it does:** vLLM serves models through high-performance APIs, including OpenAI-compatible endpoints.

**Models in this design:**

| Model | Workload | Typical API use |
|---|---|---|
| Qwen2.5-Coder 1.5B | Text/code generation | Chat completions |
| BGE-M3 | Embedding generation | Embeddings / pooling |

**Why it is important:**
- Hosts the models locally on the NVIDIA GPU.
- Provides API endpoints that LiteLLM can route requests to.
- Supports continuous batching and efficient inference execution.
- Exposes operational metrics that can be monitored.

**GPU consideration:** The RTX A4000 has 16 GB VRAM. Qwen2.5-Coder and BGE-M3 are different workloads. Separate endpoints do not isolate GPU memory. Test each model independently, then test the intended concurrent workload. Confirm the selected vLLM release supports the chosen BGE-M3 pooling configuration. If memory is insufficient, consider running embeddings on CPU or another machine.

### Phase 4 — Persistent storage: PostgreSQL and Redis

#### PostgreSQL

**What it does:** PostgreSQL is the relational database used by LiteLLM for supported persistent gateway data and configuration.

**Why it is important:**
- Keeps database-backed LiteLLM information across container restarts.
- Supports operational features that require a persistent database.
- Provides a reliable relational data store with backup and recovery options.

**Typical connection:** LiteLLM → PostgreSQL.

#### Redis (optional)

**What it does:** Redis is an in-memory data store that can support caching and coordination features when enabled and supported by the application configuration.

**Why it is important:**
- Can reduce repeated work for supported cache use cases.
- Can support coordination or shared state for selected deployments.
- Can help with supported rate-limit or cache workflows.

**Typical connection:** LiteLLM → Redis, only when the selected feature is configured. Redis does not replace PostgreSQL.

### Phase 5 — Observability layer

#### OpenTelemetry

**What it does:** OpenTelemetry is the instrumentation and telemetry standard used to generate and propagate traces, metrics, and logs.

**Why it is important:**
- Adds visibility into requests as they move between services.
- Provides trace context that can connect spans across service boundaries.
- Uses standard OTLP protocols to send telemetry to a Collector or compatible backend.
- Reduces dependence on vendor-specific instrumentation.

**Important:** Installing OpenTelemetry alone does not automatically instrument every service. Configure SDKs, integrations, and context propagation for Streamlit, LiteLLM, and any vLLM components you want to trace.

#### OpenTelemetry Collector

**What it does:** The Collector receives, processes, and exports telemetry.

**Why it is important:**
- Gives applications a central OTLP destination.
- Can batch, filter, enrich, and route telemetry.
- Separates application instrumentation from backend destinations.
- Makes it easier to change or add telemetry backends later.

**Typical connection:** Instrumented applications → OTel Collector → Jaeger for traces.

#### Jaeger

**What it does:** Jaeger stores and provides a user interface for distributed traces.

**Why it is important:**
- Shows the sequence of operations for a request.
- Helps identify slow services and spans.
- Helps investigate errors across service boundaries.
- Supports troubleshooting of end-to-end request latency.

**Typical connection:** OTel Collector → Jaeger → Grafana or Jaeger's own UI.

For durable production tracing, configure an appropriate persistent storage backend and retention policy. Do not assume a default all-in-one development deployment provides durable trace storage.

#### NVIDIA DCGM Exporter

**What it does:** DCGM Exporter exposes NVIDIA GPU telemetry in a format Prometheus can scrape.

**Why it is important:**
- Monitors GPU utilization and memory use.
- Helps identify GPU bottlenecks.
- Provides temperature and power telemetry where supported.
- Helps correlate model performance with GPU conditions.

**Typical connection:** DCGM Exporter → Prometheus.

#### Node Exporter

**What it does:** Node Exporter exposes host-level Linux system metrics.

**Why it is important:**
- Monitors CPU, memory, disk, and network usage.
- Helps distinguish host resource pressure from model-serving problems.
- Provides visibility into the machine running Docker Compose.

**Typical connection:** Node Exporter → Prometheus.

#### cAdvisor

**What it does:** cAdvisor collects resource-usage and performance information about containers.

**Why it is important:**
- Monitors per-container CPU and memory usage.
- Helps identify containers consuming excessive resources.
- Helps investigate container restarts and resource constraints when combined with other monitoring.

**Typical connection:** cAdvisor → Prometheus.

### Phase 6A — Centralized logging: Docker, JSON logs, Alloy, and Loki

#### Docker container logs and application JSON logs

**What they are:** Services write logs to stdout/stderr. Docker captures container output, while applications can emit structured JSON records.

**Why they are important:**
- Provide a record of application events and failures.
- Help troubleshoot startup, configuration, and runtime problems.
- Structured JSON makes fields such as timestamp, severity, service name, and trace ID easier to query.

Recommended JSON fields include `timestamp`, `level`, `service`, `message`, `trace_id`, and `span_id`, when available.

#### Grafana Alloy

**What it does:** Alloy discovers and collects Docker container logs, processes them, and forwards them to Loki.

**Why it is important:**
- Centralizes collection from multiple containers.
- Can parse structured logs and attach useful service/container metadata.
- Reduces the need to inspect each container separately.

**Typical connection:** Docker logs → Grafana Alloy → Loki.

**Security note:** Access to `/var/run/docker.sock` is sensitive, even with a read-only mount. Consider a restricted socket proxy or host-level log collection for hardened deployments.

#### Loki

**What it does:** Loki is a log aggregation system designed to store and query logs.

**Why it is important:**
- Centralizes logs from all platform services.
- Supports filtering and searching with LogQL.
- Integrates with Grafana for log exploration.
- Can link log records to traces when trace IDs are included and Grafana derived fields are configured.

**Typical connection:** Grafana Alloy → Loki → Grafana.

Avoid using high-cardinality values such as trace IDs as Loki index labels. Keep them as structured log fields or metadata and configure a Grafana derived field for trace navigation.

### Phase 6B — Visualization: Prometheus and Grafana

#### Prometheus

**What it does:** Prometheus scrapes and stores time-series metrics exposed by applications and exporters.

**Why it is important:**
- Collects LiteLLM and vLLM application metrics.
- Collects GPU, host, and container metrics from exporters.
- Supports PromQL for analysis.
- Evaluates alerting rules.

**Typical scrape targets:**
- LiteLLM metrics endpoint.
- vLLM metrics endpoint(s).
- NVIDIA DCGM Exporter.
- Node Exporter.
- cAdvisor.

Prometheus normally scrapes these endpoints directly. The OpenTelemetry Collector is not required as an intermediary for these Prometheus scrape targets.

#### Grafana

**What it does:** Grafana is the unified visualization and exploration interface.

**Why it is important:**
- Builds dashboards from Prometheus metrics.
- Searches logs from Loki.
- Explores traces from Jaeger.
- Correlates metrics, logs, and traces during incident investigation.
- Provides a common interface for platform operators.

**Typical data sources:**

| Grafana data source | Backend | Use |
|---|---|---|
| Prometheus | `http://prometheus:9090` | Metrics and dashboards |
| Loki | `http://loki:3100` | Logs and LogQL |
| Jaeger | `http://jaeger:16686` | Distributed traces |

#### Alertmanager (recommended addition)

**What it does:** Alertmanager receives alerts generated by Prometheus and handles grouping, deduplication, routing, and notification delivery.

**Why it is important:**
- Sends notifications when monitored conditions cross configured thresholds.
- Groups related alerts to reduce notification noise.
- Routes alerts to email, chat, or webhook integrations.

**Typical connection:** Prometheus alert rules → Alertmanager → notification destination.

## 3. Overall architecture workflow

### A. User request and model response

1. A user opens the Streamlit application.
2. Streamlit sends the chat or embedding request to LiteLLM.
3. LiteLLM authenticates the request and selects the configured model route.
4. LiteLLM forwards the request to the corresponding vLLM endpoint.
5. vLLM executes Qwen2.5-Coder for generation or BGE-M3 for embedding generation.
6. The model response returns through LiteLLM to Streamlit.
7. Streamlit displays the result to the user.

### B. Trace workflow

1. OpenTelemetry instrumentation creates spans for supported application and HTTP operations.
2. Trace context is propagated across service calls where instrumentation supports it.
3. Services export OTLP telemetry to the OpenTelemetry Collector.
4. The Collector processes and exports traces to Jaeger.
5. Operators inspect trace spans and latency in Jaeger or through Grafana.

### C. Metrics workflow

1. LiteLLM and vLLM expose application metrics.
2. DCGM Exporter exposes GPU metrics.
3. Node Exporter exposes host metrics.
4. cAdvisor exposes container metrics.
5. Prometheus scrapes and stores the metrics.
6. Grafana queries Prometheus and displays dashboards.
7. Prometheus alert rules send firing alerts to Alertmanager.

### D. Log workflow

1. Applications write structured JSON logs to stdout/stderr.
2. Docker captures container output.
3. Grafana Alloy discovers and collects the container logs.
4. Alloy forwards logs to Loki.
5. Operators search and filter logs in Grafana.
6. When a log contains a valid trace ID, Grafana can provide a link to the matching Jaeger trace.

### E. Storage workflow

1. LiteLLM uses PostgreSQL for configured persistent gateway data.
2. Redis is used only for enabled cache or coordination features.
3. Persistent volumes, backups, and retention policies protect the stateful services.

## 4. Log-to-trace correlation

Example structured application log:

```json
{
  "timestamp": "2026-12-01T12:00:00Z",
  "level": "INFO",
  "service": "litellm-proxy",
  "message": "LLM request completed",
  "trace_id": "0123456789abcdef0123456789abcdef",
  "span_id": "0123456789abcdef",
  "model": "qwen-coder",
  "duration_ms": 1250,
  "status": "success"
}
```

Requirements:

- `trace_id` and `span_id` must come from the active OpenTelemetry span context.
- Preserve trace context across service boundaries using W3C Trace Context where supported.
- Configure a Grafana Loki derived field to extract `trace_id` and link to the Jaeger data source.
- Keep trace IDs out of Loki index labels to avoid high-cardinality indexing.
- Never log API keys, passwords, access tokens, or sensitive prompt/response content by default.

**Troubleshooting path:**

`Grafana → Explore → Loki → Search logs → Open trace link → Jaeger → Inspect spans`

## 5. Suggested repository structure

```text
self-hosted-llm-observability/
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
├── docs/
│   ├── architecture.md
│   └── deployment-phases.md
├── streamlit/
│   ├── Dockerfile
│   └── app.py
├── litellm/
│   └── config.yaml
├── otel/
│   └── collector.yaml
├── jaeger/
│   └── config.yaml
├── prometheus/
│   ├── prometheus.yml
│   └── alerts.yml
├── loki/
│   └── loki-config.yaml
├── alloy/
│   └── config.alloy
└── grafana/
    └── provisioning/
        ├── datasources/
        └── dashboards/
```

This is a suggested structure. Add only configuration files that are actually implemented and tested in the repository.

## 6. Deployment order

| Phase | Deploy / configure | Validation |
|---|---|---|
| 1 | Architecture and repository structure | Diagram and service responsibilities reviewed |
| 2 | PostgreSQL; then LiteLLM and Streamlit | UI can call the gateway; database persists |
| 3 | vLLM model endpoints | Model API requests succeed; GPU memory is acceptable |
| 4 | OpenTelemetry Collector and Jaeger | A test request produces a trace |
| 5 | DCGM Exporter, Node Exporter, cAdvisor, Prometheus | GPU, host, container, and app metrics are visible |
| 6 | Docker JSON logs, Alloy, Loki | Container logs appear in Loki |
| 7 | Grafana data sources and dashboards | Metrics, logs, and traces can be explored |
| 8 | Alertmanager and operational hardening | Test alert delivered; backups and retention verified |

## 7. Production-readiness checklist

- [ ] Pin tested container image versions or digests; avoid `latest` in production.
- [ ] Use protected secrets; do not commit real `.env` files or API keys.
- [ ] Keep internal service ports on private Docker networks.
- [ ] Protect Grafana, Jaeger, Prometheus, and administrative endpoints.
- [ ] Configure health checks and service readiness.
- [ ] Configure persistent volumes and backups for stateful services.
- [ ] Set retention and disk-capacity alerts for metrics, logs, and traces.
- [ ] Test GPU memory and concurrent model workloads on the RTX A4000.
- [ ] Verify OpenTelemetry context propagation end to end.
- [ ] Configure trace-ID links from Loki logs to Jaeger.
- [ ] Redact sensitive data from logs and traces.
- [ ] Restrict Docker socket access for Alloy.
- [ ] Test alert delivery through Alertmanager.
- [ ] Document restore procedures and perform a backup-restore test.

## 8. Summary

| Layer | Tools | Main responsibility |
|---|---|---|
| Application | Streamlit, LiteLLM | User interface and central API gateway |
| Inference | vLLM, Qwen2.5-Coder, BGE-M3 | Local model serving |
| Persistent storage | PostgreSQL, Redis (optional) | Gateway persistence and optional cache/coordination |
| Observability | OpenTelemetry, OTel Collector, Jaeger | Instrumentation, telemetry routing, distributed tracing |
| Infrastructure metrics | DCGM Exporter, Node Exporter, cAdvisor | GPU, host, and container monitoring |
| Centralized logging | Docker logs, JSON logs, Grafana Alloy, Loki | Log collection, processing, storage, and search |
| Visualization | Prometheus, Grafana | Metrics collection, dashboards, logs, and trace exploration |
| Alerting | Alertmanager | Alert routing and notifications |

**End goal:** Follow a request from Streamlit through LiteLLM to vLLM; inspect its distributed trace in Jaeger; search its structured logs in Loki; and correlate application latency with GPU, host, and container metrics in Grafana.

