# Module 17: Builds & ImageStreams

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand BuildConfig types (S2I, Docker, Custom)
- Build applications from source code
- Work with ImageStreams and tags
- Configure automatic triggers for CI/CD

---

## 📖 Concepts

### OpenShift Build Strategies

| Strategy | Input | Output | Use Case |
|----------|-------|--------|----------|
| **Source (S2I)** | Source code | Container image | No Dockerfile needed |
| **Docker** | Dockerfile + context | Container image | Custom Dockerfiles |
| **Pipeline** | Jenkinsfile | N/A | CI/CD orchestration |
| **Custom** | Custom builder image | Varies | Special requirements |

### Source-to-Image (S2I) Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    S2I Build Flow                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Git Repository]                                           │
│        │                                                    │
│        │ 1. Clone source code                               │
│        ▼                                                    │
│  ┌───────────────┐                                          │
│  │  S2I Builder  │  (e.g., nodejs:18, python:3.11)          │
│  │    Image      │                                          │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ 2. Inject source into builder                    │
│          │ 3. Run assemble script                           │
│          │ 4. Commit as new image                           │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │ Output Image  │  Your app, ready to run                  │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ 5. Push to ImageStream                           │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │ ImageStream   │  myapp:latest                            │
│  └───────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### ImageStreams

ImageStreams are OpenShift's way to manage container images:

```yaml
apiVersion: image.openshift.io/v1
kind: ImageStream
metadata:
  name: myapp
spec:
  tags:
    - name: latest
      from:
        kind: DockerImage
        name: registry.example.com/myapp:v1.0
    - name: v1.0
      from:
        kind: ImageStreamTag
        name: myapp:latest
```

**Benefits:**
- Track image history
- Trigger deployments on new images
- Abstract registry locations
- Maintain multiple versions

---

## 🔬 Lab: S2I Build from Git

### Step 1: Create Project

```bash
oc new-project builds-demo
```

### Step 2: Build from Git (Simple)

```bash
# Build a Node.js app from GitHub
oc new-app nodejs:18~https://github.com/sclorg/nodejs-ex.git

# Watch the build
oc logs -f buildconfig/nodejs-ex

# Check resources created
oc get all
```

### Step 3: Understand What Was Created

```bash
# BuildConfig (build definition)
oc get buildconfig nodejs-ex -o yaml

# ImageStream (output image tracking)
oc get imagestream nodejs-ex

# Build (the actual build instance)
oc get builds

# Deployment (using the built image)
oc get deployment nodejs-ex
```

### Step 4: Trigger a New Build

```bash
# Start a new build manually
oc start-build nodejs-ex

# Watch it
oc logs -f build/nodejs-ex-2

# Check build history
oc get builds
```

---

## 🔬 Lab: BuildConfig Deep Dive

### Create a Custom BuildConfig

```yaml
# Save as custom-buildconfig.yaml
apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: custom-app
spec:
  source:
    type: Git
    git:
      uri: https://github.com/sclorg/nodejs-ex.git
      ref: master                    # Branch
    contextDir: /                    # Directory in repo
  strategy:
    type: Source
    sourceStrategy:
      from:
        kind: ImageStreamTag
        namespace: openshift
        name: nodejs:18-ubi8
      env:
        - name: NPM_RUN
          value: "start"
  output:
    to:
      kind: ImageStreamTag
      name: custom-app:latest
  triggers:
    - type: ConfigChange           # Build on config change
    - type: ImageChange            # Build when base image updates
    - github:                      # Webhook trigger
        secret: mysecret123
      type: GitHub
```

```bash
# Create ImageStream first
oc create imagestream custom-app

# Apply BuildConfig
oc apply -f custom-buildconfig.yaml

# Start build
oc start-build custom-app
```

### Build with Environment Variables

```bash
# Pass build-time variables
oc start-build custom-app --env="DEBUG=true"

# Or in BuildConfig
spec:
  strategy:
    sourceStrategy:
      env:
        - name: NPM_MIRROR
          value: "https://registry.npmjs.org"
```

---

