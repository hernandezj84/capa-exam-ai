# Argo Workflows — Study Notes

**Exam weight: 36% (~14 questions)**

Official docs: https://argoproj.github.io/argo-workflows/

---

## Overview

Argo Workflows is a Kubernetes-native container workflow engine for orchestrating parallel jobs on Kubernetes. Used heavily in CI/CD pipelines, data processing, and ML automation.

---

## Core Architecture

| Component           | Role                                                            |
|---------------------|-----------------------------------------------------------------|
| Workflow Controller | Manages lifecycle and execution of workflows                    |
| Workflow Executor   | Runs inside each pod; handles artifacts and state management    |
| Argo Server         | API + UI layer for workflow submission and monitoring           |

---

## Workflow Patterns

### DAG (Directed Acyclic Graph)
- Enables **parallel execution** with explicit task dependencies
- Tasks declare their `dependencies` field to define ordering
- Best for complex multi-branch workflows

### Steps
- Supports **sequential execution** and nested workflows
- Defined as a list of steps; each step is a list of parallel tasks
- Simpler for linear pipelines

---

## Template Types (Reusable Components)

| Type        | Description                                       |
|-------------|---------------------------------------------------|
| `container` | Runs a container image with a command             |
| `script`    | Inline script execution (Python, Bash, etc.)      |
| `resource`  | Creates/deletes Kubernetes resources              |
| `dag`       | Defines a DAG of tasks                            |
| `steps`     | Defines a sequential list of steps                |
| `suspend`   | Pauses workflow until manually resumed            |

---

## Data Handling: Artifacts

- **Input artifacts** — retrieve data from storage (S3, GCS, Git, HTTP)
- **Output artifacts** — persist results to configured storage locations
- Configured under `inputs.artifacts` and `outputs.artifacts` in templates

---

## Parameters

- Passed at workflow submission or between steps
- Referenced via `{{inputs.parameters.<name>}}`
- Global parameters via `{{workflow.parameters.<name>}}`

---

## Retry Strategies

```yaml
retryStrategy:
  limit: 3
  retryPolicy: "Always"   # Always | OnFailure | OnError | OnTransientError
```

---

## Timeouts

```yaml
activeDeadlineSeconds: 300   # per-template timeout
```

Global timeout set at workflow level with `spec.activeDeadlineSeconds`.

---

## Key Exam Topics

- Difference between DAG and Steps patterns
- How artifacts flow between tasks
- Template types and when to use each
- Retry policies and timeout configuration
- Workflow RBAC and ServiceAccount usage

---

## Labs

See [../labs/](../labs/) for hands-on YAML exercises.
