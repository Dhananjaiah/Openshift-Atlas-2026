# Module 8: Ingress & Egress (Getting Traffic In/Out)

## 🔬 LAB + 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Create and configure Routes for external access
- Understand TLS termination options
- Configure Egress IPs for outbound traffic
- Implement Router Sharding for multi-tenant scenarios

---

## 📖 Concepts

### Ingress: Getting Traffic IN

```
┌─────────────────────────────────────────────────────────────┐
│                 External Traffic Flow                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Internet User]                                            │
│        │                                                    │
│        │ HTTPS://myapp.apps.cluster.example.com             │
│        ▼                                                    │
│  ┌───────────────┐                                          │
│  │   External LB │  (Cloud LoadBalancer or F5/HAProxy)      │
│  └───────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │ Ingress Router│  HAProxy pods (openshift-ingress)        │
│  │  (Port 443)   │                                          │
│  └───────┬───────┘                                          │
│          │ Route matching by hostname/path                  │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │    Service    │  ClusterIP endpoints                     │
│  └───────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │     Pods      │  Your application                        │
│  └───────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Routes vs Ingress

| Feature | Route (OpenShift) | Ingress (Kubernetes) |
|---------|-------------------|---------------------|
| **Native to** | OpenShift | Kubernetes |
| **TLS Config** | Rich options | Basic |
| **Annotations** | OpenShift-specific | Controller-specific |
| **Recommended** | ✅ Yes in OpenShift | Works, but Route is better |

### TLS Termination Types

| Type | TLS At | Backend Connection | Use Case |
|------|--------|-------------------|----------|
| **Edge** | Router | HTTP (unencrypted) | Most common, simplest |
| **Passthrough** | Pod | HTTPS (end-to-end) | App manages its own certs |
| **Re-encrypt** | Router | HTTPS (re-encrypted) | Security requirement |

```
Edge:        Client ──HTTPS──► Router ──HTTP──► Pod
Passthrough: Client ──HTTPS──────────────────► Pod
Re-encrypt:  Client ──HTTPS──► Router ──HTTPS──► Pod
```

---

## 🔬 Lab: Creating Routes

### Step 1: Deploy a Test Application

```bash
# Create project
oc new-project ingress-demo

# Deploy nginx
oc create deployment nginx --image=nginx
oc expose deployment nginx --port=80

# Verify service
oc get svc nginx
```

### Step 2: Create an Edge Route

```bash
# Simple route (Edge termination by default)
oc expose svc nginx --name=nginx-edge

# Check the route
oc get route nginx-edge

# Access URL (uses cluster wildcard cert)
curl -k https://$(oc get route nginx-edge -o jsonpath='{.spec.host}')
```

### Step 3: Create Route with Custom TLS (Edge)

```yaml
# Save as nginx-tls-route.yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: nginx-custom-tls
spec:
  host: nginx-secure.apps.crc.testing
  to:
    kind: Service
    name: nginx
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect  # HTTP → HTTPS
    # For custom certs (optional):
    # certificate: |
    #   -----BEGIN CERTIFICATE-----
    #   ...
    # key: |
    #   -----BEGIN PRIVATE KEY-----
    #   ...
```

```bash
oc apply -f nginx-tls-route.yaml
```

### Step 4: Create Passthrough Route

For passthrough, the app must serve TLS itself:

```yaml
# Save as nginx-passthrough.yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: nginx-passthrough
spec:
  host: nginx-passthrough.apps.crc.testing
  to:
    kind: Service
    name: nginx
    weight: 100
  tls:
    termination: passthrough
```

### Step 5: Path-Based Routing

```yaml
# Route different paths to different services
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: api-route
spec:
  host: myapp.apps.crc.testing
  path: /api            # Only match /api/*
  to:
    kind: Service
    name: api-service
---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: web-route
spec:
  host: myapp.apps.crc.testing
  path: /               # Everything else
  to:
    kind: Service
    name: web-service
```

---

## 🔬 Lab: Route Annotations

### Timeouts and Connection Settings

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: nginx-annotated
  annotations:
    # Connection timeout
    haproxy.router.openshift.io/timeout: 60s
    
    # Rate limiting
    haproxy.router.openshift.io/rate-limit-connections: "true"
    haproxy.router.openshift.io/rate-limit-connections.rate-http: "100"
    
    # IP Whitelisting
    haproxy.router.openshift.io/ip_whitelist: "192.168.1.0/24 10.0.0.0/8"
    
    # Cookie-based session affinity
    haproxy.router.openshift.io/balance: roundrobin
    haproxy.router.openshift.io/disable_cookies: "false"
spec:
  host: nginx-special.apps.crc.testing
  to:
    kind: Service
    name: nginx
  tls:
    termination: edge
```

### Useful Annotations Table

