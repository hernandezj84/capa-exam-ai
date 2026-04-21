# Argo Rollouts — Study Notes

**Exam weight: 18% (~7 questions)**

Official docs: https://argoproj.github.io/argo-rollouts/

---

## Overview

Argo Rollouts is a Kubernetes controller that extends the standard Deployment object with advanced progressive delivery capabilities, including canary and blue-green deployment strategies.

---

## Core Custom Resources

| Resource           | Purpose                                                               |
|--------------------|-----------------------------------------------------------------------|
| `Rollout`          | Replaces `Deployment`; defines the deployment strategy               |
| `AnalysisTemplate` | Defines how to query metrics for automated promotion/rollback         |
| `AnalysisRun`      | A single execution of an AnalysisTemplate                            |
| `Experiment`       | Runs multiple ReplicaSets simultaneously for comparison               |

---

## Canary Deployments

Gradual traffic migration with validation checkpoints.

```yaml
strategy:
  canary:
    steps:
    - setWeight: 20
    - pause: {duration: 10m}
    - setWeight: 40
    - pause: {duration: 10m}
    - setWeight: 100
```

- Traffic is shifted incrementally to the new version
- Analysis can be run at each step to gate promotion
- Rollback is automatic if analysis fails

---

## Blue-Green Deployments

Maintains two parallel environments — instantaneous traffic switch.

```yaml
strategy:
  blueGreen:
    activeService: my-app-active
    previewService: my-app-preview
    autoPromotionEnabled: false   # require manual promotion
    prePromotionAnalysis:
      templates:
      - templateName: success-rate
```

- **Active** — current production traffic
- **Preview** — new version, receives no production traffic until promoted
- Optional pre-promotion analysis before switching

---

## Analysis & Metrics

AnalysisTemplates query monitoring systems to automate promotion/rollback decisions.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
  - name: success-rate
    interval: 5m
    successCondition: result[0] >= 0.95
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus:9090
        query: |
          sum(rate(http_requests_total{status=~"2.."}[5m]))
          / sum(rate(http_requests_total[5m]))
```

Supported providers: Prometheus, Datadog, New Relic, CloudWatch, Kayenta, Web (HTTP).

---

## kubectl Argo Rollouts Plugin

```bash
kubectl argo rollouts get rollout <name>     # view rollout status
kubectl argo rollouts promote <name>         # manually promote
kubectl argo rollouts abort <name>           # abort and rollback
kubectl argo rollouts set image <name> ...   # update image
```

---

## Key Exam Topics

- Difference between canary and blue-green strategies
- How AnalysisTemplate drives automated promotion/rollback
- Traffic weight steps in canary deployments
- Pre/post-promotion analysis in blue-green
- kubectl plugin commands

---

## Labs

See [../labs/](../labs/) for hands-on YAML exercises.
