# Lab 09 — Cluster Upgrades

## Objectives

- Understand the kubeadm upgrade workflow and why the order of operations is non-negotiable
- Learn why kubeadm upgrade does not upgrade kubelet or kubectl — and what happens if you forget
- Practice the full control plane upgrade sequence and verify each step before proceeding
- Drain and upgrade worker nodes one at a time without disrupting running workloads
- Understand the version skew policy and why you cannot skip minor versions
- Appreciate why an etcd backup before every upgrade is the baseline, not an optional step

## Concepts

### The kubeadm upgrade model: what it does and what it does not do

kubeadm manages the control plane as a set of static pods (`kube-apiserver`, `kube-controller-manager`, `kube-scheduler`) and produces a set of kubeconfig files and certificates. When you run `kubeadm upgrade apply`, kubeadm:

1. Pulls the new container images for the control plane components
2. Rewrites the static pod manifests in `/etc/kubernetes/manifests/` with the new image tags and any changed flags
3. The kubelet detects the manifest changes and restarts each control plane container
4. Updates the `ClusterConfiguration` stored in the `kubeadm-config` ConfigMap in `kube-system`
5. Rotates certificates if they are close to expiry (or if `--certificate-key` is used)

What kubeadm upgrade does **not** do:

- It does **not** upgrade the kubelet binary on any node
- It does **not** upgrade the kubectl binary
- It does **not** upgrade kubeadm itself (you must do that first, separately)
- It does **not** drain nodes before upgrading them (you must do that separately)

This is the most common source of confusion for candidates new to cluster upgrades. After running `kubeadm upgrade apply`, the API server is on the new version but every node's kubelet is still on the old version. The cluster is in a mixed-version state until you complete the kubelet upgrade on every node.

### The upgrade order: why control plane must come first

The version skew policy defines which component versions can coexist in a healthy cluster:

```
API Server:            1.30
Controller Manager:    1.30  (must match API server)
Scheduler:             1.30  (must match API server)
kubelet:               1.28 – 1.30  (can be up to N-2 behind API server)
kube-proxy:            1.28 – 1.30  (same skew rule as kubelet)
kubectl:               1.29 – 1.31  (can be N-1 behind or ahead of API server)
```

The reason the control plane goes first: if you upgrade a kubelet before the API server, the kubelet speaks a newer protocol than the API server understands. The API server is the gatekeeper — it must always be at or above the version of every component talking to it.

The practical consequence: you can have worker nodes running kubelet 1.28 while your API server is 1.30, and the cluster is fully functional. But you cannot have a kubelet on 1.31 talking to an API server on 1.30.

```
UPGRADE ORDER (never deviate from this):

1. Backup etcd                          ← if this goes wrong, everything is lost
2. Upgrade kubeadm on control plane     ← kubeadm must be on the TARGET version
3. kubeadm upgrade apply v1.X.Y         ← rewrites static pod manifests
4. Upgrade kubelet + kubectl on control plane node
5. For each worker node:
   a. kubectl drain <node>              ← evict pods, mark node Unschedulable
   b. Upgrade kubeadm on the node
   c. kubeadm upgrade node              ← reconfigures the node (no image pulls)
   d. Upgrade kubelet + kubectl on the node
   e. systemctl restart kubelet
   f. kubectl uncordon <node>           ← mark node Schedulable again
```

Notice that `kubeadm upgrade node` (for workers) is different from `kubeadm upgrade apply` (for the control plane). Worker nodes do not pull new images — their kubelet configuration is updated to match the new cluster configuration, but the actual kubelet binary upgrade is still done manually.

### Static pod manifests: how the control plane actually updates

Control plane components run as static pods, which means the kubelet on the control plane node reads manifest files directly from disk and manages those pods without going through the API server. This is intentional: the control plane needs to start before the API server exists.

When kubeadm rewrites a manifest, the kubelet watches the directory with `inotify`. Within a few seconds of the file change, it stops the old container and starts a new one with the updated image. You can watch this happening:

