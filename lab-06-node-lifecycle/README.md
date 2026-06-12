# Lab 06 — Node Lifecycle

## Objectives

- Understand how kubelet registers a node with the API server and what information a node advertises (capacity, allocatable, conditions)
- Learn what each node condition means, what triggers it, and how the scheduler and eviction controller use condition data
- Distinguish between cordon and drain — why they are different operations and when to use each
- Practice draining a node safely and understand how PodDisruptionBudgets interact with drain
- Simulate a node failure by stopping kubelet and observe the Not Ready eviction cascade
- Understand uncordon's behaviour and why existing pods do not automatically rebalance after a node comes back

---

## Concepts

### Node Registration: How a Node Joins the Cluster

When a new worker node starts, it does not wait to be invited — the **kubelet registers itself** with the API server. This is a pull model in reverse: the node bootstraps, reads its kubeconfig (usually `/etc/kubernetes/kubelet.conf`), and makes a `POST /api/v1/nodes` request to create its own Node object.

The Node object the kubelet creates includes:

- **Capacity** — the raw hardware totals: total CPU cores, total RAM, maximum number of pods the node can theoretically host (default 110)
- **Allocatable** — capacity minus what Kubernetes reserves for itself (kube-reserved) and for OS processes (system-reserved). Allocatable is what the scheduler actually considers when placing pods.
- **NodeInfo** — kernel version, OS, container runtime version, kubelet version, kube-proxy version
- **Labels** — including `kubernetes.io/hostname`, `kubernetes.io/os`, `kubernetes.io/arch`, and any custom labels added via kubelet flags or manually after the fact

```
┌──────────────────────────────────────────────────────────────────┐
│                       Worker Node Boot                           │
│                                                                  │
│  kubelet starts                                                  │
│       │                                                          │
│       ▼                                                          │
│  reads /etc/kubernetes/kubelet.conf  (has API server address     │
│  and a bootstrap token or client cert to authenticate)           │
│       │                                                          │
│       ▼                                                          │
│  POST /api/v1/nodes  ──────────────────────►  kube-apiserver     │
│  { capacity, allocatable, nodeInfo, labels }        │            │
│                                                     ▼            │
│                                               Node object        │
│                                               stored in etcd     │
│       │                                                          │
│  kubelet starts periodic status updates (every 10s by default)  │
│  updating node conditions, resource usage, pod statuses          │
└──────────────────────────────────────────────────────────────────┘
```

**Capacity vs Allocatable** is one of the most misunderstood distinctions for new operators. If a node has 4 CPU and kubelet is configured with `--kube-reserved=cpu=200m,memory=500Mi` and `--system-reserved=cpu=100m,memory=300Mi`, then:

- Capacity: 4000m CPU
- Allocatable: 4000m - 200m - 100m = 3700m CPU

Your pod requests are compared against Allocatable, not Capacity. A node can appear to have headroom when looking at raw hardware but reject pods because Allocatable is exhausted.

### Node Conditions: What They Mean and What Triggers Them

The kubelet continuously monitors the health of the node and reports its findings as **conditions** on the Node object. The scheduler and the node lifecycle controller both read these conditions to make decisions.

| Condition | Type | Healthy Value | What Triggers It |
|:---|:---|:---|:---|
| Ready | True/False/Unknown | True | kubelet is running and the node is healthy. False = kubelet reports problems. Unknown = API server has not heard from kubelet in `node-monitor-grace-period` (default 40s). |
| DiskPressure | True/False | False | Available disk on node falls below `--eviction-hard=nodefs.available<X%` threshold. Kubelet begins evicting pods by disk usage. |
| MemoryPressure | True/False | False | Available memory falls below `--eviction-hard=memory.available<X` threshold. Kubelet evicts pods with no requests/limits first. |
| PIDPressure | True/False | False | Number of process IDs on the node exceeds `--eviction-hard=pid.available<X` threshold. Less commonly hit but can occur on nodes running many containers. |
| NetworkUnavailable | True/False | False | Set by the CNI plugin when network is not correctly configured. If your CNI crashes or is misconfigured, this condition appears. |

When **Ready** goes to `False` or `Unknown`, the node lifecycle controller adds a taint to the node:

```
node.kubernetes.io/not-ready:NoExecute
```

