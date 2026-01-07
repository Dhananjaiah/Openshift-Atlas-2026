# Module 6: The Internal Registry

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand the OpenShift internal registry architecture
- Configure registry storage
- Expose the registry for external access
- Push images from your local machine

---

## 📖 Concepts

### What is the Internal Registry?

OpenShift includes a built-in container registry:

```
┌─────────────────────────────────────────────────────────────┐
│                   Internal Registry Role                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   [Developer]                                               │
│       │                                                     │
│       │ oc new-build / BuildConfig                          │
│       ▼                                                     │
│   ┌───────────────────┐                                     │
│   │   Build Process   │  S2I, Docker, etc.                  │
│   └─────────┬─────────┘                                     │
│             │                                               │
│             │ Push image                                    │
│             ▼                                               │
│   ┌───────────────────┐                                     │
│   │ Internal Registry │  image-registry.openshift-image-... │
│   └─────────┬─────────┘                                     │
│             │                                               │
│             │ Pull image                                    │
│             ▼                                               │
│   ┌───────────────────┐                                     │
│   │   Deployments     │  Your applications                  │
│   └───────────────────┘                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Registry Components

| Component | Location | Purpose |
|-----------|----------|---------|
| Registry Pod | `openshift-image-registry` namespace | Serves images |
| Registry Service | `image-registry.openshift-image-registry.svc` | Internal DNS |
| Registry Route | Created on demand | External access |
| Storage Backend | PVC or Cloud Object Storage | Persistent storage |

### ImageStreams

ImageStreams are OpenShift's way of managing image references:

```yaml
apiVersion: image.openshift.io/v1
kind: ImageStream
metadata:
  name: my-app
  namespace: my-project
spec:
  tags:
    - name: latest
      from:
        kind: DockerImage
        name: quay.io/example/my-app:v1.0
```

**Benefits:**
- Abstract the actual registry location
- Support for triggers (auto-deploy on new image)
- Track multiple tags/versions

---

## 🔬 Lab: Exploring the Registry

### Step 1: Check Registry Status

```bash
# Check the image-registry operator
oc get clusteroperator image-registry

# Check registry pods
oc get pods -n openshift-image-registry

# Check registry configuration
oc get configs.imageregistry.operator.openshift.io cluster -o yaml
```

### Step 2: View Registry Service

```bash
# Internal service
oc get svc -n openshift-image-registry

# Service endpoint
oc get svc image-registry -n openshift-image-registry -o jsonpath='{.spec.clusterIP}'
```

### Step 3: Check Storage Configuration

```bash
# View storage config
oc get configs.imageregistry.operator.openshift.io cluster \
  -o jsonpath='{.spec.storage}' | jq

# For CRC, it uses emptyDir (non-persistent)
# Production should use PVC or object storage
```

---

## 🔬 Lab: Exposing the Registry

To push images from your laptop, you need to expose the registry.

### Step 1: Create a Route

```bash
# Expose the registry with TLS
oc patch configs.imageregistry.operator.openshift.io/cluster \
  --type merge \
  --patch '{"spec":{"defaultRoute":true}}'

# Wait for route to be created
oc get routes -n openshift-image-registry
```

### Step 2: Get the Route URL

```bash
# Store the route
REGISTRY_HOST=$(oc get route default-route -n openshift-image-registry -o jsonpath='{.spec.host}')
echo $REGISTRY_HOST
```

### Step 3: Trust the Certificate (Podman/Docker)

```bash
# Get the certificate
oc get secret router-certs-default -n openshift-ingress \
  -o jsonpath='{.data.tls\.crt}' | base64 -d > registry.crt

# For Podman on Linux:
sudo cp registry.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust

# For Docker Desktop, add to Docker settings
```

### Step 4: Login to the Registry

```bash
# Get a login token
TOKEN=$(oc whoami -t)

# Login with Podman
podman login $REGISTRY_HOST -u $(oc whoami) -p $TOKEN

# Or with Docker
docker login $REGISTRY_HOST -u $(oc whoami) -p $TOKEN
```

---

## 🔬 Lab: Push an Image

### Step 1: Create a Test Project

```bash
# Create namespace
oc new-project registry-demo
```

### Step 2: Tag and Push an Image

```bash
# Pull a test image
podman pull docker.io/library/nginx:alpine

