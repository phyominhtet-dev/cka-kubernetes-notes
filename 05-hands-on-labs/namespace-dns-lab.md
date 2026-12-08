# Hands-on Lab: Namespace Discovery and Service DNS

## Task 1 — Find the Namespace containing the `blue` Pod

Command:

```bash
kubectl get pods -A | grep blue
```

Observed matching row:

```text
marketing   blue   1/1   Running
```

**Answer:** Pod `blue` is in the `marketing` Namespace.

- `kubectl get pods -A` lists Pods from all Namespaces.
- `grep blue` filters command output to lines containing `blue`.
- In this output, the first column is `NAMESPACE`.

## Task 2 — Inspect the Services in marketing

Command:

```bash
kubectl get svc -n marketing
```

Observed output:

| Name | Type | ClusterIP | Port(s) |
|---|---|---|---|
| `blue-service` | NodePort | `10.43.58.138` | `8080:30082/TCP` |
| `redis-db-service` | ClusterIP | `10.43.67.199` | `6379/TCP` |

## Task 3 — Identify the shortest DNS name for Redis

The task states:

- The Blue application connects to the Redis database through Service `redis-db-service`.
- That Service sends traffic to Pod `redis-db`.
- The application and Service are both in the `marketing` Namespace.
- The requested Host Port is `6379`.

Because the client and Service are in the same Namespace, the **shortest DNS name** is:

```text
redis-db-service
```

Use these connectivity test values:

| Field | Value |
|---|---|
| Host Name | `redis-db-service` |
| Host Port | `6379` |

The full Service DNS name is also valid:

```text
redis-db-service.marketing.svc.cluster.local
```

But the question specifically asks for the shortest name, so use `redis-db-service`.

## Important correction from the first attempt

An earlier test used `blue-service.marketing.svc.cluster.local` with port `8080` and reported `timed out`.

That was not the Redis target specified in the task. `blue-service` is the Blue application Service; the Redis backend Service is `redis-db-service` on port `6379`. The timeout does not, by itself, prove that cluster DNS is broken.

## Useful verification commands

```bash
# Find the blue Pod across all Namespaces
kubectl get pods -A | grep blue

# Inspect Services in marketing
kubectl get svc -n marketing

# Inspect the Redis Service
kubectl describe svc redis-db-service -n marketing

# Check the Service's backend endpoints
kubectl get endpoints redis-db-service -n marketing

# List Pods in marketing
kubectl get pods -n marketing
```

## CKA takeaways

- `-A` lists resources across all Namespaces.
- `grep` filters text output; it does not interpret Kubernetes resource status.
- The first column in `kubectl get pods -A` is the Namespace.
- Same Namespace: use the Service short name.
- Different Namespace: include the target Namespace, e.g. `redis-db-service.dev`.
- Full Service DNS format: `<service>.<namespace>.svc.<cluster-domain>`.
- Use the Service's `port` for Service DNS access. Do not substitute the NodePort or Pod targetPort.