Pods that do not tolerate this taint will be evicted after the toleration expires (default 300 seconds). This 5-minute wait exists deliberately — the cluster gives the node time to recover from a transient network blip before disrupting workloads.

### Cordon: Marking a Node Unschedulable

`kubectl cordon <node>` sets `spec.unschedulable: true` on the Node object. That is the entire operation. Nothing else changes.

```
Before cordon:                        After cordon:

  ┌────────────────────┐               ┌────────────────────┐
  │  worker-1          │               │  worker-1          │
  │  schedulable       │               │  SchedulingDisabled│
  │                    │               │                    │
  │  pod-a  pod-b      │               │  pod-a  pod-b      │
  │  pod-c             │               │  pod-c             │
  └────────────────────┘               └────────────────────┘
                                              ▲
  New pod request ──────────────────────────── scheduler sees
                                              Unschedulable=true
                                              and skips this node
```

Key facts about cordon:
- **Existing pods are not touched.** They keep running on the node until they are deleted or the node itself fails.
- **New pods avoid the node.** The scheduler filters out unschedulable nodes early in the filtering phase.
- **DaemonSet pods are still placed** on cordoned nodes — DaemonSet controller bypasses the scheduler's unschedulable check by setting `tolerations` for `node.kubernetes.io/unschedulable:NoSchedule`.
- Cordon is reversible at any time with `kubectl uncordon`. No pods are moved.

### Drain: Graceful Pod Eviction

`kubectl drain <node>` does two things in sequence:

1. **Cordons the node** (sets Unschedulable=true)
2. **Evicts all eligible pods** from the node one by one

Eviction is not the same as deletion. An eviction is an API call to the Eviction API (`POST /api/v1/namespaces/<ns>/pods/<name>/eviction`) which respects PodDisruptionBudgets before it proceeds. Only if the PDB permits the eviction does the API server then delete the pod.

```
kubectl drain worker-1
       │
       ├─ 1. Cordon: spec.unschedulable = true
       │
       └─ 2. For each pod on the node:
              │
              ├─ Is it a DaemonSet pod?
              │     ├─ YES: skip (unless --ignore-daemonsets is set)
              │     │       drain will ERROR without this flag
              │     └─ NO: continue
              │
              ├─ Is it a static pod? (managed by kubelet directly)
              │     ├─ YES: skip
              │     └─ NO: continue
              │
              ├─ Is it an unmanaged pod (no ownerReference)?
              │     ├─ YES: drain ERROR unless --force is set
              │     └─ NO: continue
              │
              └─ POST /eviction → PDB check → if OK: delete pod
                                              if NOT OK: wait
```

**Why drain instead of just rebooting the node?**

When you reboot a node without draining first:
- Pods on that node die immediately and abruptly — no graceful shutdown signal
- The Deployment controller detects missing pods and starts replacements, but those replacements must be scheduled and started from scratch
- During those ~30-60 seconds, requests that were being served by those pods are dropped
- If the node had 3 replicas of a 3-replica Deployment, all 3 are lost simultaneously

When you drain before rebooting:
- Each pod is sent `SIGTERM` and given `terminationGracePeriodSeconds` to shut down cleanly
- The replacement pod is **started on another node before the original is deleted** (eviction waits for the replacement to be ready if configured)
- Traffic is shifted away gracefully before the node goes down
- No requests are dropped if the application handles SIGTERM correctly

### PodDisruptionBudgets and Their Interaction with Drain

A **PodDisruptionBudget** (PDB) is a policy object that tells Kubernetes: "never let voluntary disruptions reduce available replicas below this threshold."

```yaml
spec:
  minAvailable: 2       # at least 2 pods must be running at all times
  selector:
    matchLabels:
      app: my-app
```

`minAvailable` can be a count or a percentage. `maxUnavailable` is the alternative — expressed as how many can be down at once.

When `kubectl drain` tries to evict a pod and a PDB protects it:

```
drain issues eviction request
       │
       ▼
API server checks PDB:
  current healthy pods = 2
  minAvailable = 2
  evicting 1 would leave 1 healthy pod
  1 < 2  ──►  EVICTION DENIED (429 Too Many Requests)
       │
       ▼
drain retries every 5 seconds, waiting indefinitely
  (or until --timeout is reached)
       │
       ▼
Once a replacement pod starts elsewhere and becomes Ready:
  current healthy pods = 3
  evicting 1 would leave 2 healthy pods
  2 >= 2  ──►  EVICTION PERMITTED
```

