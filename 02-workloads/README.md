# Kubernetes Workloads

This section records the workload resources covered so far.

## Topics

- [Pods](pods.md) — the smallest deployable unit.
- [ReplicaSets](replicasets.md) — maintain a desired number of matching Pods.
- [Deployments](deployments.md) — manage ReplicaSets and support declarative application updates.

## Ownership relationship

```text
Deployment
└── ReplicaSet
    └── Pod(s)
        └── Container(s)
```

A Deployment manages ReplicaSets. A ReplicaSet maintains the requested number of Pods. Pods run containers.
