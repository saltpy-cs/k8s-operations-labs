# Lab 10 — Operators & Custom Resources (Beyond CKA)

## Objectives

- Understand what a Custom Resource Definition (CRD) is and how it extends the Kubernetes API
- Distinguish between a CRD (the schema) and a CR (an instance of that schema)
- Observe the operator pattern: a controller watching custom resources and reconciling to desired state
- Install cert-manager as a production operator and create a Certificate resource end to end
- Understand how finalizers prevent premature deletion and enable cleanup logic
- Learn about admission webhooks as a related extension mechanism

## Concepts

### The Kubernetes API is extensible

When you create a Pod, a Deployment, or a Service, you are sending a JSON document to the
Kubernetes API server, which validates it against a known schema and persists it to etcd.
That schema is built into the API server binary — but it does not have to be.

A **Custom Resource Definition (CRD)** is a Kubernetes resource that registers a new schema
with the API server. Once registered, you can create instances of your new type and they are
stored, versioned, listed, watched, and garbage-collected just like built-in resources. The
API server gains a new URL path, e.g. `/apis/webapp.example.com/v1/namespaces/default/webapps`.

The reason this matters: you can model your application's operational concepts directly as
Kubernetes API objects. A database cluster, a TLS certificate, a backup schedule — these
all become first-class citizens that `kubectl` understands, that RBAC can protect, and that
controllers can act on.

### CRD vs CR — the schema vs the instance

Think of it exactly like a class and an object in object-oriented programming:

```
CRD: WebApp (the class/schema)
  → defines fields: replicas, image, domain
  → registered once per cluster

CR: my-frontend (an instance of WebApp)
  → has replicas: 3, image: nginx:alpine, domain: example.com
  → can have many instances
```

The CRD is registered by a platform team or operator installation. Developers (or CI pipelines)
then create CR instances. The distinction matters for RBAC: you can give developers write access
to `webapps` CRs while restricting write access to the CRD itself.

### The operator pattern

A plain CRD with no controller is an inert data store — the API server accepts the resource
but nothing acts on it. The **operator pattern** pairs a CRD with a custom controller:

```
  Developer creates CR
       |
       v
  API Server stores CR in etcd
       |
       v
  Controller watches for CR events (create/update/delete)
       |
       v
  Controller reconciles actual state → desired state
  (creates Deployments, Services, Secrets, etc.)
       |
       v
  Controller updates CR status with current state
```

This is how built-in controllers work — the Deployment controller watches Deployment objects
and creates ReplicaSets. Operators use the exact same mechanism for custom workflows.

The name "operator" comes from the idea of encoding operational knowledge into software:
a database operator knows how to provision, scale, backup, and recover a database the same
way a human operator would — but it runs as a loop inside the cluster.

### Reconciliation is idempotent

The most important design principle for controllers is **idempotency**: running the reconcile
function 10 times in a row should produce the same result as running it once. The controller
does not respond to events by thinking "I just saw a create event, I should create a Service".
Instead, it thinks "given the desired state in the CR and the actual state in the cluster,
what is the diff, and what do I need to create/update/delete to close that gap?"

This means controllers are resilient. If the controller crashes halfway through reconciliation,
it restarts and runs again from the top. The cluster converges to the correct state without
any need for a journal or transaction log.

### Finalizers: cooperative deletion

Kubernetes deletes resources immediately when you run `kubectl delete` — unless the resource
has a **finalizer**. A finalizer is a string in `metadata.finalizers`. When a resource has
finalizers, the API server sets `metadata.deletionTimestamp` to the current time but does
NOT delete the resource from etcd.

The controller watches for resources with a non-nil `deletionTimestamp` and interprets this
as a signal to run cleanup logic:

```
kubectl delete webapp my-frontend
       |
       v
  API server sets deletionTimestamp, object stays in etcd
       |
       v
  Controller sees deletionTimestamp set
  → runs cleanup: deletes S3 bucket, revokes cert, etc.
  → removes its finalizer from metadata.finalizers
       |
       v
  Once finalizers list is empty, API server actually deletes the object
```

This is how cert-manager ensures it can clean up external state (like ACME challenges or
cloud DNS records) before the Certificate object disappears. Without finalizers, you would
have orphaned external resources with no way to trace them back.

### Admission webhooks

Related to operators, **admission webhooks** intercept API requests before they are persisted:

