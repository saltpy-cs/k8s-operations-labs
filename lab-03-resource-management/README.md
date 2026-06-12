# Lab 03 — Resource Management

## Objectives

- Understand the difference between resource **requests** (scheduling) and **limits** (runtime enforcement)
- Observe how CPU throttling and memory OOM kills behave differently under pressure
- Learn how Kubernetes assigns **QoS classes** and why eviction order matters in production
- Practice configuring **LimitRange** to inject namespace-wide defaults
- Practice configuring **ResourceQuota** to cap namespace-wide consumption and object counts
- Use `kubectl top` to inspect live resource usage on nodes and pods

---

## Concepts

### Requests vs Limits: Two Different Jobs

Resource requests and limits are often treated as a pair you set together, but they serve completely different purposes at different points in a pod's lifecycle.

**Requests** are a scheduling promise. When the scheduler places a pod onto a node, it looks at the sum of all pod requests on that node and compares it against the node's allocatable capacity. If a node has 2 CPU and pods already requesting 1.8 CPU, a new pod requesting 400m CPU will not be scheduled there — even if the node is sitting at 5% actual utilisation.

```
Node: 2 CPU allocatable

Pod A: requests 500m  ──┐
Pod B: requests 800m  ──┤── Scheduler sees: 1800m committed
Pod C: requests 500m  ──┘

New pod wants 400m → 1800 + 400 = 2200m > 2000m → Pending (Insufficient CPU)
```

**Limits** are a runtime cap. The container runtime (containerd/cri-o) enforces them after the pod is running. A container can use more than its request (up to its limit) if the node has spare capacity.

This means a pod can be **scheduled** based on requests, but **throttled or killed** based on limits. These are independent events at independent times.

> **CKA Exam Tip:** The scheduler only considers requests, not limits. If a pod is stuck in Pending with an "Insufficient CPU" event, check whether the requests are too high — not the limits.

### CPU is Compressible, Memory is Not

This asymmetry is the single most important thing to understand about Kubernetes resource management.

**CPU** is a compressible resource. If a container tries to use more CPU than its limit allows, the Linux kernel's CFS (Completely Fair Scheduler) will throttle it — it simply gets fewer CPU cycles. The container keeps running. It slows down, but it does not die.

```
Container limit: 100m CPU
Container wants: 300m CPU

Result: container runs at 1/3 speed, but stays alive
        kubectl describe pod → no error
        application: slower responses, higher latency
```

**Memory** is not compressible. There is no "slow down" — memory is either allocated or it is not. If a container tries to allocate beyond its memory limit, the kernel's OOM (Out of Memory) killer terminates the process. Kubernetes then marks the container as `OOMKilled` and restarts it according to the pod's restart policy.

```
Container limit: 64Mi memory
Container wants: 128Mi memory

Result: process killed by kernel OOM killer
        kubectl describe pod → Last State: OOMKilled
        kubectl get pod → RESTARTS count increments
```

The reason this asymmetry matters: a CPU-constrained application looks slow and healthy. A memory-constrained application crashes and restarts. CPU problems hide, memory problems are visible — but both degrade service reliability if left unaddressed.

### QoS Classes and Eviction Order

Every pod in Kubernetes is automatically assigned one of three Quality of Service classes. You do not set the QoS class directly — it is derived from the requests and limits you configure.

| QoS Class    | Condition                                                        | Eviction priority |
|--------------|------------------------------------------------------------------|-------------------|
| Guaranteed   | Every container has requests == limits, both CPU and memory      | Last evicted      |
| Burstable    | At least one container has a request or limit, but not Guaranteed| Middle            |
| BestEffort   | No container has any requests or limits set                      | First evicted     |

The eviction order matters when a node is under **memory pressure**. When the kubelet detects that available memory is running low, it starts evicting pods to free memory. It evicts BestEffort pods first (they made no promises), then Burstable pods (partial promises), and only evicts Guaranteed pods as a last resort.

```
Node memory pressure detected
                    ↓
Evict BestEffort pods  (no requests/limits — fair game)
                    ↓
Evict Burstable pods   (some guarantees, but not full)
                    ↓
Evict Guaranteed pods  (only if nothing else freed enough memory)
```

