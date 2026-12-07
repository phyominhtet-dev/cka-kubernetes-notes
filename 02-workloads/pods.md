# Pods

## Core concept

A Pod is the smallest deployable unit in Kubernetes. A Pod contains one or more containers. Containers in the same Pod share the Pod network namespace and can communicate through `localhost`; they can also share volumes when configured.

Most basic application Pods contain one main application container. Multi-container Pods are used when containers need to work closely together, for example a main application plus a sidecar.

## Pod IP and node IP

- A **Pod IP** identifies the Pod on the cluster network. It can change when a Pod is replaced.
- A **Node IP** identifies the node that hosts Pods.
- A **Service ClusterIP** provides a stable virtual IP for accessing a group of selected Pods.

Different Pods can normally listen on the same port because they have different Pod IP addresses. Two containers in the same Pod share a network namespace, so they cannot both bind the same IP and port at the same time.

## Create and inspect a Pod

```bash
kubectl run nginx --image=nginx
kubectl get pods -o wide
kubectl describe pod nginx
kubectl logs nginx
kubectl exec -it nginx -- sh
```

Generate YAML without creating the resource:

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml
```

## Command flags

Example:

```bash
kubectl run curl-test --image=curlimages/curl:latest -it --rm --restart=Never -- sh
```

- `-i`: keep standard input open.
- `-t`: allocate a terminal.
- `--rm`: delete the Pod after the attached command exits.
- `--restart=Never`: create a standalone Pod rather than a workload controller.
- `--`: separates kubectl options from the command to execute in the container.
- `sh`: command started inside the container.

## Exporting a Pod manifest

```bash
kubectl get pod enzo -o yaml > philo.yaml
```

This exports Pod `enzo` to a local file named `philo.yaml`. It does **not** rename the Pod. Generated fields such as `status`, `uid`, and `resourceVersion` may appear in exported YAML; review and remove fields that should not be reused when creating a clean manifest.

## HTTP and connectivity checks

- `ping` uses ICMP.
- `curl` makes application-layer requests, commonly HTTP or HTTPS.
- An ICMP ping failure does not prove that an HTTP service is unavailable.
- HTTP commonly uses port 80; HTTPS commonly uses port 443.

Examples:

```bash
curl http://example.com
curl -L http://example.com
curl -IL https://example.com
```

- `-L`: follow redirects.
- `-I`: request/display response headers only.
- Flags are case-sensitive; for example, `-T` is not the same as `-t`.
