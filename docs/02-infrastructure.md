# Infrastructure toolkit

## Layers and ownership

```mermaid
flowchart TB
    T[Terraform<br/>VPC, EKS, IAM, ECR, S3] --> B[Bootstrap<br/>Argo CD]
    B --> P[Argo CD: platform<br/>Knative, gateway, Karpenter, monitoring, policies]
    P --> M[Argo CD: models<br/>one Helm release per model]
```

| Layer | Tool | Changes | Owner |
|---|---|---|---|
| Cloud resources | Terraform | Rarely | Platform team |
| Cluster add-ons | Argo CD with Helm / manifests | Occasionally | Platform team |
| Models and versions | Argo CD with a shared Helm chart | Daily | ML team, reviewed by platform |

The boundary matters: Terraform stops at the cluster and its cloud dependencies. Everything inside Kubernetes is reconciled by Argo CD, which corrects drift continuously.

## Tools and reasons

- **Terraform** for cloud resources: mature AWS modules, a plan that can be reviewed, remote state with locking. OpenTofu is a drop-in alternative.
- **Helm** to template models: the ML team edits about twenty lines of YAML and never writes Knative objects. The chart enforces the standards (digest pinning, weights totalling 100, probes, limits).
- **Argo CD** for GitOps: audit trail, drift detection, rollback by revert, no cluster credentials in CI.
- **GitHub Actions** for CI: validation, image scanning and signing, promotion pull requests.
- **Karpenter** for nodes: picks instance types to fit pending pods, which suits mixed CPU and GPU workloads better than fixed node groups. A small managed node group runs Karpenter and other system components.
- **Amazon ECR** with immutable tags, scan on push and replication.

## Environments

`dev`, `staging` and `production` are separate clusters (ideally separate AWS accounts), built from the same Terraform with different variables. A change is merged and verified in one environment before the next.

## Self-service for the ML team (next step)

A Backstage scaffolder template would ask for model name, image and resource needs, then open the pull request that creates the model's settings file. This gives a golden path where security and observability are included by default.

## Cost controls

- Scale to zero for idle and non-production versions.
- Spot capacity for CPU models above their minimum; on-demand for GPUs.
- Karpenter consolidation, and a `max-scale` ceiling on every version.
- Cost allocation by namespace and model label.
- GPU sharing (MIG or time-slicing) only after measuring that models do not need a whole GPU.
