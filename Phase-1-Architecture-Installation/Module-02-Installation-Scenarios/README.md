# Module 2: Installation Scenarios

## 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Understand the difference between IPI and UPI installations
- Know installation options for different platforms (AWS, Azure, vSphere, Bare Metal)
- Understand the role of the Bootstrap node
- Analyze `install-config.yaml` structure

---

## 📖 Concepts

### Two Paths to Install OpenShift

| Aspect | IPI (Installer Provisioned) | UPI (User Provisioned) |
|--------|----------------------------|------------------------|
| **Who provisions infra?** | Installer does it | You do it |
| **Difficulty** | Easy | Complex |
| **Flexibility** | Limited | Full control |
| **Use case** | Cloud, Dev/Test | Enterprise, Regulated |
| **Nickname** | "The Easy Way" | "The Bank/Telco Way" |

### IPI: Installer Provisioned Infrastructure

```
┌───────────────────────────────────────────────────────────┐
│                    You provide:                           │
│  • Cloud credentials (AWS/Azure/GCP)                      │
│  • install-config.yaml                                    │
│  • Pull secret from Red Hat                               │
└───────────────────────────────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────┐
│                 Installer creates:                        │
│  • VPC/Network                                            │
│  • Load Balancers                                         │
│  • DNS Records                                            │
│  • EC2 Instances / VMs                                    │
│  • Security Groups                                        │
│  • S3 Buckets (for registry, etc.)                        │
└───────────────────────────────────────────────────────────┘
```

### UPI: User Provisioned Infrastructure

```
┌───────────────────────────────────────────────────────────┐
│              YOU must provision:                          │
│  • DNS (api.<cluster>, *.apps.<cluster>)                  │
│  • Load Balancers (API + Ingress)                         │
│  • DHCP or static IPs                                     │
│  • VMs or Bare Metal servers                              │
│  • Network configuration                                  │
│  • Storage                                                │
└───────────────────────────────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────┐
│              Installer provides:                          │
│  • Ignition files                                         │
│  • You boot nodes with these files                        │
│  • Nodes join the cluster                                 │
└───────────────────────────────────────────────────────────┘
```

### Why Would Anyone Choose UPI?

**Real-world scenarios:**

1. **Banks & Financial Services**
   - Must use existing network infrastructure
   - Security team controls all firewall rules
   - Compliance requires specific configurations

2. **Telcos**
   - Air-gapped environments (no internet)
   - Custom networking requirements
   - Integration with existing IPAM systems

3. **Government**
   - Strict security baselines
   - Specific hardware requirements
   - Disconnected environments

### The Bootstrap Node

The Bootstrap node is the "chicken" that lays the "egg" (the cluster).

```
┌─────────────────────────────────────────────────────────────┐
│                    Installation Timeline                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Bootstrap Node]                                           │
│       │                                                     │
│       ├──► Starts temporary etcd                            │
│       ├──► Starts temporary API server                      │
│       ├──► Generates Ignition for masters                   │
│       │                                                     │
│       ▼                                                     │
│  [Master Nodes Boot]                                        │
│       │                                                     │
│       ├──► Fetch config from Bootstrap                      │
│       ├──► Start real etcd (clustered)                      │
│       ├──► Start real control plane                         │
│       │                                                     │
│       ▼                                                     │
│  [Bootstrap Complete]                                       │
│       │                                                     │
│       ├──► Masters take over                                │
│       ├──► Bootstrap node can be destroyed                  │
│       │                                                     │
│       ▼                                                     │
│  [Workers Join]                                             │
│       │                                                     │
│       └──► Workers boot and join the cluster                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Platform-Specific Considerations

#### AWS
```yaml
platform:
  aws:
    region: us-east-1
    # Installer creates: VPC, subnets, IGW, NAT, S3, ELB, Route53
```

#### Azure
```yaml
platform:
  azure:
    region: eastus
    baseDomainResourceGroupName: my-dns-rg
    # Installer creates: RG, VNET, NSG, LB, DNS zone
```

#### vSphere
```yaml
platform:
  vsphere:
    vcenter: vcenter.example.com
    datacenter: DC1
    defaultDatastore: datastore1
    # Semi-IPI: More manual config needed
```

#### Bare Metal
```yaml
platform:
  baremetal:
    apiVIP: 192.168.1.10
    ingressVIP: 192.168.1.11
    # UPI-heavy: DHCP, DNS, load balancers all manual
```

---

## 📄 The install-config.yaml

This is the single configuration file that drives the installation.

### Anatomy of install-config.yaml

```yaml
apiVersion: v1
baseDomain: example.com              # Your DNS domain
metadata:
  name: my-cluster                    # Cluster name

# Control plane configuration
controlPlane:
  name: master
  replicas: 3                         # Always 3 in production
  platform:
    aws:
      type: m5.xlarge

