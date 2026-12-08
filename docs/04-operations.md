# Operations

## Releasing a new model version

```mermaid
flowchart TD
    A[ML team publishes image] --> B[CI: contract test,<br/>scan, SBOM, sign]
    B --> C[PR: add version<br/>at weight 0]
    C --> D[Argo CD deploys]
    D --> E[Test the pinned<br/>version URL]
    E --> F[10%] --> G{Healthy?}
    G -->|pass| H[50%] --> I{Healthy?}
    I -->|pass| J[100%]
    G -->|fail| R[Revert to 0%]
    I -->|fail| R
    J --> K[Keep old version 24 h,<br/>then remove]
```

1. **Contract test.** CI starts the container, waits for readiness and sends sample requests. An image that breaks the contract never reaches the cluster.
2. **Deploy dark.** Add the version with `weight: 0`. It is reachable only on its pinned URL.
3. **Verify.** Smoke and load test that URL. Measure seconds per inference and set `min-scale` and `max-scale` from it.
4. **Canary.** Shift 10%, then 50%, then 100%, each by pull request. Before moving past 10%, and again past 50%, an automated check compares error ratio and p95 latency with the stable version. With too little traffic it reports *inconclusive* rather than passing.
5. **Retire.** Keep the old version warm for a day, then lower its `min-scale` to 0 or delete it.

Example of a traffic split as kept in Git:

```yaml
versions:
  - { name: v1, weight: 90, minScale: 3, maxScale: 30 }
  - { name: v2, weight: 10, minScale: 2, maxScale: 30 }
```

(Image and resource settings omitted.)

**Warm capacity during a shift.** `min-scale` on the new version should cover the traffic it is about to receive, otherwise a large step causes queueing while pods start.

**Rollback.** Revert the pull request. The old revision is still running, so traffic moves back without waiting for pods.

**Versions are immutable.** A new image is a new version entry. Never edit the image of a live version.

**Shadow testing** (copying live traffic to a new version and discarding the answers) is useful for risky models and can be added with a gateway request mirror.

## Updating services and infrastructure

| What | How |
|---|---|
| Terraform | PR runs `fmt`, `validate`, `plan`; apply after approval; staging before production |
| Knative | One minor version at a time (supported by the operator), staging first, check the release notes for the minimum Kubernetes version |
| Gateway, monitoring, Karpenter | Bump the pinned version in Git; Argo CD applies it per environment |
| Kubernetes (EKS) | Check deprecated APIs; upgrade control plane, then add-ons, then let Karpenter replace nodes gradually |
| Node images | Pin the AMI version and change it deliberately; drift replaces nodes within disruption budgets |
| The Helm chart | CI renders every model before merge, so a chart change shows its effect on all of them |

A change to pod templates (for example a sidecar setting during a Knative upgrade) can restart model pods. For very large upgrades, or when an in-place path is risky, build a second cluster from the same code and move traffic with weighted DNS.

## Routine operations

| Task | Frequency |
|---|---|
| Review SLOs, error budget and capacity | Weekly or monthly |
| Patch base images and rescan | Weekly |
| Restore and rebuild exercise | Quarterly |
| Game day: kill pods, nodes and a zone | Quarterly |
| Load test before expected peaks | As needed |

If the error budget is spent, pause feature releases and work on reliability until it recovers.