- **Validating webhook**: rejects requests that fail custom validation (e.g., "images must
  come from our internal registry")
- **Mutating webhook**: modifies requests before they are stored (e.g., "inject a sidecar
  container into every Pod in this namespace", "set a default resource limit if none specified")

Many operators register admission webhooks alongside their CRDs. cert-manager uses a mutating
webhook to set defaults on Certificate objects and a validating webhook to reject invalid specs.

### Real-world operators to know

| Operator | What it manages |
|---|---|
| **cert-manager** | TLS certificates from Let's Encrypt, Vault, self-signed CAs |
| **external-secrets** | Syncs secrets from AWS Secrets Manager, GCP Secret Manager, Vault |
| **Velero** | Cluster backups and restores, including PV snapshots |
| **prometheus-operator** | Prometheus instances, ServiceMonitors, AlertManager configs |
| **Crossplane** | Cloud infrastructure (RDS, S3, VPC) as Kubernetes CRs |
| **Argo CD** | GitOps — reconciles cluster state from a Git repository |

Each follows the same pattern: CRDs that model the domain, a controller that reconciles, and
finalizers (or owner references) that manage lifecycle.

## Setup

```bash
kind create cluster --name lab10

# Verify the cluster is running
kubectl cluster-info --context kind-lab10

# Install cert-manager (we use this as our production operator example)
# This installs the CRDs + controller + admission webhooks in one manifest
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.5/cert-manager.yaml

# Wait for cert-manager components to be ready
kubectl rollout status deployment cert-manager -n cert-manager --timeout=120s
kubectl rollout status deployment cert-manager-webhook -n cert-manager --timeout=120s
kubectl rollout status deployment cert-manager-cainjector -n cert-manager --timeout=120s
```

## Exercises

### Exercise 1 — Write and install a custom CRD

First, understand what a CRD looks like by writing one. This `WebApp` CRD models a web
application with a desired replica count, container image, and domain name:

```bash
kubectl apply -f manifests/webapp-crd.yaml
```

The CRD manifest looks like this:

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: webapps.example.com    # must be <plural>.<group>
spec:
  group: example.com
  names:
    kind: WebApp               # the singular CamelCase name used in manifests
    plural: webapps            # used in API paths and kubectl get
    singular: webapp
    shortNames:
    - wa
  scope: Namespaced            # or Cluster — this one is namespaced
  versions:
  - name: v1
    served: true               # this version is active
    storage: true              # this version is stored in etcd
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            required: [replicas, image]
            properties:
              replicas:
                type: integer
                minimum: 1
              image:
                type: string
              domain:
                type: string
          status:
            type: object
            properties:
              readyReplicas:
                type: integer
              phase:
                type: string
    subresources:
      status: {}               # enables /status subresource for controllers to update separately
```

Now inspect how the new resource type integrates with the API:

```bash
# WebApp now appears as a first-class API resource
kubectl api-resources | grep webapp
# webapps    wa    example.com/v1    true    WebApp

# kubectl explain works for CRD fields just like built-in resources
kubectl explain webapp
kubectl explain webapp.spec
kubectl explain webapp.spec.replicas
# FIELD: replicas <integer> -required-
```

Notice that `kubectl explain` reads the `openAPIV3Schema` you wrote in the CRD. This is why
writing a proper schema matters — it gives users documentation and enables server-side validation.

### Exercise 2 — Create a custom resource instance

With the schema registered, create an instance:

```bash
kubectl apply -f manifests/webapp-instance.yaml
```

The instance manifest is straightforward — it looks exactly like a built-in resource:

```yaml
apiVersion: example.com/v1
kind: WebApp
metadata:
  name: my-frontend
  namespace: default
spec:
  replicas: 3
  image: nginx:alpine
  domain: frontend.example.com
```

All the standard kubectl commands work without any special plugins:

```bash
# List all WebApp instances
kubectl get webapps
# NAME          AGE
# my-frontend   5s

# Get the full object
kubectl get webapp my-frontend -o yaml

# Describe gives events, labels, and spec
kubectl describe webapp my-frontend

# Use the short name
kubectl get wa

# Filter by label just like a Pod
kubectl get webapps -l app=frontend

# Store arbitrary data — etcd holds it, the API server validates it
kubectl patch webapp my-frontend --type=merge -p '{"spec":{"replicas":5}}'
kubectl get webapp my-frontend -o jsonpath='{.spec.replicas}'
# 5
```

Notice that validation works: the API server rejects instances that fail the schema:

```bash
# Try to create a WebApp with replicas: 0 (violates minimum: 1)
kubectl apply -f - <<EOF
apiVersion: example.com/v1
kind: WebApp
metadata:
  name: bad-webapp
spec:
  replicas: 0
  image: nginx:alpine
EOF
# Error from server: ... spec.replicas: Invalid value: 0: spec.replicas in body should be greater than or equal to 1
```

The reason there is no Deployment or Service created yet is that we have no controller. The
CRD is just a schema. A real operator would watch these objects and act on them.

### Exercise 3 — Explore the cert-manager CRDs

cert-manager is a production operator. Its installation registered several CRDs that model
its domain — certificates, certificate authorities, and ACME challenges:

```bash
# See all CRDs cert-manager installed
kubectl get crds | grep cert-manager.io
# certificaterequests.cert-manager.io
# certificates.cert-manager.io
# challenges.acme.cert-manager.io
# clusterissuers.cert-manager.io
# issuers.cert-manager.io
# orders.acme.cert-manager.io

# Explore the Certificate CRD's schema
kubectl explain certificate.spec
kubectl explain certificate.spec.dnsNames
kubectl explain certificate.spec.issuerRef
```

Now create a self-signed `Issuer` — this is a CR that tells cert-manager how to sign
certificates. A self-signed issuer signs certificates with their own key (useful for
internal PKI and testing):

```bash
kubectl apply -f manifests/selfsigned-issuer.yaml
```

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned-issuer
  namespace: default
spec:
  selfSigned: {}    # no configuration needed — each cert signed by its own key
```

```bash
kubectl get issuer
# NAME                READY   AGE
# selfsigned-issuer   True    10s

kubectl describe issuer selfsigned-issuer
# Conditions:
#   Type    Status  Reason   Message
#   Ready   True    IsReady  ...
```

### Exercise 4 — Create a Certificate and watch the operator work

This is the core operator pattern in action. Create a `Certificate` CR — a declaration of
desired state — and watch the cert-manager controller reconcile it into reality:

```bash
kubectl apply -f manifests/tls-certificate.yaml
```

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-tls
  namespace: default
spec:
  secretName: example-tls-secret    # cert-manager will create this Secret
  duration: 2160h                   # 90 days
  renewBefore: 360h                 # renew 15 days before expiry
  isCA: false
  privateKey:
    algorithm: RSA
    size: 2048
  dnsNames:
  - example.com
  - www.example.com
  issuerRef:
    name: selfsigned-issuer
    kind: Issuer
```

Now watch the controller do its work:

```bash
# Watch the Certificate status update in real time
kubectl get certificate example-tls -w
# NAME          READY   SECRET               AGE
# example-tls   False   example-tls-secret   2s
# example-tls   True    example-tls-secret   4s

# Watch events — this shows the controller's reconciliation steps
kubectl get events --sort-by='.lastTimestamp' | grep -i cert
# ... Issuing    Generated a new private key
# ... Issuing    Requested a new certificate signing request
# ... Issuing    Signed certificate request
# ... Issuing    Stored new certificate in resource Secret "example-tls-secret"

# The controller created a Secret for you
kubectl get secret example-tls-secret
# NAME                 TYPE                DATA   AGE
# example-tls-secret   kubernetes.io/tls   3      10s

# Inspect the certificate data
kubectl get secret example-tls-secret -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout | grep -A2 "Subject\|DNS\|Validity"
```

This means the operator has done real work: it generated a private key, self-signed a
certificate, and stored the PEM-encoded cert and key in a Secret — all in response to you
creating a single `Certificate` CR. No shell scripts, no manual `openssl` commands.

Check the CertificateRequest that the controller created as an intermediate step:

```bash
kubectl get certificaterequest
# NAME                    APPROVED   DENIED   READY   ISSUER              ...
# example-tls-xxxxxxxxx   True                True    selfsigned-issuer

kubectl describe certificaterequest
# Notice the cert-manager controller manages the full lifecycle of this object too
```

### Exercise 5 — Finalizers in action

Finalizers are how operators prevent resources from disappearing before they can clean up.
This exercise shows the mechanism directly, without needing a real controller.

First, add a finalizer manually to your WebApp instance:

```bash
kubectl patch webapp my-frontend --type=merge \
  -p '{"metadata":{"finalizers":["cleanup.example.com/my-finalizer"]}}'

kubectl get webapp my-frontend -o jsonpath='{.metadata.finalizers}'
# ["cleanup.example.com/my-finalizer"]
```

Now try to delete the resource:

```bash
kubectl delete webapp my-frontend
# This command does NOT return immediately — it hangs
# Open a second terminal and observe what happened:
```

In a second terminal:

```bash
# The resource is still there
kubectl get webapp my-frontend
# NAME          AGE
# my-frontend   5m

# But it has a deletionTimestamp set
kubectl get webapp my-frontend -o jsonpath='{.metadata.deletionTimestamp}'
# 2026-06-12T10:30:00Z   (non-empty — deletion is pending)

kubectl describe webapp my-frontend | grep -A3 "Finalizers\|Deletion"
# Deletion Timestamp:  2026-06-12T10:30:00Z
# Finalizers:          cleanup.example.com/my-finalizer
```

The reason the delete is stuck: the API server set `deletionTimestamp` but is waiting for
all finalizers to be removed before it will actually delete the object from etcd. In a real
operator, the controller would detect this state, run its cleanup logic, and then remove the
finalizer. Since we have no controller, we do it manually:

```bash
# In the first terminal, press Ctrl-C to stop waiting
# Remove the finalizer manually — this simulates what a controller would do after cleanup
kubectl patch webapp my-frontend --type=merge \
  -p '{"metadata":{"finalizers":[]}}'

# The resource is now actually deleted
kubectl get webapp my-frontend
# Error from server (NotFound): webapps.example.com "my-frontend" not found
```

This is how operators like cert-manager, Velero, and external-secrets prevent resource
leaks when you delete objects they manage. The cert-manager Certificate resource has a
finalizer `cert-manager.io/certificate-finalizer` that you can observe:

```bash
kubectl get certificate example-tls -o jsonpath='{.metadata.finalizers}'
# ["cert-manager.io/certificate-finalizer"]
```

### Exercise 6 — RBAC for CRDs

CRDs integrate with Kubernetes RBAC using the same ClusterRole/Role mechanism as built-in
resources. The group is the CRD's group, and the resource is its plural name:

```bash
# Create a role that allows read-only access to WebApp resources
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: webapp-viewer
rules:
- apiGroups: ["example.com"]   # the CRD's group
  resources: ["webapps"]       # the plural name
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: webapp-editor
rules:
- apiGroups: ["example.com"]
  resources: ["webapps"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["example.com"]
  resources: ["webapps/status"]   # status subresource is separate
  verbs: ["get", "update", "patch"]
EOF

kubectl get clusterrole webapp-viewer webapp-editor
```

Notice that `webapps/status` is a separate subresource. Controllers update status through the
`/status` subresource to avoid conflicts with users updating the spec. This is a standard
Kubernetes pattern — the Deployment controller uses `deployments/status` the same way.

```bash
# Inspect the aggregation labels cert-manager uses
# Many operators add their ClusterRoles to the built-in aggregation groups
kubectl get clusterrole -l "rbac.authorization.k8s.io/aggregate-to-view=true" | grep cert
# cert-manager-view    — aggregates into the view ClusterRole
kubectl get clusterrole -l "rbac.authorization.k8s.io/aggregate-to-edit=true" | grep cert
# cert-manager-edit    — aggregates into the edit ClusterRole

# This means any user with the default 'view' ClusterRole can also view cert-manager resources
# without any additional configuration
kubectl describe clusterrole cert-manager-view | head -20
```

## Key Takeaways

- A CRD registers a new schema with the API server — once registered, CRs are stored, listed,
  watched, and garbage-collected exactly like built-in resources
- The operator pattern = CRD (desired state schema) + controller (reconciliation loop) — the same
  model as Deployments and ReplicaSets, applied to custom domains
- Reconciliation must be idempotent: a controller computes the diff between desired and actual
  state and closes it, not "did I just see a create event, so I should create something"
- Finalizers block deletion until the controller removes them — this enables cleanup of external
  resources before the Kubernetes object disappears; always check `deletionTimestamp` when
  debugging stuck deletes
- cert-manager, external-secrets, prometheus-operator, and Crossplane are the most widely
  deployed operators — understanding their CRDs and controller loops is essential for
  production Kubernetes
- CRD RBAC uses `apiGroups: ["<crd-group>"]` and `resources: ["<plural-name>"]` — the same
  structure as built-in resources; status is a separate subresource
- Admission webhooks (validating/mutating) extend the API server with custom validation and
  defaulting logic — many operators register these alongside their CRDs
- The CKA exam does not test operator development, but you must be able to work with CRDs and
  CRs as an operator: `kubectl api-resources`, `kubectl explain`, creating CR instances, and
  understanding finalizer behaviour during `kubectl delete`

## CKA Exam Tips

- `kubectl api-resources --api-group=<group>` is the fastest way to list CRDs from a specific
  operator — useful when you need to find the resource name quickly under time pressure
- `kubectl explain <resource>.<field>` works for CRD fields if the CRD has an `openAPIV3Schema`
  — always try this before reading external documentation in the exam
- If a `kubectl delete` hangs, the resource almost certainly has finalizers — check with
  `kubectl get <resource> -o jsonpath='{.metadata.finalizers}'` and remove them if appropriate
- The CKA tests that you can read and create CR instances, not that you can write controllers —
  treat CRs like any other resource: read the schema with `kubectl explain`, write the YAML,
  apply it, and check status

## Cleanup

```bash
kind delete cluster --name lab10
```
