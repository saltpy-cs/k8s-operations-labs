# Lab 05 — etcd & Cluster State

## Objectives

- Understand what etcd is and why it is the single source of truth for all Kubernetes cluster state
- Learn how the Raft consensus algorithm ensures data consistency across etcd members and why odd node counts matter
- Observe exactly what data lives inside etcd by inspecting raw keys and values
- Practice taking and verifying etcd snapshots with `etcdctl snapshot save` and `snapshot status`
- Practice restoring a cluster from an etcd snapshot on a dedicated restore cluster
- Understand how EncryptionConfiguration protects secret data at rest inside etcd

---

## Concepts

### What etcd Is and Why Kubernetes Depends on It Exclusively

etcd is a distributed key-value store built specifically for storing small amounts of critical data that must be consistent across a distributed system. Kubernetes uses etcd as its **only** persistent store — there is no secondary database, no fallback file system, no cache that survives a restart.

Every object you create with `kubectl apply` is serialized into protobuf (or JSON), then written to etcd. When the API server restarts, it re-reads everything from etcd and reconstructs its in-memory view. This means:

- If etcd data is healthy, you can rebuild the entire cluster (replace nodes, reinstall components) and full state is restored
- If etcd data is gone and you have no backup, your cluster configuration is permanently lost — workloads running on nodes keep running until they crash, but no one knows they exist anymore

What **lives** in etcd:
- All Kubernetes API objects: Pods, Deployments, ConfigMaps, Secrets, Services, Nodes, Namespaces, RBAC rules, CRDs and their instances
- Leader election leases (used by controller-manager, scheduler, and ingress controllers)
- Events (though these are short-lived and lower priority)

What does **not** live in etcd:
- Container logs (written to node disk, `/var/log/pods/`)
- Container filesystem data (managed by the container runtime)
- Metrics (stored in Prometheus or similar)
- Persistent volume data (stored on the volume backend)

The reason this distinction matters: an etcd backup does not back up your application data, only your cluster configuration. A full disaster recovery strategy needs both.

### Raft Consensus — How etcd Stays Consistent

etcd uses the **Raft** consensus algorithm to coordinate writes across a cluster of nodes. Raft requires a majority of nodes (a quorum) to agree before any write is committed. This is what gives you consistency guarantees even when nodes fail.

```
┌─────────────────────────────────────────────────────────────┐
│                   3-Node etcd Cluster                       │
│                                                             │
│   ┌──────────┐       ┌──────────┐       ┌──────────┐       │
│   │  etcd-0  │◄─────►│  etcd-1  │◄─────►│  etcd-2  │       │
│   │  LEADER  │       │FOLLOWER  │       │FOLLOWER  │       │
│   └──────────┘       └──────────┘       └──────────┘       │
│                                                             │
│   Write comes in → leader replicates to followers           │
│   Quorum = (3/2)+1 = 2 nodes must ACK before commit        │
│   One node down? Still 2 nodes = quorum ✓                   │
│   Two nodes down? Only 1 node = no quorum, writes blocked   │
└─────────────────────────────────────────────────────────────┘
```

**Quorum formula:** `floor(n/2) + 1`

| Cluster Size | Quorum Needed | Failures Tolerated |
|:---:|:---:|:---:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

Notice that going from 2 to 3 nodes increases fault tolerance from 0 to 1, but going from 3 to 4 nodes gives you no additional benefit (you still only survive 1 failure). This is why etcd clusters use **odd numbers** — even-sized clusters waste a node for zero additional resilience.

A 2-node cluster is actually **worse** than a 1-node cluster in terms of availability: both nodes must be healthy for any write to succeed. Never run a 2-node etcd cluster in production.

### etcd Topology — Co-located vs. External

In clusters created with `kubeadm` (and kind), etcd runs as a **static pod** on each control plane node. The kubelet reads manifests from `/etc/kubernetes/manifests/` and manages these pods directly, without talking to the API server. This means etcd comes up before the API server and survives API server crashes.

