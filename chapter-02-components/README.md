# Chapter 02 — Main Kubernetes Components
**TechWorld with Nana timestamp:** 5:20 – 22:29

## Learning Objectives
- Understand every core K8s resource type
- Know when to use each component
- Understand how components relate to each other

---

## 2.1 — Node

A Node is a physical or virtual machine in the K8s cluster.
Every Node runs a container runtime (Docker/containerd) and a kubelet agent.

```
Cluster
├── Node 1 (Worker)
│   ├── Pod A (nginx)
│   └── Pod B (redis)
├── Node 2 (Worker)
│   └── Pod C (mysql)
└── Master Node (Control Plane)
```

---

## 2.2 — Pod

The **smallest deployable unit** in Kubernetes.
A Pod wraps one or more containers that share:
- Network namespace (same IP)
- Storage volumes
- Lifecycle

Key rules:
- Each Pod gets its own cluster-internal IP address
- Pods are ephemeral — if a pod dies, its IP changes
- Services handle stable addressing (see 2.4)
- Typically: 1 application container per Pod

```yaml
# Minimal Pod manifest
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
```

---

## 2.3 — Deployment

A **Deployment** manages a set of identical Pods.
It ensures the desired number of replicas are always running.

```
Deployment (desired: 3 replicas)
├── Pod 1 (nginx) - running
├── Pod 2 (nginx) - running
└── Pod 3 (nginx) - running (auto-replaced if crashes)
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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
        ports:
        - containerPort: 80
```

---

## 2.4 — Service

A **Service** provides a stable IP address and DNS name for a set of Pods.
Pods come and go (new IPs), but the Service IP stays constant.

Service types:
- **ClusterIP** (default): Internal cluster communication only
- **NodePort**: Exposes app on each Node's IP at a static port
- **LoadBalancer**: External cloud load balancer
- **ExternalName**: Maps to external DNS

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
```

---

## 2.5 — ConfigMap

Stores **non-sensitive configuration** as key-value pairs.
Decouples config from container images.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DB_HOST: "mysql-service"
  DB_PORT: "3306"
  APP_ENV: "production"
  LOG_LEVEL: "info"
```

Used in a Pod:
```yaml
envFrom:
- configMapRef:
    name: app-config
```

---

## 2.6 — Secret

Stores **sensitive data** (passwords, tokens, keys) as base64-encoded values.

```bash
# Create from literals
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=superSecret123

# Create from file
kubectl create secret generic tls-secret \
  --from-file=tls.crt=./cert.crt \
  --from-file=tls.key=./cert.key
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=       # base64("admin")
  password: c3VwZXJTZWNyZXQxMjM=  # base64("superSecret123")
```

---

## 2.7 — Volume

Attaches persistent or shared storage to Pods.
Unlike Docker volumes, K8s volumes have many types:
emptyDir, hostPath, configMap, secret, persistentVolumeClaim, nfs, awsEBS, gcePersistentDisk, azureDisk, etc.

---

## 2.8 — Ingress

Routes **external HTTP/HTTPS traffic** to internal Services.
Acts as a smart reverse proxy / API gateway.

```
Internet
   |
Ingress Controller (nginx)
   |
   +--- /api/* --> api-service
   |
   +--- /app/* --> frontend-service
```

---

## 2.9 — StatefulSet

Like a Deployment, but for **stateful applications** (databases).
Provides stable pod names, stable network identities, and ordered operations.

```
StatefulSet: mysql
├── mysql-0 (primary)
├── mysql-1 (replica)
└── mysql-2 (replica)
```

---

## Key Terms Reference

| Component | Purpose |
|-----------|---------|
| Node | Physical/virtual machine in the cluster |
| Pod | Smallest unit; wraps 1+ containers |
| Deployment | Manages replica Pods, handles updates |
| Service | Stable network endpoint for a set of Pods |
| ConfigMap | Non-sensitive key-value configuration |
| Secret | Sensitive data (passwords, tokens, certs) |
| Volume | Persistent or shared storage for Pods |
| Ingress | Routes external HTTP/S traffic to services |
| StatefulSet | Manages stateful apps with stable identities |
| Namespace | Virtual cluster for resource isolation |
