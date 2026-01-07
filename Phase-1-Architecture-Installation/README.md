# 🏗️ Phase 1: Architecture & Installation

## Infrastructure Layer
*Docs Section: Architecture, Installation, Machine Management*

---

## 🎯 Learning Objectives

By the end of this phase, you will:
- Understand OpenShift 4's architecture and how it differs from Kubernetes
- Know why RHCOS (Red Hat CoreOS) is central to the platform
- Understand IPI vs UPI installation methods
- Know how the Machine API manages cluster nodes

---

## 📚 Modules

| # | Module | Type | Time |
|---|--------|------|------|
| 1 | [The Architecture of OCP 4](./Module-01-Architecture-OCP4/) | 🔬 LAB | 1.5 hrs |
| 2 | [Installation Scenarios](./Module-02-Installation-Scenarios/) | 📖 THEORY | 1 hr |
| 3 | [Machine Management](./Module-03-Machine-Management/) | 📖 THEORY | 1 hr |

---

## 🔑 Key Concepts

### Immutable Infrastructure
OpenShift 4 treats nodes as **cattle, not pets**. You don't SSH into nodes to fix things — you replace them or apply MachineConfigs.

### Control Plane vs Data Plane
- **Control Plane (Masters):** API Server, etcd, Controllers, Scheduler
- **Data Plane (Workers):** Your actual workloads run here

### The Operator Pattern
Everything in OpenShift 4 is managed by Operators — even the cluster itself!

---

## 📖 Official Documentation

- [Architecture Overview](https://docs.openshift.com/container-platform/4.14/architecture/architecture.html)
- [RHCOS (CoreOS)](https://docs.openshift.com/container-platform/4.14/architecture/architecture-rhcos.html)
- [Installation Methods](https://docs.openshift.com/container-platform/4.14/installing/index.html)
- [Machine API](https://docs.openshift.com/container-platform/4.14/machine_management/index.html)

---

## ➡️ Start Here

[Begin with Module 1: The Architecture of OCP 4 →](./Module-01-Architecture-OCP4/)
