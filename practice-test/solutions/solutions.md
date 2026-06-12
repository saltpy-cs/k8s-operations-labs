# CKA Practice Test — Solutions

---

## Q1 — RBAC ServiceAccount and Role

### Imperative approach (fastest)

```bash
kubectl create serviceaccount deployer -n cka-rbac

kubectl create role deployer-role \
  --verb=get,list,watch \
  --resource=pods \
  --resource=deployments.apps \
  -n cka-rbac

kubectl create rolebinding deployer-binding \
  --role=deployer-role \
  --serviceaccount=cka-rbac:deployer \
  -n cka-rbac
```

### YAML approach

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: deployer
  namespace: cka-rbac
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer-role
  namespace: cka-rbac
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deployer-binding
  namespace: cka-rbac
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: deployer-role
subjects:
  - kind: ServiceAccount
    name: deployer
    namespace: cka-rbac
```

**Common mistakes:**
- Using `apiGroups: ["apps"]` for pods — pods belong to the core group (`""`).
- The `--as` flag must be the full form `system:serviceaccount:<namespace>:<name>` — omitting the namespace prefix causes the check to fail even if the binding is correct.
- Using `--resource=deployments` without the `.apps` suffix — this creates a rule with `apiGroups: [""]` for deployments, which will never match.

---

## Q2 — Node Affinity

### Imperative approach

```bash
# Label a worker node
kubectl label node <worker-node> tier=frontend

# Scale the deployment
kubectl scale deployment pinned-app -n cka-sched --replicas=3

# Edit to add affinity
kubectl edit deployment pinned-app -n cka-sched
```

### Affinity YAML block to add under spec.template.spec

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: tier
              operator: In
              values:
                - frontend
```

Or patch it:

```bash
kubectl patch deployment pinned-app -n cka-sched --patch '{
  "spec": {"template": {"spec": {"affinity": {"nodeAffinity": {
    "requiredDuringSchedulingIgnoredDuringExecution": {
      "nodeSelectorTerms": [{"matchExpressions": [{"key": "tier", "operator": "In", "values": ["frontend"]}]}]
    }
  }}}}}
}'
```

**Common mistakes:**
- Using `preferredDuringSchedulingIgnoredDuringExecution` (soft) instead of `requiredDuringSchedulingIgnoredDuringExecution` (hard). With soft affinity the pods schedule anywhere if no labeled node is available.
- Forgetting to scale to 3 replicas.
- Misspelling the label key or value in `matchExpressions`.

---

## Q3 — Taints and Tolerations

```bash
# Taint and label the worker node
kubectl taint node <worker-node> dedicated=gpu:NoSchedule
kubectl label node <worker-node> dedicated=gpu
```

### gpu-workload pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-workload
  namespace: cka-sched
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
  nodeSelector:
    dedicated: gpu
  containers:
    - name: app
      image: nginx:alpine
```

### cpu-workload pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-workload
  namespace: cka-sched
spec:
  containers:
    - name: app
      image: nginx:alpine
```

**Common mistakes:**
- Adding a toleration to `gpu-workload` but forgetting the `nodeSelector`. A toleration only means the pod *can* schedule on the tainted node — without `nodeSelector` it may land anywhere.
- Getting taint syntax wrong: it is `key=value:Effect` (colon before effect).
- Forgetting to label the node — the `nodeSelector` targets the label, not the taint.

---

## Q4 — ResourceQuota

```bash
kubectl create quota team-quota \
  --hard=requests.cpu=2,requests.memory=2Gi,limits.cpu=4,limits.memory=4Gi,pods=10 \
  -n cka-quota
```

### Compliant pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-test
  namespace: cka-quota
spec:
  containers:
    - name: app
      image: nginx:alpine
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "100m"
          memory: "128Mi"
```

**Common mistakes:**
- Using `2G` instead of `2Gi` — Kubernetes uses binary units.
- Creating a pod with no `resources` block when a quota covering CPU/memory is active — the API server will reject it with an admission error.
- Forgetting that `pods=10` counts all pods including Terminating ones.

---

## Q5 — PersistentVolume and PVC

### PersistentVolume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: data-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  hostPath:
    path: /tmp/cka-lab-data
```

### PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
  namespace: cka-storage
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: ""
```

### Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: data-writer
  namespace: cka-storage
spec:
  containers:
    - name: data-writer
      image: busybox:latest
      command: ["sh", "-c", "echo 'CKA test data' > /data/test.txt && sleep infinity"]
      volumeMounts:
        - name: data-volume
          mountPath: /data
  volumes:
    - name: data-volume
      persistentVolumeClaim:
        claimName: data-pvc
```

