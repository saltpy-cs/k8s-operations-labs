# Lab 08 — Advanced Scheduling (Beyond CKA)

## Objectives

- Understand how PriorityClass drives preemption — high-priority pods that cannot schedule will evict lower-priority pods to make room
- Learn the difference between PodDisruptionBudget `maxUnavailable` and `minAvailable` and when each is more expressive
- Practice TopologySpreadConstraints to distribute pods evenly across nodes or zones, with control over how much imbalance is permitted
- Observe the difference between TopologySpreadConstraints (flexible skew) and pod anti-affinity (binary per-node gate)
- Understand the `globalDefault` PriorityClass and what happens to pods that have no explicit priority set
- Learn how the scheduler's scoring phase works and which plugins influence pod placement beyond filtering

---

## Concepts

### The Scheduler's Two Phases: Filter and Score

Lab 02 introduced the scheduler's filter phase — it eliminates nodes that cannot run a pod. What happens next is equally important for production behaviour.

After filtering, the scheduler runs a **scoring phase** across all nodes that passed. Each node receives a score from 0 to 100 based on a set of plugin weights. The node with the highest total score wins. The key scoring plugins you should know:

```
After filtering, 3 nodes remain:

  Node A: 2 CPU remaining, image NOT cached, no affinity match
  Node B: 1 CPU remaining, image cached,     no affinity match
  Node C: 3 CPU remaining, image NOT cached, affinity preferred match

Scoring plugins run:

  LeastAllocated    → prefers nodes with more free CPU/memory
                      Node C scores highest (most free CPU)
  ImageLocality     → prefers nodes where the container image is already pulled
                      Node B scores highest (image cached = faster startup)
  NodeAffinity      → adds score if preferred affinity rules match
                      Node C scores highest (preferred affinity hit)
  InterPodAffinity  → adjusts score based on co-location preferences

Final combined score picks the winner — typically the node with the
most free resources AND any preferred affinity bonuses.
```

This means two things for production: first, pod placement is not random — the scheduler actively tries to spread load. Second, if you have strong preferences (zone, image locality, affinity), you can influence placement without hard constraints by using the scoring phase via `preferredDuringScheduling` and `TopologySpreadConstraints` with `ScheduleAnyway`.

> **Note:** The scoring phase only runs if more than one node passes the filter. If only one node passes, it wins by default regardless of its score.

### PriorityClass and Preemption

A `PriorityClass` assigns a numeric priority to pods. Higher numbers mean higher priority. When the scheduler cannot find a node for a high-priority pod — because all nodes are full — it enters the **preemption** phase:

```
High-priority pod arrives → scheduler runs filter → all nodes fail

Preemption kicks in:
  1. Scheduler identifies nodes where evicting lower-priority pods
     would make enough room for the high-priority pod
  2. It selects the node that minimises disruption
     (prefer evicting the fewest pods, prefer evicting pods that
     are already being gracefully terminated)
  3. It marks the lower-priority pods for termination
  4. Once they terminate (respecting terminationGracePeriodSeconds),
     the high-priority pod is scheduled onto the freed node
```

This is fundamentally different from resource limits. A pod's resource limits cap what it can consume at runtime. A pod's priority controls the scheduler's triage decisions — which pods get a node when there is not enough capacity for everyone.

```
PriorityClass values (built-in system classes):
  system-cluster-critical: 2000000000   (etcd, kube-apiserver)
  system-node-critical:    2000001000   (kubelet, kube-proxy)

Typical custom hierarchy:
  platform-critical:  1000000    (ingress controllers, cert-manager)
  application-high:    100000    (production workloads)
  application-low:      10000    (batch jobs, staging replicas)
  default (implicit):       0    (no PriorityClass set)
```

**The `globalDefault` field** is worth understanding carefully. At most one PriorityClass can have `globalDefault: true`. Any pod created without an explicit `priorityClassName` receives that PriorityClass's value automatically. If no PriorityClass has `globalDefault: true`, pods without an explicit class get priority `0`.

The practical consequence: in a cluster with no globalDefault, all workloads that forget to set a priority run at value 0 and are equally evictable. Setting a globalDefault of, say, 1000 for normal workloads means only pods explicitly set below 1000 (like batch jobs) will be preempted first.

**Preemption is not instantaneous.** The evicted pods must terminate gracefully. During this window, the high-priority pod stays `Pending` with a `NominatedNodeName` field set — this tells you which node it is waiting for.

### PodDisruptionBudget: Protecting Availability During Voluntary Disruptions

