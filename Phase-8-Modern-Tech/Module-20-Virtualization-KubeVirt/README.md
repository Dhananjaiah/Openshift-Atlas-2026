# Module 20: OpenShift Virtualization (KubeVirt)

## 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Understand OpenShift Virtualization architecture
- Know when to use VMs vs containers
- Learn VM lifecycle management
- Plan VM to container migration

---

## 📖 Concepts

### What is OpenShift Virtualization?

OpenShift Virtualization (based on KubeVirt) allows running VMs alongside containers:

```
┌─────────────────────────────────────────────────────────────┐
│              Unified Platform Architecture                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                   OpenShift Cluster                     │ │
│  │                                                         │ │
│  │  ┌───────────────┐      ┌───────────────┐              │ │
│  │  │  Container    │      │   Virtual     │              │ │
│  │  │  Workloads    │      │   Machines    │              │ │
│  │  │               │      │               │              │ │
│  │  │ ┌───┐ ┌───┐   │      │ ┌───────────┐ │              │ │
│  │  │ │Pod│ │Pod│   │      │ │   RHEL    │ │              │ │
│  │  │ └───┘ └───┘   │      │ │   VM      │ │              │ │
│  │  │ ┌───┐ ┌───┐   │      │ └───────────┘ │              │ │
│  │  │ │Pod│ │Pod│   │      │ ┌───────────┐ │              │ │
│  │  │ └───┘ └───┘   │      │ │  Windows  │ │              │ │
│  │  │               │      │ │   VM      │ │              │ │
│  │  └───────────────┘      │ └───────────┘ │              │ │
│  │                         └───────────────┘              │ │
│  │                                                         │ │
│  │    Same networking, storage, and management APIs!       │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### When to Use VMs

| Use VMs When | Use Containers When |
|--------------|---------------------|
| Legacy app can't be containerized | Cloud-native microservices |
| Requires specific kernel version | Stateless applications |
| Windows .NET Framework apps | Rapid scaling needed |
| Monolithic applications | CI/CD friendly apps |
| Vendor doesn't support containers | Developers familiar with containers |

### Key Components

| Component | Purpose |
|-----------|---------|
| **virt-api** | API for VM operations |
| **virt-controller** | Manages VM lifecycle |
| **virt-handler** | Node-level VM operations |
| **virt-launcher** | Runs each VM in a pod |
| **CDI** | Containerized Data Importer for VM images |

---

## 📊 Architecture

### VM Pod Structure

```
┌─────────────────────────────────────────────────────────────┐
│                      VM Pod (virt-launcher)                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                   Kubernetes Pod                        │ │
│  │                                                         │ │
│  │  ┌───────────────────────────────────────────────────┐  │ │
│  │  │              virt-launcher container              │  │ │
│  │  │                                                   │  │ │
│  │  │  ┌─────────────────────────────────────────────┐  │  │ │
│  │  │  │          libvirt + QEMU/KVM                 │  │  │ │
│  │  │  │                                             │  │  │ │
│  │  │  │  ┌─────────────────────────────────────┐   │  │  │ │
│  │  │  │  │         Virtual Machine              │   │  │  │ │
│  │  │  │  │  - vCPU                             │   │  │  │ │
│  │  │  │  │  - vRAM                             │   │  │  │ │
│  │  │  │  │  - vDisk                            │   │  │  │ │
│  │  │  │  │  - vNIC                             │   │  │  │ │
│  │  │  │  └─────────────────────────────────────┘   │  │  │ │
│  │  │  └─────────────────────────────────────────────┘  │  │ │
│  │  └───────────────────────────────────────────────────┘  │ │
│  │                                                         │ │
│  │  Persistent Storage (PVC)  ←→  VM Disk                  │ │
│  │  Kubernetes Network        ←→  VM Network               │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 VirtualMachine Resource

### Basic VM Definition

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: rhel8-vm
  namespace: vms
spec:
  running: true                    # Start the VM
  template:
    metadata:
      labels:
        app: rhel8-vm
    spec:
      domain:
        cpu:
          cores: 2
        memory:
          guest: 4Gi
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio
            - name: cloudinitdisk
              disk:
                bus: virtio
          interfaces:
            - name: default
              masquerade: {}
        resources:
          requests:
            memory: 4Gi
      networks:
        - name: default
          pod: {}
      volumes:
        - name: rootdisk
          persistentVolumeClaim:
            claimName: rhel8-disk
        - name: cloudinitdisk
          cloudInitNoCloud:
            userData: |
              #cloud-config
              user: cloud-user
              password: redhat123
              chpasswd:
                expire: false
```

### Common VM Operations

```bash
# List VMs
oc get vms

# Start a VM
oc patch vm rhel8-vm --type merge -p '{"spec":{"running":true}}'

# Stop a VM
oc patch vm rhel8-vm --type merge -p '{"spec":{"running":false}}'

# Restart a VM
virtctl restart rhel8-vm

# Console access
virtctl console rhel8-vm

# VNC access
virtctl vnc rhel8-vm
```

---

## 📋 VM Storage

### Using DataVolumes

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: rhel8-dv
spec:
  source:
    http:
      url: https://download.example.com/rhel8.qcow2
  pvc:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 30Gi
    storageClassName: ocs-storagecluster-ceph-rbd
```

