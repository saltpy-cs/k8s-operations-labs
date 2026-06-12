# Lab 07 — Troubleshooting

## Objectives

- Learn a systematic top-down debugging hierarchy: cluster → node → pod → container
- Understand when to use `kubectl describe`, `kubectl logs`, and `kubectl get events` — and why each tool answers a different question
- Diagnose and fix the most common pod failure states: Pending, CrashLoopBackOff, OOMKilled, and Init:Error
- Identify and correct Service selector mismatches that silently break traffic routing
- Understand that static pods (`/etc/kubernetes/manifests/`) are how the control plane runs — editing them restarts the component
- Practice the Node NotReady debugging path: kubelet logs are always your first stop

---

## Concepts

### The Debugging Hierarchy

Experienced operators do not start debugging by tailing logs. They start at the top of the stack and work down. The reason is that low-level symptoms often have high-level causes — a pod that is `CrashLoopBackOff` might be crashing because the node it landed on has no disk space, and looking at application logs will waste your time.

```
Level 1: Cluster
  Is the API server responding? Are nodes visible?
  kubectl get nodes
              │
              ▼
Level 2: Node
  Is the node Ready? Any pressure conditions?
  kubectl describe node <name>
              │
              ▼
Level 3: Pod
  What phase is the pod in? What do the Events say?
  kubectl describe pod <name>
              │
              ▼
Level 4: Container
  What did the container print before it died?
  kubectl logs <pod> --previous
```

Each level explains the level below it. If a node has `MemoryPressure=True`, every pod on that node is potentially affected — that is more informative than looking at one pod's logs. Always check the broader context before narrowing in.

> **CKA Exam Tip:** The exam is time-constrained. Starting at the right level of the hierarchy saves critical minutes. A pod stuck in `Pending` never ran — there are no logs to look at. `kubectl describe pod` Events is always your first move for a Pending pod.

### kubectl describe vs kubectl logs vs kubectl get events

These three commands answer different questions and are not interchangeable.

**`kubectl describe pod <name>`** shows the full pod spec as Kubernetes resolved it, plus a live `Events` section. Events are the most useful part for debugging failures. They record what the scheduler, kubelet, and container runtime tried to do and why it failed.

```
Events:
  Type     Reason            Age   From               Message
  ----     ------            ---   ----                -------
  Warning  FailedScheduling  30s   default-scheduler  0/2 nodes are available:
                                                       Insufficient memory
  Warning  BackOff           10s   kubelet            Back-off pulling image
                                                       "myrepo/app:latest"
  Warning  Failed            10s   kubelet            Error: ImagePullBackOff
```

The `Events` section answers: "what did the system try, and what went wrong?"

**`kubectl logs <name>`** reads stdout/stderr from the running container. It answers: "what did the application print?" For a pod that has already terminated, `kubectl logs --previous` reads the logs from the last container run, before the current (restarted) instance started.

```
# Logs from the current container instance
kubectl logs <pod>

# Logs from the previous (crashed) container instance
# This is the key command for CrashLoopBackOff — the current instance
# may not have started long enough to produce useful logs
kubectl logs <pod> --previous

# Follow logs in real time
kubectl logs <pod> -f

# Logs from a specific container in a multi-container pod
kubectl logs <pod> -c <container-name>
```

**`kubectl get events`** shows events across a namespace, sorted by time. It is useful when you want to see what happened across multiple pods, or when a pod has been deleted (its describe output is gone, but events may linger).

```bash
# All events in the default namespace, newest first
kubectl get events --sort-by='.lastTimestamp'

# Filter to only Warning events
kubectl get events --field-selector type=Warning

# Events in a specific namespace
kubectl get events -n production --sort-by='.lastTimestamp'
```

The reason events have a limited window: by default, events are retained for 1 hour (configurable). For pods that failed and were deleted, events may be your only trace of what happened.

### Pod Failure States and Their Meaning

Kubernetes pod phases and container states map to specific failure modes. Knowing the vocabulary lets you go directly to the right diagnosis.