The practical consequence: if you want a pod to survive a noisy-neighbour situation on a node, give it equal requests and limits. The cost is that you pay the full reserved capacity whether the pod uses it or not.

> **CKA Exam Tip:** QoS class is shown in `kubectl describe pod` under the QoS Class field, and in the pod's status. Know the three class names and the exact conditions for each — this appears as both multiple choice and hands-on tasks in the exam.

### LimitRange: Namespace-Level Defaults and Enforcement

A `LimitRange` object applies to a single namespace and does two things:

1. **Injects defaults** into pods that do not specify requests or limits
2. **Enforces min/max bounds** — rejects pods whose values fall outside the range

The injection behaviour is subtle and important. When admission control processes a new pod, if the pod has no resource spec and the namespace has a LimitRange with defaults, those defaults are silently written into the pod spec. The pod that lands on the node has requests and limits even though you never wrote them.

```
LimitRange defines:
  defaultRequest: cpu: 100m, memory: 128Mi
  default:        cpu: 200m, memory: 256Mi   (this is the limit)

Pod submitted with no resources:
  → admission webhook injects:
      requests: cpu: 100m, memory: 128Mi
      limits:   cpu: 200m, memory: 256Mi

kubectl describe pod → shows injected values
```

This means LimitRange protects a namespace from BestEffort pods consuming unlimited resources, even when developers forget to set them.

### ResourceQuota: Namespace-Wide Caps

A `ResourceQuota` places a hard ceiling on the total resources consumed within a namespace. Unlike LimitRange (which acts per-object), ResourceQuota tracks the running total across all objects in the namespace.

ResourceQuota can cap two categories:

**Compute resources:**
```yaml
requests.cpu: "4"       # total CPU requests across all pods
requests.memory: 4Gi    # total memory requests across all pods
limits.cpu: "8"
limits.memory: 8Gi
```

**Object counts:**
```yaml
count/pods: "10"
count/services: "5"
count/persistentvolumeclaims: "4"
```

When a ResourceQuota exists in a namespace, Kubernetes requires that every pod in that namespace specifies requests and limits — because without them, quota accounting is impossible. This is where LimitRange and ResourceQuota work together: LimitRange provides the defaults, ResourceQuota enforces the ceiling.

> **CKA Exam Tip:** If you create a ResourceQuota in a namespace and then try to create a pod without resources, the pod will be rejected with "must specify limits/requests". The fix is to either set them explicitly or add a LimitRange with defaults first.

---

## Setup

```bash
kind create cluster --name lab03

# Verify cluster is up
kubectl cluster-info --context kind-lab03

# Install metrics-server (required for kubectl top)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Patch metrics-server to disable TLS verification (required in kind)
kubectl patch deployment metrics-server \
  -n kube-system \
  --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Wait for metrics-server to be ready (this takes ~60 seconds)
kubectl rollout status deployment/metrics-server -n kube-system

# Create a dedicated namespace for this lab
kubectl create namespace lab03
```

---

## Exercises

### Exercise 1 — Observe QoS Classes in Practice

Create three pods with different resource configurations and observe the QoS class Kubernetes assigns to each.