**Common mistakes:**
- `storageClassName` mismatch — if the PV has `storageClassName: ""` but the PVC omits the field entirely, the PVC may get assigned the cluster's default StorageClass and never bind.
- Requesting more storage in the PVC than the PV provides.
- Forgetting `persistentVolumeReclaimPolicy: Retain` on the PV.

---

## Q6 — etcd Backup

### Full backup command

```bash
docker exec cka-practice-control-plane \
  sh -c 'ETCDCTL_API=3 etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    snapshot save /tmp/etcd-backup.db'
```

### Verify

```bash
docker exec cka-practice-control-plane \
  sh -c 'ETCDCTL_API=3 etcdctl snapshot status /tmp/etcd-backup.db --write-out=table'
```

Expected output:
```
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| abc12345 |     1234 |        512 |     2.1 MB |
+----------+----------+------------+------------+
```

**Common mistakes:**
- Using `http://` instead of `https://` — etcd in kubeadm clusters always requires TLS.
- Forgetting `ETCDCTL_API=3` — without it older builds default to v2 and `snapshot save` is unavailable.
- Using the wrong certificate (`peer.crt` instead of `server.crt`).
- Saving the snapshot locally instead of inside the control-plane container.

---

## Q7 — Node Drain with PDB

```bash
# Find which node a critical-app pod is on
kubectl get pods -n cka-ops -o wide

# Drain it (replace <node-name> with the actual node name)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Verify
kubectl get nodes
kubectl get pods -n cka-ops -o wide

# Uncordon
kubectl uncordon <node-name>
kubectl get nodes
```

The PDB `minAvailable=2` means at most 1 of the 3 replicas can be unavailable at a time. Drain evicts pods one at a time, waiting for each to reschedule before evicting the next, which respects the PDB automatically.

**Common mistakes:**
- Forgetting `--ignore-daemonsets` — drain refuses to proceed if DaemonSet pods are present.
- Confusing `cordon` (marks unschedulable, does not evict) with `drain` (marks unschedulable AND evicts).
- Forgetting to uncordon — the node remains `SchedulingDisabled` indefinitely.

---

## Q8 — Troubleshoot Pending Pod

```bash
kubectl describe pod stuck-pod -n cka-broken
```

The Events section will show:
```
0/2 nodes are available: 1 node(s) had untolerated taint,
1 node(s) didn't match Pod's node affinity/selector.
```

```bash
# See what label the pod needs
kubectl get pod stuck-pod -n cka-broken -o yaml | grep -A5 nodeSelector

# Check node labels
kubectl get nodes --show-labels

# Fix: label a schedulable node
kubectl label node <worker-node> environment=production
```

The scheduler will match the pod to the node within seconds.

**Common mistakes:**
- Attempting to edit the pod spec to remove the `nodeSelector` — most pod spec fields cannot be edited in-place.
- Not reading the Events section and guessing at the cause.
- Labeling the control-plane node, which has a taint that prevents workload scheduling.

---

## Q9 — Troubleshoot CrashLoopBackOff

```bash
# Regular logs are empty because the container crashed immediately
kubectl logs -n cka-broken -l app=crashing-app

# Use --previous to read the last crashed container's logs
kubectl logs -n cka-broken -l app=crashing-app --previous
```

The previous logs show: `FATAL: bad config wrong-value`

```bash
# Fix the env var on the Deployment
kubectl set env deployment/crashing-app REQUIRED_SECRET=mysecret123 -n cka-broken

# Watch the rollout
kubectl rollout status deployment/crashing-app -n cka-broken
kubectl get pods -n cka-broken -l app=crashing-app
```

**Common mistakes:**
- Not using `--previous` — the running container logs are empty because the container crashed before writing anything.
- Trying to `kubectl edit` the pod instead of the Deployment — you must edit the Deployment to roll out new pods with the fixed env var.
- Deleting the Deployment and recreating it — the question prohibits this.

---

## Q10 — Fix Broken Service

```bash
# Inspect the service selector
kubectl describe svc backend-svc -n cka-broken
# Selector shows: app=my-backend

# Check pod labels
kubectl get pods -n cka-broken --show-labels
# Pods show: app=backend

# Fix the selector
kubectl patch svc backend-svc -n cka-broken \
  -p '{"spec":{"selector":{"app":"backend"}}}'

# Verify
kubectl get endpoints backend-svc -n cka-broken
```

**Common mistakes:**
- Editing the Deployment labels instead of fixing the Service selector — the question prohibits modifying the Deployment.
- Deleting and recreating the Service — the question prohibits this.
- Patching the wrong field — `selector` lives under `spec.selector` on a Service.