| Annotation | Purpose |
|------------|---------|
| `haproxy.router.openshift.io/timeout` | Backend connection timeout |
| `haproxy.router.openshift.io/ip_whitelist` | Allowed source IPs |
| `haproxy.router.openshift.io/rate-limit-*` | Rate limiting options |
| `haproxy.router.openshift.io/rewrite-target` | URL rewriting |
| `router.openshift.io/cookie_name` | Session affinity cookie |

---

## 📖 Egress: Getting Traffic OUT

### The Problem

Your pods need to access external resources, but:
- External firewalls need to whitelist IPs
- Pod IPs change constantly
- You need predictable source IPs

### Egress IP Solution

```
┌─────────────────────────────────────────────────────────────┐
│                  Egress IP Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Pod in namespace "finance"]                               │
│        │                                                    │
│        │ Outbound connection                                │
│        ▼                                                    │
│  ┌───────────────┐                                          │
│  │   OVN/SDN     │  SNAT to Egress IP                       │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ Source IP: 10.20.30.40 (Egress IP)               │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │ External DB   │  Firewall allows 10.20.30.40             │
│  └───────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Egress IP Configuration (Theory - Not on CRC)

```yaml
# 1. Assign Egress IPs to nodes
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: finance-egress
spec:
  egressIPs:
    - 10.20.30.40
    - 10.20.30.41
  namespaceSelector:
    matchLabels:
      egress: finance
  
---
# 2. Label the namespace
# oc label namespace finance egress=finance
```

### Egress Firewall (Controlling Outbound)

```yaml
# Restrict what namespaces can access externally
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: restricted-ns
spec:
  egress:
    - type: Allow
      to:
        cidrSelector: 10.0.0.0/8        # Allow internal
    - type: Allow
      to:
        dnsName: api.github.com          # Allow specific DNS
    - type: Deny
      to:
        cidrSelector: 0.0.0.0/0          # Deny everything else
```

---

## 📖 Router Sharding (Theory)

For large clusters or multi-tenant scenarios, you can run multiple routers:

```
┌─────────────────────────────────────────────────────────────┐
│                    Router Sharding                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  External LB (*.apps.cluster.com)                           │
│        │                                                    │
│        ├─────────────┬─────────────┐                        │
│        ▼             ▼             ▼                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                   │
│  │ Default  │  │ Tenant-A │  │ Tenant-B │                   │
│  │  Router  │  │  Router  │  │  Router  │                   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘                   │
│       │             │             │                         │
│       │             │             │                         │
│  All routes    Routes with    Routes with                   │
│                label:         label:                        │
│                tenant=A       tenant=B                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### IngressController for Sharding

```yaml
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: tenant-a-router
  namespace: openshift-ingress-operator
spec:
  domain: tenant-a.apps.cluster.example.com
  replicas: 2
  routeSelector:
    matchLabels:
      tenant: a
  namespaceSelector:
    matchLabels:
      tenant: a
  nodePlacement:
    nodeSelector:
      matchLabels:
        node-role.kubernetes.io/worker: ""
```

---

## 🔬 Lab: Check Router Configuration

```bash
# View default IngressController
oc get ingresscontroller default -n openshift-ingress-operator -o yaml

# Check router pods
oc get pods -n openshift-ingress

# View router logs
oc logs -l ingresscontroller.operator.openshift.io/deployment-ingresscontroller=default \
  -n openshift-ingress --tail=20

# Check external IP (if cloud)
oc get svc -n openshift-ingress
```

---

## 📝 Key Takeaways

1. **Routes > Ingress** — Use Routes in OpenShift for more features
2. **Three TLS types** — Edge (common), Passthrough (app handles TLS), Re-encrypt
3. **Annotations customize behavior** — Timeouts, rate limits, IP whitelists
4. **Egress IPs for predictable outbound** — Firewall-friendly external access
5. **Router sharding for scale** — Multiple routers for different tenants/domains

---

## 🧪 Challenge Exercise

1. Create a deployment with 2 replicas
2. Create a Route with session affinity (sticky sessions)
3. Add a 30-second timeout
4. Whitelist only your IP address

<details>
<summary>💡 Solution</summary>

```bash
# Create deployment
oc create deployment myapp --image=nginx --replicas=2
oc expose deployment myapp --port=80

# Create route with annotations
cat <<EOF | oc apply -f -
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: myapp-sticky
  annotations:
    haproxy.router.openshift.io/balance: roundrobin
    haproxy.router.openshift.io/disable_cookies: "false"
    haproxy.router.openshift.io/timeout: 30s
    haproxy.router.openshift.io/ip_whitelist: "$(curl -s ifconfig.me)/32"
spec:
  host: myapp-sticky.apps.crc.testing
  to:
    kind: Service
    name: myapp
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
EOF
```

</details>

---

## ➡️ Next Module

[Module 9: Network Security →](../Module-09-Network-Security/)