```
/etc/kubernetes/manifests/
  kube-apiserver.yaml          ← kubeadm rewrites this; kubelet detects change
  kube-controller-manager.yaml ← same
  kube-scheduler.yaml          ← same
  etcd.yaml                    ← kubeadm upgrades etcd too (if stacked topology)
```

The reason this matters for troubleshooting: if an upgrade appears to hang, check whether the kubelet on the control plane node is running and whether the manifests were actually written. A kubelet that is stopped or has a broken config will not restart the new static pods.

### Version skew policy and why you cannot skip minor versions

Kubernetes enforces that you can only upgrade one minor version at a time. You cannot go directly from 1.28 to 1.30 — you must pass through 1.29. The reason is backwards compatibility: the API server, controller manager, and scheduler all have compatibility windows of one minor version in each direction. Skipping a version can leave cluster state in a format that the new version does not understand how to migrate.

The version skew also applies to the upgrade of kubeadm itself: you must upgrade kubeadm to `v1.29.x` before you can run `kubeadm upgrade apply v1.29.y`. Trying to use a 1.28 kubeadm binary to upgrade to 1.29 will fail with a version check error.

```
ALLOWED:
1.28 → 1.29   ✓  (one minor version)
1.29 → 1.29.5 ✓  (patch version bump, always allowed)

NOT ALLOWED:
1.28 → 1.30   ✗  (skips 1.29 — kubeadm will refuse)
1.28 → 1.31   ✗  (skips two versions)
```

### Why etcd backup before upgrade is mandatory

During a cluster upgrade, kubeadm may migrate stored data in etcd — for example, when API resources change their storage version. If the upgrade fails mid-way and the etcd data has been partially migrated, you cannot safely roll back without a snapshot from before the migration started.

More practically: if the control plane static pods fail to start after the manifest rewrite (wrong image, corrupted manifest, certificate problem), you have a cluster with no API server and no way to roll back kubeadm's changes except by restoring etcd and manually reverting the manifests. Without a backup, you are guessing.

The rule is simple: snapshot etcd, verify the snapshot, then upgrade. If anything goes wrong, you have a known-good state to return to. The time cost is under two minutes. Skipping it is never worth it.

### Node draining before upgrade

Before upgrading the kubelet on a worker node, you must drain it. Draining does two things:

1. Marks the node `Unschedulable` — new pods will not be scheduled here
2. Evicts all non-daemonset pods — they are rescheduled on other nodes (if capacity exists)

If you skip the drain and restart the kubelet mid-execution of a container, the kubelet may lose track of running pods. In the best case, the pod is evicted and rescheduled. In the worst case, a pod serves traffic through the restart window and briefly returns errors.

DaemonSet pods are not evicted by drain — `kubectl drain` ignores them by default (you must pass `--ignore-daemonsets` to proceed). The reason: DaemonSets are node-bound and cannot be rescheduled elsewhere. The DaemonSet controller will restart them after the kubelet comes back up.

### Certificate rotation during upgrade

kubeadm manages cluster certificates with a one-year expiry by default. During `kubeadm upgrade apply`, kubeadm automatically renews certificates that are within 60 days of expiry. You can force renewal of all certificates with `kubeadm certs renew all` at any time.

In multi-control-plane clusters, the `--certificate-key` flag allows kubeadm to upload the certificate key to a Kubernetes Secret so that additional control plane nodes can download and use it during join. During an upgrade, this mechanism is used to propagate the new certificates to all control plane nodes.

For single-node clusters (kind or single control plane production), certificate rotation is automatic and transparent.

### kind limitations for this lab

kind clusters are production-like in most respects, but cluster upgrades in kind have a constraint: the container image used to create a kind node is built with a specific Kubernetes version baked in. The kubelet, kubeadm, and kubectl binaries inside a kind node image are all at that fixed version — you cannot `apt-get upgrade` them the way you can on a kubeadm-provisioned VM.

This means the full upgrade workflow (upgrading kubeadm binary, upgrading kubelet binary) is only partially simulatable in kind. What we will do:

