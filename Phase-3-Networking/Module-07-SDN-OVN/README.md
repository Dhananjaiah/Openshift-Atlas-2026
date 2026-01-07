# Module 7: The Software Defined Network (SDN vs OVN)

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand OpenShift networking architecture
- Compare OpenShift SDN vs OVN-Kubernetes
- Debug pod-to-pod communication
- Use network diagnostics tools

---

## 📖 Concepts

### OpenShift Networking Overview

```
┌─────────────────────────────────────────────────────────────┐
│                 OpenShift Network Stack                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [External Traffic]                                         │
│        │                                                    │
│        ▼                                                    │
│  ┌───────────────┐                                          │
│  │ Ingress/Route │  TLS termination, routing                │
│  └───────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │   Services    │  Load balancing, discovery               │
│  └───────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │   Pod Network │  OVN-Kubernetes / OpenShift SDN          │
│  └───────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │     Pods      │  Application containers                  │
│  └───────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### OpenShift SDN vs OVN-Kubernetes

| Feature | OpenShift SDN | OVN-Kubernetes |
|---------|--------------|----------------|
| **Status** | Legacy (being deprecated) | Default in 4.12+ |
| **Based on** | Open vSwitch + OpenFlow | OVN (Open Virtual Network) |
| **IPv6** | No | Yes (Dual-stack) |
| **Performance** | Good | Better (hardware offload) |
| **NetworkPolicy** | Supported | Full Kubernetes + Extensions |
| **Egress IP** | Supported | Supported + easier |

### Network Modes

| Mode | Description |
|------|-------------|
| **NetworkPolicy** | Default. Pods can communicate unless blocked by policies |
| **Multitenant** | (SDN only) Projects isolated by default |
| **Subnet** | All pods can talk to all pods |

### Pod IP Addressing

```bash
# Each node gets a subnet from the cluster network
# Example with 10.128.0.0/14 and /23 per node:

Node 1: 10.128.0.0/23   (512 pod IPs)
Node 2: 10.128.2.0/23   (512 pod IPs)
Node 3: 10.128.4.0/23   (512 pod IPs)
...
```

---

## 🔬 Lab: Exploring Your Network

### Step 1: Check Network Configuration

```bash
# What CNI is your cluster using?
oc get network.config cluster -o jsonpath='{.spec.networkType}'

# View full network configuration
oc get network.config cluster -o yaml
```

### Step 2: Examine Network CIDRs

```bash
# Get cluster network CIDR (pod IPs)
oc get network.config cluster -o jsonpath='{.spec.clusterNetwork}'

# Get service network CIDR
oc get network.config cluster -o jsonpath='{.spec.serviceNetwork}'

# View on nodes
oc describe node | grep -A2 "PodCIDR"
```

### Step 3: Check Network Operator Status

```bash
# Network operator status
oc get clusteroperator network

# View network pods
oc get pods -n openshift-ovn-kubernetes
# or for SDN:
# oc get pods -n openshift-sdn
```

---

## 🔬 Lab: Pod-to-Pod Communication

### Step 1: Create Test Pods

```bash
# Create test namespace
oc new-project network-demo

# Create two pods
oc run client --image=registry.access.redhat.com/ubi8/ubi-minimal:latest \
  --command -- sleep 3600

oc run server --image=registry.access.redhat.com/ubi8/ubi-minimal:latest \
  --command -- sleep 3600

# Wait for pods to be ready
oc get pods -w
```

### Step 2: Get Pod IPs

```bash
# Get pod IPs
oc get pods -o wide

# Store IPs
CLIENT_POD=$(oc get pod client -o jsonpath='{.status.podIP}')
SERVER_POD=$(oc get pod server -o jsonpath='{.status.podIP}')

echo "Client: $CLIENT_POD"
echo "Server: $SERVER_POD"
```

### Step 3: Test Connectivity

```bash
# Exec into client and ping server
oc exec client -- ping -c 3 $SERVER_POD

# Should work! Pods can communicate by default
```

### Step 4: Create a Service

```bash
# Expose server pod as a service
oc expose pod server --port=80 --target-port=80 --name=server-svc

# Check service
oc get svc server-svc

# Get service IP
SVC_IP=$(oc get svc server-svc -o jsonpath='{.spec.clusterIP}')
echo "Service IP: $SVC_IP"
```

### Step 5: Test DNS Resolution

```bash
# Test DNS from client
oc exec client -- nslookup server-svc

