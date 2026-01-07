# 🗺️ The Complete OpenShift Atlas (v4.14)
### Mapping the Official Docs to Real-World Engineering

---

## 🎯 What Is This Course?

This is not another "click-through" tutorial. This is an **Atlas** — a comprehensive map that connects:
- **Official Red Hat Documentation** → What the docs say
- **Real-World Engineering** → What actually happens in production
- **Hands-On Labs** → Practice on your local CRC cluster

---

## 🏗️ Course Structure

| Phase | Focus | Modules |
|-------|-------|---------|
| [Phase 1](./Phase-1-Architecture-Installation/) | Architecture & Installation | 3 |
| [Phase 2](./Phase-2-Core-Platform-Operations/) | Core Platform Operations | 3 |
| [Phase 3](./Phase-3-Networking/) | Networking | 3 |
| [Phase 4](./Phase-4-Storage/) | Storage | 2 |
| [Phase 5](./Phase-5-Security-Access-Control/) | Security & Access Control | 3 |
| [Phase 6](./Phase-6-Observability/) | Monitoring & Logging | 2 |
| [Phase 7](./Phase-7-Application-Management/) | Application Management | 2 |
| [Phase 8](./Phase-8-Modern-Tech/) | GitOps, Virtualization | 2 |

**Total: 8 Phases, 20 Modules**

---

## 🏷️ Lab Types

Each module is tagged:

| Tag | Meaning |
|-----|---------|
| 🔬 **LAB** | Full hands-on CRC exercise |
| 📖 **THEORY** | Concepts + YAML examples + diagrams |
| 🎬 **DEMO** | Recorded demo / screenshots from real cluster |

---

## 🚀 Quick Start

```bash
# 1. Start your CRC cluster
crc start

# 2. Login as admin
oc login -u kubeadmin -p $(cat ~/.crc/machines/crc/kubeadmin-password) https://api.crc.testing:6443

# 3. Verify cluster is ready
oc get nodes
oc get clusteroperators
```

---

## 📚 Prerequisites

Before starting, ensure you have:
- ✅ CRC installed and running ([See Prerequisites](./PREREQUISITES.md))
- ✅ `oc` CLI installed
- ✅ Basic Kubernetes knowledge (Pods, Deployments, Services)
- ✅ 16GB RAM minimum (32GB recommended)

---

## 📖 How to Use This Course

1. **Follow the phases in order** — They build on each other
2. **Read the concepts first** — Understand the "why" before the "how"
3. **Do every lab** — Muscle memory matters
4. **Break things** — The best learning happens when fixing mistakes

---

## 🎓 By the End You Will...

- ✅ Understand OpenShift architecture deeply
- ✅ Manage clusters like a real platform engineer
- ✅ Troubleshoot common issues confidently
- ✅ Configure networking, storage, and security
- ✅ Implement GitOps workflows
- ✅ Be ready for EX280/EX380 certification paths

---

## 📁 Quick Links

- [Full Course Outline](./course-outline.md)
- [Prerequisites & Setup](./PREREQUISITES.md)
- [Cheatsheets](./resources/cheatsheets/)
- [YAML Templates](./resources/yaml-templates/)

---

> **"An Atlas doesn't just show you where to go — it shows you the entire landscape."**

Happy Learning! 🎉