```
┌────────────────────────────────────────────────────────────┐
│                Control Plane Node                          │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Static Pods (kubelet managed)           │   │
│  │  ┌───────────┐  ┌──────────────┐  ┌─────────────┐  │   │
│  │  │   etcd    │  │  kube-apisvr │  │  controller │  │   │
│  │  │ :2379     │◄─┤  :6443       │  │  -manager   │  │   │
│  │  └───────────┘  └──────────────┘  └─────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                            │
│  /etc/kubernetes/manifests/etcd.yaml        (static pod)  │
│  /etc/kubernetes/pki/etcd/                  (TLS certs)   │
│  /var/lib/etcd/                             (data dir)    │
└────────────────────────────────────────────────────────────┘
```

Large production clusters (GKE, EKS managed control planes, or self-managed large installations) often run etcd on **dedicated nodes** separate from the API server. This prevents etcd and API server from competing for CPU and memory, and lets you scale them independently. For the CKA exam, assume co-located (stacked) topology.

### etcd Snapshots — What They Are and Why You Need Them

An etcd snapshot is a **point-in-time copy of the entire etcd database** — every key, every value, in a single binary file. It is not selective. You cannot snapshot just the `default` namespace or just your Deployments.

The reason snapshots are critical: etcd's Raft log is not a backup. The log is how etcd replicates live writes between members. It is bounded in size and gets compacted. If all etcd members are destroyed simultaneously (a common failure mode in a cloud environment where the control plane AZ disappears), the Raft log is gone and you need a snapshot.

**CKA exam tip:** The exam frequently includes a task like "take a backup of etcd to /opt/backup/etcd.db". This is always done with `etcdctl snapshot save`. You must provide the endpoint, CA cert, client cert, and client key — forgetting any one of these causes an authentication error.

### Restore Process Overview

Restoring etcd is more involved than taking a snapshot:

```
1. Stop the API server (and ideally other control plane components)
   └── In kubeadm clusters: move static pod manifests out of /etc/kubernetes/manifests/

2. Run: etcdctl snapshot restore <snapshot-file> --data-dir <new-data-dir>
   └── This creates a NEW etcd data directory from the snapshot

3. Update /etc/kubernetes/manifests/etcd.yaml to point to the new data dir
   └── hostPath volume for etcd data must match

4. Move static pod manifests back — kubelet restarts etcd and then apiserver

5. Verify: kubectl get nodes comes back healthy
```

The reason you stop the API server first is to prevent it from writing new state to etcd while you are replacing the data directory. Any writes that occur during restore will be lost.

### Encryption at Rest

By default, Secrets stored in etcd are base64-encoded but **not encrypted**. Anyone with direct etcd access can read every Secret in the cluster. This is a significant security gap.

Kubernetes supports encrypting specific resource types before they are written to etcd using an `EncryptionConfiguration` manifest. The API server reads this configuration and wraps values with a chosen encryption provider before the write occurs.

```
                      API Server
kubectl create secret
        │
        ▼
  Serialize to JSON/protobuf
        │
        ▼
  Apply EncryptionConfiguration     ◄── AES-GCM or AES-CBC encryption
        │
        ▼
  Write encrypted bytes to etcd
        │
        ▼
  etcd stores: k8s:enc:aescbc:v1:key1:<ciphertext>
```

Providers in order of preference:
- `aescbc` — AES-CBC with PKCS7 padding, widely supported, not FIPS
- `aesgcm` — AES-GCM, faster and authenticated, key rotation is more complex
- `secretbox` — XSalsa20 and Poly1305, strong but less common
- `identity` — no encryption (plaintext), used as a fallback

**CKA exam tip:** The exam may ask you to configure encryption at rest. The key steps are: create the `EncryptionConfiguration` file, pass `--encryption-provider-config` to the API server (via the static pod manifest), then run `kubectl get secrets -A -o json | kubectl replace -f -` to re-encrypt all existing secrets with the new key.

