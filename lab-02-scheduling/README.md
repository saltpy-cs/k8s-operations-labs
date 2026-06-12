# Lab 02 — Scheduling

## Objectives

- Understand how the kube-scheduler selects a node through the filter, score, and bind phases
- Learn the difference between `nodeSelector`, `nodeAffinity`, and `nodeName` — and when to use each
- Observe how taints block scheduling and how tolerations act as a key to unlock tainted nodes
- Understand the critical timing difference between `NoSchedule` and `NoExecute` taint effects
- Practice using pod anti-affinity to spread replicas across nodes for high availability
- Learn why "IgnoredDuringExecution" is in every affinity rule name and what it actually means

---

## Concepts

### How kube-scheduler Works

When you create a Pod, the kube-scheduler watches for Pods with no `spec.nodeName` set. It then runs a two-phase process to select the best node:

```
                    ┌─────────────────────────────────────────────┐
                    │              kube-scheduler                  │
                    │                                              │
  Pod created  ───► │  1. FILTER (eliminate unsuitable nodes)     │
  (nodeName="")     │     - Does node have enough CPU/memory?     │
                    │     - Does node match nodeSelector?         │
                    │     - Are taints tolerated?                 │
                    │     - Are affinity rules satisfied?         │
                    │                                              │
                    │  2. SCORE (rank the remaining nodes)        │
                    │     - LeastAllocated: prefer less-loaded    │
                    │     - NodeAffinity: prefer matching labels  │
                    │     - InterPodAffinity: co-locate or spread │
                    │                                              │
                    │  3. BIND (write nodeName to the Pod spec)   │
                    │     - Updates the API server                │
                    │     - kubelet on that node picks it up      │
                    └─────────────────────────────────────────────┘
```

The reason this matters for the exam: most scheduling problems are **filter failures** — the pod stays `Pending` because no node passes the filter. When debugging, always check `kubectl describe pod <name>` and look at the `Events` section — it will tell you exactly which filter rejected the pod.

### nodeSelector, nodeAffinity, and nodeName

There are three mechanisms for controlling which node a pod lands on, and they operate at different levels:

**`nodeName`** — bypasses the scheduler entirely. The kubelet on the named node will try to run the pod regardless of resources or taints. Use this only for debugging. It is almost never correct in production.

**`nodeSelector`** — a simple key/value label match. A pod with `nodeSelector: {disk: ssd}` will only schedule on nodes with exactly that label. It is effectively a required filter with no fallback.

**`nodeAffinity`** — the full-featured successor to `nodeSelector`. It supports `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, and `Lt` operators, and critically, it has two modes:

```
requiredDuringSchedulingIgnoredDuringExecution
       ↑                        ↑
  Hard constraint          Soft part: if a node's
  Must be satisfied        labels change AFTER the
  at schedule time         pod is running, the pod
                           is NOT evicted
```

```
preferredDuringSchedulingIgnoredDuringExecution
       ↑                        ↑
  Soft constraint          Same: running pods
  Scheduler will try,      are not affected by
  but schedules anyway     label changes
  if no match found
```

The "IgnoredDuringExecution" name tells you the system checks affinity once — at scheduling time — and never re-evaluates it. This is a deliberate design choice to avoid cascading evictions when operators relabel nodes.

### Taints and Tolerations

While node affinity is about attracting pods to nodes, **taints repel pods from nodes**. A taint on a node says "do not schedule here unless you explicitly tolerate this." A toleration on a pod says "I can handle nodes with this taint."

The three taint effects have different behaviours:

| Effect | New Pods | Existing Pods |
|---|---|---|
| `NoSchedule` | Blocked (hard) | Not affected |
| `PreferNoSchedule` | Avoided (soft) | Not affected |
| `NoExecute` | Blocked (hard) | **Evicted** unless they have a toleration |

This timing difference is the most important thing to understand. `NoSchedule` and `PreferNoSchedule` are scheduling-time-only decisions. `NoExecute` acts both at scheduling time AND on already-running pods — it will evict pods that do not tolerate it.

`NoExecute` tolerations can also include a `tolerationSeconds` value, which means the pod tolerates the taint for a limited time before being evicted. Kubernetes uses this internally for node conditions like `node.kubernetes.io/not-ready` — by default, pods get a 300-second toleration for node unreadiness before they are evicted.

**Why control-plane nodes use taints:** Your cluster's control-plane node has the taint `node-role.kubernetes.io/control-plane:NoSchedule`. This is how the cluster prevents regular workloads from landing on it. System pods like `kube-proxy` and CNI plugins have an explicit toleration for this taint — that is why they run everywhere.

```
Control-plane node
┌──────────────────────────────────┐
│  Taint: control-plane:NoSchedule │
│                                  │
│  ✓ kube-proxy     (has toleration)│
│  ✓ calico-node    (has toleration)│
│  ✗ nginx-deploy   (no toleration) │
└──────────────────────────────────┘
```

### Pod Affinity and Anti-Affinity

Pod affinity rules express "schedule this pod near/far from other pods." The key concept is the **topology key** — it defines what "near" means.

- `topologyKey: kubernetes.io/hostname` — "near" means same node
- `topologyKey: topology.kubernetes.io/zone` — "near" means same availability zone

**Anti-affinity for HA** is the canonical use case: if you have 3 replicas of a service, you want them on 3 different nodes so that no single node failure takes down more than one replica.

```yaml
podAntiAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - topologyKey: kubernetes.io/hostname   # "different node"
    labelSelector:
      matchLabels:
        app: my-service