- Use a multi-node kind cluster to practice the **workflow** and **commands**
- Walk through `kubeadm upgrade plan` and interpret its output against a real cluster state
- Practice etcd backup (from Lab 05) as a pre-upgrade checkpoint
- Practice node drain and uncordon around a simulated node maintenance
- Document clearly which steps would differ on a kubeadm-provisioned VM

On the CKA exam, the cluster is a real kubeadm-provisioned VM cluster. The commands shown in this lab are exactly what you will run there.

## Setup

```bash
# Create a multi-node kind cluster: one control plane, two workers
cat <<EOF > /tmp/lab09-kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: lab09
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

kind create cluster --config /tmp/lab09-kind-config.yaml

# Verify all three nodes are ready
kubectl get nodes
# Expected:
# NAME                   STATUS   ROLES           AGE   VERSION
# lab09-control-plane    Ready    control-plane   60s   v1.32.x
# lab09-worker           Ready    <none>          40s   v1.32.x
# lab09-worker2          Ready    <none>          40s   v1.32.x

# Deploy some workloads that will be running during the upgrade
kubectl create namespace upgrade-demo

kubectl create deployment web \
  --image=nginx:alpine \
  --replicas=4 \
  --namespace=upgrade-demo

kubectl create deployment cache \
  --image=redis:7-alpine \
  --replicas=2 \
  --namespace=upgrade-demo

# Wait for all pods to be running
kubectl rollout status deployment/web -n upgrade-demo
kubectl rollout status deployment/cache -n upgrade-demo

kubectl get pods -n upgrade-demo -o wide
# Notice the pods are spread across all three nodes
```

## Exercises

### Exercise 1 — Inspect current cluster versions

Before any upgrade, understand exactly what versions every component is running. This is the first thing you do on the CKA exam when you see an upgrade task.

```bash
# Check the Kubernetes client and server versions
kubectl version
# Expected output:
# Client Version: v1.32.x
# Kustomize Version: v5.x.x
# Server Version: v1.32.x

# Check kubeadm version (must match target version before running upgrade plan)
# Note: in kind, exec into the control plane node to run kubeadm
docker exec lab09-control-plane kubeadm version
# Expected:
# kubeadm version: &version.Info{Major:"1", Minor:"32", ...}

# Check each node's kubelet version — look for the VERSION column
kubectl get nodes -o wide
# Expected:
# NAME                   STATUS   ROLES           VERSION    INTERNAL-IP   OS-IMAGE
# lab09-control-plane    Ready    control-plane   v1.32.x    172.18.0.2    Debian GNU/Linux 12
# lab09-worker           Ready    <none>          v1.32.x    172.18.0.3    Debian GNU/Linux 12
# lab09-worker2          Ready    <none>          v1.32.x    172.18.0.4    Debian GNU/Linux 12

# The VERSION column shows the kubelet version — not the API server version
# These should match after a successful upgrade

# Check which versions of control plane components are running
kubectl get pods -n kube-system -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image' | grep -E 'apiserver|controller|scheduler|etcd'
# Expected:
# etcd-lab09-control-plane                    registry.k8s.io/etcd:3.5.x-0
# kube-apiserver-lab09-control-plane          registry.k8s.io/kube-apiserver:v1.32.x
# kube-controller-manager-lab09-control-plane registry.k8s.io/kube-controller-manager:v1.32.x
# kube-scheduler-lab09-control-plane          registry.k8s.io/kube-scheduler:v1.32.x

# Check the kubeadm-config ConfigMap — this is what kubeadm uses as its source of truth
kubectl get configmap kubeadm-config -n kube-system -o yaml
# Look for clusterConfiguration.kubernetesVersion — this must match the running API server

# Check certificate expiry (important before upgrade — kubeadm will auto-renew if within 60 days)
docker exec lab09-control-plane kubeadm certs check-expiration
# Expected:
# CERTIFICATE                EXPIRES                  RESIDUAL TIME   ...
# admin.conf                 Jun 12, 2027 10:30 UTC   364d            OK
# apiserver                  Jun 12, 2027 10:30 UTC   364d            OK
# ...
# Notice all certs have about 1 year remaining — a fresh cluster
```

