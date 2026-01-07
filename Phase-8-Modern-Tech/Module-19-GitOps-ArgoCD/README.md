# Module 19: OpenShift GitOps (ArgoCD)

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand GitOps principles
- Install and configure OpenShift GitOps
- Create Applications that sync from Git
- Manage cluster configuration through Git

---

## 📖 Concepts

### What is GitOps?

```
┌─────────────────────────────────────────────────────────────┐
│                     GitOps Workflow                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Developer]                                                │
│       │                                                     │
│       │ 1. Commit changes to Git                            │
│       ▼                                                     │
│  ┌───────────────┐                                          │
│  │ Git Repository │  Single source of truth                 │
│  │  (manifests)   │                                          │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ 2. ArgoCD watches for changes                    │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │    ArgoCD     │  Compares Git vs Cluster                 │
│  │  Controller   │                                          │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ 3. Syncs differences                             │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │ OpenShift     │  Cluster state matches Git               │
│  │   Cluster     │                                          │
│  └───────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### GitOps Principles

| Principle | Description |
|-----------|-------------|
| **Declarative** | Describe desired state, not steps |
| **Versioned** | All changes tracked in Git history |
| **Automated** | Changes applied automatically |
| **Auditable** | Git commits = audit trail |

### ArgoCD Components

| Component | Purpose |
|-----------|---------|
| **Application Controller** | Watches Git, syncs to cluster |
| **API Server** | UI and API access |
| **Repo Server** | Clones and renders manifests |
| **Redis** | Caching |
| **Dex** | SSO integration |

---

## 🔬 Lab: Install OpenShift GitOps

### Step 1: Install the Operator

```bash
# Create subscription
cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-gitops-operator
  namespace: openshift-operators
spec:
  channel: latest
  name: openshift-gitops-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

# Wait for installation
oc get csv -n openshift-operators -w
```

### Step 2: Verify Installation

```bash
# Check pods
oc get pods -n openshift-gitops

# Get ArgoCD route
oc get route openshift-gitops-server -n openshift-gitops

# Get admin password
oc extract secret/openshift-gitops-cluster -n openshift-gitops --to=-
```

### Step 3: Access ArgoCD UI

```bash
# Get URL
ARGOCD_URL=$(oc get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}')
echo "https://$ARGOCD_URL"

# Login with:
# Username: admin
# Password: (from extract command above)
```

---

## 🔬 Lab: Create Your First Application

### Step 1: Create a Sample Git Repo

Create a GitHub repo with this structure:
```
my-gitops-repo/
├── app/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── route.yaml
└── README.md
```

**deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gitops-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: gitops-demo
  template:
    metadata:
      labels:
        app: gitops-demo
    spec:
      containers:
      - name: app
        image: nginx
        ports:
        - containerPort: 80
```

**service.yaml:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: gitops-demo
spec:
  selector:
    app: gitops-demo
  ports:
  - port: 80
```

### Step 2: Create ArgoCD Application

```yaml
# Save as argocd-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: gitops-demo
  namespace: openshift-gitops
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR-USER/my-gitops-repo.git
    targetRevision: main
    path: app
  destination:
    server: https://kubernetes.default.svc
    namespace: gitops-demo
  syncPolicy:
    automated:
      prune: true          # Delete resources removed from Git
      selfHeal: true       # Revert manual changes
    syncOptions:
      - CreateNamespace=true
```

```bash
oc apply -f argocd-app.yaml
```

### Step 3: Verify Sync

```bash
# Check application status
oc get applications -n openshift-gitops

# View in ArgoCD UI
# Should show "Synced" and "Healthy"

# Check deployed resources
oc get all -n gitops-demo
```

---

## 🔬 Lab: Cluster Configuration GitOps

### Manage Namespaces via Git

```yaml
# cluster-config/namespaces.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-frontend
  labels:
    team: frontend
---
apiVersion: v1
kind: Namespace
metadata:
  name: team-backend
  labels:
    team: backend
```

### Manage RBAC via Git

```yaml
# cluster-config/rbac.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: frontend-admins
subjects:
- kind: Group
  name: frontend-team
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: admin
  apiGroup: rbac.authorization.k8s.io
```

### Create Cluster Config Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cluster-config
  namespace: openshift-gitops
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR-USER/cluster-config.git
    targetRevision: main
    path: config
  destination:
    server: https://kubernetes.default.svc
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## 🔬 Lab: ApplicationSets

### Deploy to Multiple Environments

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: multi-env-app
  namespace: openshift-gitops
spec:
  generators:
    - list:
        elements:
          - env: dev
            namespace: myapp-dev
            replicas: "1"
          - env: staging
            namespace: myapp-staging
            replicas: "2"
          - env: prod
            namespace: myapp-prod
            replicas: "3"
  template:
    metadata:
      name: 'myapp-{{env}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/YOUR-USER/my-app.git
        targetRevision: main
        path: k8s/overlays/{{env}}
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{namespace}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

---

## 📊 GitOps Patterns

### Pattern 1: App of Apps

```yaml
# apps/root-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: openshift-gitops
spec:
  project: default
  source:
    repoURL: https://github.com/org/apps.git
    path: apps           # Contains more Application manifests
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: openshift-gitops
  syncPolicy:
    automated: {}
```

### Pattern 2: Environment Branches

```
main     →  Production
staging  →  Staging
develop  →  Development

Each branch = different ArgoCD Application
```

### Pattern 3: Kustomize Overlays

```
base/
├── deployment.yaml
├── service.yaml
└── kustomization.yaml
overlays/
├── dev/
│   └── kustomization.yaml   (replicas: 1)
├── staging/
│   └── kustomization.yaml   (replicas: 2)
└── prod/
    └── kustomization.yaml   (replicas: 5)
```

---

## 📝 Key Takeaways

1. **Git is the source of truth** — All changes through Git
2. **ArgoCD syncs continuously** — Cluster matches Git
3. **Self-healing** — Manual changes are reverted
4. **Audit trail** — Git history = change log
5. **ApplicationSets for scale** — Deploy to many environments

---

## 🧪 Challenge Exercise

1. Install OpenShift GitOps
2. Create a Git repo with:
   - A deployment
   - A service
   - A route
3. Create an ArgoCD Application that syncs it
4. Make a change in Git and watch it sync
5. Make a change in the cluster directly and watch ArgoCD revert it

<details>
<summary>💡 Solution Outline</summary>

```bash
# Verify operator installed
oc get csv -n openshift-operators | grep gitops

# Create application
cat <<EOF | oc apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test-app
  namespace: openshift-gitops
spec:
  project: default
  source:
    repoURL: https://github.com/YOU/repo.git
    path: manifests
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: test
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
EOF

# Make change in cluster
oc scale deployment test-deployment --replicas=10 -n test

# Watch ArgoCD UI - it will revert to value in Git
```

</details>

---

## ➡️ Next Module

[Module 20: OpenShift Virtualization →](../Module-20-Virtualization-KubeVirt/)
