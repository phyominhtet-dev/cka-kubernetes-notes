# Kubernetes YAML Workflow – CKA Practical Guide

A practical reference for generating, editing, applying, validating and troubleshooting Kubernetes YAML manifests.

## 1. What YAML describes

A Kubernetes manifest describes the desired state of a resource.

- `apiVersion`: API version.
- `kind`: resource type, such as Pod, Deployment or Service.
- `metadata`: resource name, labels and annotations.
- `spec`: desired configuration.
- `status`: observed state reported by Kubernetes. Normally omit it from manifests; Kubernetes manages it.

## 2. Generate starter YAML with kubectl

Generate a Pod manifest without creating the Pod:

```bash
kubectl run bee --image=nginx --dry-run=client -o yaml
```

Save it to a file:

```bash
kubectl run bee --image=nginx --dry-run=client -o yaml > bee.yaml
cat bee.yaml
vim bee.yaml
```

| Part | Meaning |
|---|---|
| `kubectl run bee` | Generate a Pod definition named bee |
| `--image=nginx` | Set the container image |
| `--dry-run=client` | Generate locally; do not create the resource |
| `-o yaml` | Print YAML output |
| `> bee.yaml` | Redirect output into a file |

**Exam habit:** generate a starter manifest, edit only the required fields, apply it, then verify. `--dry-run=client` alone does not create a cluster resource.

## 3. Basic Pod manifest and indentation

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: bee
spec:
  containers:
    - name: bee
      image: nginx
```

YAML uses indentation to represent parent-child relationships. Use consistent spaces, not tabs. A list item starts with a hyphen (`-`). Fields belonging to the same item must align.

## 4. Add a toleration for a Node taint

Example Node taint:

```text
spray=mortein:NoSchedule
```

Matching Pod toleration:

```yaml
tolerations:
  - key: spray
    operator: Equal
    value: mortein
    effect: NoSchedule
```

Full Pod manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: bee
spec:
  containers:
    - name: bee
      image: nginx
  tolerations:
    - key: spray
      operator: Equal
      value: mortein
      effect: NoSchedule
```

Matching rules:
- `key` matches the taint key.
- With `operator: Equal`, `value` must match the taint value.
- `effect` matches the taint effect.
- A toleration permits the Pod to be considered for a tainted Node; it does **not** force the Pod onto that Node. Other scheduling constraints still apply.

## 5. Which generated fields should you keep?

Generated YAML may contain:

```yaml
resources: {}
dnsPolicy: ClusterFirst
restartPolicy: Always
status: {}
```

For a simple Pod:
- Keep `apiVersion`, `kind`, `metadata.name` and `spec.containers`.
- `resources: {}` can usually be omitted when no requests or limits are configured.
- `dnsPolicy: ClusterFirst` is the default for a typical Pod and can usually be omitted.
- `restartPolicy: Always` is the default for a typical Pod and can usually be omitted.
- Remove `status: {}` from your manifest; Kubernetes manages status.

Do not delete fields blindly when the task requires them.

## 6. Edit YAML with Vim

Open a file:

```bash
vim bee.yaml
```

- Normal mode: navigate and run Vim commands. Press `Esc` to return to it.
- Insert mode: type text. Press `i` to insert before the cursor or `a` to append after it.
- Visual mode: select text or lines.

Save and quit (press `Esc` first):

| Command | Action |
|---|---|
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |

### Select and delete all content

In Normal mode:

```vim
gg
dG
```

- `gg`: first line.
- `dG`: delete from current line to the end.

Alternative:

```vim
gg
VG
d
```

### Undo and redo

- `u`: undo.
- `Ctrl + r`: redo.

### Indent several lines together

To select four lines and indent them one level:

```vim
Esc
V
3j
>
```

`V` selects the current line, `3j` extends selection down three more lines, and `>` indents the selected lines. Use `<` to shift left.

In Vim, `Ctrl + v` enters Visual Block mode, but a browser terminal may intercept that shortcut. Use Visual Line mode (`V`) for line-based indentation.

## 7. Apply and verify

```bash
kubectl apply -f bee.yaml
kubectl get pods
kubectl get pods -o wide
kubectl describe pod bee
kubectl get pod bee -o yaml
```