### Exercise 2 — Interpret kubeadm upgrade plan

`kubeadm upgrade plan` is a read-only command that shows you what an upgrade would do without making any changes. On the CKA exam, run this first to understand what version you are targeting and what will change.

```bash
# Run upgrade plan inside the control plane node
docker exec lab09-control-plane kubeadm upgrade plan
# Expected output (abbreviated):
#
# [upgrade/config] Making sure the configuration is correct:
# [upgrade/config] Reading configuration from the cluster...
# [upgrade/config] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
#
# Components that must be upgraded manually after you have upgraded the control plane with 'kubeadm upgrade apply':
# COMPONENT   CURRENT        TARGET
# kubelet     3x v1.32.x     v1.32.x   (note: kubeadm can't upgrade kubelet for you)
#
# Upgrade to the latest version in the v1.32 series:
#
# COMPONENT                 CURRENT   TARGET
# kube-apiserver            v1.32.x   v1.32.x
# kube-controller-manager   v1.32.x   v1.32.x
# kube-scheduler            v1.32.x   v1.32.x
# kube-proxy                v1.32.x   v1.32.x
# CoreDNS                   v1.x.x    v1.x.x
# etcd                      3.5.x-0   3.5.x-0
#
# You can now apply the upgrade by executing the following command:
#   kubeadm upgrade apply v1.32.x
#
# _____________________________________________________________________
#
# The table above shows the current state of component configs as understood by this version of kubeadm.
# ...

# The key section to read: "Components that must be upgraded manually"
# This is kubeadm explicitly telling you: "I won't do this for you"
# After kubeadm upgrade apply, ALL kubelets are still on the old version

# If a newer version is available (e.g. you have kubeadm for 1.33 installed):
# The plan would show a "Upgrade to the latest stable version" section
# with the new version as TARGET

# CKA exam tip: the exam question will tell you the target version (e.g. "upgrade to 1.31.0")
# Run upgrade plan first to confirm that version appears in the available upgrades
# If it does not appear, check that kubeadm itself is on the target version first
```

### Exercise 3 — Backup etcd before the upgrade

Never skip this step. Practice it until it is muscle memory. The commands are identical to Lab 05 — the goal here is to make the backup part of your upgrade mental checklist.

```bash
# Create a backup directory (on the host — survives container restarts)
mkdir -p /tmp/lab09-backups

# Take the snapshot from inside the control plane node
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

docker exec lab09-control-plane bash -c "
  ETCDCTL_API=3 etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    snapshot save /tmp/pre-upgrade-etcd.db
"
# Expected:
# Snapshot saved at /tmp/pre-upgrade-etcd.db

# Copy the snapshot out of the container to durable storage
docker cp lab09-control-plane:/tmp/pre-upgrade-etcd.db \
  /tmp/lab09-backups/pre-upgrade-etcd-${TIMESTAMP}.db

# Verify the snapshot is intact
docker exec lab09-control-plane bash -c "
  ETCDCTL_API=3 etcdctl snapshot status /tmp/pre-upgrade-etcd.db --write-out=table
"
# Expected:
# +----------+----------+------------+------------+
# |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
# +----------+----------+------------+------------+
# | 4f8a1b3c |     2100 |        310 |     5.8 MB |
# +----------+----------+------------+------------+

# Record the REVISION number — use it to verify the snapshot is current
# before proceeding. A revision of 0 means an empty/corrupt snapshot.

ls -lh /tmp/lab09-backups/
# Expected: pre-upgrade-etcd-<timestamp>.db   5.8M

# CKA exam tip: the exam will usually give you a path like /opt/backup/etcd.db
# Use exactly that path. The grader checks the file exists at the specified location.
# Always run snapshot status after saving to confirm the file is valid.

echo "etcd backup complete. Revision recorded. Safe to proceed with upgrade."
```

