# Lab 01 — RBAC (Role-Based Access Control)

## Objectives

- Understand the three-phase request pipeline: authentication, authorization, and admission control
- Learn the difference between Role and ClusterRole, and when to use each
- Practice creating RoleBindings and ClusterRoleBindings to grant permissions to ServiceAccounts
- Observe how Kubernetes mounts ServiceAccount tokens into pods automatically
- Understand why RBAC is additive-only and what that means for your security model
- Test RBAC configurations using `kubectl auth can-i` before deploying workloads

---

## Concepts

### The Kubernetes Request Pipeline

Every request to the Kubernetes API server — whether from `kubectl`, a controller, or a pod — passes through three phases before anything happens:

```
 kubectl get pods
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│                      kube-apiserver                             │
│                                                                 │
│  1. Authentication   2. Authorization    3. Admission Control   │
│  ─────────────────   ───────────────     ───────────────────    │
│  Who are you?        Can you do this?    Should we allow it?    │
│                                                                 │
│  x509 certs          RBAC               ResourceQuota           │
│  Bearer tokens       ABAC               LimitRange              │
│  Service accounts    Node               PodSecurity             │
│  OIDC                Webhook            MutatingWebhook         │
└─────────────────────────────────────────────────────────────────┘
```

**Authentication** establishes identity. Kubernetes itself does not manage human users — it trusts external identity providers (certificates, OIDC tokens, etc.). What it *does* manage natively are **ServiceAccounts**, which are the identity for processes running inside pods.

**Authorization** answers: given this identity, is this action permitted? RBAC is the dominant authorization mode in modern Kubernetes clusters.

**Admission Control** runs last, after authorization. Even if you are allowed to create a Pod, an admission controller can still reject or mutate the request (e.g., inject a sidecar, or reject pods that request too much CPU). RBAC controls *access*; admission controls *policy*.

The CKA exam focuses almost entirely on RBAC, not admission control. Know the pipeline exists, but know RBAC deeply.

---

### Subjects: Who Can Hold Permissions?

RBAC permissions are granted to **subjects**. There are three kinds:

| Subject Kind | Lives in a namespace? | Example |
|---|---|---|
| `User` | No — cluster-scoped | `james@example.com` |
| `Group` | No — cluster-scoped | `system:masters` |
| `ServiceAccount` | Yes | `default` in namespace `web` |

**Users and Groups** are not Kubernetes objects. You cannot `kubectl get users`. They exist only as strings inside certificates or OIDC tokens. Kubernetes trusts whatever the authenticator says the identity is.

**ServiceAccounts** *are* Kubernetes objects. They are namespace-scoped resources that give pods an identity that RBAC can reason about. When you create a namespace, Kubernetes automatically creates a `default` ServiceAccount in it. Every pod that does not explicitly specify a ServiceAccount gets assigned the `default` one.

The reason ServiceAccounts exist separately from Users is that pods need a machine-readable identity that can be automatically provisioned, rotated, and scoped to a namespace — none of which is practical with x509 certificates or OIDC.

---

### Roles and ClusterRoles: Defining What Is Allowed

A **Role** is a set of permissions scoped to a single namespace.  
A **ClusterRole** is a set of permissions that applies across the entire cluster.

```
Namespace: web
┌───────────────────────────────────────┐
│  Role "pod-reader"                    │
│  rules:                               │
│    - apiGroups: [""]                  │
│      resources: ["pods"]             │
│      verbs: ["get", "list", "watch"] │
└───────────────────────────────────────┘

Cluster-scoped
┌───────────────────────────────────────┐
│  ClusterRole "node-viewer"            │
│  rules:                               │
│    - apiGroups: [""]                  │
│      resources: ["nodes"]            │
│      verbs: ["get", "list"]          │
└───────────────────────────────────────┘
```

Rules are composed of three fields:

