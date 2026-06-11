# Chapter 09 — Kubernetes Ingress
**TechWorld with Nana timestamp:** 2:01:52 – 2:24:17

## Learning Objectives
- Understand Ingress vs NodePort/LoadBalancer
- Configure path-based and host-based routing
- Install an Ingress Controller (nginx)
- Configure TLS/HTTPS with Ingress

---

## 9.1 — Why Ingress?

Without Ingress — External Service (NodePort/LoadBalancer):
- One LoadBalancer per Service = expensive
- No path-based routing
- No TLS termination
- No host-based routing

With Ingress:
- One entry point for all external traffic
- Path-based routing (/api, /app, /admin)
- Host-based routing (api.myapp.com, app.myapp.com)
- TLS termination at one place
- Cheaper (one LB for everything)

```
Internet
   |
   v
Ingress Controller (nginx)  <- Single entry point
   |
   +--- host: myapp.com, path: /     --> frontend-service
   |
   +--- host: myapp.com, path: /api  --> api-service
   |
   +--- host: admin.myapp.com        --> admin-service
```

---

## 9.2 — Ingress Controller vs Ingress Resource

- **Ingress Resource**: The YAML config describing routing rules
- **Ingress Controller**: The software that reads the rules and enforces them (nginx, Traefik, HAProxy, Istio)

You must install an Ingress Controller before Ingress Resources work!

---

## 9.3 — Install Nginx Ingress Controller on Minikube

```bash
# Enable the ingress addon (includes nginx Ingress Controller)
minikube addons enable ingress

# Verify the controller is running
kubectl get pods -n ingress-nginx

# Get minikube IP
minikube ip
```

---

## 9.4 — Path-Based Routing Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-routing
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /frontend
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 3000
```

---

## 9.5 — Host-Based Routing

```yaml
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
  - host: api.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 3000
```

---

## 9.6 — TLS Configuration

```bash
# Create TLS secret from cert files
kubectl create secret tls tls-secret \
  --cert=tls.crt \
  --key=tls.key
```

```yaml
spec:
  tls:
  - hosts:
    - myapp.com
    secretName: tls-secret
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

---

## Exercise 9.1 — Deploy Ingress Lab
```bash
minikube addons enable ingress
cd chapter-09-ingress/manifests
kubectl apply -f .

# Check ingress
kubectl get ingress
kubectl describe ingress ch09-ingress

# Add to /etc/hosts (Linux/macOS)
echo "$(minikube ip) myapp.local api.myapp.local" | sudo tee -a /etc/hosts

# Test
curl http://myapp.local
curl http://api.myapp.local

kubectl delete -f .
```