This is the correct behaviour — the PDB is protecting your application's availability. Drain will eventually succeed once there is enough capacity on other nodes. If it never succeeds (e.g. a 3-replica app with `minAvailable=3` and only one other node with room for 2 pods), drain will hang until `--timeout` is reached.

### Uncordon: Bringing a Node Back — But Pods Don't Rebalance

`kubectl uncordon <node>` sets `spec.unschedulable: false`. The node is now eligible to receive new pods again. That is all.

**Existing pods that were evicted from this node during drain do not move back.** They are already running happily on other nodes. Kubernetes has no built-in rebalancing mechanism — pods are only scheduled when they are being created, not when a previously-used node becomes available again.

This means after you drain-reboot-uncordon a node, your cluster may be unevenly loaded for an extended period. Solutions include:

- **Descheduler** (a separate tool, not built into Kubernetes): periodically evicts pods from overloaded nodes so the scheduler can rebalance them
- Rolling restart of a Deployment: `kubectl rollout restart deployment/<name>` recreates all pods, which the scheduler distributes using its current view of cluster state

### The Not Ready Eviction Cascade

When a node loses contact with the API server (network partition, kernel panic, kubelet crash), the following sequence unfolds:

```
t=0s    kubelet stops sending heartbeats to API server

t=40s   node-monitor-grace-period expires
        Node condition: Ready → Unknown
        node lifecycle controller adds taint:
          node.kubernetes.io/not-ready:NoExecute

t=40-300s   Pods on the node tolerate the taint for 300s (default)
            (controlled by pod spec tolerationSeconds or
             automatically added by the node lifecycle controller)
            Pods continue running (or appear to — we do not know)

t=300s  tolerationSeconds expires
        API server deletes the pods from etcd
        Deployment controller creates replacements on healthy nodes
        The original pods on the dead node: still running if the
        node is actually alive but just network-partitioned

t=?     If the node comes back, its kubelet tries to reconcile
        Some pods may be running on the node that the API server
        thinks are dead — kubelet will stop them
```

The 5-minute wait before eviction is a deliberate trade-off. A shorter timeout means faster recovery but more disruption from false positives (a node that is briefly unreachable but healthy). A longer timeout means less disruption but slower recovery.

You can configure `tolerationSeconds` per pod using tolerations, or cluster-wide via the `DefaultTolerationSeconds` admission plugin (`--default-not-ready-toleration-seconds` on the API server).

---

## Setup

```bash
# Create the kind-config.yaml for a 3-node cluster
cat > /tmp/lab06-kind-config.yaml << 'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

# Create the cluster
kind create cluster --name lab06 --config /tmp/lab06-kind-config.yaml

# Verify all three nodes are present and Ready
kubectl get nodes --context kind-lab06
# Expected:
# NAME                   STATUS   ROLES           AGE   VERSION
# lab06-control-plane    Ready    control-plane   60s   v1.x.x
# lab06-worker           Ready    <none>          45s   v1.x.x
# lab06-worker2          Ready    <none>          45s   v1.x.x

# Label the workers for easier reference in exercises
kubectl label node lab06-worker node-role.kubernetes.io/worker=true
kubectl label node lab06-worker2 node-role.kubernetes.io/worker=true

# Create a namespace for this lab
kubectl create namespace lab06

# Verify the cluster is healthy
kubectl cluster-info --context kind-lab06
```

---

## Exercises

### Exercise 1 — Inspect a Node: Capacity, Allocatable, and Conditions

Before managing node lifecycle, understand what a node reports about itself. The `kubectl describe node` output is dense — this exercise walks through the most important sections.