```bash
# Pod 1: no resources set → BestEffort
kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: qos-besteffort
spec:
  containers:
  - name: app
    image: nginx:alpine
    # No resources block at all
EOF

# Pod 2: only requests set → Burstable
kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: qos-burstable
spec:
  containers:
  - name: app
    image: nginx:alpine
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
      # No limits — can burst above requests if node has capacity
EOF

# Pod 3: requests equal to limits → Guaranteed
kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: qos-guaranteed
spec:
  containers:
  - name: app
    image: nginx:alpine
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
      limits:
        cpu: 100m    # Must match requests exactly
        memory: 64Mi # Must match requests exactly
EOF

# Wait for pods to be running
kubectl wait -n lab03 --for=condition=Ready pod/qos-besteffort pod/qos-burstable pod/qos-guaranteed --timeout=60s

# Inspect QoS class on each pod
kubectl get pod -n lab03 qos-besteffort -o jsonpath='{.status.qosClass}'
# Output: BestEffort

kubectl get pod -n lab03 qos-burstable -o jsonpath='{.status.qosClass}'
# Output: Burstable

kubectl get pod -n lab03 qos-guaranteed -o jsonpath='{.status.qosClass}'
# Output: Guaranteed

# See all three at once with a custom column
kubectl get pods -n lab03 \
  -o custom-columns='NAME:.metadata.name,QOS:.status.qosClass,STATUS:.status.phase'
# NAME              QOS           STATUS
# qos-besteffort    BestEffort    Running
# qos-burstable     Burstable     Running
# qos-guaranteed    Guaranteed    Running

# Notice that kubectl describe shows the QoS class and the full resource spec
kubectl describe pod -n lab03 qos-guaranteed | grep -A 10 "QoS\|Limits\|Requests"
```

### Exercise 2 — LimitRange Default Injection

Create a LimitRange with defaults, then create a pod with no resource spec and observe the injected values.

```bash
# Create a LimitRange with default requests and limits
kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
spec:
  limits:
  - type: Container
    default:           # These become limits if none specified
      cpu: 200m
      memory: 256Mi
    defaultRequest:    # These become requests if none specified
      cpu: 100m
      memory: 128Mi
    max:               # Pods cannot exceed these values
      cpu: "1"
      memory: 1Gi
    min:               # Pods cannot go below these values
      cpu: 50m
      memory: 64Mi
EOF

# Verify the LimitRange was created
kubectl describe limitrange -n lab03 default-limits

# Now create a pod with absolutely no resource spec
kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: no-resources
spec:
  containers:
  - name: app
    image: nginx:alpine
    # Deliberately omitting the resources block
EOF

kubectl wait -n lab03 --for=condition=Ready pod/no-resources --timeout=60s

# Inspect the actual pod spec — notice that resources were injected
kubectl get pod -n lab03 no-resources -o jsonpath='{.spec.containers[0].resources}' | python3 -m json.tool
# {
#     "limits": {
#         "cpu": "200m",
#         "memory": "256Mi"
#     },
#     "requests": {
#         "cpu": "100m",
#         "memory": "128Mi"
#     }
# }

# This means the pod has QoS class Burstable (requests != limits)
kubectl get pod -n lab03 no-resources -o jsonpath='{.status.qosClass}'
# Output: Burstable

# Try to create a pod that exceeds the LimitRange max
kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: exceeds-limit
spec:
  containers:
  - name: app
    image: nginx:alpine
    resources:
      limits:
        cpu: "4"       # Exceeds LimitRange max of 1 CPU
        memory: 512Mi
EOF
# Error from server (Forbidden): pods "exceeds-limit" is forbidden:
# maximum cpu usage per Container is 1, but limit is 4.
```

### Exercise 3 — ResourceQuota Enforcement

Create a ResourceQuota, exhaust it, and observe the rejection.

```bash
# Create a separate namespace for quota testing
kubectl create namespace lab03-quota

# Create a LimitRange first (required so pods without resources can be tracked)
kubectl apply -n lab03-quota -f - <<EOF
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
spec:
  limits:
  - type: Container
    default:
      cpu: 200m
      memory: 256Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
EOF

# Create a ResourceQuota that caps compute and object counts
kubectl apply -n lab03-quota -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: namespace-quota
spec:
  hard:
    requests.cpu: "400m"    # Total CPU requests across all pods
    requests.memory: 512Mi  # Total memory requests across all pods
    limits.cpu: "800m"
    limits.memory: 1Gi
    count/pods: "3"         # Maximum 3 pods in this namespace
EOF

# Inspect quota status (shows used vs hard limits)
kubectl describe resourcequota -n lab03-quota namespace-quota
# Name:            namespace-quota
# Namespace:       lab03-quota
# Resource         Used  Hard
# --------         ----  ----
# count/pods       0     3
# limits.cpu       0     800m
# limits.memory    0     1Gi
# requests.cpu     0     400m
# requests.memory  0     512Mi

# Create pods until we hit the quota
kubectl run pod1 -n lab03-quota --image=nginx:alpine
kubectl run pod2 -n lab03-quota --image=nginx:alpine
kubectl run pod3 -n lab03-quota --image=nginx:alpine

# Wait a moment, then check quota usage
kubectl describe resourcequota -n lab03-quota namespace-quota
# count/pods: 3/3 — we have used all 3 pod slots

# Try to create a 4th pod — this will be rejected
kubectl run pod4 -n lab03-quota --image=nginx:alpine
# Error from server (Forbidden): pods "pod4" is forbidden:
# exceeded quota: namespace-quota, requested: count/pods=1, used: count/pods=3, limited: count/pods=3

# The reason: ResourceQuota tracks running totals and rejects at admission time
# The pod never gets created — it fails before any scheduling attempt

# Check current quota usage in detail
kubectl get resourcequota -n lab03-quota namespace-quota -o yaml | grep -A 20 "status:"
```

