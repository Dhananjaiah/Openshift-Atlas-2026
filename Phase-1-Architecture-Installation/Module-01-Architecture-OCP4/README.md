# Module 1: The Architecture of OCP 4

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand OpenShift 4's architecture and key components
- Learn about RHCOS (Red Hat CoreOS) and Ignition
- Understand Control Plane vs Data Plane
- Explore Cluster Operators and system namespaces

---

## 📖 Concepts

### What Makes OpenShift 4 Different?

OpenShift 4 is built on Kubernetes but adds:

| Feature | Kubernetes | OpenShift 4 |
|---------|------------|-------------|
| Node OS | Any Linux | RHCOS (immutable) |
| Installation | Manual/kubeadm | Installer (IPI/UPI) |
| Updates | Manual | Automated via CVO |
| Management | Your problem | Operators handle it |
| Security | DIY | SCCs, built-in |
| Networking | CNI choice | SDN/OVN-Kubernetes |

### The Immutable Infrastructure Philosophy

> "You can't SSH into nodes anymore — and that's a GOOD thing!"

**Traditional Approach:**
```
Admin → SSH → Node → apt-get install → Hope it works
```

**OpenShift 4 Approach:**
```
Admin → MachineConfig → Operator → All nodes updated atomically
```

### RHCOS: Red Hat CoreOS

RHCOS is a minimal, container-optimized OS:
- **Immutable:** Read-only root filesystem
- **Ignition:** Configuration at boot time (like cloud-init on steroids)
- **rpm-ostree:** Atomic OS updates and rollbacks
- **CRI-O:** Container runtime (not Docker!)

### Control Plane Components

```
┌─────────────────────────────────────────────────────────────┐
│                     CONTROL PLANE (Masters)                 │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  API Server │  │    etcd     │  │ Controller Manager  │  │
│  │   (kube)    │  │  (cluster   │  │   (kube + OCP)      │  │
│  │             │  │   state)    │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Scheduler  │  │     CVO     │  │   Cluster Version   │  │
│  │             │  │  (manages   │  │     Operator        │  │
│  │             │  │  operators) │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Cluster Version Operator (CVO)

The CVO is the "operator of operators." It:
- Manages the cluster version
- Installs and updates all platform operators
- Ensures desired state of the entire cluster

### Cluster Operators

Everything is managed by operators:

| Operator | Manages |
|----------|---------|
| `authentication` | OAuth, Identity Providers |
| `console` | Web Console |
| `dns` | CoreDNS |
| `etcd` | etcd cluster |
| `ingress` | Router/Ingress Controller |
| `machine-api` | MachineSets, scaling |
| `monitoring` | Prometheus, Alertmanager |
| `network` | SDN/OVN |
| `storage` | Storage operators |

---

## 🔬 Lab: Exploring the Cluster

### Prerequisites
- CRC running
- Logged in as `kubeadmin`

### Step 1: Examine Cluster Version

```bash
# Get cluster version
oc get clusterversion

# Get detailed info
oc describe clusterversion version
```

**What to look for:**
- `VERSION` shows your OCP version
- `AVAILABLE` should be `True`
- `PROGRESSING` shows if updates are in progress

### Step 2: List All Cluster Operators

```bash
# List all cluster operators
oc get clusteroperators

# Or short form
oc get co
```

**Output columns:**
- `NAME`: Operator name
- `VERSION`: Current version
- `AVAILABLE`: Is it working?
- `PROGRESSING`: Is it updating?
- `DEGRADED`: Is there a problem?

**Healthy pattern:** `True  False  False`

### Step 3: Investigate a Specific Operator

```bash
# Deep dive into the console operator
oc describe clusteroperator console

# Check conditions
oc get co console -o jsonpath='{.status.conditions}' | jq
```

### Step 4: Explore the System Namespaces

```bash
# List all openshift-* namespaces
oc get namespaces | grep openshift

# Count them
oc get namespaces | grep openshift | wc -l
```

**Key system namespaces:**

| Namespace | Purpose |
|-----------|---------|
| `openshift-apiserver` | OpenShift API extensions |
| `openshift-authentication` | OAuth server |
| `openshift-console` | Web console |
| `openshift-dns` | CoreDNS |
| `openshift-etcd` | etcd pods |
| `openshift-ingress` | Router pods |
| `openshift-monitoring` | Prometheus stack |
| `openshift-operators` | OLM operators |

### Step 5: Examine Control Plane Pods

```bash
# API server pods
oc get pods -n openshift-apiserver

# etcd pods
oc get pods -n openshift-etcd

# Controller manager
oc get pods -n openshift-kube-controller-manager
```

### Step 6: Check Node Information

```bash
# Get node details
oc get nodes -o wide

# Describe the node
oc describe node $(oc get nodes -o jsonpath='{.items[0].metadata.name}')
```

**Look for:**
- `OS Image`: Should show RHCOS
- `Container Runtime`: Should show cri-o
- `Kubelet Version`: Kubernetes version

### Step 7: Understanding the Machine Config Operator

```bash
# List machine config pools
oc get machineconfigpools

# List machine configs
oc get machineconfigs

# Check the current rendered config
oc get mcp master -o jsonpath='{.spec.configuration.name}'
```

---

## 📝 Key Takeaways

1. **OpenShift 4 is operator-driven** — Cluster Operators manage everything
2. **RHCOS is immutable** — No traditional SSH administration
3. **CVO manages updates** — Declarative, atomic cluster updates
4. **System namespaces are protected** — `openshift-*` namespaces are managed automatically
5. **Machine Config Operator** — Manages OS configuration across all nodes

---

## 🧪 Challenge Exercise

1. Find which operator is responsible for managing the internal registry
2. List all pods in the `openshift-monitoring` namespace
3. Find the container runtime version being used
4. Identify how many MachineConfigs exist in your cluster

<details>
<summary>💡 Solutions</summary>

```bash
# 1. Registry operator
oc get co image-registry

# 2. Monitoring pods
oc get pods -n openshift-monitoring

# 3. Container runtime
oc get nodes -o jsonpath='{.items[0].status.nodeInfo.containerRuntimeVersion}'

# 4. MachineConfig count
oc get mc --no-headers | wc -l
```

</details>

---

## ➡️ Next Module

[Module 2: Installation Scenarios →](../Module-02-Installation-Scenarios/)