- **apiGroups**: The API group the resource belongs to. Core resources (pods, services, nodes) use `""` (empty string). Extensions use names like `apps`, `batch`, `networking.k8s.io`.
- **resources**: The resource type. Use lowercase plural: `pods`, `deployments`, `secrets`.
- **verbs**: The operations allowed: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`.

A common exam mistake is using the wrong `apiGroups` value. If you write a Role for Deployments and put `apiGroups: [""]`, it will silently fail because Deployments live in the `apps` group. Always check with `kubectl api-resources` when in doubt.

---

### RBAC Is Additive — No Deny Rules

This is the most important security property to internalize: **Kubernetes RBAC has no deny rules**. Every subject starts with zero permissions. You can only grant permissions, never explicitly revoke them.

The reason this matters:

- If a subject has two RoleBindings, one granting `get pods` and one granting `list pods`, they have both. Permissions union.
- There is no way to write a rule that says "this group can list pods but NOT in the `kube-system` namespace." If you bind a ClusterRole to a group, the permissions apply everywhere the binding's scope allows.
- You cannot grant and then partially take back. If you need to restrict access, you must structure your bindings more carefully from the start — typically by avoiding ClusterRoleBindings and using per-namespace RoleBindings instead.

This design simplifies the rule evaluation engine (no conflict resolution needed) but places the burden of least-privilege on the operator.

---

### Bindings: Connecting Subjects to Roles

Having a Role or ClusterRole does nothing by itself. You must create a **Binding** to attach it to a subject.

```
Subject ──────────────── Binding ──────────────── Role/ClusterRole
(who)                    (glue)                   (what)

ServiceAccount:          RoleBinding              Role
  name: api-server         namespace: web           namespace: web
  namespace: web         ──────────────────────── pod-reader
```

There are four combinations, and they have meaningfully different scopes:

```
                      Role              ClusterRole
                ┌──────────────┬────────────────────────────┐
 RoleBinding    │ Grants perms │ Grants perms for that      │
 (namespaced)   │ in that      │ ClusterRole, but ONLY in   │
                │ namespace    │ the RoleBinding's namespace │
                ├──────────────┼────────────────────────────┤
 ClusterRole    │ Not valid    │ Grants perms across ALL     │
 Binding        │              │ namespaces (or cluster-     │
 (cluster-wide) │              │ scoped resources)           │
                └──────────────┴────────────────────────────┘
```

The "RoleBinding referencing a ClusterRole" pattern is useful and intentional. It lets you define a permission template once as a ClusterRole (e.g., "can read pods") and then bind it into individual namespaces without re-defining the rules everywhere. The binding still only grants access within the namespace it lives in.

---

### ServiceAccount Token Projection

When a pod is created and assigned a ServiceAccount, Kubernetes automatically mounts a **token** into the pod at `/var/run/secrets/kubernetes.io/serviceaccount/`. This directory contains:

- `token` — a signed JWT that the API server will accept as proof of identity
- `ca.crt` — the cluster's CA certificate so the pod can verify the API server's TLS
- `namespace` — the namespace the pod is running in

Since Kubernetes 1.24, tokens are **projected tokens** with a bounded lifetime (default 1 hour, auto-rotated by the kubelet). The old behavior was a static, non-expiring token stored in a Secret.

You can disable this mounting by setting `automountServiceAccountToken: false` on the ServiceAccount or on the Pod spec. This is a best practice for pods that do not need to talk to the Kubernetes API — most application workloads fall into this category.

---

## Setup

```bash
# Create the kind cluster
kind create cluster --name lab01

# Verify the cluster is up
kubectl cluster-info --context kind-lab01

# Confirm you have admin access
kubectl auth can-i '*' '*' --all-namespaces
# yes

# Create the namespaces we will use in this lab
kubectl create namespace web
kubectl create namespace ops
```

---

## Exercises

### Exercise 1 — Inspect the Default ServiceAccount Token

Every namespace gets a `default` ServiceAccount automatically. This exercise makes that concrete by looking at what gets mounted into a pod.

```bash
# Look at the ServiceAccounts that already exist
kubectl get serviceaccounts --all-namespaces | head -20
# NAMESPACE   NAME      SECRETS   AGE
# default     default   0         2m
# kube-system default   0         2m
# ops         default   0         5s
# web         default   0         5s

# Create a pod using the default SA (implicit — no spec.serviceAccountName set)
kubectl run token-inspector \
  --image=nicolaka/netshoot:latest \
  --namespace=web \
  --command -- sleep 3600

kubectl wait pod/token-inspector -n web --for=condition=Ready --timeout=60s

# Exec into the pod and inspect the mounted token directory
kubectl exec -n web token-inspector -- ls /var/run/secrets/kubernetes.io/serviceaccount/
# ca.crt  namespace  token

# Read the namespace file — confirms the pod knows its own namespace
kubectl exec -n web token-inspector -- cat /var/run/secrets/kubernetes.io/serviceaccount/namespace
# web

# Decode the JWT token (it is base64-encoded JSON — not encrypted, just signed)
kubectl exec -n web token-inspector -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | \
  cut -d. -f2 | base64 -d 2>/dev/null | python3 -m json.tool 2>/dev/null || \
  kubectl exec -n web token-inspector -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | \
  cut -d. -f2 | base64 -d
