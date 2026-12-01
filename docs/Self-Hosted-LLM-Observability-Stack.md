---
subtitle: Docker Compose deployment with all 16 components
title: Self-Hosted LLM Observability Architecture
---

# Self-Hosted LLM Observability Stack

This document describes the updated single-host architecture for a
self-hosted LLM platform using Docker Compose. It includes all 16
components from the recommendation table, their connections, and the
four main data flows.

## 1. Components

  ------------------------------------------------------------------------
                     \# Component        Recommendation   Purpose
  --------------------- ---------------- ---------------- ----------------
                      1 LiteLLM          Keep             Central API
                                                          gateway

                      2 Streamlit        Keep             User interface

                      3 vLLM             Keep             Model inference

                      4 OpenTelemetry    Keep             Standard
                                                          telemetry and
                                                          context
                                                          propagation

                      5 OpenTelemetry    Add              Central
                        Collector                         telemetry
                                                          routing and
                                                          processing

                      6 Jaeger           Keep initially   Distributed
                                                          tracing

                      7 Prometheus       Add              Metrics
                                                          collection and
                                                          querying

                      8 Loki             Keep             Centralized log
                                                          aggregation

                      9 Grafana Alloy    Keep             Docker log
                                                          discovery and
                                                          collection

                     10 Grafana          Keep             Unified
                                                          dashboards and
                                                          exploration

                     11 PostgreSQL       Add              LiteLLM
                                                          persistent
                                                          database

                     12 Redis            Optional         Caching and
                                                          coordination
                                                          where supported

                     13 NVIDIA DCGM      Add              GPU metrics
                        Exporter                          

                     14 cAdvisor         Add              Container
                                                          metrics

                     15 Node Exporter    Add              Host metrics

                     16 Alertmanager     Add              Alert routing
                                                          and delivery
  ------------------------------------------------------------------------

## 2. Recommended architecture

The HTML/CSS diagram below is embedded directly in this Markdown file.
It is designed as a responsive, dark-themed architecture view. It can
also be copied into a standalone `.html` file and opened in a browser.

```{=html}
<style>
.architecture {
  --bg: #0b1220;
  --panel: #111c2e;
  --panel2: #16243a;
  --line: #52647d;
  --text: #e8eef8;
  --muted: #a8b7cc;
  --blue: #60a5fa;
  --purple: #c4a7ff;
  --green: #6ee7b7;
  --orange: #fdba74;
  color: var(--text);
  background: var(--bg);
  padding: 24px;
  border-radius: 16px;
  font-family: Arial, sans-serif;
}
.architecture * { box-sizing: border-box; }
.architecture h2, .architecture h3 { margin: 0 0 12px; }
.architecture .subtitle { color: var(--muted); margin: 0 0 20px; }
.architecture .layer {
  border: 1px solid #33445d;
  background: var(--panel);
  border-radius: 12px;
  padding: 16px;
  margin: 14px 0;
}
.architecture .layer-title {
  color: var(--muted);
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 1.2px;
  margin-bottom: 12px;
}
.architecture .nodes {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 10px;
}
.architecture .node {
  background: var(--panel2);
  border: 1px solid #3b506d;
  border-left: 4px solid var(--blue);
  border-radius: 9px;
  padding: 12px;
  min-height: 76px;
}
.architecture .node strong { display: block; margin-bottom: 5px; }
.architecture .node small { color: var(--muted); line-height: 1.4; }
.architecture .purple { border-left-color: var(--purple); }
.architecture .green { border-left-color: var(--green); }
.architecture .orange { border-left-color: var(--orange); }
.architecture .arrow {
  text-align: center;
  color: var(--muted);
  font-size: 22px;
  line-height: 1.2;
  padding: 2px;
}
.architecture .arrow span {
  display: inline-block;
  border: 1px solid #40536f;
  border-radius: 20px;
  padding: 3px 12px;
  font-size: 11px;
  letter-spacing: .2px;
}
.architecture .flow-note {
  color: var(--muted);
  font-size: 13px;
  margin-top: 10px;
}
.architecture .split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}
.architecture .footer {
  color: var(--muted);
  font-size: 12px;
  margin-top: 16px;
}
@media (max-width: 620px) {
  .architecture { padding: 14px; }
  .architecture .split { grid-template-columns: 1fr; }
}
</style>
```
```{=html}
<div class="architecture">
```
```{=html}
<h2>
```
Self-Hosted LLM Platform
```{=html}
</h2>
```
```{=html}
<p class="subtitle">
```
Application, inference, telemetry, infrastructure monitoring, logging,
storage and alerting.
```{=html}
</p>
```
```{=html}
<section class="layer">
```
::: layer-title
Application layer
:::

