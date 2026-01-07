# 📋 OpenShift CLI Cheatsheet

## Quick Reference for Daily Operations

---

## 🔐 Authentication

```bash
# Login
oc login -u <user> -p <password> <api-url>
oc login --token=<token> <api-url>

# Current user
oc whoami
oc whoami --show-server
oc whoami --show-token

# Logout
oc logout
```

---

## 📁 Projects/Namespaces

```bash
# List projects
oc projects
oc get projects

# Switch project
oc project <name>

# Create project
oc new-project <name>
oc new-project <name> --display-name="Display Name"

# Delete project
oc delete project <name>
```

---

## 🚀 Application Deployment

```bash
# Deploy from image
oc new-app <image>
oc new-app nginx --name=myapp

# Deploy from Git (S2I)
oc new-app <builder>~<git-url>
oc new-app nodejs:18~https://github.com/user/repo.git

# Create deployment
oc create deployment <name> --image=<image>

# Expose service
oc expose svc/<service-name>
oc expose svc/<service-name> --hostname=custom.domain.com
```

---

## 📊 Viewing Resources

```bash
# Get resources
oc get pods
oc get all
oc get pods -o wide
oc get pods -o yaml

# Describe
oc describe pod <name>

# Events
oc get events --sort-by='.lastTimestamp'

# Logs
oc logs <pod>
oc logs -f <pod>              # Follow
oc logs <pod> -c <container>  # Specific container
oc logs <pod> --previous      # Previous container
```

---

## 🔧 Pod Operations

```bash
# Execute command
oc exec <pod> -- <command>
oc exec -it <pod> -- /bin/bash

# Copy files
oc cp <pod>:/path/file ./local
oc cp ./local <pod>:/path/file

# Port forward
oc port-forward <pod> 8080:80

# Debug
oc debug <pod>
oc debug node/<node-name>
```

---

## 📈 Scaling

```bash
# Scale deployment
oc scale deployment/<name> --replicas=3

# Autoscale
oc autoscale deployment/<name> --min=2 --max=10 --cpu-percent=80
```

---

## 🏗️ Builds

```bash
# Start build
oc start-build <buildconfig>
oc start-build <buildconfig> --follow

# View build logs
oc logs -f build/<build-name>

# Cancel build
oc cancel-build <build-name>
```

---

## 🖼️ Images & Registry

```bash
# List imagestreams
oc get imagestreams

# Tag image
oc tag <source> <dest>
oc tag myapp:latest myapp:v1.0

# Import image
oc import-image <name> --from=<registry/image> --confirm
```

---

## 🔐 RBAC & Security

```bash
# Add role to user
oc adm policy add-role-to-user <role> <user>
oc adm policy add-role-to-user admin developer -n myproject

# Add cluster role
oc adm policy add-cluster-role-to-user cluster-admin <user>

# Add SCC to service account
oc adm policy add-scc-to-user <scc> -z <serviceaccount>

# Check permissions
oc auth can-i <verb> <resource>
oc auth can-i create pods
oc auth can-i --list
```

---

## 🌐 Networking

```bash
# Get routes
oc get routes

# Create route
oc expose svc/<service>
oc create route edge --service=<service>

# Get services
oc get svc
```

---

## 💾 Storage

```bash
# List PVCs
oc get pvc

# Create PVC
oc set volume deployment/<name> --add --claim-size=1Gi --mount-path=/data
```

---

## 🔍 Troubleshooting

```bash
# Pod not starting?
oc describe pod <name>
oc get events

# SCC issues?
oc get pod <name> -o yaml | grep scc

# Check operator status
oc get clusteroperators
oc get co

# Node issues
oc adm top nodes
oc describe node <name>

# API resources
oc api-resources
```

---

## 📋 Common Patterns

```bash
# Delete all in namespace
oc delete all --all -n <namespace>

# Get all resource types
oc get all

# Watch resources
oc get pods -w

# JSON/YAML output
oc get pod <name> -o yaml
oc get pod <name> -o json
oc get pods -o jsonpath='{.items[*].metadata.name}'

# Labels
oc get pods -l app=myapp
oc label pod <name> env=prod
```

---

## 🎛️ Cluster Admin

```bash
# Cluster operators
oc get clusteroperators

# Cluster version
oc get clusterversion

# Nodes
oc get nodes
oc adm cordon <node>
oc adm uncordon <node>
oc adm drain <node> --ignore-daemonsets

# Machine configs
oc get machineconfigs
oc get machineconfigpools
```

---

> **Tip:** Use `oc explain <resource>` to get field documentation!
