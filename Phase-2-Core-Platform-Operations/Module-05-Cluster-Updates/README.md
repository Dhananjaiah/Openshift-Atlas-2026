# Module 5: Cluster Updates & Versioning

## 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Understand OpenShift update channels
- Learn update path concepts
- Know how to handle air-gapped/disconnected updates
- Understand MachineConfigPool pausing

---

## 📖 Concepts

### Update Channels

OpenShift uses channels to control update flow:

| Channel | Purpose | Risk Level |
|---------|---------|------------|
| **stable-4.14** | Production-ready, battle-tested | Low |
| **fast-4.14** | Faster access to fixes | Medium |
| **candidate-4.14** | Preview of next release | High |
| **eus-4.14** | Extended Update Support (longer support) | Low |

### The Update Graph

OpenShift maintains an "update graph" of safe paths:

```
┌─────────────────────────────────────────────────────────────┐
│                    Update Graph Example                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   4.13.5 ───► 4.13.6 ───► 4.13.10 ───► 4.14.0              │
│     │           │            │                              │
│     └───────────┴────────────┴───► 4.13.15                  │
│                                       │                     │
│                                       └───► 4.14.5          │
│                                                             │
│   Not all versions connect to all versions!                 │
│   Some paths may be blocked due to bugs/security            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### How Updates Work: The Cluster Version Operator

```
┌─────────────────────────────────────────────────────────────┐
│                    Update Flow                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Admin triggers update (UI or CLI)                       │
│           │                                                 │
│           ▼                                                 │
│  2. Cluster Version Operator (CVO) downloads payload        │
│           │                                                 │
│           ▼                                                 │
│  3. CVO updates Cluster Operators one by one                │
│           │                                                 │
│           ▼                                                 │
│  4. Machine Config Operator updates RHCOS                   │
│           │                                                 │
│           ▼                                                 │
│  5. Nodes reboot (rolling, one at a time)                   │
│           │                                                 │
│           ▼                                                 │
│  6. Cluster version updated!                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Update Types

| Type | What Changes | Disruption |
|------|--------------|------------|
| **Z-stream** (4.14.5 → 4.14.6) | Bug fixes, CVEs | Node reboots |
| **Y-stream** (4.13 → 4.14) | New features | More planning needed |
| **EUS-to-EUS** (4.12 → 4.14) | Skip minor version | Extended support path |

---

## 📋 Checking Update Status

### View Current Version

```bash
# Current version and available updates
oc get clusterversion

# Detailed info
oc describe clusterversion version
```

### Check Available Updates

```bash
# See available updates
oc adm upgrade

# Output shows:
# - Current version
# - Available updates
# - Recommended update
```

### Check Update Channel

```bash
# See current channel
oc get clusterversion -o jsonpath='{.items[0].spec.channel}'

# Change channel
oc adm upgrade channel stable-4.14
```

---

## 🔒 Air-Gapped/Disconnected Updates

Many enterprises can't connect to the internet. They need mirrored updates.

### The Mirror Approach

```
┌─────────────────────────────────────────────────────────────┐
│               Disconnected Update Architecture              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────┐           ┌──────────────────────────┐   │
│   │   Internet   │           │   Air-Gapped Network     │   │
│   │              │           │                          │   │
│   │  quay.io     │   ════>   │  internal-registry.corp  │   │
│   │  registry.   │  mirror   │                          │   │
│   │  redhat.io   │           │  ┌────────────────────┐  │   │
│   │              │           │  │ OpenShift Cluster  │  │   │
│   └──────────────┘           │  └────────────────────┘  │   │
│                              └──────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Mirroring Requirements

1. **Mirror Host** — Connected to both internet and internal network
2. **Internal Registry** — Harbor, Quay, Artifactory, etc.
3. **oc-mirror** — The official mirroring tool

### Example Mirror Configuration

```yaml
# imageset-config.yaml
kind: ImageSetConfiguration
apiVersion: mirror.openshift.io/v1alpha2
mirror:
  platform:
    channels:
      - name: stable-4.14
        minVersion: 4.14.5
        maxVersion: 4.14.10
  operators:
    - catalog: registry.redhat.io/redhat/redhat-operator-index:v4.14
      packages:
        - name: elasticsearch-operator
        - name: cluster-logging
  additionalImages:
    - name: registry.redhat.io/ubi8/ubi:latest