A `PodDisruptionBudget` (PDB) tells Kubernetes the minimum availability it must maintain during **voluntary disruptions** — drain operations, rolling updates, manual deletes. It does not protect against involuntary disruptions like node crashes.

There are two ways to express the budget:

```
minAvailable: the minimum number (or percentage) of pods
              that must be RUNNING at all times.

  Example: minAvailable: 2
  Interpretation: at least 2 pods must be up before
                  any disruption is allowed to proceed.
  Math: if replicas=3, you can voluntarily disrupt at most 1 pod
        if replicas=5, you can voluntarily disrupt at most 3 pods

maxUnavailable: the maximum number (or percentage) of pods
                that can be UNAVAILABLE at any given moment.

  Example: maxUnavailable: 1
  Interpretation: no more than 1 pod can be down at a time.
  Math: if replicas=3, at most 1 pod unavailable at any time
        if replicas=5, still at most 1 pod unavailable at any time
```

When is each more expressive?

**Use `minAvailable`** when you have an absolute quorum requirement regardless of scale. A three-node etcd cluster needs `minAvailable: 2` — if you have 5 nodes for some reason, you still need at least 2 up. The minimum is fixed.

**Use `maxUnavailable`** when you want to express a relative disruption rate. A web deployment of 10 pods might tolerate `maxUnavailable: 2` — take down 2 at a time for faster rolling updates while keeping 8 serving.

**Use percentages carefully.** `minAvailable: "50%"` on a 3-pod deployment means at least 1.5 pods → rounds up to 2 → you can disrupt 1 at a time. With 4 pods, 50% = exactly 2 → you can disrupt 2 at a time. Percentages give you scale-proportional budgets automatically.

The Kubernetes eviction API enforces PDBs. When `kubectl drain` tries to evict a pod, it calls the eviction API — not a direct delete. The API checks the PDB. If evicting this pod would violate the budget, the API returns `429 Too Many Requests` and the drain waits and retries.

> **Important distinction:** PDBs block `kubectl drain` and the eviction API. They do **not** block `kubectl delete pod` — a direct delete bypasses the eviction API entirely and ignores the PDB. This is a common source of accidental downtime: engineers who delete pods manually during incidents without realising a drain would have been safe but a delete is not.

### TopologySpreadConstraints: Flexible Pod Distribution

`TopologySpreadConstraints` (TSC) is the modern way to spread pods across topology boundaries — nodes, zones, racks, or any label you define.

The key concept is **skew**: the difference in pod count between the most-loaded and least-loaded topology domain.

```
3 nodes, 6 pods spread perfectly:
  node-a: 2 pods
  node-b: 2 pods
  node-c: 2 pods
  skew = max(2) - min(2) = 0

3 nodes, 4 pods with maxSkew: 1:
  node-a: 2 pods
  node-b: 1 pod
  node-c: 1 pod
  skew = max(2) - min(1) = 1 ✓ within maxSkew

3 nodes, 5 pods with maxSkew: 1 — where does the 5th pod go?
  Current: node-a:2, node-b:1, node-c:1
  Adding to node-a: skew = 3-1 = 2 ✗ violates maxSkew:1
  Adding to node-b: skew = 2-1 = 1 ✓ allowed
  Adding to node-c: skew = 2-1 = 1 ✓ allowed
  → pod 5 goes to node-b or node-c
```

The `whenUnsatisfiable` field controls what happens when no placement satisfies `maxSkew`:

- **`DoNotSchedule`** (hard): the pod stays `Pending` if it cannot be placed without violating maxSkew. Analogous to `requiredDuringScheduling` affinity.
- **`ScheduleAnyway`** (soft): the pod schedules on the best available node even if it violates maxSkew. The scheduler still tries to minimise skew, but does not block scheduling. Analogous to `preferredDuringScheduling` affinity.

### TopologySpreadConstraints vs Pod Anti-Affinity

These two mechanisms are often confused because both spread pods across nodes. The difference is fundamental:

```
Pod Anti-Affinity (required, topologyKey: hostname):
  "I refuse to schedule on a node that already has a matching pod."
  → Binary: either allowed or blocked
  → With 2 nodes and 3 replicas: third pod stays Pending forever
  → No concept of "mostly spread" — it's all or nothing

TopologySpreadConstraints (maxSkew: 1, DoNotSchedule):
  "Schedule me such that the spread imbalance stays within 1."
  → Gradual: allows imbalance up to maxSkew
  → With 2 nodes and 3 replicas: 2+1 is fine (skew=1), pod schedules
  → With 2 nodes and 4 replicas: 2+2 is perfect
  → With 2 nodes and 5 replicas: 3+2 is fine (skew=1), pod schedules
```

