# Hands-on Lab: Service

## Goal

Create a NodePort Service, confirm which Pods match its selector, inspect endpoints, and test ClusterIP connectivity from inside the cluster.

## Service observed

Name: `myapp-service`

| Setting | Value |
|---|---|
| Type | NodePort |
| ClusterIP | `10.43.79.172` |
| Port | `80` |
| TargetPort | `80` |
| NodePort | `30008` |
| Selector | `app=myapp,type=front-end` |

## Selector matching

The Service selected three Deployment Pods with both required labels:

- `app=myapp`
- `type=front-end`

The `old-app` and nginx Pods did not match the selector and were not selected as Service endpoints.

## Endpoints observed

```text
10.42.0.101:80
10.42.1.114:80
10.42.2.144:80
```

Inspect endpoints using:

```bash
kubectl get endpoints myapp-service
kubectl describe svc myapp-service
```

## Connectivity test

A curl attempt from the host to ClusterIP `10.43.79.172:80` hung. This was expected because ClusterIP is generally intended for in-cluster access and the host was not configured to route to that Service network.

A temporary Pod was created:

```bash
kubectl run curl-test --image=curlimages/curl:latest -it --rm --restart=Never -- sh
```

Inside the Pod:

```bash
curl http://10.43.79.172:80
```

Result: the request returned the Nginx welcome HTML. This confirmed that the Service's ClusterIP was reachable from inside the cluster and that the Service selected working backends.

## Takeaways

1. A Service selector must match Pod labels.
2. Every key/value pair in a selector must match.
3. Endpoints show the backend addresses and ports selected by the Service.
4. ClusterIP testing should be performed from inside the cluster unless external routing is configured.
5. In k3d, host-to-NodePort access may also depend on Docker port mappings.
