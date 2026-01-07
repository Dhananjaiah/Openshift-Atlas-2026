# Module 15: The Monitoring Stack

## 🔬 LAB MODULE

---

## 🎯 Learning Objectives

- Understand the OpenShift monitoring architecture
- Enable User Workload Monitoring
- Write PromQL queries
- Configure alerts with AlertManager

---

## 📖 Concepts

### Monitoring Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                OpenShift Monitoring Stack                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              openshift-monitoring                       │ │
│  │                                                         │ │
│  │  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐   │ │
│  │  │ Prometheus  │  │ AlertManager │  │    Grafana    │   │ │
│  │  │  (cluster)  │  │              │  │  (read-only)  │   │ │
│  │  └──────┬──────┘  └──────────────┘  └───────────────┘   │ │
│  │         │                                               │ │
│  │         │ Scrapes metrics from                          │ │
│  │         ▼                                               │ │
│  │  ┌─────────────────────────────────────────────────────┐ │ │
│  │  │  Cluster Components: API, etcd, nodes, operators   │ │ │
│  │  └─────────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │          openshift-user-workload-monitoring             │ │
│  │                                                         │ │
│  │  ┌─────────────┐  ┌──────────────┐                      │ │
│  │  │ Prometheus  │  │ Thanos Ruler │                      │ │
│  │  │   (user)    │  │              │                      │ │
│  │  └──────┬──────┘  └──────────────┘                      │ │
│  │         │                                               │ │
│  │         │ Scrapes YOUR apps                             │ │
│  │         ▼                                               │ │
│  │  ┌─────────────────────────────────────────────────────┐ │ │
│  │  │  Your Applications with /metrics endpoints         │ │ │
│  │  └─────────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Key Components

| Component | Purpose | Namespace |
|-----------|---------|-----------|
| **Prometheus** | Metrics collection & storage | openshift-monitoring |
| **Alertmanager** | Alert routing & notifications | openshift-monitoring |
| **Thanos** | Long-term storage, federation | openshift-monitoring |
| **Grafana** | Dashboards (read-only) | openshift-monitoring |
| **User Prometheus** | Your app metrics | openshift-user-workload-monitoring |

---

## 🔬 Lab: Explore Built-in Monitoring

### Step 1: Check Monitoring Pods

```bash
# View cluster monitoring pods
oc get pods -n openshift-monitoring

# View user workload monitoring pods (may not exist yet)
oc get pods -n openshift-user-workload-monitoring
```

### Step 2: Access Monitoring UI

```bash
# Open the web console
crc console

# Navigate: Observe → Metrics
# Or: Observe → Dashboards
```

### Step 3: Basic PromQL Queries

In the Metrics tab, try these queries:

```promql
# CPU usage by node
node_cpu_seconds_total

# Memory by pod
container_memory_usage_bytes{namespace="openshift-monitoring"}

# API server request rate
rate(apiserver_request_total[5m])

# Pods not ready
kube_pod_status_ready{condition="false"}
```

---

## 🔬 Lab: Enable User Workload Monitoring

By default, only cluster components are monitored. Enable for your apps:

### Step 1: Create ConfigMap

```yaml
# Save as enable-user-monitoring.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
```

```bash
# Apply
oc apply -f enable-user-monitoring.yaml

# Wait for pods to appear
oc get pods -n openshift-user-workload-monitoring -w
```

### Step 2: Verify User Monitoring is Running

```bash
# Should see prometheus-user-workload pods
oc get pods -n openshift-user-workload-monitoring

# Check operator status
oc get clusteroperator monitoring
```

---

## 🔬 Lab: Monitor Your Application

### Step 1: Deploy an App with Metrics

```yaml
# Save as metrics-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus-example-app
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: prometheus-example-app
  template:
    metadata:
      labels:
        app: prometheus-example-app
    spec:
      containers:
        - name: app
          image: quay.io/brancz/prometheus-example-app:v0.3.0
          ports:
            - containerPort: 8080
              name: web
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus-example-app
  namespace: default
  labels:
    app: prometheus-example-app
spec:
  ports:
    - port: 8080
      name: web
  selector:
    app: prometheus-example-app
```

```bash
oc apply -f metrics-app.yaml
```

### Step 2: Create ServiceMonitor

```yaml
# Save as service-monitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: prometheus-example-app
  namespace: default
  labels:
    app: prometheus-example-app
spec:
  selector:
    matchLabels:
      app: prometheus-example-app
  endpoints:
    - port: web
      interval: 30s
```

```bash
oc apply -f service-monitor.yaml
```

### Step 3: Verify Scraping

```bash
# Check targets in Prometheus
# Go to: Console → Observe → Targets → User

# Or query metrics
# Go to: Observe → Metrics
# Query: http_requests_total{namespace="default"}
```

---

## 🔬 Lab: PromQL Deep Dive

### Basic Selectors