Anti-affinity gives you "at most one per node" semantics. TSC gives you "keep it as even as possible, within a tolerance." For most production deployments, TSC is the right tool — it spreads pods while remaining schedulable as you scale up. Anti-affinity is appropriate when you truly need the hard per-node guarantee regardless of scale implications.

You can combine both in the same pod spec. A common pattern: TSC for normal distribution + pod anti-affinity as a hard backstop to prevent co-location in single-replica degraded mode.

---

## Setup

```bash
# Create a 4-node kind cluster (1 control-plane, 3 workers)
# The extra worker nodes let us observe real spreading behaviour
cat <<EOF | kind create cluster --name lab08 --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
- role: worker
EOF

# Verify all nodes are Ready
kubectl get nodes
# NAME                   STATUS   ROLES           AGE   VERSION
# lab08-control-plane    Ready    control-plane   60s   v1.29.x
# lab08-worker           Ready    <none>          50s   v1.29.x
# lab08-worker2          Ready    <none>          50s   v1.29.x
# lab08-worker3          Ready    <none>          50s   v1.29.x

# Label workers with a simulated availability zone
# In a real cloud cluster these labels are set automatically by the cloud provider
kubectl label node lab08-worker  topology.kubernetes.io/zone=zone-a
kubectl label node lab08-worker2 topology.kubernetes.io/zone=zone-b
kubectl label node lab08-worker3 topology.kubernetes.io/zone=zone-b

# Verify zone labels
kubectl get nodes -L topology.kubernetes.io/zone
# NAME                   ROLES           ZONE
# lab08-control-plane    control-plane   <none>
# lab08-worker           <none>          zone-a
# lab08-worker2          <none>          zone-b
# lab08-worker3          <none>          zone-b
```

---

## Exercises

### Exercise 1: PriorityClass and Preemption

In this exercise you will fill up all worker nodes with low-priority pods, then create a high-priority pod and observe how the scheduler evicts low-priority pods to make room.

kind nodes are small — we will use resource requests to simulate a full cluster without actually exhausting real memory.

```bash
# Create two PriorityClasses: one high, one low
kubectl apply -f - <<EOF
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 100
preemptionPolicy: PreemptLowerPriority   # default — can preempt lower-priority pods
globalDefault: false
description: "Low-priority batch workloads"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
preemptionPolicy: PreemptLowerPriority
globalDefault: false
description: "Critical production services"
EOF

# Verify the PriorityClasses were created
kubectl get priorityclass
# NAME                      VALUE        GLOBAL-DEFAULT
# high-priority             1000000      false
# low-priority              100          false
# system-cluster-critical   2000000000   false
# system-node-critical      2000001000   false

# Deploy a low-priority Deployment that requests enough CPU to fill the workers
# kind worker nodes typically have ~4 CPU allocatable — we request 800m per pod
# With 3 workers that is ~15 pods to fill them up; we use 12 to leave the
# control-plane untouched (it has a NoSchedule taint by default in kind)
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-filler
spec:
  replicas: 12
  selector:
    matchLabels:
      app: batch-filler
  template:
    metadata:
      labels:
        app: batch-filler
    spec:
      priorityClassName: low-priority
      containers:
      - name: app
        image: nginx:alpine
        resources:
          requests:
            cpu: 700m        # Large enough request to fill nodes with ~12 pods
            memory: 128Mi
          limits:
            cpu: 700m
            memory: 128Mi
EOF

kubectl rollout status deployment/batch-filler --timeout=120s

# Confirm pods are distributed across the three workers
kubectl get pods -l app=batch-filler -o wide
# NAME                            READY   STATUS    NODE
# batch-filler-xxx-aaa            1/1     Running   lab08-worker
# batch-filler-xxx-bbb            1/1     Running   lab08-worker
# batch-filler-xxx-ccc            1/1     Running   lab08-worker
# batch-filler-xxx-ddd            1/1     Running   lab08-worker2
# ...etc across all three workers

# Now check how much CPU is left on the nodes
kubectl describe nodes lab08-worker lab08-worker2 lab08-worker3 | grep -A4 "Allocated resources"
# The workers should show high CPU allocation (near capacity)

# Create a single high-priority pod that needs CPU — the nodes are now full
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: critical-service
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: nginx:alpine
    resources:
      requests:
        cpu: 700m
        memory: 128Mi
      limits:
        cpu: 700m
        memory: 128Mi
EOF

# Watch what happens — the high-priority pod will be Pending briefly,
# then the scheduler will preempt one or more low-priority pods
kubectl get pods -w &
WATCH_PID=$!

# After a few seconds you will see a batch-filler pod enter Terminating
# and the critical-service pod move from Pending to Running

sleep 30
kill $WATCH_PID 2>/dev/null

# Inspect the critical-service pod — look for NominatedNodeName
# This field is set while the pod is waiting for preemption to complete
kubectl describe pod critical-service | grep -E "NominatedNodeName|Priority:|Node:"
# Priority:             1000000
# Node:                 lab08-worker/...     ← scheduled after preemption
# NominatedNodeName:    lab08-worker         ← was set during the wait

# Look at events on the preempted pods
kubectl get events --sort-by='.lastTimestamp' | grep -i "preempt\|evict" | tail -5
# ... Preempting pod default/batch-filler-xxx on node lab08-worker ...

# Count the low-priority pods — one fewer than before
kubectl get pods -l app=batch-filler --no-headers | wc -l
# Should be 11 (one was preempted to make room for critical-service)

# Clean up
kubectl delete pod critical-service
kubectl delete deployment batch-filler
```

