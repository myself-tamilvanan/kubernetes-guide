# ☸️ Kubernetes Complete Guide — Zero to Production

Combined from TWO full-length Kubernetes/DevOps courses:

| Course | Instructor | Duration |
|--------|-----------|----------|
| Kubernetes Tutorial for Beginners [FULL COURSE in 4 Hours] | TechWorld with Nana | 3h 37m |
| DevOps from Zero to Hero (Kubernetes section) | JS Mastery (Adrian) | 5h total |

**Video 1 (TechWorld with Nana):** https://www.youtube.com/watch?v=X48VuDVv0do
**Video 2 (JS Mastery):** https://www.youtube.com/watch?v=H5FAxTBuNM8

---

## 📚 All Chapters

| # | Chapter | Topic |
|---|---------|-------|
| 01 | Introduction to Kubernetes | Why K8s? Container orchestration |
| 02 | Main K8s Components | Pods, Services, ConfigMap, Secrets, Volumes, Deployments |
| 03 | K8s Architecture | Worker nodes, Master nodes, API Server, etcd, Scheduler |
| 04 | Local Setup | Minikube + kubectl installation and first cluster |
| 05 | Main kubectl Commands | CLI reference + CRUD operations |
| 06 | YAML Configuration | Manifest structure, labels, selectors, ports |
| 07 | Demo Project | Deploy MongoDB + MongoExpress full stack |
| 08 | Namespaces | Organisation, isolation, use cases |
| 09 | Ingress | External traffic routing, TLS, Ingress Controller |
| 10 | Helm | Package manager, Charts, Templating Engine |
| 11 | Persistent Volumes | PV, PVC, StorageClass, volume types |
| 12 | StatefulSets | Stateful apps, databases, pod identity |
| 13 | K8s Services Deep Dive | ClusterIP, NodePort, LoadBalancer, Headless |
| 14 | Kubernetes in DevOps | CI/CD integration, IaC, production patterns |

---

## ⚙️ Prerequisites
- Docker installed and familiar with containers
- Terminal / command-line experience
- (Optional) kubectl and minikube for local labs
- (Optional) Cloud account (AWS/GCP/Azure) for cloud labs

## 🚀 Quick Start
```bash
# Install kubectl
brew install kubectl                  # macOS
choco install kubernetes-cli          # Windows
apt-get install -y kubectl            # Linux

# Install minikube
brew install minikube                 # macOS
choco install minikube                # Windows

# Start local cluster
minikube start

# Verify
kubectl get nodes
kubectl cluster-info
```

## 📁 Directory Structure
```
kubernetes-guide/
├── README.md
├── chapter-01-introduction/
├── chapter-02-components/
├── chapter-03-architecture/
├── chapter-04-local-setup/
├── chapter-05-kubectl-commands/
│   └── manifests/
├── chapter-06-yaml-config/
│   └── manifests/
├── chapter-07-demo-mongodb/
│   └── manifests/
├── chapter-08-namespaces/
│   └── manifests/
├── chapter-09-ingress/
│   └── manifests/
├── chapter-10-helm/
├── chapter-11-persistent-volumes/
│   └── manifests/
├── chapter-12-statefulsets/
│   └── manifests/
├── chapter-13-services/
│   └── manifests/
└── chapter-14-k8s-devops/
    └── manifests/
```

## 🏁 Learning Path
```
Beginner     : Ch 01-04  (What is K8s + Local Setup)
Intermediate : Ch 05-08  (kubectl + YAML + Demo + Namespaces)
Advanced     : Ch 09-13  (Ingress + Helm + Volumes + StatefulSet + Services)
Production   : Ch 14     (CI/CD + DevOps integration)
```
