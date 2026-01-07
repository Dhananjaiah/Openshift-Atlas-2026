# Module 11: Storage Operations

## 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Expand PVCs without downtime
- Understand VolumeSnapshots for backups
- Learn volume cloning
- Know disaster recovery best practices

---

## 📖 Concepts

### Storage Operations Overview

| Operation | Purpose | Downtime? |
|-----------|---------|-----------|
| **Expand** | Grow a PVC | Usually no |
| **Snapshot** | Point-in-time backup | No |
| **Clone** | Copy a volume | No |
| **Restore** | Create PVC from snapshot | N/A |

---

## 📋 Expanding PVCs

### Prerequisites

1. StorageClass must have `allowVolumeExpansion: true`
2. CSI driver must support expansion
3. For file systems: most support online expansion
4. For block: depends on CSI driver

### Expansion Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    PVC Expansion Flow                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Edit PVC spec.resources.requests.storage               │
│           │                                                 │
│           ▼                                                 │
│  2. CSI driver expands the underlying volume                │
│           │                                                 │
│           ▼                                                 │
│  3. (If file system) kubelet expands FS when pod uses it    │
│           │                                                 │
│           ▼                                                 │
│  4. PVC status.capacity reflects new size                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Expand a PVC (Example)

```bash
# Check current size
oc get pvc my-storage -o jsonpath='{.spec.resources.requests.storage}'

# Expand to 5Gi
oc patch pvc my-storage --type merge --patch '{"spec":{"resources":{"requests":{"storage":"5Gi"}}}}'

# Watch expansion
oc get pvc my-storage -w

# Check new size
oc get pvc my-storage -o jsonpath='{.status.capacity.storage}'
```

### YAML for Expansion

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-storage
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi  # Changed from 1Gi to 5Gi
```

> **Important:** You can only INCREASE size, never decrease!

---

## 📸 VolumeSnapshots

### What is a VolumeSnapshot?

A point-in-time copy of a PVC. Think of it as a "save point" for your data.

```
┌─────────────────────────────────────────────────────────────┐
│                   VolumeSnapshot Flow                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [PVC: my-database-pvc]                                     │
│        │                                                    │
│        │ Create snapshot                                    │
│        ▼                                                    │
│  [VolumeSnapshot: my-db-snapshot-2024-01-05]               │
│        │                                                    │
│        │ Later...restore if needed                          │
│        ▼                                                    │
│  [New PVC: restored-database-pvc]                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### VolumeSnapshotClass

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: csi-aws-snapclass
driver: ebs.csi.aws.com
deletionPolicy: Delete        # or Retain
parameters:
  # Driver-specific parameters
```

### Create a VolumeSnapshot

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: my-db-snapshot
  namespace: production
spec:
  volumeSnapshotClassName: csi-aws-snapclass
  source:
    persistentVolumeClaimName: my-database-pvc
```

```bash
# Create snapshot
oc apply -f snapshot.yaml

# Check status
oc get volumesnapshot my-db-snapshot

# Detailed info
oc describe volumesnapshot my-db-snapshot
```

### Restore from VolumeSnapshot

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: restored-database-pvc
spec:
  storageClassName: ebs-gp3
  dataSource:
    name: my-db-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi  # Must be >= original size
```

---

## 🔄 Volume Cloning

### What is a Clone?

A copy of an existing PVC to a new PVC. Unlike snapshots, clones are immediately usable.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: cloned-database-pvc
spec:
  storageClassName: ebs-gp3
  dataSource:
    name: original-database-pvc
    kind: PersistentVolumeClaim
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

### Clone vs Snapshot

| Feature | Clone | Snapshot |
|---------|-------|----------|
| **Use case** | Create copy for testing | Backup/point-in-time |
| **Storage used** | Full copy | Incremental (often) |
| **Immediate use** | Yes | Need to restore |
| **Independent** | Fully | Depends on original (sometimes) |

---

## 🔐 Backup Best Practices

### Application-Consistent Backups

For databases, you need application-aware snapshots:

```
┌─────────────────────────────────────────────────────────────┐
│             Application-Consistent Snapshot                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Quiesce application (flush writes)                      │
│     └── MySQL: FLUSH TABLES WITH READ LOCK                  │
│     └── PostgreSQL: pg_start_backup()                       │
│                                                             │
│  2. Create VolumeSnapshot                                   │
│                                                             │
│  3. Unquiesce application                                   │
│     └── MySQL: UNLOCK TABLES                                │
│     └── PostgreSQL: pg_stop_backup()                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### OADP: OpenShift API for Data Protection