### Exercise 4 — OOMKilled: Memory Limit Enforcement

Deploy a container that intentionally tries to allocate more memory than its limit allows.

```bash
# The hashicorp/http-echo image is too lightweight for this — we use a stress tool
# nicolaka/netshoot includes stress-ng which we can use to trigger OOM

kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: memory-hog
spec:
  containers:
  - name: hog
    image: nicolaka/netshoot:latest
    command: ["stress-ng"]
    args:
    - "--vm"          # Start memory stressor workers
    - "1"             # 1 worker
    - "--vm-bytes"    # Each worker allocates this much memory
    - "128M"
    - "--vm-keep"     # Keep memory allocated (don't free and reallocate)
    - "--timeout"     # Run for 60 seconds
    - "60s"
    resources:
      requests:
        memory: 32Mi
        cpu: 100m
      limits:
        memory: 64Mi  # Limit is 64Mi, but process wants 128Mi → OOMKill
        cpu: 200m
  restartPolicy: Never  # Do not restart so we can inspect the OOMKilled state
EOF

# Watch the pod status — it will start, run briefly, then be OOMKilled
kubectl get pod -n lab03 memory-hog -w
# NAME         READY   STATUS              RESTARTS   AGE
# memory-hog   0/1     ContainerCreating   0          2s
# memory-hog   1/1     Running             0          4s
# memory-hog   0/1     OOMKilled           0          6s

# Once terminated, describe the pod to see the OOM details
kubectl describe pod -n lab03 memory-hog
# Containers:
#   hog:
#     State:          Terminated
#       Reason:       OOMKilled
#       Exit Code:    137        ← 128 + 9 (SIGKILL)
#       Started:      ...
#       Finished:     ...
#     Last State:     ...
# ...
# OOMKilled — the kernel killed the process, not Kubernetes directly

# Notice: exit code 137 = 128 + signal 9 (SIGKILL)
# The kernel OOM killer sent SIGKILL to the process

# Compare with what a CPU-throttled container looks like — it stays Running
kubectl apply -n lab03 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: cpu-throttled
spec:
  containers:
  - name: hog
    image: nicolaka/netshoot:latest
    command: ["stress-ng"]
    args: ["--cpu", "2", "--timeout", "30s"]
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
      limits:
        cpu: 100m      # Very tight limit, will be heavily throttled
        memory: 128Mi
EOF

# Watch — notice it stays Running despite heavy throttling
kubectl get pod -n lab03 cpu-throttled -w
# NAME           READY   STATUS    RESTARTS   AGE
# cpu-throttled  1/1     Running   0          10s
# cpu-throttled  1/1     Running   0          20s
# cpu-throttled  0/1     Completed 0          35s
# It completes (not killed) — just ran slowly

# This is the CPU vs memory asymmetry in action:
# CPU throttled = alive but slow
# Memory over limit = killed immediately
```

### Exercise 5 — kubectl top: Live Resource Inspection

Use `kubectl top` to observe actual resource consumption on nodes and pods.

