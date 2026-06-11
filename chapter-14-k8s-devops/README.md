# Chapter 14 — Kubernetes in DevOps: CI/CD & Production Patterns
**JS Mastery timestamp:** 1:55:39 – 2:30:49

## Learning Objectives
- Integrate Kubernetes into a CI/CD pipeline
- Apply production deployment patterns (rolling, blue/green, canary)
- Use HorizontalPodAutoscaler (HPA) for auto-scaling
- Understand resource requests/limits and QoS
- Apply RBAC for security

---

## 14.1 — Kubernetes in the DevOps Workflow

```
Developer pushes code
        |
        v
CI Pipeline (GitHub Actions / Jenkins)
├── Run tests
├── Build Docker image
├── Push to registry (ECR/Docker Hub)
└── Update K8s manifest (image tag)
        |
        v
CD Pipeline
└── kubectl apply / helm upgrade
        |
        v
Kubernetes Cluster
├── Rolling update begins
├── New Pods come up
├── Old Pods are terminated
└── Traffic switches to new version
```

---

## 14.2 — Deployment Strategies

### Rolling Update (Default)
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

### Blue/Green Deployment
- Deploy v2 as "green" alongside v1 "blue"
- Switch Service selector from blue to green
- Roll back instantly by switching selector back

### Canary Deployment
- Run 1 replica of new version alongside 9 of stable
- 10% traffic hits canary
- Gradually shift traffic as confidence grows

---

## 14.3 — HorizontalPodAutoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

---

## 14.4 — Resource Requests and Limits

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "500m"
```

QoS Classes:
- Guaranteed: requests == limits (never evicted)
- Burstable: requests < limits (may be evicted)
- BestEffort: no requests or limits (first evicted)

---

## 14.5 — Production Readiness Checklist

- [ ] Resource requests and limits on all containers
- [ ] Liveness and readiness probes configured
- [ ] HPA configured for auto-scaling
- [ ] PodDisruptionBudget for high availability
- [ ] Secrets managed securely
- [ ] RBAC with least privilege
- [ ] NetworkPolicies restricting traffic
- [ ] Namespaces separating environments
- [ ] Ingress with TLS for external traffic
- [ ] Persistent storage with backup strategy
- [ ] Monitoring: Prometheus + Grafana
- [ ] Logging: EFK or Loki stack
- [ ] CI/CD with rolling update strategy
- [ ] Regular etcd backups

---

## Exercise 14.1 — Apply Production Manifest
```bash
cd chapter-14-k8s-devops/manifests
kubectl apply -f production-app.yaml
kubectl get all -n production
kubectl get hpa -n production
kubectl delete namespace production
```

## Exercise 14.2 — Blue/Green Deployment
```bash
kubectl apply -f blue-green.yaml
kubectl port-forward svc/myapp-service 8080:80 &
curl localhost:8080       # v1 - BLUE
kubectl patch svc myapp-service -p '{"spec":{"selector":{"version":"green"}}}'
curl localhost:8080       # v2 - GREEN
kubectl delete -f blue-green.yaml
```
