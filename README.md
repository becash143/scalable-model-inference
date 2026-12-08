# Scalable Model Inference Service

A design for hosting many ML models, and many versions of each, delivered by an ML team as Docker images. Each version scales independently with demand.

**Author:** Bikash Bhandari · [github.com/becash143](https://github.com/becash143)

## The problem that shapes the design

Each model container serves **one inference at a time**. This has three consequences:

1. **CPU or memory is a poor scaling signal.** A pod waiting on a GPU can be fully busy at low CPU. Scale on in-flight requests instead.
2. **Round-robin load balancing is not enough.** A request must go to a *free* pod, or wait in a queue.
3. **Capacity is predictable.** `pods ≈ requests/sec × seconds per inference ÷ target utilisation`.

[Knative Serving](https://knative.dev/docs/serving/) addresses the first two natively (`containerConcurrency: 1`, a buffering activator, concurrency-based autoscaling), so it is the core of this design.

## Architecture at a glance

```mermaid
flowchart LR
    C[Clients] --> LB[AWS NLB<br/>multi-AZ] --> GW[Envoy Gateway<br/>TLS, auth, limits] --> K[Kourier] --> A[Knative Activator<br/>queues and picks a free pod]
    A --> V
    subgraph V[Model versions, each scaled on its own]
      F1[fraud-detector v1<br/>N pods]
      F2[fraud-detector v2<br/>M pods]
      S1[sentiment v1<br/>0 to K pods]
    end
    AS[Knative Autoscaler] -. sets pod count .-> V
    KP[Karpenter] -. adds and removes nodes .-> V
```

## Key choices

| Area | Choice | Main reason |
|---|---|---|
| Orchestration | Kubernetes on Amazon EKS | Runs any container; portable to RKE2 on-premises |
| Serving | Knative Serving | Per-request concurrency limit, queueing, per-version autoscaling |
| Edge | Envoy Gateway (Gateway API) | Auth, rate limits, stable URLs |
| Node scaling | Karpenter | Right-sized CPU and GPU nodes on demand |
| Cloud infrastructure | Terraform | Reviewable, repeatable |
| In-cluster delivery | Argo CD + Helm | Git is the source of truth; rollback is `git revert` |
| Observability | Prometheus, Grafana, ELK, OpenTelemetry | Open standards, no lock-in |
| Release safety | Weighted canary with metric checks | Promotion decided by metrics, recorded in Git |

## Documents

1. [Architecture, resiliency and reliability](docs/01-architecture.md)
2. [Infrastructure toolkit](docs/02-infrastructure.md)
3. [Monitoring and observability](docs/03-observability.md)
4. [Operations: releases and upgrades](docs/04-operations.md)
5. [Decisions, alternatives and trade-offs](docs/05-decisions.md)

## Assumptions

- Every image listens on one HTTP port and exposes predict, readiness and liveness paths.
- "One by one" means one in-flight request per container.
- Inference is synchronous and mostly takes under a few seconds. Long or batch jobs use the [asynchronous path](docs/01-architecture.md#asynchronous-path-optional).
- One cloud region, three availability zones.
- Models are stateless and the weights are inside the image.

## Scope and status

This is a design proposal. It has **not been deployed or load tested**. Figures such as service level objectives and capacity examples are starting points to validate.
