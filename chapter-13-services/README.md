# Chapter 13 — Kubernetes Services Deep Dive
**TechWorld with Nana timestamp:** 3:13:43 – 3:36:55

## Learning Objectives
- Understand all 4 Service types thoroughly
- Know when to use each type
- Understand multi-port services and headless services
- Configure services correctly for different use cases

---

## 13.1 — Why Services?

Pods get new IP addresses every time they restart.
Services provide a **stable virtual IP** (ClusterIP) and DNS name.
Services use **label selectors** to find the backing Pods.

```
Client
  |
  v
Service (stable ClusterIP: 10.96.0.100)
  |
  +--- Pod 1 (172.17.0.5) ←
  +--- Pod 2 (172.17.0.6) ← kube-proxy routes traffic to healthy pods
  +--- Pod 3 (172.17.0.7) ←
```

---

## 13.2 — ClusterIP (Default)

- Accessible ONLY from within the cluster
- Gets a stable internal IP and DNS name
- Best for inter-service communication

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP    # Default — can omit
  selector:
    app: backend
  ports:
  - port: 80         # Service port (what clients connect to)
    targetPort: 8080 # Container port (what the app listens on)
```

DNS: backend-service.default.svc.cluster.local

---

## 13.3 — NodePort

- Opens a specific port on ALL nodes
- Accessible externally via: `<NodeIP>:<NodePort>`
- NodePort range: 30000–32767
- Not recommended for production (exposes ports on every node)

```yaml
spec:
  type: NodePort
  ports:
  - port: 80           # ClusterIP port
    targetPort: 8080   # Container port
    nodePort: 30080    # External port (30000-32767)
```

Access: http://`<minikube-ip>`:30080

---

## 13.4 — LoadBalancer

- Provisions a cloud load balancer (AWS ELB, GCP LB, Azure LB)
- Assigns an external IP
- Production-ready external access
- Requires cloud provider support (or MetalLB for bare metal)

```yaml
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
```

```bash
# On minikube, run tunnel to get external IP
minikube tunnel
kubectl get svc   # EXTERNAL-IP will be populated
```

---

## 13.5 — Headless Service (ClusterIP: None)

- No ClusterIP assigned
- DNS returns Pod IPs directly (not a virtual IP)
- Required for StatefulSets
- Used for direct Pod addressing

```yaml
spec:
  type: ClusterIP
  clusterIP: None    # This makes it headless
  selector:
    app: database
  ports:
  - port: 5432
```

---

## 13.6 — ExternalName

- Maps a Service to an external DNS name
- No proxying, just DNS CNAME redirect
- Useful for accessing external databases or APIs

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.company.com
```

---

## 13.7 — Multi-Port Services

```yaml
spec:
  ports:
  - name: http         # Name is required when multiple ports
    port: 80
    targetPort: 8080
  - name: https
    port: 443
    targetPort: 8443
  - name: metrics
    port: 9090
    targetPort: 9090
```

---

## 13.8 — Service Discovery

Every Service gets a DNS entry:
```
<service-name>.<namespace>.svc.cluster.local

# Short form (same namespace):
<service-name>

# Full form (different namespace):
<service-name>.<namespace>.svc.cluster.local
```

---

## Exercise 13.1 — All Service Types Lab
```bash
cd chapter-13-services/manifests
kubectl apply -f .

# ClusterIP — internal only
kubectl get svc clusterip-demo

# NodePort — accessible via node IP
minikube ip       # Get IP
kubectl get svc nodeport-demo   # Get port
curl http://$(minikube ip):$(kubectl get svc nodeport-demo -o jsonpath='{.spec.ports[0].nodePort}')

# LoadBalancer (needs minikube tunnel)
minikube tunnel &
kubectl get svc loadbalancer-demo -w   # Wait for EXTERNAL-IP

kubectl delete -f .
```

## Service Type Comparison
| Type | Accessible From | Use Case |
|------|----------------|----------|
| ClusterIP | Inside cluster only | Inter-service communication |
| NodePort | External via NodeIP:Port | Dev/testing, direct node access |
| LoadBalancer | External via cloud LB IP | Production external access |
| ExternalName | Inside cluster | Access external services by name |
| Headless | Inside cluster, direct Pod DNS | StatefulSets, direct Pod access |