# {"aud":["https://kubernetes.default.svc"],"exp":...,"iat":...,"iss":"https://kubernetes.default.svc",
#  "kubernetes.io":{"namespace":"web","pod":{"name":"token-inspector",...},
#  "serviceaccount":{"name":"default","uid":"..."}}, ...}
```

Notice that the token encodes the namespace, pod name, and service account name. The API server uses this to identify who is making a request when a pod calls the Kubernetes API.

Now create a ServiceAccount with `automountServiceAccountToken: false` and observe the difference:

```bash
# Create a SA that suppresses token mounting
kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: no-token-sa
  namespace: web
automountServiceAccountToken: false
EOF

kubectl run no-token-pod \
  --image=nicolaka/netshoot:latest \
  --namespace=web \
  --overrides='{"spec":{"serviceAccountName":"no-token-sa"}}' \
  --command -- sleep 3600

kubectl wait pod/no-token-pod -n web --for=condition=Ready --timeout=60s

# The token directory should be absent
kubectl exec -n web no-token-pod -- ls /var/run/secrets/kubernetes.io/serviceaccount/ 2>&1
# ls: /var/run/secrets/kubernetes.io/serviceaccount/: No such file or directory
```

This is the recommended posture for workloads that do not call the Kubernetes API.

---

### Exercise 2 — Create a Role and Bind It to a ServiceAccount

The default ServiceAccount has no permissions beyond what is granted to it. This exercise creates a ServiceAccount, grants it the ability to list pods in the `web` namespace, and verifies the grant works as expected.

```bash
# Create a dedicated ServiceAccount for our workload
kubectl create serviceaccount pod-lister -n web

# Create a Role that allows listing pods in the web namespace
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: web
rules:
- apiGroups: [""]        # "" means the core API group
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
EOF

# Bind the Role to our ServiceAccount
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-lister-binding
  namespace: web
subjects:
- kind: ServiceAccount
  name: pod-lister
  namespace: web          # namespace is required for ServiceAccount subjects
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
EOF

# Test the permissions before running any pod — this is the exam-critical command
kubectl auth can-i list pods \
  --as=system:serviceaccount:web:pod-lister \
  -n web
# yes

# Verify it cannot list pods in a different namespace (the Role is namespace-scoped)
kubectl auth can-i list pods \
  --as=system:serviceaccount:web:pod-lister \
  -n ops
# no

# Verify it cannot do other things within the web namespace
kubectl auth can-i create pods \
  --as=system:serviceaccount:web:pod-lister \
  -n web
# no

kubectl auth can-i list secrets \
  --as=system:serviceaccount:web:pod-lister \
  -n web
# no
```

The `--as` flag impersonates a subject. The format for ServiceAccounts is always `system:serviceaccount:<namespace>:<name>`. This is how Kubernetes represents ServiceAccount identities in its authorization system.

Let us confirm this works from inside an actual pod:

```bash
# Run a pod using the pod-lister SA
kubectl run rbac-test \
  --image=nicolaka/netshoot:latest \
  --namespace=web \
  --overrides='{"spec":{"serviceAccountName":"pod-lister"}}' \
  --command -- sleep 3600

kubectl wait pod/rbac-test -n web --for=condition=Ready --timeout=60s

# Call the Kubernetes API from inside the pod using the mounted token
kubectl exec -n web rbac-test -- sh -c '
  TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
  CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  curl -s --cacert $CA \
    -H "Authorization: Bearer $TOKEN" \
    https://kubernetes.default.svc/api/v1/namespaces/web/pods | \
    python3 -m json.tool 2>/dev/null | grep '"'"'name'"'"' | head -5
'
# "name": "rbac-test",
# "name": "token-inspector",
# ...
```

The pod successfully listed pods in its own namespace using its mounted ServiceAccount token.

---

### Exercise 3 — ClusterRole With RoleBinding vs ClusterRoleBinding

This exercise demonstrates the most commonly confused concept in RBAC: the same ClusterRole can be bound in two different ways with very different scope.

Nodes are cluster-scoped resources — they do not live in a namespace. Only a ClusterRole can include rules for cluster-scoped resources.

```bash
# Create a ClusterRole that can view nodes
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-viewer
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
EOF

# Create two ServiceAccounts to compare binding types
kubectl create serviceaccount ns-scoped -n web
kubectl create serviceaccount cluster-scoped -n web

# Bind the ClusterRole using a RoleBinding (namespace-scoped)
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: node-viewer-rolebinding
  namespace: web
subjects:
- kind: ServiceAccount
  name: ns-scoped
  namespace: web
roleRef:
  kind: ClusterRole          # Note: referencing a ClusterRole, not a Role
  name: node-viewer
  apiGroup: rbac.authorization.k8s.io