```
Pod Phase / Container State    Meaning                            First step
─────────────────────────────  ─────────────────────────────────  ─────────────────────────
Pending                        Not scheduled yet                  kubectl describe pod → Events
ImagePullBackOff               Cannot pull the image              Check image name, tag, registry
                                                                   credentials (imagePullSecrets)
ErrImagePull                   First pull failure (before retry)  Same as above
CrashLoopBackOff               Container starts then crashes      kubectl logs --previous
OOMKilled                      Killed by kernel OOM killer        kubectl describe → exit code 137
                                                                   Increase memory limit
Init:Error                     An init container failed           kubectl logs <pod> -c <init-name>
Init:CrashLoopBackOff          Init container crash-looping       Same as above
Terminating (stuck)            Pod not responding to SIGTERM      kubectl delete --force --grace-period=0
                                                                   (last resort — check finalizers first)
```

### CrashLoopBackOff: The Backoff Is Not Your Problem

`CrashLoopBackOff` is one of the most misunderstood states. The "back-off" part refers to Kubernetes waiting progressively longer between restart attempts (10s, 20s, 40s... up to 5 minutes). The back-off is a symptom, not the cause.

The cause is always visible in the logs from the previous container run:

```bash
# Wrong: looking at the current container (may show nothing if it crashed instantly)
kubectl logs <pod>

# Right: look at what the PREVIOUS run printed before dying
kubectl logs <pod> --previous
```

Common root causes visible in `--previous` logs:
- Missing environment variable that the app requires
- Cannot connect to a database (wrong hostname or credentials)
- Application code exception at startup
- Missing config file that was expected to be mounted

The reason `kubectl logs` (without `--previous`) may be empty: the container crashed before it could print anything, and Kubernetes is currently waiting in the back-off period. The previous run produced the useful output.

### Exit Codes: Reading the Signal

When a container exits, the exit code tells you how it died. These codes follow Linux process exit code conventions.

| Exit Code | Meaning                                              | Common Cause                              |
|-----------|------------------------------------------------------|-------------------------------------------|
| 0         | Clean exit — process finished normally               | Job completed, or restartPolicy: Never    |
| 1         | Application error                                    | Unhandled exception, bad config           |
| 2         | Shell misuse / generic error                         | Bad shell script                          |
| 126       | Command found but not executable                     | Permission denied on the binary           |
| 127       | Command not found                                    | Wrong image, bad entrypoint path          |
| 137       | Killed by signal 9 (SIGKILL) — 128 + 9              | OOMKilled by kernel, or `kill -9`         |
| 143       | Killed by signal 15 (SIGTERM) — 128 + 15            | Graceful shutdown requested               |

Exit code 137 deserves special attention. It means the process received SIGKILL — the kernel's OOM killer sends SIGKILL when a container exceeds its memory limit. `kubectl describe pod` will show `Reason: OOMKilled` alongside exit code 137. The fix is always to increase the memory limit (or reduce the application's memory usage).

> **CKA Exam Tip:** When you see exit code 137 plus OOMKilled, do not look at application logs. Look at the memory limit in the pod spec and the actual memory usage. The application is correct — it just needs more memory than you allocated.

### Service Debugging: Endpoints Are the Key

A Service not routing traffic is one of the most common real-world and exam problems. The architecture is:

```
Client → Service (ClusterIP) → Endpoints object → Pod(s)
                  ↑                    ↑
            selector must         populated automatically
            match pod labels      by endpoints controller
```

The Endpoints controller watches Services and Pods. When a Pod's labels match a Service's `selector`, the Pod's IP is added to the Service's Endpoints object. When there is no match, the Endpoints object is empty — traffic goes nowhere.

```bash
# If a service has no endpoints, check this first:
kubectl get endpoints <service-name>
# NAME          ENDPOINTS   AGE
# my-service    <none>      5m    ← empty = no pods matched the selector

# Compare the Service selector with the Pod labels
kubectl get service my-service -o jsonpath='{.spec.selector}'
# {"app":"my-app"}

kubectl get pods -l app=my-app
# No resources found   ← the pod has a different label

# Or maybe:
kubectl get pods --show-labels
# my-pod   Running   app=myapp   ← typo: "myapp" not "my-app"
```

The fix is always to align either the Service selector or the Pod labels so they match exactly. This is the single most common mistake in the CKA exam's Service-related tasks.

### Static Pods and Control Plane Failures

