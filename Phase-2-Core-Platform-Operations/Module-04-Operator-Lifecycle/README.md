# Module 4: The Operator Lifecycle Manager (OLM)

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand what Operators are and why they matter
- Learn OLM components: Subscription, InstallPlan, CSV
- Install operators from OperatorHub
- Troubleshoot operator installation issues

---

## 📖 Concepts

### What is an Operator?

An Operator is a Kubernetes controller that:
- Understands the application it manages
- Automates Day 2 operations (upgrades, backups, scaling)
- Extends Kubernetes with Custom Resource Definitions (CRDs)

```
┌─────────────────────────────────────────────────────────────┐
│                     Operator Pattern                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    [Custom Resource]                                        │
│          │                                                  │
│          │  "I want a PostgreSQL database"                  │
│          ▼                                                  │
│    ┌───────────────┐                                        │
│    │   Operator    │  Watches for changes                   │
│    │  Controller   │  Knows HOW to create PostgreSQL        │
│    └───────────────┘                                        │
│          │                                                  │
│          │  "I'll create the pods, services, PVCs..."       │
│          ▼                                                  │
│    [PostgreSQL Running]                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### OLM: Operator Lifecycle Manager

OLM manages operators themselves:

| Component | Purpose |
|-----------|---------|
| **CatalogSource** | Where to find operators (like apt repos) |
| **Subscription** | "I want this operator" |
| **InstallPlan** | "Here's what will be installed" |
| **ClusterServiceVersion (CSV)** | The operator version itself |

### The OLM Flow

```
┌─────────────────────────────────────────────────────────────┐
│                      OLM Installation Flow                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. CatalogSource                                           │
│     └── Contains available operators                        │
│              │                                              │
│              ▼                                              │
│  2. Subscription                                            │
│     └── "Subscribe me to Postgres Operator"                 │
│              │                                              │
│              ▼                                              │
│  3. InstallPlan                                             │
│     └── "I need to install these CRDs, these RBAC..."       │
│              │                                              │
│              ▼ (Manual or Automatic approval)               │
│  4. ClusterServiceVersion (CSV)                             │
│     └── The running operator deployment                     │
│              │                                              │
│              ▼                                              │
│  5. Operator Running!                                       │
│     └── Now you can create Custom Resources                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Manual vs Automatic Approval

| Mode | Behavior | Use Case |
|------|----------|----------|
| **Automatic** | InstallPlans auto-approved | Dev/Test environments |
| **Manual** | You must approve each update | Production environments |

---

## 🔬 Lab: Installing Web Terminal Operator

### Step 1: View Available CatalogSources

```bash
# List catalog sources
oc get catalogsources -n openshift-marketplace

# Expected output:
# NAME                  DISPLAY               TYPE   PUBLISHER   AGE
# certified-operators   Certified Operators   grpc   Red Hat     ...
# community-operators   Community Operators   grpc   Red Hat     ...
# redhat-marketplace    Red Hat Marketplace   grpc   Red Hat     ...
# redhat-operators      Red Hat Operators     grpc   Red Hat     ...
```

### Step 2: Browse OperatorHub (Web Console)

```bash
# Open the console
crc console

# Navigate: Operators → OperatorHub
# Search for "Web Terminal"
```

### Step 3: Install via CLI

```yaml
# Save as web-terminal-subscription.yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: web-terminal
  namespace: openshift-operators
spec:
  channel: fast
  name: web-terminal
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
```

```bash
# Apply the subscription
oc apply -f web-terminal-subscription.yaml

# Watch installation progress
oc get csv -n openshift-operators -w
```

### Step 4: Verify Installation

```bash
# Check the CSV status
oc get csv -n openshift-operators

# Expected: web-terminal.vX.X.X   Succeeded

# Check the operator pod
oc get pods -n openshift-operators | grep web-terminal

# Check new CRDs created
oc get crds | grep devworkspace
```

### Step 5: Use the Web Terminal

1. Open the OpenShift Console
2. Click the terminal icon (>_) in the top menu
3. A terminal session opens in your browser!

