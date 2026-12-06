# Architecture decisions

## Why three Collector roles?

The node agent requires host mounts and runs once per node, while the gateway needs horizontal scaling and backend credentials. Prometheus scraping is stateful: multiple identical scraper replicas duplicate samples. Keeping these responsibilities separate gives each workload the right scaling model.

## Signal ownership

- Logs: applications write to stdout/stderr; the node agent tails Kubernetes-managed pod logs.
- Infrastructure metrics: the node agent reads kubelet metrics using a dedicated service account.
- Application metrics: the scraper discovers only annotated Prometheus endpoints.
- Traces: the Operator mutates opted-in pod templates with language-specific auto-instrumentation.

## Reliability and security

Use memory limits, queues, retry policies, TLS, NetworkPolicies, least-privilege RBAC, and a secret store. Never place backend API keys in application manifests or images. Apply auto-instrumentation per workload after a compatibility test; do not enable it globally without an inventory of languages and base images.