```promql
# Select metric by name
http_requests_total

# Filter by label
http_requests_total{namespace="default"}

# Multiple filters
http_requests_total{namespace="default",pod=~"prometheus.*"}

# Regex match
http_requests_total{pod=~".*example.*"}

# Negative match
http_requests_total{namespace!="kube-system"}
```

### Rate & Aggregations

```promql
# Rate of requests per second (5 minute window)
rate(http_requests_total[5m])

# Sum across all pods
sum(rate(http_requests_total[5m]))

# Sum by label
sum by (namespace) (rate(http_requests_total[5m]))

# Average memory usage
avg(container_memory_usage_bytes)

# Top 5 memory consumers
topk(5, container_memory_usage_bytes{namespace="default"})
```

### Useful Queries for Troubleshooting

```promql
# Pods with high CPU
topk(10, sum by (pod) (rate(container_cpu_usage_seconds_total{container!=""}[5m])))

# Pods using most memory
topk(10, sum by (pod) (container_memory_usage_bytes{container!=""}))

# Error rate
sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# Pod restarts
changes(kube_pod_container_status_restarts_total[1h])

# Disk usage on nodes
node_filesystem_avail_bytes / node_filesystem_size_bytes * 100
```

---

## 🔬 Lab: Configure Alerts

### Step 1: Create PrometheusRule

```yaml
# Save as alert-rules.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: example-alerts
  namespace: default
spec:
  groups:
    - name: example-app
      rules:
        - alert: HighErrorRate
          expr: |
            sum(rate(http_requests_total{code=~"5..",namespace="default"}[5m])) 
            / sum(rate(http_requests_total{namespace="default"}[5m])) > 0.1
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High error rate detected"
            description: "Error rate is above 10% for more than 5 minutes"
        
        - alert: HighMemoryUsage
          expr: |
            container_memory_usage_bytes{namespace="default"} 
            / container_spec_memory_limit_bytes{namespace="default"} > 0.9
          for: 10m
          labels:
            severity: critical
          annotations:
            summary: "Container near memory limit"
            description: "Container {{ $labels.container }} is using >90% of memory limit"
```

```bash
oc apply -f alert-rules.yaml

# View alerts in UI
# Navigate: Observe → Alerting
```

### Step 2: Configure AlertManager Receiver (Theory)

```yaml
# alertmanager-config.yaml
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-main
  namespace: openshift-monitoring
type: Opaque
stringData:
  alertmanager.yaml: |
    global:
      resolve_timeout: 5m
    route:
      group_by: ['alertname', 'namespace']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 12h
      receiver: 'default'
      routes:
        - match:
            severity: critical
          receiver: 'slack-critical'
    receivers:
      - name: 'default'
        # Do nothing
      - name: 'slack-critical'
        slack_configs:
          - api_url: 'https://hooks.slack.com/services/xxx'
            channel: '#alerts'
            title: '{{ .CommonAnnotations.summary }}'
            text: '{{ .CommonAnnotations.description }}'
```

---

## 📊 Monitoring Best Practices

### Golden Signals

| Signal | What to Monitor | Example Metric |
|--------|----------------|----------------|
| **Latency** | Response time | `histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))` |
| **Traffic** | Request rate | `sum(rate(http_requests_total[5m]))` |
| **Errors** | Error rate | `sum(rate(http_requests_total{code=~"5.."}[5m]))` |
| **Saturation** | Resource usage | `container_memory_usage_bytes / container_spec_memory_limit_bytes` |

### RED Method (Request-focused)

- **R**ate: Requests per second
- **E**rrors: Failed requests per second
- **D**uration: Time per request

### USE Method (Resource-focused)

- **U**tilization: How busy is the resource
- **S**aturation: How much queue/wait
- **E**rrors: Count of error events

---

## 📝 Key Takeaways

1. **Monitoring is built-in** — Prometheus and Alertmanager included
2. **Enable User Workload** — For your own app metrics
3. **ServiceMonitor = scrape config** — Tell Prometheus what to scrape
4. **PromQL is powerful** — Learn rate(), sum(), histogram_quantile()
5. **AlertManager routes alerts** — Configure receivers for notifications

---

## 🧪 Challenge Exercise

1. Deploy an app that exposes Prometheus metrics
2. Create a ServiceMonitor for it
3. Write a query to show request rate by HTTP status code
4. Create an alert for high latency (> 500ms p99)

<details>
<summary>💡 Solution Outline</summary>

```bash
# ServiceMonitor and PrometheusRule from above

# Query for rate by status code
sum by (code) (rate(http_requests_total{namespace="default"}[5m]))

# Alert for latency
cat <<EOF | oc apply -f -
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: latency-alert
  namespace: default
spec:
  groups:
    - name: latency
      rules:
        - alert: HighLatency
          expr: histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{namespace="default"}[5m]))) > 0.5
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "P99 latency is above 500ms"
EOF
```

</details>

---

## ➡️ Next Module

[Module 16: The Logging Stack →](../Module-16-Logging-Stack/)
