# CKA Practice Test — Cluster Operations
# 10 Questions | 60 Points | 90 Minutes

Start the timer only after setup is complete and all pods show Running.

---

## Q1 — RBAC ServiceAccount and Role (6 pts)

**Namespace:** `cka-rbac`

Create a ServiceAccount named `deployer`. Create a Role named `deployer-role` that allows `get`, `list`, `watch` on both `deployments` (apiGroup: `apps`) and `pods` (core group). Create a RoleBinding named `deployer-binding` that grants the role to the `deployer` ServiceAccount.

**Verify:**
```bash
kubectl auth can-i list pods -n cka-rbac --as=system:serviceaccount:cka-rbac:deployer
# expected: yes

kubectl auth can-i create deployments -n cka-rbac --as=system:serviceaccount:cka-rbac:deployer
# expected: no
```

---

## Q2 — Node Affinity (4 pts)

**Namespace:** `cka-sched`

A Deployment named `pinned-app` already exists with 0 replicas and image `nginx:alpine`. Label one of the worker nodes with `tier=frontend`. Scale `pinned-app` to 3 replicas and add **required** node affinity so all pods only schedule on nodes labeled `tier=frontend`. Do not modify the image or any other existing Deployment settings.

**Verify:**
```bash
kubectl get pods -n cka-sched -o wide
# all 3 pods must show the labelled node name in the NODE column
```

---

## Q3 — Taints and Tolerations (6 pts)

**Namespace:** `cka-sched`

Taint the first worker node with key `dedicated`, value `gpu`, effect `NoSchedule`. Label that same node with `dedicated=gpu`. Create a pod named `gpu-workload` in `cka-sched` that **tolerates** this taint and uses a `nodeSelector` targeting `dedicated=gpu`. Then create a second pod `cpu-workload` with image `nginx:alpine` and **no** toleration.

**Verify:**
```bash
kubectl get pod gpu-workload -n cka-sched -o wide
# NODE column must show the tainted node

kubectl get pod cpu-workload -n cka-sched -o wide
# NODE column must NOT show the tainted node
```

---

## Q4 — ResourceQuota (6 pts)

**Namespace:** `cka-quota`

Create a ResourceQuota named `team-quota` that enforces: `requests.cpu=2`, `requests.memory=2Gi`, `limits.cpu=4`, `limits.memory=4Gi`, `pods=10`. Then create a pod named `quota-test` with resource requests `100m` CPU and `128Mi` memory, and limits `100m` CPU and `128Mi` memory. The pod must fit within the quota and reach Running state.

**Verify:**
```bash
kubectl describe resourcequota team-quota -n cka-quota
# Used row must show values greater than 0 for cpu and memory

kubectl get pod -n cka-quota
# quota-test must show STATUS Running
```

---

## Q5 — PersistentVolume and PVC (6 pts)

**Namespace:** `cka-storage`

Create a PersistentVolume named `data-pv` using `hostPath` at `/tmp/cka-lab-data`, capacity `1Gi`, access mode `ReadWriteOnce`, reclaim policy `Retain`, and an empty `storageClassName`. Create a PersistentVolumeClaim named `data-pvc` in `cka-storage` that requests `1Gi` `ReadWriteOnce` with an empty `storageClassName`. Create a pod named `data-writer` in `cka-storage` that mounts `data-pvc` at `/data` and runs `busybox:latest` with the command:

```
sh -c "echo 'CKA test data' > /data/test.txt && sleep infinity"
```

**Verify:**
```bash
kubectl get pvc data-pvc -n cka-storage
# STATUS must be Bound

kubectl exec -n cka-storage data-writer -- cat /data/test.txt
# must print: CKA test data
```

---

## Q6 — etcd Backup (8 pts)

The cluster runs a single-node control plane (the `kind` control-plane node). Take a snapshot of etcd and save it to `/tmp/etcd-backup.db` **on the control-plane node**. Then verify the snapshot is valid.

> Hint: `etcdctl` needs `--endpoints`, `--cacert`, `--cert`, and `--key`. Certificates live in `/etc/kubernetes/pki/etcd/` on the control-plane node. The control-plane container is named `cka-practice-control-plane`.

**Verify:**
```bash
docker exec cka-practice-control-plane \
  sh -c 'ETCDCTL_API=3 etcdctl snapshot status /tmp/etcd-backup.db --write-out=table'
# must show a valid hash and a non-zero revision value
```

---

## Q7 — Node Drain with PDB (6 pts)

**Namespace:** `cka-ops`

A Deployment `critical-app` (3 replicas) and a PodDisruptionBudget `critical-pdb` (`minAvailable=2`) already exist. Identify which worker node one of the `critical-app` pods runs on. Drain that node gracefully, ignoring DaemonSets. After draining, verify the node is `SchedulingDisabled` and all `critical-app` pods are `Running` on other nodes. Finally, uncordon the node.

**Verify:**
```bash
kubectl get nodes
# drained node shows SchedulingDisabled

kubectl get pods -n cka-ops -o wide
# all pods show STATUS Running and none are on the drained node

kubectl get nodes
# all nodes show Ready after uncordon
```

---

## Q8 — Troubleshoot Pending Pod (6 pts)

**Namespace:** `cka-broken`

A pod named `stuck-pod` is stuck in `Pending` state. Diagnose the root cause using `kubectl describe`. Fix the root cause **without deleting or modifying the pod spec**. The pod should reach `Running`.

> Hint: read the `Events` section in `kubectl describe pod stuck-pod -n cka-broken` carefully.

**Verify:**
```bash
kubectl get pod stuck-pod -n cka-broken
# STATUS must be Running
```

---

## Q9 — Troubleshoot CrashLoopBackOff (6 pts)

**Namespace:** `cka-broken`

A Deployment named `crashing-app` has pods stuck in `CrashLoopBackOff`. Diagnose the problem by reading the **previous** container logs. Fix the root cause so pods reach `Running` state. Do not delete or recreate the Deployment — patch it in place.

> Hint: use `--previous` to read logs from the last crashed container.

**Verify:**
```bash
kubectl get pods -n cka-broken -l app=crashing-app
# all pods must show STATUS Running
```

---

## Q10 — Fix Broken Service (6 pts)

**Namespace:** `cka-broken`

A Deployment named `backend` has 2 `Running` pods with label `app=backend`. A Service named `backend-svc` exists but shows 0 endpoints — traffic cannot reach the pods. Fix the Service so it correctly selects the `backend` pods. Do not modify the Deployment and do not delete the Service.

**Verify:**
```bash
kubectl get endpoints backend-svc -n cka-broken
# must show 2 endpoint IPs (not <none>)

kubectl run test-pod --rm -it --image=nicolaka/netshoot -n cka-broken \
  -- curl -s http://backend-svc
# must return: backend-ok
```

---

## Scoring

| Q | Topic | Points possible | Points scored |
|---|-------|-----------------|---------------|
| 1 | RBAC ServiceAccount and Role | 6 | |
| 2 | Node Affinity | 4 | |
| 3 | Taints and Tolerations | 6 | |
| 4 | ResourceQuota | 6 | |
| 5 | PersistentVolume and PVC | 6 | |
| 6 | etcd Backup | 8 | |
| 7 | Node Drain with PDB | 6 | |
| 8 | Troubleshoot Pending Pod | 6 | |
| 9 | Troubleshoot CrashLoopBackOff | 6 | |
| 10 | Fix Broken Service | 6 | |
| **Total** | | **60** | |
