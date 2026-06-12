# Lab 04 — Storage

## Objectives

- Understand the difference between ephemeral volumes (emptyDir, configMap) and persistent volumes backed by the PV/PVC lifecycle
- Observe how the PersistentVolume lifecycle transitions through Pending, Bound, Released, and how reclaim policies determine what happens next
- Learn why ReadWriteOnce is a per-node constraint, not a per-pod constraint, and what that means in practice
- Practice static provisioning by manually creating a PV and matching it to a PVC
- Practice dynamic provisioning using a StorageClass and observe that the PV is created automatically
- Use `volumeClaimTemplates` in a StatefulSet and verify each pod receives its own dedicated PVC

---

## Concepts

### Ephemeral Volumes: emptyDir, hostPath, and Config-as-Files

Not all volumes require pre-provisioned storage. Kubernetes supports several volume types that exist for the lifetime of a pod or for the lifetime of a node's local disk.

**emptyDir** is the simplest volume type. It starts empty when a pod is created and is deleted when the pod is removed from a node — whether that is because the pod completed, was evicted, or was deleted. The critical property is that every container in the pod shares the same emptyDir mount. This makes it the natural choice for sidecar patterns where a main container and a helper container need to exchange files.

```
Pod (runs on Node A)
├── initContainer: writes /data/index.html
├── container "app": reads /data/ (nginx serves it)
└── emptyDir volume: /data
    └── lives on Node A's disk, mounted into both containers
        → deleted when pod is deleted or rescheduled
```

The reason emptyDir survives container restarts but not pod restarts is that emptyDir is tied to the pod's sandbox lifecycle, not to any individual container within it. If a container crashes and is restarted, the emptyDir data is still there. If the pod is deleted and rescheduled (even to the same node), the emptyDir starts fresh.

**hostPath** mounts a directory from the node's own filesystem into the pod. This is useful in single-node development clusters (like kind) where you want data to outlive a pod. The danger in production is that a pod scheduled to a different node will see different data — there is no replication or movement of files between nodes.

**configMap and secret as volumes** mount the contents of a ConfigMap or Secret as files in the container. Each key in the ConfigMap becomes a filename, and the value becomes the file content. This is how you inject configuration files (nginx.conf, application.yaml, TLS certificates) without baking them into the image.

```bash
# ConfigMap mounted as a volume
volumes:
- name: config
  configMap:
    name: my-config

volumeMounts:
- name: config
  mountPath: /etc/myapp/config
  # /etc/myapp/config/key1  ← contents of ConfigMap key "key1"
  # /etc/myapp/config/key2  ← contents of ConfigMap key "key2"
```

ConfigMap volumes are automatically updated when the ConfigMap changes — but the update is not instant. The kubelet syncs them on a configurable interval (default 60 seconds). Containers that hold file descriptors open to the old content will not see the update until they re-open the file.

### The PersistentVolume Lifecycle: A State Machine

PersistentVolumes (PVs) and PersistentVolumeClaims (PVCs) work through a lifecycle with distinct states. Understanding the state machine is essential for diagnosing storage issues in production and in the CKA exam.

```
                    ┌─────────────────┐
  admin creates PV  │   Available     │  PV exists, no PVC bound to it
                    └────────┬────────┘
                             │  PVC created, binding criteria match
                             ▼
                    ┌─────────────────┐
                    │     Bound       │  PV ↔ PVC are exclusively linked
                    └────────┬────────┘
                             │  PVC deleted
                             ▼
                    ┌─────────────────┐
  reclaim=Retain →  │    Released     │  PV exists, holds old data, cannot be re-bound
  (admin must       └────────┬────────┘
   intervene)                │  admin manually deletes PV
                             ▼
                    ┌─────────────────┐
  reclaim=Delete →  │    (deleted)    │  PV and underlying storage both gone
                    └─────────────────┘
```

The binding step is where Kubernetes acts as a matchmaker. When a PVC is created, the control plane searches for an Available PV whose capacity is at least what the PVC requested, whose access modes are compatible, and whose StorageClass matches. If no match is found, the PVC sits in Pending state until a suitable PV appears.

The binding is exclusive: once a PV is Bound to a PVC, no other PVC can claim it — even if the PV has remaining capacity. A 10Gi PV claimed by a PVC that only needed 1Gi has 9Gi of wasted space, but that space is inaccessible to other claims.

