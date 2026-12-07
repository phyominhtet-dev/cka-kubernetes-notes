# Kubernetes Services

## 1. Why Services exist

Pods are replaceable, and Pod IP addresses can change. A Service provides a stable endpoint for reaching a group of Pods selected by labels.

## 2. Service types

| Type | Purpose |
|---|---|
| `ClusterIP` | Default type; exposes the Service on an internal cluster IP |
| `NodePort` | Exposes the Service through a port on each node (subject to traffic policy and networking setup) |
| `LoadBalancer` | Requests an external load balancer from a supported cloud/provider integration |

The default NodePort range is commonly `30000-32767`.

With the default `externalTrafficPolicy: Cluster`, traffic arriving at a NodePort can be forwarded to an endpoint on another node. With `externalTrafficPolicy: Local`, traffic is sent only to local endpoints; a node without a local endpoint will not forward that NodePort traffic to a remote Pod.

## 3. Service ports

| Field | Meaning |
|---|---|
| `port` | Port exposed by the Service |
| `targetPort` | Port on the selected backend Pod/container |
| `nodePort` | Port exposed on Kubernetes nodes for a NodePort Service |

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
```

Field capitalization matters: use `targetPort` and `nodePort`.

## 4. Selectors and labels

A Service's `spec.selector` identifies backend Pods. Every selector key/value pair must match the Pod labels for the Pod to be selected.

Example:

```yaml
selector:
  app: myapp
  type: front-end
```

A Pod must have both labels:

```yaml
labels:
  app: myapp
  type: front-end
```

Important distinction:

- `metadata.labels` on the Service label the Service object.
- `spec.selector` on the Service selects backend Pods.
- Service name does not need to match the Pod name or Pod label.

## 5. Inspect Services and endpoints

```bash
kubectl get svc
kubectl get svc --show-labels
kubectl describe svc <service-name>
kubectl get endpoints <service-name>
kubectl get pods --show-labels
```

There is no general `kubectl get labels` command. Use `--show-labels` on a resource or inspect it with `describe`.

Endpoints show the backend IP:port addresses selected for the Service. If no endpoints appear, check the Service selector, Pod labels, Pod readiness and target port.

## 6. ClusterIP reachability

A ClusterIP is generally reachable from inside the cluster, not directly from an ordinary external host. Test it from a temporary Pod:

```bash
kubectl run curl-test --image=curlimages/curl:latest -it --rm --restart=Never -- sh
```

Inside the temporary Pod:

```bash
curl http://<cluster-ip>:<service-port>
```

The study lab used this test successfully against ClusterIP `10.43.79.172:80` and returned the Nginx welcome HTML.

## 7. k3d NodePort caveat

In k3d, Kubernetes nodes run as Docker containers. A NodePort on a k3d node is not automatically guaranteed to be reachable through the host's IP and the same port. Host access can require port mappings configured when creating the k3d cluster. Check the actual k3d port mappings before diagnosing a NodePort as broken.

## 8. Built-in kubernetes Service observed

In one course environment, the built-in `kubernetes` Service was observed with:

- ClusterIP: `10.43.0.1`
- Service port: `443`
- Target port: `6443`
- Endpoint: `192.168.50.197:6443`
- Labels: `component=apiserver`, `provider=kubernetes`

These values are observations from that environment, not universal defaults.

## 9. DNS and reverse proxy distinction

DNS resolves a domain name to an IP address. An HTTP reverse proxy such as Nginx can inspect the HTTP Host header and route requests to different backend services. This is different from Layer 3 route redistribution.

A course example used two domains that resolved to a reverse-proxy VM; Nginx routed requests to separate NodePort services. Example values from that exercise:

- Voting Service NodePort: `30035`
- Result Service NodePort: `31061`
- Example domains: `example-vote.com` and `example-result.com`
- Example node IPs: `192.168.56.70` to `192.168.56.73`

These are illustrative course-lab values, not the user's actual cluster addressing.

## 10. Completed Service lab observations

Service created: `myapp-service`

| Field | Observed value |
|---|---|
| Type | NodePort |
| ClusterIP | `10.43.79.172` |
| Service port | `80` |
| TargetPort | `80` |
| NodePort | `30008` |
| Selector | `app=myapp,type=front-end` |

Observed selected endpoints:

- `10.42.0.101:80`
- `10.42.1.114:80`
- `10.42.2.144:80`

The three selected Deployment Pods matched the Service selector. The `old-app` and nginx Pods did not match.

A curl from the host to the ClusterIP hung, which was expected for a ClusterIP not reachable from that host network. A temporary curl Pod inside the cluster successfully reached the Service and received Nginx HTML.
