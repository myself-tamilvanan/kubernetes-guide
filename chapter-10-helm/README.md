# Chapter 10 — Helm: Kubernetes Package Manager
**TechWorld with Nana timestamp:** 2:24:17 – 2:38:07

## Learning Objectives
- Understand what Helm is and why it exists
- Install and use Helm CLI
- Find and deploy Helm Charts
- Understand the Helm Chart structure
- Use Helm as a templating engine

---

## 10.1 — What is Helm?

Helm is the package manager for Kubernetes — like apt/yum for Linux.

Without Helm: Deploy a complex app (e.g., Prometheus) = 20+ YAML files to manage manually.
With Helm: `helm install prometheus prometheus-community/kube-prometheus-stack`

Helm provides:
1. **Package Manager** — Install, upgrade, rollback K8s apps with one command
2. **Templating Engine** — Reuse YAML with variables
3. **Release Management** — Track deployed versions

---

## 10.2 — Helm Chart Structure

```
my-chart/
├── Chart.yaml            # Chart metadata (name, version, description)
├── values.yaml           # Default configuration values
├── charts/               # Dependent charts
└── templates/            # Kubernetes YAML templates
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── configmap.yaml
    ├── _helpers.tpl       # Template helper functions
    └── NOTES.txt          # Post-install instructions
```

---

## 10.3 — Install Helm

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Windows
choco install kubernetes-helm

# Verify
helm version
```

---

## 10.4 — Key Helm Commands

```bash
# Search for charts
helm search hub nginx             # Search Helm Hub
helm search repo nginx            # Search added repos

# Add a repository
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update                  # Refresh repo cache

# Install a chart
helm install my-nginx bitnami/nginx
helm install my-release bitnami/nginx --namespace my-ns --create-namespace
helm install my-release ./my-chart/                      # Local chart
helm install my-release ./my-chart/ -f custom-values.yaml

# Override values
helm install my-nginx bitnami/nginx \
  --set service.type=NodePort \
  --set replicaCount=2

# List installed releases
helm list
helm list --all-namespaces

# Get release status
helm status my-nginx

# Upgrade a release
helm upgrade my-nginx bitnami/nginx --set replicaCount=3
helm upgrade my-nginx bitnami/nginx -f new-values.yaml

# Rollback
helm rollback my-nginx 1           # Rollback to revision 1

# Uninstall
helm uninstall my-nginx

# Show chart values
helm show values bitnami/nginx
helm show chart bitnami/nginx

# Dry run (test without applying)
helm install my-nginx bitnami/nginx --dry-run --debug

# Template (generate YAML without installing)
helm template my-nginx bitnami/nginx
```

---

## 10.5 — Helm Templating Engine

Values in templates use `{{ .Values.key }}` syntax:

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-deployment
  namespace: {{ .Release.Namespace }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        ports:
        - containerPort: {{ .Values.service.port }}
```

```yaml
# values.yaml (defaults)
replicaCount: 2
image:
  repository: nginx
  tag: "1.25"
service:
  type: ClusterIP
  port: 80
```

Override at install time:
```bash
helm install my-app ./my-chart --set replicaCount=5
# or
helm install my-app ./my-chart -f production-values.yaml
```

---

## Exercise 10.1 — Install Prometheus Stack with Helm
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace

kubectl get pods -n monitoring

# Access Grafana
kubectl port-forward -n monitoring service/prometheus-grafana 3000:80 &
# Open http://localhost:3000 (admin/prom-operator)

# Cleanup
helm uninstall prometheus -n monitoring
kubectl delete namespace monitoring
```

## Exercise 10.2 — Create a Custom Chart
```bash
cd chapter-10-helm

# Create chart scaffold
helm create my-webserver

# Inspect the structure
tree my-webserver/

# Install locally
helm install test-webserver ./my-webserver

# Check
kubectl get all -l app.kubernetes.io/instance=test-webserver

# Upgrade with custom values
helm upgrade test-webserver ./my-webserver --set replicaCount=3

# Cleanup
helm uninstall test-webserver
```

## Key Terms
| Term | Definition |
|------|-----------|
| Helm | Kubernetes package manager |
| Chart | A package of pre-configured K8s manifests |
| Release | A running instance of a chart |
| Repository | Collection of charts |
| values.yaml | Default configuration for a chart |
| templates/ | Directory of K8s manifest templates |