---

## 🔬 Lab: Troubleshooting a Failed CSV

Sometimes operators fail to install. Let's learn how to debug.

### Common CSV States

| State | Meaning |
|-------|---------|
| `Pending` | Waiting for dependencies |
| `InstallReady` | Ready to install |
| `Installing` | Installation in progress |
| `Succeeded` | 🎉 Working! |
| `Failed` | ❌ Something went wrong |

### Step 1: Find Failed Operators

```bash
# List all CSVs across namespaces
oc get csv --all-namespaces

# Filter for problems
oc get csv --all-namespaces | grep -v Succeeded
```

### Step 2: Investigate a Problematic CSV

```bash
# Describe the CSV
oc describe csv <csv-name> -n <namespace>

# Look for:
# - Conditions section
# - Events at the bottom
# - "Reason" and "Message" fields
```

### Step 3: Check InstallPlan

```bash
# List install plans
oc get installplans -n openshift-operators

# Describe a pending plan
oc describe installplan <plan-name> -n openshift-operators

# If manual approval needed:
oc patch installplan <plan-name> -n openshift-operators \
  --type merge --patch '{"spec":{"approved":true}}'
```

### Step 4: Check Operator Pod Logs

```bash
# Find operator pods
oc get pods -n openshift-operators

# Check logs
oc logs <operator-pod> -n openshift-operators
```

### Common Issues & Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Missing CRDs** | CSV stuck in Pending | Check if required operators are installed |
| **RBAC issues** | Pod can't access resources | Check ServiceAccount permissions |
| **Image pull error** | Pod in ImagePullBackOff | Check pull secret, registry access |
| **Resource limits** | Pod OOMKilled | Increase memory limits |

---

## 🔬 Lab: Managing Subscriptions

### View Current Subscriptions

```bash
# List all subscriptions
oc get subscriptions --all-namespaces

# Check a specific subscription
oc describe subscription web-terminal -n openshift-operators
```

### Change Update Approval Mode

```bash
# Switch to manual approval
oc patch subscription web-terminal -n openshift-operators \
  --type merge --patch '{"spec":{"installPlanApproval":"Manual"}}'
```

### Pin to Specific Version

```bash
# Get available channels
oc get packagemanifest web-terminal -o jsonpath='{.status.channels[*].name}'

# Update subscription to specific channel
oc patch subscription web-terminal -n openshift-operators \
  --type merge --patch '{"spec":{"channel":"fast"}}'
```

### Uninstall an Operator

```bash
# Delete the subscription first
oc delete subscription web-terminal -n openshift-operators

# Delete the CSV
oc delete csv web-terminal.vX.X.X -n openshift-operators

# Optionally: Clean up CRDs (careful!)
# oc delete crd devworkspaces.workspace.devfile.io
```

---

## 📝 Key Takeaways

1. **Operators are controllers** — They manage complex applications as code
2. **OLM manages operators** — Subscription → InstallPlan → CSV
3. **Manual approval for prod** — Control when operators update
4. **CSVs show status** — Check CSV state for installation progress
5. **Check logs when stuck** — Operator pods log helpful errors

---

## 🧪 Challenge Exercise

1. Install the "Grafana Operator" from Community Operators
2. Set it to Manual approval mode
3. Check what CRDs it creates
4. Find the operator pod and view its logs

<details>
<summary>💡 Solution</summary>

```bash
# Create subscription with manual approval
cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: grafana-operator
  namespace: openshift-operators
spec:
  channel: v5
  name: grafana-operator
  source: community-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Manual
EOF

# Find and approve the install plan
oc get installplan -n openshift-operators
oc patch installplan <plan-name> -n openshift-operators \
  --type merge --patch '{"spec":{"approved":true}}'

# Check CRDs
oc get crds | grep grafana

# Get operator logs
oc logs -l app.kubernetes.io/name=grafana-operator -n openshift-operators
```

</details>

---

## ➡️ Next Module

[Module 5: Cluster Updates & Versioning →](../Module-05-Cluster-Updates/)
