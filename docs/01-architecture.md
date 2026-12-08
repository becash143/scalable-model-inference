# Architecture, resiliency and reliability

## Components

```mermaid
flowchart TB
    client[Client] --> nlb[NLB]
    subgraph eks[EKS cluster across 3 availability zones]
      subgraph edge[Edge]
        eg[Envoy Gateway] --> kr[Kourier]
      end
      subgraph cp[Knative control and data plane]
        act[Activator x3]
        asc[Autoscaler]
        ctl[Controller and webhooks]
      end
      subgraph ns[models namespace]
        subgraph p1[Pod]
          qp1[queue-proxy] --> m1[model v1]
        end
        subgraph p2[Pod]
          qp2[queue-proxy] --> m2[model v2]
        end
      end
      kr --> act --> qp1 & qp2
      act -. concurrency stats .-> asc
      asc -. scrapes .-> qp1 & qp2
      asc -. sets replicas .-> ns
      ctl -. reconciles .-> ns
      karp[Karpenter] -. provisions nodes .-> ns
    end
    nlb --> eg
    ecr[(ECR: signed images)] -. pull by digest .-> ns
```

## How models and versions map to resources

| Concept | Kubernetes / Knative resource |
|---|---|
| A model | One Knative `Route` |
| A model version | One Knative `Configuration`, which produces a `Revision` with its own Deployment and autoscaler |
| Traffic split | Weights on the `Route` |

I use `Configuration` + `Route` rather than a single Knative `Service`. A `Service` describes only the newest version, so older live revisions exist only as cluster history. With one `Configuration` per version, **every live version is declared in Git** and a rebuilt cluster comes back identical.

URLs exposed by the gateway:

| URL | Behaviour |
|---|---|
| `POST /v1/models/{model}/predict` | Weighted across live versions |
| `POST /v1/models/{model}/versions/{version}/predict` | Pinned to one version |

## Request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Envoy Gateway
    participant A as Activator
    participant Q as queue-proxy
    participant M as Model
    C->>G: POST /v1/models/fraud-detector/predict
    G->>G: authenticate, apply limits
    G->>A: forward (via Kourier)
    alt a pod is free
        A->>Q: send immediately
    else all pods busy or scaled to zero
        A->>A: hold request, report demand to autoscaler
        A->>Q: send when a pod is free
    end
    Q->>M: POST /predict (one at a time)
    M-->>C: response
```

`target-burst-capacity: "-1"` keeps the activator permanently in the path. This costs one extra network hop, which is small next to inference time, and means requests go to free pods instead of piling up behind busy ones.

## Autoscaling: two layers

**Pods (Knative Pod Autoscaler), per version:**

- Signal: concurrent requests, with a hard limit of 1 per pod.
- Target utilisation 70%, so new pods start before the existing ones are saturated.
- `min-scale` / `max-scale` per version. Production versions keep at least 2 pods; idle or internal versions may scale to zero.

Worked example: 50 requests/sec × 0.2 s ÷ 0.7 = 14.3, so **15 pods**.

**Nodes (Karpenter):** separate CPU and GPU node pools. Pending pods trigger a right-sized node; under-used nodes are consolidated.

### Cold starts

ML images are large, so a new pod on a new node can take minutes. Mitigations, cheapest first:

1. Slim, multi-stage images with shared base layers.
2. `min-scale` high enough to absorb a normal burst.
3. Lazy image loading (SOCI) or pre-cached images on the node disk.
4. Low-priority placeholder pods that hold spare node capacity and are evicted when a model needs it. This matters most for GPUs.

## Resiliency and reliability

### Proposed service level objectives

| SLI | SLO (30 days) |
|---|---|
| Availability (non-5xx) | 99.9% (about 43 minutes of budget) |
| Platform overhead, p99, excluding model time and queueing | under 50 ms |
| Latency, p95 | Set per model with the ML team |

These are starting points to be revised against measured behaviour.

### Failure modes

| Failure | Protection |
|---|---|
| Model process crashes or hangs | Liveness and readiness probes; queue-proxy stops sending to unready pods |
| Node lost | Replicas spread across nodes; Karpenter replaces capacity |
| Availability zone lost | Preferred spread over 3 zones; multi-AZ NLB; one NAT gateway per zone |
| Traffic spike | Activator buffers; autoscaler enters panic mode and adds pods quickly |
| Sustained overload | Per-model gateway limits reject early with `503`/`429` instead of letting queues grow |
| One model misbehaves | Its own pods, limits, `max-scale` contain the blast radius |
| Bad new version | Canary receives little traffic; rollback is one Git revert |
| Planned node maintenance | PodDisruptionBudgets and Karpenter disruption budgets |
| Platform component failure | Activator, autoscaler, controller, webhook and gateway run with several replicas |
| Registry or region problem | ECR cross-region replication; the region can be rebuilt from Terraform and Git |

### Timeouts and retries

- Each model sets a request timeout. The gateway timeout is slightly longer.
- The gateway retries **connection failures only**. Retrying slow or failed inferences multiplies load exactly when the system is struggling.

### Disaster recovery

The service is stateless, so recovery means rebuilding: Terraform state is versioned in S3, desired state is in Git, images are replicated. If the business needs an RTO of minutes rather than an hour or more, run a warm standby region with DNS failover. That roughly adds the cost of the minimum footprint again, so I would not do it by default.

## Security

- Images are scanned, signed (cosign) and referenced by digest; an admission policy rejects unsigned images.
- Model pods accept traffic only from the serving plane (NetworkPolicy) and have no internet egress.
- Non-root, no privilege escalation, dropped capabilities.
- TLS and authentication at the gateway; IAM roles for service accounts instead of static keys.

## Asynchronous path (optional)

For batch or long-running inference, holding an HTTP connection open is fragile. Use a queue:

```mermaid
flowchart LR
    C[Client] -->|submit job| API[Job API in Go] --> Q[(SQS queue per model)]
    Q --> W[Worker with model sidecar] --> S[(S3 results)]
    K[KEDA] -. scales on queue depth .-> W
    Q -. after N failures .-> D[(Dead-letter queue)]
    C -->|poll status| API
```

The same model image is reused: the worker sidecar calls its HTTP endpoint one message at a time.
