# Module 13: RBAC & Multi-Tenancy

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Master RBAC concepts: Roles, ClusterRoles, Bindings
- Implement multi-tenancy patterns
- Create project requester workflows
- Audit user actions

---

## 📖 Concepts

### RBAC Building Blocks

```
┌─────────────────────────────────────────────────────────────┐
│                      RBAC Model                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  WHO                          WHAT                          │
│  ┌─────────┐                  ┌─────────┐                   │
│  │  User   │                  │  Role   │  (namespace)      │
│  │  Group  │◄────Binding────►│  Cluster│  (cluster-wide)   │
│  │  SA     │                  │  Role   │                   │
│  └─────────┘                  └─────────┘                   │
│       │                            │                        │
│       │                            │                        │
│       └────────────────────────────┘                        │
│                     │                                       │
│                     ▼                                       │
│              CAN PERFORM ACTIONS                            │
│              (verbs on resources)                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Role vs ClusterRole

| Type | Scope | Use Case |
|------|-------|----------|
| **Role** | Namespace | Project-specific permissions |
| **ClusterRole** | Cluster-wide | Global permissions, cluster resources |

### RoleBinding vs ClusterRoleBinding

| Type | Scope | Binds To |
|------|-------|----------|
| **RoleBinding** | Namespace | Role or ClusterRole (in that namespace) |
| **ClusterRoleBinding** | Cluster-wide | ClusterRole (everywhere) |

### Common Built-in Roles

| Role | Permissions |
|------|-------------|
| `cluster-admin` | Everything (superuser) |
| `admin` | Full access to project (except quotas) |
| `edit` | Create/modify resources (no RBAC) |
| `view` | Read-only access |
| `self-provisioner` | Can create projects |
| `basic-user` | Read own user info |

---

## 🔬 Lab: Exploring Existing RBAC

### Step 1: View ClusterRoles

```bash
# List all cluster roles
oc get clusterroles | head -20

# View a specific cluster role
oc describe clusterrole admin

# View in YAML format
oc get clusterrole view -o yaml
```

### Step 2: View Current User's Permissions

```bash
# What can I do in current namespace?
oc auth can-i --list

# Can I do specific actions?
oc auth can-i create pods
oc auth can-i delete nodes
oc auth can-i '*' '*'  # Cluster admin check

# What can a specific user do?
oc auth can-i get pods --as=developer
```

### Step 3: View Bindings

```bash
# Cluster role bindings
oc get clusterrolebindings | grep -E "admin|cluster"

# Role bindings in a project
oc get rolebindings -n default

# Who has admin in a project?
oc describe rolebinding admin -n myproject
```

---

## 🔬 Lab: Creating Custom Roles

### Create a Read-Only Logs Role

```yaml
# Save as role-log-reader.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: log-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list"]
```

```bash
# Create the role
oc apply -f role-log-reader.yaml

# Bind it to a user
oc create rolebinding log-reader-binding \
  --role=log-reader \
  --user=developer \
  -n default
```

### Create a Deployment Manager Role

```yaml
# Save as role-deployment-manager.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployment-manager
  namespace: default
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["services"]
    verbs: ["get", "list", "create", "update", "delete"]
```

### Create a ClusterRole for Viewing Across Namespaces

```yaml
# Save as clusterrole-namespace-viewer.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: namespace-viewer
rules:
  - apiGroups: [""]
    resources: ["namespaces", "pods"]
    verbs: ["get", "list", "watch"]
```

```bash
# Create ClusterRoleBinding
oc create clusterrolebinding viewer-can-see-all \
  --clusterrole=namespace-viewer \
  --user=viewer
```

---

## 🔬 Lab: Multi-Tenancy Setup

### Create Tenant Structure

```bash
# Create tenant namespaces
oc new-project tenant-finance
oc new-project tenant-marketing
oc new-project tenant-engineering

# Label for organization
oc label namespace tenant-finance tenant=finance
oc label namespace tenant-marketing tenant=marketing
oc label namespace tenant-engineering tenant=engineering
```

### Create Tenant Admin Groups

```bash
# Create groups
oc adm groups new finance-admins
oc adm groups new marketing-admins
oc adm groups new engineering-admins

# Add users to groups
oc adm groups add-users finance-admins user1 user2
oc adm groups add-users marketing-admins user3 user4
oc adm groups add-users engineering-admins user5 user6
```

### Bind Roles to Groups

```bash
# Finance admins can manage finance namespace
oc adm policy add-role-to-group admin finance-admins -n tenant-finance

# Marketing admins can manage marketing namespace
oc adm policy add-role-to-group admin marketing-admins -n tenant-marketing

# Engineering admins can manage engineering namespace
oc adm policy add-role-to-group admin engineering-admins -n tenant-engineering
```

### Cross-Tenant Viewing (Optional)

```bash
# Finance can VIEW engineering (but not modify)
oc adm policy add-role-to-group view finance-admins -n tenant-engineering
```

---

## 🔬 Lab: Project Self-Service

### How Self-Provisioning Works

By default, authenticated users can create projects:

```bash
# Check if self-provisioner is enabled
oc get clusterrolebinding self-provisioners
```

### Disable Self-Provisioning

```bash
# Remove self-provisioner from all authenticated users
oc patch clusterrolebinding self-provisioners \
  --type json \
  --patch '[{"op": "remove", "path": "/subjects"}]'