```

The reason this is `required` for HA: if it were `preferred`, the scheduler might co-locate replicas when nodes are scarce, silently reducing your redundancy.

**When to use `topologySpreadConstraints` instead:** Pod anti-affinity with `required` gives you "at most one per node" semantics, but it can leave you with `Pending` pods if you have fewer nodes than replicas. `topologySpreadConstraints` is more flexible — it lets you express "spread as evenly as possible, with a maximum skew of 1." For most production HA scenarios, `topologySpreadConstraints` is the better choice, but anti-affinity is simpler and still valid for the CKA exam.

---

## Setup

```bash
# Create a 3-node kind cluster (1 control-plane, 2 workers)
cat <<EOF | kind create cluster --name lab02 --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF

# Verify all nodes are Ready
kubectl get nodes
# NAME                   STATUS   ROLES           AGE   VERSION
# lab02-control-plane    Ready    control-plane   60s   v1.29.x
# lab02-worker           Ready    <none>          45s   v1.29.x
# lab02-worker2          Ready    <none>          45s   v1.29.x

# Label the nodes for later exercises
kubectl label node lab02-worker  disk=ssd
kubectl label node lab02-worker2 disk=hdd

# Confirm labels are set
kubectl get nodes --show-labels | grep disk
```

---

## Exercises

### Exercise 1: nodeSelector — Targeting Nodes by Label

Node labels are the foundation of most scheduling decisions. In this exercise you will schedule a pod to a specific node using `nodeSelector`, then create a pod with a label that no node has.

```bash
# Inspect the labels on your worker nodes
kubectl get nodes -o wide
kubectl describe node lab02-worker | grep -A5 Labels

# Create a pod that requires an SSD node
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: ssd-pod
spec:
  nodeSelector:
    disk: ssd          # must match exactly — no operators, just key=value
  containers:
  - name: app
    image: nginx:alpine
EOF

# Watch it schedule
kubectl get pod ssd-pod -o wide
# NAME      READY   STATUS    NODE
# ssd-pod   1/1     Running   lab02-worker   ← correct: this node has disk=ssd

# Now create a pod that wants a label no node has
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  nodeSelector:
    accelerator: gpu   # no node has this label
  containers:
  - name: app
    image: nginx:alpine
EOF

# The pod will be stuck Pending
kubectl get pod gpu-pod
# NAME      READY   STATUS    RESTARTS   AGE
# gpu-pod   0/1     Pending   0          30s

# Look at the Events — the scheduler tells you exactly why
kubectl describe pod gpu-pod | tail -10
# Events:
#   Warning  FailedScheduling  default-scheduler  0/3 nodes are available:
#             1 node(s) had untolerated taint, 2 node(s) didn't match Pod's
#             node affinity/selector.

# Clean up
kubectl delete pod ssd-pod gpu-pod
```

Notice that the error message says "node affinity/selector" — internally, `nodeSelector` is implemented as an implicit required affinity rule.

### Exercise 2: Node Affinity — Required vs Preferred

`nodeAffinity` gives you the power of operators (`In`, `NotIn`, `Exists`) and two scheduling modes. Here you will see how switching from `required` to `preferred` unblocks a stuck pod.

```bash
# Create a pod with REQUIRED affinity for a label that doesn't exist
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: affinity-required
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: tier
            operator: In
            values:
            - premium     # no node has tier=premium
  containers:
  - name: app
    image: nginx:alpine
EOF

# Pod is Pending — required affinity with no matching node
kubectl get pod affinity-required
# NAME                READY   STATUS    RESTARTS   AGE
# affinity-required   0/1     Pending   0          20s

kubectl describe pod affinity-required | grep -A3 "Warning"
# Warning  FailedScheduling  0/3 nodes are available: 3 node(s) didn't match
#           Pod's node affinity/selector.

