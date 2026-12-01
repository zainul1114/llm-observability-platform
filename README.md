## Architecture and Documentation

Complete self-hosted LLM observability architecture:

[View Architecture and Deployment Guide](docs/Self-Hosted-LLM-Observability-Stack.md)

### Deployment Phases

1. Architecture Diagram
2. Application Layer - Streamlit and LiteLLM
3. Inference Layer - vLLM
4. Persistent Storage - PostgreSQL and Redis
5. Observability Layer - OpenTelemetry, Jaeger,
   DCGM Exporter, Node Exporter and cAdvisor
6. Centralized Logging - Grafana Alloy and Loki
7. Visualization - Prometheus and Grafana