---

## Setup

```bash
# Create the main lab cluster
kind create cluster --name lab05

# Verify the cluster is up
kubectl cluster-info --context kind-lab05

# Confirm etcd is running as a static pod
kubectl get pods -n kube-system | grep etcd
# Expected output:
# etcd-lab05-control-plane   1/1   Running   0   60s

# Install etcdctl on your local machine (macOS)
brew install etcd
# Or via direct binary download:
# ETCD_VER=v3.5.12
# curl -L https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz | tar xz
# sudo mv etcd-${ETCD_VER}-linux-amd64/etcdctl /usr/local/bin/

# Verify etcdctl is available
etcdctl version
# Expected:
# etcdctl version: 3.5.x
# API version: 3.5

# Create a few test resources we will observe in etcd
kubectl create namespace lab05-demo
kubectl create configmap app-config --from-literal=env=production --from-literal=region=eu-west -n lab05-demo
kubectl create secret generic db-creds --from-literal=password=supersecret123 --from-literal=user=admin -n lab05-demo
kubectl run web --image=nginx:alpine -n lab05-demo
```

---

## Exercises

### Exercise 1 — Inspect the etcd Static Pod and Its Configuration

etcd runs as a static pod on the kind control plane node. Before using `etcdctl`, you need to understand how etcd is configured — what flags it runs with, where it stores data, and which certificates it uses.

```bash
# Get the full etcd pod spec — this is the static pod manifest rendered as a live object
kubectl get pod -n kube-system etcd-lab05-control-plane -o yaml

# Focus on the command section to see all etcd flags
kubectl get pod -n kube-system etcd-lab05-control-plane -o jsonpath='{.spec.containers[0].command}' | tr ',' '\n'
# Expected output (key flags):
# etcd
# --advertise-client-urls=https://172.18.0.2:2379
# --cert-file=/etc/kubernetes/pki/etcd/server.crt
# --client-cert-auth=true
# --data-dir=/var/lib/etcd           ← where etcd stores all data on disk
# --initial-cluster=lab05-control-plane=https://172.18.0.2:2380
# --key-file=/etc/kubernetes/pki/etcd/server.key
# --listen-client-urls=https://127.0.0.1:2379,https://172.18.0.2:2379
# --listen-peer-urls=https://172.18.0.2:2380   ← peer port, not client port
# --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt

# Docker exec into the control plane node to look at the actual data directory
docker exec -it lab05-control-plane ls /var/lib/etcd/member/
# Expected:
# snap  wal
# snap/ contains snapshots etcd takes internally
# wal/  contains the write-ahead log for Raft

# Look at the etcd TLS certificate directory
docker exec -it lab05-control-plane ls /etc/kubernetes/pki/etcd/
# Expected:
# ca.crt  ca.key  healthcheck-client.crt  healthcheck-client.key
# peer.crt  peer.key  server.crt  server.key

# Notice that etcd has its OWN CA separate from the main Kubernetes CA
# /etc/kubernetes/pki/etcd/ca.crt is NOT the same as /etc/kubernetes/pki/ca.crt
# The etcd CA only signs etcd client and peer certificates

# Look at the static pod manifest file on disk
docker exec -it lab05-control-plane cat /etc/kubernetes/manifests/etcd.yaml
```

### Exercise 2 — List All Keys in etcd

Every Kubernetes object is stored under a predictable path in etcd. Understanding the key structure helps you reason about what data is at risk and what a snapshot contains.

