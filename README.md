# CKA Kubernetes Notes

A practical knowledge base for Kubernetes administration and Certified Kubernetes Administrator (CKA) preparation. These notes record the concepts, commands, YAML workflows, and lab observations from a hands-on study journey.

**Repository owner:** [@phyominhtet-dev](https://github.com/phyominhtet-dev)  
**Repository visibility:** Public

## Study environment

- Ubuntu 24.04
- Docker
- k3d
- kubectl
- Kubernetes distribution in the lab: K3s via k3d
- Lab cluster context: `k3d-lab-cluster`
- Lab topology: one server node and three agent nodes
- Observed Kubernetes version: `v1.31.5+k3s1`
- Observed container runtime: `containerd://1.7.23+k3s2`

> The lab is k3d/K3s. Some paths and component layouts used in kubeadm-based clusters do not apply to this environment. Check the actual cluster before assuming a path or implementation.

## Contents

| Area | Topics |
|---|---|
| [01 – Architecture](01-architecture/README.md) | Cluster, nodes, control plane, worker-node components |
| [02 – Workloads](02-workloads/README.md) | Pods, ReplicaSets, Deployments |
| [03 – Networking](03-networking/README.md) | Services, ports, selectors, endpoints, NodePort |
| [04 – kubectl](04-kubectl/commands.md) | Command reference and YAML workflow |
| [05 – Hands-on Labs](05-hands-on-labs/README.md) | Service, ReplicaSet and Deployment exercises |
| [06 – Exam Tips](06-exam-tips/command-patterns.md) | Command patterns, reminders and common mistakes |
| [07 – Namespaces](07-namespaces/README.md) | Namespace scope, isolation, Service DNS, switching and quotas |
| [08 – Linux CLI](08-linux-cli/README.md) | Linux text search and filtering with grep |
| [09 – Imperative vs Declarative](09-imperative-vs-declarative/README.md) | kubectl commands, dry-run YAML generation, object operations and CKA workflow |
| [11 – YAML Workflow](11-yaml-workflow/README.md) | YAML structure, dry-run generation, editing with Vim, tolerations, apply and verification |

## Study approach

For each topic, aim to understand:

1. **Concept** — what the resource does and why it exists.
2. **Relationships** — which component manages or selects which other component.
3. **YAML** — how to read and modify a manifest.
4. **kubectl** — how to inspect, create, update, scale and troubleshoot resources.
5. **Verification** — how to prove the desired state is working.

Imperative commands and `--dry-run=client -o yaml` are useful for generating starter manifests. They do not replace the ability to read and edit YAML.

## Learning progress recorded in this repository

- [x] Kubernetes cluster architecture fundamentals
- [x] Pods fundamentals and basic Pod operations
- [x] ReplicaSet creation, scaling and Pod replacement
- [x] Deployment fundamentals and ReplicaSet ownership/adoption exercise
- [x] Service fundamentals: ClusterIP and NodePort
- [x] Service selectors, labels, ports and endpoints
- [x] In-cluster ClusterIP connectivity test
- [x] Namespace fundamentals, logical isolation and Namespace switching
- [x] Service DNS across Namespaces
- [x] ResourceQuota and LimitRange fundamentals
- [ ] Deployment rolling updates and rollback
- [ ] Remaining CKA domains and timed practice

The checklist reflects progress recorded in the study notes at the time this repository was created. It is not a claim that the entire CKA curriculum is complete.

## Safety and accuracy

- Never commit passwords, API tokens, private keys, kubeconfig credentials, or other secrets.
- Do not publish company-confidential information or private infrastructure details.
- Replace example IP addresses and environment-specific values when adapting commands.
- Treat the lab observations as specific to this k3d/K3s setup unless stated otherwise.

## License

No license has been granted. Unless a license is added, the repository contents are reserved by the repository owner.