- `apply -f` creates the resource if absent or updates it if present (subject to immutable-field restrictions).
- `get pods -o wide` shows the Node assignment.
- `describe` shows details and Events.
- `get pod -o yaml` shows the live object, including API-server defaults and generated fields.

## 8. Troubleshoot a Pod that is not Running

1. Run `kubectl get pods -o wide`.
2. Run `kubectl describe pod <pod-name>`.
3. Read the **Events** section.
4. Check whether the scheduler assigned a Node.
5. If scheduling is blocked, inspect Node taints with `kubectl describe node <node-name>` and compare Pod tolerations.
6. Check YAML spelling, indentation, list hyphens and field names.

Important status distinctions:
- **Created**: the API server accepted the resource object.
- **Scheduled**: the scheduler assigned the Pod to a Node.
- **Running**: the Pod's containers are running.
- **Pending**: may mean not scheduled yet, or waiting for later setup. Use `describe` and Events to find the reason.

## 9. Browser terminal copy and paste

In browser-based labs, shortcuts can differ:
- Try `Ctrl + Shift + V` to paste.
- Try `Ctrl + Shift + C` to copy selected terminal text.
- Right-click may provide copy/paste.
- In a Linux shell, `Ctrl + C` normally interrupts the foreground command; it is not the usual copy shortcut.

Use the terminal's own toolbar or context menu if browser shortcuts are intercepted.

## 10. CKA quick reference

```bash
# Generate YAML without creating a Pod
kubectl run bee --image=nginx --dry-run=client -o yaml > bee.yaml

# Inspect and edit
cat bee.yaml
vim bee.yaml

# Apply and verify
kubectl apply -f bee.yaml
kubectl get pods -o wide
kubectl describe pod bee

# Inspect the live manifest
kubectl get pod bee -o yaml
```

**Recommended workflow:** generate a starter manifest when useful, edit only the required fields, apply it, and verify the result. Understand the YAML structure rather than memorizing boilerplate.


## 12. Common Kubernetes YAML manifest templates

These are starter templates for CKA practice. Change names, images, ports, labels and resource values to match the task. Apply each file with `kubectl apply -f <file>.yaml`.

### 12.1 Pod — `pod.yaml`

A Pod runs one or more containers. This example has one Nginx container.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
```

### 12.2 Deployment — `deployment.yaml`

A Deployment manages ReplicaSets and keeps the requested number of Pods running. The selector must match the Pod-template labels.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

### 12.3 Service — `service.yaml`

A Service provides a stable network endpoint for matching Pods. Its selector must match the Pod labels.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

### 12.4 Namespace — `namespace.yaml`

A Namespace provides a logical scope for namespaced resources.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

To create a resource in this Namespace, set `metadata.namespace: dev` in that resource, or use `kubectl apply -n dev -f <file>.yaml` where appropriate.

### 12.5 ResourceQuota — `resourcequota.yaml`

A ResourceQuota limits aggregate resource requests and limits across a Namespace. This example allows up to 4 CPU cores of requests, 4Gi of memory requests, 10 CPU cores of limits and 10Gi of memory limits.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 4Gi
    limits.cpu: "10"
    limits.memory: 10Gi
```

### 12.6 LimitRange — `limitrange.yaml`

A LimitRange sets per-container or per-Pod defaults and constraints inside a Namespace. This example applies to each Container.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: 512Mi
      defaultRequest:
        cpu: "250m"
        memory: 256Mi
      min:
        cpu: "100m"
        memory: 128Mi
      max:
        cpu: "1"
        memory: 1Gi
```

### 12.7 ConfigMap — `configmap.yaml`

A ConfigMap stores non-confidential configuration data.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "dev"
  LOG_LEVEL: "info"
```

### 12.8 Secret — `secret.yaml`

A Secret stores sensitive values. The values in this example are base64-encoded placeholders, not real credentials. Base64 is encoding, not encryption; protect access to Secrets and use appropriate cluster encryption and RBAC.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  username: dXNlcg==
  password: cGFzc3dvcmQ=
