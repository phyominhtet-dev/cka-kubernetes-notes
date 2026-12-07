# ReplicaSets

## Core concept

A ReplicaSet ensures that a specified number of matching Pod replicas are running. If a matching Pod is deleted or becomes unavailable, the ReplicaSet attempts to create a replacement. If there are more matching Pods than desired, it scales them down.

A ReplicaSet is commonly managed by a Deployment rather than created directly for long-term application management.

## Important fields

Example structure:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
```

Three label areas have different purposes:

1. `metadata.labels` — labels on the ReplicaSet object itself.
2. `spec.selector.matchLabels` — labels used to find Pods managed by the ReplicaSet.
3. `spec.template.metadata.labels` — labels applied to Pods created by the ReplicaSet.

The selector must match the Pod template labels. The ReplicaSet's own top-level metadata labels do not select its Pods.

## Scaling

```bash
kubectl get rs
kubectl scale rs <replicaset-name> --replicas=4
kubectl get pods
```

A file-based example:

```bash
kubectl scale --replicas=5 -f new-replica-set.yaml
```

## Selector and adoption behavior

A ReplicaSet selects Pods by labels, not by Pod names. A Deployment can adopt eligible orphan ReplicaSets/Pods whose selectors match its selector. This makes label design important: avoid overlapping selectors between workloads unless adoption is intended.

In the adoption exercise, a standalone ReplicaSet's Pod labels matched a Deployment selector. The Deployment adopted the eligible ReplicaSet; it then reconciled the workload according to the Deployment's own Pod template and scaled the adopted ReplicaSet down while creating a ReplicaSet for its own template.

Use distinct labels/selectors when workloads must remain independent.

## Hands-on results recorded

- Created a ReplicaSet with 3 Pods.
- Scaled 3 → 4 and verified 4/4 Ready.
- Scaled 4 → 2 and verified 2/2 Ready.
- Corrected an invalid image name (`busybox777` to `busybox`), updated the template, and verified replacement Pods were Running.
- Scaled a ReplicaSet from a manifest to 5 replicas and verified five Pods Running.
- In a separate Deployment/ReplicaSet selector exercise, verified three Deployment Pods plus three standalone ReplicaSet Pods (six matching application Pods in total after using distinct selectors).

## Safety note

Selectors are critical to workload ownership. Changing a selector is restricted/immutable for many workload resources, including ReplicaSets and Deployments. Deleting and recreating a controller can affect its managed Pods; inspect ownership and selectors before making changes.
