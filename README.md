# Kubernetes Manifests

![Kubernetes](https://img.shields.io/badge/Kubernetes-%3E%3D1.28-blue?logo=kubernetes)
![License](https://img.shields.io/badge/License-MIT-green)
![Kustomize](https://img.shields.io/badge/Kustomize-Ready-purple)

Production-ready raw Kubernetes manifests for common application patterns. Complete resource definitions with security contexts, resource management, probes, and multi-environment support via Kustomize overlays.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Applications](#applications)
- [Quick Start](#quick-start)
- [Resource Standards](#resource-standards)
- [Security Context](#security-context)
- [Kustomize Overlays](#kustomize-overlays)
- [Contributing](#contributing)
- [License](#license)

## Overview

Each application template includes:

- **Namespace** isolation
- **Deployment/StatefulSet** with proper strategies
- **Service** with appropriate types
- **Ingress** with TLS configuration
- **ConfigMap** and **Secret** (placeholders)
- **HPA** for horizontal scaling
- **PDB** for availability guarantees
- **NetworkPolicy** for network segmentation
- **ServiceAccount** with minimal permissions
- **Resource requests/limits** on all containers
- **Liveness, readiness, and startup probes**
- **Security context** (non-root, read-only FS, dropped capabilities)
- **Anti-affinity** and **topology spread constraints**

## Prerequisites

- Kubernetes cluster >= 1.28
- kubectl configured
- Kustomize >= 5.0 (or kubectl with `-k` flag)
- Ingress controller installed

## Project Structure

```
kubernetes-manifests/
├── base/
│   ├── stateless-app/
│   │   ├── namespace.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   ├── configmap.yaml
│   │   ├── secret.yaml
│   │   ├── hpa.yaml
│   │   ├── pdb.yaml
│   │   ├── networkpolicy.yaml
│   │   ├── serviceaccount.yaml
│   │   └── kustomization.yaml
│   ├── stateful-app/
│   │   ├── statefulset.yaml
│   │   ├── service-headless.yaml
│   │   ├── pvc.yaml
│   │   └── ...
│   ├── cronjob/
│   │   ├── cronjob.yaml
│   │   └── ...
│   ├── daemonset/
│   │   ├── daemonset.yaml
│   │   └── ...
│   └── database/
│       ├── statefulset.yaml
│       └── ...
├── overlays/
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   ├── replicas-patch.yaml
│   │   └── resources-patch.yaml
│   ├── staging/
│   │   └── ...
│   └── prod/
│       └── ...
└── README.md
```

## Applications

| Application | Kind | Use Case | Probes | HPA | PDB |
|-------------|------|----------|:------:|:---:|:---:|
| **stateless-app** | Deployment | Web apps, APIs, microservices | ✅ | ✅ | ✅ |
| **stateful-app** | StatefulSet | Apps requiring persistent storage | ✅ | ✅ | ✅ |
| **cronjob** | CronJob | Scheduled batch processing | N/A | N/A | N/A |
| **daemonset** | DaemonSet | Node-level agents and collectors | ✅ | N/A | N/A |
| **database** | StatefulSet | Database deployments | ✅ | N/A | ✅ |

## Quick Start

```bash
kubectl apply -k overlays/dev/
kubectl apply -k overlays/prod/
kubectl kustomize overlays/staging/
kubectl apply -k base/stateless-app/
```

## Resource Standards

| Environment | CPU Request | CPU Limit | Memory Request | Memory Limit | Replicas |
|-------------|:-----------:|:---------:|:--------------:|:------------:|:--------:|
| **dev** | 50m | 200m | 64Mi | 256Mi | 1 |
| **staging** | 100m | 500m | 128Mi | 512Mi | 2 |
| **prod** | 250m | 1000m | 256Mi | 1Gi | 3 |

## Security Context

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  runAsGroup: 1000
  fsGroup: 1000
  seccompProfile:
    type: RuntimeDefault
containers:
  - securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
```

## Kustomize Overlays

| Feature | Dev | Staging | Prod |
|---------|:---:|:-------:|:----:|
| Replicas | 1 | 2 | 3+ |
| HPA | Disabled | Enabled | Enabled |
| Resource limits | Low | Medium | High |
| Network policies | Relaxed | Strict | Strict |
| Ingress TLS | Optional | Required | Required |

## Contributing

1. Fork the repository
2. Follow the manifest conventions
3. Include all required resources
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
