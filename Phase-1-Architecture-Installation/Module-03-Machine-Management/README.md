# Module 3: Machine Management (The Machine API)

## 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Understand the Machine API and its components
- Learn about MachineSets, Machines, and MachineConfigs
- Know how to manage node configurations without SSH
- Understand cluster autoscaling concepts

---

## 📖 Concepts

### The Machine API

The Machine API brings infrastructure-as-code to OpenShift nodes:

```
┌──────────────────────────────────────────────────────────────┐
│                       Machine API                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │ MachineSet   │───►│   Machine    │───►│   Node       │   │
│  │ (template)   │    │ (actual VM)  │    │ (k8s view)   │   │
│  └──────────────┘    └──────────────┘    └──────────────┘   │
│        │                    │                    │          │
│        │         ┌──────────┴──────────┐         │          │
│        │         │                     │         │          │
│        ▼         ▼                     ▼         ▼          │
│   "I want 3     "Create VM         "VM joined    "Schedule  │
│    workers"      in AWS/Azure"      cluster"      pods"     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Key Resources

| Resource | Purpose | Analogy |
|----------|---------|---------|
| `Machine` | Represents a single VM/node | The actual employee |
| `MachineSet` | Template for machines (like Deployment) | The job description |
| `MachineConfig` | OS-level configuration | The employee handbook |
| `MachineConfigPool` | Groups nodes for config | The department |

### MachineSets: The ReplicaSet for Nodes

Just like Deployments create Pods via ReplicaSets, MachineSets create Nodes via Machines.

```yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineSet
metadata:
  name: cluster-abc-worker-us-east-1a
  namespace: openshift-machine-api
spec:
  replicas: 2                           # How many nodes I want
  selector:
    matchLabels:
      machine.openshift.io/cluster-api-cluster: cluster-abc
      machine.openshift.io/cluster-api-machineset: cluster-abc-worker-us-east-1a
  template:
    metadata:
      labels:
        machine.openshift.io/cluster-api-cluster: cluster-abc
        machine.openshift.io/cluster-api-machineset: cluster-abc-worker-us-east-1a
        machine.openshift.io/cluster-api-machine-role: worker
        machine.openshift.io/cluster-api-machine-type: worker
    spec:
      providerSpec:
        value:
          ami:
            id: ami-0123456789abcdef0
          instanceType: m5.xlarge        # VM size
          placement:
            availabilityZone: us-east-1a
            region: us-east-1
          blockDevices:
            - ebs:
                volumeSize: 120
                volumeType: gp3
```

### Scaling MachineSets

```bash
# Scale up workers
oc scale machineset <name> --replicas=5 -n openshift-machine-api

# Or edit directly
oc edit machineset <name> -n openshift-machine-api
```

**What happens:**
1. Machine API creates new Machine objects
2. Cloud provider creates VMs
3. VMs boot with Ignition
4. Nodes join the cluster
5. Workloads get scheduled

### MachineConfig: OS-Level Configuration

MachineConfig lets you manage node configurations declaratively:

- File contents
- Systemd units
- Kernel parameters
- Kernel modules
- Container runtime settings

#### Example: Adding a Custom Chrony Config

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-worker-chrony
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
        - path: /etc/chrony.conf
          mode: 0644
          overwrite: true
          contents:
            source: data:text/plain;charset=utf-8;base64,<BASE64_CONTENT>
```

#### Example: Adding Kernel Parameters

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-worker-kernel-args
spec:
  kernelArguments:
    - "nosmt"                    # Disable hyperthreading
    - "hugepagesz=2M"
    - "hugepages=100"
```

#### Example: Adding a Systemd Service

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-worker-custom-service
spec:
  config:
    ignition:
      version: 3.2.0
    systemd:
      units:
        - name: my-custom-service.service
          enabled: true
          contents: |
            [Unit]
            Description=My Custom Service
            After=network-online.target
            
            [Service]
            Type=oneshot
            ExecStart=/usr/local/bin/my-script.sh
            
            [Install]
            WantedBy=multi-user.target
```

### MachineConfigPool

MachineConfigPools group nodes for configuration purposes:

```bash
oc get machineconfigpools

# NAME     CONFIG                                             UPDATED   UPDATING   DEGRADED
# master   rendered-master-abc123                             True      False      False
# worker   rendered-worker-xyz789                             True      False      False
```

