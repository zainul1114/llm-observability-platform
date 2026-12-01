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

**GitHub rendering note:** This section contains standalone HTML/CSS source. The fenced block displays the code on GitHub; GitHub does not execute embedded HTML or CSS from a fenced code block. To view the colored diagram, save the block contents as `architecture.html` and open it in a browser. For a diagram rendered directly on GitHub, use a Mermaid diagram instead.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Self-Hosted LLM Observability Architecture</title>
  <style>
    :root {
      --border: #dedede;
      --text: #111827;
      --muted: #64748b;
      --background: #ffffff;
      --page: #f8fafc;
      --blue: #e8effd;
      --purple: #f1eafe;
      --green: #e3f5ef;
      --orange: #fff0e5;
      --gray: #f3f4f6;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 24px;
      background: var(--page);
      color: var(--text);
      font-family: Arial, Helvetica, sans-serif;
    }

    .architecture {
      width: min(100%, 820px);
      margin: 0 auto;
      padding: 14px;
      border: 1px solid var(--border);
      border-radius: 18px;
      background: var(--background);
    }

    .title {
      margin: 2px 0 14px;
      text-align: center;
      font-size: 19px;
      line-height: 1.3;
      font-weight: 600;
    }

    .section-label {
      display: inline-block;
      margin: 3px 0 8px;
      padding: 3px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 600;
      line-height: 1.2;
    }

    .label-blue { background: var(--blue); color: #1d4ed8; }
    .label-purple { background: var(--purple); color: #6d28d9; }
    .label-green { background: var(--green); color: #047857; }
    .label-orange { background: var(--orange); color: #c2410c; }
    .label-gray { background: var(--gray); color: #4b5563; }

    .component {
      min-height: 62px;
      padding: 12px 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 5px;
      text-align: center;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: #fff;
    }

    .component.soft-blue,
    .component.soft-purple,
    .component.soft-green,
    .component.soft-orange {
      border-color: transparent;
    }

    .soft-blue { background: var(--blue); }
    .soft-purple { background: var(--purple); }
    .soft-green { background: var(--green); }
    .soft-orange { background: var(--orange); }

    .heading {
      font-size: 14px;
      line-height: 1.25;
      font-weight: 600;
    }

    .description {
      color: var(--muted);
      font-size: 11px;
      line-height: 1.35;
    }

    .arrow {
      height: 25px;
      display: grid;
      place-items: center;
      color: #555;
      font-size: 17px;
      line-height: 1;
    }

    .grid-2, .grid-3 {
      display: grid;
      gap: 9px;
    }

    .grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .grid-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }

    .mini {
      min-height: 65px;
      padding: 10px 8px;
    }

    .mini .heading { font-size: 13px; }
    .mini .description { font-size: 10px; }

    .icon {
      width: 19px;
      height: 19px;
      stroke: currentColor;
      fill: none;
      stroke-width: 1.8;
      stroke-linecap: round;
      stroke-linejoin: round;
    }

    .divider {
      border: 0;
      border-top: 1px solid #ececec;
      margin: 13px 0 11px;
    }

    .footer {
      padding: 12px 5px 2px;
      text-align: center;
      color: var(--muted);
      font-size: 10px;
      line-height: 1.45;
    }

    @media (max-width: 520px) {
      body { padding: 10px; }
      .architecture { padding: 9px; }
      .grid-3 { grid-template-columns: 1fr; }
      .heading { font-size: 13px; }
      .description { font-size: 10px; }
    }
  </style>
</head>
<body>
  <main class="architecture" aria-label="Self-hosted LLM observability architecture">
    <h1 class="title">Self-Hosted LLM Platform</h1>

    <section aria-labelledby="application-layer">
      <div class="section-label label-blue" id="application-layer">Application layer</div>
      <div class="component soft-blue">
        <div class="heading">Streamlit Application</div>
        <div class="description">Chat UI · User requests · Responses</div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="component">
        <div class="heading">LiteLLM API Gateway</div>
        <div class="description">Authentication · Routing · Rate limits · Token usage</div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="component">
        <div class="heading">vLLM Inference Layer</div>
        <div class="grid-2" style="width:100%; margin-top:4px;">
          <div class="component soft-green mini">
            <div class="heading">Qwen2.5-Coder</div>
            <div class="description">Generation endpoint</div>
          </div>
          <div class="component soft-green mini">
            <div class="heading">BGE-M3</div>
            <div class="description">Embedding endpoint</div>
          </div>
        </div>
        <div class="description" style="align-self:flex-start; margin-top:3px;">RTX A4000 · 16 GB VRAM</div>
      </div>
    </section>

    <hr class="divider" />

    <section aria-labelledby="observability-layer">
      <div class="section-label label-purple" id="observability-layer">Observability layer</div>
      <div class="component soft-purple">
        <div class="heading">OpenTelemetry Instrumentation</div>
        <div class="description">HTTP traces · Application JSON logs · Telemetry</div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="component soft-purple">
        <div class="heading">OpenTelemetry Collector</div>
        <div class="description">Receive · Process · Batch · Export</div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="grid-2">
        <div class="component mini">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M12 3v8M7 7l5-4 5 4M5 14h14M7 14v5h10v-5"/>
            <circle cx="12" cy="11" r="2"/>
          </svg>
          <div class="heading">Jaeger</div>
          <div class="description">Distributed traces</div>
        </div>
        <div class="component mini">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M4 19V5M4 19h17M8 15l3-4 3 2 5-7"/>
          </svg>
          <div class="heading">Prometheus</div>
          <div class="description">Metrics scraping</div>
        </div>
      </div>
    </section>

    <hr class="divider" />

    <section aria-labelledby="infrastructure-layer">
      <div class="section-label label-green" id="infrastructure-layer">Infrastructure monitoring</div>
      <div class="grid-3">
        <div class="component mini">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <rect x="5" y="5" width="14" height="14" rx="2"/>
            <path d="M9 2v3M15 2v3M9 19v3M15 19v3M2 9h3M2 15h3M19 9h3M19 15h3"/>
          </svg>
          <div class="heading">DCGM Exporter</div>
          <div class="description">GPU metrics</div>
        </div>
        <div class="component mini">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <rect x="4" y="4" width="16" height="16" rx="2"/>
            <path d="M8 8h8M8 12h8M8 16h5"/>
          </svg>
          <div class="heading">Node Exporter</div>
          <div class="description">Host metrics</div>
        </div>
        <div class="component mini">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <rect x="3" y="4" width="18" height="6" rx="1"/>
            <rect x="3" y="14" width="18" height="6" rx="1"/>
            <path d="M7 7h.01M7 17h.01M11 7h6M11 17h6"/>
          </svg>
          <div class="heading">cAdvisor</div>
          <div class="description">Container metrics</div>
        </div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="component soft-green">
        <div class="heading">Prometheus</div>
        <div class="description">Central metrics storage and queries</div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="component">
        <div class="heading">Alertmanager</div>
        <div class="description">Alerts · Notifications · Routing</div>
      </div>
    </section>

    <hr class="divider" />

    <section aria-labelledby="logging-layer">
      <div class="section-label label-orange" id="logging-layer">Centralized logging</div>
      <div class="component soft-orange">
        <div class="heading">Docker Containers + Application JSON Logs</div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="component">
        <div class="heading">Grafana Alloy</div>
        <div class="description">Docker discovery · Log collection · Processing</div>
      </div>
      <div class="arrow" aria-hidden="true">↓</div>
      <div class="component soft-orange">
        <div class="heading">Loki</div>
        <div class="description">Centralized log storage · Log queries</div>
      </div>
    </section>

    <hr class="divider" />

    <section aria-labelledby="storage-layer">
      <div class="section-label label-gray" id="storage-layer">Persistent storage and coordination</div>
      <div class="grid-2">
        <div class="component mini">
          <div class="heading">PostgreSQL</div>
          <div class="description">LiteLLM database</div>
        </div>
        <div class="component mini">
          <div class="heading">Redis</div>
          <div class="description">Optional cache</div>
        </div>
      </div>
    </section>

    <hr class="divider" />

    <section aria-labelledby="visualization-layer">
      <div class="section-label label-green" id="visualization-layer">Unified visualization</div>
      <div class="component soft-green">
        <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
          <rect x="3" y="3" width="8" height="8" rx="1"/>
          <rect x="13" y="3" width="8" height="5" rx="1"/>
          <rect x="13" y="10" width="8" height="11" rx="1"/>
          <rect x="3" y="13" width="8" height="8" rx="1"/>
        </svg>
        <div class="heading">Grafana</div>
        <div class="description">Prometheus · Loki · Jaeger</div>
        <div class="description">Dashboards · Logs · Traces · Alerts</div>
      </div>
    </section>

    <footer class="footer">
      Log exploration → View trace in Jaeger. Trace correlation requires a propagated trace ID in application logs and a configured Grafana link.
    </footer>
  </main>
</body>
</html>
```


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