```

### 12.9 Pod with resource requests and limits

Resource requests are used by the scheduler when placing a Pod. Limits constrain container usage: CPU is throttled at its limit; memory-limit breaches can result in OOM termination.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
spec:
  containers:
    - name: app
      image: nginx:1.25
      resources:
        requests:
          cpu: "250m"
          memory: 128Mi
        limits:
          cpu: "500m"
          memory: 256Mi
```

### 12.10 Apply and verify templates

```bash
# Create or update a resource from a manifest
kubectl apply -f pod.yaml

# Apply all YAML files in a directory
kubectl apply -f ./manifests/

# Check resources in a Namespace
kubectl get all -n dev

# Inspect a specific resource
kubectl describe deployment nginx-deployment

# View the live YAML
kubectl get deployment nginx-deployment -o yaml

# Validate against the API server without persisting
kubectl apply --dry-run=server -f deployment.yaml
```

### Manifest checklist

- Check `apiVersion` and `kind`.
- Check `metadata.name` and `metadata.namespace` where needed.
- Check indentation and list hyphens.
- For Deployments, make `spec.selector.matchLabels` match `spec.template.metadata.labels`.
- For Services, make `spec.selector` match the target Pod labels.
- Put container settings under `spec.template.spec.containers` for a Deployment, and under `spec.containers` for a Pod.
- Do not put runtime-generated `status` fields in manifests.
- Never commit real passwords, tokens, private keys or other credentials.


## 13. CKA troubleshooting — exact locations to inspect

When a Pod is not healthy, use this quick navigation rather than reading the entire output.

### First-pass commands

```bash
# Current Pod status and restart count
kubectl get pods -o wide

# Detailed Pod information, container state, resources and Events
kubectl describe pod <pod-name>

# Logs from the previous crashed container instance
kubectl logs <pod-name> --previous

# Current resource usage (requires Metrics Server and available metrics)
kubectl top pod <pod-name>
```

### Where to look in `kubectl describe pod`

| Symptom / question | Exact section in output | What to inspect |
|---|---|---|
| Why did the container last stop? | **Containers → Last State → Reason** | e.g. `OOMKilled`, `Error` |
| What is the current container state? | **Containers → State** | `Running`, `Waiting`, `Terminated` and reason |
| What memory limit is configured? | **Containers → Limits** | `memory` |
| What memory request is configured? | **Containers → Requests** | `memory` |
| What command or arguments does it run? | **Containers → Command / Args** | Application startup command and arguments |
| Why could the Pod not schedule or start? | **Events** (at the bottom) | Warning messages and reasons |
| Which Node hosts the Pod? | **Node** near the top | Node name and IP |
| How many times did it restart? | **Containers → Restart Count** | Restart count |

### Common symptoms and next checks

| Symptom | Start here | Follow-up |
|---|---|---|
| `OOMKilled` | `describe` → **Last State → Reason** | Compare **Limits → memory** with application behavior; inspect `kubectl logs <pod> --previous` if useful |
| `CrashLoopBackOff` | `describe` → **State / Last State** | `kubectl logs <pod> --previous`; then inspect Events |
| `ImagePullBackOff` / `ErrImagePull` | **Events** and container image details | Check image name, tag, registry access and pull Secrets |
| `Pending` | **Events** and **Conditions** | Check scheduling errors, requests, taints/tolerations and node selectors |
| `CreateContainerConfigError` | **Events** | Check referenced ConfigMaps, Secrets and volume/configuration names |
| `FailedMount` | **Events** and **Volumes / Mounts** | Check PVC, Secret, ConfigMap and volume configuration |
| `Error` with non-zero exit code | **Last State → Exit Code / Reason** | Check previous container logs and startup command |

### Example: identify OOMKilled

In the elephant practice question, the relevant output was:

```text
Last State:
  Terminated:
    Reason: OOMKilled
    Exit Code: 137

Limits:
  memory: 10Mi

Requests:
  memory: 5Mi

Args:
  --vm
  1
  --vm-bytes
  15M
  --vm-hang
  1
```

Interpretation:

- **Last State → Reason: OOMKilled** is the direct evidence for the quiz answer.
- **Limits → memory: 10Mi** is the configured container memory limit.
- **Args → --vm-bytes 15M** shows the stress program was instructed to allocate 15M. This is an application argument, not a live memory-usage measurement.
- `kubectl top pod elephant` reports current usage only when Metrics Server is available and metrics can be collected; a rapidly crashing container may not remain visible long enough.

