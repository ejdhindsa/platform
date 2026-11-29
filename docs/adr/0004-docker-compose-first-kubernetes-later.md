# 0004. Run Workloads with Docker Compose instead of Kubernetes

- Status: accepted
- Date: 2026-11-28

---

## Context

We are running application workloads and a planned observability stack on a single 8 GB Linux VPS managed by a solo operator. Before adopting services into Ansible and adding telemetry components (metrics, logs, traces, dashboards, and alerting), we need to decide on the container runtime and orchestration layer.

The platform needs to stay easy to operate, fit comfortably within an 8 GB memory budget alongside existing workloads, and still leave a clear path forward if the system outgrows a single server.

---

## Options Considered

1. **Docker Compose**:
   - _Pros:_ Minimal memory and CPU overhead on top of Docker Engine, declarative service definitions per stack, simple mental model for a solo operator, and integrates cleanly with Ansible (`community.docker.docker_compose_v2`).
   - _Cons:_ Limited to a single host, no built-in cross-node scheduling or autoscaling, and container updates cause brief recreation pauses unless extra tooling is added.
2. **Kubernetes / `k3s`**:
   - _Pros:_ Industry-standard declarative orchestration, rolling deployments with automated rollbacks, self-healing across nodes, and rich ecosystem support for observability operators.
   - _Cons:_ Even a lightweight single-node `k3s` control plane (API server, datastore, CNI, ingress) consumes roughly 1–1.5 GB of RAM before running any workloads, and adds significant operational complexity for a single VPS.
3. **Bare-metal `systemd` services (no containers)**:
   - _Pros:_ Lowest possible memory footprint and zero container runtime overhead.
   - _Cons:_ Hard to isolate language runtimes and dependencies across multiple services, slower to reproduce locally, and messier to upgrade or roll back.

---

## Decision

We will run all managed services and the upcoming observability stack with Docker Compose on Docker Engine first, with explicit memory limits per container and log rotation configured at the daemon level. Kubernetes (`k3s` or a managed cluster) is intentionally deferred until concrete scaling or operational needs justify its overhead.

---

## Consequences

- **What gets easier:** Nearly all of the VPS's 8 GB RAM remains available for actual workloads and observability storage, debugging stays straightforward (`docker compose logs` / `docker ps`), and every stack can be reproduced quickly on a throwaway VM.
- **What gets harder:** We accept single-node availability limits, manual capacity planning across containers, and basic recreate-on-deploy behavior instead of zero-downtime orchestrated rollouts.
- **When to revisit:** Migrate to Kubernetes (`k3s` or managed K8s) if any of the following triggers occur:
  - Expanding beyond a single VPS for multi-node high availability or workload isolation.
  - Needing zero-downtime automated rolling deployments, canary releases, or automatic rollbacks across a growing number of services.
  - Running multiple operators or teams who need RBAC, namespaces, and standardized cluster APIs.