```bash
# All etcdctl commands must be run inside the control plane container
# because port 2379 is only accessible from inside the node (127.0.0.1)
# Define a helper alias to avoid repeating the long flags
docker exec -it lab05-control-plane bash

# Inside the container, set up the etcdctl environment
export ETCDCTL_API=3
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key

# Verify connectivity and cluster health
etcdctl endpoint health
# Expected:
# https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 1.2ms

etcdctl endpoint status --write-out=table
# Expected:
# ENDPOINT              ID        VERSION   DB SIZE   IS LEADER   IS LEARNER   RAFT TERM   RAFT INDEX
# https://127.0.0.1:2379  abcdef12  3.5.x     5.2 MB    true        false        3           1842

# List all keys with prefix / — this shows everything in the cluster
etcdctl get / --prefix --keys-only
# Expected (abbreviated):
# /registry/apiextensions.k8s.io/customresourcedefinitions/...
# /registry/clusterrolebindings/cluster-admin
# /registry/clusterroles/admin
# /registry/configmaps/lab05-demo/app-config       ← our configmap
# /registry/deployments/kube-system/coredns
# /registry/namespaces/lab05-demo                  ← our namespace
# /registry/pods/lab05-demo/web                    ← our pod
# /registry/secrets/lab05-demo/db-creds            ← our secret
# /registry/services/endpoints/...
# /registry/leases/kube-system/kube-controller-manager   ← leader election

# The path format is: /registry/<group-or-resource>/<namespace>/<name>
# Resources without namespace (cluster-scoped) go: /registry/<resource>/<name>

# Count total keys to see the full scope
etcdctl get / --prefix --keys-only | grep -c .
# Expected: ~150-250 keys in a fresh kind cluster

# Read a specific key — let's look at our configmap
etcdctl get /registry/configmaps/lab05-demo/app-config
# Output is binary protobuf but you can see the values in plaintext: "production", "eu-west"

# Read the secret — notice it is also readable (base64 but visible)
etcdctl get /registry/secrets/lab05-demo/db-creds
# You can see "supersecret123" in the output — this is why encryption at rest matters

# Look at a leader election lease
etcdctl get /registry/leases/kube-system/kube-controller-manager
# This contains the holder identity (which control plane node owns the lease)
# and the acquire/renew timestamps

# Exit the container
exit
```

### Exercise 3 — Take an etcd Snapshot

Taking a snapshot is the most critical etcd operation for disaster recovery. The CKA exam reliably tests this.

```bash
# Create a directory on the host to store the snapshot
mkdir -p /tmp/etcd-backups

# Run etcdctl snapshot save from inside the control plane node
# We write the snapshot to a path that we can access from both inside and outside
docker exec -it lab05-control-plane bash -c "
  ETCDCTL_API=3 etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    snapshot save /tmp/etcd-snapshot-$(date +%Y%m%d-%H%M%S).db
"
# Expected:
# {"level":"info","ts":...,"caller":"snapshot/v3_snapshot.go:68","msg":"created temporary db file","path":"/tmp/etcd-snapshot-20260612-103045.db.part"}
# Snapshot saved at /tmp/etcd-snapshot-20260612-103045.db

# Copy the snapshot out of the container to the host
docker cp lab05-control-plane:/tmp/etcd-snapshot-20260612-103045.db /tmp/etcd-backups/etcd-snapshot.db

# Verify the file exists and has a reasonable size
ls -lh /tmp/etcd-backups/etcd-snapshot.db
# Expected: a few MB for a fresh cluster, larger for a cluster with many objects

# CKA exam tip: The exam grader will check that the file exists at the path you specified.
# Always double-check you used the path from the question, not a path you made up.
```

### Exercise 4 — Verify the Snapshot with etcdctl snapshot status

After taking a snapshot, always verify it. A corrupt snapshot is useless — and you will not know until you try to restore from it at the worst possible moment.

