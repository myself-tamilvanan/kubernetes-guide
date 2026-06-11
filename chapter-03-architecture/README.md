# Chapter 03 — Kubernetes Architecture
**TechWorld with Nana timestamp:** 22:29 – 34:47

## Learning Objectives
- Describe the K8s control plane and worker node components
- Explain the role of the API server, etcd, Scheduler, and Controller Manager
- Understand how requests flow through the cluster

---

## 3.1 — Cluster Architecture Overview

```
+--------------------------------------------------+
|                  KUBERNETES CLUSTER              |
|                                                  |
|  +------------------+   +------------------+    |
|  |  MASTER NODE     |   |  WORKER NODE 1   |    |
|  | (Control Plane)  |   |                  |    |
|  |                  |   |  kubelet         |    |
|  |  API Server      |   |  kube-proxy      |    |
|  |  etcd            |   |  container rt    |    |
|  |  Scheduler       |   |  [Pods]          |    |
|  |  Controller Mgr  |   +------------------+    |
|  |  Cloud Ctrl Mgr  |   +------------------+    |
|  +------------------+   |  WORKER NODE 2   |    |
|                          |                  |    |
|                          |  kubelet         |    |
|                          |  kube-proxy      |    |
|                          |  container rt    |    |
|                          |  [Pods]          |    |
|                          +------------------+    |
+--------------------------------------------------+
```

---

## 3.2 — Master Node (Control Plane) Components

### API Server
- The **gateway** to the cluster — ALL communication goes through it
- Validates and processes REST requests (kubectl, dashboards, CI/CD)
- Authenticates + authorizes every request
- Horizontally scalable (run multiple instances)

### etcd
- Distributed key-value store — the **brain / single source of truth**
- Stores ALL cluster state: nodes, pods, configs, secrets, everything
- Only the API server talks to etcd directly
- Must be backed up regularly in production!

### Scheduler
- Watches for unscheduled Pods and assigns them to Nodes
- Considers: resource requirements, node capacity, affinity rules, taints/tolerations
- Does NOT start pods — just assigns them. kubelet starts them.

### Controller Manager
- Runs controllers that monitor cluster state and reconcile desired vs actual:
  - **Node Controller** — detects node failures
  - **Replication Controller** — ensures correct number of pod replicas
  - **Endpoints Controller** — populates Services/Pods endpoints
  - **Service Account Controller** — creates default accounts

### Cloud Controller Manager
- Integrates with cloud provider APIs (AWS, GCP, Azure)
- Manages cloud-specific resources: load balancers, storage volumes, node VMs

---

## 3.3 — Worker Node Components

### kubelet
- Agent running on every worker node
- Receives PodSpec from API server and ensures containers are running
- Reports node and pod status back to the API server
- Does NOT manage containers not created by Kubernetes

### kube-proxy
- Network proxy running on every node
- Maintains network rules (iptables / IPVS) for Pod communication
- Implements the Service abstraction (routes traffic to correct Pods)

### Container Runtime
- The software that runs containers: containerd, CRI-O, or Docker
- K8s uses the Container Runtime Interface (CRI) to communicate with it

---

## 3.4 — How a kubectl apply Works

```
kubectl apply -f deployment.yaml
      |
      v
1. kubectl sends HTTP request to API Server
      |
      v
2. API Server authenticates + validates request
      |
      v
3. API Server writes desired state to etcd
      |
      v
4. Scheduler watches for unscheduled Pods
      |
      v
5. Scheduler picks best Node (checks resources, affinity)
      |
      v
6. Scheduler updates Pod spec in etcd (Node assignment)
      |
      v
7. kubelet on assigned Node watches etcd
      |
      v
8. kubelet pulls container image + starts container
      |
      v
9. kubelet reports status back to API Server -> etcd
```

---

## Key Terms
| Component | Role |
|-----------|------|
| API Server | Cluster gateway; all requests go through it |
| etcd | Distributed key-value store; cluster state |
| Scheduler | Assigns unscheduled Pods to Nodes |
| Controller Manager | Reconciles desired vs actual state |
| kubelet | Agent on worker node; runs Pod containers |
| kube-proxy | Network rules for service routing on each node |
| Container Runtime | Actually runs containers (containerd, CRI-O) |
