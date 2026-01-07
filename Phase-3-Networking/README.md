# 🌐 Phase 3: Networking

## The Connectivity Layer
*Docs Section: Networking*

---

## 🎯 Learning Objectives

By the end of this phase, you will:
- Understand OpenShift's SDN and OVN-Kubernetes networking
- Configure ingress with Routes and manage TLS
- Implement network policies for zero-trust security
- Understand egress traffic control

---

## 📚 Modules

| # | Module | Type | Time |
|---|--------|------|------|
| 7 | [Software Defined Network (SDN vs OVN)](./Module-07-SDN-OVN/) | 🔬 LAB | 1.5 hrs |
| 8 | [Ingress & Egress](./Module-08-Ingress-Egress/) | 🔬 LAB 📖 THEORY | 1.5 hrs |
| 9 | [Network Security](./Module-09-Network-Security/) | 🔬 LAB | 1 hr |

---

## 🔑 Key Concepts

### Flat Pod Network
Every pod gets a unique IP address. Pods can communicate directly without NAT.

### Services & Routes
- **Service**: Internal load balancer (ClusterIP, NodePort)
- **Route**: External access with TLS termination

### Network Policies
Kubernetes-native firewall for pod-to-pod traffic control.

---

## 📖 Official Documentation

- [Networking Overview](https://docs.openshift.com/container-platform/4.14/networking/understanding-networking.html)
- [OVN-Kubernetes](https://docs.openshift.com/container-platform/4.14/networking/ovn_kubernetes_network_provider/about-ovn-kubernetes.html)
- [Routes](https://docs.openshift.com/container-platform/4.14/networking/routes/route-configuration.html)
- [Network Policies](https://docs.openshift.com/container-platform/4.14/networking/network_security/network_policy/about-network-policy.html)

---

## ➡️ Start Here

[Begin with Module 7: Software Defined Network →](./Module-07-SDN-OVN/)