```bash
# Ensure metrics-server is ready (from Setup)
kubectl get deployment -n kube-system metrics-server
# NAME             READY   UP-TO-DATE   AVAILABLE
# metrics-server   1/1     1            1

# Check node resource usage
kubectl top nodes
# NAME                 CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# lab03-control-plane  180m         9%     512Mi           26%

# The reason CPU% and MEMORY% are meaningful: they compare against allocatable
# capacity, not the node's physical maximum

# Check pod resource usage in the lab03 namespace
kubectl top pods -n lab03
# NAME              CPU(cores)   MEMORY(bytes)
# no-resources      1m           3Mi
# qos-besteffort    1m           3Mi
# qos-burstable     1m           3Mi
# qos-guaranteed    1m           3Mi

# Notice: kubectl top shows ACTUAL usage, not requests or limits
# A pod with a 1 CPU limit that is actually using 5m shows 5m here

# Sort by memory to find the heaviest consumers
kubectl top pods -n lab03 --sort-by=memory
kubectl top pods -n lab03 --sort-by=cpu

# View all pods across all namespaces sorted by CPU
kubectl top pods -A --sort-by=cpu

# For a pod you want to inspect in detail, compare actual usage to limits
kubectl get pod -n lab03 qos-burstable -o jsonpath='{.spec.containers[0].resources}'
# {"requests":{"cpu":"100m","memory":"64Mi"}}
# Actual usage from kubectl top: 1m CPU, 3Mi memory
# This pod is using far less than its request — common in development

# Check a specific container within a pod that has multiple containers
# (single-container pods here, but the flag is useful to know for the exam)
kubectl top pod -n lab03 qos-guaranteed --containers
# POD              NAME   CPU(cores)   MEMORY(bytes)
# qos-guaranteed   app    1m           3Mi

# CKA Exam Tip: kubectl top requires metrics-server to be running.
# If the command returns "error: Metrics API not available", check:
kubectl get apiservice v1beta1.metrics.k8s.io
# The exam cluster will always have metrics-server pre-installed.
```

---

## Key Takeaways

- **Requests are for the scheduler, limits are for the runtime.** A pod is placed on a node based on requests alone. Once running, it is throttled or killed based on limits. These are two separate mechanisms at two separate points in time.

- **CPU throttling is invisible, OOMKill is not.** A container hitting its CPU limit keeps running but degrades silently. A container hitting its memory limit dies immediately with exit code 137 and `OOMKilled` in `kubectl describe`. Memory problems are more visible but more disruptive.

- **QoS class directly determines which pods are evicted first under node memory pressure.** BestEffort pods are evicted first, Guaranteed pods last. In production, stateless workloads that can restart quickly can tolerate BestEffort, but databases, caches, and anything with startup cost should be Guaranteed.

- **Setting `requests == limits` is not just about Guaranteed QoS — it also makes resource accounting predictable.** The tradeoff is reduced bin-packing efficiency. For CPU-intensive, latency-sensitive services the predictability is usually worth it.

- **LimitRange default injection happens at admission time.** The pod that gets written to etcd already has the injected values. Developers who check `kubectl describe pod` will see resources they never wrote. This is by design — it prevents BestEffort pods from silently consuming unlimited capacity.

- **ResourceQuota requires pods to declare resources.** If a namespace has a ResourceQuota, any pod without explicit requests and limits (and without a LimitRange providing defaults) will be rejected at creation time with a `Forbidden` error. LimitRange and ResourceQuota are designed to work together.

- **`kubectl top` shows actual usage, not requests or limits.** It is common to find pods requesting 500m CPU that are actually using 5m. This is useful for rightsizing — but remember that requests are also the unit of scheduling fairness, so setting them too low creates noisy-neighbour risk even if normal utilisation is low.

- **CKA exam tasks on this topic commonly ask you to:** identify QoS class of a pod, create a pod with a specific QoS class, set up a LimitRange or ResourceQuota, and explain why a pod is OOMKilled. The `kubectl describe pod` output for `Limits`, `Requests`, `QoS Class`, and `Last State` fields is worth memorising.

---

## Cleanup

```bash
kind delete cluster --name lab03
```