```{=html}
<div class="nodes">
```
      <div class="node"><strong>Streamlit</strong><small>Chat UI · User sessions · Feedback</small></div>
      <div class="node"><strong>LiteLLM API Gateway</strong><small>Authentication · Model routing · Rate limits · Usage controls</small></div>
    </div>
    <div class="arrow">Streamlit → LiteLLM → vLLM</div>

```{=html}
</section>
```
```{=html}
<section class="layer">
```
::: layer-title
Inference layer · RTX A4000 16 GB VRAM
:::

```{=html}
<div class="nodes">
```
      <div class="node green"><strong>vLLM · Qwen2.5-Coder 1.5B</strong><small>Text generation endpoint</small></div>
      <div class="node green"><strong>vLLM · BGE-M3</strong><small>Embedding endpoint; validate pooling/embedding support for the selected vLLM version</small></div>
    </div>
    <p class="flow-note">Keep separate model endpoints. Both services compete for the same physical GPU memory if run simultaneously.</p>

```{=html}
</section>
```
```{=html}
<section class="layer">
```
::: layer-title
Telemetry instrumentation and routing
:::

```{=html}
<div class="nodes">
```
      <div class="node purple"><strong>OpenTelemetry SDK / instrumentation</strong><small>HTTP spans · Trace context · Application telemetry</small></div>
      <div class="node purple"><strong>OpenTelemetry Collector</strong><small>OTLP receiver · Batch · Memory limiter · Export pipelines</small></div>
    </div>
    <div class="arrow">Applications → OTLP → Collector → Trace backend</div>
    <div class="nodes">
      <div class="node purple"><strong>Jaeger</strong><small>Distributed trace storage and trace exploration</small></div>
      <div class="node purple"><strong>Prometheus</strong><small>Scrapes metrics endpoints and exporters</small></div>
    </div>

```{=html}
</section>
```
```{=html}
<section class="layer">
```
::: layer-title
Infrastructure metrics
:::

```{=html}
<div class="nodes">
```
      <div class="node green"><strong>NVIDIA DCGM Exporter</strong><small>GPU utilization · VRAM · Temperature · Power</small></div>
      <div class="node green"><strong>Node Exporter</strong><small>Host CPU · RAM · Disk · Network</small></div>
      <div class="node green"><strong>cAdvisor</strong><small>Container CPU · Memory · Network · Filesystem</small></div>
    </div>
    <div class="arrow">Exporters + LiteLLM/vLLM metrics → Prometheus</div>
    <div class="nodes">
      <div class="node green"><strong>Prometheus</strong><small>Time-series metrics · PromQL · Alert rules</small></div>
      <div class="node orange"><strong>Alertmanager</strong><small>Groups, routes and delivers alerts to configured receivers</small></div>
    </div>

```{=html}
</section>
```
```{=html}
<section class="layer">
```
::: layer-title
Centralized logging
:::

```{=html}
<div class="nodes">
```
      <div class="node orange"><strong>Docker containers</strong><small>Streamlit · LiteLLM · vLLM · Collector · Supporting services</small></div>
      <div class="node orange"><strong>Grafana Alloy</strong><small>Docker discovery · Log collection · Parsing · Labels</small></div>
      <div class="node orange"><strong>Loki</strong><small>Log ingestion · Storage · LogQL queries</small></div>
    </div>
    <div class="arrow">Docker logs → Alloy → Loki → Grafana</div>

```{=html}
</section>
```
```{=html}
<section class="layer">
```
::: layer-title
Persistence and coordination
:::