# Delete it and recreate with PREFERRED affinity for the same label
kubectl delete pod affinity-required

kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: affinity-preferred
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100       # weight 1-100; higher = more preferred
        preference:
          matchExpressions:
          - key: tier
            operator: In
            values:
            - premium     # still no node has this, but now it's a soft rule
  containers:
  - name: app
    image: nginx:alpine
EOF

# Now the pod schedules on any available node
kubectl get pod affinity-preferred -o wide
# NAME                READY   STATUS    NODE
# affinity-preferred  1/1     Running   lab02-worker2   ← schedules anywhere

# CKA EXAM TIP: required affinity = pod Pending if no match.
# preferred affinity = pod schedules even with no match. The exam may test
# this by giving you a Pending pod and asking you to fix the affinity rule.

kubectl delete pod affinity-preferred
```

### Exercise 3: NoSchedule Taint — Block New Pods, Spare Running Pods

This exercise demonstrates that `NoSchedule` is a scheduling-time gate only. Pods already running on the node when the taint is applied are unaffected.

```bash
# First, start a pod on worker2 with no special settings
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: existing-pod
spec:
  nodeName: lab02-worker2   # bypass scheduler, force placement
  containers:
  - name: app
    image: nginx:alpine
EOF

kubectl get pod existing-pod -o wide
# NAME           READY   STATUS    NODE
# existing-pod   1/1     Running   lab02-worker2

# Now taint the node with NoSchedule
kubectl taint node lab02-worker2 env=production:NoSchedule

# The existing pod is still running — NoSchedule does not evict
kubectl get pod existing-pod -o wide
# NAME           READY   STATUS    NODE
# existing-pod   1/1     Running   lab02-worker2   ← still here

# Try to schedule a new pod on the tainted node — it will be blocked
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: blocked-pod
spec:
  containers:
  - name: app
    image: nginx:alpine
EOF

kubectl get pod blocked-pod -o wide
# It schedules on lab02-worker (the untainted node), not lab02-worker2

# Now add a toleration to explicitly allow scheduling on the tainted node
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: toleration-pod
spec:
  tolerations:
  - key: env
    operator: Equal       # Equal requires a value; Exists matches any value
    value: production
    effect: NoSchedule    # must match the taint's effect exactly
  nodeSelector:
    disk: hdd             # direct it to worker2 specifically
  containers:
  - name: app
    image: nginx:alpine
EOF

kubectl get pod toleration-pod -o wide
# NAME             READY   STATUS    NODE
# toleration-pod   1/1     Running   lab02-worker2   ← toleration worked

kubectl delete pod existing-pod blocked-pod toleration-pod
```

The reason you need both the right `key`, `value`, and `effect` in a toleration is that they must match the taint exactly. A toleration for `NoSchedule` does not automatically tolerate `NoExecute`.

### Exercise 4: NoExecute Taint — Eviction of Running Pods

`NoExecute` is fundamentally different from `NoSchedule`. It actively evicts running pods that do not have a matching toleration.

```bash
# Start two pods on worker2 — one will have a toleration, one will not
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: no-toleration
spec:
  nodeName: lab02-worker2
  containers:
  - name: app
    image: nginx:alpine
---
apiVersion: v1
kind: Pod
metadata:
  name: with-toleration
spec:
  nodeName: lab02-worker2
  tolerations:
  - key: maintenance
    operator: Exists    # Exists matches any value, good for "I tolerate any maintenance taint"
    effect: NoExecute
  containers:
  - name: app
    image: nginx:alpine
EOF

# Both pods are running on worker2
kubectl get pods -o wide
# NAME              READY   STATUS    NODE
# no-toleration     1/1     Running   lab02-worker2
# with-toleration   1/1     Running   lab02-worker2

# Apply a NoExecute taint — watch what happens
kubectl taint node lab02-worker2 maintenance=drain:NoExecute

# Give it a few seconds, then check
kubectl get pods -o wide
# NAME              READY   STATUS    NODE
# no-toleration     0/1     Evicted   lab02-worker2   ← evicted immediately
# with-toleration   1/1     Running   lab02-worker2   ← toleration saved it

# This is how kubectl drain works internally — it adds a NoExecute taint
# to the node, which causes all non-tolerating pods to be evicted.

# CKA EXAM TIP: "drain" = cordon (NoSchedule) + evict running pods (NoExecute).
# "cordon" alone only adds NoSchedule — running pods are unaffected.

