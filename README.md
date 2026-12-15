# GitOps Platform

[![ArgoCD](https://img.shields.io/badge/ArgoCD-2.9+-EF7B4D?logo=argocd)](https://argoproj.github.io/)
[![Flux](https://img.shields.io/badge/Flux-2.3+-3765AF?logo=flux)](https://fluxcd.io/)
[![Cilium](https://img.shields.io/badge/Cilium-1.15+-0069AD?logo=cilium)](https://cilium.io/)
[![Kyverno](https://img.shields.io/badge/Kyverno-1.11+-6B46C1?logo=kyverno)](https://kyverno.io/)
[![Build Status](https://github.com/liraa021/gitops-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/liraa021/gitops-platform/actions)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Enterprise GitOps Platform with ArgoCD + Flux side-by-side, Cilium CNI, Cert-Manager, External-DNS, Gateway API, Kyverno, SealedSecrets, and Renovate.**

A production-ready GitOps platform implementing multi-cluster management, progressive delivery, policy enforcement, and developer self-service patterns.

## ✨ Features

| Component | Version | Purpose |
|---|---|---|
| **ArgoCD** | 2.9+ | GitOps continuous delivery, application management |
| **Flux** | 2.3+ | GitOps toolkit, kustomize controller, helm controller |
| **Cilium** | 1.15+ | CNI, NetworkPolicy, Hubble observability, L7 policy |
| **Cert-Manager** | 1.14+ | Automated TLS certificate management (Let's Encrypt, Vault) |
| **External-DNS** | 0.14+ | DNS synchronization from K8s resources to Route53/Cloudflare |
| **Gateway API** | 1.1+ | Standardized ingress/egress traffic management |
| **Kyverno** | 1.11+ | Policy-as-Code: admission, validation, mutation, generation |
| **SealedSecrets** | 0.26+ | Git-safe secret encryption with kubeseal |
| **Renovate** | 37+ | Automated dependency updates for manifests, Helm, Docker |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
                        Git Repository                             
├─────────────────────────────────────────────────────────────────┤
│  apps/                    │  platform/                          │
│  ├── sample-app/          │  ├── argocd-apps/                   │
│  │   ├── base/            │  ├── cert-manager/                  │
│  │   ├── overlays/        │  ├── cilium/                        │
│  │   │   ├── dev/         │  ├── external-dns/                  │
│  │   │   ├── staging/     │  ├── flux-kustomizations/           │
│  │   │   └── prod/        │  │   ├── infra/                    │
│  │   └── kustomization.yaml│  │   ├── observability/            │
│                            │  │   ├── security/                 │
│  bootstrap/                │  │   └── workloads/                │
│  ├── argocd/              │  ├── gateway-api/                   │
│  │   ├── base/            │  ├── kyverno/                       │
│  │   └── overlays/        │  ├── sealed-secrets/                │
│  └── flux/                │  └── trivy-operator/                │
│      ├── base/            └─────────────────────────────────────┘
│      └── overlays/
└─────────────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites

- Kubernetes 1.28+ cluster(s)
- kubectl, helm, kustomize, flux, argocd CLI
- Cloud provider credentials (AWS/GCP/Azure)

### Bootstrap Platform

```bash
# 1. Clone repository
git clone https://github.com/liraa021/gitops-platform.git
cd gitops-platform

# 2. Bootstrap Flux (management cluster)
cd bootstrap/flux
kustomize build overlays/prod | kubectl apply -f -

# 3. Bootstrap ArgoCD (workload clusters)
cd ../argocd
kustomize build overlays/prod | kubectl apply -f -

# 3. Deploy platform components
cd ../../platform
# Deploy in order: Cilium → Cert-Manager → External-DNS → Kyverno → SealedSecrets
kustomize build cilium | kubectl apply -f -
kustomize build cert-manager | kubectl apply -f -
kustomize build external-dns | kubectl apply -f -
kustomize build kyverno | kubectl apply -f -
kustomize build sealed-secrets | kubectl apply -f -

# 4. Deploy sample application
cd ../../apps/sample-app
kustomize build overlays/prod | kubectl apply -f -
```

## 📁 Project Structure

```
gitops-platform/
├── .github/
│   └── workflows/
│       ├── ci.yml              # CI for manifests
│       ├── validate.yml        # Kustomize/Helm validation
│       └── renovate.yml        # Dependency updates
├── apps/
│   └── sample-app/             # Example application
│       ├── base/               # Base kustomization
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   ├── httproute.yaml  # Gateway API
│       │   └── kustomization.yaml
│       └── overlays/
│           ├── dev/
│           ├── staging/
│           └── prod/
├── bootstrap/
│   ├── argocd/                 # ArgoCD bootstrap
│   │   ├── base/
│   │   └── overlays/
│   └── flux/                   # Flux bootstrap
│       ├── base/
│       └── overlays/
├── docs/
│   └── runbooks/
├── infra/                      # Infrastructure as Code (Terraform)
│   ├── iam/
│   ├── rds/
│   └── s3/
├── platform/                   # Platform components
│   ├── argocd-apps/            # ArgoCD Application resources
│   ├── cert-manager/
│   ├── cilium/
│   ├── external-dns/
│   ├── flux-kustomizations/    # Flux Kustomization resources
│   │   ├── infra/
│   │   ├── observability/
│   │   ├── security/
│   │   └── workloads/
│   ├── gateway-api/
│   ├── kyverno/
│   ├── sealed-secrets/
│   └── trivy-operator/
├── renovate.json
└── README.md
```

## 🛡️ Policy-as-Code with Kyverno

```yaml
# platform/kyverno/policies/restrict-latest-tag.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-latest-tag
spec:
  validationFailureAction: Enforce
  rules:
    - name: require-image-tag
      match:
        any:
          - resources:
              kinds: [Pod, Deployment, StatefulSet, DaemonSet, Job, CronJob]
      validate:
        message: "Image tag 'latest' is not allowed"
        pattern:
          spec:
            containers:
              - image: "!*:latest"
```

## 🔐 Secrets Management with SealedSecrets

```bash
# Install kubeseal
brew install kubeseal

# Encrypt secret
kubectl create secret generic my-secret \
  --from-literal=password=supersecret \
  --dry-run=client -o yaml | \
  kubeseal --format=yaml > sealed-secret.yaml

# Apply sealed secret (safe to commit to Git)
kubectl apply -f sealed-secret.yaml
```

## 🔄 Progressive Delivery with ArgoCD

```yaml
# apps/sample-app/overlays/prod/argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: sample-app-prod
  namespace: argocd
spec:
  project: production
  source:
    repoURL: https://github.com/liraa021/gitops-platform
    targetRevision: main
    path: apps/sample-app/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: sample-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

## 🛡️ Security & Compliance

- **Cilium NetworkPolicy**: L3/L4/L7 network policies, mTLS
- **Kyverno**: Admission control, pod security standards, image verification
- **SealedSecrets**: Git-safe secret encryption
- **Trivy Operator**: Continuous vulnerability scanning
- **Renovate**: Automated dependency updates
- **cosign**: Image signing and verification

## 📊 Observability

- **Cilium Hubble**: Service map, flow logs, metrics
- **Gateway API**: Standardized traffic management
- **Prometheus/Grafana**: Metrics, dashboards, alerting
- **Loki**: Log aggregation
- **Tempo**: Distributed tracing

## 🔄 Renovate Configuration

```json
// renovate.json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:base",
    ":disableRateLimiting",
    ":prConcurrencyLimit(10)"
  ],
  "packageRules": [
    {
      "matchManagers": ["kustomize", "helm", "dockerfile"],
      "groupName": "kubernetes-dependencies",
      "schedule": ["before 5am on monday"]
    }
  ],
  "kustomize": {
    "fileMatch": ["**/kustomization.yaml"]
  }
}
```

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 👤 Author

**Rodrigo Lira** — Cloud Engineer | Platform Engineer | SRE
- LinkedIn: [linkedin.com/in/liraa021](https://linkedin.com/in/liraa021)
- Email: rodrigolira94@gmail.com
- GitHub: [@liraa021](https://github.com/liraa021)

## 🙏 Acknowledgments

- [ArgoCD](https://argoproj.github.io/) — GitOps continuous delivery
- [Flux](https://fluxcd.io/) — GitOps toolkit
- [Cilium](https://cilium.io/) — eBPF-based networking
- [Kyverno](https://kyverno.io/) — Policy-as-Code
- [SealedSecrets](https://github.com/bitnami-labs/sealed-secrets) — Secret encryption
- [Cert-Manager](https://cert-manager.io/) — TLS automation
- [Renovate](https://renovatebot.com/) — Dependency automation