EOF

# Bind the ClusterRole using a ClusterRoleBinding (cluster-wide)
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-viewer-clusterrolebinding
subjects:
- kind: ServiceAccount
  name: cluster-scoped
  namespace: web
roleRef:
  kind: ClusterRole
  name: node-viewer
  apiGroup: rbac.authorization.k8s.io
EOF

# Test ns-scoped (RoleBinding) — can it list nodes?
kubectl auth can-i list nodes \
  --as=system:serviceaccount:web:ns-scoped
# no

# This is the key insight: even though nodes are cluster-scoped resources,
# a RoleBinding cannot grant access to them — the binding itself is namespace-scoped
# but nodes don't belong to any namespace, so the scope never matches.

# Test cluster-scoped (ClusterRoleBinding) — can it list nodes?
kubectl auth can-i list nodes \
  --as=system:serviceaccount:web:cluster-scoped
# yes

# Now add pod-listing rules to the same ClusterRole and re-test namespace behavior
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-and-pod-viewer
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
EOF

kubectl create serviceaccount ns-pod-viewer -n web

kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ns-pod-viewer-binding
  namespace: web
subjects:
- kind: ServiceAccount
  name: ns-pod-viewer
  namespace: web
roleRef:
  kind: ClusterRole
  name: node-and-pod-viewer
  apiGroup: rbac.authorization.k8s.io
EOF

# Can list pods in web (namespace-scoped resource, binding is in web)
kubectl auth can-i list pods \
  --as=system:serviceaccount:web:ns-pod-viewer \
  -n web
# yes

# Cannot list pods in ops (binding is only in web namespace)
kubectl auth can-i list pods \
  --as=system:serviceaccount:web:ns-pod-viewer \
  -n ops
# no

# Cannot list nodes (cluster-scoped resource, RoleBinding cannot grant this)
kubectl auth can-i list nodes \
  --as=system:serviceaccount:web:ns-pod-viewer
# no
```

The reason the RoleBinding can reference a ClusterRole at all is to enable permission reuse: define the rules once in a ClusterRole, bind them into specific namespaces via RoleBindings. This avoids copy-pasting identical Role definitions into every namespace.

---

### Exercise 4 — A Pod With No Permissions

The default ServiceAccount is not special — it has no permissions unless you explicitly grant them. This exercise makes that visible.

```bash
# Create a SA with deliberately no bindings
kubectl create serviceaccount no-perms -n ops

kubectl run no-perms-pod \
  --image=nicolaka/netshoot:latest \
  --namespace=ops \
  --overrides='{"spec":{"serviceAccountName":"no-perms"}}' \
  --command -- sleep 3600

kubectl wait pod/no-perms-pod -n ops --for=condition=Ready --timeout=60s

# Confirm auth can-i reports no permissions
kubectl auth can-i list pods \
  --as=system:serviceaccount:ops:no-perms \
  -n ops
# no

kubectl auth can-i get pods \
  --as=system:serviceaccount:ops:no-perms \
  -n ops
# no

# Demonstrate this from inside the pod — the API call should return 403 Forbidden
kubectl exec -n ops no-perms-pod -- sh -c '
  TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
  CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  curl -s --cacert $CA \
    -H "Authorization: Bearer $TOKEN" \
    https://kubernetes.default.svc/api/v1/namespaces/ops/pods
'
# {"kind":"Status","apiVersion":"v1","metadata":{},"status":"Failure",
#  "message":"pods is forbidden: User \"system:serviceaccount:ops:no-perms\"
#  cannot list resource \"pods\" in API group \"\" in the namespace \"ops\"",
#  "reason":"Forbidden","details":{"kind":"pods"},"code":403}
```

Notice that the error message tells you exactly what failed and why. The `User` field in the error shows the full ServiceAccount identity string. This is the same string you use with `--as` when testing permissions.

---

### Exercise 5 — Debugging a Broken RBAC Configuration

In real environments, broken RBAC is a common source of application failures. The symptoms are typically a pod failing with `403 Forbidden` errors when calling the Kubernetes API. This exercise walks through the diagnostic process.

Start by creating a deliberately broken setup:

```bash
# The application needs to list and watch configmaps in the web namespace
kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: config-reader
  namespace: web
EOF

# Create the correct Role
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: configmap-reader
  namespace: web
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "watch"]
EOF

# Create a RoleBinding — but with a bug: wrong namespace on the subject
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: config-reader-binding
  namespace: web
subjects:
- kind: ServiceAccount
  name: config-reader
  namespace: ops         # BUG: should be "web", SA actually lives in "web"