### Exam shortcut

1. Run `kubectl get pods` to identify the failing Pod.
2. Run `kubectl describe pod <pod-name>`.
3. For a crash, go directly to **Last State → Reason**.
4. For scheduling or startup problems, inspect **Events**.
5. For application-level details, use `kubectl logs <pod-name> --previous`.

Remember: `CrashLoopBackOff` is a waiting/back-off status; `OOMKilled` is a container termination reason. A Pod can show `CrashLoopBackOff` while its previous container's Last State reason is `OOMKilled`.


## 14. Replace an immutable Pod after an edit fails

Some Pod fields, including container resource requests and limits, cannot be changed on an existing Pod. If `kubectl edit pod <name>` reports that the Pod is invalid because an immutable field was changed, the edited temporary file may still be available at the path shown in the error.

Example workflow:

```bash
kubectl edit pod elephant
# Edit the required field, for example memory limit: 10Mi -> 20Mi.
# If Kubernetes rejects the update, note the temporary YAML path
# printed by kubectl, for example /tmp/kubectl-edit-3140034511.yaml.

# Recreate the Pod from that edited file:
kubectl replace --force -f /tmp/kubectl-edit-3140034511.yaml

# Verify:
kubectl get pod elephant
kubectl describe pod elephant
```

Important syntax:

- Correct: `kubectl replace --force -f <file.yaml>`
- Incorrect: `kubectl replace pod --force -f <file.yaml>`
- When `-f` supplies the manifest, do not add a separate resource type/name argument.
- Use the exact temporary file path printed in your own terminal; the filename changes between edits.

`kubectl replace --force` deletes and recreates the resource from the supplied manifest. This causes a brief outage and a new Pod identity (UID). Use it only when recreation is acceptable and preserve all required configuration. For a standalone Pod, verify that it becomes healthy after recreation. For a Deployment-managed Pod, normally update the Deployment's Pod template instead of force-replacing an individual managed Pod.

Alternative manual workflow:

```bash
kubectl get pod elephant -o yaml > elephant.yaml
# Edit elephant.yaml into a clean manifest: remove status and server-generated
# metadata such as uid, resourceVersion, creationTimestamp and managedFields.
kubectl delete pod elephant
kubectl apply -f elephant.yaml
```

Exam reminder: `kubectl edit` failing does not mean the intended value was wrong; it may mean the field is immutable. Read the validation error, then recreate using the edited temporary file when appropriate.


## 15. Static Pods — CKA hands-on lab

### Core concept

A Static Pod is managed directly by the Kubelet on one specific Node from a local Pod manifest file. The Kubelet watches its configured static Pod manifest directory and creates/reconciles the Pod from files in that directory.

- Static Pods are not scheduled by the kube-scheduler.
- The Node whose Kubelet watches the manifest directory is the Node where the Static Pod runs.
- The API server may show a **Mirror Pod** for a Static Pod. The mirror is a representation; the Kubelet manages the actual Static Pod locally.
- Deleting the Mirror Pod with `kubectl delete pod` does not remove the local manifest. The Kubelet recreates the Pod while the manifest remains.
- To remove a Static Pod permanently, remove its manifest file from the active static Pod path on that Node.

### Default path versus configured path

For kubeadm, the usual default static Pod manifest directory is:

```bash
/etc/kubernetes/manifests
```

This is **not universal**. The active path is configured for each Kubelet. Find the Kubelet config path from its process arguments:

```bash
ps aux | grep kubelet
```

For example, if the process includes:

```text
--config=/var/lib/kubelet/config.yaml
```

Inspect the configured static Pod path:

```bash
grep -i staticPodPath /var/lib/kubelet/config.yaml
```

Example from the node01 lab:

```yaml
staticPodPath: /etc/just-to-mess-with-you
```

Always inspect the config on the **Node that hosts the Static Pod**. Do not assume every Node uses the kubeadm default path.

### Create a Static Pod (lab example)

Task: create a Static Pod named `static-busybox` on the controlplane Node, using image `busybox`, in the `default` namespace, running `sleep 1000`.

Generate a starter manifest without creating a normal Pod:

