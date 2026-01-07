# Module 14: Pod Security (Security Context Constraints)

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand Security Context Constraints (SCCs)
- Know why Helm charts fail on OpenShift
- Fix "CreateContainerConfigError" issues
- Safely grant SCC permissions

---

## 📖 Concepts

### What is an SCC?

Security Context Constraints (SCCs) control what a pod can do:

```
┌─────────────────────────────────────────────────────────────┐
│                  SCC Controls                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  • Run as root user?                     ❌ / ✅             │
│  • Run as specific UID?                  ❌ / ✅             │
│  • Access host network?                  ❌ / ✅             │
│  • Access host PID namespace?            ❌ / ✅             │
│  • Access host ports?                    ❌ / ✅             │
│  • Run privileged containers?            ❌ / ✅             │
│  • Use specific volume types?            ❌ / ✅             │
│  • Set capabilities?                     ❌ / ✅             │
│  • Use SELinux labels?                   ❌ / ✅             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Built-in SCCs (Least to Most Privileged)

| SCC | Risk | Description |
|-----|------|-------------|
| `restricted` | Lowest | Default, most secure |
| `restricted-v2` | Lowest | Updated restricted (OCP 4.11+) |
| `nonroot` | Low | Can use any non-root UID |
| `nonroot-v2` | Low | Updated nonroot |
| `hostnetwork` | Medium | Access host network |
| `hostaccess` | High | Access host directories |
| `anyuid` | High | Can run as any UID including root |
| `privileged` | Highest | Full host access |

### Why Pods Fail on OpenShift

```
┌─────────────────────────────────────────────────────────────┐
│                 The Root User Problem                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Helm Chart / Docker Image]                                │
│         │                                                   │
│         │ "I want to run as root (UID 0)"                   │
│         ▼                                                   │
│  [OpenShift Admission Controller]                           │
│         │                                                   │
│         │ "Your ServiceAccount uses 'restricted' SCC"       │
│         │ "Restricted doesn't allow UID 0"                  │
│         ▼                                                   │
│  ❌ CreateContainerConfigError                               │
│         │                                                   │
│         │ "Error: container has runAsNonRoot and image..."  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### SCC Selection Priority

When a pod is created:
1. Kubernetes finds all SCCs the ServiceAccount has access to
2. Sorts by priority and restrictiveness
3. Uses the most restrictive one that allows the pod's requirements

---

## 🔬 Lab: Understanding Default SCC

### Step 1: View SCCs

```bash
# List all SCCs
oc get scc

# View the restricted SCC (default)
oc describe scc restricted

# View in YAML
oc get scc restricted -o yaml
```

### Step 2: Check What SCC a Pod Uses

```bash
# Create a simple pod
oc run test-pod --image=nginx -n default

# Check which SCC it uses
oc get pod test-pod -o yaml | grep -A1 "openshift.io/scc"

# Output: openshift.io/scc: restricted-v2
```

### Step 3: See Why a Pod Fails

```bash
# Try to run an image that requires root
oc run root-nginx --image=nginx --overrides='{"spec":{"containers":[{"name":"nginx","image":"nginx","securityContext":{"runAsUser":0}}]}}'

# Check events (should fail)
oc get events | grep root-nginx

# Check pod status
oc describe pod root-nginx
```

---

## 🔬 Lab: The "CreateContainerConfigError" Problem

### Step 1: Reproduce the Error

```bash
# Create a deployment that wants root
cat <<EOF | oc apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bad-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: bad-app
  template:
    metadata:
      labels:
        app: bad-app
    spec:
      containers:
        - name: app
          image: nginx
          securityContext:
            runAsUser: 0        # Wants root!
EOF

# Check the pod status
oc get pods -l app=bad-app

# Watch for errors
oc describe pod -l app=bad-app | tail -20
```

### Step 2: Understand the Error

Common error messages:
- `Error: container has runAsNonRoot and image has non-numeric user`
- `unable to validate against any security context constraint`
- `forbidden: unable to validate against any security context constraint`

---

## 🔬 Lab: Fixing SCC Issues (The Right Way)

### Option 1: Fix the Image/Deployment (Best)

```yaml
# Modify deployment to not require root
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fixed-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: fixed-app
  template:
    metadata:
      labels:
        app: fixed-app
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          image: nginxinc/nginx-unprivileged  # Use image built for non-root
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
```

### Option 2: Grant anyuid SCC (Use Carefully)

```bash
# Create a ServiceAccount
oc create sa my-app-sa -n myproject

# Grant anyuid SCC to the ServiceAccount
oc adm policy add-scc-to-user anyuid -z my-app-sa -n myproject

# Update deployment to use the ServiceAccount
oc patch deployment my-deployment \
  --patch '{"spec":{"template":{"spec":{"serviceAccountName":"my-app-sa"}}}}'
```

### Option 3: Create Custom SCC (Most Controlled)

