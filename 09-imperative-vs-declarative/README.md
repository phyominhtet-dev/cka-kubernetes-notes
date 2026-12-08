# Imperative vs Declarative — kubectl and CKA

## 1. Core idea

- **Imperative:** tell Kubernetes which action to perform (create, expose, scale, edit, set image, delete).
- **Declarative:** describe the desired state in a manifest, then use `kubectl apply` so Kubernetes can create or update the object toward that state.

**Important:** YAML is a file format, not an approach by itself. `kubectl create -f` and `kubectl replace -f` use YAML files but are imperative object-management commands. `kubectl apply -f` is the declarative workflow covered here.

## 2. Quick comparison

| Approach | Example | Purpose |
|---|---|---|
| Imperative | `kubectl run nginx --image=nginx` | Create a Pod now |
| Imperative | `kubectl scale deployment nginx --replicas=4` | Change replica count now |
| Imperative | `kubectl set image deployment/nginx nginx=nginx:1.18` | Change the image now |
| Declarative | `kubectl apply -f nginx.yaml` | Apply desired configuration from a manifest |

## 3. Generate YAML quickly

- `--dry-run=client`: prepare/validate the request client-side without creating the resource in the cluster.
- `-o yaml`: print the object definition as YAML.

Generate YAML in the terminal:

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml
```

Save YAML to a local file:

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml > nginx.yaml
```

Then inspect/edit it and apply:

```bash
kubectl apply -f nginx.yaml
```

The `>` operator writes terminal output to a local file and overwrites that file if it already exists.

## 4. Pod commands

```bash
# Create the Pod immediately
kubectl run nginx --image=nginx

# Generate YAML only
kubectl run nginx --image=nginx --dry-run=client -o yaml

# Generate and save YAML
kubectl run nginx --image=nginx --dry-run=client -o yaml > nginx.yaml
```

## 5. Deployment commands

```bash
# Create a Deployment
kubectl create deployment nginx --image=nginx

# Generate a Deployment manifest without creating it
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml

# Create with four replicas
kubectl create deployment nginx --image=nginx --replicas=4

# Scale an existing Deployment
kubectl scale deployment nginx --replicas=4

# Generate and save a starter manifest
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx-deployment.yaml
```

## 6. Service generation: expose vs create service

### ClusterIP — expose an existing Pod

```bash
kubectl expose pod redis --port=6379 --name=redis-service --dry-run=client -o yaml
```

This generates a Service manifest using the Pod's labels as selectors. Review the generated selector before applying it.

### ClusterIP — create service

```bash
kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml
```

This generates a default selector (commonly `app=redis`). Check that it matches the target Pod's actual labels; edit the generated manifest if needed.

### NodePort — expose an existing Pod

```bash
kubectl expose pod nginx --type=NodePort --port=80 --name=nginx-service --dry-run=client -o yaml
```

This uses the Pod's labels as selectors, but this command form does not let you set a specific `nodePort` directly. Generate YAML and add the requested NodePort under `spec.ports`, then apply it.

Example:

```yaml
ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

### NodePort — create service

```bash
kubectl create service nodeport nginx --tcp=80:80 --node-port=30080 --dry-run=client -o yaml
```

This form can set the NodePort, but its generated selector may not match the target Pod's actual labels. Inspect and edit the selector before applying.

**Service rule:** Verify `spec.selector` matches the target Pod labels. Distinguish Service `port`, Pod `targetPort`, and node-level `nodePort`.

## 7. Create, replace, edit and apply

| Command | Behavior |
|---|---|
| `kubectl create -f file.yaml` | Create only; returns AlreadyExists if the same object already exists |
| `kubectl replace -f file.yaml` | Replace an existing object's configuration; may fail with a stale resource version or immutable field |
| `kubectl replace --force -f file.yaml` | Delete and recreate; can cause disruption and a new object UID |
| `kubectl edit <resource> <name>` | Edit the live object in an editor |
| `kubectl apply -f file.yaml` | Declarative create/update from the manifest |

A replace conflict can occur if the resource changed after the version used by the replacement was read. Fetch the latest object and reconcile the manifest before retrying. `--force` is not a normal conflict workaround; it deletes and recreates the resource.

Some fields are immutable. `apply` or `replace` cannot change an immutable field in place; a planned recreation may be required.

## 8. Imperative updates

```bash
kubectl edit deployment nginx
kubectl scale deployment nginx --replicas=5
kubectl set image deployment/nginx nginx=nginx:1.18
```

For `kubectl set image`, the pattern is:

```text
kubectl set image deployment/<deployment-name> <container-name>=<new-image>
```

## 9. CKA workflow

1. Identify the resource, name, namespace, image, labels, ports and replica count.
2. Use a direct imperative command when it supports every required field.
3. If extra fields are required, generate YAML with `--dry-run=client -o yaml`.
4. Inspect/edit the YAML, especially labels, selectors, ports and Namespace.
5. Apply with `kubectl apply -f`.
6. Verify with `kubectl get`, `describe`, endpoints or rollout status.

## 10. Quick memory

- `--dry-run=client` = do not create the object in the cluster.
- `-o yaml` = output YAML.
- `>` = save terminal output to a local file.
- `create -f` = create only.
- `replace -f` = replace an existing object.
- `replace --force -f` = delete and recreate; use carefully.
- `apply -f` = declarative create/update.
- `expose` = generate/create a Service for an existing workload; verify selectors.
- YAML format alone does not make a workflow declarative: `create -f` is imperative; `apply -f` is declarative.


## Hands-on lab

Practice these commands and schema-discovery tasks in the [Imperative Commands hands-on lab](../05-hands-on-labs/imperative-commands-lab.md).
