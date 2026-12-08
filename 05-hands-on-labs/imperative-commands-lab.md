# Hands-on Lab: Imperative Commands

Notes for the KodeKloud **Lab: Imperative Commands**, based on the tasks and terminal output shared during this lab.

## 1. Create a Pod with a label

**Task:** Pod `redis`, image `redis:alpine`, label `tier=db`.

```bash
kubectl run redis --image=redis:alpine --labels="tier=db"
kubectl get pod redis --show-labels
```

Use `--labels` (plural); the singular `--label` was rejected in the lab.

## 2. Expose the Redis Pod with a ClusterIP Service

**Task:** Service `redis-service`, target Pod `redis`, port `6379`.

```bash
kubectl expose pod redis --port=6379 --name=redis-service
kubectl get svc redis-service
kubectl describe svc redis-service
kubectl get endpoints redis-service
```

Observed Service: `redis-service`, type `ClusterIP`, ClusterIP `10.43.19.247`, port `6379/TCP`. ClusterIP is the default Service type; when `--target-port` is omitted, it defaults to the Service port.

## 3. Create a Deployment with replicas

**Task:** Deployment `webapp`, image `kodekloud/webapp-color`, 3 replicas.

```bash
kubectl create deployment webapp --image=kodekloud/webapp-color --replicas=3
kubectl get deployment webapp
kubectl get pods
kubectl rollout status deployment/webapp
```

The terminal confirmed `deployment.apps/webapp` was created. Its first observed rollout showed `READY 0/3` and `AVAILABLE 0`; creation does not guarantee Pods are already Ready.

## 4. Create a Namespace

**Task:** Namespace `dev-ns`.

```bash
kubectl create namespace dev-ns
kubectl get ns dev-ns
```

The lab first had a typo, `kubctl` (missing `e`). The corrected command returned `namespace/dev-ns created`.

## 5. Create a Deployment in a Namespace

**Task:** Deployment `redis-deploy` in `dev-ns`, image `redis`, 2 replicas.

```bash
kubectl create deployment redis-deploy --image=redis --replicas=2 -n dev-ns
kubectl get deployment redis-deploy -n dev-ns
kubectl get pods -n dev-ns
```

Include the resource type `deployment` after `kubectl create`. The attempted `kubectl create redis-deploy ...` form omitted it and returned `unknown flag: --image`.

## 6. Create a Pod and same-name Service

**Task:** Pod `httpd` with image `httpd:alpine`, plus a ClusterIP Service named `httpd` on port 80.

Two-command method that succeeded:

```bash
kubectl run httpd --image=httpd:alpine
kubectl expose pod httpd --name=httpd --port=80
```

Observed Service: `httpd`, type `ClusterIP`, ClusterIP `10.43.228.14`, port `80/TCP`.

KodeKloud's shorter one-command solution:

```bash
kubectl run httpd --image=httpd:alpine --port=80 --expose
```

Verify:

```bash
kubectl get pod httpd
kubectl get svc httpd
kubectl describe svc httpd
kubectl get endpoints httpd
```

Mistakes corrected during this task:
- `kubectl run httpd image=httpd:alpine` — missing `--` before `image`; use `--image=httpd:alpine`.
- `alpline` — typo; correct tag is `alpine`.
- `kubectl run pod httpd ...` — created a Pod named `pod`; the first argument after `run` is the Pod name.
- `kubectl expose ... --pods=6379` — invalid flag; use `--port=6379`.

## 7. API resource discovery

### Find the HorizontalPodAutoscaler short name

```bash
kubectl api-resources | grep -i horizontal
```

Observed row:

```text
horizontalpodautoscalers   hpa   autoscaling/v2   true   HorizontalPodAutoscaler
```

Short name: `hpa`.

```bash
kubectl get hpa
kubectl get hpa -A
```

### Identify cluster-scoped resources

Among Deployments, Pods, Services and Nodes, the resource that is not namespaced is **Nodes**.

```bash
kubectl api-resources --namespaced=false
```

The lab showed `nodes` with `NAMESPACED=false`. The syntax `--namespaced false` was rejected; use `--namespaced=false`.

## 8. Explore schema fields with kubectl explain

### Explore the Pod containers field

```bash
kubectl explain pod.spec.containers
```

Path: `Pod → spec → containers`.

### Check the containers field type

```bash
kubectl explain pod.spec
```

The type is `[]Container`, meaning a list/array of Container objects.

### Check Deployment replicas type

```bash
kubectl explain deployment.spec
```

The `replicas` field type is `integer` (not the generic term `number`).

### Show nested fields recursively

```bash
kubectl explain pod --recursive
kubectl explain service.spec.ports --recursive
```

`--recursive` displays nested fields under the selected schema path.

Under `service.spec.ports`, `nodePort`, `appProtocol` and `targetPort` are available. `hostNetwork` is not; it is a Pod-level field (`pod.spec.hostNetwork`).

## 9. Compact command sheet

```bash
# Pod with label
kubectl run redis --image=redis:alpine --labels="tier=db"

# Expose Pod as ClusterIP Service
kubectl expose pod redis --port=6379 --name=redis-service

# Deployment with replicas
kubectl create deployment webapp --image=kodekloud/webapp-color --replicas=3

# Namespace
kubectl create namespace dev-ns

# Deployment in a Namespace
kubectl create deployment redis-deploy --image=redis --replicas=2 -n dev-ns

# Pod + same-name Service
kubectl run httpd --image=httpd:alpine --port=80 --expose

# API resources
kubectl api-resources
kubectl api-resources | grep -i horizontal
kubectl api-resources --namespaced=false

# Schema exploration
kubectl explain pod.spec.containers
kubectl explain pod.spec
kubectl explain deployment.spec
kubectl explain pod --recursive
kubectl explain service.spec.ports --recursive
```

## 10. CKA takeaways

- `kubectl run` creates a Pod; its first positional argument is the Pod name.
- Use `--labels` (plural) for Pod labels.
- `kubectl expose` creates a Service for an existing Pod or workload.
- `kubectl run ... --port=80 --expose` can create a Pod and its same-name Service together.
- `kubectl create deployment` requires the `deployment` resource-type keyword.
- Use `-n <namespace>` to put a namespaced resource in the intended Namespace.
- `kubectl api-resources` shows resource names, short names, API versions and namespaced scope.
- `kubectl explain` explores schema paths and field types; `--recursive` reveals nested fields.
- Verify rollout and Pod readiness; successful object creation does not mean Pods are Ready.