### Exercise 4 — Simulate the control plane upgrade workflow

In a real kubeadm cluster on a VM, the upgrade sequence on the control plane node is:

```bash
# Step 1: Upgrade kubeadm to the target version (on the control plane node)
# On Ubuntu/Debian:
#   apt-mark unhold kubeadm
#   apt-get update
#   apt-get install -y kubeadm=1.33.0-1.1
#   apt-mark hold kubeadm

# Step 2: Verify the new kubeadm version
#   kubeadm version

# Step 3: Run upgrade plan to confirm the target version is available
#   kubeadm upgrade plan v1.33.0

# Step 4: Apply the upgrade (rewrites static pod manifests)
#   kubeadm upgrade apply v1.33.0
# Expected output includes:
#   [upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.33.0". Enjoy!
#   [upgrade/kubelet] Now that your control plane is upgraded, please proceed
#   with upgrading your kubelets if you haven't already done so.

# Step 5: Upgrade kubelet and kubectl on the control plane node
#   apt-mark unhold kubelet kubectl
#   apt-get install -y kubelet=1.33.0-1.1 kubectl=1.33.0-1.1
#   apt-mark hold kubelet kubectl

# Step 6: Restart kubelet
#   systemctl daemon-reload
#   systemctl restart kubelet
```

In kind, we cannot upgrade the binaries this way because they are baked into the node image. We will instead walk through the equivalent steps inside the kind node to understand what is happening, and practice inspecting the results.

```bash
# Inspect the current static pod manifests before any upgrade
docker exec lab09-control-plane cat /etc/kubernetes/manifests/kube-apiserver.yaml | grep image:
# Expected: image: registry.k8s.io/kube-apiserver:v1.32.x

# Check the running API server pod version
kubectl get pod kube-apiserver-lab09-control-plane -n kube-system \
  -o jsonpath='{.spec.containers[0].image}'
# Expected: registry.k8s.io/kube-apiserver:v1.32.x

# Check the control plane node's kubelet version
kubectl get node lab09-control-plane \
  -o jsonpath='{.status.nodeInfo.kubeletVersion}'
# Expected: v1.32.x

# On a real kubeadm cluster, after running kubeadm upgrade apply:
# - The manifest images would show v1.33.x
# - The node VERSION column would still show v1.32.x (kubelet not yet upgraded)
# - kubectl version --short would show Server: v1.33.x

# Simulate what kubeadm upgrade apply produces — check the kubeadm-config to see
# what version it currently records
kubectl get configmap kubeadm-config -n kube-system \
  -o jsonpath='{.data.ClusterConfiguration}' | grep kubernetesVersion
# Expected: kubernetesVersion: v1.32.x
# After a real upgrade, this would show the new version

# Verify no control plane pods are in error state (expected state: all Running)
kubectl get pods -n kube-system | grep -E 'apiserver|controller|scheduler|etcd'
# Expected:
# etcd-lab09-control-plane                    1/1   Running   0   30m
# kube-apiserver-lab09-control-plane          1/1   Running   0   30m
# kube-controller-manager-lab09-control-plane 1/1   Running   0   30m
# kube-scheduler-lab09-control-plane          1/1   Running   0   30m

# Verify the cluster is fully healthy
kubectl get nodes
kubectl get pods -n upgrade-demo
# All nodes should be Ready, all workload pods should be Running
```

### Exercise 5 — Drain a worker node and simulate kubelet upgrade

This exercise practices the worker node upgrade sequence. Even though we cannot change the kubelet binary in kind, the drain/uncordon workflow is fully real and is exactly what the CKA exam tests.

