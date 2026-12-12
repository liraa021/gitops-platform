# GitOps Platform — ArgoCD + Flux Side-by-Side

[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29+-326CE5?logo=kubernetes&logoColor=white)]()
[![ArgoCD](https://img.shields.io/badge/ArgoCD-2.10+-EF7B4D?logo=argocd&logoColor=white)]()
[![Flux](https://img.shields.io/badge/Flux-2.5+-42A5F5?logo=flux&logoColor=white)]()
[![Helm](https://img.shields.io/badge/Helm-3.14+-0F1689?logo=helm&logoColor=white)]()
[![Kustomize](https://img.shields.io/badge/Kustomize-5.4+-FFFFFF?logo=kustomize&logoColor=white)]()
[![Cilium](https://img.shields.io/badge/Cilium-1.15+-0096D6?logo=cilium&logoColor=white)]()

> **Plataforma GitOps production-ready** — Bootstrap automatizado (Kind/EKS), App-of-Apps, SealedSecrets/SOPS, Renovate, Image Automation, Gateway API + Cilium + Cert-Manager + External-DNS, multi-cluster (hub-spoke), supply chain security (Cosign, SBOM, Kyverno).

---

## 🏗️ Arquitetura

```mermaid
graph TB
    subgraph GIT[Git Repository]
        APPS[apps/]
        INFRA[infra/]
        PLATFORM[platform/]
    end
    
    subgraph BOOTSTRAP[Bootstrap Cluster]
        ARGOCD[ArgoCD]
        FLUX[Flux Controllers]
    end
    
    subgraph PLATFORM_CLUSTER[Platform Cluster]
        ARGOCD_APP[ArgoCD App-of-Apps]
        FLUX_KUST[Flux Kustomizations]
        CILIUM[Cilium CNI]
        CERTMGR[Cert-Manager]
        EXT_DNS[External-DNS]
        GW_API[Gateway API]
    end
    
    subgraph WORKLOAD_CLUSTERS[Workload Clusters]
        PROD[Prod Cluster]
        STAGING[Staging Cluster]
        DEV[Dev Cluster]
    end
    
    GIT -->|Push| BOOTSTRAP
    BOOTSTRAP -->|Reconcile| PLATFORM_CLUSTER
    PLATFORM_CLUSTER -->|Manage| WORKLOAD_CLUSTERS
    
    ARGOCD_APP -->|App-of-Apps| WORKLOAD_CLUSTERS
    FLUX_KUST -->|Kustomize| WORKLOAD_CLUSTERS
```

---

## 📦 Componentes da Plataforma

| Componente | Versão | Propósito | Configuração |
|------------|--------|-----------|--------------|
| **ArgoCD** | 2.10+ | GitOps declarativo, App-of-Apps, SSO (Dex/OIDC), RBAC, Notifications | Helm + Kustomize |
| **Flux Toolkit** | 2.5+ | Source Controller, Kustomize Controller, Helm Controller, Notification Controller, Image Automation/Reflector | Flux manifests |
| **Cilium** | 1.15+ | CNI, NetworkPolicy, Hubble, L7 visibility, BGP, Egress Gateway | Helm values |
| **Cert-Manager** | 1.14+ | Certificados TLS (Let's Encrypt, ACME), cert-manager.io API | Helm + ClusterIssuer |
| **External-DNS** | 0.14+ | Sincroniza Services/Ingresses → Route53/Cloudflare | Helm + txtOwnerId |
| **Gateway API** | 1.1+ | GatewayClass, Gateway, HTTPRoute, GRPCRoute, TLSRoute | Cilium Gateway API |
| **SealedSecrets** | 0.26+ | Criptografia de secrets no Git (controller + kubeseal) | Helm + keypair |
| **SOPS + age** | 3.8+ | Criptografia de arquivos (valores, kubeconfigs) | .sops.yaml + age keys |
| **Renovate** | 38+ | Atualização automática de deps (container images, Helm charts, GitHub Actions) | renovate.json |
| **Kyverno** | 1.11+ | Policy-as-Code (validate, mutate, generate), CIS, Pod Security Standards | ClusterPolicies |
| **Cosign/Sigstore** | 2.2+ | Assinatura/verificação de imagens, SBOM attestation | keyless (OIDC) |
| **Trivy Operator** | 0.18+ | Scanner nativo Kubernetes (vuln, config, secrets, RBAC) | Operator + CRDs |

---

## 🚀 Quick Start

### 1. Bootstrap Local (Kind)
```bash
# Pré-reqs: kind, kubectl, helm, flux, argocd, cosign, kubeseal
git clone https://github.com/liraa021/gitops-platform.git
cd gitops-platform

# Cria cluster Kind com config custom (extra port mappings, containerd config)
kind create cluster --config=bootstrap/kind-config.yaml

# Instala ArgoCD (namespace argocd)
kubectl apply -k bootstrap/argocd/overlays/local

# Instala Flux (namespace flux-system)
flux bootstrap github \
  --owner=liraa021 \
  --repository=gitops-platform \
  --branch=main \
  --path=bootstrap/flux/overlays/local \
  --personal

# Verifica
kubectl get pods -n argocd
kubectl get pods -n flux-system
```

### 2. Bootstrap EKS (Produção)
```bash
# Pré-reqs: AWS CLI, eksctl, kubectl, helm
# 1. Cria cluster EKS (managed node groups, IRSA, VPC CNI)
eksctl create cluster -f bootstrap/eks/cluster.yaml

# 2. Configura OIDC Provider para IRSA
eksctl utils associate-iam-oidc-provider --cluster=prod --approve

# 3. Bootstrap ArgoCD + Flux (mesmo processo, apontando para overlays/prod)
kubectl apply -k bootstrap/argocd/overlays/prod
flux bootstrap github ... --path=bootstrap/flux/overlays/prod
```

### 3. Estrutura de Diretórios
```
gitops-platform/
├── bootstrap/                 # Bootstrap do cluster (Kind/EKS)
│   ├── kind-config.yaml
│   ├── argocd/
│   │   ├── base/             # HelmRelease + Kustomization base
│   │   └── overlays/
│   │       ├── local/        # Dev local (Kind)
│   │       ├── prod/         # Produção (EKS)
│   │       └── staging/
│   ├── flux/
│   │   ├── base/
│   │   └── overlays/
│   └── eks/
│       └── cluster.yaml
├── platform/                  # Componentes da plataforma (instalados via GitOps)
│   ├── argocd-apps/          # App-of-Apps ArgoCD
│   │   ├── root-app.yaml     # App raiz que aponta para apps/*
│   │   ├── infra-app.yaml    # Infra: Cilium, Cert-Manager, External-DNS, GW API
│   │   ├── security-app.yaml # Security: Kyverno, Trivy Operator, SealedSecrets
│   │   ├── observability-app.yaml # Prometheus, Grafana, Loki, Tempo
│   │   └── workload-apps/    # Apps de workload (por namespace/equipe)
│   ├── flux-kustomizations/  # Flux Kustomizations equivalentes
│   │   ├── infra/
│   │   ├── security/
│   │   ├── observability/
│   │   └── workloads/
│   ├── cilium/
│   ├── cert-manager/
│   ├── external-dns/
│   ├── gateway-api/
│   ├── kyverno/
│   ├── sealed-secrets/
│   └── trivy-operator/
├── apps/                      # Aplicações de exemplo (workloads)
│   ├── sample-app/
│   │   ├── base/             # Deployment, Service, Ingress/HTTPRoute
│   │   ├── overlays/
│   │   │   ├── dev/
│   │   │   ├── staging/
│   │   │   └── prod/
│   │   └── kustomization.yaml
│   └── ...
├── infra/                     # Infraestrutura gerenciada via GitOps (Crossplane, ACK, etc)
│   ├── rds/
│   ├── s3/
│   └── iam/
├── .github/
│   └── workflows/
│       ├── validate.yml      # Kubeconform, Kustomize build, Helm lint, Kyverno test
│       ├── argocd-sync.yml   # Trigger ArgoCD sync via API
│       ├── flux-reconcile.yml # Trigger Flux reconcile
│       ├── image-update.yml  # Renovate PR automation
│       └── dr-drill.yml      # Disaster Recovery drill (schedule)
├── docs/
│   ├── architecture.md
│   ├── bootstrap-guide.md
│   ├── disaster-recovery.md
│   ├── secret-management.md
│   └── runbooks/
└── renovate.json
```

---

## 🔐 Gestão de Secrets

### SealedSecrets (ArgoCD/Flux)
```bash
# 1. Gera keypair (uma vez por cluster)
kubeseal --fetch-cert --controller-name=sealed-secrets --controller-namespace=sealed-secrets > pub-cert.pem

# 2. Cria secret criptografado
kubectl create secret generic my-secret \
  --namespace=my-app \
  --from-literal=password='supersecret' \
  --dry-run=client -o yaml | \
kubeseal --cert=pub-cert.pem --format=yaml > sealed-secret.yaml

# 3. Commit sealed-secret.yaml no Git (seguro)
```

### SOPS + age (Arquivos de config)
```yaml
# .sops.yaml
creation_rules:
  - path_regex: .*\.yaml$
    age: >-
      age1xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
    encrypted_regex: '^(data|stringData)$'
```

---

## 🔄 Renovate (Dependabot Alternative)

```json
// renovate.json
{
  "extends": ["config:recommended", ":enableVulnerabilityAlerts"],
  "packageRules": [
    {
      "matchManagers": ["helmv3", "kustomize", "github-actions"],
      "groupName": "platform-dependencies",
      "schedule": ["every weekend"],
      "automerge": true,
      "automergeType": "pr",
      "platformAutomerge": true
    },
    {
      "matchDatasources": ["docker"],
      "matchPackageNames": ["*/argocd", "*/cilium", "*/cert-manager", "*/prometheus*"],
      "groupName": "critical-images",
      "schedule": ["after 10pm on monday"],
      "automerge": false
    }
  ],
  "kubernetes": {
    "fileMatch": ["**/kustomization.yaml", "**/Chart.yaml"]
  }
}
```

---

## 🧪 CI/CD (GitHub Actions)

| Workflow | Trigger | Validações |
|----------|---------|------------|
| `validate` | PR, push | `kubeconform` (strict, ignore missing schemas), `kustomize build`, `helm lint`, `helm template`, `kyverno test`, `trivy config` |
| `argocd-sync` | Manual, schedule | Trigger sync via ArgoCD API (requires token) |
| `flux-reconcile` | Manual, schedule | `flux reconcile kustomization` via CLI |
| `image-update` | Renovate PR | Auto-merge se testes passam, update Kustomize/Helm image tags |
| `dr-drill` | Schedule (mensal) | Simula falha de cluster, restaura do backup (Velero), valida RTO/RPO |

---

## 📋 Disaster Recovery

- **Velero** para backup/restore de recursos Kubernetes + volumes (CSI snapshots)
- **Schedule**: Diário (resources), Horário (volumes críticos)
- **RTO Target**: < 30 min | **RPO Target**: < 1 hr
- **Drill Mensal**: Workflow `dr-drill` automatizado + runbook
- **Documentação**: `docs/disaster-recovery.md` + `docs/runbooks/dr-drill.md`

---

## 📚 Documentação

- [Guia de Bootstrap](docs/bootstrap-guide.md)
- [Arquitetura](docs/architecture.md)
- [Gestão de Secrets](docs/secret-management.md)
- [Disaster Recovery](docs/disaster-recovery.md)
- [Runbooks](docs/runbooks/)

---

## 🤝 Contribuindo

```bash
# 1. Validação local
make validate  # kubeconform + kustomize + helm + kyverno

# 2. Test Kind cluster
make kind-up && make bootstrap-local && make test-integration

# 3. PR com descrição + ADR se arquitetural
```

---

## 📄 Licença

MIT — veja [LICENSE](LICENSE).

---

> **Mantido por [Rodrigo Lira](https://github.com/liraa021)** — Cloud DevSecOps Engineer.  
> *Issues e PRs bem-vindos. Para dúvidas de arquitetura, abra Discussion.*