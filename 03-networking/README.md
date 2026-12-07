# Kubernetes Networking

## Topics covered

- [Services](services.md) — stable access to selected Pods, Service types, ports, selectors and endpoints.

## Key addressing concepts

- A Pod has its own IP address; it can change when a Pod is recreated.
- A Node has a node IP.
- A Service provides a stable virtual address and DNS name for accessing selected backend Pods.

## Service types

| Type | Typical access |
|---|---|
| ClusterIP | Internal cluster access; default Service type |
| NodePort | Node IP plus a port exposed on the node |
| LoadBalancer | Requests an external load balancer from a supported cloud/provider integration |