### Access Modes: What ReadWriteOnce Actually Means

The three access modes are frequently misunderstood, particularly RWO.

| Access Mode     | Abbreviation | Meaning                                                   |
|-----------------|--------------|-----------------------------------------------------------|
| ReadWriteOnce   | RWO          | Volume can be mounted read-write by pods on ONE node      |
| ReadOnlyMany    | ROX          | Volume can be mounted read-only by pods on MANY nodes     |
| ReadWriteMany   | RWX          | Volume can be mounted read-write by pods on MANY nodes    |

The critical nuance for RWO: the constraint is per-node, not per-pod. Multiple pods on the same node can all mount an RWO volume simultaneously. However, if a second pod is scheduled to a different node, that pod cannot mount the same RWO volume — the mount is already exclusively held by the first node.

```
Node A:
  Pod 1 → mounts PVC "data" (RWO) ✓
  Pod 2 → mounts PVC "data" (RWO) ✓  ← same node, allowed

Node B:
  Pod 3 → tries to mount PVC "data" (RWO) ✗
           → pod stays Pending: "Multi-Attach error for volume"
```

The reason RWO is per-node is that block storage (EBS, GCE PD, Azure Disk) is attached at the OS level to a single node. The attachment is an infrastructure-level concept, not a Kubernetes-level one. You cannot attach the same EBS volume to two EC2 instances at once. Kubernetes enforces the node-level exclusivity to reflect this reality.

RWX volumes (like NFS, CephFS, or cloud-managed file storage) work differently — the underlying filesystem itself handles concurrent multi-node access. These are significantly more expensive and operationally complex to run.

### Volume Modes: Filesystem vs Block

Every PV has a `volumeMode` that controls how storage is presented to the container.

**Filesystem** (default) formats the storage with a filesystem (ext4, xfs) and mounts it at a directory in the container. This is what nearly all applications expect.

**Block** presents the raw block device directly to the container, without formatting. This is used by databases (PostgreSQL, MySQL) that want to manage their own I/O and avoid the overhead of a filesystem layer. Using Block mode requires the application to explicitly support raw block devices and is uncommon outside of database-specific workloads.

The vast majority of CKA exam scenarios and real-world workloads use Filesystem mode. Block mode exists for completeness and performance-sensitive database operations.

### StorageClass and Dynamic Provisioning

With static provisioning, a cluster administrator manually creates PVs ahead of time. Developers then create PVCs that claim those PVs. This works but requires careful coordination — administrators must guess what capacity and access modes developers will need.

Dynamic provisioning solves this by delegating PV creation to a **provisioner** — a controller that watches for unbound PVCs and creates PVs on demand.

```
Developer creates PVC
          │
          ▼
Control plane: "no Available PV matches this PVC"
          │
          ▼
StorageClass provisioner invoked:
  - allocates storage in the backend (NFS, cloud disk, local path)
  - creates the PV object in Kubernetes
  - binds the new PV to the PVC
          │
          ▼
PVC transitions from Pending → Bound
Pod can now mount the PVC
```

The `StorageClass` object names the provisioner and provides parameters the provisioner uses (disk type, IOPS tier, replication zone). In kind clusters, the `rancher.io/local-path` provisioner is pre-installed and creates directories on the node's filesystem. In cloud clusters, `kubernetes.io/aws-ebs` or `ebs.csi.aws.com` creates EBS volumes.

A StorageClass can be marked as the cluster default with the annotation `storageclass.kubernetes.io/is-default-class: "true"`. When a PVC does not name a StorageClass, it uses the default. If no default exists and no StorageClass is named, the PVC is treated as static and waits for a manually created PV.

### Reclaim Policies: What Happens When a PVC Is Deleted

The reclaim policy on a PV controls what happens to the PV and its data when the PVC that claimed it is deleted.

**Retain**: The PV survives PVC deletion and transitions to Released state. The data on the underlying storage is preserved. However, the PV cannot be automatically rebound to a new PVC — even though it is Released and not Bound to anything. The reason is that the PV still holds a reference to the old PVC in its `claimRef`, and the control plane will not bind it to a new claim without that reference being cleared. An administrator must manually edit the PV (removing the `claimRef`) to return it to Available state.

