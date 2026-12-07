# CKA Command Patterns and Reminders

## Command selection

| Task wording / goal | Command pattern |
|---|---|
| See current cluster | `kubectl config current-context` |
| List resources | `kubectl get <resource>` |
| See details and events | `kubectl describe <resource> <name>` |
| Create a Pod | `kubectl run <name> --image=<image>` |
| Create a Deployment | `kubectl create deployment <name> --image=<image> --replicas=<n>` |
| Generate starter YAML | Add `--dry-run=client -o yaml` |
| Create/update a manifest | `kubectl apply -f <file>` |
| Scale a workload | `kubectl scale <type> <name> --replicas=<n>` |
| Inspect Pod labels | `kubectl get pods --show-labels` |
| Inspect Service backends | `kubectl get endpoints <service>` |
| Read container output | `kubectl logs <pod>` |
| Run command in container | `kubectl exec -it <pod> -- <command>` |
| Inspect Deployment revisions | `kubectl rollout history deployment/<name>` |
| Roll back a Deployment | `kubectl rollout undo deployment/<name>` |

## High-value reminders

### Workload relationships

```text
Deployment → ReplicaSet → Pod → Container
```

- Deployment manages ReplicaSets.
- ReplicaSet maintains the number of matching Pods.
- Pod is the smallest deployable unit.

### Label selectors

- A selector matches labels, not resource names.
- Every selector key/value pair must match.
- Deployment selector must match its Pod template labels.
- Service `spec.selector` selects backend Pods.
- Service `metadata.labels` labels the Service object; it does not select backend Pods.

### Service ports

- `port`: Service port.
- `targetPort`: backend Pod port.
- `nodePort`: node-level port for NodePort.
- Default NodePort range is commonly `30000-32767`.

### Cluster networking

- Pod IP can change when a Pod is replaced.
- Service ClusterIP is stable for the Service.
- ClusterIP is generally for in-cluster access.
- ICMP ping and HTTP curl test different protocols; ping failure alone does not prove HTTP failure.
- In k3d, host reachability to NodePort may require Docker port mappings.

### YAML workflow

A practical workflow is to generate a starter manifest, edit it, apply it, and verify it:

```bash
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deployment.yaml
# Edit deployment.yaml
kubectl apply -f deployment.yaml
kubectl get deployment,pods
kubectl describe deployment web
```

Do not skip understanding YAML fields just because a starter file can be generated.

## Troubleshooting sequence

1. Confirm the current context and namespace.
2. Check the resource status with `kubectl get`.
3. Inspect details and events with `kubectl describe`.
4. Check labels and selectors.
5. Check endpoints for Services.
6. Check container logs.
7. Inspect the relevant manifest and configuration.
8. Verify the fix with a new `get` or connectivity test.

## Exam preparation note

These notes capture study topics and commands practiced so far. They are not a complete CKA exam guide. Continue covering the remaining exam domains and practice under realistic time constraints.