roleRef:
  kind: Role
  name: configmap-reader
  apiGroup: rbac.authorization.k8s.io
EOF

# Observe that the permission check fails
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:web:config-reader \
  -n web
# no

# Diagnostic step 1: describe the RoleBinding and read the subjects carefully
kubectl describe rolebinding config-reader-binding -n web
# Name:         config-reader-binding
# Labels:       <none>
# Annotations:  <none>
# Role:
#   Kind:  Role
#   Name:  configmap-reader
# Subjects:
#   Kind            Name           Namespace
#   ----            ----           ---------
#   ServiceAccount  config-reader  ops          <-- wrong namespace

# Diagnostic step 2: verify the SA actually exists where we think it does
kubectl get serviceaccount -n web
# NAME            SECRETS   AGE
# config-reader   0         1m
# default         0         10m
# ...

kubectl get serviceaccount -n ops
# NAME      SECRETS   AGE
# default   0         10m
# (config-reader is NOT here)

# Fix the binding — patch the subject namespace
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: config-reader-binding
  namespace: web
subjects:
- kind: ServiceAccount
  name: config-reader
  namespace: web         # FIXED
roleRef:
  kind: Role
  name: configmap-reader
  apiGroup: rbac.authorization.k8s.io
EOF

# Verify the fix
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:web:config-reader \
  -n web
# yes

# Check all permissions for this SA at once using --list
kubectl auth can-i --list \
  --as=system:serviceaccount:web:config-reader \
  -n web
# Resources                                       Non-Resource URLs   Resource Names   Verbs
# configmaps                                      []                  []               [get list watch]
# selfsubjectaccessreviews.authorization.k8s.io   []                  []               [create]
# selfsubjectrulesreviews.authorization.k8s.io    []                  []               [create]
# ...
```

The `kubectl auth can-i --list` command dumps every permission a subject has in a namespace. Use it during debugging — it is far faster than checking rules one by one. The `selfsubjectaccessreviews` entries in the output are always present because every authenticated subject can check their own permissions.

A second common bug is a wrong `roleRef.name`. RoleBindings are immutable on the `roleRef` field after creation — if you need to change it, you must delete and recreate the binding:

```bash
# Demonstrate the immutability of roleRef
kubectl patch rolebinding config-reader-binding -n web \
  --type='json' \
  -p='[{"op":"replace","path":"/roleRef/name","value":"some-other-role"}]'
# Error from server (Forbidden): rolebindings.rbac.authorization.k8s.io "config-reader-binding"
# is forbidden: cannot change roleRef

# If you need to change the role, delete and recreate
kubectl delete rolebinding config-reader-binding -n web
# Then kubectl apply the corrected version
```

---

## Key Takeaways

- **RBAC is additive-only.** There are no deny rules. A subject starts with zero permissions, and every binding adds to that set. Two bindings union their permissions — you cannot use one binding to cancel another. Design your bindings carefully upfront.

- **ClusterRole + RoleBinding is the recommended pattern** for namespace-scoped permissions. Define the rules once in a ClusterRole, deploy RoleBindings per namespace. This avoids duplicating Role definitions and makes it easy to update the permission template in one place.

- **A RoleBinding cannot grant access to cluster-scoped resources.** Nodes, PersistentVolumes, StorageClasses, and Namespaces themselves are cluster-scoped. No matter what ClusterRole you reference, a RoleBinding cannot convey access to those resources. You need a ClusterRoleBinding.

- **The subject namespace in a RoleBinding must match where the ServiceAccount lives.** Getting this wrong is the most common operational mistake and the most common reason RBAC silently fails without an obvious error on the binding object itself.

- **`kubectl auth can-i --as` is your first tool when debugging.** Run it before creating the pod, not after. The format for ServiceAccount impersonation is always `system:serviceaccount:<namespace>:<name>`.

- **`roleRef` is immutable after a binding is created.** If you need to change the role a binding points to, delete and recreate the binding. `kubectl apply` on a changed `roleRef` will fail.

- **CKA exam:** The exam frequently asks you to create a ServiceAccount, a Role or ClusterRole, and a binding to wire them together. Practice writing these three objects from memory. The `kubectl create role`, `kubectl create clusterrole`, `kubectl create rolebinding`, and `kubectl create clusterrolebinding` imperative commands are faster than writing YAML and are fully usable in the exam.

- **Disable token automounting for workloads that do not need it.** Setting `automountServiceAccountToken: false` on the ServiceAccount is a defense-in-depth measure. If a pod is compromised, an unmounted token cannot be used to pivot to the Kubernetes API.

---

## Cleanup

```bash
kind delete cluster --name lab01
```