```{=html}
<div class="nodes">
```
      <div class="node"><strong>PostgreSQL</strong><small>LiteLLM persistent database and operational metadata</small></div>
      <div class="node"><strong>Redis · Optional</strong><small>Cache and coordination for features configured to use Redis</small></div>
    </div>

```{=html}
</section>
```
```{=html}
<section class="layer">
```
::: layer-title
Unified visualization
:::

::: nodes
      <div class="node green"><strong>Grafana</strong><small>Prometheus metrics + Loki logs + Jaeger traces · Dashboards · Explore · Alert views</small></div>
    </div>
    <p class="flow-note">Grafana is the operational entry point. From a Loki log containing a valid trace_id, use a configured derived field or trace correlation link to open the matching Jaeger trace.</p>

```{=html}
</section>
```
```{=html}
<p class="footer">
```
Architecture view: logical connections, not a deployment topology or a
guarantee that every integration is automatically enabled.
```{=html}
</p>
```
:::

## 3. End-to-end data flows

### Flow A --- User request and inference

``` text
User
  |
  v
Streamlit
  |
  | OpenAI-compatible API request
  v
LiteLLM API Gateway
  |
  | model routing
  v
vLLM endpoint
  |----------------------|
  v                      v
Qwen2.5-Coder           BGE-M3
generation              embeddings
  |                      |
  +----------+-----------+
             |
             v
      Response to LiteLLM
             |
             v
      Response to Streamlit
```

**Notes**

-   Streamlit should call LiteLLM, not the vLLM model endpoints
    directly.
-   LiteLLM exposes stable logical model names such as `qwen-coder` and
    `bge-m3`.
-   BGE-M3 is an embedding workload; verify that the chosen LiteLLM
    route calls the embeddings API and that the deployed vLLM version
    supports the model's pooling configuration.
-   On one RTX A4000, test each model separately first. Running both
    concurrently requires careful VRAM budgeting and load testing.

### Flow B --- Distributed tracing

``` text
Streamlit instrumentation
        |
        v
LiteLLM instrumentation
        |
        v
vLLM request instrumentation (where supported)
        |
        v
OpenTelemetry OTLP exporter
        |
        v
OpenTelemetry Collector
        |
        v
Jaeger
        |
        v
Grafana Jaeger data source / trace exploration
```

Use W3C Trace Context propagation (`traceparent`) across HTTP calls. The
trace ID should be included in structured application logs so logs can
link to traces. Instrumentation coverage varies by component; verify
propagation with a test request rather than assuming every service emits
spans automatically.

### Flow C --- Metrics and alerting

``` text
LiteLLM /metrics ----------------------+
vLLM /metrics ------------------------|
NVIDIA DCGM Exporter -----------------|
Node Exporter ------------------------|--> Prometheus
cAdvisor ----------------------------|       |
Other application metrics -----------+       |
                                               v
                                      Prometheus alert rules
                                               |
                                               v
                                          Alertmanager
                                               |
                                               v
                                  Email / chat / webhook receiver
```

Prometheus normally scrapes these endpoints. Exporters do not push
metrics to Prometheus. Configure scrape targets, labels, recording rules
and alert rules explicitly.

### Flow D --- Docker and application logs

``` text
Docker container stdout/stderr
       |
       v
Grafana Alloy
       |
       | discover containers
       | parse JSON when applicable
       | attach service/container labels
       v
Loki
       |
       v
Grafana Explore
       |
       | filter by service, level, model or trace_id
       v
Derived field / trace link
       |
       v
Jaeger trace
```

Use structured JSON logs with fields such as `timestamp`, `level`,
`service`, `message`, `trace_id`, `span_id`, `model`, `duration_ms` and
`status`. Do not use high-cardinality values such as trace IDs as Loki
index labels; keep them as parsed log fields or structured metadata.

### Flow E --- Database and cache

``` text
                 LiteLLM
                    |
          +---------+---------+
          |                   |
          v                   v
      PostgreSQL             Redis
      Persistent DB       Optional cache /
      and metadata         coordination
```

