# Module 18: Resource Constraints

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Implement ResourceQuotas for capacity management
- Use LimitRanges for default resource limits
- Create T-Shirt sizing models
- Control costs through resource governance

---

## 📖 Concepts

### Resource Management Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│              Resource Control Hierarchy                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Cluster Level                                         │  │
│  │ └── ClusterResourceQuota (group of projects)          │  │
│  └───────────────────────────────────────────────────────┘  │
│                          │                                  │
│                          ▼                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Project Level                                         │  │
│  │ ├── ResourceQuota (total project limits)              │  │
│  │ └── LimitRange (per-container defaults/limits)        │  │
│  └───────────────────────────────────────────────────────┘  │
│                          │                                  │
│                          ▼                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Pod Level                                             │  │
│  │ └── Container requests/limits                         │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Requests vs Limits

| Type | Purpose | Scheduling | Enforcement |
|------|---------|------------|-------------|
| **Requests** | Guaranteed resources | Used for scheduling | Guaranteed minimum |
| **Limits** | Maximum allowed | Not used | Hard cap (OOMKilled if exceeded) |

### ResourceQuota vs LimitRange

| Resource | Scope | Controls |
|----------|-------|----------|
| **ResourceQuota** | Entire project | Total CPU, memory, object counts |
| **LimitRange** | Per pod/container | Defaults, min/max per container |

---

## 🔬 Lab: Create ResourceQuota

### Step 1: Create Test Project

```bash
oc new-project quota-demo
```

### Step 2: Apply ResourceQuota

```yaml
# Save as resource-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: project-quota
  namespace: quota-demo
spec:
  hard:
    # Compute resources
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    
    # Object counts
    pods: "20"
    services: "10"
    secrets: "20"
    configmaps: "20"
    persistentvolumeclaims: "5"
    
    # Storage
    requests.storage: 20Gi
```

```bash
# Apply
oc apply -f resource-quota.yaml

# Check quota
oc get resourcequota project-quota

# Detailed view
oc describe resourcequota project-quota
```

### Step 3: Test Quota Enforcement

```bash
# Try creating pods without resource specs (will fail if LimitRange not set)
oc run test --image=nginx

# Create pod with resources
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: quota-test
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        cpu: 500m
        memory: 256Mi
      limits:
        cpu: 1
        memory: 512Mi
EOF

# Check quota usage now
oc describe resourcequota project-quota
```

---

## 🔬 Lab: Create LimitRange

### Default Limits for Containers

```yaml
# Save as limit-range.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: quota-demo
spec:
  limits:
    - type: Container
      default:           # Default limits
        cpu: 500m
        memory: 256Mi
      defaultRequest:    # Default requests
        cpu: 100m
        memory: 128Mi
      min:               # Minimum allowed
        cpu: 50m
        memory: 64Mi
      max:               # Maximum allowed
        cpu: 2
        memory: 2Gi
      
    - type: Pod
      max:
        cpu: 4
        memory: 4Gi
      
    - type: PersistentVolumeClaim
      min:
        storage: 1Gi
      max:
        storage: 10Gi
```

```bash
# Apply
oc apply -f limit-range.yaml

# Check
oc describe limitrange default-limits
```

### Step 2: Test Default Application

```bash
# Create pod without resource specs
oc run auto-limit --image=nginx

# Check applied defaults
oc get pod auto-limit -o yaml | grep -A10 resources
# Should show defaults from LimitRange
```

---

## 🔬 Lab: T-Shirt Sizing Model

### Create Small, Medium, Large Templates

```yaml
# Save as tshirt-limits.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: tshirt-sizing
  namespace: quota-demo
spec:
  limits:
    - type: Container
      # Small tier (default)
      default:
        cpu: 200m
        memory: 256Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      
      # Enforce maximums
      max:
        cpu: 4
        memory: 8Gi
      min:
        cpu: 50m
        memory: 64Mi
```

### Create Deployment with Sizes