```bash
kubectl run static-busybox --image=busybox --dry-run=client -o yaml --command -- sleep 1000 > static-busybox.yaml
```

Edit and check the manifest. The key Pod fields should include:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-busybox
  namespace: default
spec:
  containers:
    - name: static-busybox
      image: busybox
      command: ["sleep", "1000"]
  restartPolicy: Never
```

The file is made into a Static Pod manifest by placing it in the **active manifest directory watched by the controlplane Kubelet**. In this lab, the controlplane used `/etc/kubernetes/manifests/`:

```bash
cp static-busybox.yaml /etc/kubernetes/manifests/
kubectl get pods -A -o wide
```

The Pod appeared as `static-busybox-controlplane` in the `default` namespace, with Node `controlplane`. Kubelet appends the Node name to the Static Pod's visible Pod name.

Important:
- `--dry-run=client -o yaml` only generates YAML; it does not create a Pod.
- Do not use `kubectl apply -f` or `kubectl create -f` to create this Static Pod. The Kubelet creates it after the manifest is placed in its configured directory.
- `nodeName` is not required when the manifest is placed in the target Node's active static Pod directory; that Node's Kubelet owns the manifest.
- Add resource requests/limits only when the task asks for them.

### Verify and remove a Static Pod

Check Pod name, namespace, status and Node:

```bash
kubectl get pods -A -o wide
```

Delete the visible Pod through the API:

```bash
kubectl delete pod static-busybox-controlplane
```

If the manifest file remains, the Kubelet recreates the Static Pod. To remove it permanently, delete the corresponding manifest file on the Node:

```bash
rm <active-staticPodPath>/static-busybox.yaml
```

### Lab question: find and delete only static-greenbox on node01

The lab had two Nodes, `controlplane` and `node01`. The task was to delete `static-greenbox` only and leave `static-busybox` in place.

1. Identify the Node hosting the Static Pod:

   ```bash
   kubectl get pods -A -o wide
   ```

2. SSH to the Node shown in the `NODE` column (in this task, `node01`):

   ```bash
   ssh node01
   ```

3. Do not assume `/etc/kubernetes/manifests` is active. On node01, that directory was empty. Inspect the Kubelet process:

   ```bash
   ps aux | grep kubelet
   ```

4. Read the config path shown by the Kubelet process. In this lab it was:

   ```bash
   cat /var/lib/kubelet/config.yaml
   ```

5. Find the active directory:

   ```bash
   grep -i staticPodPath /var/lib/kubelet/config.yaml
   ```

   The lab's node01 config showed:

   ```yaml
   staticPodPath: /etc/just-to-mess-with-you
   ```

6. List that directory, identify the manifest for `static-greenbox`, and remove **only that file**:

   ```bash
   ls -l /etc/just-to-mess-with-you/
   rm /etc/just-to-mess-with-you/<static-greenbox-manifest>.yaml
   ```

7. Return to controlplane with `exit`, then verify:

   ```bash
   kubectl get pods -A -o wide
   ```

   Confirm `static-greenbox-node01` is gone and `static-busybox-controlplane` remains.

### Exam shortcuts and traps

- `staticPodPath` in the Kubelet configuration is the source of truth for the active manifest directory.
- The path can differ between Nodes; inspect the Node that hosts the target Static Pod.
- `ls -l <directory> | wc -l` counts the `total` header too. For a simple file count, use `ls -1 <directory> | wc -l`.
- A file named `static-busybox.yaml` in the active manifest directory results in a visible Pod name such as `static-busybox-controlplane`.
- `kubectl delete pod` removes the Mirror Pod, not the local manifest; the Kubelet recreates the Static Pod.
- Removing the manifest file from the active path is the durable removal method.
- Be careful to delete only the requested manifest; do not remove other control-plane manifests.

## 16. PriorityClass and Pod preemption — CKA hands-on lab

### Core concepts

A **PriorityClass** is a cluster-scoped resource that defines a numeric priority for Pods. A Pod refers to it through `spec.priorityClassName`.

- Higher numeric value means higher scheduling priority.
- PriorityClass is cluster-scoped; it is not created inside a Namespace.
- `globalDefault: true` makes a PriorityClass the default for Pods that do not specify `priorityClassName`. If no global default applies, a Pod's priority is normally `0`.
- The API server's priority admission controller resolves `priorityClassName` and populates the Pod's numeric `spec.priority`.
- A Pod's priority cannot be changed in place. To change it, recreate the Pod with the new PriorityClass.
- Priority does not add Node capacity. Preemption may evict lower-priority Pods when that makes room for a higher-priority Pod.

### Built-in PriorityClasses

Kubernetes provides these built-in classes:

| Name | Value |
|---|---:|
| `system-cluster-critical` | `2000000000` |
| `system-node-critical` | `2000001000` |

Both use `PreemptLowerPriority` as their preemption policy. These values are in the system-reserved range; ordinary custom PriorityClass values must not exceed `1000000000`.

Inspect PriorityClasses:

```bash
kubectl get priorityclass
kubectl describe priorityclass system-node-critical
```

### Create custom PriorityClasses

Example: create `high-priority` with value `100000`, preempt lower-priority Pods, and do not make it the global default.

```bash
kubectl create priorityclass high-priority \
  --value=100000 \
  --preemption-policy=PreemptLowerPriority