```yaml
# Save as custom-scc.yaml
apiVersion: security.openshift.io/v1
kind: SecurityContextConstraints
metadata:
  name: custom-minimal-root
allowHostDirVolumePlugin: false
allowHostIPC: false
allowHostNetwork: false
allowHostPID: false
allowHostPorts: false
allowPrivilegedContainer: false
allowPrivilegeEscalation: false
allowedCapabilities: null
defaultAddCapabilities: null
requiredDropCapabilities:
  - KILL
  - MKNOD
  - SETUID
  - SETGID
fsGroup:
  type: RunAsAny              # Allow any FSGroup
runAsUser:
  type: RunAsAny              # Allow any UID (including 0)
seLinuxContext:
  type: MustRunAs
supplementalGroups:
  type: RunAsAny
volumes:
  - configMap
  - downwardAPI
  - emptyDir
  - persistentVolumeClaim
  - projected
  - secret
priority: 25
```

```bash
# Apply custom SCC
oc apply -f custom-scc.yaml

# Grant to specific ServiceAccount
oc adm policy add-scc-to-user custom-minimal-root -z my-sa -n myproject
```

---

## 🔬 Lab: Troubleshooting SCC Issues

### Diagnostic Commands

```bash
# What SCCs does a ServiceAccount have access to?
oc adm policy who-can use scc anyuid

# What SCC would a pod use if created?
oc adm policy scc-subject-review -f pod.yaml

# Check ServiceAccount's SCC access
oc get rolebindings,clusterrolebindings -o wide | grep scc
```

### Common Issues & Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| `runAsNonRoot: true` mismatch | Image runs as root | Use `anyuid` SCC or fix image |
| `running with UID 0` | Pod wants root | Grant `anyuid` to SA |
| `fsGroup` error | Wrong GID | Set appropriate fsGroup |
| `capabilities` error | Needs CAP_NET_BIND | Add capability to SCC |
| Host path denied | Needs host access | Use `hostaccess` SCC |

### Debugging Workflow

```bash
# 1. Get pod error
oc describe pod <name> | tail -20

# 2. Check current SCC
oc get pod <name> -o yaml | grep scc

# 3. Check ServiceAccount
oc get pod <name> -o yaml | grep serviceAccountName

# 4. Check what SA can access
oc adm policy who-can use scc anyuid | grep <sa-name>

# 5. Test with scc-review
oc adm policy scc-review -z <sa-name> -f pod.yaml
```

---

## 📊 SCC Decision Tree

```
┌─────────────────────────────────────────────────────────────┐
│               Which SCC Do I Need?                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Does the container need root (UID 0)?                      │
│     │                                                       │
│     ├── No → Use 'restricted' (default)                     │
│     │                                                       │
│     └── Yes → Can you fix the image to not need root?       │
│               │                                             │
│               ├── Yes → Fix the image, use 'restricted'     │
│               │                                             │
│               └── No  → Use 'anyuid' on specific SA         │
│                                                             │
│  Does it need host network?                                 │
│     └── Yes → 'hostnetwork' or 'hostaccess'                 │
│                                                             │
│  Does it need ALL privileges?                               │
│     └── Yes → 'privileged' (last resort, monitoring only)   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Key Takeaways

1. **restricted is the default** — And that's a good thing
2. **Most Helm charts need anyuid** — Because they assume root
3. **Grant SCC to ServiceAccount, not user** — Better security
4. **Create custom SCCs** — When built-in ones don't fit
5. **Principle of least privilege** — Don't use privileged unless absolutely necessary

---

## 🧪 Challenge Exercise

You're deploying a legacy app that:
1. Needs to run as UID 1001
2. Requires NET_BIND_SERVICE capability (bind to port 80)
3. Should NOT have any other elevated privileges

Create a custom SCC and deploy the app.

<details>
<summary>💡 Solution</summary>

```yaml
# Custom SCC
apiVersion: security.openshift.io/v1
kind: SecurityContextConstraints
metadata:
  name: legacy-app-scc
allowHostDirVolumePlugin: false
allowHostIPC: false
allowHostNetwork: false
allowHostPID: false
allowHostPorts: false
allowPrivilegedContainer: false
allowPrivilegeEscalation: false
allowedCapabilities:
  - NET_BIND_SERVICE
requiredDropCapabilities:
  - ALL
fsGroup:
  type: MustRunAs
  ranges:
    - min: 1001
      max: 1001
runAsUser:
  type: MustRunAs
  uid: 1001
seLinuxContext:
  type: MustRunAs
supplementalGroups:
  type: MustRunAs
  ranges:
    - min: 1001
      max: 1001
volumes:
  - configMap
  - emptyDir
  - persistentVolumeClaim
  - secret
priority: 25
---
# Apply
# oc apply -f legacy-app-scc.yaml

# Create SA and grant SCC
# oc create sa legacy-sa
# oc adm policy add-scc-to-user legacy-app-scc -z legacy-sa

# Deploy with SA
# oc patch deployment legacy-app --patch '{"spec":{"template":{"spec":{"serviceAccountName":"legacy-sa"}}}}'
```

</details>

---

## ➡️ Next Phase

[Phase 6: Observability →](../../Phase-6-Observability/)
