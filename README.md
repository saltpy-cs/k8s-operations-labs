# Kubernetes Operations Labs

A progressive series of 10 hands-on labs covering Kubernetes operations from RBAC and scheduling
through etcd, node management, and cluster upgrades. Labs 01-07 align with CKA exam objectives.
Labs 08-10 go deeper into advanced scheduling, cluster upgrades, and the operator pattern.

## Prerequisites

Install these tools before starting:

```bash
# kind — local Kubernetes clusters via Docker
brew install kind

# kubectl — Kubernetes CLI
brew install kubectl

# helm — Kubernetes package manager (used in lab 10)
brew install helm

# k9s — terminal UI for Kubernetes (optional but excellent)
brew install k9s

# etcd — includes etcdctl (used in lab 05)
brew install etcd
```

Docker Desktop (or equivalent) must be running.

## Lab Overview

| Lab | Topic | Cluster Setup |
|-----|-------|--------------|
| [01 - RBAC](lab-01-rbac/README.md) | Roles, ClusterRoles, RoleBindings, service accounts, token projection | Default kind |
| [02 - Scheduling](lab-02-scheduling/README.md) | nodeSelector, node affinity, taints/tolerations, pod affinity | Default kind (multi-node) |
| [03 - Resource Management](lab-03-resource-management/README.md) | Requests/limits, QoS classes, LimitRange, ResourceQuota | Default kind |
| [04 - Storage](lab-04-storage/README.md) | PV/PVC lifecycle, access modes, StorageClasses, dynamic provisioning | Default kind |
| [05 - etcd](lab-05-etcd/README.md) | Architecture, Raft consensus, snapshot backup/restore, encryption at rest | Default kind |
| [06 - Node Lifecycle](lab-06-node-lifecycle/README.md) | Cordon, drain, PodDisruptionBudgets, node conditions, NotReady | Default kind (multi-node) |
| [07 - Troubleshooting](lab-07-troubleshooting/README.md) | Pending/CrashLoop/OOMKill pods, broken services, node NotReady, static pods | Default kind |
| [08 - Advanced Scheduling](lab-08-advanced-scheduling/README.md) | PriorityClass, preemption, PDB, TopologySpreadConstraints | Default kind |
| [09 - Cluster Upgrades](lab-09-cluster-upgrades/README.md) | kubeadm upgrade workflow, version skew, node upgrade order | kind |
| [10 - Operators & CRDs](lab-10-operators/README.md) | CRD, operator pattern, cert-manager, reconciliation loop | Default kind |

## How to Work Through the Labs

Each lab is self-contained. Follow the labs in order — later labs build on concepts introduced
earlier but each creates its own cluster so you can do them independently once you understand
the prerequisites.

Each lab README has:
- **Objectives** — what you will understand and practice
- **Concepts** — the theory you need to understand what you're doing and why
- **Setup** — cluster and tooling setup for this lab
- **Exercises** — step-by-step hands-on tasks with exact commands
- **Key Takeaways** — what to remember for CKA and real-world use
- **Cleanup** — how to tear down when done

## CKA Exam Relevance

The CKA exam domain weights:

| Domain | Weight | Primary labs |
|--------|--------|-------------|
| Cluster Architecture, Installation & Configuration | 25% | 05, 09 |
| Workloads & Scheduling | 15% | 02, 03, 08 |
| Services & Networking | 20% | (see k8s-networking-labs) |
| Storage | 10% | 04 |
| Troubleshooting | 30% | 07 |

RBAC (lab 01) and node lifecycle (lab 06) appear across multiple domains. Troubleshooting
at 30% is the single largest domain — lab 07 covers this directly but every other lab builds
the diagnostic instincts you need.

Labs 08-10 are not directly tested but build the mental model that makes production Kubernetes
predictable rather than mysterious.