# Tag for OpenShift registry
podman tag nginx:alpine $REGISTRY_HOST/registry-demo/my-nginx:v1

# Push to OpenShift
podman push $REGISTRY_HOST/registry-demo/my-nginx:v1
```

### Step 3: Verify the ImageStream

```bash
# Check ImageStream was created
oc get imagestreams -n registry-demo

# View the image
oc describe imagestream my-nginx -n registry-demo
```

### Step 4: Deploy from Your Image

```bash
# Deploy using the internal reference
oc new-app my-nginx:v1 -n registry-demo

# Or using the full internal path
oc new-app image-registry.openshift-image-registry.svc:5000/registry-demo/my-nginx:v1
```

---

## 🔬 Lab: Using ImageStreams

### Create an ImageStream for External Image

```yaml
# Save as nginx-is.yaml
apiVersion: image.openshift.io/v1
kind: ImageStream
metadata:
  name: nginx-external
  namespace: registry-demo
spec:
  tags:
    - name: latest
      from:
        kind: DockerImage
        name: docker.io/library/nginx:latest
      importPolicy:
        scheduled: true   # Re-check for updates periodically
```

```bash
# Apply it
oc apply -f nginx-is.yaml

# Check import status
oc get imagestream nginx-external -n registry-demo
```

### Set Up Deployment Triggers

```bash
# Create a deployment
oc create deployment nginx-demo --image=image-registry.openshift-image-registry.svc:5000/registry-demo/nginx-external:latest

# View the deployment
oc get deployment nginx-demo -n registry-demo -o yaml | grep -A5 triggers
```

---

## 📋 Registry Configuration Options

### Storage Backends (Theory)

For production, configure proper storage:

```yaml
# AWS S3
spec:
  storage:
    s3:
      bucket: my-registry-bucket
      region: us-east-1

# Azure Blob
spec:
  storage:
    azure:
      accountName: mystorageaccount
      container: registry

# PVC (on-prem)
spec:
  storage:
    pvc:
      claim: registry-pvc
```

### Storage Configuration Example

```yaml
# registry-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: registry-storage
  namespace: openshift-image-registry
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: gp3
```

```bash
# Configure registry to use PVC
oc patch configs.imageregistry.operator.openshift.io cluster \
  --type merge \
  --patch '{"spec":{"storage":{"pvc":{"claim":"registry-storage"}}}}'
```

---

## 🔐 Registry Security

### Image Pull Secrets

```bash
# Link a secret to service account
oc secrets link default my-registry-secret --for=pull

# Or use the builder account
oc secrets link builder my-registry-secret
```

### Allowed Registries

Control which external registries can be used:

```yaml
apiVersion: config.openshift.io/v1
kind: Image
metadata:
  name: cluster
spec:
  allowedRegistriesForImport:
    - domainName: quay.io
    - domainName: registry.redhat.io
```

---

## 📝 Key Takeaways

1. **Internal registry is built-in** — No external registry required
2. **ImageStreams abstract images** — Support triggers and versioning
3. **Expose for external push** — Create a route for laptop access
4. **Use proper storage in prod** — S3/Azure/PVC, not emptyDir
5. **Control allowed registries** — Security through policy

---

## 🧪 Challenge Exercise

1. Create a new project called `image-test`
2. Pull `busybox:latest` locally
3. Push it to the OpenShift registry as `my-busybox:v1`
4. Create a Pod that uses this image
5. Verify the Pod is running

<details>
<summary>💡 Solution</summary>

```bash
# Create project
oc new-project image-test

# Get registry route
REGISTRY=$(oc get route default-route -n openshift-image-registry -o jsonpath='{.spec.host}')

# Pull, tag, push
podman pull busybox:latest
podman tag busybox:latest $REGISTRY/image-test/my-busybox:v1
podman push $REGISTRY/image-test/my-busybox:v1

# Create pod
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: test-busybox
  namespace: image-test
spec:
  containers:
    - name: busybox
      image: image-registry.openshift-image-registry.svc:5000/image-test/my-busybox:v1
      command: ["sleep", "3600"]
EOF

# Verify
oc get pod test-busybox -n image-test
```

</details>

---

## ➡️ Next Phase

[Phase 3: Networking →](../../Phase-3-Networking/)
