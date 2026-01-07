# Module 10: CSI & Dynamic Provisioning

## 🔬 LAB + 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Understand the Container Storage Interface (CSI)
- Learn about StorageClasses and dynamic provisioning
- Create and use PersistentVolumeClaims
- Know different storage backends (cloud vs on-prem)

---

## 📖 Concepts

### The Storage Stack

```
┌─────────────────────────────────────────────────────────────┐
│                   OpenShift Storage Stack                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Application / Pod]                                        │
│        │                                                    │
│        │ volumeMounts: /data                                │
│        ▼                                                    │
│  ┌───────────────┐                                          │
│  │     PVC       │  "I need 10Gi of fast storage"           │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ Bound to                                         │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │      PV       │  Actual disk resource                    │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ Provisioned by CSI                               │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │ StorageClass  │  "gp3", "premium-ssd", etc.              │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ Uses CSI Driver                                  │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │  CSI Driver   │  AWS EBS, Azure Disk, NFS, etc.          │
│  └───────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### CSI: Container Storage Interface

CSI is a standard that allows any storage vendor to integrate with Kubernetes.

| CSI Driver | Platform | Type |
|------------|----------|------|
| `ebs.csi.aws.com` | AWS | Block |
| `disk.csi.azure.com` | Azure | Block |
| `pd.csi.storage.gke.io` | GCP | Block |
| `csi.trident.netapp.io` | NetApp | Block/File |
| `csi.vsphere.vmware.com` | vSphere | Block |
| `openshift-storage.ceph.rook.io` | ODF (Ceph) | Block/File/Object |

### StorageClass

StorageClasses define types of storage available:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com        # CSI driver
parameters:
  type: gp3                          # AWS volume type
  iops: "5000"
  throughput: "250"
reclaimPolicy: Delete               # What happens when PVC deleted
allowVolumeExpansion: true          # Can we resize?
volumeBindingMode: WaitForFirstConsumer  # When to bind
```

### Key StorageClass Parameters

| Parameter | Values | Meaning |
|-----------|--------|---------|
| `reclaimPolicy` | Delete / Retain | Delete PV with PVC, or keep it |
| `allowVolumeExpansion` | true / false | Can PVCs be resized |
| `volumeBindingMode` | Immediate / WaitForFirstConsumer | When to create the disk |

### Access Modes

| Mode | Short | Meaning | Use Case |
|------|-------|---------|----------|
| ReadWriteOnce | RWO | Single node read/write | Databases |
| ReadOnlyMany | ROX | Multi-node read-only | Static content |
| ReadWriteMany | RWX | Multi-node read/write | Shared files |

> **Note:** Block storage (EBS, Azure Disk) = RWO only. File storage (NFS, EFS) = RWX.

---

## 🔬 Lab: Working with Storage on CRC

CRC uses a simple hostpath provisioner for storage.

### Step 1: Check StorageClasses

```bash
# List storage classes
oc get storageclasses

# View default storage class
oc get sc -o=custom-columns='NAME:.metadata.name,DEFAULT:.metadata.annotations.storageclass\.kubernetes\.io/is-default-class'

# Describe the default
oc describe storageclass $(oc get sc -o jsonpath='{.items[0].metadata.name}')
```

### Step 2: Create a PVC

```yaml
# Save as my-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-storage
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  # storageClassName: crc-csi-hostpath  # Optional, uses default if omitted
```

```bash
# Create PVC
oc apply -f my-pvc.yaml -n default

# Check status
oc get pvc my-storage

# View details
oc describe pvc my-storage
```

### Step 3: Use PVC in a Pod

```yaml
# Save as pod-with-pvc.yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-demo
spec:
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: my-storage
```

```bash
# Create pod
oc apply -f pod-with-pvc.yaml

# Verify mount
oc exec storage-demo -- df -h /data

# Write data
oc exec storage-demo -- sh -c 'echo "Hello Storage" > /data/test.txt'

# Read data
oc exec storage-demo -- cat /data/test.txt
```