For enterprise backups, use OADP (Velero-based):

```yaml
# Backup a namespace
apiVersion: velero.io/v1
kind: Backup
metadata:
  name: production-backup
  namespace: openshift-adp
spec:
  includedNamespaces:
    - production
  storageLocation: default
  volumeSnapshotLocations:
    - default
  ttl: 720h          # Retain for 30 days
```

### Disaster Recovery Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                 DR Recovery Workflow                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Restore PVC from snapshot                               │
│           │                                                 │
│           ▼                                                 │
│  2. Verify data integrity                                   │
│           │                                                 │
│           ▼                                                 │
│  3. Point application to new PVC                            │
│           │                                                 │
│           ▼                                                 │
│  4. Test application functionality                          │
│           │                                                 │
│           ▼                                                 │
│  5. Update DNS/routes if needed                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚠️ Common Issues & Solutions

### Issue: PVC Expansion Stuck

```bash
# Check events
oc describe pvc my-pvc | grep -A5 Events

# Possible causes:
# - Pod still using old filesystem
# - CSI driver doesn't support online expansion
# - StorageClass doesn't allow expansion

# Solution: Delete/recreate pod using the PVC
oc delete pod <pod-using-pvc>
```

### Issue: Snapshot Failed

```bash
# Check snapshot status
oc describe volumesnapshot my-snapshot

# Look for:
# - VolumeSnapshotClass exists
# - CSI driver supports snapshots
# - Source PVC exists and is bound
```

### Issue: "Volume is full"

```bash
# Check current usage
oc exec <pod> -- df -h /data

# Expand the PVC
oc patch pvc <name> --type merge --patch '{"spec":{"resources":{"requests":{"storage":"NEW_SIZE"}}}}'

# May need to restart pod for FS expansion
```

---

## 📊 Storage Monitoring

### Key Metrics

```bash
# PVC capacity vs requested
oc get pvc -o custom-columns=\
'NAME:.metadata.name,REQUESTED:.spec.resources.requests.storage,CAPACITY:.status.capacity.storage'

# Volume usage (if kubelet metrics available)
# Or from inside pod:
oc exec <pod> -- df -h /mount/path
```

### Alerts to Configure

| Alert | Condition | Action |
|-------|-----------|--------|
| `PVCNearlyFull` | Usage > 80% | Expand or cleanup |
| `PVCFull` | Usage > 95% | Immediate action |
| `SnapshotFailed` | Snapshot error | Check CSI/config |

---

## 📝 Key Takeaways

1. **PVC expansion is easy** — Just increase `spec.resources.requests.storage`
2. **Snapshots are for backups** — Point-in-time recovery
3. **Clones are for copies** — Testing, dev environments
4. **Use OADP for enterprise** — Full namespace backup/restore
5. **Monitor storage usage** — Prevent full disk disasters

---

## 🧪 Challenge: Design a Backup Strategy

Design a backup strategy for a PostgreSQL database:

1. How often would you take snapshots?
2. How long would you retain them?
3. How would you ensure consistency?
4. What's your recovery time objective (RTO)?

<details>
<summary>💡 Sample Strategy</summary>

```yaml
# PostgreSQL Backup Strategy

# 1. Frequency
- Hourly WAL archiving (incremental)
- Daily full snapshots at 2 AM UTC
- Weekly full backup (OADP) on Sundays

# 2. Retention
- Hourly WAL: 24 hours
- Daily snapshots: 7 days
- Weekly OADP backups: 30 days

# 3. Consistency
- Use pg_start_backup() before snapshot
- WAL archiving for point-in-time recovery
- Test restores monthly

# 4. RTO Target
- Database restore: < 15 minutes
- Full namespace restore: < 1 hour

# VolumeSnapshot schedule (via CronJob)
apiVersion: batch/v1
kind: CronJob
metadata:
  name: postgres-snapshot
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: snapshot
              image: bitnami/kubectl
              command:
                - /bin/sh
                - -c
                - |
                  cat <<EOF | kubectl apply -f -
                  apiVersion: snapshot.storage.k8s.io/v1
                  kind: VolumeSnapshot
                  metadata:
                    name: postgres-$(date +%Y%m%d-%H%M)
                  spec:
                    source:
                      persistentVolumeClaimName: postgres-data
                  EOF
          restartPolicy: OnFailure
```

</details>

---

## ➡️ Next Phase

[Phase 5: Security & Access Control →](../../Phase-5-Security-Access-Control/)