Notice that the batch-filler pod that was preempted did not restart immediately. The Deployment controller will eventually create a replacement, but it will stay Pending if the nodes are still full. This is the intended behaviour — high-priority workloads take precedence, and low-priority workloads wait.

### Exercise 2: PodDisruptionBudget — Protecting Availability During Drain

A PDB enforces a minimum availability guarantee through the eviction API. Here you will observe the difference between a safe drain that respects the PDB and a manual delete that bypasses it.

```bash
# Deploy a 3-replica application
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: protected-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: protected-app
  template:
    metadata:
      labels:
        app: protected-app
    spec:
      containers:
      - name: app
        image: hashicorp/http-echo:latest
        args: ["-text=hello"]
        ports:
        - containerPort: 5678
EOF

kubectl rollout status deployment/protected-app

# Spread the pods so at least 2 different nodes have pods
kubectl get pods -l app=protected-app -o wide
# Confirm pods are on multiple nodes

# Create a PDB that requires at least 2 pods to be available at all times
kubectl apply -f - <<EOF
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: protected-app-pdb
spec:
  minAvailable: 2          # at least 2 pods must be Running at all times
  selector:
    matchLabels:
      app: protected-app   # applies to pods with this label
EOF

# Inspect the PDB — note the ALLOWED DISRUPTIONS field
kubectl get pdb protected-app-pdb
# NAME                 MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# protected-app-pdb   2               N/A               1                     5s

# ALLOWED DISRUPTIONS = current replicas - minAvailable = 3 - 2 = 1
# The reason this matters: you can safely drain one node right now

# Attempt to drain a node that has pods — this goes through the eviction API
# Find a node that has at least one protected-app pod
NODE=$(kubectl get pods -l app=protected-app -o jsonpath='{.items[0].spec.nodeName}')
echo "Draining node: $NODE"

# Start the drain — it will evict pods one at a time, respecting the PDB
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data --timeout=60s
# evicting pod default/protected-app-xxx
# pod/protected-app-xxx evicted
# node/lab08-workerN drained

# After draining, check that pods redistributed to other nodes
kubectl get pods -l app=protected-app -o wide

# Uncordon the node so it accepts pods again
kubectl uncordon $NODE

# Wait for the deployment to rebalance
kubectl rollout status deployment/protected-app

# Now demonstrate that PDBs DO NOT block kubectl delete pod
# First confirm the PDB is active with 1 allowed disruption
kubectl get pdb protected-app-pdb

# Simultaneously delete TWO pods — this bypasses the eviction API
POD1=$(kubectl get pods -l app=protected-app -o jsonpath='{.items[0].metadata.name}')
POD2=$(kubectl get pods -l app=protected-app -o jsonpath='{.items[1].metadata.name}')

echo "Deleting $POD1 and $POD2 simultaneously..."
kubectl delete pod $POD1 $POD2

# Both are deleted immediately — the PDB had no effect
kubectl get pods -l app=protected-app
# NAME                          READY   STATUS              RESTARTS
# protected-app-xxx-new1        0/1     ContainerCreating   0        ← replacement
# protected-app-xxx-new2        0/1     ContainerCreating   0        ← replacement
# protected-app-xxx-ccc         1/1     Running             0        ← survivor

# The reason: kubectl delete pod talks directly to the API server's resource
# endpoint — it issues a DELETE on the Pod object. kubectl drain uses the
# eviction subresource (/eviction), which triggers PDB checks.
# The eviction API is what respects PDBs; direct deletes do not.

# Demonstrate the PDB blocking a drain when minAvailable cannot be satisfied
# Scale down to 2 replicas so we have exactly minAvailable pods
kubectl scale deployment protected-app --replicas=2
kubectl rollout status deployment/protected-app

kubectl get pdb protected-app-pdb
# NAME                 MIN AVAILABLE   ALLOWED DISRUPTIONS
# protected-app-pdb   2               0                    ← 0 disruptions allowed now!

# Try to drain a node with a pod on it — it will block
NODE=$(kubectl get pods -l app=protected-app -o jsonpath='{.items[0].spec.nodeName}')
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data --timeout=20s
# error: unable to drain node "lab08-workerN" due to error:
# cannot evict pod as it would violate the pod's disruption budget.
# The command will retry and eventually timeout.

# The reason: draining would take the pod count below minAvailable (2 → 1)
# The eviction API returns 429 Too Many Requests and drain retries indefinitely

# Scale back up before continuing
kubectl scale deployment protected-app --replicas=3
kubectl uncordon $NODE 2>/dev/null || true
kubectl rollout status deployment/protected-app

# Now try the maxUnavailable approach — often more useful for rolling updates
kubectl apply -f - <<EOF
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: protected-app-pdb
spec:
  maxUnavailable: 1        # replaces minAvailable — at most 1 pod down at a time
  selector:
    matchLabels:
      app: protected-app
EOF

kubectl get pdb protected-app-pdb
# NAME                 MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS
# protected-app-pdb   N/A             1                 1

# With 3 replicas and maxUnavailable:1 → 1 disruption allowed (same as before)
# Scale to 6 replicas — now 1 disruption allowed (maxUnavailable is absolute, not relative)
kubectl scale deployment protected-app --replicas=6
kubectl rollout status deployment/protected-app
kubectl get pdb protected-app-pdb
# ALLOWED DISRUPTIONS: 1  ← still 1, even with 6 replicas

# Compare: minAvailable:2 with 6 replicas → 4 disruptions allowed
# maxUnavailable:1 with 6 replicas → always only 1 disruption allowed
# This is the key expressive difference between the two fields.

kubectl scale deployment protected-app --replicas=3
kubectl delete deployment protected-app
kubectl delete pdb protected-app-pdb
```

