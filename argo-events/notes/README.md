# Argo Events — Study Notes

**Exam weight: 12% (~5 questions)**

Official docs: https://argoproj.github.io/argo-events/

---

## Overview

Argo Events is a Kubernetes-native event-driven automation framework. It enables decoupled, asynchronous communication between systems by detecting events and triggering actions (like launching Argo Workflows).

---

## Core Architecture

```
[Event Source] --events--> [Event Bus] --events--> [Sensor] --triggers--> [Action]
```

| Component    | Role                                                                        |
|--------------|-----------------------------------------------------------------------------|
| Event Source | Detects/receives events from external systems                               |
| Event Bus    | Messaging backbone; reliable delivery between Event Sources and Sensors     |
| Sensor       | Listens on the Event Bus; evaluates conditions and fires triggers           |

---

## Event Sources (Examples)

| Source Type  | Example Use Case                               |
|--------------|------------------------------------------------|
| Webhook      | GitHub push events, GitLab MR events           |
| Calendar     | Scheduled/cron-based triggers                  |
| AWS SQS      | Messages from an SQS queue                     |
| Kafka        | Messages from a Kafka topic                    |
| NATS         | NATS messaging                                 |
| Resource     | Kubernetes resource creation/update/deletion   |

---

## Event Bus

- Acts as the messaging backbone between sources and sensors
- Backed by **NATS Streaming** (default) or **JetStream**
- Must be deployed before Event Sources and Sensors

```yaml
apiVersion: argoproj.io/v1alpha1
kind: EventBus
metadata:
  name: default
spec:
  nats:
    native:
      replicas: 3
```

---

## Sensor

Sensors define:
1. **Dependencies** — which Event Sources to listen to
2. **Triggers** — what actions to take when events match

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Sensor
metadata:
  name: github-sensor
spec:
  dependencies:
  - name: github-dep
    eventSourceName: github
    eventName: push
  triggers:
  - template:
      name: trigger-workflow
      argoWorkflow:
        operation: submit
        source:
          resource:
            apiVersion: argoproj.io/v1alpha1
            kind: Workflow
            ...
```

---

## Trigger Types

| Trigger           | Description                                      |
|-------------------|--------------------------------------------------|
| Argo Workflow     | Submit or resubmit an Argo Workflow              |
| HTTP              | Send an HTTP request                             |
| Kubernetes        | Create/update/patch a Kubernetes resource        |
| Argo Rollouts     | Trigger a rollout                                |
| Slack / Email     | Send notifications                               |

---

## Key Exam Topics

- Roles of Event Source, Event Bus, and Sensor
- How events flow through the system
- Common event source types (webhook, calendar, Kafka)
- How sensors define dependencies and triggers
- Relationship between Argo Events and Argo Workflows

---

## Labs

See [../labs/](../labs/) for hands-on YAML exercises.