```bash
# Copy the snapshot into the container so we can use etcdctl to verify it
docker cp /tmp/etcd-backups/etcd-snapshot.db lab05-control-plane:/tmp/etcd-snapshot.db

# Run snapshot status to inspect the snapshot contents
docker exec -it lab05-control-plane bash -c "
  ETCDCTL_API=3 etcdctl snapshot status /tmp/etcd-snapshot.db --write-out=table
"
# Expected output:
# +----------+----------+------------+------------+
# |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
# +----------+----------+------------+------------+
# | 8d4c231a |     1842 |        256 |     5.2 MB |
# +----------+----------+------------+------------+

# HASH:       checksum of the snapshot data — will detect corruption
# REVISION:   the etcd revision number when snapshot was taken
#             (increments with every write — useful for auditing)
# TOTAL KEYS: how many keys were in etcd at snapshot time
# TOTAL SIZE: raw database size

# This command does NOT require the TLS flags — it reads a local file, not the live cluster
# The reason: snapshot status just parses the file format, no network connection needed

# Create a few more objects, then take a second snapshot and compare revision numbers
kubectl create configmap post-backup --from-literal=note=this-was-after-backup -n lab05-demo

docker exec -it lab05-control-plane bash -c "
  ETCDCTL_API=3 etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    snapshot save /tmp/etcd-snapshot-2.db && \
  ETCDCTL_API=3 etcdctl snapshot status /tmp/etcd-snapshot-2.db --write-out=table
"
# Notice the REVISION number is higher in the second snapshot
# This means if you restore from snapshot 1, the post-backup configmap will not exist
# The snapshot is a strict point-in-time copy
```

### Exercise 5 — Restore from Snapshot on a Dedicated Cluster

Restoring etcd is a disruptive operation. We simulate it on a fresh cluster so we do not destroy our main lab05 cluster.

```bash
# Create a dedicated restore cluster
kind create cluster --name lab05-restore

# Verify it is up
kubectl get nodes --context kind-lab05-restore
# Expected: lab05-restore-control-plane   Ready   ...

# Copy our snapshot into the restore cluster's control plane node
docker cp /tmp/etcd-backups/etcd-snapshot.db lab05-restore-control-plane:/tmp/etcd-snapshot.db

# Verify the snapshot is present
docker exec lab05-restore-control-plane ls -lh /tmp/etcd-snapshot.db

# --- Step 1: Stop the API server by moving its static pod manifest ---
docker exec lab05-restore-control-plane bash -c "
  mkdir -p /tmp/manifests-backup &&
  mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/manifests-backup/ &&
  mv /etc/kubernetes/manifests/kube-controller-manager.yaml /tmp/manifests-backup/ &&
  mv /etc/kubernetes/manifests/kube-scheduler.yaml /tmp/manifests-backup/
"
# The kubelet will detect the manifests are gone and stop those containers
# This prevents the API server from writing to etcd while we replace the data

# Wait a few seconds for the containers to stop
sleep 5

# Verify the API server container is gone
docker exec lab05-restore-control-plane bash -c "
  crictl ps 2>/dev/null | grep apiserver || echo 'apiserver stopped'
"

# --- Step 2: Run the restore ---
# snapshot restore creates a NEW data directory from the snapshot
# We use a different path (/var/lib/etcd-restore) to avoid clobbering the live data
docker exec lab05-restore-control-plane bash -c "
  ETCDCTL_API=3 etcdctl snapshot restore /tmp/etcd-snapshot.db \
    --data-dir=/var/lib/etcd-restore \
    --name=lab05-restore-control-plane \
    --initial-cluster=lab05-restore-control-plane=https://127.0.0.1:2380 \
    --initial-cluster-token=etcd-cluster-restored \
    --initial-advertise-peer-urls=https://127.0.0.1:2380
"
# Expected:
# {"level":"info","ts":...,"msg":"restoring snapshot","path":"/tmp/etcd-snapshot.db"}
# {"level":"info","ts":...,"msg":"restored snapshot","path":"/tmp/etcd-snapshot.db","dir":"/var/lib/etcd-restore"}

# The --initial-cluster-token must be DIFFERENT from the original cluster
# The reason: prevents the restored node from accidentally joining the original cluster
# if they are ever on the same network

# --- Step 3: Update the etcd static pod manifest to use the new data dir ---
docker exec lab05-restore-control-plane bash -c "
  sed -i 's|/var/lib/etcd|/var/lib/etcd-restore|g' /etc/kubernetes/manifests/etcd.yaml
"

# Also update the hostPath volume definition in the manifest
docker exec lab05-restore-control-plane grep -A2 'etcd' /etc/kubernetes/manifests/etcd.yaml | grep path
# Confirm it now shows /var/lib/etcd-restore

# --- Step 4: Restore the other control plane manifests ---
docker exec lab05-restore-control-plane bash -c "
  mv /tmp/manifests-backup/kube-apiserver.yaml /etc/kubernetes/manifests/ &&
  mv /tmp/manifests-backup/kube-controller-manager.yaml /etc/kubernetes/manifests/ &&
  mv /tmp/manifests-backup/kube-scheduler.yaml /etc/kubernetes/manifests/
"

# --- Step 5: Wait for the cluster to come back ---
echo "Waiting for API server to restart..."
until kubectl get nodes --context kind-lab05-restore 2>/dev/null; do
  echo "  still waiting..."
  sleep 5
done

# Verify the restored state — objects from the snapshot should be present
kubectl get namespaces --context kind-lab05-restore | grep lab05-demo
# Expected: lab05-demo   Active   ...  (it was in the snapshot)

kubectl get configmap -n lab05-demo --context kind-lab05-restore
# Expected: app-config and post-backup appear if the second snapshot was used
# Expected: only app-config if the first snapshot was used

# Notice: post-backup configmap is ABSENT if you restored from snapshot 1
# This demonstrates that restore is a rollback — any changes after the snapshot are lost
kubectl get configmap post-backup -n lab05-demo --context kind-lab05-restore 2>&1
# Expected: Error from server (NotFound): configmaps "post-backup" not found
```

