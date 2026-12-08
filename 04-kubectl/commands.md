# kubectl Command Reference

A focused quick reference for the commands practiced so far. Replace placeholders such as `<pod-name>` with actual resource names.

## 1. Context and cluster

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

- `current-context` confirms which cluster context kubectl will use.
- `get nodes -o wide` shows nodes and additional network/runtime details.
- `get pods -A` lists Pods across namespaces.

## 2. Inspect resources

```bash
kubectl get pods
kubectl get pods --show-labels
kubectl get deployments
kubectl get rs
kubectl get svc
kubectl describe pod <pod-name>
kubectl describe svc <service-name>
kubectl get endpoints <service-name>
```

- `get`: list or inspect resources in a concise format.
- `describe`: show detailed resource information and related events.
- `--show-labels`: include resource labels in the output.

Note: `kubectl get all` lists common resource types in the current namespace. It does not literally list every Kubernetes resource type.

## 3. Create Pods and Deployments

```bash
kubectl run nginx --image=nginx
kubectl create deployment nginx-app --image=nginx --replicas=3
```

For `kubectl run`, the first positional argument is the Pod name. The `--image` value is the container image. The default container name is derived from the Pod name, but can be changed in a manifest.

## 4. Generate YAML without creating resources

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml
kubectl create deployment nginx-app --image=nginx --replicas=3 --dry-run=client -o yaml
```

- `--dry-run=client`: generate/validate the request client-side without creating the resource on the cluster.
- `-o yaml`: print YAML output.

Recommended workflow:

1. Generate starter YAML with `--dry-run=client -o yaml`.
2. Redirect it to a file if needed.
3. Edit fields such as labels, selectors, ports, replicas and commands.
4. Apply the manifest.
5. Verify with `get`, `describe` and logs.

Imperative generation is a speed aid, not a replacement for understanding YAML.

## 5. Apply and delete manifests

```bash
kubectl apply -f file.yaml
kubectl delete -f file.yaml
```

`apply` creates a resource when absent and updates the same resource identity when present. It does not create a duplicate with the same kind/name/namespace. Some fields are immutable or restricted and may require a planned replacement.

## 6. Scaling

```bash
kubectl scale deployment <deployment-name> --replicas=5
kubectl scale rs <replicaset-name> --replicas=4
kubectl scale --replicas=5 -f new-replica-set.yaml
```

Always verify the new desired and ready replica counts:

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
```

## 7. Labels and Services

```bash
kubectl get pods --show-labels
kubectl get svc --show-labels
kubectl describe svc <service-name>
kubectl get endpoints <service-name>
```

The Service's `spec.selector` matches Pod labels. Check every selector key/value against the Pod labels.

## 8. Logs and commands inside a container

```bash
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- sh
```

For a Pod with multiple containers, specify the target container with `-c <container-name>`.

## 9. Rollout and rollback

```bash
kubectl rollout history deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name>
```

These commands were added as a quick reference for the next Deployment lesson. Practice and verify behavior before treating the topic as completed.

## 10. Export an existing object

```bash
kubectl get pod <pod-name> -o yaml > exported-pod.yaml
```

This writes the existing Pod definition to a local file. It does not rename the Pod. Exported YAML may contain generated metadata and status fields; clean it before reusing it as a new manifest.

## 11. Fast meaning map

| Command pattern | Meaning |
|---|---|
| `get` | List or inspect |
| `describe` | Detailed information and events |
| `apply -f` | Create/update from a manifest |
| `run` | Create a Pod |
| `scale` | Change desired replica count |
| `logs` | Read container output |
| `exec` | Run a command inside a container |
| `delete` | Remove a resource |
| `rollout history` | Inspect Deployment revisions |
| `rollout undo` | Roll back a Deployment |

## 12. Common command mistakes

- Kubernetes flags are case-sensitive.
- Use `kubectl create deployment`, not `kubectl create development`.
- Use `--replicas`, not `--replica`.
- Use `targetPort` and `nodePort` with their exact capitalization in YAML.
- The resource name in `kubectl get` is not a label selector.
- A Service selects Pods through `spec.selector`, not through Service `metadata.labels`.


## 13. Namespace commands

```bash
# List Namespaces
kubectl get namespaces
kubectl get ns

# Create a Namespace
kubectl create namespace dev

# List Pods in a specific Namespace
kubectl get pods -n dev
kubectl get pods --namespace=prod

# List Pods in every Namespace
kubectl get pods -A
kubectl get pods --all-namespaces

# Set the current context's default Namespace
kubectl config set-context --current --namespace=dev

# Set the current context back to default
kubectl config set-context --current --namespace=default

# Show the current context and its Namespace setting
kubectl config current-context
kubectl config view --minify

# View labels in a Namespace and filter by label
kubectl get pods -n dev --show-labels
kubectl get pods -n dev -l app=backend
```

