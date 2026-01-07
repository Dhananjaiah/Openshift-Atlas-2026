# 📊 PromQL Cheatsheet

## Quick Reference for Prometheus Queries

---

## Basic Selectors

```promql
# Metric by name
http_requests_total

# Filter by label
http_requests_total{namespace="production"}

# Multiple filters
http_requests_total{namespace="production",code="200"}

# Regex match
http_requests_total{pod=~"api-.*"}

# Negative match
http_requests_total{namespace!="kube-system"}
```

---

## Aggregations

```promql
# Sum
sum(http_requests_total)

# Sum by label
sum by (namespace) (http_requests_total)

# Average
avg(node_memory_MemFree_bytes)

# Count
count(up)

# Top K
topk(5, container_memory_usage_bytes)

# Bottom K
bottomk(5, container_memory_usage_bytes)
```

---

## Rate Functions

```promql
# Rate (per-second over time range)
rate(http_requests_total[5m])

# Increase (total increase over time)
increase(http_requests_total[1h])

# irate (instant rate, last two samples)
irate(http_requests_total[5m])
```

---

## Math Operations

```promql
# Percentage
container_memory_usage_bytes / container_spec_memory_limit_bytes * 100

# Subtract
node_memory_MemTotal_bytes - node_memory_MemFree_bytes
```

---

## Common Queries

### CPU
```promql
# CPU usage per pod
sum by (pod) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))

# CPU throttling
rate(container_cpu_cfs_throttled_seconds_total[5m])
```

### Memory
```promql
# Memory usage
container_memory_usage_bytes{container!=""}

# Memory usage %
container_memory_usage_bytes / container_spec_memory_limit_bytes * 100
```

### Pods
```promql
# Pod restarts
changes(kube_pod_container_status_restarts_total[1h])

# Pods not ready
kube_pod_status_ready{condition="false"}
```

### HTTP
```promql
# Request rate
sum(rate(http_requests_total[5m]))

# Error rate
sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# Latency P99
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

---

## Time Functions

```promql
# Over last 5 minutes
rate(metric[5m])

# Average over 1 hour
avg_over_time(metric[1h])

# Max over 24 hours
max_over_time(metric[24h])
```

---

> **Tip:** Always use `rate()` with counter metrics!
