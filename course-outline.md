# 📚 Complete Course Outline

## The Complete OpenShift Atlas (v4.14)
*Mapping the Official Docs to Real-World Engineering*

---

## Phase 1: Architecture & Installation (Infrastructure Layer)
*Docs Section: Architecture, Installation, Machine Management*

### Module 1: The Architecture of OCP 4 🔬
- CoreOS & Ignition concepts
- Control Plane vs Data Plane
- Immutable Infrastructure philosophy
- **Lab:** Analyzing Cluster Operators and `openshift-*` namespaces

### Module 2: Installation Scenarios 📖
- IPI (Installer Provisioned) vs UPI (User Provisioned)
- AWS/Azure vs Bare Metal vs vSphere
- **Theory:** Analyzing `install-config.yaml` options
- **Theory:** Understanding the Bootstrap node's role

### Module 3: Machine Management (Machine API) 📖
- MachineSets, MachineConfigs, Autoscaling
- Patching OS without SSH
- **Theory:** MachineConfig examples
- **Theory:** Cluster Autoscaler configuration

---

## Phase 2: Core Platform Operations
*Docs Section: Updating, Operators, Registry*

### Module 4: The Operator Lifecycle Manager (OLM) 🔬
- Everything is an Operator
- Subscriptions & InstallPlans
- Manual vs Automatic updates
- **Lab:** Installing the Web Terminal Operator
- **Lab:** Troubleshooting a failed CSV

### Module 5: Cluster Updates & Versioning 📖
- Fast/Stable/Candidate channels
- Disconnected/Air-Gapped updates
- **Theory:** Update path analysis
- **Theory:** Pausing MachineConfigPools

### Module 6: The Internal Registry 🔬
- Where images are stored
- ImageStreams explained
- **Lab:** Exposing the internal registry
- **Lab:** Pushing images from your laptop

---

## Phase 3: Networking (The Connectivity Layer)
*Docs Section: Networking*

### Module 7: The Software Defined Network (SDN vs OVN) 🔬
- OpenShift SDN vs OVN-Kubernetes
- Flat network architecture
- **Lab:** Debugging pod-to-pod communication
- **Lab:** Using `ovnkube-trace`

### Module 8: Ingress & Egress (Traffic In/Out) 🔬 📖
- Routes: Edge vs Passthrough TLS
- Custom domains & certificates
- Egress IPs for legacy firewalls
- **Lab:** Creating custom Routes
- **Theory:** Router Sharding & Egress IP configuration

### Module 9: Network Security 🔬
- Zero Trust model
- Network Policies
- **Lab:** Writing "Default Deny" policy
- **Lab:** Whitelisting specific traffic

---

## Phase 4: Storage (The Persistence Layer)
*Docs Section: Storage*

### Module 10: CSI & Dynamic Provisioning 🔬 📖
- StorageClasses explained
- Why not NFS? Cloud vs On-Prem storage
- **Lab:** Creating a custom StorageClass
- **Theory:** Cloud CSI drivers (EBS, Azure Disk, NetApp)

### Module 11: Storage Operations 📖
- Expanding volumes
- Snapshots & Cloning
- **Theory:** Resizing PVCs without downtime
- **Theory:** VolumeSnapshot examples

---

## Phase 5: Security & Access Control
*Docs Section: Authentication, Authorization, Security*

### Module 12: Authentication (Identity Providers) 🔬 📖
- HTPasswd, LDAP, OIDC
- Customizing the login page
- **Lab:** Configuring HTPasswd IDP
- **Theory:** LDAP/OIDC configuration examples

### Module 13: RBAC & Multi-Tenancy 🔬
- Roles, ClusterRoles, Bindings
- Groups & project administration
- **Lab:** Creating a Project Requester workflow
- **Lab:** Auditing "Who did what?"

### Module 14: Pod Security (SCC) 🔬
- Security Context Constraints
- Why Helm charts fail (root containers)
- `anyuid` and `privileged` SCCs
- **Lab:** Fixing "CreateContainerConfigError"
- **Lab:** Granting SCC permissions safely

---

## Phase 6: Observability (Monitoring & Logging)
*Docs Section: Monitoring, Logging*

### Module 15: The Monitoring Stack 🔬
- Prometheus, AlertManager, Metrics
- User Workload Monitoring
- **Lab:** Writing PromQL queries
- **Lab:** Configuring AlertManager to Slack

### Module 16: The Logging Stack 🔬 📖
- Vector/Fluentd architecture
- Loki vs Elasticsearch
- **Lab:** Installing the Logging Operator
- **Theory:** Forwarding logs to Splunk/Syslog

---

## Phase 7: Application Management (DevOps Layer)
*Docs Section: Building Applications, CI/CD*

### Module 17: Builds & ImageStreams 🔬
- BuildConfig & S2I (Source-to-Image)
- Building from Git directly
- ImageStreamTags & Triggers
- **Lab:** Creating a BuildConfig
- **Lab:** Setting up auto-deploy triggers

### Module 18: Resource Constraints 🔬
- Quotas & LimitRanges
- Financial control & chargeback
- **Lab:** T-Shirt sizing (Small/Medium/Large)
- **Lab:** Setting up project quotas

---

## Phase 8: The "Plus" Layer (Modern Tech)
*Docs Section: GitOps, Pipelines, Virtualization, Service Mesh*

### Module 19: OpenShift GitOps (ArgoCD) 🔬
- Managing cluster config via Git
- Sync policies & application sets
- **Lab:** Installing GitOps Operator
- **Lab:** Syncing a "Cluster Config" repo

### Module 20: OpenShift Virtualization (KubeVirt) 📖
- Running VMs on OpenShift
- Legacy Windows apps migration
- **Theory:** VM architecture on OpenShift
- **Theory:** Creating a VM (resource demo)

---

## 📊 Summary

| Phase | Modules | 🔬 Labs | 📖 Theory |
|-------|---------|---------|-----------|
| Phase 1 | 3 | 1 | 2 |
| Phase 2 | 3 | 2 | 1 |
| Phase 3 | 3 | 3 | 1 |
| Phase 4 | 2 | 1 | 1 |
| Phase 5 | 3 | 3 | 1 |
| Phase 6 | 2 | 2 | 1 |
| Phase 7 | 2 | 2 | 0 |
| Phase 8 | 2 | 1 | 1 |
| **Total** | **20** | **15** | **8** |

---

## 🔗 Quick Navigation

- [Course Home](./README.md)
- [Prerequisites](./PREREQUISITES.md)
- [Phase 1: Architecture](./Phase-1-Architecture-Installation/)
- [Phase 2: Platform Ops](./Phase-2-Core-Platform-Operations/)
- [Phase 3: Networking](./Phase-3-Networking/)
- [Phase 4: Storage](./Phase-4-Storage/)
- [Phase 5: Security](./Phase-5-Security-Access-Control/)
- [Phase 6: Observability](./Phase-6-Observability/)
- [Phase 7: Apps](./Phase-7-Application-Management/)
- [Phase 8: Modern](./Phase-8-Modern-Tech/)