### Exercise 6 — Inspect etcd Encryption at Rest

Without encryption at rest, anyone who can read etcd data (via a backup file, direct access to the node, or a compromised etcdctl endpoint) can read all Secrets in plaintext. This exercise shows you how to configure and verify encryption.

```bash
# First confirm that secrets are currently NOT encrypted
# We already saw this in Exercise 2, but let's make it explicit

docker exec -it lab05-control-plane bash -c "
  ETCDCTL_API=3 etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    get /registry/secrets/lab05-demo/db-creds | strings | grep -E 'password|supersecret|admin'
"
# Expected: you can see "supersecret123" and "admin" in the output
# This means secrets are stored as base64 (readable), not encrypted

# --- Step 1: Create an EncryptionConfiguration file ---
# Generate a 32-byte random key and base64-encode it
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)
echo "Generated key: $ENCRYPTION_KEY"

# Write the EncryptionConfiguration to the control plane node
docker exec lab05-control-plane bash -c "cat > /etc/kubernetes/enc/encryption-config.yaml << EOF
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets                        # only encrypt Secrets
    providers:
      - aescbc:                        # AES-CBC encryption
          keys:
            - name: key1               # key name for rotation tracking
              secret: ${ENCRYPTION_KEY}
      - identity: {}                   # fallback: read unencrypted secrets
                                       # identity MUST be last, never first
EOF
mkdir -p /etc/kubernetes/enc
mv /etc/kubernetes/enc/encryption-config.yaml /etc/kubernetes/enc/"
"

# Verify the file was written
docker exec lab05-control-plane cat /etc/kubernetes/enc/encryption-config.yaml

# --- Step 2: Update the API server manifest to use the EncryptionConfiguration ---
# Back up the manifest first
docker exec lab05-control-plane cp \
  /etc/kubernetes/manifests/kube-apiserver.yaml \
  /tmp/kube-apiserver-backup.yaml

# Add the encryption flag to the API server command args
# In a real cluster you would edit the file carefully; here we use sed for brevity
docker exec lab05-control-plane bash -c "
  sed -i '/- kube-apiserver/a\    - --encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml' \
    /etc/kubernetes/manifests/kube-apiserver.yaml
"

# Also add the hostPath mount for the encryption config directory
# (In a real exam you would use a text editor to add the volume and volumeMount)
# For this lab, verify the flag is present:
docker exec lab05-control-plane grep encryption /etc/kubernetes/manifests/kube-apiserver.yaml

# Wait for the API server to restart with the new config
echo "Waiting for API server to restart with encryption config..."
until kubectl get secrets -n lab05-demo --context kind-lab05 2>/dev/null; do
  sleep 3
  echo "  still restarting..."
done

# --- Step 3: Re-encrypt existing secrets ---
# The EncryptionConfiguration only encrypts secrets written AFTER it was applied
# Existing secrets remain unencrypted until they are re-written
# Force a re-write of all secrets:
kubectl get secrets -A --context kind-lab05 -o json | \
  kubectl replace --context kind-lab05 -f -
# Expected: secret/db-creds replaced, secret/default-token-... replaced, etc.

# --- Step 4: Verify the secret is now encrypted in etcd ---
docker exec -it lab05-control-plane bash -c "
  ETCDCTL_API=3 etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    get /registry/secrets/lab05-demo/db-creds | hexdump -C | head -3
"
# Expected: the value now starts with: k8s:enc:aescbc:v1:key1:
# followed by unreadable ciphertext — "supersecret123" is no longer visible

# Verify the secret is still readable through the API (decrypted on the way out)
kubectl get secret db-creds -n lab05-demo --context kind-lab05 \
  -o jsonpath='{.data.password}' | base64 -d
# Expected: supersecret123
# The API server transparently decrypts on read — apps are not affected

# --- Exam tip ---
# On the CKA exam, the key steps are:
# 1. Create the EncryptionConfiguration YAML at the correct path
# 2. Add --encryption-provider-config=<path> to /etc/kubernetes/manifests/kube-apiserver.yaml
# 3. If the question asks to encrypt existing secrets: kubectl get secrets -A -o json | kubectl replace -f -
# 4. Verify with etcdctl get ... | hexdump or strings
```

