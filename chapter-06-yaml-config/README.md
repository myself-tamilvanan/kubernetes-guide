# Chapter 06 — Kubernetes YAML Configuration Files
**TechWorld with Nana timestamp:** 1:02:03 – 1:16:16

## Learning Objectives
- Understand the 3 parts of every K8s manifest
- Write correct YAML for Pods, Deployments, Services
- Use labels and selectors to connect resources
- Generate YAML from imperative commands

---

## 6.1 — The 3 Parts of Every K8s Manifest

Every Kubernetes YAML file has the same top-level structure:

```yaml
# PART 1: API Version + Kind
apiVersion: apps/v1     # Which K8s API group
kind: Deployment        # What type of resource

# PART 2: Metadata
metadata:
  name: nginx-deployment      # Unique name in namespace
  namespace: default          # Optional (defaults to "default")
  labels:
    app: nginx                # Labels for selection
    version: "1.0"

# PART 3: Spec (desired state)
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

BONUS: **Status** — K8s automatically fills this in (never write it yourself):
```yaml
status:
  availableReplicas: 3
  readyReplicas: 3
  replicas: 3
```

---

## 6.2 — apiVersion Reference

| Kind | apiVersion |
|------|-----------|
| Pod | v1 |
| Service | v1 |
| ConfigMap | v1 |
| Secret | v1 |
| Namespace | v1 |
| Deployment | apps/v1 |
| StatefulSet | apps/v1 |
| DaemonSet | apps/v1 |
| ReplicaSet | apps/v1 |
| Job | batch/v1 |
| CronJob | batch/v1 |
| Ingress | networking.k8s.io/v1 |
| HPA | autoscaling/v2 |

---

## 6.3 — Labels and Selectors

Labels are the glue that connects K8s resources.

```yaml
# Service SELECTS Pods by label
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: nginx          # <-- Selects pods with label app=nginx
  ports:
  - port: 80
    targetPort: 80

# Deployment template SETS labels on Pods
apiVersion: apps/v1
kind: Deployment
spec:
  selector:
    matchLabels:
      app: nginx        # <-- Must match template labels
  template:
    metadata:
      labels:
        app: nginx      # <-- This label is on each Pod
```

---

## 6.4 — Generating YAML with --dry-run

```bash
# Generate a Pod YAML without applying it
kubectl run nginx --image=nginx --dry-run=client -o yaml

# Generate a Deployment YAML
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml

# Generate a Service YAML
kubectl expose deployment nginx --port=80 --dry-run=client -o yaml

# Save to file and edit
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deployment.yaml
```

---

## Exercise 6.1 — Apply Full Stack YAML
```bash
cd chapter-06-yaml-config/manifests

# Apply everything
kubectl apply -f .

# Verify
kubectl get all

# Clean up
kubectl delete -f .
```
