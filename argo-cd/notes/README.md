# Argo CD — Study Notes

**Exam weight: 34% (~14 questions)**

Official docs: https://argo-cd.readthedocs.io/

---

## Overview

Argo CD is a declarative, GitOps continuous delivery tool for Kubernetes. It automates deployment by treating Git as the single source of truth for application state.

---

## Core Architecture

| Component             | Role                                                                        |
|-----------------------|-----------------------------------------------------------------------------|
| API Server            | RESTful interface; manages authentication and RBAC                          |
| Repository Server     | Handles Git caching and manifest generation                                 |
| Application Controller| Monitors cluster state and performs reconciliation against Git desired state |

---

## GitOps Principles

- Git is the **source of truth** — all desired state lives in Git
- Changes are **pull-based** — Argo CD pulls from Git, not pushed from CI
- Drift detection — Argo CD continuously compares live vs desired state

---

## Synchronization Strategies

| Strategy  | Description                                                                 |
|-----------|-----------------------------------------------------------------------------|
| Automated | Continuously reconciles state; detects and auto-corrects drift              |
| Manual    | Controlled deployment with preview before applying changes                  |

Automated sync options:
- `selfHeal: true` — reverts manual changes in cluster
- `prune: true` — removes resources no longer in Git

---

## Application Resource

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/repo
    targetRevision: HEAD
    path: manifests/
  destination:
    server: https://kubernetes.default.svc
    namespace: my-app
  syncPolicy:
    automated:
      selfHeal: true
      prune: true
```

---

## AppProjects (Governance)

- Restrict which source repos an app can use
- Define RBAC roles within the project
- Set **sync windows** to limit when deployments can happen
- Restrict destination clusters and namespaces

---

## Sync Waves & Hooks

- **Sync waves** — order resource deployment sequentially via `argocd.argoproj.io/sync-wave` annotation
- **Hooks** — execute pre/post sync actions (migrations, health checks)
  - `PreSync`, `Sync`, `PostSync`, `SyncFail`

---

## Tooling Integrations

| Tool       | Support                                                              |
|------------|----------------------------------------------------------------------|
| Helm       | Multiple value sources, parameter overrides, external value files    |
| Kustomize  | Image transformers, namespace modifications, component selection     |
| Plain YAML | Directory of manifests                                               |

---

## Authentication & RBAC

- SSO via Dex connectors (GitHub, LDAP, OIDC)
- RBAC policies in `argocd-rbac-cm` ConfigMap
- Repository credentials stored in `argocd-repo-creds` Secret

---

## Health Status

| Status      | Meaning                                      |
|-------------|----------------------------------------------|
| Healthy     | All resources are running as expected        |
| Progressing | Resources are still being updated            |
| Degraded    | Something is wrong                           |
| Suspended   | Resource is intentionally paused             |
| Missing     | Resource not found in cluster                |
| Unknown     | Health cannot be determined                  |

---

## Key Exam Topics

- GitOps principles and how Argo CD implements them
- Difference between automated and manual sync
- AppProject governance (RBAC, sync windows, source restrictions)
- Sync waves and hook lifecycle
- Helm and Kustomize integration
- Multi-cluster management

---

## Labs

See [../labs/](../labs/) for hands-on YAML exercises.