# DNS format: <service>.<namespace>.svc.cluster.local
oc exec client -- nslookup server-svc.network-demo.svc.cluster.local
```

---

## 🔬 Lab: Debugging Network Issues

### Common Debugging Commands

```bash
# Check if pod can reach external internet
oc exec client -- curl -s -o /dev/null -w "%{http_code}" https://google.com

# Check DNS resolution
oc exec client -- cat /etc/resolv.conf

# Check routes in pod
oc exec client -- ip route

# Check interfaces
oc exec client -- ip addr
```

### Using oc debug

```bash
# Debug a node's networking
oc debug node/<node-name>
chroot /host
crictl ps            # List containers
ip route             # View routes
ss -tulpn            # View listening ports
```

### OVN Tracing (OVN-Kubernetes only)

```bash
# Find the ovnkube-master pod
OVN_POD=$(oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-master -o jsonpath='{.items[0].metadata.name}')

# Trace a packet between two pods
# This shows the logical flow through OVN
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovnkube-master -- \
  ovnkube-trace \
  --src-namespace=network-demo \
  --src=client \
  --dst-namespace=network-demo \
  --dst=server \
  --tcp --dst-port=80
```

---

## 🔬 Lab: Understanding Services

### Service Types

```bash
# ClusterIP (internal only)
oc expose pod server --port=80 --name=svc-clusterip --type=ClusterIP

# NodePort (accessible on node IP)
oc expose pod server --port=80 --name=svc-nodeport --type=NodePort

# Check allocated NodePort
oc get svc svc-nodeport -o jsonpath='{.spec.ports[0].nodePort}'
```

### Service Discovery

```bash
# Environment variables method
oc exec client -- env | grep -i server

# DNS method (preferred)
# <service>.<namespace>.svc.cluster.local
oc exec client -- getent hosts server-svc.network-demo.svc.cluster.local
```

### Headless Service

```bash
# Headless service returns pod IPs directly
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Service
metadata:
  name: server-headless
spec:
  clusterIP: None
  selector:
    run: server
  ports:
    - port: 80
EOF

# DNS lookup returns pod IPs
oc exec client -- nslookup server-headless
```

---

## 📊 Network Topology Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        Cluster                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                  Service Network                       │ │
│  │                  172.30.0.0/16                         │ │
│  │                                                        │ │
│  │  ┌─────────────┐              ┌─────────────┐         │ │
│  │  │  Service A  │──────────────│  Service B  │         │ │
│  │  │ 172.30.1.10 │              │ 172.30.2.20 │         │ │
│  │  └──────┬──────┘              └──────┬──────┘         │ │
│  └─────────┼────────────────────────────┼────────────────┘ │
│            │                            │                   │
│  ┌─────────┼────────────────────────────┼────────────────┐ │
│  │         │      Pod Network           │                │ │
│  │         │     10.128.0.0/14          │                │ │
│  │         │                            │                │ │
│  │         ▼                            ▼                │ │
│  │    ┌─────────┐                  ┌─────────┐          │ │
│  │    │  Pod A  │                  │  Pod B  │          │ │
│  │    │10.128.  │◄────────────────►│10.128.  │          │ │
│  │    │  0.15   │  Direct IP comm  │  2.20   │          │ │
│  │    └─────────┘                  └─────────┘          │ │
│  └───────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Key Takeaways

1. **Flat network** — All pods can reach all pods (by default)
2. **OVN-Kubernetes is the future** — Better performance, IPv6, more features
3. **Services provide stable endpoints** — Pod IPs change, service IPs don't
4. **DNS is the standard** — Use `<svc>.<ns>.svc.cluster.local`
5. **ovnkube-trace is your friend** — Trace packets through the virtual network

---

## 🧪 Challenge Exercise

1. Create 3 pods: `app1`, `app2`, `app3`
2. Create a headless service for all 3
3. From another pod, query the headless service DNS
4. Verify you get all 3 pod IPs

<details>
<summary>💡 Solution</summary>

```bash
# Create pods with same label
oc run app1 --image=nginx --labels="app=myapp"
oc run app2 --image=nginx --labels="app=myapp"
oc run app3 --image=nginx --labels="app=myapp"

# Create headless service
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Service
metadata:
  name: myapp-headless
spec:
  clusterIP: None
  selector:
    app: myapp
  ports:
    - port: 80
EOF

# Create test pod
oc run test --image=registry.access.redhat.com/ubi8:latest --command -- sleep 3600

# Query DNS
oc exec test -- nslookup myapp-headless

# Should return 3 A records (one per pod)
```

</details>

---

## ➡️ Next Module

[Module 8: Ingress & Egress →](../Module-08-Ingress-Egress/)