---

## Key Takeaways

- etcd is the **only** persistent store in Kubernetes — if it is gone with no backup, the cluster configuration is permanently lost. Application data (volumes, logs) is stored elsewhere and is not affected by etcd loss.

- **Quorum = floor(n/2) + 1**. A 3-node cluster tolerates 1 failure; a 5-node cluster tolerates 2. Never run a 2-node cluster — it tolerates zero failures and is strictly worse than a single node.

- In kubeadm and kind clusters, etcd runs as a **static pod** managed directly by the kubelet. You can always find its configuration at `/etc/kubernetes/manifests/etcd.yaml` and its certs at `/etc/kubernetes/pki/etcd/`.

- An etcd snapshot captures **all cluster state** at a single point in time. There is no selective backup. Anything written after the snapshot was taken will be lost on restore.

- The `etcdctl` command requires four TLS parameters every time: `--endpoints`, `--cacert`, `--cert`, `--key`. On the CKA exam, these values are always in `/etc/kubernetes/pki/etcd/`. Forgetting any one causes "context deadline exceeded" or authentication errors.

- **Restore order matters**: stop the API server before replacing the etcd data directory, then restart etcd, then restart the API server. Skipping the shutdown step risks data corruption if the API server writes during the restore.

- Secrets in etcd are **base64-encoded but not encrypted by default**. Without an `EncryptionConfiguration`, any etcd snapshot or direct node access exposes all Secrets in the cluster. Encryption at rest is a security baseline, not an advanced feature.

- After configuring encryption at rest, you must **re-write all existing secrets** with `kubectl get secrets -A -o json | kubectl replace -f -`. The API server only encrypts secrets on write — existing records remain unencrypted until touched.

---

## Cleanup

```bash
# Delete both clusters created in this lab
kind delete cluster --name lab05
kind delete cluster --name lab05-restore

# Remove local snapshot files
rm -rf /tmp/etcd-backups/

# Verify both clusters are gone
kind get clusters
# Expected: (no output — or only other clusters you created separately)
```