In kubeadm-bootstrapped clusters (and kind), the four core control plane components run as **static pods**:

```
/etc/kubernetes/manifests/
├── etcd.yaml
├── kube-apiserver.yaml
├── kube-controller-manager.yaml
└── kube-scheduler.yaml
```

Static pods are special: the kubelet reads these files directly and creates/manages the pods without talking to the API server. This is how the control plane bootstraps — etcd and the API server start before the API server is available to schedule anything.

**What this means for troubleshooting:**
- If a control plane component is broken, its pod shows as `Error` or `CrashLoopBackOff` in `kubectl get pods -n kube-system`
- The fix is to edit the YAML file in `/etc/kubernetes/manifests/`
- The kubelet detects the file change and restarts the pod automatically — you do not need to delete the pod manually
- If you accidentally break the manifest syntax, the pod will fail to start and the component goes down

```bash
# Inspect control plane static pods
kubectl get pods -n kube-system
# NAME                                       READY   STATUS    RESTARTS
# etcd-lab07-control-plane                   1/1     Running   0
# kube-apiserver-lab07-control-plane         1/1     Running   0
# kube-controller-manager-lab07-control-plane 1/1   Running   0
# kube-scheduler-lab07-control-plane         0/1     Error     4   ← problem here

# On the control plane node, the manifest is the source of truth
docker exec -it lab07-control-plane cat /etc/kubernetes/manifests/kube-scheduler.yaml
```

> **CKA Exam Tip:** If a control plane component is broken and you are on the control plane node, look in `/etc/kubernetes/manifests/`. Edit the file to fix the problem — do NOT delete the pod. Deleting a static pod does nothing; the kubelet recreates it from the manifest immediately.

### Node NotReady: Start with Kubelet

When a node shows `NotReady`, the kubelet is almost always the root cause. The kubelet is the agent on each node that talks to the API server, runs containers, and reports node status. If the kubelet is not running, the node goes `NotReady` after ~40 seconds of silence.

```
Kubelet not running on node-A
            │
            ▼ (after ~40 seconds)
API server marks node-A as NotReady
            │
            ▼
kubectl get nodes shows NotReady
            │
            ▼
Your diagnostic path: ssh into node-A → check kubelet service
```

```bash
# On the affected node (SSH or docker exec for kind):
systemctl status kubelet
# or
journalctl -u kubelet -n 50 --no-pager
```

Common reasons the kubelet fails to start:
- kubelet binary missing or wrong permissions
- kubelet config file has a syntax error
- `/etc/kubernetes/manifests/` directory missing or inaccessible
- Container runtime (containerd) is not running — kubelet depends on it
- Node's certificate has expired (visible in journalctl as TLS errors)

---

## Setup

```bash
# Create a 2-node kind cluster (control-plane + 1 worker)
# We need multiple nodes for the Node NotReady exercise
cat <<EOF | kind create cluster --name lab07 --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
EOF

# Verify both nodes are Ready
kubectl get nodes
# NAME                   STATUS   ROLES           AGE   VERSION
# lab07-control-plane    Ready    control-plane   60s   v1.x.x
# lab07-worker           Ready    <none>          45s   v1.x.x

# Create a namespace for the broken workloads
kubectl create namespace lab07
```

---

## Exercises

### Exercise 1 — Pending Pod: Diagnose and Fix an Unsatisfiable Node Selector

A pod is stuck in `Pending`. The team swears the manifest is correct. Diagnose why it will not schedule and fix the problem.