```

The `--global-default` flag defaults to `false`, so it can be omitted when the task says not to make the class a global default. `--description` is optional unless the task asks for a description.

Create a lower-priority class:

```bash
kubectl create priorityclass low-priority --value=1000
```

Verify:

```bash
kubectl get priorityclass
kubectl describe priorityclass high-priority
```

Important: `PriorityClass.value` is immutable. If it was created with the wrong value, delete and recreate the PriorityClass with the correct value. Do not expect `kubectl edit` or ordinary `kubectl replace` to update it.

### Create Pods that use a PriorityClass

`kubectl run` does not provide a `--priorityclass` flag. Generate a starter Pod manifest, add `priorityClassName` under `spec`, then create the Pod.

```bash
kubectl run low-prio-pod --image=nginx --dry-run=client -o yaml > low-prio-pod.yaml
vim low-prio-pod.yaml
```

Relevant manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: low-prio-pod
spec:
  priorityClassName: low-priority
  containers:
    - name: nginx
      image: nginx
```

Create it:

```bash
kubectl create -f low-prio-pod.yaml
```

A Pod can use a different class by setting `spec.priorityClassName: high-priority`.

Verify the class and resolved numeric priority:

```bash
kubectl get pods -o custom-columns="NAME:.metadata.name,CLASS:.spec.priorityClassName,PRIORITY:.spec.priority"
```

Example:

```text
NAME           CLASS           PRIORITY
high-prio-pod  high-priority   100000
low-prio-pod   low-priority    1000
```

Remember the distinction:
- `kubectl get priorityclass` lists PriorityClass definitions.
- `kubectl get pods` lists Pods.
- Pods do not appear in the PriorityClass list; inspect `spec.priorityClassName` on the Pod to see which class they use.

### Preemption lab: why a Pod remains Pending

In the lab, `critical-app` had no PriorityClass, so its priority was `0`. The `low-app` Pod used `low-priority` (value `1000`) and occupied most of the available Node memory. The higher-priority `low-app` could not be preempted by `critical-app`.

Inspect the Pod and its scheduling Events:

```bash
kubectl describe pod critical-app
```

A relevant Event was similar to:

```text
FailedScheduling
Insufficient memory
No preemption victims found for incoming pod
```

Interpretation: the incoming Pod had no higher priority than the existing workload, so it could not evict that lower-priority-class Pod.

### Change a Pod's PriorityClass: delete and recreate

The final lab task was to make `critical-app` use `high-priority` and reach Running.

1. Export the existing Pod manifest:

   ```bash
   kubectl get pod critical-app -o yaml > critical-app.yaml
   ```

2. Edit the manifest:
   - Add `priorityClassName: high-priority` under `spec`.
   - Remove the existing numeric `priority: 0` field. The API server will populate the correct numeric value from the PriorityClass.
   - Preserve the required container configuration. Remove server-generated metadata and status if preparing a clean manifest from a full live export.

3. Delete and recreate the Pod:

   ```bash
   kubectl delete pod critical-app
   kubectl create -f critical-app.yaml
   ```

