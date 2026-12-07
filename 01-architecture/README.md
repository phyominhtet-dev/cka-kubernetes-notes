# Kubernetes Architecture

## 1. Cluster and nodes

A **Kubernetes cluster** is the complete system that runs and manages containerized applications. A cluster contains nodes.

- **Control plane:** manages the cluster and makes cluster-level decisions.
- **Worker nodes:** provide compute capacity and run application Pods.

Control Plane and Worker Nodes are roles of nodes inside a cluster. They are not separate levels in a parent/child hierarchy.

A useful mental model:

```text
Kubernetes Cluster
├── Control-plane node(s)
│   ├── kube-apiserver
│   ├── etcd
│   ├── kube-scheduler
│   └── kube-controller-manager
└── Worker node(s)
    ├── kubelet
    ├── kube-proxy (or another service-proxy implementation)
    ├── Container Runtime
    └── Pods
        └── Containers
```

A **Pod** is the smallest deployable unit in Kubernetes. It contains one or more containers that share the Pod's network namespace and can share volumes. A common pattern is one primary application container per Pod.

## 2. Control-plane components

| Component | Main responsibility |
|---|---|
| `kube-apiserver` | Exposes the Kubernetes API and is the main entry point for cluster operations |
| `etcd` | Distributed key-value store for cluster state and configuration |
| `kube-scheduler` | Selects a suitable node for Pods that have not yet been scheduled |
| `kube-controller-manager` | Runs controllers that reconcile actual state toward desired state |

The API server is the component clients and other control-plane components communicate with. The scheduler does not run application containers; it selects a node for a Pod. The kubelet on that node works with the container runtime to make the Pod run.

### Common ports to recognize

| Port | Typical use |
|---|---|
| 6443 | Kubernetes API server secure port |
| 2379 | etcd client communication |
| 2380 | etcd peer communication |

These are common defaults, not a guarantee that every cluster uses them unchanged.

## 3. Worker-node components

| Component | Main responsibility |
|---|---|
| `kubelet` | Node agent; makes sure assigned Pods and their containers are running as specified |
| `kube-proxy` | Implements Service networking rules in many Kubernetes installations; alternatives can provide this function |
| Container runtime | Runs containers; examples include containerd and CRI-O |

## 4. Container tooling

- **Docker** is a container platform and toolset.
- **containerd** is a container runtime used by Kubernetes installations.
- **nerdctl** is a Docker-like CLI for containerd.
- **crictl** is a CLI for inspecting and debugging CRI-compatible container runtimes.

Do not assume that a Kubernetes node must use the Docker Engine. Kubernetes talks to a compatible container runtime through the Container Runtime Interface (CRI).

## 5. Configuration and process inspection

Useful commands on a node:

```bash
ps -aux | grep kube-apiserver
systemctl status kubelet
journalctl -u kubelet
```

On kubeadm-style clusters, control-plane components are commonly deployed as static Pods, with manifests under:

```text
/etc/kubernetes/manifests/kube-apiserver.yaml
/etc/kubernetes/manifests/kube-controller-manager.yaml
```

Inspect those paths only when the cluster uses that layout. The study lab uses k3d/K3s, so kubeadm paths may not exist or may not describe its component management.

Useful kubeadm-style inspection commands:

```bash
kubectl get pods -n kube-system
kubectl describe pod <pod-name> -n kube-system
cat /etc/kubernetes/manifests/kube-apiserver.yaml
cat /etc/kubernetes/manifests/kube-controller-manager.yaml
```

## 6. API server flags worth recognizing

Examples of flags commonly seen in kube-apiserver configuration:

- `--authorization-mode`
- `--etcd-servers`
- `--etcd-cafile`
- `--etcd-certfile`
- `--etcd-keyfile`
- `--secure-port`
- `--service-cluster-ip-range`
- `--tls-cert-file`
- `--tls-private-key-file`

For exam and troubleshooting tasks, inspect the actual manifest or process arguments rather than memorizing assumed values.

## 7. Lab topology

The current practice environment has:

- Context: `k3d-lab-cluster`
- One k3d server node
- Three k3d agent nodes
- K3s version observed: `v1.31.5+k3s1`
- Runtime observed: `containerd://1.7.23+k3s2`

Verify the active cluster before running commands:

```bash
kubectl config current-context
kubectl get nodes -o wide
```
