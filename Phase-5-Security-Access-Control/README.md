# 🔐 Phase 5: Security & Access Control

## Security Layer
*Docs Section: Authentication, Authorization, Security*

---

## 🎯 Learning Objectives

By the end of this phase, you will:
- Configure Identity Providers (HTPasswd, LDAP, OIDC)
- Master RBAC (Roles, Bindings, Groups)
- Understand and manage Security Context Constraints (SCCs)
- Implement multi-tenancy patterns

---

## 📚 Modules

| # | Module | Type | Time |
|---|--------|------|------|
| 12 | [Authentication (Identity Providers)](./Module-12-Authentication-IDP/) | 🔬 LAB 📖 THEORY | 1 hr |
| 13 | [RBAC & Multi-Tenancy](./Module-13-RBAC-Multi-Tenancy/) | 🔬 LAB | 1.5 hrs |
| 14 | [Pod Security (SCC)](./Module-14-Pod-Security-SCC/) | 🔬 LAB | 1.5 hrs |

---

## 🔑 Key Concepts

### Authentication vs Authorization

| Aspect | Authentication | Authorization |
|--------|---------------|---------------|
| **Question** | Who are you? | What can you do? |
| **OpenShift** | Identity Providers, OAuth | RBAC, SCCs |
| **Result** | User identity | Allowed actions |

### The Security Model

```
User → Authenticates → OpenShift → Checks RBAC → Checks SCC → Action Allowed/Denied
```

---

## 📖 Official Documentation

- [Authentication](https://docs.openshift.com/container-platform/4.14/authentication/understanding-authentication.html)
- [RBAC](https://docs.openshift.com/container-platform/4.14/authentication/using-rbac.html)
- [SCCs](https://docs.openshift.com/container-platform/4.14/authentication/managing-security-context-constraints.html)

---

## ➡️ Start Here

[Begin with Module 12: Authentication →](./Module-12-Authentication-IDP/)
