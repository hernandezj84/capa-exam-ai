# Lab 6.1 — Setting Up Event Triggers with Argo Events

**Course:** LFS256 — DevOps and Workflow Management with Argo  
**Objective:** Install Argo Events, configure a webhook EventSource and Sensor, and trigger an Argo Workflow via a curl HTTP request.

---

## Architecture

```
curl POST → EventSource (webhook) → EventBus → Sensor → Workflow triggered
```

---

## 1. Install Argo Workflows

```bash
kubectl create namespace argo

kubectl apply -n argo -f \
  https://github.com/argoproj/argo-workflows/releases/download/v3.7.3/install.yaml

# Patch auth mode to bypass login
kubectl patch deployment argo-server --namespace argo \
  --type='json' \
  -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/args", "value": ["server","--auth-mode=server"]}]'

# Port-forward the UI (separate terminal)
kubectl -n argo port-forward deployment/argo-server 2746:2746
```

Open **https://localhost:2746** and select **argo-events** as the namespace.

---

## 2. Install Argo Events and Components

```bash
# Create namespace
kubectl create namespace argo-events

# Install Argo Events
kubectl apply -f \
  https://raw.githubusercontent.com/argoproj/argo-events/stable/manifests/install.yaml

# Install validating webhook
kubectl apply -f \
  https://raw.githubusercontent.com/argoproj/argo-events/stable/manifests/install-validating-webhook.yaml

# Create the native EventBus
kubectl -n argo-events apply -f \
  https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/eventbus/native.yaml

# Create the webhook EventSource
kubectl -n argo-events apply -f \
  https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/event-sources/webhook.yaml

# Apply RBAC for Sensor
kubectl apply -n argo-events -f \
  https://raw.githubusercontent.com/argoproj/argo-events/master/examples/rbac/sensor-rbac.yaml

# Apply RBAC for Workflows
kubectl apply -n argo-events -f \
  https://raw.githubusercontent.com/argoproj/argo-events/master/examples/rbac/workflow-rbac.yaml
```

---

## 3. Create the Sensor

The Sensor listens for webhook events and triggers an Argo Workflow:

```bash
cat <<EOF | kubectl -n argo-events apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Sensor
metadata:
  name: webhook
spec:
  template:
    serviceAccountName: operate-workflow-sa
  dependencies:
  - name: test-dep
    eventSourceName: webhook
    eventName: example
  triggers:
  - template:
      name: webhook-workflow-trigger
      k8s:
        operation: create
        source:
          resource:
            apiVersion: argoproj.io/v1alpha1
            kind: Workflow
            metadata:
              generateName: webhook-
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

## 4. Expose the EventSource via Port-Forward

```bash
kubectl -n argo-events port-forward \
  $(kubectl -n argo-events get pod -l eventsource-name=webhook -o name) \
  12000:12000 &
```

---

## 5. Trigger the Workflow via curl

```bash
curl -d '{"message":"this is my first webhook"}' \
  -H "Content-Type: application/json" \
  -X POST http://localhost:12000/example
```

Refresh the Argo Workflows UI — you should see a new workflow running. After it completes:

- Click the workflow name (e.g., `webhook-rf66b`)
- Select the **webhook** step → **Inputs/Outputs**
- Under **parameters** you'll see the message from the curl request

---

## Summary of All Commands

```bash
# Argo Workflows
kubectl create namespace argo
kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/download/v3.7.3/install.yaml
kubectl patch deployment argo-server --namespace argo --type='json' \
  -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/args", "value": ["server","--auth-mode=server"]}]'
kubectl -n argo port-forward deployment/argo-server 2746:2746

# Argo Events
kubectl create namespace argo-events
kubectl apply -f https://raw.githubusercontent.com/argoproj/argo-events/stable/manifests/install.yaml
kubectl apply -f https://raw.githubusercontent.com/argoproj/argo-events/stable/manifests/install-validating-webhook.yaml
kubectl -n argo-events apply -f https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/eventbus/native.yaml
kubectl -n argo-events apply -f https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/event-sources/webhook.yaml
kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/master/examples/rbac/sensor-rbac.yaml
kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/master/examples/rbac/workflow-rbac.yaml

# Port-forward EventSource
kubectl -n argo-events port-forward \
  $(kubectl -n argo-events get pod -l eventsource-name=webhook -o name) 12000:12000 &

# Trigger workflow
curl -d '{"message":"this is my first webhook"}' \
  -H "Content-Type: application/json" \
  -X POST http://localhost:12000/example
```

---

## Key Exam Points

| Concept | Detail |
|---------|--------|
| EventBus | Must be deployed before EventSource and Sensor — it's the messaging backbone |
| EventSource | Listens for incoming events (webhook on port 12000) |
| Sensor `dependencies` | Declares which EventSource and event name to listen for |
| Sensor `triggers` | Defines what action to take — here: create an Argo Workflow |
| `parameters[].src.dataKey: body` | Extracts the HTTP request body and injects it into the Workflow parameter |
| `operate-workflow-sa` | ServiceAccount created by sensor-rbac.yaml — required for Sensor to submit Workflows |