```

### Enable for Specific Group Only

```bash
# Create a group for project creators
oc adm groups new project-creators

# Add the role to the group only
oc adm policy add-cluster-role-to-group self-provisioner project-creators

# Add specific users
oc adm groups add-users project-creators trusted-user
```

### Project Request Template

Customize what happens when users create projects:

```yaml
# Save as project-template.yaml
apiVersion: template.openshift.io/v1
kind: Template
metadata:
  name: project-request
  namespace: openshift-config
objects:
  - apiVersion: project.openshift.io/v1
    kind: Project
    metadata:
      name: ${PROJECT_NAME}
      annotations:
        openshift.io/description: ${PROJECT_DESCRIPTION}
        openshift.io/display-name: ${PROJECT_DISPLAYNAME}
        openshift.io/requester: ${PROJECT_REQUESTING_USER}
  
  # Add default NetworkPolicy
  - apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: deny-from-other-namespaces
      namespace: ${PROJECT_NAME}
    spec:
      podSelector: {}
      ingress:
        - from:
            - podSelector: {}
  
  # Add default ResourceQuota
  - apiVersion: v1
    kind: ResourceQuota
    metadata:
      name: default-quota
      namespace: ${PROJECT_NAME}
    spec:
      hard:
        pods: "10"
        requests.cpu: "4"
        requests.memory: 8Gi

parameters:
  - name: PROJECT_NAME
  - name: PROJECT_DISPLAYNAME
  - name: PROJECT_DESCRIPTION
  - name: PROJECT_REQUESTING_USER
```

---

## 🔬 Lab: Auditing

### View API Audit Logs

```bash
# API server audit logs
oc adm node-logs --role=master --path=kube-apiserver/

# OpenShift API server logs
oc adm node-logs --role=master --path=openshift-apiserver/
```

### Check Who Did What

```bash
# View events in a namespace
oc get events -n default --sort-by='.lastTimestamp'

# Events for a specific resource
oc describe pod mypod | grep -A 10 Events

# Check role binding changes
oc get rolebindings -o yaml | grep -A 5 "lastTransitionTime"
```

### Using oc adm policy remove-*

```bash
# Remove role from user
oc adm policy remove-role-from-user edit developer -n myproject

# Remove cluster role
oc adm policy remove-cluster-role-from-user cluster-admin baduser

# List who has a role
oc adm policy who-can create pods -n myproject
```

---

## 📊 RBAC Patterns

### Pattern 1: Team Lead + Members

```yaml
# Team lead gets admin
oc adm policy add-role-to-user admin team-lead -n team-project

# Team members get edit
oc adm policy add-role-to-group edit team-members -n team-project
```

### Pattern 2: Security Reviewer

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: security-reviewer
rules:
  - apiGroups: [""]
    resources: ["pods", "secrets", "serviceaccounts"]
    verbs: ["get", "list"]
  - apiGroups: ["rbac.authorization.k8s.io"]
    resources: ["roles", "rolebindings"]
    verbs: ["get", "list"]
  - apiGroups: ["security.openshift.io"]
    resources: ["securitycontextconstraints"]
    verbs: ["get", "list"]
```

### Pattern 3: CI/CD Service Account

```yaml
# Create service account for CI/CD
oc create sa cicd-deployer -n production

# Give specific permissions
oc adm policy add-role-to-user edit -z cicd-deployer -n production
```

---

## 📝 Key Takeaways

1. **Least privilege principle** — Grant minimum required permissions
2. **Use groups over users** — Easier to manage at scale
3. **ClusterRole for reusability** — Define once, bind in multiple places
4. **Audit regularly** — Check who has what access
5. **Control self-provisioning** — Don't let everyone create projects

---

## 🧪 Challenge Exercise

Design RBAC for this scenario:
- 3 teams: Frontend, Backend, DevOps
- Each team has their own namespace
- DevOps can view ALL namespaces
- Backend can view Frontend namespace
- Only DevOps can create Secrets

<details>
<summary>💡 Solution</summary>

```bash
# Create namespaces
oc new-project team-frontend
oc new-project team-backend
oc new-project team-devops

# Create groups
oc adm groups new frontend-team
oc adm groups new backend-team  
oc adm groups new devops-team

# Team admins for own namespace
oc adm policy add-role-to-group admin frontend-team -n team-frontend
oc adm policy add-role-to-group admin backend-team -n team-backend
oc adm policy add-role-to-group admin devops-team -n team-devops

# DevOps can view all namespaces
oc adm policy add-cluster-role-to-group view devops-team

# Backend can view frontend
oc adm policy add-role-to-group view backend-team -n team-frontend

# Only DevOps can create secrets (remove from others)
# Create a custom role without secret creation
cat <<EOF | oc apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: edit-no-secrets
  namespace: team-frontend
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["*"]
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list"]  # Can view but not create
EOF
```

</details>

---

## ➡️ Next Module

[Module 14: Pod Security (SCC) →](../Module-14-Pod-Security-SCC/)