```bash
# Check which pods are running on lab09-worker before we drain it
kubectl get pods -n upgrade-demo -o wide | grep lab09-worker
# Notice which pods are on this node — they will be evicted and rescheduled

# Drain the first worker node
# --ignore-daemonsets: required because kube-proxy and kindnet run as DaemonSets
# --delete-emptydir-data: required if any pods use emptyDir volumes
kubectl drain lab09-worker \
  --ignore-daemonsets \
  --delete-emptydir-data
# Expected output:
# node/lab09-worker cordoned
# WARNING: ignoring DaemonSet-managed Pods: kube-system/kindnet-xxxxx, kube-system/kube-proxy-xxxxx
# evicting pod upgrade-demo/web-<hash>
# evicting pod upgrade-demo/cache-<hash>
# pod/web-<hash> evicted
# pod/cache-<hash> evicted
# node/lab09-worker drained

# Verify the node is now Unschedulable (SchedulingDisabled)
kubectl get node lab09-worker
# Expected:
# NAME           STATUS                     ROLES    AGE   VERSION
# lab09-worker   Ready,SchedulingDisabled   <none>   35m   v1.32.x

# Verify the evicted pods have rescheduled onto the remaining nodes
kubectl get pods -n upgrade-demo -o wide
# Notice: no pods are on lab09-worker anymore
# They have rescheduled onto lab09-control-plane or lab09-worker2

# On a real kubeadm cluster, you would now run on the worker node:
#   apt-mark unhold kubeadm
#   apt-get install -y kubeadm=1.33.0-1.1
#   apt-mark hold kubeadm
#   kubeadm upgrade node    ← updates node configuration, does NOT pull new images
#   apt-mark unhold kubelet kubectl
#   apt-get install -y kubelet=1.33.0-1.1 kubectl=1.33.0-1.1
#   apt-mark hold kubelet kubectl
#   systemctl daemon-reload
#   systemctl restart kubelet

# In kind, simulate the node reconfiguration by inspecting what kubeadm upgrade node does
docker exec lab09-worker kubeadm upgrade node --dry-run 2>/dev/null || \
  echo "Note: kubeadm upgrade node on a kind node shows the workflow without changes"

# The key point: kubeadm upgrade node (on workers) does NOT apply images
# It updates the kubelet configuration at /var/lib/kubelet/config.yaml
# to match the cluster's new expected configuration
docker exec lab09-worker cat /var/lib/kubelet/config.yaml | head -10
# This file is what kubelet reads for its runtime configuration

# After the kubelet upgrade and restart, uncordon the node
kubectl uncordon lab09-worker
# Expected:
# node/lab09-worker uncordoned

# Verify the node is Ready and Schedulable again
kubectl get node lab09-worker
# Expected:
# NAME           STATUS   ROLES    AGE   VERSION
# lab09-worker   Ready    <none>   40m   v1.32.x

# Wait a moment, then verify pods have spread back across nodes
kubectl get pods -n upgrade-demo -o wide
# The scheduler may or may not immediately rebalance — newly created pods will use
# all nodes. Existing pods stay where they are until they are rescheduled.
```

### Exercise 6 — Drain and upgrade the second worker, then verify the full cluster

Repeat the drain/upgrade/uncordon for the second worker and then do a full post-upgrade health check. On the CKA exam, this verification step is what earns the points.