# Worker configuration
compute:
  - name: worker
    replicas: 3                       # Scale as needed
    platform:
      aws:
        type: m5.2xlarge

# Networking
networking:
  clusterNetwork:
    - cidr: 10.128.0.0/14             # Pod network
      hostPrefix: 23
  serviceNetwork:
    - 172.30.0.0/16                   # Service IPs
  networkType: OVNKubernetes          # or OpenShiftSDN

# Platform-specific
platform:
  aws:
    region: us-east-1

# MUST get from cloud.redhat.com
pullSecret: '{"auths":...}'

# SSH key for emergency access
sshKey: ssh-rsa AAAA...
```

### Key Decisions in install-config.yaml

| Setting | Impact | Can Change Later? |
|---------|--------|-------------------|
| `baseDomain` | All URLs | ❌ No |
| `metadata.name` | Cluster identity | ❌ No |
| `networkType` | CNI choice | ❌ No (migration possible but complex) |
| `clusterNetwork.cidr` | Pod IPs | ❌ No |
| `replicas` (masters) | HA level | ❌ No (must be 3) |
| `replicas` (workers) | Capacity | ✅ Yes (just scale) |
| `platform.*.type` | VM size | ✅ Yes (via MachineSets) |

### Common Customizations

#### Adding a Proxy

```yaml
proxy:
  httpProxy: http://proxy.example.com:8080
  httpsProxy: http://proxy.example.com:8080
  noProxy: .example.com,169.254.169.254
```

#### Adding Custom Certificates

```yaml
additionalTrustBundle: |
  -----BEGIN CERTIFICATE-----
  MIIDQTCCAim...
  -----END CERTIFICATE-----
```

#### Image Content Sources (Disconnected)

```yaml
imageContentSources:
  - mirrors:
      - registry.internal.example.com/ocp4
    source: quay.io/openshift-release-dev/ocp-release
```

---

## 🔬 Practical Exercise: Analyzing install-config.yaml

Even without running an installation, you can learn from analyzing configs.

### Sample AWS IPI Config

```yaml
# Save this as install-config-example.yaml
apiVersion: v1
baseDomain: sandbox.example.com
metadata:
  name: prod-cluster-east
controlPlane:
  name: master
  replicas: 3
  platform:
    aws:
      zones:
        - us-east-1a
        - us-east-1b
        - us-east-1c
      type: m5.xlarge
      rootVolume:
        size: 120
        type: gp3
compute:
  - name: worker
    replicas: 6
    platform:
      aws:
        zones:
          - us-east-1a
          - us-east-1b
          - us-east-1c
        type: m5.2xlarge
        rootVolume:
          size: 200
          type: gp3
networking:
  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23
  machineNetwork:
    - cidr: 10.0.0.0/16
  networkType: OVNKubernetes
  serviceNetwork:
    - 172.30.0.0/16
platform:
  aws:
    region: us-east-1
    userTags:
      environment: production
      costcenter: platform-team
publish: External
pullSecret: '<your-pull-secret>'
sshKey: 'ssh-rsa AAAA...'
```

### Questions to Analyze

1. **How many total nodes will this cluster have?**
2. **What's the DNS name for the API endpoint?**
3. **What's the DNS wildcard for apps?**
4. **What's the max number of pods on each worker?**
5. **Can you add more worker nodes later?**

<details>
<summary>💡 Answers</summary>

1. **9 nodes** (3 masters + 6 workers)
2. **api.prod-cluster-east.sandbox.example.com**
3. **\*.apps.prod-cluster-east.sandbox.example.com**
4. **510 pods** (`hostPrefix: 23` = /23 subnet = 512 IPs - 2 system IPs)
5. **Yes** — workers can be scaled via MachineSets after install

</details>

---

## 📝 Key Takeaways

1. **IPI is easier** — Let the installer provision infrastructure for you
2. **UPI is necessary** — When you have enterprise constraints
3. **Bootstrap is temporary** — It bootstraps masters, then goes away
4. **install-config.yaml is consumed** — The installer deletes it after use (back it up!)
5. **Some decisions are permanent** — Network type, cluster/service CIDRs, domain

---

## 🧪 Challenge: Design an install-config.yaml

Design (on paper or in a file) an `install-config.yaml` for this scenario:

> **Scenario:** A healthcare company needs a cluster on AWS with:
> - 3 masters (m5.xlarge)
> - 4 workers in 2 AZs (m5.2xlarge)
> - Cluster name: hc-prod
> - Domain: cloud.healthco.com
> - Must go through corporate proxy (proxy.healthco.com:3128)
> - OVN-Kubernetes networking

---

## ➡️ Next Module

[Module 3: Machine Management →](../Module-03-Machine-Management/)
