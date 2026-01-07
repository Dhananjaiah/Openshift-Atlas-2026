# 💾 Phase 4: Storage

## The Persistence Layer
*Docs Section: Storage*

---

## 🎯 Learning Objectives

By the end of this phase, you will:
- Understand CSI drivers and dynamic provisioning
- Create and manage StorageClasses
- Work with PersistentVolumeClaims (PVCs)
- Know how to expand, snapshot, and manage storage

---

## 📚 Modules

| # | Module | Type | Time |
|---|--------|------|------|
| 10 | [CSI & Dynamic Provisioning](./Module-10-CSI-Dynamic-Provisioning/) | 🔬 LAB 📖 THEORY | 1 hr |
| 11 | [Storage Operations](./Module-11-Storage-Operations/) | 📖 THEORY | 45 min |

---

## 🔑 Key Concepts

### CSI (Container Storage Interface)
A standard for connecting Kubernetes to storage systems (cloud disks, SANs, etc.).

### Dynamic Provisioning
Storage is automatically created when you request it (via PVC).

### StorageClass
Defines the "type" of storage available (SSD, HDD, replicated, etc.).

---

## 📖 Official Documentation

- [Storage Overview](https://docs.openshift.com/container-platform/4.14/storage/index.html)
- [Persistent Storage](https://docs.openshift.com/container-platform/4.14/storage/understanding-persistent-storage.html)
- [CSI Volumes](https://docs.openshift.com/container-platform/4.14/storage/container_storage_interface/persistent-storage-csi.html)

---

## ➡️ Start Here

[Begin with Module 10: CSI & Dynamic Provisioning →](./Module-10-CSI-Dynamic-Provisioning/)