## 🔬 Lab: Docker Strategy Build

### Create Dockerfile-based Build

```yaml
# Save as docker-build.yaml
apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: docker-build-demo
spec:
  source:
    type: Git
    git:
      uri: https://github.com/openshift/ruby-hello-world.git
    dockerfile: |
      FROM registry.access.redhat.com/ubi8/ruby-30
      COPY . /opt/app-root/src
      RUN bundle install
      EXPOSE 8080
      CMD ["ruby", "app.rb"]
  strategy:
    type: Docker
    dockerStrategy:
      from:
        kind: ImageStreamTag
        namespace: openshift
        name: ruby:3.0-ubi8
  output:
    to:
      kind: ImageStreamTag
      name: docker-build-demo:latest
```

---

## 🔬 Lab: ImageStream Triggers

### Auto-Deploy on New Image

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auto-deploy-demo
  annotations:
    image.openshift.io/triggers: |
      [{"from":{"kind":"ImageStreamTag","name":"myapp:latest"},"fieldPath":"spec.template.spec.containers[?(@.name=='app')].image"}]
spec:
  replicas: 2
  selector:
    matchLabels:
      app: auto-deploy-demo
  template:
    metadata:
      labels:
        app: auto-deploy-demo
    spec:
      containers:
        - name: app
          image: myapp:latest        # Will be replaced by trigger
          ports:
            - containerPort: 8080
```

### Check ImageStream Tags

```bash
# List all tags
oc get imagestream myapp -o jsonpath='{.spec.tags[*].name}'

# View tag history
oc describe imagestream myapp

# Get image SHA
oc get imagestreamtag myapp:latest -o jsonpath='{.image.dockerImageReference}'
```

### Tag Images

```bash
# Tag latest as v1.0
oc tag myapp:latest myapp:v1.0

# Tag from external registry
oc tag docker.io/library/nginx:latest myapp:nginx

# Delete a tag
oc tag -d myapp:old-version
```

---

## 🔬 Lab: Webhook Triggers

### Get Webhook URL

```bash
# Get webhook secret
oc get bc custom-app -o jsonpath='{.spec.triggers[?(@.type=="GitHub")].github.secret}'

# Get webhook URL
oc describe bc custom-app | grep -A1 "Webhook GitHub"
```

### Configure in GitHub

1. Go to repository Settings → Webhooks
2. Add webhook URL from OpenShift
3. Set Content-Type: `application/json`
4. Select "Just the push event"

### Simulate Webhook

```bash
# Trigger via CLI (simulates webhook)
oc start-build custom-app

# Or use generic webhook
curl -k -X POST \
  "https://api.crc.testing:6443/apis/build.openshift.io/v1/namespaces/builds-demo/buildconfigs/custom-app/webhooks/mysecret123/generic"
```

---

## 📝 Key Takeaways

1. **S2I is magic** — Build from source without Dockerfiles
2. **BuildConfigs are reusable** — Define once, build many times
3. **ImageStreams track versions** — History and triggers
4. **Triggers enable CI/CD** — Auto-build and auto-deploy
5. **Webhooks connect to Git** — Push-triggered builds

---

## 🧪 Challenge Exercise

1. Fork a sample Node.js app on GitHub
2. Create a BuildConfig that builds from your fork
3. Set up a GitHub webhook
4. Create a Deployment that auto-deploys on new images
5. Push a change and watch the pipeline

<details>
<summary>💡 Solution Outline</summary>

```bash
# Create BuildConfig
oc new-app nodejs:18~https://github.com/YOUR-USER/nodejs-ex.git

# Get webhook URL
oc describe bc nodejs-ex | grep Webhook

# Configure GitHub webhook with that URL

# Annotate deployment for auto-trigger
oc set triggers deployment/nodejs-ex --from-image=nodejs-ex:latest -c nodejs-ex

# Make a change, push, and watch:
oc get builds -w
oc get pods -w
```

</details>

---

## ➡️ Next Module

[Module 18: Resource Constraints →](../Module-18-Resource-Constraints/)