**Delete**: When the PVC is deleted, Kubernetes automatically deletes the PV object and invokes the provisioner to delete the underlying storage (the disk, the directory, the cloud volume). Data is gone. This is the default for dynamically provisioned PVs created by cloud storage classes.

**Recycle** (deprecated): Kubernetes would run `rm -rf /mountpath/*` on the volume and return it to Available. This has been removed in favour of dynamic provisioning.

> **CKA Exam Tip:** The Retain policy is the exam's favourite trick. Candidates delete a PVC thinking the PV will become Available again, then wonder why a new PVC sits in Pending. The PV is Released, not Available. It requires manual administrator intervention — edit or delete the PV's `claimRef` field to return it to Available.

### volumeClaimTemplates in StatefulSets

Deployments treat all pods as interchangeable. A Deployment with three replicas would share a single PVC — which causes problems if two pods try to write to the same RWO volume on different nodes.

StatefulSets solve this with `volumeClaimTemplates`. Instead of referencing a single PVC, you provide a PVC template. For each pod in the StatefulSet, Kubernetes creates a separate PVC using the template, with the pod's ordinal appended to the name.

```
StatefulSet "db" with 2 replicas, volumeClaimTemplate name "data":

  Pod db-0  →  PVC data-db-0  →  PV (dedicated)
  Pod db-1  →  PVC data-db-1  →  PV (dedicated)

PVC naming pattern: <template-name>-<statefulset-name>-<ordinal>
```

The PVCs created by volumeClaimTemplates are **not deleted when the StatefulSet is deleted** (unless you explicitly delete them). This is intentional: if you accidentally delete a StatefulSet, the data on each pod's volume survives. The pods come back and re-bind to the same PVCs in the same order.

---

## Setup

```bash
kind create cluster --name lab04

# Verify the cluster is up
kubectl cluster-info --context kind-lab04

# Verify the default StorageClass (kind ships with local-path provisioner)
kubectl get storageclass
# NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE
# standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer

# Create a namespace for this lab
kubectl create namespace lab04
```

---

## Exercises

### Exercise 1 — emptyDir: Share a File Between an initContainer and Main Container

Use an initContainer to write a file into an emptyDir volume, then serve that file with nginx:alpine. This demonstrates the initContainer pattern and how emptyDir bridges the gap between init and main containers.

```bash
kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: init-share
spec:
  initContainers:
  - name: writer
    image: busybox:latest
    command:
    - sh
    - -c
    - |
      echo "<h1>Written by initContainer at \$(date)</h1>" > /data/index.html
      echo "File written successfully."
    volumeMounts:
    - name: shared-data
      mountPath: /data
  containers:
  - name: server
    image: nginx:alpine
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-data
      mountPath: /usr/share/nginx/html   # nginx serves from here
  volumes:
  - name: shared-data
    emptyDir: {}                          # starts empty, shared by all containers
EOF

# Watch the pod — notice "Init:0/1" while the initContainer runs
kubectl get pod -n lab04 init-share -w
# NAME         READY   STATUS     RESTARTS   AGE
# init-share   0/1     Init:0/1   0          2s
# init-share   0/1     PodInitializing   0   4s
# init-share   1/1     Running    0          6s

# The initContainer must complete successfully before the main container starts.
# If the initContainer fails, Kubernetes retries it — the main container never starts.

# Verify the file is being served by nginx
kubectl exec -n lab04 init-share -c server -- wget -qO- http://localhost/
# <h1>Written by initContainer at Mon Jun 12 ...</h1>

# Notice that the main container (server) has no write access needed —
# the initContainer did the work before the main container ever started.

# Confirm the volume is emptyDir (ephemeral — dies with the pod)
kubectl get pod -n lab04 init-share -o jsonpath='{.spec.volumes[0]}' | python3 -m json.tool
# {
#     "emptyDir": {},
#     "name": "shared-data"
# }
```

### Exercise 2 — Static PV: Create a hostPath PV and Claim It

Manually create a PersistentVolume, then create a PVC that binds to it, and write data from a pod.

