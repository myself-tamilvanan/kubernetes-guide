# Chapter 12 — StatefulSets: Deploying Stateful Apps
**TechWorld with Nana timestamp:** 2:58:38 – 3:13:43

## Learning Objectives
- Understand the difference between stateless and stateful apps
- Know when to use StatefulSet vs Deployment
- Understand pod identity, ordered deployment, and stable storage
- Deploy a MySQL replica set

---

## 12.1 — Stateless vs Stateful Applications

| | Stateless | Stateful |
|--|-----------|---------|
| Data stored? | No | Yes |
| Examples | Web servers, APIs | Databases, Kafka, ZooKeeper |
| K8s resource | Deployment | StatefulSet |
| Pod names | Random (nginx-abc123) | Stable (mysql-0, mysql-1) |
| Pod IPs | Changes on restart | Stable DNS via headless service |
| Scaling | Scale any replica | Ordered scale up/down |
| Deletion order | Any order | Reverse order (mysql-2, mysql-1, mysql-0) |

---

## 12.2 — StatefulSet Pod Identity

Pods in a StatefulSet get:
- **Stable hostname**: pod-name-0, pod-name-1, pod-name-2
- **Stable DNS**: pod-0.service.namespace.svc.cluster.local
- **Stable storage**: Each pod gets its own PVC that is NOT deleted when pod is deleted

```
MySQL StatefulSet:
├── mysql-0  (Primary)   -> mysql-0.mysql-headless.default.svc.cluster.local
├── mysql-1  (Replica)   -> mysql-1.mysql-headless.default.svc.cluster.local
└── mysql-2  (Replica)   -> mysql-2.mysql-headless.default.svc.cluster.local
```

---

## 12.3 — StatefulSet Manifest

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: "mysql-headless"    # Must match headless service name
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
  volumeClaimTemplates:      # Each pod gets its own PVC
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

---

## 12.4 — Headless Service

StatefulSets REQUIRE a headless service (ClusterIP: None) for pod DNS.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless
spec:
  clusterIP: None        # This makes it "headless"
  selector:
    app: mysql
  ports:
  - port: 3306
```

With headless service, each pod is directly addressable:
```
mysql-0.mysql-headless.default.svc.cluster.local
mysql-1.mysql-headless.default.svc.cluster.local
```

---

## 12.5 — Ordered Operations

StatefulSets deploy, scale, and delete in order:

Deploy order: mysql-0 → mysql-1 → mysql-2 (each must be Running before next)
Scale down:   mysql-2 → mysql-1 → mysql-0 (reverse order)
Delete:       mysql-2 → mysql-1 → mysql-0

This allows primary/replica setup where mysql-0 is always primary.

---

## Exercise 12.1 — Deploy StatefulSet
```bash
cd chapter-12-statefulsets/manifests
kubectl apply -f .

# Watch ordered deployment
kubectl get pods -w

# Check stable names
kubectl get pods
# Output: mysql-0, mysql-1, mysql-2

# Check individual pod DNS (from inside cluster)
kubectl run debug --rm -it --image=busybox -- sh
# Inside: nslookup mysql-0.mysql-headless.default.svc.cluster.local
exit

# Check PVCs — each pod has its own
kubectl get pvc

# Scale down — watch reverse order
kubectl scale statefulset mysql --replicas=1
kubectl get pods -w

kubectl delete -f .
# Note: PVCs are NOT deleted automatically — data is preserved!
kubectl get pvc    # Still there!
kubectl delete pvc -l app=mysql  # Manual cleanup
```

## Key Terms
| Term | Definition |
|------|-----------|
| StatefulSet | K8s resource for stateful apps with stable identity |
| Headless Service | Service with ClusterIP:None enabling pod DNS |
| volumeClaimTemplates | Auto-creates individual PVCs for each pod |
| Pod Identity | Stable hostname (pod-0, pod-1) and DNS for each pod |
| Ordered Operations | Pods start/stop in defined order |