```yaml
# Small deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-small
  labels:
    size: small
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
      size: small
  template:
    metadata:
      labels:
        app: myapp
        size: small
    spec:
      containers:
      - name: app
        image: nginx
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
---
# Medium deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-medium
  labels:
    size: medium
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
      size: medium
  template:
    metadata:
      labels:
        app: myapp
        size: medium
    spec:
      containers:
      - name: app
        image: nginx
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1
            memory: 1Gi
---
# Large deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-large
  labels:
    size: large
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
      size: large
  template:
    metadata:
      labels:
        app: myapp
        size: large
    spec:
      containers:
      - name: app
        image: nginx
        resources:
          requests:
            cpu: 2
            memory: 2Gi
          limits:
            cpu: 4
            memory: 4Gi
```

---

## 🔬 Lab: ClusterResourceQuota

### Quota Across Multiple Projects

```yaml
# Save as cluster-quota.yaml
apiVersion: quota.openshift.io/v1
kind: ClusterResourceQuota
metadata:
  name: team-finance-quota
spec:
  quota:
    hard:
      requests.cpu: "20"
      requests.memory: 40Gi
      limits.cpu: "40"
      limits.memory: 80Gi
      pods: "100"
  selector:
    labels:
      matchLabels:
        team: finance       # All projects with team=finance label
```

```bash
# Apply
oc apply -f cluster-quota.yaml

# Label a project
oc label namespace project1 team=finance
oc label namespace project2 team=finance

# Check cluster quota
oc describe clusterresourcequota team-finance-quota
```

---

## 📊 Quota Best Practices

### Recommended Quotas by Environment

| Environment | CPU Req | Memory Req | Pods | PVCs |
|-------------|---------|------------|------|------|
| **Dev** | 4 cores | 8Gi | 50 | 5 |
| **Test** | 8 cores | 16Gi | 100 | 10 |
| **Prod** | 32 cores | 64Gi | 200 | 20 |

### Cost Control Formula

```
Monthly Cost ≈ (CPU_limits × $X) + (Memory_limits × $Y) + (Storage × $Z)

Example:
- limits.cpu: 10     → 10 × $50  = $500
- limits.memory: 20Gi → 20 × $10 = $200
- storage: 100Gi     → 100 × $0.10 = $10
Total: ~$710/month per project
```

### Monitoring Quota Usage

```bash
# Quick status
oc get resourcequota -A

# Detailed usage
oc describe resourcequota -n <namespace>

# Prometheus query for quota
kube_resourcequota{type="used"} / kube_resourcequota{type="hard"}
```

---

## 📝 Key Takeaways

1. **ResourceQuota = project total** — Cap overall consumption
2. **LimitRange = per-pod defaults** — Ensure every container has limits
3. **Requests for scheduling** — Must fit on nodes
4. **Limits for enforcement** — Hard cap, OOMKilled if exceeded
5. **T-Shirt sizing simplifies** — Small/Medium/Large instead of guessing

---

## 🧪 Challenge Exercise

Design quota/limits for a multi-tenant platform:
- 3 teams: Dev, QA, Prod
- Dev gets 25% of resources
- QA gets 25%
- Prod gets 50%
- Total cluster: 100 CPU, 200Gi memory

<details>
<summary>💡 Solution</summary>

```yaml
# Dev quota (25%)
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: team-dev
spec:
  hard:
    requests.cpu: "25"
    requests.memory: 50Gi
    limits.cpu: "50"
    limits.memory: 100Gi
---
# QA quota (25%)
apiVersion: v1
kind: ResourceQuota
metadata:
  name: qa-quota
  namespace: team-qa
spec:
  hard:
    requests.cpu: "25"
    requests.memory: 50Gi
    limits.cpu: "50"
    limits.memory: 100Gi
---
# Prod quota (50%)
apiVersion: v1
kind: ResourceQuota
metadata:
  name: prod-quota
  namespace: team-prod
spec:
  hard:
    requests.cpu: "50"
    requests.memory: 100Gi
    limits.cpu: "100"
    limits.memory: 200Gi
```

</details>

---

## ➡️ Next Phase

[Phase 8: Modern Tech →](../../Phase-8-Modern-Tech/)
