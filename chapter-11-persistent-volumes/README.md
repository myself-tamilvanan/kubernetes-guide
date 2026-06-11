# Chapter 11 — Persisting Data in Kubernetes
**TechWorld with Nana timestamp:** 2:38:07 – 2:58:38

## Learning Objectives
- Understand K8s storage abstractions
- Create PersistentVolumes (PV) and PersistentVolumeClaims (PVC)
- Use StorageClass for dynamic provisioning
- Mount ConfigMap and Secret as volumes

---

## 11.1 — The Problem

Pods are ephemeral — when a pod is deleted, all data inside is LOST.
For databases and stateful apps, we need storage that outlives pods.

---

## 11.2 — Storage Architecture

```
+----------------------+
|  PersistentVolume    |  <- Actual storage resource (admin creates this)
|  (PV)               |     (NFS, AWS EBS, GCE PD, local disk, etc.)
+----------------------+
          ^
          | bound to
+----------------------+
|  PersistentVolume    |  <- Storage request (developer creates this)
|  Claim (PVC)         |     "I need 5Gi with ReadWriteOnce"
+----------------------+
          ^
          | mounted in
+----------------------+
|  Pod                 |
|  volumes:            |
|    - name: storage   |
|      persistentVolumeClaim:|
|        claimName: my-pvc|
+----------------------+
```

---

## 11.3 — PersistentVolume (PV)

Cluster-wide storage resource, created by the admin:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-local
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce       # RWO: one node R/W
    # - ReadOnlyMany      # ROX: many nodes read
    # - ReadWriteMany     # RWX: many nodes R/W
  persistentVolumeReclaimPolicy: Retain  # or Delete, Recycle
  storageClassName: manual
  hostPath:
    path: /data/pv-local  # Only for local dev/minikube!
```

---

## 11.4 — PersistentVolumeClaim (PVC)

Request for storage by a developer:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: manual
```

---

## 11.5 — StorageClass (Dynamic Provisioning)

StorageClass auto-provisions PVs on demand — no manual PV creation needed.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/aws-ebs     # or gce-pd, azure-disk, etc.
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

Then PVC just references the class:
```yaml
spec:
  storageClassName: fast
  resources:
    requests:
      storage: 10Gi
```

---

## Exercise 11.1 — MySQL with Persistent Volume
```bash
cd chapter-11-persistent-volumes/manifests
kubectl apply -f .

# Verify
kubectl get pv
kubectl get pvc
kubectl get pods

# Connect to MySQL
kubectl exec -it $(kubectl get pod -l app=mysql -o name) -- mysql -u root -prootpass

# Create data
CREATE DATABASE testdb;
USE testdb;
CREATE TABLE items (id INT, name VARCHAR(50));
INSERT INTO items VALUES (1, 'hello');
EXIT;

# Delete pod — data should survive!
kubectl delete pod -l app=mysql
kubectl get pods -w    # Wait for restart

# Reconnect and verify data
kubectl exec -it $(kubectl get pod -l app=mysql -o name) -- mysql -u root -prootpass testdb -e "SELECT * FROM items;"

kubectl delete -f .
```
