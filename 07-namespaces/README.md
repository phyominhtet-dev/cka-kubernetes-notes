# Kubernetes Namespaces

A Namespace is a logical scope for namespaced Kubernetes resources inside one cluster. It helps organize workloads by team, application or environment.

## 1. Cluster, Node, Namespace and Pod

These concepts are related but are not the same:

- **Cluster**: the complete Kubernetes environment.
- **Node**: a machine that provides compute capacity and runs Pods.
- **Namespace**: a logical scope for namespaced resources.
- **Pod**: a workload unit scheduled onto a Node and associated with a Namespace.

A Namespace is not a Node and does not contain Nodes. Pods from different Namespaces can run on the same Node.

```text
Kubernetes Cluster
├── Nodes
│   ├── Node 1: Pod A (booking), Pod B (payment)
│   └── Node 2: Pod C (booking), Pod D (prod)
└── Namespaces
    ├── booking
    ├── payment
    ├── dev
    └── prod
```

## 2. Default Namespaces

| Namespace | Purpose |
|---|---|
| `default` | Default location for namespaced resources when no Namespace is specified |
| `kube-system` | Kubernetes system components and resources |
| `kube-public` | Intended for publicly readable cluster information |
| `kube-node-lease` | Node Lease objects used for node heartbeats |

Without custom Namespaces, Kubernetes still works. Namespaced resources normally use `default` unless another Namespace is specified.

## 3. Why use Namespaces?

A shared cluster can host multiple teams or environments. Namespaces help with:

- Organization of related resources (for example, Booking, Payment, Development and Production).
- Name separation: two different Namespaces can each contain a Pod or Service with the same name.
- RBAC access control scoped to a Namespace.
- Aggregate resource limits through ResourceQuota.
- Per-container or per-Pod defaults and constraints through LimitRange.

Namespace separation is logical, not complete security isolation by itself. RBAC controls API actions; NetworkPolicy can restrict Pod network traffic when supported and configured. Do not assume different Namespaces cannot communicate.

## 4. Namespace vs Label vs Selector

| Feature | Purpose | Example |
|---|---|---|
| Namespace | Logical resource scope/group | `booking` |
| Label | Key/value tag attached to an object | `app=backend`, `team=booking` |
| Selector | Finds objects whose labels match | `-l app=backend` |

A Service's `spec.selector` selects matching Pods in the Service's own Namespace. The Service's own `metadata.labels` label the Service object; they do not select backend Pods.

Labels are not access-control rules and do not provide security isolation.

## 5. Select and switch Namespaces

Use `-n` / `--namespace` for one command:

```bash
kubectl get pods -n dev
kubectl get pods --namespace=prod
```

Use `-A` / `--all-namespaces` to list across all Namespaces:

```bash
kubectl get pods -A
kubectl get pods --all-namespaces
```

Change the current context's default Namespace:

```bash
kubectl config set-context --current --namespace=dev
```

After this, commands such as `kubectl get pods` use `dev` unless you specify another Namespace with `-n`.

Set it back to `default`:

```bash
kubectl config set-context --current --namespace=default
```

This changes the kubeconfig context setting; it does not move or modify existing resources.

## 6. Service DNS across Namespaces

Within the same Namespace, a Pod can usually reach a Service by its short name:

```text
db-service
```

To reach a Service in another Namespace, qualify its name:

```text
db-service.dev.svc.cluster.local
```

General full Service DNS format:

```text
<service-name>.<namespace>.svc.<cluster-domain>
```

- `db-service`: Service name.
- `dev`: Namespace.
- `svc`: Service DNS subdomain.
- `cluster.local`: common default cluster DNS domain; the configured domain may differ.

A short cross-Namespace name such as `db-service.dev` may also resolve with standard cluster DNS search paths. The full name is explicit.

DNS resolution does not guarantee a successful connection. NetworkPolicy or application/network problems may still block traffic.

## 7. ResourceQuota

ResourceQuota constrains aggregate resource consumption or object counts for a Namespace. See [ResourceQuota](resource-quota.md) for the YAML example and details.

## Quick commands

```bash
kubectl get namespaces
kubectl create namespace dev
kubectl get pods -n dev
kubectl get pods -A
kubectl config set-context --current --namespace=dev
kubectl get pods -n dev --show-labels
kubectl get pods -n dev -l app=backend
```

## CKA memory points

- Namespace = logical scope, not a Node or separate Cluster.
- Pods from different Namespaces can run on the same Node.
- `-n` selects a Namespace for one command; `-A` lists across all Namespaces.
- `set-context --current --namespace=...` changes the default Namespace for the current context.
- Service DNS can include Service name, Namespace, `svc`, and cluster domain.
- Namespace alone does not guarantee network or security isolation.


## Hands-on lab: locate a Pod and resolve a Service

See [Namespace discovery and Service DNS lab](../05-hands-on-labs/namespace-dns-lab.md).

Quick commands:

```bash
kubectl get pods -A | grep blue
kubectl get svc -n marketing
kubectl describe svc redis-db-service -n marketing
kubectl get endpoints redis-db-service -n marketing
```

In the lab, `blue` was in `marketing`. The Redis target was Service `redis-db-service` on port `6379`. Since the app and Service shared the `marketing` Namespace, the shortest DNS name was `redis-db-service`.