4. Verify:

   ```bash
   kubectl get pods
   kubectl describe pod critical-app
   kubectl get pod critical-app -o jsonpath='{.spec.priorityClassName}{" "}{.spec.priority}{"\n"}'
   ```

With the higher priority, the scheduler can preempt a lower-priority Pod (the lab's `low-app`) to make enough room for `critical-app`. Confirm the actual result with `kubectl get pods`; preemption depends on whether evicting eligible Pods makes the incoming Pod schedulable.

### Exam shortcuts and traps

- PriorityClass is **cluster-scoped**; Pod is **namespaced**.
- Pod field: `spec.priorityClassName`.
- The numeric `spec.priority` is populated by Kubernetes; do not manually set a conflicting value.
- `kubectl run` has no `--priorityclass` option. Generate YAML with `--dry-run=client -o yaml`, add the field, and create/apply the manifest.
- `globalDefault` defaults to `false` for a newly created PriorityClass unless specified otherwise.
- `PreemptLowerPriority` allows a higher-priority Pod to preempt eligible lower-priority Pods; `Never` prevents that Pod from preempting others.
- Preemption is not guaranteed to make a Pod schedulable. The scheduler considers whether removing eligible victims will satisfy the incoming Pod's scheduling requirements.
- `PriorityClass.value` and a Pod's assigned priority are not edited in place; recreate the relevant resource when the task requires a different value or class.
- `kubectl replace --force -f <file.yaml>` deletes and recreates a resource. Use it only when the disruption is acceptable. For this lab, an explicit delete followed by create made the Pod recreation steps clear.


## 17. Multiple Schedulers — CKA hands-on lab

### Core concepts

A Kubernetes cluster can run more than one scheduler. A Pod can select a specific scheduler by setting `spec.schedulerName`.

- The default scheduler name is `default-scheduler` when no custom scheduler is specified.
- A Pod that sets `schedulerName: my-scheduler` is handled by the custom scheduler named `my-scheduler`.
- The `schedulerName` field belongs under the Pod's `spec`, not under `metadata`.
- The custom scheduler must be running and configured with a matching scheduler profile.

### Deploy a custom scheduler using the live default scheduler image

The lab required the custom scheduler to use exactly the same image as the default scheduler. Because the Kubernetes version can change during cluster upgrades, read the image from the live default scheduler Pod instead of hard-coding a version.

Get the current image:

```bash
kubectl get pod kube-scheduler-controlplane -n kube-system -o jsonpath='{.spec.containers[0].image}'
```

Inspect the provided manifest:

```bash
cat /root/my-scheduler.yaml
```

Update the container `image:` in `/root/my-scheduler.yaml` with the exact image returned by the live Pod, then apply the manifest:

```bash
kubectl apply -f /root/my-scheduler.yaml
```

Verify the custom scheduler Pod:

```bash
kubectl get pods -n kube-system
```

The lab noted that the custom scheduler may take approximately 15–30 seconds to reach `Running`.

### Configure a Pod to use the custom scheduler

The final lab task used the provided manifest `/root/nginx-pod.yaml`. Add `schedulerName: my-scheduler` under `spec`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  schedulerName: my-scheduler
  containers:
    - image: nginx
      name: nginx
```

Create the Pod in the default Namespace:

```bash
kubectl apply -f /root/nginx-pod.yaml
```

Verify status and Node placement:

```bash
kubectl get pods -A -o wide
kubectl describe pod nginx
```

### Lab result

The lab's final check passed both requirements:

- **Uses custom scheduler:** passed.
- **Status: Running:** passed.

The terminal output showed the `my-scheduler` Pod Running in `kube-system` and the `nginx` Pod Running in the `default` Namespace.

### Exam shortcuts and traps

- **Trigger words:** custom scheduler, scheduler name, exact same image as default scheduler.
- Use the live default scheduler image with the JSONPath command; do not hard-code a version.
- Put `schedulerName` under Pod `spec`.
- The scheduler name in the Pod must match the custom scheduler's configured profile name.
- Applying the scheduler manifest deploys the scheduler; applying the Pod manifest creates the workload. They are separate steps.
- A Pod can remain Pending if its selected scheduler is unavailable or cannot schedule it. Inspect Pod Events and scheduler logs when troubleshooting.
- Wait for the custom scheduler and workload Pod to become Running before checking the lab.

