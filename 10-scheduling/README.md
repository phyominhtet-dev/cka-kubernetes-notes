# 10 – Scheduling

CKA Scheduling notes based on the KodeKloud curriculum and hands-on practice.

## Progress

- [x] Lessons completed: 2/39 (Manual Scheduling; Labels and Selectors)
- Status: In progress
- Lab: Ubuntu 24, k3d, kubectl; KodeKloud hands-on lab

## Study format

Each topic includes:
1. Concept (English + Myanmar)
2. Practical Kubernetes examples
3. Commands explained step by step
4. YAML manifests where relevant
5. CKA exam shortcuts and common traps
6. Independent practice before asking for help

> Progress is updated only after the lesson and its required practice/lab have been completed and verified.

---

## 01 – Manual Scheduling

### Core concepts

- Normally, the `kube-scheduler` watches for Pods that do not yet have a Node assignment, selects a suitable Node, and binds the Pod.
- `spec.nodeName` directly assigns a Pod to a named Node. This bypasses normal scheduler selection.
- If the scheduler is unavailable and a Pod has no `nodeName`, the Pod generally remains unscheduled (`Pending`, with `Node: <none>`).
- `Pending` does not always mean a scheduling failure. Inspect Pod Events and conditions; a Pod may already have a Node assignment but still be waiting for image/container setup.
- A manually specified Node must exist and be able to run the Pod.

### Direct manual scheduling manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
    - name: nginx
      image: nginx
  nodeName: node01
```

### Binding API concept

An alternative is to create the Pod without `nodeName`, then submit a `Binding` object to the API server. In the Binding object:

- `metadata.name` is the Pod name.
- `target.kind: Node` identifies the target resource type.
- `target.name` is the Node name.

The Binding API performs the binding operation; the Pod manifest does not need a `spec.nodeName` field added afterward. This is mainly important to understand conceptually for the exam; direct `nodeName` is simpler for manual assignment.

Example Binding object:

```yaml
apiVersion: v1
kind: Binding
metadata:
  name: nginx
target:
  apiVersion: v1
  kind: Node
  name: node02
```

### Useful commands

```bash
# List Nodes
kubectl get nodes

# Inspect Pod assignment, status, and events
kubectl get pod nginx -o wide
kubectl describe pod nginx

# Delete and recreate when changing the immutable nodeName field
kubectl delete pod nginx
kubectl apply -f nginx.yaml
```

### Troubleshooting Pending Pods

Start with:

```bash
kubectl get pod <pod-name> -o wide
kubectl describe pod <pod-name>
```

Inspect the `Events` section. Common scheduling causes include insufficient CPU/memory, node selector or affinity mismatch, taints without matching tolerations, unavailable Nodes, or an unavailable scheduler.

To check for a scheduler Pod in a kubeadm-style control plane:

```bash
kubectl get pods -n kube-system | grep scheduler
```

No matching output is a clue, not by itself complete proof in every Kubernetes distribution. Check the control-plane setup as appropriate.

### CKA exam reminders

- `nodeName`: direct assignment; bypasses scheduler selection.
- `nodeSelector`: label-based constraint; normal scheduler still makes the Node selection.
- If the target Node is unavailable or unsuitable, a Pod with a manually specified `nodeName` may not become Running.
- When changing `nodeName`, delete and recreate the Pod; it is not an ordinary mutable Pod field.

### Practice status

- [x] KodeKloud manual scheduling lab completed.
- [x] Identified that a Pod remained Pending because the scheduler was absent while Nodes were Ready.
- [x] Manually assigned the Pod first to `node01`, then to `controlplane` using `nodeName`.

---

## 02 – Labels and Selectors

### Labels

Labels are key/value metadata used to identify and group Kubernetes objects. Label selectors can filter resources.

Example:

```yaml
metadata:
  labels:
    app: payment
    env: prod
    bu: finance
    tier: frontend
```

### Label selectors

Use `-l` or `--selector` before the selector expression:

```bash
# List Pods with env=dev
kubectl get pods -l env=dev

# List Pods with bu=finance
kubectl get pods -l bu=finance

# Match all three labels (AND)
kubectl get pods -l env=prod,bu=finance,tier=frontend
```

Comma-separated equality requirements are AND conditions: every listed key/value pair must match.

Count matching Pods:

```bash
kubectl get pods -l env=dev --no-headers | wc -l
```

- `--no-headers` removes the column header.
- `|` (pipe) sends the first command's output to the next command.
- `wc -l` counts output lines.

Count multiple resource types matching a label:

```bash
kubectl get pods,rs,svc -l env=prod --no-headers | wc -l
```

Remember the selector syntax: `-l <key>=<value>`. For example, `-l bu=finance`, not `get pods bu=finance`.

### Annotations

Annotations store additional metadata about an object, such as build information, owner details, or a source-control commit reference. They are not used by Kubernetes label selectors.

```yaml
metadata:
  labels:
    app: payment
  annotations:
    buildversion: "1.34"
    owner: "payment-team"
```

**Exam shortcut:** Labels = identify/select; Annotations = additional information.

### ReplicaSets

A ReplicaSet maintains the desired number of matching Pods.

Important fields:

- `spec.replicas`: desired Pod count.
- `spec.selector.matchLabels`: identifies the Pods the ReplicaSet manages.
- `spec.template.metadata.labels`: labels applied to Pods created from the template.
- `spec.template.spec`: Pod specification, including containers and images.

Example:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: simple-webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: App1
  template:
    metadata:
      labels:
        app: App1
        function: Front-end
    spec:
      containers:
        - name: simple-webapp
          image: simple-webapp
```

The selector must match the Pod template labels. If they do not match, the API server rejects the ReplicaSet definition. A ReplicaSet can create replacement Pods when a managed Pod is deleted, to restore the desired replica count.

For a ReplicaSet manifest with a mismatched selector/template label, make the labels consistent, then create it:

```bash
kubectl create -f replicaset-definition.yaml
kubectl get rs
kubectl get pods
```

Use `kubectl apply -f <file>` when you want to create or update declarative configuration. `kubectl replace -f <file>` replaces an existing resource; it does not create a resource that does not exist.

### Practice status

- [x] KodeKloud Labels and Selectors lab completed (5 questions).
- [x] Filtered Pods using `env=dev` and counted 7 matches.
- [x] Filtered Pods using `bu=finance` and counted 6 matches.
- [x] Counted matching `prod` resources across Pods, ReplicaSets, and Services (7 total in this lab).
- [x] Used combined label selectors for `env=prod,bu=finance,tier=frontend`.
- [x] Fixed a ReplicaSet selector/template label mismatch and created the ReplicaSet with 2 replicas.
- [x] Reviewed Labels vs Annotations and the ReplicaSet replacement behavior.

---

## Independent practice routine

Before asking for help:

1. Read the task and identify the Kubernetes object, namespace, labels, and desired state.
2. Write the command or YAML from memory.
3. Run it and inspect the exact error or output.
4. Use `kubectl get`, `kubectl describe`, `kubectl logs`, and Events as appropriate.
5. Explain the cause and fix in your own words.
6. Ask for a review only after attempting the task independently.

Do not mark a topic complete just because the video was watched. Completion means the concept can be explained and the required lab can be performed without step-by-step prompting.
