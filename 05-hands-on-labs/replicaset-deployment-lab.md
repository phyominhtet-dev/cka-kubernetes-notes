# Hands-on Lab: ReplicaSets and Deployments

## ReplicaSet scaling exercise

Completed actions:

1. Created a ReplicaSet with 3 Pods.
2. Scaled from 3 to 4 replicas and verified 4/4 Ready.
3. Scaled from 4 to 2 replicas and verified 2/2 Ready.
4. Corrected an invalid image reference from `busybox777` to `busybox`.
5. Updated the Pod template and verified replacement Pods became Running.
6. Scaled a ReplicaSet using a manifest:

```bash
kubectl scale --replicas=5 -f new-replica-set.yaml
```

Five Pods were verified Running after the scale operation.

## Deployment and ReplicaSet ownership exercise

The exercise demonstrated that controllers use labels/selectors to identify managed Pods, not resource names.

A standalone ReplicaSet's Pod labels matched a Deployment selector. The Deployment adopted the eligible orphan ReplicaSet. The Deployment controller then reconciled the workload according to the Deployment's own Pod template: the adopted ReplicaSet was scaled down and the Deployment created a ReplicaSet for its template.

The workloads were later given distinct selectors (for example, `app=myapp,type=front-end` versus `app=old-app`) to keep them separate.

## Verification commands

```bash
kubectl get deployments
kubectl get rs
kubectl get pods --show-labels
kubectl describe rs <replicaset-name>
kubectl get rs <replicaset-name> -o yaml
```

During the exercise, the final observed state included three Deployment Pods and three standalone ReplicaSet Pods (six application Pods in total), all Running.

## Lessons

- Deployment → ReplicaSet → Pod is the workload ownership chain.
- ReplicaSets maintain the desired count of selected Pods.
- Selectors match labels; names do not establish ownership.
- Avoid overlapping selectors between independent workloads.
- Inspect owner references and selectors before changing or deleting controllers.
- Selector fields are immutable/restricted in these workload APIs; plan replacement carefully.
