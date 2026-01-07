# Module 9: Network Security

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand the Zero Trust networking model
- Create and apply Network Policies
- Implement "Default Deny" patterns
- Whitelist specific traffic between pods

---

## 📖 Concepts

### The Zero Trust Model

> "Never trust, always verify"

Traditional: "Everything inside the network is trusted"
Zero Trust: "Nothing is trusted by default, verify everything"

```
┌─────────────────────────────────────────────────────────────┐
│                    Zero Trust in OpenShift                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Traditional (Castle & Moat):                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │   All pods talk freely within the "trusted network"    │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                             │
│  Zero Trust (Verify Everything):                            │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Pod A ──X── Pod B (blocked unless explicitly allowed) │ │
│  │  Pod A ──✓── Pod C (allowed by policy)                  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Network Policy Basics

Network Policies are Kubernetes-native firewall rules:

| Component | Purpose |
|-----------|---------|
| **podSelector** | Which pods this policy applies to |
| **policyTypes** | Ingress, Egress, or both |
| **ingress** | Rules for incoming traffic |
| **egress** | Rules for outgoing traffic |

### Policy Types

| Type | What it Controls |
|------|-----------------|
| **Ingress** | Traffic coming INTO pods |
| **Egress** | Traffic going OUT from pods |

### Match Selectors

| Selector | Matches |
|----------|---------|
| `podSelector` | Pods with specific labels |
| `namespaceSelector` | All pods in namespaces with labels |
| `ipBlock` | Specific IP ranges (CIDR) |

---

## 🔬 Lab: Setting Up Test Environment

### Step 1: Create Namespaces

```bash
# Create test namespaces
oc new-project netpol-prod
oc new-project netpol-dev
oc new-project netpol-database

# Label the namespaces (important for policies!)
oc label namespace netpol-prod env=prod
oc label namespace netpol-dev env=dev
oc label namespace netpol-database tier=database
```

### Step 2: Deploy Test Applications

```bash
# In prod namespace - frontend
oc run frontend -n netpol-prod --image=nginx --labels="app=frontend,tier=web"
oc expose pod frontend -n netpol-prod --port=80

# In prod namespace - backend
oc run backend -n netpol-prod --image=nginx --labels="app=backend,tier=api"
oc expose pod backend -n netpol-prod --port=80

# In database namespace - database
oc run database -n netpol-database --image=nginx --labels="app=database,tier=db"
oc expose pod database -n netpol-database --port=80

# In dev namespace - dev app
oc run devapp -n netpol-dev --image=nginx --labels="app=devapp"
oc expose pod devapp -n netpol-dev --port=80

# Wait for pods
oc get pods -n netpol-prod
oc get pods -n netpol-dev
oc get pods -n netpol-database
```

### Step 3: Test Default Connectivity (No Policies)

```bash
# Get pod IPs
FRONTEND_IP=$(oc get pod frontend -n netpol-prod -o jsonpath='{.status.podIP}')
BACKEND_IP=$(oc get pod backend -n netpol-prod -o jsonpath='{.status.podIP}')
DATABASE_IP=$(oc get pod database -n netpol-database -o jsonpath='{.status.podIP}')
DEVAPP_IP=$(oc get pod devapp -n netpol-dev -o jsonpath='{.status.podIP}')

# Test: Frontend → Backend (same namespace)
oc exec frontend -n netpol-prod -- curl -s --max-time 2 $BACKEND_IP
# Should SUCCEED

# Test: Frontend → Database (different namespace)
oc exec frontend -n netpol-prod -- curl -s --max-time 2 $DATABASE_IP
# Should SUCCEED

# Test: DevApp → Database (dev to database)
oc exec devapp -n netpol-dev -- curl -s --max-time 2 $DATABASE_IP
# Should SUCCEED - but we want to block this!
```

---

## 🔬 Lab: Default Deny Policy

### The "Default Deny" Pattern

Block all traffic, then whitelist specific flows.

### Step 1: Create Default Deny for Database Namespace

```yaml
# Save as default-deny-database.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: netpol-database
spec:
  podSelector: {}            # Applies to ALL pods in namespace
  policyTypes:
    - Ingress
    - Egress
  # No ingress/egress rules = deny all
```

```bash
# Apply the policy
oc apply -f default-deny-database.yaml

# Verify policy
oc get networkpolicies -n netpol-database
```

### Step 2: Test - Everything Should Be Blocked

```bash
# Test: Prod Frontend → Database
oc exec frontend -n netpol-prod -- curl -s --max-time 2 $DATABASE_IP
# Should TIMEOUT (blocked!)

# Test: Dev App → Database
oc exec devapp -n netpol-dev -- curl -s --max-time 2 $DATABASE_IP
# Should TIMEOUT (blocked!)
```

---

## 🔬 Lab: Allow Specific Traffic

### Step 1: Allow Only Prod Backend to Access Database

```yaml
# Save as allow-prod-backend.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prod-backend-to-db
  namespace: netpol-database
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              env: prod
          podSelector:
            matchLabels:
              tier: api        # Only backend (api tier)
      ports:
        - protocol: TCP
          port: 80