```bash
# Full node description — we will break down each section below
kubectl describe node lab06-worker

# --- Capacity and Allocatable ---
# Extract just the capacity and allocatable sections
kubectl get node lab06-worker -o jsonpath='{.status.capacity}' | python3 -m json.tool
# Expected (values will vary by machine):
# {
#   "cpu": "8",
#   "ephemeral-storage": "...",
#   "hugepages-1Gi": "0",
#   "hugepages-2Mi": "0",
#   "memory": "16384Mi",
#   "pods": "110"
# }

kubectl get node lab06-worker -o jsonpath='{.status.allocatable}' | python3 -m json.tool
# Expected: slightly less than capacity due to kube-reserved and system-reserved
# In kind clusters the difference is small because kind does not configure large reservations

# Compare them side by side
kubectl get node lab06-worker -o custom-columns=\
'CAPACITY_CPU:.status.capacity.cpu,ALLOC_CPU:.status.allocatable.cpu,'\
'CAPACITY_MEM:.status.capacity.memory,ALLOC_MEM:.status.allocatable.memory'

# --- Conditions ---
kubectl get node lab06-worker -o jsonpath='{.status.conditions[*].type}' && echo
# Expected: MemoryPressure DiskPressure PIDPressure Ready

# Get all conditions with their status and reason
kubectl get node lab06-worker -o json | \
  python3 -c "
import json, sys
node = json.load(sys.stdin)
for c in node['status']['conditions']:
    print(f\"{c['type']:20} {c['status']:8} {c['reason']}\")"
# Expected:
# MemoryPressure       False    KubeletHasSufficientMemory
# DiskPressure         False    KubeletHasNoDiskPressure
# PIDPressure          False    KubeletHasSufficientPID
# Ready                True     KubeletReady

# --- Control plane taints ---
# The control plane node has a taint that prevents regular pods from scheduling there
kubectl describe node lab06-control-plane | grep -A5 Taints
# Expected:
# Taints: node-role.kubernetes.io/control-plane:NoSchedule
# This is why your workloads land on worker nodes automatically

# The worker nodes should have no taints (or just the not-ready taint while booting)
kubectl describe node lab06-worker | grep -A5 Taints
# Expected:
# Taints: <none>

# --- NodeInfo ---
# See the full system information the kubelet reported
kubectl get node lab06-worker -o jsonpath='{.status.nodeInfo}' | python3 -m json.tool
# Expected: kernelVersion, osImage, containerRuntimeVersion, kubeletVersion, etc.
```

### Exercise 2 — Cordon a Node, Observe Scheduling Behaviour, Then Uncordon

This exercise demonstrates cordon's exact scope: new pods avoid the cordoned node, but existing pods are untouched. After uncordon, notice that the scheduler does not rebalance.

```bash
# Cordon worker2 before deploying
kubectl cordon lab06-worker2

# Verify the node is now marked Unschedulable
kubectl get nodes
# Expected:
# NAME                   STATUS                     ROLES
# lab06-control-plane    Ready                      control-plane
# lab06-worker           Ready                      <none>
# lab06-worker2          Ready,SchedulingDisabled   <none>
#                                ^^^^^^^^^^^^^^^^^^^^ this is the cordon flag

# Also check the spec directly
kubectl get node lab06-worker2 -o jsonpath='{.spec.unschedulable}'
# Expected: true

# Deploy a 6-replica Deployment — with worker2 cordoned, all pods must go to worker
kubectl apply -f - << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-cordon
  namespace: lab06
spec:
  replicas: 6
  selector:
    matchLabels:
      app: web-cordon
  template:
    metadata:
      labels:
        app: web-cordon
    spec:
      containers:
        - name: web
          image: nginx:alpine
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
EOF

# Wait for pods to be Running
kubectl rollout status deployment/web-cordon -n lab06

# Check where every pod landed
kubectl get pods -n lab06 -o wide
# Expected: ALL 6 pods show NODE=lab06-worker
# lab06-worker2 is SchedulingDisabled so the scheduler skips it entirely

# Now uncordon worker2
kubectl uncordon lab06-worker2

# Verify the node is schedulable again
kubectl get nodes
# Expected: lab06-worker2 now shows STATUS=Ready (no longer SchedulingDisabled)

# Check the pods again — do any move to worker2?
kubectl get pods -n lab06 -o wide
# Expected: ALL 6 pods are STILL on lab06-worker
# Uncordon does not rebalance. Pods are only scheduled at creation time.
# The existing pods have no reason to move — they are healthy where they are.

# To confirm: scale up to 8 replicas and watch where the NEW pods land
kubectl scale deployment web-cordon -n lab06 --replicas=8
kubectl get pods -n lab06 -o wide --watch
# Expected: the 2 new pods can land on either worker (worker2 is schedulable again)

# Clean up
kubectl delete deployment web-cordon -n lab06
```