```bash
# Seed the broken state: a pod with a nodeSelector that no node has
kubectl apply -n lab07 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: pending-app
spec:
  nodeSelector:
    gpu: "true"          # No node in this cluster has this label
  containers:
  - name: app
    image: nginx:alpine
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
EOF

# Observe the pod is stuck
kubectl get pod -n lab07 pending-app
# NAME          READY   STATUS    RESTARTS   AGE
# pending-app   0/1     Pending   0          30s

# Step 1: Read the Events — the scheduler always explains why it rejected the pod
kubectl describe pod -n lab07 pending-app | grep -A10 "Events:"
# Events:
#   Type     Reason             Age   From               Message
#   ----     ------             ----  ----               -------
#   Warning  FailedScheduling   30s   default-scheduler  0/2 nodes are available:
#            2 node(s) didn't match Pod's node affinity/selector.

# The message tells you exactly what failed: node affinity/selector mismatch.
# No logs to look at — the container never started.

# Step 2: Find which nodes exist and what labels they have
kubectl get nodes --show-labels
# Notice: neither lab07-control-plane nor lab07-worker has gpu=true

# Step 3: Fix option A — add the label to an existing node
kubectl label node lab07-worker gpu=true

# Verify the pod schedules now
kubectl get pod -n lab07 pending-app -w
# NAME          READY   STATUS              RESTARTS   AGE
# pending-app   0/1     ContainerCreating   0          35s
# pending-app   1/1     Running             0          37s

# Notice: as soon as the nodeSelector becomes satisfiable, the scheduler
# picks up the Pending pod on its next cycle — no need to recreate the pod.

# Step 3 (alternative): Fix option B — remove the nodeSelector from the pod spec
# This would be the right approach if you cannot label any node.
# Pending pods can be edited: kubectl edit pod -n lab07 pending-app
# and remove the nodeSelector block.

# Clean up for the next exercise
kubectl delete pod -n lab07 pending-app
kubectl label node lab07-worker gpu-   # remove the label
```

Notice that `kubectl describe pod` Events is the authoritative answer for any `Pending` pod. The scheduler writes a human-readable explanation of every filter that rejected the pod. Reading it is always faster than guessing.

### Exercise 2 — CrashLoopBackOff: Using --previous to Find the Root Cause

A pod keeps restarting. The current container shows nothing useful. The root cause is in the previous run's logs.

```bash
# Seed the broken state: an app that crashes at startup because a required
# environment variable is missing
kubectl apply -n lab07 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-app
spec:
  containers:
  - name: app
    image: busybox:latest
    command:
    - sh
    - -c
    # The app checks for a required env var and exits 1 if it is not set
    - |
      if [ -z "\${DATABASE_URL}" ]; then
        echo "FATAL: DATABASE_URL is not set. Cannot start." >&2
        exit 1
      fi
      echo "Connected to \${DATABASE_URL}"
      sleep 3600
    # DATABASE_URL is intentionally not provided
EOF

# Watch the pod enter CrashLoopBackOff
kubectl get pod -n lab07 crashloop-app -w
# NAME             READY   STATUS              RESTARTS   AGE
# crashloop-app    0/1     ContainerCreating   0          3s
# crashloop-app    0/1     Error               0          5s
# crashloop-app    0/1     CrashLoopBackOff    1          17s

# Common mistake: looking at logs immediately without --previous
kubectl logs -n lab07 crashloop-app
# (empty output — the current container is in the backoff wait, not running)

# Correct approach: use --previous to get logs from the container that crashed
kubectl logs -n lab07 crashloop-app --previous
# FATAL: DATABASE_URL is not set. Cannot start.

# Now the root cause is clear. Fix: add the missing environment variable.
# Use kubectl edit to patch the running pod:
kubectl edit pod -n lab07 crashloop-app
# Add under spec.containers[0].env:
#   env:
#   - name: DATABASE_URL
#     value: "postgres://db:5432/myapp"

# Or delete and recreate with the correct spec:
kubectl delete pod -n lab07 crashloop-app

kubectl apply -n lab07 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-app
spec:
  containers:
  - name: app
    image: busybox:latest
    command:
    - sh
    - -c
    - |
      if [ -z "\${DATABASE_URL}" ]; then
        echo "FATAL: DATABASE_URL is not set. Cannot start." >&2
        exit 1
      fi
      echo "Connected to \${DATABASE_URL}"
      sleep 3600
    env:
    - name: DATABASE_URL
      value: "postgres://db:5432/myapp"   # now provided
EOF

kubectl wait -n lab07 --for=condition=Ready pod/crashloop-app --timeout=30s

kubectl logs -n lab07 crashloop-app
# Connected to postgres://db:5432/myapp

# Verify the exit code from the previous failures
kubectl describe pod -n lab07 crashloop-app | grep -A6 "Last State:"
# Last State:  Terminated
#   Reason:    Error
#   Exit Code: 1       ← exit code 1 = application error (not OOM, not signal)
#   ...
```

