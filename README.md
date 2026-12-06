# Kubernetes OpenTelemetry Observability

A production-oriented GitOps scaffold for collecting Kubernetes logs, metrics, and traces without changing application Dockerfiles.

## Architecture

```text
Applications -- OTLP --> Gateway Collector --> Tempo / Loki / Mimir / OTLP backend
Pod stdout/stderr ------> Node Agent --------^
Kubelet + host metrics -> Node Agent --------^
Prometheus /metrics ----> Metrics Scraper ---^
```

The design intentionally separates node collection, Prometheus scraping, and central processing. This prevents duplicate scrapes, lets the gateway scale independently, and keeps backend credentials outside applications.

## Included components

| Component | Mode | Responsibility |
| --- | --- | --- |
| `otel-node-agent` | DaemonSet | Pod stdout/stderr logs and kubelet metrics from every node |
| `otel-gateway` | Deployment | OTLP ingest, Kubernetes enrichment, batching, retry, and export |
| `otel-metrics-scraper` | Deployment | Prometheus annotated pod metrics |
| `Instrumentation` | Namespace-scoped CR | Runtime auto-instrumentation for supported workloads |
| Argo CD apps | GitOps | Installs the Operator and applies this repository |

## Prerequisites

- Kubernetes 1.27+ with an Argo CD installation (optional, for GitOps)
- A writable StorageClass if you enable persistent queues
- An OTLP-compatible backend, or an OpenTelemetry gateway that forwards to Tempo, Loki, and Mimir
- Network policy/RBAC approval for kubelet API and `/var/log/pods` access

## Deploy order

1. Install the OpenTelemetry Operator with `argocd/opentelemetry-operator.yaml`, or install it with Helm.
2. Create the `observability` namespace and backend token secret.
3. Apply `collectors/gateway.yaml`.
4. Apply `collectors/node-agent.yaml` and `collectors/rbac.yaml`.
5. Apply `collectors/metrics-scraper.yaml`.
6. Apply the appropriate `instrumentation/` resource in each application namespace.
7. Add a language annotation to each workload and roll it out.

```powershell
kubectl apply -f bootstrap/namespaces.yaml
kubectl apply -f collectors/rbac.yaml
kubectl apply -f collectors/gateway.yaml
kubectl apply -f collectors/node-agent.yaml
kubectl apply -f collectors/metrics-scraper.yaml
```

## Backend configuration

`collectors/gateway.yaml` uses `OTLP_BACKEND_ENDPOINT` and `OTLP_BACKEND_TOKEN` from the `otel-backend` secret. Set both before deploying. The endpoint must include the correct OTLP base URL for your backend.

```powershell
kubectl -n observability create secret generic otel-backend `
  --from-literal=OTLP_BACKEND_ENDPOINT=https://YOUR-BACKEND `
  --from-literal=OTLP_BACKEND_TOKEN=REPLACE_ME
```

For a self-hosted Grafana stack, replace the single `otlphttp/backend` exporter with explicit Tempo, Loki and Mimir exporters/endpoints appropriate for the deployed versions.

## Instrumenting workloads without Dockerfile changes

Apply an `Instrumentation` object first. Then annotate the pod template, not the Deployment's top-level metadata.

```yaml
spec:
  template:
    metadata:
      annotations:
        instrumentation.opentelemetry.io/inject-java: "auto-http"
        resource.opentelemetry.io/service.name: "payment-api"
```

Use `inject-python`, `inject-dotnet`, `inject-nodejs`, or `inject-go` for other supported runtimes. Node.js uses the gRPC configuration; Java, Python, .NET, and Go use the HTTP configuration included here.

## Metrics discovery

Workloads that expose Prometheus metrics need this pod annotation:

```yaml
prometheus.io/scrape: "true"
prometheus.io/path: "/metrics"
prometheus.io/port: "8080"
```

The scraper only discovers annotated pods. It cannot invent application/business metrics when an application exposes no metric endpoint.

## Validation

```powershell
kubectl get opentelemetrycollectors -n observability
kubectl get pods -n observability
kubectl get events -n YOUR_APP_NAMESPACE --sort-by=.lastTimestamp
kubectl logs -n observability deploy/otel-gateway-collector
```

Start with trace sampling at 100% only during a short pilot. Set it to 5–20% before broad production rollout.

