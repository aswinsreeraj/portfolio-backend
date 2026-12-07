# Technical Skills: Cloud, Infrastructure & Observability

## Infrastructure, Multi-Cloud & Containers
- **Docker & GHCR Builds**: Multi-stage non-root builds: ARDA Go `golang:1.27.4-alpine` -> `alpine:3.21` (`UID 65532`, `63–80 MB`), ARDA Python `python:3.15.2-slim` (`uv`, `--torch-backend=cpu`, offline pre-cached `BAAI/bge-small-en-v1.5` with `HF_HUB_OFFLINE=1`), and Tenome Micro `CGO_ENABLED=0` static Alpine images, pushed with immutable tags (`0.2.0`) to GHCR.
- **Kubernetes & Packaging**: Verified ARDA end-to-end on **k3d (`v5.9.0`)** (`12` pods Running, `5` lifecycle Jobs) and deployed live across **AWS, Google Cloud, and Oracle Cloud** using **K3s (`v1.37.2+k3s1`)** nodes connected over **WireGuard (`wg0`)** + Flannel VXLAN, with **Traefik** Ingress + **cert-manager** (`v1.21.3`) Let's Encrypt TLS (`arda-api.aswinsreeraj.online`, `temporal.aswinsreeraj.online`), **NetworkPolicies**, **Helm (`v4.3.0`)** pre-upgrade lifecycle Jobs, and **Argo CD** (`10.20.4`, `Force,Replace` sync); also authored Tenome Micro Kubernetes manifests, PVCs, HPAs, and NGINX Gateway Fabric routes.
- **IaC, Managed DBs & Multi-Cloud**: Provisioned multi-cloud VMs and private **AWS RDS PostgreSQL 16.11 (`db.t4g.micro`)** with **Terraform** and configured **WireGuard + K3s + cert-manager + Argo CD** with **Ansible** across **AWS** (`EC2`, `S3`, `RDS`), **Google Cloud**, and **Oracle Cloud**, alongside **Neon PostgreSQL** (`-pooler` runtime vs direct migration Jobs) and **Vercel** (`arda.aswinsreeraj.online` with `/temporal-api` proxy).

## CI/CD, Testing & Automation
- **CI/CD Pipelines**: **GitHub Actions** (`ci.yml` YAML/Helm lint/template checks, `build-push.yml` GHCR builds), **Argo CD** GitOps continuous delivery, and **Jenkins** pipeline practice.
- **Automated Testing**: Go standard `testing` + **Testify** (ARDA isolation, Temporal crash recovery, idempotency) + EVNTX `-race` suites, **Pytest** (`325` tests @ `79%` coverage + `24` Phase 0/1 probe/OTel specs), and **Vitest** (`47` React/TS specs).
- **Tooling**: Protobuf/gRPC code generation scripts, `Alembic` & `golang-migrate` (`v4.20.1`) schema runners.

## Observability & Reliability
- **Health & Readiness Probes**: `/healthz` and `/readyz` (`db.Ping()` + loaded BGE model `SELECT 1`) across all ARDA microservices plus `grpc_health_v1`.
- **Structured Logging**: Structured JSON logging (`zerolog`, `zap`, Go `log/slog`, Python JSON logs) with `trace_id`, `span_id`, `request_id`, and `tenant_id` correlation via **Grafana Alloy (`v1.22.0`)** -> **Loki (`3.7.10`)**.
- **Metrics & Traces**: **Prometheus (`v3.13.5`)** scrapes (including Neon DB pool metrics `arda_db_pool_*`), 3 provisioned **Grafana (`13.3.2`)** dashboards, and W3C `TraceContext` (`traceparent`) across React browsers, Go (`otelhttp`/`otelgrpc`/Temporal interceptor), Python (`OTLPSpanExporter`), and Kafka/Redpanda into **Grafana Tempo (`3.1.0`)**. Toggleable via `observability.enabled` in Helm to stay within 1 GB Free-Tier cloud VMs when required.

