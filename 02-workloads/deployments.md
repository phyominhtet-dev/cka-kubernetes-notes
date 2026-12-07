# Deployments

## Core concept

A Deployment provides declarative management for a set of application Pods. It manages ReplicaSets, and those ReplicaSets manage Pods.

```text
Deployment
└── ReplicaSet
    └── Pods
```

Deployments are commonly used when you need to scale an application and manage rollout/rollback behavior.

## Create a Deployment

```bash
kubectl create deployment nginx-app --image=nginx --replicas=3
kubectl get deployments
kubectl get rs
kubectl get pods
```

Generate a starter manifest:

```bash
kubectl create deployment nginx-app --image=nginx --replicas=3 --dry-run=client -o yaml
```

## Selector and Pod template

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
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

The values under `spec.selector.matchLabels` must match the labels under `spec.template.metadata.labels`. The Deployment selector is immutable after creation in the normal Deployment API.

## Scaling and inspection

```bash
kubectl scale deployment <deployment-name> --replicas=5
kubectl get deployments
kubectl get rs
kubectl get pods
kubectl describe deployment <deployment-name>
```

## Labels and ownership

A Deployment manages ReplicaSets. A ReplicaSet manages Pods. The selectors determine which resources are eligible for management/adoption. Do not rely on resource names to establish ownership; inspect selectors and owner references.

Useful inspection:

```bash
kubectl describe rs <replicaset-name>
kubectl get rs <replicaset-name> -o yaml
kubectl get pods --show-labels
```

## Rollout and rollback commands

These commands are useful for the next Deployment study tasks:

```bash
kubectl rollout history deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name>
```

Rolling update and rollback lessons were still pending in the progress notes when this repository was initialized. Practice and verify these operations in the lab before marking them complete.