**Key states:**
- `UPDATED=True`: All nodes have the latest config
- `UPDATING=True`: Nodes are being updated (rolling reboot)
- `DEGRADED=True`: Something is wrong

#### Pausing Updates

During business hours, you might want to pause node reboots:

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: worker
spec:
  paused: true    # No reboots until unpaused
```

### Cluster Autoscaler

The Cluster Autoscaler automatically scales worker nodes based on demand:

```yaml
apiVersion: autoscaling.openshift.io/v1
kind: ClusterAutoscaler
metadata:
  name: default
spec:
  podPriorityThreshold: -10
  resourceLimits:
    maxNodesTotal: 20           # Max total nodes
    cores:
      min: 8
      max: 128
    memory:
      min: 32
      max: 512
  scaleDown:
    enabled: true
    delayAfterAdd: 10m          # Wait after adding before removing
    delayAfterDelete: 5m
    delayAfterFailure: 30s
    unneededTime: 10m           # How long before scaling down
```

### Machine Autoscaler

Works with Cluster Autoscaler to scale specific MachineSets:

```yaml
apiVersion: autoscaling.openshift.io/v1beta1
kind: MachineAutoscaler
metadata:
  name: worker-us-east-1a
  namespace: openshift-machine-api
spec:
  minReplicas: 1
  maxReplicas: 10
  scaleTargetRef:
    apiVersion: machine.openshift.io/v1beta1
    kind: MachineSet
    name: cluster-abc-worker-us-east-1a
```

---

## 🔄 How Node Updates Work

```
┌─────────────────────────────────────────────────────────────┐
│            MachineConfig Update Flow                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. New MachineConfig applied                               │
│           │                                                 │
│           ▼                                                 │
│  2. Machine Config Operator (MCO) notices                   │
│           │                                                 │
│           ▼                                                 │
│  3. MCO creates new "rendered" config                       │
│           │                                                 │
│           ▼                                                 │
│  4. MCO cordons node (no new pods)                          │
│           │                                                 │
│           ▼                                                 │
│  5. MCO drains node (evicts pods)                           │
│           │                                                 │
│           ▼                                                 │
│  6. Node reboots with new config                            │
│           │                                                 │
│           ▼                                                 │
│  7. MCO uncordons node (ready for pods)                     │
│           │                                                 │
│           ▼                                                 │
│  8. Repeat for next node (rolling update)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 CRC Limitations

Since CRC is a single-node cluster:

| Feature | Works on CRC? | Alternative |
|---------|--------------|-------------|
| View MachineSets | ⚠️ Limited | `oc get machinesets -n openshift-machine-api` |
| Scale MachineSets | ❌ No | Study YAML examples |
| Create MachineSets | ❌ No | Study YAML examples |
| View MachineConfigs | ✅ Yes | `oc get machineconfigs` |
| Create MachineConfigs | ⚠️ Risky | Might break CRC |
| View MachineConfigPools | ✅ Yes | `oc get mcp` |
| Cluster Autoscaler | ❌ No | Study YAML examples |

---

## 🔬 What You CAN Explore on CRC

```bash
# See existing machine configs
oc get machineconfigs

# View a specific machine config
oc get machineconfig 00-worker -o yaml | head -50

# See machine config pools
oc get mcp

# Check pool status
oc describe mcp master
```

---

## 📝 Key Takeaways

1. **MachineSets scale nodes** — Like ReplicaSets for VMs
2. **MachineConfigs manage OS** — Files, services, kernel params
3. **Updates cause reboots** — Rolling updates, one node at a time
4. **Autoscaler needs cloud** — Requires Machine API integration
5. **No SSH needed** — Everything is declarative

---

## 🧪 Challenge: Design a MachineConfig

Design a MachineConfig that would:
1. Add a file `/etc/myapp/config.yaml` with custom content
2. Enable a kernel parameter for high memory workloads (`vm.max_map_count=262144`)
3. Target only worker nodes

<details>
<summary>💡 Solution</summary>

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-worker-myapp-config
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
        - path: /etc/myapp/config.yaml
          mode: 0644
          contents:
            source: data:text/plain;charset=utf-8;base64,YXBwOgogIG5hbWU6IG15YXBwCiAgZW52OiBwcm9k
  kernelArguments:
    - "vm.max_map_count=262144"
```

</details>

---

## ➡️ Next Phase

[Phase 2: Core Platform Operations →](../../Phase-2-Core-Platform-Operations/)