```bash
# Step 1: Create the PersistentVolume (cluster-scoped, no namespace)
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolume
metadata:
  name: lab04-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain   # PV survives PVC deletion
  hostPath:
    path: /tmp/lab04-data                 # directory on the kind node
    type: DirectoryOrCreate               # create the directory if it doesn't exist
EOF

# Verify the PV is Available (no PVC has claimed it yet)
kubectl get pv lab04-pv
# NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM
# lab04-pv   1Gi        RWO            Retain           Available

# Step 2: Create a PVC that claims this PV
kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: lab04-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi   # Requesting 500Mi — PV has 1Gi, which satisfies it
  storageClassName: "" # Empty string means: only consider static PVs, skip default StorageClass
EOF

# Observe the binding — PVC and PV are now linked
kubectl get pvc -n lab04 lab04-pvc
# NAME       STATUS   VOLUME     CAPACITY   ACCESS MODES
# lab04-pvc  Bound    lab04-pv   1Gi        RWO

kubectl get pv lab04-pv
# NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM
# lab04-pv   1Gi        RWO            Retain           Bound    lab04/lab04-pvc

# Step 3: Create a pod that mounts the PVC and writes a file
kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: pv-writer
spec:
  containers:
  - name: writer
    image: busybox:latest
    command: ["sh", "-c", "echo 'hello from pod' > /storage/message.txt && sleep 3600"]
    volumeMounts:
    - name: storage
      mountPath: /storage
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: lab04-pvc
EOF

kubectl wait -n lab04 --for=condition=Ready pod/pv-writer --timeout=60s

# Verify the file was written
kubectl exec -n lab04 pv-writer -- cat /storage/message.txt
# hello from pod

# The data is on the node's /tmp/lab04-data directory — it outlives the pod
```

### Exercise 3 — Unbound PVC: Observe a PVC That Sits Pending

Create a PVC that cannot match any existing PV. Watch it sit in Pending state and read the event that explains why.

```bash
# At this point, lab04-pv is Bound to lab04-pvc (from Exercise 2).
# Create a PVC that requests more capacity than any available PV can offer.

kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: unmatched-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi   # No static PV with 100Gi exists
  storageClassName: "" # Skip dynamic provisioning — static only
EOF

# The PVC immediately shows as Pending
kubectl get pvc -n lab04 unmatched-pvc
# NAME           STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS
# unmatched-pvc  Pending                                      

# Read the event that explains why
kubectl describe pvc -n lab04 unmatched-pvc | grep -A 5 "Events:"
# Events:
#   Type    Reason         Age   From                         Message
#   ----    ------         ----  ----                         -------
#   Normal  FailedBinding  10s   persistentvolume-controller  no persistent volumes available for this claim
#                                                              and no storage class is set

# The reason: the control plane found no Available PV matching the access mode
# AND the storageClassName="" disables dynamic provisioning.
# This PVC will sit in Pending indefinitely until either:
#   (a) a matching PV is manually created, or
#   (b) the PVC is deleted and recreated with a valid StorageClass

# Notice what happens if you create a pod that references an unbound PVC
kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: waiting-pod
spec:
  containers:
  - name: app
    image: nginx:alpine
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: unmatched-pvc
EOF

kubectl get pod -n lab04 waiting-pod
# NAME          READY   STATUS    RESTARTS   AGE
# waiting-pod   0/1     Pending   0          10s

kubectl describe pod -n lab04 waiting-pod | grep -A 3 "Events:"
# Events:
#   Warning  FailedScheduling  pod/waiting-pod  0/1 nodes are available:
#            persistentvolumeclaim "unmatched-pvc" not found or not bound

# Clean up the unmatched resources
kubectl delete pod -n lab04 waiting-pod
kubectl delete pvc -n lab04 unmatched-pvc
```

### Exercise 4 — Dynamic Provisioning with a StorageClass

Use the kind cluster's built-in local-path StorageClass to dynamically provision a PV. Observe that the PV is created automatically the moment the PVC is bound.