```

### Mirror Commands (Theory)

```bash
# Mirror to disk
oc mirror --config imageset-config.yaml file://archive

# Mirror from disk to internal registry
oc mirror --from file://archive docker://registry.internal.corp/ocp
```

---

## ⏸️ Pausing Node Updates

During business hours, you don't want nodes rebooting!

### Pause MachineConfigPool

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: worker
spec:
  paused: true        # <-- Stops node reboots
```

### Commands to Pause/Resume

```bash
# Pause worker nodes
oc patch mcp worker --type merge --patch '{"spec":{"paused":true}}'

# Check pause status
oc get mcp

# Resume when ready
oc patch mcp worker --type merge --patch '{"spec":{"paused":false}}'
```

### Best Practice: Update Windows

```
┌─────────────────────────────────────────────────────────────┐
│                  Update Window Strategy                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. ☀️ Business Hours (9AM-5PM)                             │
│      └── MachineConfigPool: PAUSED                          │
│                                                             │
│   2. 🌙 Night Window (10PM-4AM)                              │
│      └── MachineConfigPool: UNPAUSED                        │
│      └── Nodes reboot one by one                            │
│                                                             │
│   3. 🔄 Automation                                           │
│      └── CronJob to pause at 9AM, unpause at 10PM           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚠️ Update Considerations

### Before Updating

| Check | Why |
|-------|-----|
| **Backup etcd** | In case of rollback need |
| **Check deprecated APIs** | Your apps might break |
| **Review release notes** | Know what's changing |
| **Test in lower env first** | Dev → Staging → Prod |
| **Notify stakeholders** | Nodes will reboot |

### Canary Updates (Large Clusters)

For large clusters, update worker pools in stages:

```bash
# Create a canary pool (subset of workers)
# Update canary first
# Verify apps work
# Then update remaining workers
```

---

## 🔬 CRC Limitations

| Feature | Works on CRC? |
|---------|--------------|
| View current version | ✅ Yes |
| Check available updates | ✅ Yes |
| Actually perform update | ⚠️ Risky (might break CRC) |
| Pause MachineConfigPool | ✅ Yes (but single node) |
| Mirror images | ❌ Not applicable |

### Safe CRC Exploration

```bash
# View current version
oc get clusterversion

# Check what updates are available
oc adm upgrade

# View update history
oc get clusterversion version -o jsonpath='{.status.history}' | jq
```

---

## 📝 Key Takeaways

1. **Use stable channel for production** — Unless you need specific fixes
2. **Updates follow a path** — Not all versions go to all versions
3. **Pause MCPs during business hours** — Avoid surprise reboots
4. **Air-gapped needs mirroring** — Plan ahead for disconnected environments
5. **Always test first** — Dev → Staging → Prod

---

## 🧪 Challenge: Design an Update Strategy

Create an update strategy for this scenario:

> **Scenario:** A bank with:
> - Production cluster (200 workers)
> - Staging cluster (20 workers)
> - Update window: Saturday 10PM - Sunday 4AM
> - No direct internet access
> - Currently on 4.13.15, needs to go to 4.14.8

What steps would you take?

<details>
<summary>💡 Solution Outline</summary>

1. **Mirror images** to internal registry (4.13.15 → 4.14.0 → 4.14.8)
2. **Update Staging first** during a weeknight
3. **Validate apps on Staging** for a few days
4. **Create canary pool** with 10 production workers
5. **Update canary** on Saturday at 10PM
6. **Monitor canary** until 2AM
7. **Update remaining workers** in batches
8. **Verify all apps** by Sunday 4AM
9. **Document lessons learned**

</details>

---

## ➡️ Next Module

[Module 6: The Internal Registry →](../Module-06-Internal-Registry/)