### Step 4: Verify Persistence

```bash
# Delete the pod
oc delete pod storage-demo

# Recreate
oc apply -f pod-with-pvc.yaml

# Check data persisted
oc exec storage-demo -- cat /data/test.txt
# Should show "Hello Storage"
```

---

## 🔬 Lab: Create a Custom StorageClass

```yaml
# Save as custom-sc.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: slow-storage
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: hostpath.csi.k8s.io    # CRC's provisioner
reclaimPolicy: Retain               # Keep PV after PVC deletion
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

```bash
# Create StorageClass
oc apply -f custom-sc.yaml

# List storage classes
oc get sc

# Create PVC using this class
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: slow-pvc
spec:
  storageClassName: slow-storage
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
EOF

# Check PVC
oc get pvc slow-pvc
```

---

## 📖 Enterprise Storage (Theory)

### AWS EBS StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3-encrypted
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "5000"
  throughput: "250"
  encrypted: "true"
  kmsKeyId: arn:aws:kms:us-east-1:123456789:key/abc123
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### Azure Disk StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-premium-ssd
provisioner: disk.csi.azure.com
parameters:
  skuName: Premium_LRS
  cachingMode: ReadOnly
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### NetApp Trident StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: netapp-gold
provisioner: csi.trident.netapp.io
parameters:
  backendType: ontap-san
  storagePools: "backend1:aggr1"
  snapshotPolicy: "default"
  snapshotReserve: "10"
reclaimPolicy: Retain
allowVolumeExpansion: true
```

### Why Not NFS?

| NFS | CSI Block Storage |
|-----|-------------------|
| Easy to set up | Requires driver |
| RWX support | Usually RWO only |
| Slower (network) | Faster (local attach) |
| Single point of failure | Cloud-managed, replicated |
| Hard to secure | Encrypted at rest |

**Bottom line:** Use CSI for production, NFS for dev/test or legacy needs.

---

## 📊 Storage Decision Tree

```
┌─────────────────────────────────────────────────────────────┐
│                  Which Storage Type?                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Need shared access (RWX)?                                  │
│        │                                                    │
│        ├── Yes → EFS (AWS) / Azure Files / NFS / ODF       │
│        │                                                    │
│        └── No (RWO is fine)                                 │
│                │                                            │
│                ├── Database/High IOPS?                      │
│                │       │                                    │
│                │       └── SSD: gp3/io2 (AWS), Premium (AZ)  │
│                │                                            │
│                └── General/Logs?                            │
│                        │                                    │
│                        └── Standard: gp3 (AWS), Standard (AZ)│
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Key Takeaways

1. **CSI is the standard** — All modern storage uses CSI drivers
2. **StorageClasses define storage types** — Fast SSD, cheap HDD, encrypted, etc.
3. **Dynamic provisioning is automatic** — Just create a PVC
4. **ReclaimPolicy matters** — Delete for dev, Retain for prod
5. **Block vs File** — RWO for block, RWX for file storage

---

## 🧪 Challenge Exercise

1. Create a StorageClass called `database-storage` with `reclaimPolicy: Retain`
2. Create a 2Gi PVC using this class
3. Deploy a MySQL pod that uses this PVC
4. Verify data persistence

<details>
<summary>💡 Solution</summary>

```bash
# StorageClass
cat <<EOF | oc apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: database-storage
provisioner: hostpath.csi.k8s.io
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
EOF

# PVC
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-data
spec:
  storageClassName: database-storage
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
EOF

# MySQL Pod
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: mysql
spec:
  containers:
    - name: mysql
      image: mysql:8.0
      env:
        - name: MYSQL_ROOT_PASSWORD
          value: rootpass
      ports:
        - containerPort: 3306
      volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: mysql-data
EOF
```

</details>

---

## ➡️ Next Module

[Module 11: Storage Operations →](../Module-11-Storage-Operations/)