The reason `--previous` is so valuable is that `CrashLoopBackOff` actively works against you: the longer the pod has been crashing, the longer the current back-off window is, and the less time the container has to produce logs before dying again. The previous run's logs are always available regardless of the current back-off state.

> **CKA Exam Tip:** For any pod in `CrashLoopBackOff`, your first two commands should always be `kubectl describe pod` (for Events and Last State exit code) and `kubectl logs --previous` (for the application's last words before it crashed).

### Exercise 3 — Service Has No Endpoints: Fixing a Selector Mismatch

A Service exists. Pods exist and are running. But traffic is not routing — the Service has no endpoints. This is the classic selector mismatch.

```bash
# Seed the broken state: a Deployment and a Service where the labels do not match
kubectl apply -n lab07 -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-backend
  template:
    metadata:
      labels:
        app: web-backend    # pods have label app=web-backend
        version: v1
    spec:
      containers:
      - name: server
        image: hashicorp/http-echo:latest
        args: ["-text=hello from web-backend"]
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web           # MISMATCH: selector is app=web, pods have app=web-backend
  ports:
  - port: 80
    targetPort: 5678
EOF

kubectl rollout status deployment/web-backend -n lab07

# Step 1: Check if the service has any endpoints
kubectl get endpoints -n lab07 web-service
# NAME          ENDPOINTS   AGE
# web-service   <none>      20s    ← empty — no pods matched the selector

# Step 2: Compare the Service selector with what the pods actually have
kubectl get service -n lab07 web-service -o jsonpath='{.spec.selector}'
# {"app":"web"}

# Step 3: Check the pod labels
kubectl get pods -n lab07 --show-labels -l app=web-backend
# NAME                          READY   STATUS    LABELS
# web-backend-xxx-aaa           1/1     Running   app=web-backend,version=v1
# web-backend-xxx-bbb           1/1     Running   app=web-backend,version=v1

# The mismatch is visible: Service wants app=web, pods have app=web-backend.

# Step 4: Fix by patching the Service selector to match the pod labels
kubectl patch service -n lab07 web-service \
  --type=merge \
  -p '{"spec":{"selector":{"app":"web-backend"}}}'

# Verify the endpoints are now populated
kubectl get endpoints -n lab07 web-service
# NAME          ENDPOINTS                         AGE
# web-service   10.244.1.4:5678,10.244.1.5:5678   25s   ← now populated

# Confirm traffic routes correctly
kubectl run -n lab07 test-client --image=nicolaka/netshoot:latest --restart=Never \
  --rm -it -- curl -s http://web-service.lab07.svc.cluster.local
# hello from web-backend

# This same class of bug also manifests when:
# - The port or targetPort is wrong (service routes to the right pod but wrong port)
# Let's verify targetPort too:
kubectl get service -n lab07 web-service -o jsonpath='{.spec.ports[0]}'
# {"port":80,"protocol":"TCP","targetPort":5678}
# Port 5678 matches containerPort 5678 in the pod spec — correct.

# Clean up the test client
kubectl delete pod -n lab07 test-client --ignore-not-found
```

Notice the three-step pattern: (1) check endpoints, (2) compare Service selector vs Pod labels, (3) fix the mismatch. The Endpoints object is the single most important diagnostic tool for Service routing problems — if it is empty, traffic cannot reach any pod regardless of what else looks correct.

> **CKA Exam Tip:** On the CKA exam, Service-related tasks often have a hidden selector mismatch. Always run `kubectl get endpoints <name>` as your first diagnostic command when a Service is not working. Empty endpoints tells you the fix is in the selector or labels, before you waste time checking network policies or DNS.

### Exercise 4 — OOMKilled: Diagnose and Increase the Memory Limit

A pod keeps dying with exit code 137. The application is not crashing — the kernel is killing it because it exceeds its memory limit.

```bash
# Seed the broken state: a container that will exceed its memory limit
kubectl apply -n lab07 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: memory-hungry
spec:
  containers:
  - name: app
    image: nicolaka/netshoot:latest
    command: ["stress-ng"]
    args:
    - "--vm"
    - "1"
    - "--vm-bytes"    # allocate 96MB
    - "96M"
    - "--vm-keep"     # hold the allocation
    - "--timeout"
    - "300s"
    resources:
      requests:
        memory: 32Mi
        cpu: 50m
      limits:
        memory: 64Mi   # limit is 64Mi, process wants 96Mi → OOMKill
        cpu: 200m
  restartPolicy: Never
EOF

# Watch the pod — it will start and then be OOMKilled
kubectl get pod -n lab07 memory-hungry -w
# NAME             READY   STATUS              RESTARTS   AGE
# memory-hungry    0/1     ContainerCreating   0          3s
# memory-hungry    1/1     Running             0          5s
# memory-hungry    0/1     OOMKilled           0          8s

# Step 1: Confirm the kill reason from kubectl describe
kubectl describe pod -n lab07 memory-hungry | grep -A8 "Containers:" | grep -A6 "State:"
# State:          Terminated
#   Reason:       OOMKilled
#   Exit Code:    137
#   Started:      ...
#   Finished:     ...

# Exit code 137 = 128 + 9 (SIGKILL sent by the kernel OOM killer)
# The reason for SIGKILL specifically: SIGTERM (graceful shutdown) is ignored by the
# kernel OOM killer because a memory-starved process may not be able to handle signals.
# The kernel always sends SIGKILL for OOM events.

# Step 2: There are no useful application logs — the process was killed externally
kubectl logs -n lab07 memory-hungry
# (empty or just stress-ng startup messages — the kill was from outside the process)

# Step 3: Fix — increase the memory limit to give the application enough headroom
# The application needs 96Mi, so set the limit to 128Mi with some buffer
kubectl delete pod -n lab07 memory-hungry

kubectl apply -n lab07 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: memory-hungry
spec:
  containers:
  - name: app
    image: nicolaka/netshoot:latest
    command: ["stress-ng"]
    args:
    - "--vm"
    - "1"
    - "--vm-bytes"
    - "96M"
    - "--vm-keep"
    - "--timeout"
    - "30s"
    resources:
      requests:
        memory: 64Mi
        cpu: 50m
      limits:
        memory: 128Mi   # increased from 64Mi — now enough headroom for 96Mi usage
        cpu: 200m
  restartPolicy: Never
EOF

# The pod now runs to completion instead of being killed
kubectl get pod -n lab07 memory-hungry -w
# NAME             READY   STATUS      RESTARTS   AGE
# memory-hungry    1/1     Running     0          5s
# memory-hungry    0/1     Completed   0          38s   ← completed, not OOMKilled

kubectl describe pod -n lab07 memory-hungry | grep -A4 "State:"
# State:          Terminated
#   Reason:       Completed     ← Completed, not OOMKilled
#   Exit Code:    0
```

The reason OOMKilled problems do not benefit from looking at `--previous` logs: the application did not crash — the kernel killed it from outside. Application logs will look normal right up until the process disappeared. The diagnosis is always in `kubectl describe pod` under `Reason: OOMKilled` and `Exit Code: 137`.

### Exercise 5 — Node NotReady: Find and Restart a Stopped Kubelet

A node is showing `NotReady`. Pods on that node are losing their `Running` status. Diagnose and fix.

```bash
# Step 1: Observe the node status
kubectl get nodes
# NAME                   STATUS   ROLES           AGE   VERSION
# lab07-control-plane    Ready    control-plane   10m   v1.x.x
# lab07-worker           Ready    <none>          9m    v1.x.x

# Seed the broken state: stop the kubelet on the worker node
# In kind, the "node" is a Docker container — we exec in and stop kubelet
docker exec lab07-worker systemctl stop kubelet

# Wait ~40 seconds for the API server to notice the silence
# The node controller marks a node NotReady after it misses heartbeats
sleep 45

kubectl get nodes
# NAME                   STATUS     ROLES           AGE   VERSION
# lab07-control-plane    Ready      control-plane   11m   v1.x.x
# lab07-worker           NotReady   <none>          10m   v1.x.x

# Step 2: Describe the node to see the conditions that triggered NotReady
kubectl describe node lab07-worker | grep -A20 "Conditions:"
# Conditions:
#   Type                 Status    Message
#   ----                 ------    -------
#   MemoryPressure       False     ...
#   DiskPressure         False     ...
#   PIDPressure          False     ...
#   Ready                False     kubelet stopped posting node status

# The "kubelet stopped posting node status" message tells you exactly what is wrong.
# The kubelet is responsible for sending heartbeats. If it stops, the node goes NotReady.

# Step 3: SSH (or exec) into the node and check kubelet status
docker exec lab07-worker systemctl status kubelet
# ● kubelet.service - kubelet: The Kubernetes Node Agent
#    Loaded: loaded (/usr/lib/systemd/system/kubelet.service; ...)
#    Active: inactive (dead)    ← stopped, not running

# If it were running but unhealthy, check the logs:
# docker exec lab07-worker journalctl -u kubelet -n 50 --no-pager

# Step 4: Restart the kubelet
docker exec lab07-worker systemctl start kubelet

# Verify kubelet is running
docker exec lab07-worker systemctl status kubelet | grep "Active:"
# Active: active (running)

# Wait for the node to re-register and report Ready
kubectl get nodes -w
# NAME                   STATUS     ROLES           AGE
# lab07-worker           NotReady   <none>          11m
# lab07-worker           Ready      <none>          11m   ← back to Ready

# This typically takes 30-60 seconds after kubelet restarts

# Step 5: Verify pods on the node are recovering
# Pods on a NotReady node get a NoExecute toleration that expires after 5 minutes.
# If the node comes back before 5 minutes, pods stay running.
kubectl get pods -n lab07 -o wide
```

The reason kubelet logs (`journalctl -u kubelet`) are more informative than pod logs for Node NotReady: the kubelet runs outside the container system. If it is crashed, no pod-level tooling can help. System journal logs are the only source of truth at this level.

> **CKA Exam Tip:** On the exam, Node NotReady questions will drop you on a node as root. Your workflow is always: `systemctl status kubelet` → if stopped, `systemctl start kubelet` → if it fails to start, `journalctl -u kubelet -n 100` to find the error. The most common exam scenario is kubelet stopped due to a configuration file error.

### Exercise 6 — Static Pod with a Bad Flag: Fix the Control Plane Component

The kube-scheduler has been given an invalid flag and is no longer running. Pods are stuck in `Pending` because nothing is scheduling them. Find the manifest and fix it.

```bash
# Seed the broken state: inject a bad flag into the kube-scheduler static pod manifest
# The kubelet will detect the manifest change and restart the scheduler with the bad flag
docker exec lab07-control-plane bash -c "
  sed -i 's/- kube-scheduler/- kube-scheduler\n    - --invalid-flag=this-does-not-exist/' \
    /etc/kubernetes/manifests/kube-scheduler.yaml
"

# Wait a moment for the kubelet to restart the scheduler with the bad config
sleep 10

# Step 1: Notice that the scheduler pod is failing
kubectl get pods -n kube-system | grep scheduler
# NAME                                        READY   STATUS             RESTARTS
# kube-scheduler-lab07-control-plane          0/1     CrashLoopBackOff   2

# Step 2: Look at the scheduler logs — it will tell you the bad flag
kubectl logs -n kube-system kube-scheduler-lab07-control-plane
# unknown flag: --invalid-flag
# Usage: ...

# If the scheduler just restarted and logs are empty, use --previous:
kubectl logs -n kube-system kube-scheduler-lab07-control-plane --previous
# unknown flag: --invalid-flag

# Step 3: The fix is in the static pod manifest on the control plane node
# You MUST edit the file directly — do NOT kubectl edit or kubectl delete
# kubectl edit of a static pod is just a view; the kubelet ignores changes made through the API
# kubectl delete immediately recreates the pod from the manifest (which still has the bad flag)

# Exec into the control plane node and edit the manifest
docker exec lab07-control-plane cat /etc/kubernetes/manifests/kube-scheduler.yaml
# You will see the bad flag --invalid-flag=this-does-not-exist in the command args

# Remove the bad flag using sed (or vi/nano in a real scenario)
docker exec lab07-control-plane bash -c "
  sed -i '/--invalid-flag=this-does-not-exist/d' \
    /etc/kubernetes/manifests/kube-scheduler.yaml
"

# The kubelet detects the file change within seconds and recreates the pod
# No manual deletion required

# Step 4: Verify the scheduler comes back healthy
kubectl get pods -n kube-system -w | grep scheduler
# NAME                                        READY   STATUS    RESTARTS
# kube-scheduler-lab07-control-plane          0/1     Error     3
# kube-scheduler-lab07-control-plane          1/1     Running   0     ← recovered

# Step 5: Confirm scheduling works again by creating a test pod
kubectl run schedule-test -n lab07 --image=nginx:alpine
kubectl get pod -n lab07 schedule-test -w
# NAME            READY   STATUS              RESTARTS
# schedule-test   0/1     ContainerCreating   0         ← scheduler found a node
# schedule-test   1/1     Running             0

kubectl delete pod -n lab07 schedule-test

# --- Exam scenario context ---
# The exam might present this differently:
# "New pods are stuck in Pending. The scheduler appears to be not working."
# Your diagnostic path:
#   1. kubectl get pods -n kube-system → notice scheduler CrashLoopBackOff
#   2. kubectl logs -n kube-system kube-scheduler-... --previous → see the error
#   3. Edit /etc/kubernetes/manifests/kube-scheduler.yaml on the control plane node
#   4. Wait for kubelet to restart the pod
#   5. Verify with kubectl get pods -n kube-system + a test pod
```

Notice the critical distinction: when dealing with static pods, the file in `/etc/kubernetes/manifests/` is the source of truth — not the Kubernetes API. Editing the file is the fix. The kubelet's file watcher picks up the change and restarts the pod automatically, typically within 10-20 seconds.

> **CKA Exam Tip:** The exam includes a task type where a control plane component is broken. The answer is always: (1) find the component name from `kubectl get pods -n kube-system`, (2) get logs with `kubectl logs` or `--previous`, (3) edit the manifest at `/etc/kubernetes/manifests/<component>.yaml` on the control plane node. The manifests are YAML files — use `vi` or verify with `cat` first, then apply your fix carefully. A syntax error in the manifest will prevent the kubelet from parsing it.

---

## Key Takeaways

- **Start at the top of the hierarchy, not the bottom.** Node pressure, taint problems, and resource quotas are invisible from pod logs. Check `kubectl get nodes` and `kubectl describe node` before diving into container-level debugging. A pod cannot tell you why it cannot start.

- **`kubectl describe pod` Events section is your first move for any non-Running pod.** It records every action the scheduler, kubelet, and image puller attempted and why they failed. For `Pending` pods, it is the only source of diagnostic information — the container has not run yet, so there are no logs.

- **`CrashLoopBackOff` means "look at the previous logs."** The back-off delay is a symptom. The application's final error message is in `kubectl logs --previous`. The current container run may produce no output at all if the app exits within milliseconds.

- **Exit code 137 always means OOMKilled.** Do not look at application logs — the process was killed externally by the kernel. Look at `kubectl describe pod` for `Reason: OOMKilled` and compare the memory limit in the pod spec against actual usage. The fix is to increase the limit or reduce allocation.

- **Empty endpoints is the smoking gun for Service routing failures.** `kubectl get endpoints <service>` shows `<none>` when no pods match the Service selector. Always check endpoints first before investigating DNS, network policies, or anything else. The fix is almost always a label or selector typo.

- **Static pod manifests in `/etc/kubernetes/manifests/` are the source of truth for control plane components.** Edit the file to fix a broken component — do not delete the pod, and do not use `kubectl edit` (the kubelet ignores API-level changes to static pods). The kubelet restarts the component automatically when it detects a file change.

- **Node NotReady means check the kubelet service first, always.** `systemctl status kubelet` on the affected node tells you whether the kubelet is running. If it is stopped, `systemctl start kubelet` is the fix. If it keeps failing, `journalctl -u kubelet -n 100` gives you the reason.

- **CKA exam troubleshooting tasks reward systematic process over clever intuition.** The exam allocates 30% of its marks to this domain because it is easy to lose time by jumping to conclusions. Commit the diagnostic hierarchy to muscle memory: cluster → node → pod → container. Each level narrows the problem. Running random kubectl commands wastes time the exam does not give you.

---

## Cleanup

```bash
kind delete cluster --name lab07
```
