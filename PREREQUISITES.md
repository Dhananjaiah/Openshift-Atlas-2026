# 📋 Prerequisites & CRC Setup

## System Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| **CPU** | 4 cores | 6+ cores |
| **RAM** | 16 GB | 32 GB |
| **Disk** | 35 GB | 100 GB |
| **OS** | Windows 10+, macOS 11+, Linux | Latest versions |

---

## 🛠️ CRC Installation

### Step 1: Download CRC

Download from: [Red Hat CRC Downloads](https://console.redhat.com/openshift/create/local)

> **Note:** You need a free Red Hat account to download CRC.

### Step 2: Install & Setup

```powershell
# Extract and add to PATH, then:
crc setup

# This downloads the VM image (~4GB) and configures prerequisites
```

### Step 3: Start CRC

```powershell
# Start with recommended resources
crc start -c 6 -m 16384

# Or with more memory if available
crc start -c 8 -m 24576
```

### Step 4: Access the Cluster

```powershell
# Get login credentials
crc console --credentials

# Login via CLI
oc login -u kubeadmin -p <password> https://api.crc.testing:6443

# Or login as developer
oc login -u developer -p developer https://api.crc.testing:6443
```

---

## 🔧 Required Tools

| Tool | Purpose | Install |
|------|---------|---------|
| **oc** | OpenShift CLI | Bundled with CRC (`crc oc-env`) |
| **kubectl** | Kubernetes CLI | Optional (oc works too) |
| **git** | Version control | [git-scm.com](https://git-scm.com) |
| **VS Code** | Code editor | [code.visualstudio.com](https://code.visualstudio.com) |

### Configure oc CLI

```powershell
# Add oc to your PATH (PowerShell)
& crc oc-env | Invoke-Expression

# Verify
oc version
```

---

## ✅ Verification Checklist

Run these commands to verify your setup:

```bash
# 1. Check CRC status
crc status

# Expected: Running

# 2. Check node status
oc get nodes

# Expected: 
# NAME                 STATUS   ROLES                         AGE
# crc-xxxxx-master-0   Ready    control-plane,master,worker   ...

# 3. Check cluster operators
oc get clusteroperators | grep -v "True.*False.*False"

# Expected: Should return nothing (all operators healthy)

# 4. Check you can create a project
oc new-project test-project
oc delete project test-project
```

---

## 🔴 Common Issues

### Issue: Not enough memory
```
Error: Requested memory is less than...
```
**Fix:** Increase memory allocation:
```powershell
crc config set memory 16384
crc stop && crc start
```

### Issue: DNS resolution fails
```
Error: could not resolve host: api.crc.testing
```
**Fix:** Check `/etc/hosts` or run:
```powershell
crc ip  # Get the CRC IP
# Add to hosts file: <IP> api.crc.testing
```

### Issue: Certificate errors
**Fix:** Run:
```powershell
oc login --insecure-skip-tls-verify ...
```

---

## 🎓 Skill Prerequisites

Before starting this course, you should understand:

- ✅ Linux command line basics
- ✅ Container concepts (Docker/Podman)
- ✅ Basic Kubernetes (Pods, Deployments, Services, Namespaces)
- ✅ YAML syntax
- ✅ Basic networking (TCP/IP, DNS, HTTP)

If you need a Kubernetes refresher, complete a basic Kubernetes tutorial first.

---

## ➡️ Next Steps

Once your CRC is running and verified:

1. [Start with Module 1: The Architecture of OCP 4](./Phase-1-Architecture-Installation/Module-01-Architecture-OCP4/)
2. Or review the [Full Course Outline](./course-outline.md)

---

> **Pro Tip:** Keep CRC running in the background during the course. Use `crc stop` only when not studying to save resources.