PostgreSQL is the persistent database for LiteLLM features configured to
use it. Redis is optional; enable it only for specific supported caching
or coordination requirements.

## 4. Connection matrix

  ----------------------------------------------------------------------------
  Source            Destination       Protocol /          Purpose
                                      mechanism           
  ----------------- ----------------- ------------------- --------------------
  User browser      Streamlit         HTTP(S)             UI access

  Streamlit         LiteLLM           HTTP(S),            Chat and embedding
                                      OpenAI-compatible   requests
                                      API                 

  LiteLLM           vLLM Qwen         HTTP,               Text generation
                                      OpenAI-compatible   
                                      API                 

  LiteLLM           vLLM BGE-M3       HTTP, embeddings    Embedding generation
                                      API                 

  LiteLLM           PostgreSQL        PostgreSQL protocol Persistent
                                                          application data

  LiteLLM           Redis             Redis protocol      Optional
                                                          cache/coordination

  Instrumented apps OTel Collector    OTLP/gRPC or        Trace/telemetry
                                      OTLP/HTTP           ingestion

  OTel Collector    Jaeger            OTLP/gRPC or        Trace export
                                      supported OTLP      
                                      transport           

  Prometheus        LiteLLM           HTTP scrape         Gateway metrics

  Prometheus        vLLM              HTTP scrape         Inference metrics

  Prometheus        DCGM Exporter     HTTP scrape         GPU metrics

  Prometheus        Node Exporter     HTTP scrape         Host metrics

  Prometheus        cAdvisor          HTTP scrape         Container metrics

  Prometheus        Alertmanager      Alertmanager API    Alert delivery

  Docker engine/log Grafana Alloy     Docker              Container log
  files                               discovery/log       collection
                                      source              

  Grafana Alloy     Loki              Loki push API       Log ingestion

  Grafana           Prometheus        Prometheus HTTP API Metrics queries

  Grafana           Loki              Loki HTTP API       Log queries

  Grafana           Jaeger            Jaeger query API    Trace exploration
  ----------------------------------------------------------------------------

## 5. Grafana log-to-trace workflow

The target operator workflow is:

1.  Open **Grafana → Explore → Loki**.
2.  Filter logs by service, severity, model or request status.
3.  Open a log record and inspect its `trace_id`.
4.  Select the configured trace link / derived field.
5.  Open the matching trace in **Jaeger**.
6.  Inspect spans, service boundaries, timing and errors.
7.  Compare the trace with Prometheus metrics for the same time window.

For this to work, the trace ID in the log must be the actual active
OpenTelemetry trace ID, and the corresponding trace must have been
exported and retained by Jaeger.

## 6. Suggested Grafana dashboards

  -----------------------------------------------------------------------
  Dashboard                           Main panels
  ----------------------------------- -----------------------------------
  LLM Platform Overview               Request rate, success/error rate,
                                      latency, token throughput

  LiteLLM Gateway                     Requests by model, status codes,
                                      token usage, gateway latency

  vLLM Inference                      Running/waiting requests,
                                      throughput, TTFT, generation
                                      latency

  RTX A4000 GPU                       GPU utilization, VRAM, temperature,
                                      power

  Host Monitoring                     CPU, RAM, disk, network

  Docker Monitoring                   Container CPU, memory, restarts,
                                      network

  Logs and Errors                     Error count, service logs, model
                                      failures

  Distributed Tracing                 Trace search, service latency, span
                                      errors
  -----------------------------------------------------------------------

## 7. Docker Compose deployment groups

For maintainability, organize the Compose deployment into logical
groups. These can remain in one Compose project or be split into
multiple Compose files.

  Group                      Services
  -------------------------- ----------------------------------------------------
  Application                Streamlit, LiteLLM
  Inference                  vLLM Qwen, vLLM BGE-M3
  State                      PostgreSQL, optional Redis
  Telemetry                  OpenTelemetry Collector, Jaeger
  Metrics                    Prometheus, DCGM Exporter, cAdvisor, Node Exporter
  Logs                       Grafana Alloy, Loki
  Visualization and alerts   Grafana, Alertmanager

Recommended startup order:

