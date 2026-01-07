# Module 16: The Logging Stack

## 🔬 LAB + 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Understand OpenShift logging architecture
- Install the Logging Operator
- View application logs in Kibana/Console
- Configure log forwarding to external systems

---

## 📖 Concepts

### Logging Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 OpenShift Logging Stack                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                 Every Node                              │ │
│  │  ┌─────────────────────────────────────────────────────┐ │ │
│  │  │  Collector (Vector/Fluentd)                        │ │ │
│  │  │  - Collects container logs from /var/log/containers │ │ │
│  │  │  - Adds metadata (namespace, pod, labels)           │ │ │
│  │  │  - Forwards to storage                              │ │ │
│  │  └─────────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
│                          │                                  │
│                          ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Log Storage (choose one)                               │ │
│  │                                                         │ │
│  │  ┌───────────────┐  ┌───────────────┐                   │ │
│  │  │ Loki (Light)  │  │ Elasticsearch │                   │ │
│  │  │  + Grafana    │  │   + Kibana    │                   │ │
│  │  └───────────────┘  └───────────────┘                   │ │
│  │                                                         │ │
│  │  ┌───────────────────────────────────────────────────┐  │ │
│  │  │  External: Splunk, CloudWatch, Syslog, Kafka      │  │ │
│  │  └───────────────────────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Log Types

| Type | Content | Source |
|------|---------|--------|
| **Application** | Container stdout/stderr | Your apps |
| **Infrastructure** | Node journal, cluster components | OpenShift system |
| **Audit** | API server audit logs | Security events |

### Storage Options

| Option | Best For | Complexity |
|--------|----------|------------|
| **Loki** | Simple, lightweight | Low |
| **Elasticsearch** | Full-text search, analytics | High |
| **External (Splunk)** | Enterprise centralization | Medium |

---

## 🔬 Lab: Install Logging Operator

### Step 1: Install Red Hat OpenShift Logging Operator

```bash
# Via CLI
cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: cluster-logging
  namespace: openshift-logging
spec:
  channel: stable
  name: cluster-logging
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

# Create namespace first if needed
oc create namespace openshift-logging

# Wait for operator
oc get csv -n openshift-logging -w
```

### Step 2: Install Loki Operator (for storage)

```bash
cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: loki-operator
  namespace: openshift-operators-redhat
spec:
  channel: stable
  name: loki-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
```

### Step 3: Create ClusterLogging Instance

```yaml
# Save as cluster-logging.yaml
apiVersion: logging.openshift.io/v1
kind: ClusterLogging
metadata:
  name: instance
  namespace: openshift-logging
spec:
  managementState: Managed
  collection:
    type: vector
```

---

## 🔬 Lab: View Logs in Console

### Step 1: Access Logs via Web Console

```bash
# Open console
crc console

# Navigate: Observe → Logs
# Or: Workloads → Pods → [pod] → Logs tab
```

### Step 2: View Logs via CLI

```bash
# View pod logs
oc logs <pod-name>

# Follow logs
oc logs -f <pod-name>

# Previous container (after crash)
oc logs <pod-name> --previous

# Multi-container pod
oc logs <pod-name> -c <container-name>

# All pods with label
oc logs -l app=myapp --all-containers
```

### Step 3: Filter Logs in UI

In the Observe → Logs view:
- Select namespace
- Choose severity level
- Filter by pod name
- Search text within logs

---

## 📖 Log Forwarding (Theory)

### ClusterLogForwarder Resource

Forward logs to external systems:

```yaml
apiVersion: logging.openshift.io/v1
kind: ClusterLogForwarder
metadata:
  name: instance
  namespace: openshift-logging
spec:
  outputs:
    - name: splunk-logs
      type: splunk
      url: https://splunk.company.com:8088
      secret:
        name: splunk-secret
      
    - name: syslog-server
      type: syslog
      syslog:
        facility: user
        severity: debug
        rfc: RFC5424
      url: tls://syslog.company.com:514
      secret:
        name: syslog-tls-secret
        
    - name: kafka-logs
      type: kafka
      url: tls://kafka.company.com:9093
      kafka:
        topic: openshift-logs
      secret:
        name: kafka-secret
        
    - name: cloudwatch
      type: cloudwatch
      cloudwatch:
        groupBy: logType
        region: us-east-1
      secret:
        name: cloudwatch-credentials
  
  pipelines:
    - name: app-logs-to-splunk
      inputRefs:
        - application
      outputRefs:
        - splunk-logs
      
    - name: infra-to-syslog
      inputRefs:
        - infrastructure
      outputRefs:
        - syslog-server
      
    - name: audit-to-kafka
      inputRefs:
        - audit
      outputRefs:
        - kafka-logs
```

