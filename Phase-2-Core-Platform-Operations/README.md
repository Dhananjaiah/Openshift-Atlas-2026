# ⚙️ Phase 2: Core Platform Operations

## Platform Layer
*Docs Section: Updating, Operators, Registry*

---

## 🎯 Learning Objectives

By the end of this phase, you will:
- Master the Operator Lifecycle Manager (OLM)
- Understand cluster update mechanisms
- Configure and expose the internal container registry

---

## 📚 Modules

| # | Module | Type | Time |
|---|--------|------|------|
| 4 | [Operator Lifecycle Manager (OLM)](./Module-04-Operator-Lifecycle/) | 🔬 LAB | 1.5 hrs |
| 5 | [Cluster Updates & Versioning](./Module-05-Cluster-Updates/) | 📖 THEORY | 45 min |
| 6 | [The Internal Registry](./Module-06-Internal-Registry/) | 🔬 LAB | 1 hr |

---

## 🔑 Key Concepts

### Everything is an Operator

OpenShift 4 is built on the Operator pattern:
- Platform components = Cluster Operators
- User-installed = OLM-managed Operators

### The OperatorHub

A marketplace for operators from:
- Red Hat
- Certified Partners
- Community

### The Internal Registry

Every OpenShift cluster has a built-in container registry for:
- Storing built images
- ImageStreams
- Internal image distribution

---

## 📖 Official Documentation

- [Operators](https://docs.openshift.com/container-platform/4.14/operators/index.html)
- [OperatorHub](https://docs.openshift.com/container-platform/4.14/operators/understanding/olm-understanding-operatorhub.html)
- [Updating Clusters](https://docs.openshift.com/container-platform/4.14/updating/index.html)
- [Image Registry](https://docs.openshift.com/container-platform/4.14/registry/index.html)

---

## ➡️ Start Here

[Begin with Module 4: The Operator Lifecycle Manager →](./Module-04-Operator-Lifecycle/)