### Exercise 3 — Drain a Worker Node and Watch Pod Rescheduling

This exercise shows the full drain cycle: deploy across both workers, drain one, watch eviction, verify the drained node is Unschedulable.

```bash
# Deploy a 3-replica Deployment — pods should spread across both workers
kubectl apply -f - << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-drain
  namespace: lab06
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-drain
  template:
    metadata:
      labels:
        app: web-drain
    spec:
      # Spread pods across nodes using topology spread
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: web-drain
      containers:
        - name: web
          image: nginx:alpine
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
EOF

kubectl rollout status deployment/web-drain -n lab06

# Check the initial distribution — pods should be spread across both workers
kubectl get pods -n lab06 -o wide
# Expected: some pods on lab06-worker, some on lab06-worker2

# In a separate terminal (or use --watch), watch for pod changes
# kubectl get pods -n lab06 -o wide --watch

# Drain lab06-worker — note the required flags
kubectl drain lab06-worker \
  --ignore-daemonsets \
  --delete-emptydir-data

# --ignore-daemonsets: required because kube-proxy (and kindnet) run as DaemonSets
#   on every node. Without this flag, drain errors out because it cannot evict them.
# --delete-emptydir-data: if any pod has an emptyDir volume, drain will refuse
#   without this flag (emptyDir data is lost on eviction — this flag says "I accept that")

# Expected drain output:
# node/lab06-worker cordoned
# Warning: ignoring DaemonSet-managed Pods: kube-system/kindnet-..., kube-system/kube-proxy-...
# evicting pod lab06/web-drain-xxxxxxxx-xxxxx
# evicting pod lab06/web-drain-xxxxxxxx-yyyyy
# pod/web-drain-xxxxxxxx-xxxxx evicted
# pod/web-drain-xxxxxxxx-yyyyy evicted
# node/lab06-worker drained

# Verify the drained node is now Unschedulable
kubectl get nodes
# Expected: lab06-worker shows Ready,SchedulingDisabled

# Verify all 3 replicas are now running on lab06-worker2
kubectl get pods -n lab06 -o wide
# Expected: all pods show NODE=lab06-worker2

# Simulate the maintenance work, then uncordon
kubectl uncordon lab06-worker

# Verify the node is schedulable again
kubectl get nodes
# Expected: lab06-worker shows Ready

# Note: the pods do not move back. They stay on lab06-worker2.
kubectl get pods -n lab06 -o wide

# Clean up
kubectl delete deployment web-drain -n lab06
```

### Exercise 4 — PodDisruptionBudget Blocks Drain Until Compliance Is Restored

This exercise shows how a PDB interacts with drain. When the drain would violate the budget, it blocks and waits — this is the intended safety mechanism.