```bash
# Inspect the default StorageClass that kind ships with
kubectl describe storageclass standard
# Name:            standard
# IsDefaultClass:  Yes
# Annotations:     storageclass.kubernetes.io/is-default-class=true
# Provisioner:     rancher.io/local-path
# ReclaimPolicy:   Delete
# VolumeBindingMode: WaitForFirstConsumer

# Notice: VolumeBindingMode is WaitForFirstConsumer — the PV is not created
# until a pod is scheduled and needs the volume. This allows the provisioner
# to create the volume on the same node as the pod.

# Create a PVC pointing to the default StorageClass (omit storageClassName to use default)
kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 256Mi
  # storageClassName not set — uses the cluster default (standard)
EOF

# With WaitForFirstConsumer, the PVC sits in Pending until a pod claims it
kubectl get pvc -n lab04 dynamic-pvc
# NAME          STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS
# dynamic-pvc   Pending                                      standard

# Create a pod that uses the PVC — this triggers provisioning
kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: dynamic-user
spec:
  containers:
  - name: app
    image: busybox:latest
    command: ["sh", "-c", "echo 'dynamically provisioned' > /data/proof.txt && sleep 3600"]
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: dynamic-pvc
EOF

kubectl wait -n lab04 --for=condition=Ready pod/dynamic-user --timeout=90s

# Now the PVC is Bound AND a PV was automatically created
kubectl get pvc -n lab04 dynamic-pvc
# NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES
# dynamic-pvc   Bound    pvc-a1b2c3d4-...                           256Mi      RWO

# The PV was created by the provisioner — you never ran kubectl apply for it
kubectl get pv
# NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS
# lab04-pv                                   1Gi        RWO            Retain           Bound
# pvc-a1b2c3d4-...                           256Mi      RWO            Delete           Bound

# Notice: the dynamic PV has ReclaimPolicy Delete — when the PVC is deleted,
# the PV and its underlying storage will also be automatically deleted.

kubectl exec -n lab04 dynamic-user -- cat /data/proof.txt
# dynamically provisioned
```

### Exercise 5 — StatefulSet with volumeClaimTemplates

Deploy a StatefulSet with two replicas and volumeClaimTemplates. Verify that each pod receives its own dedicated PVC with a predictable name.

```bash
kubectl apply -n lab04 -f - <<EOF
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: store
spec:
  serviceName: store
  replicas: 2
  selector:
    matchLabels:
      app: store
  template:
    metadata:
      labels:
        app: store
    spec:
      containers:
      - name: app
        image: busybox:latest
        command:
        - sh
        - -c
        - |
          echo "I am \$(hostname)" > /data/identity.txt
          sleep 3600
        volumeMounts:
        - name: data
          mountPath: /data
  volumeClaimTemplates:               # One PVC is created per pod
  - metadata:
      name: data                      # PVC name prefix
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 64Mi
EOF

# Watch StatefulSet pods come up in order (0 before 1)
kubectl get pods -n lab04 -l app=store -w
# NAME      READY   STATUS    RESTARTS   AGE
# store-0   0/1     Pending   0          2s
# store-0   1/1     Running   0          8s
# store-1   0/1     Pending   0          9s
# store-1   1/1     Running   0          15s

# Verify each pod got its own PVC — note the predictable naming pattern
kubectl get pvc -n lab04
# NAME          STATUS   VOLUME               CAPACITY   ACCESS MODES
# data-store-0  Bound    pvc-xxxxxxxx-...     64Mi       RWO
# data-store-1  Bound    pvc-yyyyyyyy-...     64Mi       RWO

# Pattern: <volumeClaimTemplate-name>-<statefulset-name>-<ordinal>

# Each pod wrote its identity to its own private volume
kubectl exec -n lab04 store-0 -- cat /data/identity.txt
# I am store-0

kubectl exec -n lab04 store-1 -- cat /data/identity.txt
# I am store-1

# Prove the volumes are independent: write to store-0's volume, check it is invisible to store-1
kubectl exec -n lab04 store-0 -- sh -c "echo 'store-0 secret' > /data/secret.txt"
kubectl exec -n lab04 store-1 -- cat /data/secret.txt
# cat: can't open '/data/secret.txt': No such file or directory

# Now delete the StatefulSet and observe that the PVCs survive
kubectl delete statefulset -n lab04 store
kubectl get pvc -n lab04 | grep data-store
# data-store-0  Bound    ...   64Mi   RWO
# data-store-1  Bound    ...   64Mi   RWO

# The PVCs outlive the StatefulSet — this is intentional data protection.
# Recreating the StatefulSet will rebind the same pods to the same PVCs.
```

### Exercise 6 — Retain Policy: Observe Released State and the Re-Bind Problem

Delete the PVC from Exercise 2 and observe that the PV transitions to Released — not Available. Understand why it cannot be automatically reused.

