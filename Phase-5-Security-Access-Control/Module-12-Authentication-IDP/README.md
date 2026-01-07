# Module 12: Authentication (Identity Providers)

## 🔬 LAB + 📖 THEORY MODULE

---

## 🎯 Learning Objectives

- Understand OpenShift authentication architecture
- Configure HTPasswd Identity Provider
- Learn about LDAP/OIDC integration (theory)
- Customize the login page

---

## 📖 Concepts

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  Authentication Flow                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [User]                                                     │
│     │                                                       │
│     │ 1. Access console/CLI                                 │
│     ▼                                                       │
│  ┌───────────────┐                                          │
│  │  OAuth Server │  Built into OpenShift                    │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ 2. Redirect to login                             │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │Identity Provider│ HTPasswd, LDAP, OIDC...                │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ 3. Validate credentials                          │
│          ▼                                                  │
│  ┌───────────────┐                                          │
│  │ OAuth Token   │  User gets Bearer token                  │
│  └───────┬───────┘                                          │
│          │                                                  │
│          │ 4. Use token for API calls                       │
│          ▼                                                  │
│  [Authenticated User]                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Identity Provider Types

| Type | Use Case | Enterprise? |
|------|----------|-------------|
| **HTPasswd** | Dev/Test, small teams | ❌ |
| **LDAP** | Active Directory integration | ✅ |
| **OIDC** | Okta, Keycloak, Azure AD | ✅ |
| **GitHub** | Open source projects | ❌ |
| **Google** | Google Workspace orgs | ⚠️ |
| **OpenID** | Generic OpenID Connect | ✅ |

### OAuth Configuration

All IDPs are configured through the OAuth custom resource:

```yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
    - name: my-htpasswd
      type: HTPasswd
      # ... provider-specific config
```

---

## 🔬 Lab: Configure HTPasswd IDP

### Step 1: Create HTPasswd File

```bash
# Install htpasswd tool (if not available)
# On Linux: sudo dnf install httpd-tools
# On Windows: Use online generator or PowerShell

# Create password file with first user
htpasswd -c -B -b users.htpasswd admin admin123

# Add more users
htpasswd -B -b users.htpasswd developer dev123
htpasswd -B -b users.htpasswd viewer view123

# View the file
cat users.htpasswd
```

### Step 2: Create Secret from HTPasswd File

```bash
# Create secret in openshift-config namespace
oc create secret generic htpasswd-secret \
  --from-file=htpasswd=users.htpasswd \
  -n openshift-config

# Verify
oc get secret htpasswd-secret -n openshift-config
```

### Step 3: Configure OAuth to Use HTPasswd

```yaml
# Save as oauth-htpasswd.yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
    - name: Local Users
      type: HTPasswd
      mappingMethod: claim
      htpasswd:
        fileData:
          name: htpasswd-secret
```

```bash
# Apply the configuration
oc apply -f oauth-htpasswd.yaml

# Watch the authentication operator
oc get clusteroperator authentication -w

# Wait for rollout
oc get pods -n openshift-authentication -w
```

### Step 4: Test Login

```bash
# Login as admin
oc login -u admin -p admin123 https://api.crc.testing:6443

# Check current user
oc whoami

# Login as developer
oc login -u developer -p dev123 https://api.crc.testing:6443
oc whoami
```

### Step 5: Grant Cluster Admin to New User

```bash
# Login as kubeadmin
oc login -u kubeadmin ...

# Grant cluster-admin role
oc adm policy add-cluster-role-to-user cluster-admin admin

# Remove default kubeadmin (optional, be careful!)
# oc delete secrets kubeadmin -n kube-system
```

---

## 🔬 Lab: Add/Remove Users

### Add a New User

```bash
# Get current htpasswd file
oc get secret htpasswd-secret -n openshift-config -o jsonpath='{.data.htpasswd}' | base64 -d > users.htpasswd

# Add new user
htpasswd -B -b users.htpasswd newuser newpass123

# Update the secret
oc create secret generic htpasswd-secret \
  --from-file=htpasswd=users.htpasswd \
  --dry-run=client -o yaml | oc replace -n openshift-config -f -
```

### Remove a User

```bash
# Delete from htpasswd file
htpasswd -D users.htpasswd olduser

# Update secret
oc create secret generic htpasswd-secret \
  --from-file=htpasswd=users.htpasswd \
  --dry-run=client -o yaml | oc replace -n openshift-config -f -

# Also remove the user and identity
oc delete user olduser
oc delete identity "Local Users:olduser"
```

---

## 📖 LDAP Integration (Theory)

### LDAP Configuration Example

```yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
    - name: ActiveDirectory
      type: LDAP
      mappingMethod: claim
      ldap:
        url: "ldap://ldap.example.com:389/ou=users,dc=example,dc=com?uid"
        bindDN: "cn=admin,dc=example,dc=com"
        bindPassword:
          name: ldap-bind-secret
        insecure: false
        ca:
          name: ldap-ca-configmap
        attributes:
          id: ["dn"]
          email: ["mail"]
          name: ["cn"]
          preferredUsername: ["uid"]
```

### LDAP Sync for Groups

```yaml
# ldap-sync-config.yaml
kind: LDAPSyncConfig
apiVersion: v1
url: ldap://ldap.example.com:389
bindDN: cn=admin,dc=example,dc=com
bindPassword: supersecret
insecure: false
ca: /path/to/ca.crt
groupUIDNameMapping:
  "cn=admins,ou=groups,dc=example,dc=com": ocp-admins
  "cn=developers,ou=groups,dc=example,dc=com": ocp-developers
rfc2307:
  groupsQuery:
    baseDN: "ou=groups,dc=example,dc=com"
    scope: sub
    filter: "(objectClass=groupOfNames)"
  groupUIDAttribute: dn
  groupNameAttributes: [ cn ]
  groupMembershipAttributes: [ member ]
```

```bash
# Sync LDAP groups
oc adm groups sync --sync-config=ldap-sync-config.yaml --confirm
```

---

## 📖 OIDC Integration (Theory)

### OIDC with Keycloak Example

```yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
    - name: keycloak
      type: OpenID
      mappingMethod: claim
      openID:
        clientID: openshift
        clientSecret:
          name: keycloak-client-secret
        issuer: https://keycloak.example.com/auth/realms/openshift
        claims:
          preferredUsername:
            - preferred_username
          name:
            - name
          email:
            - email
          groups:
            - groups
        ca:
          name: keycloak-ca
```

### OIDC with Azure AD

```yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
    - name: azure-ad
      type: OpenID
      mappingMethod: claim
      openID:
        clientID: <azure-app-id>
        clientSecret:
          name: azure-client-secret
        issuer: https://login.microsoftonline.com/<tenant-id>/v2.0
        claims:
          preferredUsername:
            - email
          name:
            - name
          email:
            - email
```

---

## 🎨 Customizing the Login Page

### Add Custom Logo

```bash
# Create configmap with logo
oc create configmap login-logo \
  --from-file=logo.svg=/path/to/logo.svg \
  -n openshift-config

# Patch OAuth server
oc patch oauths cluster --type merge --patch '
{
  "spec": {
    "templates": {
      "login": {
        "name": "login-template"
      }
    }
  }
}'
```

### Custom Login Template

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: login-template
  namespace: openshift-config
type: Opaque
stringData:
  login.html: |
    <!DOCTYPE html>
    <html>
      <head>
        <title>My Company - OpenShift Login</title>
      </head>
      <body>
        <!-- Custom login page HTML -->
      </body>
    </html>
```

---

## 📝 Key Takeaways

1. **HTPasswd for dev/test only** — Not scalable for enterprise
2. **LDAP/OIDC for production** — Centralized identity management
3. **OAuth manages all auth** — Single configuration point
4. **Groups sync from LDAP** — Automatic group membership
5. **Remove kubeadmin after setup** — Security best practice

---

## 🧪 Challenge Exercise

1. Create an HTPasswd IDP with 3 users: `admin`, `dev1`, `dev2`
2. Grant `cluster-admin` to `admin`
3. Create a project `team-dev`
4. Grant `edit` role to `dev1` and `view` role to `dev2` in that project
5. Test that permissions work correctly

<details>
<summary>💡 Solution</summary>

```bash
# Create htpasswd
htpasswd -c -B -b users.htpasswd admin secret123
htpasswd -B -b users.htpasswd dev1 secret123
htpasswd -B -b users.htpasswd dev2 secret123

# Create secret
oc create secret generic htpasswd-secret \
  --from-file=htpasswd=users.htpasswd \
  -n openshift-config

# Apply OAuth config
cat <<EOF | oc apply -f -
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
    - name: htpasswd
      type: HTPasswd
      htpasswd:
        fileData:
          name: htpasswd-secret
EOF

# Wait for OAuth pods to restart
sleep 60

# Grant cluster-admin
oc adm policy add-cluster-role-to-user cluster-admin admin

# Create project
oc new-project team-dev

# Grant roles
oc adm policy add-role-to-user edit dev1 -n team-dev
oc adm policy add-role-to-user view dev2 -n team-dev

# Test
oc login -u dev1 -p secret123
oc new-app nginx --name=myapp -n team-dev  # Should work

oc login -u dev2 -p secret123
oc get pods -n team-dev  # Should work
oc delete pod xxx -n team-dev  # Should fail (view only)
```

</details>

---

## ➡️ Next Module

[Module 13: RBAC & Multi-Tenancy →](../Module-13-RBAC-Multi-Tenancy/)