```bash
# Drain the second worker node
kubectl drain lab09-worker2 \
  --ignore-daemonsets \
  --delete-emptydir-data
# Expected: same drain output as exercise 5

kubectl get node lab09-worker2
# Expected: Ready,SchedulingDisabled

# --- On a real cluster, you would upgrade kubelet here (see exercise 5 for the commands) ---

# Uncordon the second worker
kubectl uncordon lab09-worker2
# Expected:
# node/lab09-worker2 uncordoned

# --- Post-upgrade verification ---
# This is the checklist you run after every upgrade to confirm success

# Check 1: All nodes are Ready and on the expected version
kubectl get nodes
# Expected (after a real upgrade from 1.32 to 1.33):
# NAME                   STATUS   ROLES           AGE   VERSION
# lab09-control-plane    Ready    control-plane   45m   v1.33.0
# lab09-worker           Ready    <none>          45m   v1.33.0
# lab09-worker2          Ready    <none>          45m   v1.33.0
# (in kind, all remain at v1.32.x since we could not change binaries)

# Check 2: All system pods in kube-system are Running
kubectl get pods -n kube-system
# Expected: all pods 1/1 Running, no pods in Pending/Error/CrashLoopBackOff

# Check 3: Control plane component images show the new version
kubectl get pods -n kube-system \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image' | \
  grep -E 'apiserver|controller|scheduler|etcd'
# After a real upgrade:
# kube-apiserver-...           registry.k8s.io/kube-apiserver:v1.33.0
# kube-controller-manager-...  registry.k8s.io/kube-controller-manager:v1.33.0
# kube-scheduler-...           registry.k8s.io/kube-scheduler:v1.33.0

# Check 4: API server responds and shows the correct version
kubectl version
# Server Version should show the new version after a real upgrade

# Check 5: Workload pods survived the upgrade
kubectl get pods -n upgrade-demo
# Expected: all 4 web pods and 2 cache pods Running
# None should have been lost — they were evicted and rescheduled during node drains

kubectl rollout status deployment/web -n upgrade-demo
kubectl rollout status deployment/cache -n upgrade-demo
# Both should report: successfully rolled out

# Check 6: No pods are stuck in Terminating from the drain
kubectl get pods -A | grep Terminating
# Expected: (no output)

# Check 7: CoreDNS is healthy (DNS is critical for cluster operation)
kubectl get pods -n kube-system -l k8s-app=kube-dns
# Expected: 2/2 pods Running

# Check 8: Verify DNS resolution works end-to-end
kubectl run dns-test --image=busybox:latest --restart=Never --rm -it \
  -- nslookup kubernetes.default
# Expected: resolves to the cluster IP of the kubernetes service
# Clean up: the --rm flag removes the pod automatically after exit

echo "Post-upgrade verification complete."
```

## Key Takeaways

- kubeadm upgrade rewrites static pod manifests and upgrades etcd, but it **never touches the kubelet or kubectl binaries** on any node. After `kubeadm upgrade apply`, every node's kubelet is still on the old version. You must upgrade and restart kubelet manually on every node.

- The upgrade order is always: backup etcd → upgrade control plane → upgrade workers one at a time. Upgrading a worker before the control plane violates the version skew policy and the API server will refuse connections from a newer kubelet.

- The version skew policy allows kubelets to be at most **N-2 minor versions behind** the API server. This means you can run 1.30 kubelets against a 1.32 API server, but not 1.27. This window is what gives you time to roll out upgrades without taking worker nodes offline simultaneously.

- You can only upgrade **one minor version at a time**. To go from 1.30 to 1.32 you must pass through 1.31. kubeadm enforces this — it will refuse to upgrade if the target version is more than one minor above the current version.

- `kubeadm upgrade node` (the worker command) is not the same as `kubeadm upgrade apply` (the control plane command). On workers, `upgrade node` only updates the kubelet's local configuration file to match the new cluster configuration. It does not pull new images — workers do not run static pods.

- Always drain a worker node before upgrading its kubelet. Draining marks the node Unschedulable and evicts workload pods so they reschedule elsewhere. Without draining, a kubelet restart can cause brief, unexpected pod disruptions.

- An etcd snapshot before upgrade is not optional. During an upgrade, kubeadm may migrate etcd data. Without a snapshot, a failed upgrade leaves you with no safe rollback path. The snapshot takes under two minutes. The restore takes about fifteen minutes. The alternative is rebuilding the cluster from scratch.

- On the CKA exam, always start an upgrade task by running `kubectl get nodes` and `kubeadm upgrade plan`. Know the exact version string you are targeting before running any apply command. The exam expects you to leave the cluster fully upgraded with all nodes at the target version.

## Cleanup

```bash
kind delete cluster --name lab09

# Remove backup and config files
rm -rf /tmp/lab09-backups /tmp/lab09-kind-config.yaml

# Verify the cluster is gone
kind get clusters
# Expected: (no output, or only other clusters you created separately)
```