- `-n` selects a Namespace for one command.
- `-A` lists across all Namespaces.
- `set-context --current --namespace=...` changes the default Namespace for the current kubeconfig context; it does not move or modify resources.
- Namespace is a logical resource scope, not a Node or a separate Cluster.
- Pods from different Namespaces can run on the same Node.

## 14. ResourceQuota commands

Create or apply a ResourceQuota manifest:

```bash
kubectl create -f compute-quota.yaml
kubectl apply -f compute-quota.yaml
```

Inspect the quota and current usage:

```bash
kubectl get resourcequota -n dev
kubectl describe resourcequota compute-quota -n dev
```

ResourceQuota constrains aggregate object counts and/or resource consumption for a Namespace. CPU and memory request/limit entries are totals across the Namespace, not per-Pod values. When request/limit quotas are configured, Pods must satisfy them; a configured LimitRange may supply defaults when values are omitted.

### Service DNS across Namespaces

- Same Namespace: a Service can usually be reached by its short name, such as `db-service`.
- Different Namespace: use a qualified name, such as `db-service.dev.svc.cluster.local`.
- General form: `<service-name>.<namespace>.svc.<cluster-domain>`.
- `cluster.local` is a common default cluster domain; the configured domain may differ.
- DNS resolution does not bypass NetworkPolicy or other connection restrictions.


## 15. Linux text search with grep

`grep` searches text for matching patterns. It can filter files and command output.

```bash
# Search for a word in a file
grep "error" app.log

# Ignore case / show line numbers / invert match / count matching lines
grep -i error app.log
grep -n ERROR app.log
grep -v ERROR app.log
grep -c ERROR app.log

# Match either pattern (extended regular expressions)
grep -E "ERROR|WARNING" app.log

# Show nearby context
grep -A 2 ERROR app.log
grep -B 2 ERROR app.log
grep -C 2 ERROR app.log

# Search command output with a pipe
kubectl get pods -A | grep redis
ps -aux | grep kube-apiserver
journalctl -u kubelet | grep -i error
```

Common options: `-i` ignore case, `-w` whole word, `-n` line numbers, `-v` invert match, `-c` count matching lines, `-r` recursive search, `-l` matching filenames, `-o` matched text only, `-E` extended regex, `-F` fixed string, `-A/-B/-C` context lines.

Note: grep filters text; it does not interpret Kubernetes status. Use `kubectl get`, `describe` and `logs` to inspect actual resource states and events. See the [Linux CLI grep guide](../08-linux-cli/grep.md).


## 16. Namespace discovery and Service DNS lab

```bash
# Find a Pod named blue across all Namespaces
kubectl get pods -A | grep blue

# Inspect Services in the marketing Namespace
kubectl get svc -n marketing

# Inspect the Redis Service and its ports
kubectl describe svc redis-db-service -n marketing

# Check the Redis Service endpoints
kubectl get endpoints redis-db-service -n marketing

# List Pods in marketing
kubectl get pods -n marketing
```

Observed task data:
- Pod `blue` was in Namespace `marketing`.
- `blue-service` was a NodePort Service: Service port `8080`, NodePort `30082`.
- `redis-db-service` was a ClusterIP Service with Service port `6379`.
- The Blue application task specified Redis Service `redis-db-service`, which sends traffic to Pod `redis-db`. Both were in `marketing`.

**Shortest same-Namespace DNS name:** `redis-db-service`  
**Host Port:** `6379`  
**Full DNS form:** `redis-db-service.marketing.svc.cluster.local`

An earlier attempt against `blue-service.marketing.svc.cluster.local:8080` timed out because it targeted the Blue application Service, not the Redis Service required by the task. Do not treat that as proof that DNS is broken.

See [Namespace discovery and Service DNS lab](../05-hands-on-labs/namespace-dns-lab.md).


## 17. Imperative vs Declarative command workflow

See the dedicated [Imperative vs Declarative guide](../09-imperative-vs-declarative/README.md).

Quick reference:

```bash
# Imperative: create a Pod
kubectl run nginx --image=nginx

# Generate YAML without creating the Pod
kubectl run nginx --image=nginx --dry-run=client -o yaml

# Save generated YAML to a local file
kubectl run nginx --image=nginx --dry-run=client -o yaml > nginx.yaml

# Declarative: create or update from YAML
kubectl apply -f nginx.yaml

# Imperative update examples
kubectl scale deployment nginx --replicas=4
kubectl set image deployment/nginx nginx=nginx:1.18
kubectl expose pod redis --port=6379 --name=redis-service
```

Remember:
- YAML is a file format, not an approach by itself.
- `kubectl create -f` and `kubectl replace -f` are imperative object-management commands.
- `kubectl apply -f` is the declarative create/update workflow.
- When generating Service YAML, inspect `spec.selector` and match it to the target Pod labels.