### Common External Destinations

| Destination | Type | Use Case |
|-------------|------|----------|
| **Splunk** | `splunk` | Enterprise SIEM |
| **Elasticsearch** | `elasticsearch` | Search & analytics |
| **Kafka** | `kafka` | Streaming pipeline |
| **Syslog** | `syslog` | Traditional log aggregation |
| **CloudWatch** | `cloudwatch` | AWS native |
| **Loki** | `lokistack` | Lightweight |

### Filtering Logs

```yaml
apiVersion: logging.openshift.io/v1
kind: ClusterLogForwarder
spec:
  pipelines:
    - name: important-apps-only
      inputRefs:
        - application
      outputRefs:
        - splunk-logs
      filterRefs:
        - important-namespace-filter
  
  filters:
    - name: important-namespace-filter
      type: kubeAPIAudit
      kubeAPIAudit:
        # Only include specific namespaces
        namespaces:
          - production
          - finance
```

---

## 🔬 Lab: Structured Logging

### Best Practice: JSON Logs

Configure your apps to log in JSON format:

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "info",
  "message": "User logged in",
  "userId": "abc123",
  "requestId": "req-456",
  "duration_ms": 150
}
```

### Benefits

1. **Parseable** — Easy to filter and search
2. **Indexed fields** — Query specific fields
3. **Correlation** — Use requestId across services
4. **Metrics from logs** — Extract numeric data

### Sample Queries (Loki)

```logql
# All logs from namespace
{namespace="production"}

# Filter by label
{namespace="production", app="api-server"}

# Search text
{namespace="production"} |= "error"

# JSON field extraction
{namespace="production"} | json | level="error"

# Count errors by pod
sum by (pod) (count_over_time({namespace="production"} |= "error" [5m]))
```

---

## 📊 Logging Best Practices

### What to Log

| Do Log | Don't Log |
|--------|-----------|
| Request IDs | Passwords |
| Timestamps | Credit card numbers |
| Error messages | PII without consent |
| Latency values | Session tokens |
| User actions | Secrets |

### Log Levels

| Level | When to Use |
|-------|-------------|
| **DEBUG** | Developer troubleshooting |
| **INFO** | Normal operations |
| **WARN** | Unexpected but handled |
| **ERROR** | Failure requiring attention |
| **FATAL** | Application cannot continue |

### Retention Recommendations

| Log Type | Dev | Prod |
|----------|-----|------|
| Application | 3 days | 30 days |
| Infrastructure | 7 days | 90 days |
| Audit | 30 days | 1+ years |

---

## 📝 Key Takeaways

1. **Logging Operator is optional** — But essential for production
2. **Vector is the modern collector** — Replacing Fluentd
3. **Choose Loki for simplicity** — Elasticsearch for power
4. **Forward to external SIEM** — ClusterLogForwarder
5. **Use structured JSON logs** — Better searchability

---

## 🧪 Challenge Exercise

1. Install the Logging Operator with Loki storage (if CRC has resources)
2. Deploy an app that logs JSON
3. View logs in the console
4. Design a ClusterLogForwarder to send production logs to Splunk

<details>
<summary>💡 Solution Outline</summary>

```yaml
# ClusterLogForwarder for Splunk
apiVersion: logging.openshift.io/v1
kind: ClusterLogForwarder
metadata:
  name: instance
  namespace: openshift-logging
spec:
  outputs:
    - name: splunk-hec
      type: splunk
      url: https://splunk.company.com:8088/services/collector
      secret:
        name: splunk-hec-secret
  
  pipelines:
    - name: prod-apps-to-splunk
      inputRefs:
        - application
      outputRefs:
        - splunk-hec
      labels:
        environment: production
      parse: json   # Parse JSON logs
---
# Secret for Splunk HEC token
apiVersion: v1
kind: Secret
metadata:
  name: splunk-hec-secret
  namespace: openshift-logging
type: Opaque
stringData:
  hecToken: "your-splunk-hec-token"
```

</details>

---

## ➡️ Next Phase

[Phase 7: Application Management →](../../Phase-7-Application-Management/)