```bash
# Deploy a 3-replica Deployment, spread across both workers
kubectl apply -f - << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-pdb
  namespace: lab06
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-pdb
  template:
    metadata:
      labels:
        app: web-pdb
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: web-pdb
      containers:
        - name: web
          image: nginx:alpine
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
EOF

kubectl rollout status deployment/web-pdb -n lab06

# Confirm distribution across both workers
kubectl get pods -n lab06 -o wide
# Expected: 2 pods on one worker, 1 pod on the other (3 total, spread across 2 nodes)

# Create a PodDisruptionBudget: at least 2 pods must be available at all times
kubectl apply -f - << 'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: lab06
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web-pdb
EOF

# Check the PDB status — should show 3 expected, 3 current, 1 allowed disruption
kubectl get pdb web-pdb -n lab06
# Expected:
# NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# web-pdb   2               N/A               1                     10s
# ALLOWED DISRUPTIONS=1 means we can evict at most 1 pod right now

# Now identify which worker has 2 pods (that is the node whose drain would violate the PDB)
kubectl get pods -n lab06 -o wide | grep web-pdb
# Find the node with 2 pods — call it BUSY_NODE

# Try to drain the node with 2 pods of our Deployment
# Replace lab06-worker or lab06-worker2 with whichever has 2 pods
BUSY_NODE=$(kubectl get pods -n lab06 -o wide | grep web-pdb | \
  awk '{print $7}' | sort | uniq -c | sort -rn | head -1 | awk '{print $2}')
echo "Node with 2 pods: $BUSY_NODE"

# Drain with a short timeout so it fails after 30s rather than waiting indefinitely
kubectl drain $BUSY_NODE \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=30s

# Expected behaviour:
# node/<BUSY_NODE> cordoned
# evicting pod lab06/web-pdb-xxxxxxxx-aaaaa    (first pod: OK, 2 remain >= minAvailable)
# evicting pod lab06/web-pdb-xxxxxxxx-bbbbb    (second pod: BLOCKED — would leave 1 < 2)
# error when evicting pods ["web-pdb-xxxxxxxx-bbbbb"] (will retry after 5s): ...
#   Cannot evict pod as it would violate the pod's disruption budget.
# ... (keeps retrying until --timeout)
# error: unable to drain node "lab06-worker" due to error: ...
#   global timeout reached: 30s

# The drain has cordoned the node but could not finish evicting all pods
# Worker is now unschedulable — uncordon to restore it
kubectl uncordon $BUSY_NODE

# The PDB correctly protected the application from being fully disrupted
# In a real drain (longer timeout), drain would eventually succeed once
# a replacement pod started on the other worker and became Ready,
# at which point ALLOWED DISRUPTIONS increases back to 1

# Observe: try draining the node with only 1 pod — PDB allows this
QUIET_NODE=$(kubectl get pods -n lab06 -o wide | grep web-pdb | \
  awk '{print $7}' | sort | uniq -c | sort -n | head -1 | awk '{print $2}')
echo "Node with 1 pod: $QUIET_NODE"

kubectl drain $QUIET_NODE \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=60s
# Expected: succeeds — evicting the 1 pod leaves 2 pods running, which satisfies minAvailable=2

kubectl get pods -n lab06 -o wide
# All 3 pods are on the non-drained worker

kubectl uncordon $QUIET_NODE

# Clean up
kubectl delete deployment web-pdb -n lab06
kubectl delete pdb web-pdb -n lab06
```

### Exercise 5 — Simulate Node Failure: Kill Kubelet and Watch the Not Ready Cascade

This exercise simulates what happens when a worker node loses its kubelet — the most common real-world node failure pattern. You will observe the condition change, the taint addition, and pod eviction in real time.

```bash
# Deploy a 2-replica Deployment — put both replicas on a single worker
# by temporarily cordoning the other
kubectl cordon lab06-worker2

kubectl apply -f - << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-failure
  namespace: lab06
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-failure
  template:
    metadata:
      labels:
        app: web-failure
    spec:
      containers:
        - name: web
          image: hashicorp/http-echo:latest
          args:
            - "-text=hello from $(POD_NAME)"
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
EOF

kubectl rollout status deployment/web-failure -n lab06

# Verify both pods are on lab06-worker
kubectl get pods -n lab06 -o wide
# Expected: both pods on lab06-worker

# Uncordon worker2 so pods can reschedule there after worker fails
kubectl uncordon lab06-worker2

# --- Simulate kubelet failure ---
# In kind, nodes are Docker containers. We can exec into the container and stop kubelet.
docker exec lab06-worker systemctl stop kubelet

# Now watch what happens to the node — poll in a loop
# In a separate terminal run: watch kubectl get nodes
# Here we demonstrate the progression manually:

# t~0s: node still appears Ready (API server has 40s grace period)
kubectl get nodes
# Expected: lab06-worker   Ready   <none>   ...

# Wait for the grace period to expire (~40s)
echo "Waiting 50 seconds for node-monitor-grace-period to expire..."
# (In practice you would watch in a separate terminal)

# t~40s: node transitions to NotReady
# kubectl get nodes will show:
# lab06-worker   NotReady   <none>   ...

# Check that the not-ready taint was added
kubectl describe node lab06-worker | grep -A5 Taints
# Expected:
# Taints: node.kubernetes.io/not-ready:NoExecute
#         (this taint triggers eviction after tolerationSeconds)

# Check the Ready condition
kubectl get node lab06-worker -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
# Expected: Unknown  (kubelet stopped sending heartbeats — API server doesn't know if up or down)

# Wait for the toleration to expire (default 300s / 5 minutes)
# For lab speed, the kind cluster uses shorter timeouts; observe the pod status
kubectl get pods -n lab06 -o wide --watch
# After tolerationSeconds expires, pods on lab06-worker change to Terminating
# New pods are created on lab06-worker2

# Once eviction occurs, you should see the replacements Running on worker2
kubectl get pods -n lab06 -o wide
# Expected: 2 Running pods on lab06-worker2
#           (old pods may show as Terminating — they will clear once node is back)

# --- Restart kubelet and observe recovery ---
docker exec lab06-worker systemctl start kubelet

# Watch the node come back
kubectl get nodes --watch
# Expected progression: NotReady → Ready (takes ~30s)

# Check what happened to the pods that were "Terminating" on the recovered node
kubectl get pods -n lab06 -o wide
# The API server already deleted those pods from etcd when it issued evictions
# The recovering kubelet's local kubelet reconciles: stops the containers that
# do not match etcd state. The replacement pods on worker2 keep running.

# The Deployment now has 2 healthy replicas on worker2 (or distributed across both workers)

# Clean up
kubectl delete deployment web-failure -n lab06
```