# Clean up taints and pods
kubectl taint node lab02-worker2 env=production:NoSchedule-   # the trailing - removes the taint
kubectl taint node lab02-worker2 maintenance=drain:NoExecute-
kubectl delete pod no-toleration with-toleration --ignore-not-found
```

### Exercise 5: Pod Anti-Affinity for High Availability

In production, you want replicas of a Deployment spread across nodes so a single node failure does not take down your service. Pod anti-affinity enforces this at scheduling time.

```bash
# First, deploy WITHOUT anti-affinity to see the default behaviour
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-no-spread
spec:
  replicas: 4
  selector:
    matchLabels:
      app: web-no-spread
  template:
    metadata:
      labels:
        app: web-no-spread
    spec:
      containers:
      - name: app
        image: nginx:alpine
EOF

kubectl get pods -o wide -l app=web-no-spread
# All 4 pods may cluster on one node — the scheduler just picks highest score

kubectl delete deployment web-no-spread

# Now deploy WITH required pod anti-affinity
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-spread
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-spread
  template:
    metadata:
      labels:
        app: web-spread
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: web-spread   # "don't co-locate with pods that have app=web-spread"
            topologyKey: kubernetes.io/hostname  # "hostname" = one per node
      containers:
      - name: app
        image: nginx:alpine
EOF

kubectl rollout status deployment/web-spread
kubectl get pods -o wide -l app=web-spread
# NAME                         READY   STATUS    NODE
# web-spread-xxx-aaa           1/1     Running   lab02-worker
# web-spread-xxx-bbb           1/1     Running   lab02-worker2
# web-spread-xxx-ccc           1/1     Running   lab02-control-plane  ← used control-plane!
# Notice: the scheduler spread across ALL available nodes including control-plane

# Try to scale beyond the number of nodes — it will block
kubectl scale deployment web-spread --replicas=4

kubectl get pods -l app=web-spread
# NAME                         READY   STATUS    NODE
# web-spread-xxx-aaa           1/1     Running   lab02-worker
# web-spread-xxx-bbb           1/1     Running   lab02-worker2
# web-spread-xxx-ccc           1/1     Running   lab02-control-plane
# web-spread-xxx-ddd           0/1     Pending   <none>   ← no node left to satisfy anti-affinity

kubectl describe pod -l app=web-spread | grep -A3 "Warning" | head -8
# Warning  FailedScheduling  0/3 nodes are available: 3 node(s) didn't match
#           pod anti-affinity rules.

# Scale back to 3 — the 4th pod was never safe to schedule anyway
kubectl scale deployment web-spread --replicas=3

# For comparison: if you change required to preferred, the 4th replica
# would schedule on an already-used node rather than staying Pending.
# That is the tradeoff: strict HA vs availability of the deployment itself.

kubectl delete deployment web-spread
```

Notice that anti-affinity with `requiredDuringScheduling` gives you a hard guarantee: at most one replica per node, always. The cost is that your maximum scale is bounded by the number of nodes.

---

## Key Takeaways

- **The scheduler runs filter then score then bind.** Pods stuck in `Pending` have failed the filter phase. `kubectl describe pod` Events always show which filter rejected them — read it before guessing.

- **`nodeName` bypasses the scheduler.** It ignores resource limits and taints. Use it only for debugging; it creates a pod that cannot be rescheduled if the node dies.

- **`nodeSelector` and `requiredDuringScheduling` affinity are both hard constraints.** A pod with either will stay `Pending` forever if no node matches. Switching to `preferredDuringScheduling` lets the pod schedule anywhere as a fallback.

- **`IgnoredDuringExecution` means affinity is checked once.** If you relabel a node after pods are running, those pods are not evicted. Kubernetes made this choice deliberately to avoid cascading disruptions from routine node maintenance.

- **`NoSchedule` gates future scheduling; `NoExecute` evicts current pods.** This distinction is frequently tested on the CKA exam. When you need to drain a node for maintenance, you need `NoExecute` (or just use `kubectl drain`, which handles both).

- **`kubectl drain` = `kubectl cordon` + eviction.** `cordon` alone only adds `NoSchedule` — running pods keep running. `drain` goes further by triggering eviction of running pods via `NoExecute`.

- **Taints and node affinity are complementary, not interchangeable.** Taints repel all pods by default (opt-in via toleration). Node affinity attracts specific pods. The common pattern is: taint a node to keep general workloads off, then use affinity to pull the right workloads onto it.

- **Required pod anti-affinity caps your replica count at the number of nodes.** For production deployments where you want to scale beyond that ceiling, use `topologySpreadConstraints` with `whenUnsatisfiable: DoNotSchedule` and a `maxSkew` instead — it gives you spread guarantees without a hard cap.

---

## Cleanup

```bash
kind delete cluster --name lab02
```