```

```bash
oc apply -f allow-prod-backend.yaml
```

### Step 2: Allow DNS for Database Pods (They Need Egress)

```yaml
# Save as allow-dns-egress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: netpol-database
spec:
  podSelector: {}          # All pods
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: openshift-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

```bash
oc apply -f allow-dns-egress.yaml
```

### Step 3: Test the Policies

```bash
# From Backend (should WORK)
oc exec backend -n netpol-prod -- curl -s --max-time 2 $DATABASE_IP
# Should SUCCEED ✓

# From Frontend (should FAIL - not api tier)
oc exec frontend -n netpol-prod -- curl -s --max-time 2 $DATABASE_IP
# Should TIMEOUT ✗

# From DevApp (should FAIL - wrong namespace)
oc exec devapp -n netpol-dev -- curl -s --max-time 2 $DATABASE_IP
# Should TIMEOUT ✗
```

---

## 🔬 Lab: Complete Three-Tier Security

### Architecture

```
Internet → Frontend → Backend → Database
           (web)      (api)      (db)
```

### Step 1: Secure the Backend (Allow Only Frontend)

```yaml
# Save as secure-backend.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-frontend-only
  namespace: netpol-prod
spec:
  podSelector:
    matchLabels:
      tier: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              tier: web
      ports:
        - protocol: TCP
          port: 80
```

### Step 2: Allow Frontend to Accept External Traffic

```yaml
# Save as frontend-allow-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-allow-ingress
  namespace: netpol-prod
spec:
  podSelector:
    matchLabels:
      tier: web
  policyTypes:
    - Ingress
  ingress:
    # From OpenShift Ingress (routers)
    - from:
        - namespaceSelector:
            matchLabels:
              network.openshift.io/policy-group: ingress
      ports:
        - protocol: TCP
          port: 80
    # From other pods in same namespace
    - from:
        - podSelector: {}
      ports:
        - protocol: TCP
          port: 80
```

```bash
oc apply -f secure-backend.yaml
oc apply -f frontend-allow-ingress.yaml
```

---

## 📊 Network Policy Patterns

### Pattern 1: Namespace Isolation

```yaml
# Block all inter-namespace traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-from-other-namespaces
spec:
  podSelector: {}
  ingress:
    - from:
        - podSelector: {}   # Only same namespace
```

### Pattern 2: Allow from Specific Namespace

```yaml
# Allow traffic only from monitoring namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring
spec:
  podSelector: {}
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              purpose: monitoring
```

### Pattern 3: CIDR-Based Rules

```yaml
# Allow traffic from specific IP range
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-corporate-network
spec:
  podSelector:
    matchLabels:
      app: api
  ingress:
    - from:
        - ipBlock:
            cidr: 10.0.0.0/8
            except:
              - 10.255.0.0/24   # Block this subnet
```

---

## 🔍 Debugging Network Policies

```bash
# List all policies in namespace
oc get networkpolicies -n <namespace>

# Describe a policy
oc describe networkpolicy <name> -n <namespace>

# Check if pods are selected
oc get pods -n <namespace> -l <label-selector>

# Test connectivity from a debug pod
oc run debug --image=busybox --rm -it -- wget -qO- --timeout=2 <target-ip>
```

---

## 📝 Key Takeaways

1. **Default is allow-all** — Without policies, pods can communicate freely
2. **Default deny first** — Block everything, then whitelist
3. **Labels are critical** — Policies use label selectors
4. **Don't forget DNS** — Pods need egress to DNS
5. **Namespace labels matter** — Cross-namespace policies need namespace labels

---

## 🧪 Challenge Exercise

Create a security setup where:
1. Namespace `secure-app` has a frontend and backend
2. Only frontend can accept traffic from Routes
3. Only backend can receive traffic from frontend
4. Backend can only connect to external API at `api.example.com` (port 443)

<details>
<summary>💡 Solution Outline</summary>

```bash
# Create namespace
oc new-project secure-app
oc label namespace secure-app network.openshift.io/policy-group=secure

# Deploy apps
oc run frontend --image=nginx --labels="tier=frontend"
oc run backend --image=nginx --labels="tier=backend"

# Policy 1: Default deny
cat <<EOF | oc apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
EOF

# Policy 2: Allow frontend from ingress
cat <<EOF | oc apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-ingress
spec:
  podSelector:
    matchLabels:
      tier: frontend
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              network.openshift.io/policy-group: ingress
EOF

# Policy 3: Allow backend from frontend
cat <<EOF | oc apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-from-frontend
spec:
  podSelector:
    matchLabels:
      tier: backend
  ingress:
    - from:
        - podSelector:
            matchLabels:
              tier: frontend
EOF

# Policy 4: Backend egress to specific external API + DNS
cat <<EOF | oc apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-egress
spec:
  podSelector:
    matchLabels:
      tier: backend
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: openshift-dns
      ports:
        - port: 53
          protocol: UDP
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - port: 443
          protocol: TCP
EOF
```

</details>

---

## ➡️ Next Phase

[Phase 4: Storage →](../../Phase-4-Storage/)