---

## Key Takeaways

- **Capacity vs Allocatable** are not the same number. The scheduler places pods based on Allocatable. A node can have free hardware but reject pods if reservations consume the gap — always check Allocatable, not Capacity, when diagnosing scheduling failures.

- **Cordon** only sets `spec.unschedulable: true`. It does nothing to existing pods. Use it when you want to prevent new work from landing on a node without disrupting what is already running — for example, when you are about to run a disk-heavy maintenance job and do not want interference.

- **Drain** = cordon + evict. The eviction API respects PodDisruptionBudgets. Always pass `--ignore-daemonsets` (DaemonSet pods cannot and should not be evicted) and consider `--delete-emptydir-data` if your workloads use emptyDir. Forgetting `--ignore-daemonsets` is the most common CKA mistake with drain.

- **PodDisruptionBudgets are enforced at eviction time, not at drain time.** Drain does not read your PDBs upfront — it tries to evict each pod and receives a 429 if the PDB blocks it. This means drain will block mid-way through if PDB compliance cannot be satisfied. Set `--timeout` to prevent indefinite blocking in automated pipelines.

- **Uncordon does not rebalance.** After bringing a node back online, existing pods stay wherever they landed after eviction. If workload distribution matters, use the Descheduler or trigger a rolling restart. On the CKA exam, do not expect uncordon to move pods — it will not.

- **The Not Ready eviction cascade has a built-in 5-minute delay.** This is `tolerationSeconds=300` on the `node.kubernetes.io/not-ready:NoExecute` taint. The delay exists to absorb transient failures (network blips, brief overloads) without disrupting workloads. If your cluster needs faster recovery, reduce `--default-not-ready-toleration-seconds` on the API server, but understand you increase disruption from false positives.

- **For the CKA exam**: drain is tested in almost every sitting. Know the three flags — `--ignore-daemonsets`, `--delete-emptydir-data`, and `--force` (for unmanaged pods). Know that drain will fail if a PDB blocks eviction and the pod is not rescheduled elsewhere. Know the difference between a cordoned node (Unschedulable) and a NotReady node (health problem).

- **In production, drain before any planned node maintenance** — OS patching, kernel upgrades, cloud provider instance restarts. Rebooting without draining means abrupt pod death, potential data loss for StatefulSets without proper shutdown handling, and a 5-minute gap before the cluster even starts replacing the lost pods.

---

## Cleanup

```bash
# Delete all resources created in this lab
kubectl delete namespace lab06

# Uncordon any nodes that may still be cordoned
kubectl uncordon lab06-worker 2>/dev/null || true
kubectl uncordon lab06-worker2 2>/dev/null || true

# Restart kubelet in case it was stopped during Exercise 5
docker exec lab06-worker systemctl start kubelet 2>/dev/null || true

# Delete the kind cluster
kind delete cluster --name lab06

# Remove the kind config file
rm -f /tmp/lab06-kind-config.yaml

# Verify the cluster is gone
kind get clusters
# Expected: lab06 is no longer listed
```
