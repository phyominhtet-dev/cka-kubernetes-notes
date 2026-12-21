# 10 – Scheduling

CKA Scheduling notes based on the KodeKloud curriculum and hands-on practice.

## Progress

- [x] Lessons completed: 3/39 (Manual Scheduling; Labels and Selectors; Taints and Tolerations)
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


---

## 03 – Taints and Tolerations

### Core concepts

- A **taint** is applied to a Node. It repels Pods that do not have a matching toleration.
- A **toleration** is configured on a Pod. It allows the Pod to be considered for Nodes with matching taints; it does not guarantee placement on that Node.
- A toleration does not force a Pod onto a Node. Other scheduling requirements still apply.
- `NoSchedule`: new Pods without a matching toleration are not scheduled onto the tainted Node. Existing Pods are not evicted just because this taint is added.
- `PreferNoSchedule`: the scheduler tries to avoid the Node, but it is a soft preference.
- `NoExecute`: affects scheduling and can evict already-running Pods that do not tolerate the taint (subject to `tolerationSeconds`, if specified).

### Taint and toleration matching

Node taint used in the hands-on lab:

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

- With `operator: Equal`, key, value, and effect must match.
- With `operator: Exists`, the key and effect must match; the value is not specified.
- The toleration field is plural: `tolerations`, and it is a list (use `-`).

### Useful commands

```bash
# Inspect a Node's taints
kubectl describe node node01 | grep -i taint

# Add a taint
kubectl taint nodes node01 spray=mortein:NoSchedule

# Remove a taint by its key
kubectl taint nodes node01 spray-

# Generate a Pod manifest without creating the Pod
kubectl run bee --image=nginx --dry-run=client -o yaml > bee.yaml

# Apply the edited manifest and verify
kubectl apply -f bee.yaml
kubectl get pods -o wide
kubectl describe pod bee
```

To remove a taint, use the exact full key shown by `kubectl describe node`. In the lab, the control-plane taint key was `node-role.kubernetes.io/control-plane`; the shorter `control-plane` string was not the full key.

### Lab observations

- Confirmed that `node01` initially had no taint, then added `spray=mortein:NoSchedule`.
- Created `mosquito` with the `nginx` image and no matching toleration. It remained Pending while both available Nodes had `NoSchedule` taints.
- Inspected the `controlplane` Node and found `node-role.kubernetes.io/control-plane:NoSchedule`.
- Removed that control-plane taint using its full key. The `mosquito` Pod subsequently became Running on an eligible Node.
- Generated `bee.yaml` with `kubectl run --dry-run=client -o yaml`, added the matching `spray=mortein:NoSchedule` toleration, applied it, and verified that `bee` became Running.
- The KodeKloud lab accepted the checks for the Pod name/image, toleration key/value/effect, and Running status.

### CKA exam reminders

- Taint = Node-side rule; toleration = Pod-side permission.
- Toleration means “allowed,” not “must be scheduled here.”
- `NoSchedule` blocks new non-tolerating Pods; it does not evict existing Pods.
- `PreferNoSchedule` is a soft avoidance preference.
- `NoExecute` can evict non-tolerating Pods already running on the Node.
- When removing a taint, copy the complete key from `kubectl describe node` and append `-`.

### Practice status

- [x] Completed the KodeKloud Taints and Tolerations hands-on lab (12 questions).
- [x] Inspected Node taints with `kubectl describe node`.
- [x] Added and removed Node taints.
- [x] Created a Pod without a toleration and observed Pending scheduling behavior.
- [x] Generated a Pod YAML using `--dry-run=client -o yaml`.
- [x] Added a matching `Equal` toleration and verified the Pod reached Running.


---

## 04 – Node Selectors and Node Affinity

### Node Selector

- A `nodeSelector` is a simple Pod-level scheduling constraint based on exact Node label key/value matches.
- The scheduler places the Pod only on a Node that has all specified labels. If no Node matches, the Pod remains Pending.

```yaml
spec:
  nodeSelector:
    size: Large
```

Useful commands:

```bash
kubectl get nodes --show-labels
kubectl label nodes node01 color=blue
kubectl get nodes node01 --show-labels
kubectl get pods -o wide
```

### Node Affinity

Node Affinity is more expressive than `nodeSelector`. Common operators include `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, and `Lt`.

For a Deployment, Node Affinity belongs under `spec.template.spec`, because it is part of the Pod specification.

Example using a required rule and an exact label value:

```yaml
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: color
                    operator: In
                    values:
                      - blue
      containers:
        - name: nginx
          image: nginx
```

- `requiredDuringSchedulingIgnoredDuringExecution` is a hard scheduling requirement. If no Node matches, the Pod cannot be scheduled.
- `preferredDuringSchedulingIgnoredDuringExecution` is a soft preference.
- `IgnoredDuringExecution` means changing/removing the matching label after scheduling does not evict the already-running Pod.
- `In` checks whether the label value is one of the listed values.
- `Exists` checks whether the label key exists. Do not include `values` with `Exists`.

### Verified KodeKloud practice

**Blue Deployment – node01 only**

- Ensured Node `node01` had label `color=blue`.
- Configured Deployment `blue` with required Node Affinity: key `color`, operator `In`, value `blue`.
- Verified all 3 `blue` Pods were Running on `node01`.

**Red Deployment – controlplane only**

Task requirements:
- Deployment: `red`
- Image: `nginx`
- Replicas: `2`
- Node Affinity: `requiredDuringSchedulingIgnoredDuringExecution`
- Match expression key: `node-role.kubernetes.io/control-plane`
- Operator: `Exists`

Manifest structure:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: red
spec:
  replicas: 2
  selector:
    matchLabels:
      app: red
  template:
    metadata:
      labels:
        app: red
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role.kubernetes.io/control-plane
                    operator: Exists
      containers:
        - name: nginx
          image: nginx
```

Verification:

```bash
kubectl get pods -o wide
```

Observed:
- Both `red` Pods were `1/1 Running` on `controlplane`.
- All 3 `blue` Pods were `1/1 Running` on `node01`.
- KodeKloud Question 8/8 passed all checks, including the Node Affinity type, key, and operator.

### CKA exam reminders

- `nodeSelector` = simple exact key/value matching.
- Node Affinity = more expressive label-based scheduling rules.
- `required...` = hard rule; `preferred...` = soft preference.
- `Exists` checks for a label key and takes no `values`.
- In a Deployment, put Pod scheduling configuration under `spec.template.spec`.
- Verify placement with `kubectl get pods -o wide`; read the `NODE` column.

### Practice status

- [x] Practised Node Selector using `color=blue`.
- [x] Configured required Node Affinity with `In` to place `blue` Pods on `node01`.
- [x] Configured required Node Affinity with `Exists` to place `red` Pods on `controlplane`.
- [x] Verified Node placement and passed KodeKloud Scheduling Question 8/8.
