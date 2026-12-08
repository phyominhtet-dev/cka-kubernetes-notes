# ResourceQuota and LimitRange

## 1. What ResourceQuota does

A ResourceQuota constrains aggregate resource consumption or object counts for a Namespace. This helps prevent one team or environment from consuming more than its allocated share of cluster resources.

For example, a development Namespace can have quotas for:

- Number of Pods.
- Total CPU requests and limits.
- Total memory requests and limits.

A quota is Namespace-scoped. The configured values are aggregate totals across the Namespace, not per-Pod values.

## 2. Example from the lesson

File: `compute-quota.yaml`

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 5Gi
    limits.cpu: "10"
    limits.memory: 10Gi
```

Interpretation:

| Field | Meaning |
|---|---|
| `pods: "10"` | At most 10 Pods counted by this quota |
| `requests.cpu: "4"` | Total CPU requests up to 4 CPU cores |
| `requests.memory: 5Gi` | Total memory requests up to 5 GiB |
| `limits.cpu: "10"` | Total CPU limits up to 10 CPU cores |
| `limits.memory: 10Gi` | Total memory limits up to 10 GiB |

If the quota is exhausted, a new Pod or other quota-controlled object that would exceed the configured quota is rejected by the API server.

## 3. Create and inspect a quota

```bash
# Create from a manifest
kubectl create -f compute-quota.yaml

# Or apply declaratively
kubectl apply -f compute-quota.yaml

# List quotas in dev
kubectl get resourcequota -n dev

# Inspect quota and current usage
kubectl describe resourcequota compute-quota -n dev
```

## 4. Resource requests and limits

When a quota specifies CPU or memory requests/limits, new Pods may need the corresponding request/limit values in their container specifications. If a required value is omitted and no default is configured, admission can reject the Pod.

A LimitRange can provide default requests or limits for containers that omit them. Do not assume a LimitRange exists unless it has been configured.

## 5. ResourceQuota vs LimitRange

| ResourceQuota | LimitRange |
|---|---|
| Limits aggregate consumption/counts for a Namespace | Sets defaults, minimums or maximums for individual Pods/containers |
| Example: total CPU requests <= 4 cores | Example: each container CPU request has a default or maximum |
| Namespace-wide aggregate accounting | Per-object defaults and constraints |

## CKA memory points

- ResourceQuota = aggregate Namespace-level resource consumption/object-count limit.
- The quota values are totals across the Namespace, not per Pod.
- LimitRange = defaults/minimums/maximums for individual resource requests and limits.
- Check quota usage with `kubectl describe resourcequota`.
