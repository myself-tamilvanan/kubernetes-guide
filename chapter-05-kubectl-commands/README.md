# Chapter 05 — Main kubectl Commands
**TechWorld with Nana timestamp:** 44:52 – 1:02:03

## Learning Objectives
- Master essential kubectl commands for daily use
- Create, inspect, update, and delete K8s resources
- Debug pods effectively
- Use both imperative commands and declarative YAML

---

## 5.1 — Command Structure

```bash
kubectl [command] [TYPE] [NAME] [flags]

# command: get, create, apply, delete, describe, logs, exec...
# TYPE:    pods, deployments, services, nodes, namespaces...
# NAME:    specific resource name (optional)
# flags:   -n, -o, -l, --all-namespaces, -w, etc.
```

---

## 5.2 — Get (Read) Commands

```bash
# Nodes
kubectl get nodes
kubectl get nodes -o wide              # More info (IPs, OS)

# Pods
kubectl get pods                       # Current namespace
kubectl get pods -n kube-system        # Specific namespace
kubectl get pods --all-namespaces      # All namespaces
kubectl get pods -o wide               # With node assignment
kubectl get pods -l app=nginx          # Filter by label
kubectl get pods -w                    # Watch (live updates)

# Deployments
kubectl get deployments
kubectl get deploy                     # Short form
kubectl get deploy -o yaml             # Full YAML output
kubectl get deploy -o json             # JSON output

# Services
kubectl get services
kubectl get svc                        # Short form

# All resources in namespace
kubectl get all
kubectl get all -n default

# ConfigMaps and Secrets
kubectl get configmaps
kubectl get cm                         # Short form
kubectl get secrets

# Events (useful for debugging!)
kubectl get events
kubectl get events --sort-by='.lastTimestamp'
```

---

## 5.3 — Describe (Detailed Info)

```bash
kubectl describe pod <pod-name>        # Full pod details
kubectl describe deployment nginx      # Deployment events
kubectl describe node minikube         # Node capacity/conditions
kubectl describe service nginx-svc     # Service endpoints
```

---

## 5.4 — Create / Apply Commands

```bash
# Imperative (quick, not recommended for production)
kubectl create deployment nginx --image=nginx:alpine
kubectl create namespace staging
kubectl create secret generic my-secret --from-literal=key=value

# Declarative (recommended — use YAML files)
kubectl apply -f pod.yaml
kubectl apply -f deployment.yaml
kubectl apply -f ./manifests/           # Apply entire directory
kubectl apply -f https://raw.githubusercontent.com/...  # From URL
```

---

## 5.5 — Update / Edit Commands

```bash
# Edit live resource in default editor
kubectl edit deployment nginx-deployment

# Scale replicas
kubectl scale deployment nginx --replicas=5

# Update container image (triggers rolling update)
kubectl set image deployment/nginx nginx=nginx:1.26-alpine

# Roll out status
kubectl rollout status deployment/nginx

# View rollout history
kubectl rollout history deployment/nginx

# Rollback to previous version
kubectl rollout undo deployment/nginx

# Rollback to specific revision
kubectl rollout undo deployment/nginx --to-revision=2
```

---

## 5.6 — Delete Commands

```bash
kubectl delete pod my-pod
kubectl delete deployment nginx
kubectl delete service nginx-svc
kubectl delete -f deployment.yaml       # From file
kubectl delete all --all                # Delete everything in namespace
kubectl delete namespace staging        # Delete namespace + all resources
```

---

## 5.7 — Debugging Commands

```bash
# View container logs
kubectl logs <pod-name>
kubectl logs <pod-name> -f              # Follow (live)
kubectl logs <pod-name> --previous      # Previous container instance
kubectl logs <pod-name> -c <container>  # Specific container in pod

# Exec into container
kubectl exec -it <pod-name> -- bash
kubectl exec -it <pod-name> -- sh       # If bash not available
kubectl exec -it <pod-name> -c <container> -- bash  # Specific container

# Port forward (access pod/service locally)
kubectl port-forward pod/<pod-name> 8080:80
kubectl port-forward service/<svc-name> 8080:80
kubectl port-forward deployment/<deploy> 8080:80

# Copy files to/from pod
kubectl cp <pod-name>:/path/to/file ./local/path
kubectl cp ./local/file <pod-name>:/path/in/pod

# Check resource usage
kubectl top nodes
kubectl top pods
```

---

## 5.8 — Useful Flags Reference

| Flag | Meaning |
|------|---------|
| -n <namespace> | Target specific namespace |
| --all-namespaces | Target all namespaces |
| -o yaml | Output as YAML |
| -o json | Output as JSON |
| -o wide | Extra columns |
| -o jsonpath='{.status.phase}' | Extract specific field |
| -l key=value | Filter by label |
| -w | Watch for changes |
| --dry-run=client | Simulate without applying |
| --record | Record command in rollout history |

---

## Exercise 5.1 — Basic CRUD Practice
```bash
# Create
kubectl create deployment ch05-nginx --image=nginx:alpine
kubectl expose deployment ch05-nginx --port=80 --type=NodePort

# Read
kubectl get all
kubectl describe deployment ch05-nginx
kubectl get pods -l app=ch05-nginx -o wide

# Update
kubectl scale deployment ch05-nginx --replicas=3
kubectl set image deployment/ch05-nginx nginx=nginx:1.26-alpine
kubectl rollout status deployment/ch05-nginx

# Debug
kubectl logs -l app=ch05-nginx
kubectl port-forward service/ch05-nginx 8080:80 &
curl http://localhost:8080

# Delete
kubectl delete deployment ch05-nginx
kubectl delete service ch05-nginx
```

## Key Commands Cheat Sheet
| Command | Short Description |
|---------|------------------|
| kubectl get | List resources |
| kubectl describe | Detailed info |
| kubectl apply -f | Create/update from YAML |
| kubectl delete | Remove resource |
| kubectl logs | Container logs |
| kubectl exec | Shell into container |
| kubectl port-forward | Local port to pod/service |
| kubectl scale | Change replica count |
| kubectl rollout | Manage rolling updates |