### Import from Registry

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: windows-dv
spec:
  source:
    registry:
      url: docker://registry.example.com/windows-server:2022
  pvc:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 100Gi
```

---

## 📋 VM Networking

### Masquerade Mode (Default)

```yaml
spec:
  networks:
    - name: default
      pod: {}
  domain:
    devices:
      interfaces:
        - name: default
          masquerade: {}    # NAT behind pod IP
```

### Bridge Mode (Direct Network)

```yaml
spec:
  networks:
    - name: br-net
      multus:
        networkName: br-network
  domain:
    devices:
      interfaces:
        - name: br-net
          bridge: {}        # Direct access to physical network
```

---

## 🔄 VM Migration

### Live Migration

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachineInstanceMigration
metadata:
  name: migrate-rhel8-vm
spec:
  vmiName: rhel8-vm
```

```bash
# Trigger migration
oc apply -f migration.yaml

# Watch status
oc get vmi rhel8-vm -o jsonpath='{.status.migrationState}'
```

---

## 📊 VM to Container Migration Path

### Step 1: Assess Application

| Factor | VM | Container Candidate? |
|--------|-----|---------------------|
| Stateless | ❌ | ✅ High priority |
| 12-factor app | ❌ | ✅ Easy |
| Monolith | ✅ | ⚠️ Needs refactor |
| Windows | ✅ | ❌ Keep as VM |
| Special hardware | ✅ | ❌ Keep as VM |

### Step 2: Containerization Approaches

| Approach | Effort | Risk |
|----------|--------|------|
| Lift and shift (VM→VM) | Low | Low |
| Replatform (minor changes) | Medium | Medium |
| Refactor (microservices) | High | High |
| Rebuild | Highest | Variable |

### Step 3: Gradual Migration

```
┌─────────────────────────────────────────────────────────────┐
│               Gradual Migration Pattern                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Phase 1: VMs in OpenShift Virtualization                   │
│           └── Same management, unified platform             │
│                                                             │
│  Phase 2: Hybrid (VMs + Containers)                         │
│           └── New services as containers                    │
│           └── VMs for legacy components                     │
│                                                             │
│  Phase 3: Progressive containerization                       │
│           └── Identify containerizable components           │
│           └── Migrate piece by piece                        │
│                                                             │
│  Phase 4: Mostly containers                                 │
│           └── Only truly legacy apps remain as VMs           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚠️ CRC Limitations

OpenShift Virtualization requires:
- Bare metal or nested virtualization support
- Significant resources (8+ cores, 32GB+ RAM)
- Hardware virtualization extensions (VT-x/AMD-V)

**CRC cannot run OpenShift Virtualization** — this module is theory-only.

---

## 📝 Key Takeaways

1. **Unified platform** — VMs and containers on same cluster
2. **VMs are Pods** — Same networking, storage, management
3. **Not anti-container** — Enables gradual modernization
4. **Best for legacy** — Windows, monoliths, special requirements
5. **Live migration** — Move VMs between nodes without downtime

---

## 🧪 Challenge: Design a Migration Plan

A company has:
- 10 Windows Server VMs (Active Directory, File Server)
- 5 RHEL VMs running Java monoliths
- 3 Legacy apps with no source code

Design a migration plan to OpenShift.

<details>
<summary>💡 Solution</summary>

**Phase 1: OpenShift Virtualization (Month 1-3)**
- Move all VMs to OpenShift Virtualization
- Unified management, same platform
- No application changes required

**Phase 2: Identify Candidates (Month 4-6)**
- Windows AD/File: Keep as VMs (Microsoft stack)
- Java monoliths: Assess for containerization
- Legacy (no source): Keep as VMs forever

**Phase 3: Containerize Java Apps (Month 6-12)**
- Add health endpoints
- Externalize configuration
- Build container images
- Deploy alongside VMs
- Gradual traffic migration

**Phase 4: Steady State**
- VMs: Windows servers, legacy apps
- Containers: Java apps, new development
- Single platform, single ops team

</details>

---

## 🎓 Course Complete!

Congratulations! You've completed **The Complete OpenShift Atlas (v4.14)**!

### What You've Learned

- ✅ OpenShift architecture and installation
- ✅ Operators and lifecycle management
- ✅ Networking, storage, and security
- ✅ Monitoring and logging
- ✅ Application builds and resources
- ✅ GitOps and virtualization

### Next Steps

1. **Practice on CRC** — Hands-on beats theory
2. **Pursue certification** — EX280, EX380
3. **Join the community** — OpenShift Commons
4. **Keep learning** — Service Mesh, Serverless, AI/ML on OpenShift

---

## 📚 Additional Resources

- [OpenShift Documentation](https://docs.openshift.com)
- [Red Hat Learning](https://www.redhat.com/en/services/training-and-certification)
- [OpenShift Commons](https://commons.openshift.org)
- [KubeVirt.io](https://kubevirt.io)

---

> **"An Atlas is complete when it shows you everything — and leaves you ready to explore on your own."**

🎉 Happy Engineering! 🎉