### Exercise 3: TopologySpreadConstraints — Spreading Pods Across Nodes

`TopologySpreadConstraints` lets you define how evenly pods must be distributed. This exercise shows how `maxSkew` controls the acceptable imbalance.

```bash
# Deploy with TopologySpreadConstraints across hostnames (nodes)
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: spread-app
  template:
    metadata:
      labels:
        app: spread-app
    spec:
      topologySpreadConstraints:
      - maxSkew: 1                          # max difference in pod count between any two nodes
        topologyKey: kubernetes.io/hostname # the label that defines "topology domain"
        whenUnsatisfiable: DoNotSchedule   # hard: refuse to schedule if maxSkew would be violated
        labelSelector:
          matchLabels:
            app: spread-app               # count pods with this label when calculating skew
      containers:
      - name: app
        image: nginx:alpine
EOF

kubectl rollout status deployment/spread-app

# Check the distribution — 3 pods across 3 workers = 1 per node (skew=0)
kubectl get pods -l app=spread-app -o wide
# NAME                    READY   STATUS    NODE
# spread-app-xxx-aaa      1/1     Running   lab08-worker
# spread-app-xxx-bbb      1/1     Running   lab08-worker2
# spread-app-xxx-ccc      1/1     Running   lab08-worker3

# Scale to 6 — should be 2 per node (skew=0 again)
kubectl scale deployment spread-app --replicas=6
kubectl rollout status deployment/spread-app
kubectl get pods -l app=spread-app -o wide
# 2 pods on each worker node — perfectly even

# Scale to 7 — one node will have an extra pod (skew=1, within maxSkew:1)
kubectl scale deployment spread-app --replicas=7
kubectl rollout status deployment/spread-app
kubectl get pods -l app=spread-app -o wide
# NAME                    NODE
# spread-app-xxx-aaa      lab08-worker   ─┐
# spread-app-xxx-bbb      lab08-worker   ─┘  2 pods
# spread-app-xxx-ccc      lab08-worker2  ─┐
# spread-app-xxx-ddd      lab08-worker2  ─┘  2 pods
# spread-app-xxx-eee      lab08-worker3  ─┐
# spread-app-xxx-fff      lab08-worker3  ─┘  2 pods
# spread-app-xxx-ggg      lab08-worker   ←   3rd pod on worker → skew=1 ✓

# Now try to scale beyond what maxSkew:1 allows given the node count
# With 3 nodes, the most imbalanced allowed state is [n, n-1, n-1]
# Scale to 10: perfect = [4, 3, 3], skew=1 — allowed
kubectl scale deployment spread-app --replicas=10
kubectl rollout status deployment/spread-app
kubectl get pods -l app=spread-app -o wide | sort -k7

# Try spreading across zones instead of nodes
# This ensures geographic redundancy — pods spread across zone-a and zone-b
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zone-spread-app
spec:
  replicas: 4
  selector:
    matchLabels:
      app: zone-spread-app
  template:
    metadata:
      labels:
        app: zone-spread-app
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone   # spread by zone, not by node
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: zone-spread-app
      containers:
      - name: app
        image: nginx:alpine
EOF

kubectl rollout status deployment/zone-spread-app
kubectl get pods -l app=zone-spread-app -o wide

# We have zone-a (1 node) and zone-b (2 nodes)
# 4 pods with maxSkew:1 across zones: 2 in zone-a, 2 in zone-b (skew=0)
kubectl get pods -l app=zone-spread-app -o custom-columns='NAME:.metadata.name,NODE:.spec.nodeName' | \
  while read name node; do
    zone=$(kubectl get node $node -o jsonpath='{.metadata.labels.topology\.kubernetes\.io/zone}' 2>/dev/null)
    echo "$name  $node  zone=$zone"
  done
# Notice: 2 pods land in zone-a (one node) and 2 in zone-b (two nodes)
# Within zone-b the pods may share a node — zone-level spread only guarantees zone balance

kubectl delete deployment spread-app zone-spread-app
```

