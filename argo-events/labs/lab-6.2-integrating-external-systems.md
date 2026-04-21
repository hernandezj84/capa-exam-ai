# Lab 6.2 — Integrating Argo Events with External Systems (Apache Pulsar)

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Use Apache Pulsar as an external event source to trigger Argo Workflows via Argo Events.

**Prerequisites:** Lab 6.1 complete (Argo Events + Argo Workflows installed, EventBus and RBAC in place).

---

## Architecture

```
Pulsar pod (message producer)
        │
        ▼ port 6650
EventSource (pulsar) → EventBus → Sensor (pulsar) → Workflow triggered
```

---

## 1. Deploy Apache Pulsar

```bash
kubectl -n argo-events apply -f \
  https://raw.githubusercontent.com/lftraining/LFS256-code/main/argoevents/pulsar.yaml

# Check the pod name
kubectl get pods -n argo-events
```

Port-forward Pulsar to enable Argo Events to connect to it:

```bash
# Replace <POD-NAME> with the actual Pulsar pod name from the command above
kubectl -n argo-events port-forward <POD-NAME> 6650:6650
```

---

## 2. Create the Pulsar EventSource

```bash
kubectl -n argo-events apply -f \
  https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/event-sources/pulsar.yaml
```

---

## 3. Create the Pulsar Sensor

```bash
cat <<EOF | kubectl -n argo-events apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Sensor
metadata:
  name: pulsar
spec:
  template:
    serviceAccountName: operate-workflow-sa
  dependencies:
  - name: test-dep
    eventSourceName: pulsar
    eventName: example
  triggers:
  - template:
      name: workflow-trigger
      k8s:
        operation: create
        source:
          resource:
            apiVersion: argoproj.io/v1alpha1
            kind: Workflow
            metadata:
              generateName: pulsar-wf-
            spec:
              entrypoint: cowsay
              arguments:
                parameters:
                - name: message
                  value: hello world
              templates:
              - name: cowsay
                inputs:
                  parameters:
                  - name: message
                container:
                  image: rancher/cowsay:latest
                  command: [cowsay]
                  args: ["{{inputs.parameters.message}}"]
        parameters:
        - src:
            dependencyName: test-dep
            dataKey: body
          dest: spec.arguments.parameters.0.value
EOF
```

---

## 4. Send a Test Message via Pulsar

Exec into the Pulsar pod:

```bash
kubectl -n argo-events get pods
kubectl -n argo-events exec -it <NAME-OF-PULSAR-POD> -- /bin/bash
```

Inside the pod, send a message:

```bash
cd bin
./pulsar-client produce test --messages "Test"
```

---

## 5. Inspect the Triggered Workflow

In the **Argo Workflows UI** (https://localhost:2746), you'll see a new `pulsar-wf-*` workflow.

Find the workflow pod:

```bash
kubectl get pods -n argo-events | grep pulsar
# pulsar-wf-9lxlv   0/2   Completed   0   3m10s
```

Check the logs:

```bash
kubectl logs -n argo-events pulsar-wf-9lxlv
```

Expected output (cowsay with Base64-encoded message):
```
__________
< VGVzdA== >
----------
```

Decode the Base64 message:

```bash
echo "VGVzdA==" | base64 -d
# Test
```

> Apache Pulsar encodes messages in Base64 by default for serialization.

---

## Summary of All Commands

```bash
# Deploy Pulsar
kubectl -n argo-events apply -f https://raw.githubusercontent.com/lftraining/LFS256-code/main/argoevents/pulsar.yaml
kubectl get pods -n argo-events
kubectl -n argo-events port-forward <PULSAR-POD-NAME> 6650:6650

# Create Pulsar EventSource
kubectl -n argo-events apply -f https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/event-sources/pulsar.yaml

# Create Pulsar Sensor (see manifest above)

# Exec into Pulsar and send a message
kubectl -n argo-events exec -it <PULSAR-POD-NAME> -- /bin/bash
cd bin && ./pulsar-client produce test --messages "Test"

# Check triggered workflow
kubectl get pods -n argo-events | grep pulsar
kubectl logs -n argo-events <PULSAR-WF-POD-NAME>

# Decode Base64 output
echo "<base64-string>" | base64 -d
```

---

## Key Exam Points

| Concept | Detail |
|---------|--------|
| Pulsar port | `6650` — must be port-forwarded for Argo Events to connect |
| EventSource name | `pulsar` — referenced in Sensor `dependencies.eventSourceName` |
| Base64 encoding | Pulsar encodes messages in Base64 — decode with `base64 -d` |
| Reused components | Same EventBus and RBAC from Lab 6.1 — no reinstall needed |
| `dataKey: body` | Extracts message payload and injects it into the Workflow parameter |
