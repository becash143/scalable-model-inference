# Decisions, alternatives and trade-offs

## Serving layer

| Option | For | Against | Verdict |
|---|---|---|---|
| **Knative Serving** | Concurrency limit, queueing, per-revision scaling, scale to zero | Another control plane to operate; extra hop | **Chosen** |
| Deployment + HPA | Simplest | CPU is the wrong signal; no request queue; no native scale to zero | No |
| Deployment + KEDA | Flexible triggers, good for queues | For synchronous HTTP, queueing and free-pod routing need extra parts | Used for the async path only |
| KServe | Model-aware API, standard runtimes, can run on Knative | Its strengths (model formats, runtimes) add little when we already receive finished images | Revisit if the ML team wants to ship model files instead of images |
| AWS SageMaker endpoints | Managed | Vendor lock-in and a less flexible container contract and routing | Reasonable if the team cannot operate Kubernetes |
| AWS Lambda | No servers | No GPU; package size and duration limits | No |

## Other choices

- **EKS rather than self-managed:** the control plane is not where a small team should spend effort. The same manifests run on RKE2 on-premises, replacing Karpenter and the AWS load balancer.
- **Kourier plus Envoy Gateway:** Kourier is Knative's lightweight networking layer; Envoy Gateway adds authentication and limits. The cost is two proxy hops. Istio could replace both, and is worth it if mutual TLS everywhere is required.
- **Not ingress-nginx:** it was [retired in March 2026](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/).
- **Git-driven canary rather than an automated rollout controller:** a controller that edits traffic weights in the cluster would fight Argo CD. Pull requests keep one source of truth. The cost is slower promotion.
- **Weights inside the image:** simple and reproducible. If images become very large, move weights to S3 and fetch them at start-up, versioned together with the image.

## Namespaces

Namespaces follow ownership, not versions. All versions of a model stay together because a Knative `Route` can only split traffic within its own namespace, and versions normally share permissions and network policies. One namespace is enough for a single team; with several teams, give each its own namespace and quota.

## Known limits

- Large GPU models start slowly, so scale to zero is rarely suitable for them.
- The activator is a shared component. Size and monitor it as part of the critical path.
- Token-streaming LLM workloads batch many requests per GPU and need different routing and scaling signals. This design does not target them.

## What I would do next with more time

1. Run it end to end on a test cluster and load test with a dummy model of known latency.
2. Add the Backstage self-service template.
3. Add drift monitoring with the ML team.
4. Agree real SLOs from measured data.

## Relevant background

The choices lean on tools I have worked with: Kubernetes (EKS, RKE2), Karpenter, KEDA and queue-depth autoscaling, Terraform, Helm, Argo CD, Prometheus, Grafana, ELK, Go, and CI/CD for model deployment on AI/ML production systems.