Notice that zone-level topology spread does not guarantee node-level balance within a zone. You can stack multiple `topologySpreadConstraints` entries in a single pod spec — the scheduler satisfies all of them simultaneously. A common production pattern is to add both a zone-level and a node-level constraint.

### Exercise 4: TSC (Soft) vs Pod Anti-Affinity — Scheduling Under Node Constraints

This exercise directly compares how TopologySpreadConstraints with `ScheduleAnyway` and pod anti-affinity with `required` behave differently when you try to scale beyond available nodes.

```bash
# Part A: Pod anti-affinity with required — hard cap at one pod per node
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: anti-affinity-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: anti-affinity-app
  template:
    metadata:
      labels:
        app: anti-affinity-app
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: anti-affinity-app
            topologyKey: kubernetes.io/hostname
      containers:
      - name: app
        image: nginx:alpine
EOF

kubectl rollout status deployment/anti-affinity-app

# 3 replicas, 3 workers → 1 per node, all Running
kubectl get pods -l app=anti-affinity-app -o wide

# Now try to scale to 5 — we only have 3 workers (plus the tainted control-plane)
kubectl scale deployment anti-affinity-app --replicas=5

# Wait a moment
kubectl get pods -l app=anti-affinity-app
# NAME                               READY   STATUS    RESTARTS
# anti-affinity-app-xxx-aaa          1/1     Running   0
# anti-affinity-app-xxx-bbb          1/1     Running   0
# anti-affinity-app-xxx-ccc          1/1     Running   0
# anti-affinity-app-xxx-ddd          0/1     Pending   0   ← no node left
# anti-affinity-app-xxx-eee          0/1     Pending   0   ← no node left

kubectl describe pod -l app=anti-affinity-app | grep -A3 "Warning" | head -6
# Warning  FailedScheduling  0/4 nodes are available:
#   1 node(s) had untolerated taint (control-plane),
#   3 node(s) didn't match pod anti-affinity rules.

# The binary gate: required anti-affinity cannot place a 4th pod
# because every worker already has one. Pods stay Pending indefinitely.

# Scale back down
kubectl scale deployment anti-affinity-app --replicas=3

# Part B: TopologySpreadConstraints with ScheduleAnyway — soft spread, no blocking
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tsc-soft-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tsc-soft-app
  template:
    metadata:
      labels:
        app: tsc-soft-app
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway   # soft: schedule even if maxSkew is violated
        labelSelector:
          matchLabels:
            app: tsc-soft-app
      containers:
      - name: app
        image: nginx:alpine
EOF

kubectl rollout status deployment/tsc-soft-app
kubectl get pods -l app=tsc-soft-app -o wide
# 1 pod per node initially

# Scale to 5 — unlike anti-affinity, this will schedule all pods
kubectl scale deployment tsc-soft-app --replicas=5
kubectl rollout status deployment/tsc-soft-app

kubectl get pods -l app=tsc-soft-app -o wide
# NAME                          READY   STATUS    NODE
# tsc-soft-app-xxx-aaa          1/1     Running   lab08-worker
# tsc-soft-app-xxx-bbb          1/1     Running   lab08-worker
# tsc-soft-app-xxx-ccc          1/1     Running   lab08-worker2
# tsc-soft-app-xxx-ddd          1/1     Running   lab08-worker2
# tsc-soft-app-xxx-eee          1/1     Running   lab08-worker3
# All 5 pods are Running — the scheduler spread them as evenly as possible
# worker: 2, worker2: 2, worker3: 1 → skew=1, which violates maxSkew but
# ScheduleAnyway means it schedules anyway, prioritising minimal skew

# Part C: TSC with DoNotSchedule — hard spread with a higher maxSkew tolerance
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tsc-hard-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: tsc-hard-app
  template:
    metadata:
      labels:
        app: tsc-hard-app
    spec:
      topologySpreadConstraints:
      - maxSkew: 2                          # tolerate up to 2 difference
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule   # hard, but more tolerant than maxSkew:1
        labelSelector:
          matchLabels:
            app: tsc-hard-app
      containers:
      - name: app
        image: nginx:alpine
EOF

kubectl rollout status deployment/tsc-hard-app
kubectl get pods -l app=tsc-hard-app -o wide
# 5 pods across 3 nodes: [2, 2, 1] or [2, 1, 2] — all schedule successfully
# Max difference between any two nodes ≤ 2

# Summary comparison
echo "=== Anti-affinity (required) ==="
kubectl get pods -l app=anti-affinity-app -o wide --no-headers | awk '{print $7}' | sort | uniq -c
echo "=== TSC soft (ScheduleAnyway) ==="
kubectl get pods -l app=tsc-soft-app -o wide --no-headers | awk '{print $7}' | sort | uniq -c
echo "=== TSC hard (DoNotSchedule, maxSkew:2) ==="
kubectl get pods -l app=tsc-hard-app -o wide --no-headers | awk '{print $7}' | sort | uniq -c

kubectl delete deployment anti-affinity-app tsc-soft-app tsc-hard-app
```

