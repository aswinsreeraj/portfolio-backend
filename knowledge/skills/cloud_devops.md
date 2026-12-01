# Technical Skills: Cloud, Infrastructure & Observability

## Infrastructure, Multi-Cloud & Containers
- **Docker & Compose**: Multi-stage Docker builds (`CGO_ENABLED=0` static non-root `alpine` containers in Tenome Micro), volume mounts, networking bridges, and Docker Compose orchestration across Postgres/pgvector, Temporal, Redpanda, Vault, Kafka KRaft, Dragonfly, and Ollama.
- **Kubernetes & Packaging**: Deployed ARDA locally on **k3d** and across **AWS, Google Cloud, and Oracle Cloud** using **K3s** server/worker nodes connected via **WireGuard**, packaged with **Helm**, and delivered via **Argo CD**; also authored Tenome Micro Kubernetes Deployments, PVCs (`20Gi` Ollama PVC, SQLite PVCs), HPAs, NGINX Gateway Fabric (`Gateway`/`HTTPRoute`), and `ServiceMonitor` CRDs.
- **IaC & Multi-Cloud**: Provisioned multi-cloud infrastructure with **Terraform** and configured nodes with **Ansible** over **WireGuard** meshes; worked across **AWS** (`EC2`, `S3` via `aws-sdk-go-v2`, `Aurora` / `RDS`, `IAM`, `VPC`), **Google Cloud**, and **Oracle Cloud**.

## CI/CD, Testing & Automation
- **CI/CD Pipelines**: **GitHub Actions** (automated Go/Python/Vitest test runs, Docker image builds, Helm/deploy workflows), **Argo CD** GitOps continuous delivery, and **Jenkins** pipeline practice.
- **Automated Testing**: `go test` across 23 ARDA packages + EVNTX `-race` suites, **Pytest** (`325` tests @ `79%` coverage in ARDA Reliability Service), and **Vitest** (`47` React/TS specs in ARDA Operations Console).
- **Tooling**: Protobuf/gRPC code generation scripts, `Alembic` & `golang-migrate` schema runners.

## Observability & Reliability
- **Structured Logging**: Structured JSON logging (`zerolog`, `zap`, Go `log/slog`, Python JSON logs) with `trace_id`, `span_id`, `request_id`, and `tenant_id` correlation via **Grafana Alloy** -> **Loki**.
- **Metrics & Health**: **Prometheus** instrumentation (`/metrics`, 15s scrapes across ARDA gateway/registry/reliability/worker and Tenome `ServiceMonitor` CRDs) + 3 provisioned **Grafana** dashboards (embedded in ARDA Super Admin UI), gRPC `grpc_health_v1`, and HTTP readiness probes.
- **Tracing**: Distributed **OpenTelemetry** (`OTLP` `:4317`/`:4318`) propagating W3C `TraceContext` (`traceparent`) across React browsers (`generateTraceContext`), Go (`otelhttp`/`otelgrpc`/Temporal interceptor), Python (`TraceContextTextMapPropagator`), and Kafka/Redpanda headers into **Grafana Tempo** (`service-graphs`, `span-metrics`, and bidirectional Tempo-Loki correlation).

