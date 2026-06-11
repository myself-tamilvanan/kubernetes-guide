# Chapter 04 — Local Setup: Minikube + kubectl
**TechWorld with Nana timestamp:** 34:47 – 44:52

## Learning Objectives
- Install kubectl (K8s CLI)
- Install and start Minikube (local single-node cluster)
- Verify the cluster is working
- Navigate the Minikube dashboard

---

## 4.1 — What is Minikube?

Minikube runs a single-node Kubernetes cluster locally inside a VM or container.
It is the standard way to learn Kubernetes without a cloud account.

```
Your Machine
└── Minikube VM / Container
    └── Kubernetes Cluster (1 node — acts as both Master + Worker)
        ├── Control Plane components (API Server, etcd, Scheduler...)
        └── Worker components (kubelet, kube-proxy, containerd)
```

---

## 4.2 — Install kubectl

kubectl is the Kubernetes command-line tool.

### macOS
```bash
brew install kubectl
kubectl version --client
```

### Linux
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

### Windows
```powershell
choco install kubernetes-cli
kubectl version --client
```

---

## 4.3 — Install Minikube

### macOS
```bash
brew install minikube
```

### Linux
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Windows
```powershell
choco install minikube
# Or download from: https://minikube.sigs.k8s.io/docs/start/
```

---

## 4.4 — Start Your First Cluster

```bash
# Start minikube (uses Docker driver by default if Docker is installed)
minikube start

# Start with specific driver
minikube start --driver=docker
minikube start --driver=virtualbox
minikube start --driver=hyperkit    # macOS

# Start with specific K8s version
minikube start --kubernetes-version=v1.28.0

# Specify resources
minikube start --memory=4096 --cpus=2

# Check status
minikube status

# Get cluster info
kubectl cluster-info

# Get nodes
kubectl get nodes
```

Expected output:
```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.28.0
```

---

## 4.5 — Useful Minikube Commands

```bash
minikube start              # Start the cluster
minikube stop               # Stop the cluster
minikube delete             # Delete the cluster
minikube status             # Check cluster status
minikube dashboard          # Open Kubernetes Dashboard in browser
minikube ip                 # Get cluster IP
minikube ssh                # SSH into minikube VM
minikube logs               # View minikube logs
minikube addons list        # List available addons
minikube addons enable ingress  # Enable Ingress addon
minikube tunnel             # Enable LoadBalancer services
minikube image load <image> # Load local Docker image into minikube
```

---

## 4.6 — kubectl Configuration (kubeconfig)

kubectl reads cluster connection info from ~/.kube/config

```bash
kubectl config view               # View current config
kubectl config get-contexts       # List all contexts
kubectl config current-context    # Show active context
kubectl config use-context <name> # Switch cluster context
```

---

## Exercise 4.1 — Start Minikube and Verify
```bash
# Install minikube and kubectl (see above)
minikube start
kubectl get nodes
kubectl cluster-info
minikube dashboard     # Opens browser dashboard
```

## Exercise 4.2 — Deploy and Access First App
```bash
# Deploy nginx
kubectl create deployment hello-nginx --image=nginx:alpine
kubectl get deployments
kubectl get pods

# Expose it
kubectl expose deployment hello-nginx --port=80 --type=NodePort

# Get the URL
minikube service hello-nginx --url

# Clean up
kubectl delete deployment hello-nginx
kubectl delete service hello-nginx
```

## Key Terms
| Term | Definition |
|------|-----------|
| Minikube | Tool to run single-node K8s cluster locally |
| kubectl | Command-line interface for Kubernetes |
| kubeconfig | File (~/.kube/config) storing cluster connection info |
| Context | Named cluster + user + namespace configuration |
| Driver | Backend minikube uses (Docker, VirtualBox, HyperKit) |