1.  Start PostgreSQL and optional Redis.
2.  Start the vLLM model services and verify model readiness.
3.  Start LiteLLM and validate model routing.
4.  Start Streamlit and test a request end to end.
5.  Start Jaeger and the OpenTelemetry Collector; validate trace export.
6.  Start Prometheus and infrastructure exporters.
7.  Start Loki and Alloy; validate Docker log ingestion.
8.  Start Grafana and Alertmanager; provision data sources, dashboards
    and alert routes.

Use health checks and readiness checks. `depends_on` alone does not
guarantee that a service is ready to accept requests.

## 8. Production-readiness checklist

-   [ ] Pin container image versions or digests; avoid `latest` for
    repeatable production deployments.
-   [ ] Configure persistent volumes and backup/restore tests for
    PostgreSQL, Grafana, Loki and trace storage.
-   [ ] Configure durable Jaeger storage; default in-memory storage is
    not a durable trace backend.
-   [ ] Add health checks, restart policies and resource limits.
-   [ ] Use Docker secrets or a protected secrets manager for
    credentials.
-   [ ] Keep internal service ports on private Docker networks; expose
    only the required reverse-proxy entry points.
-   [ ] Enable TLS and authentication for user-facing endpoints and
    administrative UIs.
-   [ ] Restrict Docker socket access used by Alloy.
-   [ ] Configure log, metric and trace retention.
-   [ ] Redact API keys, credentials, personal data and sensitive
    prompt/completion content from telemetry.
-   [ ] Use trace IDs as log fields, not Loki index labels.
-   [ ] Validate trace context propagation across Streamlit, LiteLLM and
    inference services.
-   [ ] Monitor GPU memory before running both vLLM services
    simultaneously on the 16 GB RTX A4000.
-   [ ] Test alert delivery and backup restoration.
-   [ ] Document operational runbooks for model failure, GPU OOM, high
    latency and storage exhaustion.

## 9. Important architecture boundaries

-   **OpenTelemetry** is the instrumentation and telemetry standard;
    **OpenTelemetry Collector** receives, processes and exports
    telemetry.
-   **Grafana Alloy** is used here for Docker log collection and
    forwarding to Loki. It is not a replacement for application trace
    instrumentation.
-   **Prometheus** scrapes metrics endpoints; it is not a log or trace
    backend.
-   **Jaeger** stores and serves traces; Grafana provides a unified
    exploration interface.
-   **Alertmanager** handles alert routing and delivery; Prometheus
    evaluates alert rules.
-   **PostgreSQL** is required for the selected LiteLLM persistent
    database configuration. **Redis** remains optional.
-   Docker Compose is appropriate for a single-host deployment, but does
    not by itself provide multi-host high availability.

## 10. Official documentation

-   [LiteLLM documentation](https://docs.litellm.ai/)
-   [Streamlit documentation](https://docs.streamlit.io/)
-   [vLLM documentation](https://docs.vllm.ai/)
-   [OpenTelemetry documentation](https://opentelemetry.io/docs/)
-   [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
-   [Jaeger documentation](https://www.jaegertracing.io/docs/)
-   [Prometheus documentation](https://prometheus.io/docs/)
-   [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
-   [Grafana Alloy
    documentation](https://grafana.com/docs/alloy/latest/)
-   [Grafana documentation](https://grafana.com/docs/grafana/latest/)
-   [NVIDIA DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter)
-   [cAdvisor](https://github.com/google/cadvisor)
-   [Node Exporter](https://github.com/prometheus/node_exporter)
-   [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
-   [PostgreSQL documentation](https://www.postgresql.org/docs/)
-   [Redis documentation](https://redis.io/docs/)

------------------------------------------------------------------------

**Architecture summary:** Streamlit sends requests through LiteLLM to
vLLM. OpenTelemetry instrumentation sends traces through the Collector
to Jaeger. Prometheus scrapes LiteLLM, vLLM and infrastructure
exporters. Alloy collects Docker logs and sends them to Loki. Grafana
unifies metrics, logs and traces, while Alertmanager delivers Prometheus
alerts. PostgreSQL provides LiteLLM persistence and Redis is optional.

