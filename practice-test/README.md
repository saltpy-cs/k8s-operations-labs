# CKA Practice Test — Cluster Operations

This test simulates the CKA exam's operations domains. All questions are hands-on: you make
changes to a live cluster and verify them with `kubectl`.

## Format

- **10 questions**, 60 points total
- **Suggested time**: 90 minutes
- You may use the official Kubernetes docs: https://kubernetes.io/docs
- You may NOT use pre-written YAML from the labs — write everything from scratch or use
  `kubectl` imperative commands, just like the real exam

## CKA Exam Tips

- The real CKA is **2 hours, ~17 questions**, minimum **66%** to pass
- You have **full cluster access** including the control plane node
- **etcd backup** and **troubleshooting** are almost always on the exam
- Troubleshooting is **30%** of the exam — the single largest domain
- Set up these aliases at the start of the real exam:
  ```bash
  alias k=kubectl
  export do="--dry-run=client -o yaml"
  source <(kubectl completion bash)
  complete -F __start_kubectl k
  ```
- Use `kubectl explain <resource>.<field>` when you forget field names — faster than docs

## Setup

Run this once before starting the test:

```bash
# From the practice-test/ directory:
kind create cluster --name cka-practice --config setup/kind-config.yaml

# Seed all pre-existing resources
kubectl apply -f setup/seed.yaml

# Verify setup is complete — all pods should be Running before you start
kubectl get pods -A | grep -v "Running\|Completed" | grep -v "^NAME"

# Identify node names — you'll need them for taint and drain questions
kubectl get nodes
```

## Scoring

| Score | Result |
|-------|--------|
| 54–60 | Pass (equivalent to ~90%) |
| 42–53 | Borderline — review weak areas |
| < 42  | More practice needed |

The real CKA pass mark is 66%. This test is harder than average to give you margin.

## Verifying your answers

Each question tells you exactly how to verify it. Run the verification command after
completing each task. Answers are in `solutions/solutions.md` — only look after you've tried.

## Cleanup

```bash
kind delete cluster --name cka-practice
```
