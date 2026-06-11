# Chapter 07 — Demo Project: MongoDB + MongoExpress
**TechWorld with Nana timestamp:** 1:16:16 – 1:46:16

## Learning Objectives
- Deploy a real multi-component application in Kubernetes
- Connect Pods using Services and Secrets
- Use ConfigMap for service URLs
- Access a web UI via external service

---

## 7.1 — Architecture

```
Browser
  |
  | (external access via NodePort)
  v
MongoExpress Service (NodePort :30000)
  |
  v
MongoExpress Pod
  |
  | (internal via ClusterIP)
  v
MongoDB Service (ClusterIP :27017)
  |
  v
MongoDB Pod
  (uses Secret for credentials)
```

---

## 7.2 — Deployment Order

Deploy in this order (dependencies first):
1. MongoDB Secret (credentials)
2. MongoDB Deployment
3. MongoDB Internal Service (ClusterIP)
4. ConfigMap (MongoDB URL for MongoExpress)
5. MongoExpress Deployment
6. MongoExpress External Service (NodePort)

---

## 7.3 — Step-by-Step Commands

```bash
cd chapter-07-demo-mongodb/manifests

# Step 1: Create MongoDB credentials secret
kubectl apply -f mongo-secret.yaml
kubectl get secrets

# Step 2: Deploy MongoDB + internal service
kubectl apply -f mongo-deployment.yaml
kubectl get pods
kubectl get services

# Step 3: Create ConfigMap with MongoDB URL
kubectl apply -f mongo-configmap.yaml
kubectl get configmaps

# Step 4: Deploy MongoExpress + external service
kubectl apply -f mongoexpress-deployment.yaml
kubectl get pods
kubectl get services

# Step 5: Access MongoExpress
minikube service mongoexpress-service
# Opens browser at http://<minikube-ip>:30000

# Username: admin | Password: pass  (from secret)
```

---

## 7.4 — Verify Everything is Running

```bash
# Check all pods are Running
kubectl get pods

# Check services
kubectl get svc

# Check logs
kubectl logs -l app=mongodb
kubectl logs -l app=mongoexpress

# Describe pod for events
kubectl describe pod -l app=mongodb
```

---

## 7.5 — Cleanup

```bash
kubectl delete -f manifests/
```

## Key Learnings
- Secrets are mounted as env vars using secretKeyRef
- Services use label selectors to find Pods
- ConfigMap stores the service URL for MongoExpress to connect to MongoDB
- NodePort exposes a service on the Node's IP at a static port
