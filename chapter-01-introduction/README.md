# Chapter 01 — Introduction to Kubernetes
**TechWorld with Nana timestamp:** 0:00 – 5:20
**JS Mastery timestamp:** 1:55:39 – 2:03:35

## Learning Objectives
- Understand what problems Kubernetes solves
- Know what container orchestration means
- Compare running containers without vs with Kubernetes

---

## 1.1 — The Problem: Managing Containers at Scale

Running a single container with Docker is easy.
Running 100 containers across 10 servers is chaos without orchestration:

Without Kubernetes:
- How do you restart a crashed container automatically?
- How do you distribute containers across multiple servers?
- How do you scale from 2 containers to 20 under high load?
- How do you roll out updates without downtime?
- How do you handle networking between containers on different servers?

Kubernetes solves ALL of this.

---

## 1.2 — What is Kubernetes (K8s)?

Kubernetes is an open-source **container orchestration platform** originally
created by Google (based on their internal "Borg" system), donated to the
CNCF (Cloud Native Computing Foundation) in 2014.

K8s automates:
- Deployment of containerized applications
- Scaling (up and down) based on load
- Load balancing across container instances
- Self-healing (restart failed containers automatically)
- Rolling updates and rollbacks
- Secret and config management

"K8s" = K + 8 letters + s

---

## 1.3 — Container Orchestration Features

| Feature | What it does |
|---------|-------------|
| Automatic Bin Packing | Schedules containers on nodes based on resource needs |
| Self-Healing | Restarts failed containers, replaces unhealthy nodes |
| Horizontal Scaling | Scale apps up/down manually or automatically |
| Service Discovery | Containers find each other by name, not IP |
| Load Balancing | Distributes traffic evenly across container instances |
| Rolling Updates | Update app without downtime |
| Rollback | Revert to previous version instantly |
| Config & Secret Mgmt | Manage app config and secrets without rebuilding images |

---

## 1.4 — K8s vs Docker Compose

| Feature | Docker Compose | Kubernetes |
|---------|---------------|-----------|
| Scale | Single host | Multi-host cluster |
| Self-healing | No | Yes |
| Load balancing | Basic | Advanced |
| Rolling updates | No | Yes |
| Production-ready | No | Yes |
| Learning curve | Low | Higher |
| Use case | Dev / small apps | Production / large scale |

---

## 1.5 — Kubernetes in the Real World

Companies using Kubernetes in production:
- Google (runs billions of containers per week)
- Spotify (microservices platform)
- Airbnb (200+ microservices)
- Twitter, Pinterest, GitHub, Lyft, and thousands more

Cloud-managed Kubernetes offerings:
- **EKS** — Amazon Elastic Kubernetes Service
- **GKE** — Google Kubernetes Engine
- **AKS** — Azure Kubernetes Service

---

## Exercise 1.1 — Verify Understanding
Answer these questions before moving on:
1. What happens when a container crashes in plain Docker? In Kubernetes?
2. What is the difference between Docker Compose and Kubernetes?
3. Name 3 features of Kubernetes that Docker alone cannot provide.
4. What does "container orchestration" mean?

## Key Terms
| Term | Definition |
|------|-----------|
| Kubernetes | Container orchestration platform |
| K8s | Short for Kubernetes (K + 8 letters + s) |
| CNCF | Cloud Native Computing Foundation |
| Orchestration | Automated management of containerized workloads |
| EKS/GKE/AKS | Managed Kubernetes services on AWS/GCP/Azure |