The reason this distinction matters in production: during a node failure, pod anti-affinity with `required` means replacement pods for the failed node will stay `Pending` until a new node joins the cluster. TSC with `ScheduleAnyway` means replacements immediately schedule on surviving nodes (at the cost of temporarily uneven distribution), restoring your capacity faster.

### Exercise 5: globalDefault PriorityClass — What Happens Without Explicit Priority

Every pod has a `.spec.priority` integer. If you do not set `priorityClassName`, that integer comes from the `globalDefault` PriorityClass, or defaults to 0 if no globalDefault exists.

```bash
# Confirm no globalDefault exists currently
kubectl get priorityclass -o custom-columns='NAME:.metadata.name,VALUE:.value,GLOBAL:.globalDefault'
# NAME                      VALUE        GLOBAL
# high-priority             1000000      false     (created in exercise 1, if present)
# low-priority              100          false
# system-cluster-critical   2000000000   false
# system-node-critical      2000001000   false

# Create a pod with no priorityClassName
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: no-priority-pod
spec:
  containers:
  - name: app
    image: busybox:latest
    command: ["sleep", "3600"]
EOF

kubectl wait --for=condition=Ready pod/no-priority-pod --timeout=60s

# Check its assigned priority — should be 0
kubectl get pod no-priority-pod -o jsonpath='{.spec.priority}'
# 0

kubectl get pod no-priority-pod -o jsonpath='{.spec.priorityClassName}'
# (empty — no priorityClassName set)

# Now set a globalDefault PriorityClass
kubectl apply -f - <<EOF
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: default-priority
value: 1000
preemptionPolicy: PreemptLowerPriority
globalDefault: true       # only one PriorityClass can have this set to true
description: "Default priority for all workloads without an explicit class"
EOF

# The no-priority-pod already running keeps priority 0 — globalDefault only
# applies at pod CREATION time, not retroactively
kubectl get pod no-priority-pod -o jsonpath='{.spec.priority}'
# Still 0

# Create a NEW pod without priorityClassName — it will pick up globalDefault
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: inherits-default-pod
spec:
  containers:
  - name: app
    image: busybox:latest
    command: ["sleep", "3600"]
EOF

kubectl wait --for=condition=Ready pod/inherits-default-pod --timeout=60s

# This pod gets priority 1000 from the globalDefault
kubectl get pod inherits-default-pod -o jsonpath='{.spec.priority}'
# 1000

kubectl get pod inherits-default-pod -o jsonpath='{.spec.priorityClassName}'
# default-priority   ← automatically set to the globalDefault class

# Create a pod with an EXPLICIT low priorityClassName — should stay at 100
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: explicit-low-pod
spec:
  priorityClassName: low-priority   # explicitly set — overrides globalDefault
  containers:
  - name: app
    image: busybox:latest
    command: ["sleep", "3600"]
EOF

kubectl wait --for=condition=Ready pod/explicit-low-pod --timeout=60s

kubectl get pod explicit-low-pod -o jsonpath='{.spec.priority}'
# 100   ← from the low-priority PriorityClass, not globalDefault

# Compare all three pods in one view
kubectl get pods no-priority-pod inherits-default-pod explicit-low-pod \
  -o custom-columns='NAME:.metadata.name,PRIORITY:.spec.priority,CLASS:.spec.priorityClassName'
# NAME                    PRIORITY   CLASS
# no-priority-pod         0          (empty)          ← predates globalDefault
# inherits-default-pod    1000       default-priority ← got globalDefault
# explicit-low-pod        100        low-priority     ← explicit override wins

# CKA Exam Tip: setting globalDefault on a second PriorityClass will fail
kubectl apply -f - <<EOF
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: another-default
value: 500
globalDefault: true
EOF
# Error from server: only one globalDefault PriorityClass can exist

# Clean up
kubectl delete pod no-priority-pod inherits-default-pod explicit-low-pod
kubectl delete priorityclass default-priority low-priority high-priority 2>/dev/null || true
```