```bash
# First, delete the pod using the PVC
kubectl delete pod -n lab04 pv-writer

# Now delete the PVC
kubectl delete pvc -n lab04 lab04-pvc

# Observe the PV status — it goes to Released, not Available
kubectl get pv lab04-pv
# NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM
# lab04-pv   1Gi        RWO            Retain           Released   lab04/lab04-pvc

# The PV is Released — it remembers what PVC used to own it.
# Inspect the claimRef field that prevents rebinding
kubectl get pv lab04-pv -o jsonpath='{.spec.claimRef}' | python3 -m json.tool
# {
#     "apiVersion": "v1",
#     "kind": "PersistentVolumeClaim",
#     "name": "lab04-pvc",
#     "namespace": "lab04",
#     "resourceVersion": "...",
#     "uid": "..."
# }

# The reason it cannot be rebound: the control plane will not bind a PV that has
# a claimRef set — even if that PVC no longer exists. This is a safety mechanism
# to prevent new workloads from accidentally accessing old data.

# Try to create a new PVC that would logically match the PV
kubectl apply -n lab04 -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: new-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: ""
EOF

# The new PVC stays Pending — it cannot claim the Released PV
kubectl get pvc -n lab04 new-pvc
# NAME      STATUS    VOLUME   CAPACITY   ACCESS MODES
# new-pvc   Pending

# To make the PV Available again, an administrator must remove the claimRef.
# This is a manual operation — patch out the claimRef field:
kubectl patch pv lab04-pv --type=json \
  -p='[{"op":"remove","path":"/spec/claimRef"}]'

# Now the PV is Available again
kubectl get pv lab04-pv
# NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM
# lab04-pv   1Gi        RWO            Retain           Available

# And the new PVC binds to it
kubectl get pvc -n lab04 new-pvc
# NAME      STATUS   VOLUME     CAPACITY   ACCESS MODES
# new-pvc   Bound    lab04-pv   1Gi        RWO

# Clean up
kubectl delete pvc -n lab04 new-pvc
```

---

## Key Takeaways

- **emptyDir is ephemeral and pod-scoped.** It survives container restarts within a pod but is deleted when the pod is deleted or evicted. The initContainer pattern relies on emptyDir to pass files from init to main containers without needing persistent storage.

- **The PV/PVC binding is exclusive by capacity bucket, not by actual usage.** A 10Gi PV claimed by a PVC requesting 1Gi will not share its remaining 9Gi with anyone else. Size your static PVs carefully, or use dynamic provisioning to avoid wasted capacity.

- **ReadWriteOnce means one node, not one pod.** Multiple pods on the same node can all mount an RWO volume. The "once" refers to the node-level block device attachment, which reflects the underlying infrastructure constraint. If a pod using an RWO volume is rescheduled to a different node, the new pod will sit Pending with a "Multi-Attach error" until the old node releases the attachment.

- **A Released PV cannot be automatically rebound, even with Retain policy.** After a PVC is deleted, the PV transitions to Released and retains its `claimRef`. An administrator must explicitly remove the `claimRef` (via `kubectl patch` or `kubectl edit`) to return the PV to Available. This is the most common Retain-related mistake in both production and CKA exams.

- **Dynamic provisioning with WaitForFirstConsumer delays PV creation until pod scheduling.** This is intentional: the provisioner creates the volume on the same node where the pod will run, avoiding cross-node volume attachment. A PVC using this binding mode will appear Pending until a pod references it — this is normal, not an error.

- **StatefulSet PVCs are not deleted when the StatefulSet is deleted.** This is a data-safety feature. If you delete a StatefulSet and need to reclaim the storage, you must manually delete each PVC. Conversely, if you accidentally delete a StatefulSet, your data is safe — recreating it will rebind the same PVCs in the same ordinal order.

- **CKA exam tasks on storage commonly include:** creating a PV and PVC and verifying they bind, troubleshooting a PVC stuck in Pending (wrong access mode, capacity too large, wrong StorageClass), explaining the Released state and how to recover it, and creating a StatefulSet with volumeClaimTemplates and identifying which PVC belongs to which pod.

- **StorageClass `storageClassName: ""` is not the same as omitting `storageClassName`.** An empty string explicitly disables dynamic provisioning and tells the control plane to only look at static PVs. Omitting the field uses the cluster default StorageClass. This distinction matters when you have a default StorageClass and want to use a pre-created static PV.

---

## Cleanup

```bash
kind delete cluster --name lab04
```
