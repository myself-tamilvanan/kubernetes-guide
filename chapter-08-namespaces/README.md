# Chapter 08 — Kubernetes Namespaces
**TechWorld with Nana timestamp:** 1:46:16 – 2:01:52

## Learning Objectives
- Understand what Namespaces are and why they exist
- Use the 4 default K8s namespaces
- Create and manage custom Namespaces
- Apply resource isolation between teams/environments

---

## 8.1 — What is a Namespace?

A Namespace is a virtual cluster inside a physical K8s cluster.
It provides scope for names — resources in different namespaces can have the same name.

```
Kubernetes Cluster
├── namespace: default         (user workloads by default)
├── namespace: kube-system     (K8s internal components)
├── namespace: kube-public     (publicly accessible data)
├── namespace: kube-node-lease (node heartbeat leases)
├── namespace: development     (your dev team)
├── namespace: staging         (staging environment)
└── namespace: production      (production workloads)
```

---

## 8.2 — The 4 Default Namespaces

| Namespace | Purpose |
|-----------|---------|
| default | Where resources go if no namespace is specified |
| kube-system | K8s internal: DNS, dashboard, proxy, scheduler |
| kube-public | Readable by all, even unauthenticated users |
| kube-node-lease | Node heartbeat lease objects |

```bash
kubectl get namespaces
kubectl get pods -n kube-system      # See K8s internal pods
```

---

## 8.3 — Why Use Namespaces?

### 1. Team Isolation
```bash
kubectl create namespace team-frontend
kubectl create namespace team-backend
# Each team only sees/manages their namespace
```

### 2. Environment Isolation
```bash
kubectl create namespace development
kubectl create namespace staging
kubectl create namespace production
```

### 3. Resource Limits per Namespace (ResourceQuota)
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: development
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
    pods: "10"
```

### 4. Access Control (RBAC)
Grant team-frontend only access to frontend namespace.

---

## 8.4 — Namespace Rules

- Most resources are NAMESPACED (pods, services, configmaps, secrets)
- Some resources are CLUSTER-WIDE (nodes, persistentVolumes, clusterRoles)
- Services in other namespaces are accessed as: service-name.namespace.svc.cluster.local
- ConfigMaps and Secrets cannot be shared across namespaces

```bash
# Access a service in another namespace
# From namespace "frontend", access "db-service" in "backend":
# Connection string: db-service.backend.svc.cluster.local
```

---

## 8.5 — Namespace Commands

```bash
# List namespaces
kubectl get namespaces
kubectl get ns                          # Short form

# Create namespace
kubectl create namespace my-namespace
kubectl apply -f namespace.yaml

# Set default namespace for kubectl session
kubectl config set-context --current --namespace=my-namespace

# List pods in specific namespace
kubectl get pods -n my-namespace
kubectl get pods --all-namespaces

# Deploy into namespace
kubectl apply -f deployment.yaml -n my-namespace
# Or specify in YAML: metadata.namespace: my-namespace

# Delete namespace (and ALL resources in it!)
kubectl delete namespace my-namespace
```

---

## Exercise 8.1 — Namespace Isolation Lab
```bash
cd chapter-08-namespaces/manifests
kubectl apply -f .

# Check
kubectl get pods -n dev-team
kubectl get pods -n ops-team

# Services are isolated
kubectl exec -it -n dev-team $(kubectl get pod -n dev-team -o name | head -1) -- sh
# From dev-team, access ops-team service:
# wget -qO- http://nginx-service.ops-team.svc.cluster.local

kubectl delete -f .
```