The reason globalDefault matters operationally: in a cluster where teams deploy without thinking about priority, having a sensible globalDefault (say 1000) ensures all normal workloads are equal. You then create specific PriorityClasses below 1000 for batch jobs and above 1000 for critical infrastructure. This creates a priority hierarchy without requiring every team to set explicit `priorityClassName` fields.

---

## Key Takeaways

- **Preemption is the scheduler's triage mechanism, not a runtime eviction tool.** A high-priority pod that cannot schedule causes the scheduler to evict lower-priority pods to make room. This happens before the pod runs, not after. Resource limits enforce what a running pod can consume — priorities determine who gets to run at all when capacity is scarce.

- **The `NominatedNodeName` field tells you where preemption is in progress.** If a high-priority pod is `Pending` with `NominatedNodeName` set, the scheduler has already decided which node to free — it is waiting for lower-priority pods to terminate gracefully. This is a normal state, not an error.

- **PDBs block eviction, not deletion.** `kubectl drain` uses the eviction API and respects PDBs. `kubectl delete pod` bypasses the eviction API entirely. This is one of the most common sources of accidental downtime during manual incident response — always drain, never delete in bulk.

- **`minAvailable` sets an absolute floor; `maxUnavailable` sets a relative ceiling.** Use `minAvailable` when you have a quorum requirement that does not scale with replicas (etcd, ZooKeeper). Use `maxUnavailable` when you want proportional disruption tolerance (web servers, stateless APIs).

- **TopologySpreadConstraints with `ScheduleAnyway` is a scored preference, not a blocking rule.** The scheduler still minimises skew — it just will not leave a pod `Pending` to achieve perfect spread. Use this when availability matters more than perfect distribution. Use `DoNotSchedule` when imbalanced distribution is worse than a pending pod.

- **Pod anti-affinity with `required` is a binary gate; TSC is a continuous knob.** Anti-affinity says "never co-locate." TSC says "stay within this imbalance." For most production use cases, TSC is strictly more flexible — it handles scaling beyond node count gracefully while still preferring even distribution.

- **Multiple `topologySpreadConstraints` entries are AND-ed together.** You can require both zone-level and node-level spread simultaneously. The scheduler finds placements satisfying all constraints at once. A common production pattern: zone spread with `DoNotSchedule` (hard geographic redundancy) plus node spread with `ScheduleAnyway` (soft per-node balance).

- **`globalDefault: true` applies only at pod creation time.** Existing pods keep their current priority forever. When migrating to a priority hierarchy on a running cluster, existing pods are unaffected until they are recreated. Set a sensible globalDefault before deploying new workloads, not after.

- **The scoring phase matters as much as filtering for placement quality.** Even if your pod has no affinity rules, the scheduler is running `LeastAllocated`, `ImageLocality`, and other scoring plugins that spread load and prefer warm image caches. Understanding this explains why pods in a fresh deployment tend to spread across nodes even without explicit spread constraints.

---

## Cleanup

```bash
kind delete cluster --name lab08
```
