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
