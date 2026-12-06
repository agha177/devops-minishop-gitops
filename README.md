# MiniShop — Kubernetes & GitOps

This repository manages the desired Kubernetes deployment state for the MiniShop DevOps project using declarative Kubernetes manifests, Kustomize and Argo CD.

It separates application deployment configuration from application source code and cloud infrastructure, enabling independent version control, environment-specific configuration, automated reconciliation and Git-based rollbacks.

## Related Repositories

| Repository | Responsibility |
|---|---|
| [Application](https://github.com/agha177/devops-minishop-app) | Application source code, Docker images and Jenkins CI |
| [GitOps](https://github.com/agha177/devops-minishop-gitops) | Kubernetes manifests and continuous delivery |
| [Infrastructure](https://github.com/agha177/devops-minishop-infra) | Terraform and AWS infrastructure |

## Technology Stack

- Kubernetes
- Minikube
- Amazon EKS
- Argo CD
- Kustomize
- NGINX Ingress Controller
- AWS Load Balancer Controller
- Amazon EBS CSI Driver
- Amazon ECR
- Git and GitHub

## Repository Structure

```text
devops-minishop-gitops/
├── argocd/
│   ├── project.yaml
│   ├── dev-application.yaml
│   └── prod-application.yaml
├── k8s/
│   ├── base/
│   │   └── Shared Kubernetes manifests
│   └── overlays/
│       ├── dev/
│       │   ├── kustomization.yaml
│       │   ├── serviceaccount.yaml
│       │   └── serviceaccount-patch.yaml
│       └── prod/
│           ├── kustomization.yaml
│           ├── ingress-patch.yaml
│           ├── postgres-patch.yaml
│           ├── serviceaccount.yaml
│           ├── serviceaccount-patch.yaml
│           └── storageclass.yaml
└── README.md
```

## GitOps Architecture

```mermaid
flowchart TD
    A[Application Repository] --> B[Jenkins CI]
    B -->|Publish versioned images| C[Amazon ECR]
    B -->|Update development image tags| D[GitOps Repository]
    D --> E[Kustomize Base]
    E --> F[Development Overlay]
    E --> G[Production Overlay]
    F --> H[Argo CD - Automatic Sync]
    G --> I[Argo CD - Manual Sync]
    H --> J[Minikube]
    I --> K[Amazon EKS]
    C -.->|Image Pull| J
    C -.->|Image Pull| K
```

Git acts as the source of truth for application deployment configuration.

Jenkins publishes container images and updates the development overlay. Argo CD monitors the repository and reconciles Kubernetes resources with the desired state.

Jenkins does not require direct Kubernetes deployment access.

## Kubernetes Application Architecture

```mermaid
flowchart TD
    U[External User] --> I[Ingress]
    I --> FS[Frontend Service]
    FS --> F[Frontend Deployment]
    F -->|Reverse Proxy /api| BS[Backend Service]
    BS --> B[Backend Deployment]
    B --> PS[PostgreSQL Headless Service]
    PS --> P[PostgreSQL StatefulSet]
    P --> PVC[PersistentVolumeClaim]
    PVC --> PV[PersistentVolume]
    CM[ConfigMap] -.-> B
    S[Database Secret] -.-> B
    S -.-> P
    INIT[Database Initialization ConfigMap] -.-> P
```

## Kubernetes Resources

| Resource | Purpose |
|---|---|
| Frontend Deployment | Runs the React application served by NGINX |
| Backend Deployment | Runs the Node.js REST API |
| PostgreSQL StatefulSet | Provides stateful database workloads |
| ClusterIP Services | Internal frontend and backend connectivity |
| Headless Service | Stable PostgreSQL network identity |
| ConfigMaps | Application configuration and database initialization |
| Secrets | Database credentials and development registry authentication |
| PersistentVolumeClaims | Persistent PostgreSQL storage |
| Ingress | External HTTP application access |
| ServiceAccounts | Application workload identity and registry configuration |
| StorageClass | Environment-specific persistent storage provisioning |

## Multi-Environment Configuration

Kustomize separates common Kubernetes resources from environment-specific configuration.

```mermaid
flowchart TD
    B[Shared Kubernetes Base]
    B --> D[Development Overlay]
    B --> P[Production Overlay]
    D --> D1[Single Application Replicas]
    D --> D2[NGINX Ingress]
    D --> D3[Standard Storage - 1 GiB]
    D --> D4[ECR Image Pull Secret]
    P --> P1[Two Application Replicas]
    P --> P2[AWS ALB Ingress]
    P --> P3[EBS gp3 Storage - 5 GiB]
    P --> P4[EKS Node IAM Registry Access]
```

### Environment Comparison

| Configuration | Development | Production-style |
|---|---|---|
| Platform | Minikube | Amazon EKS |
| Namespace | minishop-dev | minishop-prod |
| Frontend replicas | 1 | 2 |
| Backend replicas | 1 | 2 |
| PostgreSQL replicas | 1 | 1 |
| Ingress class | nginx | alb |
| External access | minishop.local | ALB DNS hostname |
| StorageClass | standard | gp3 |
| Database storage | 1 GiB | 5 GiB |
| Registry authentication | Kubernetes image-pull secret | EKS node IAM role |
| Synchronization | Automatic | Manual |

The production-style environment increases application replicas while retaining a single PostgreSQL instance. It is not designed as a highly available database architecture.

## Argo CD Configuration

### AppProject

The MiniShop AppProject defines the permitted Git repository and deployment destinations.

Both development and production applications belong to the same logical project, with separate namespaces and intended cluster environments.

### Development Application

The development Application is configured with:

- Automatic synchronization.
- Automatic pruning.
- Self-healing.
- Namespace creation.
- Continuous reconciliation against the main Git branch.

### Production Application

The production Application uses manual synchronization.

Production image promotion is performed by updating the production overlay with a selected image version, reviewing the desired state and manually initiating synchronization.

Jenkins automatically updates only the development overlay.

## Continuous Delivery Workflow

1. A developer pushes application changes to GitHub.
2. Jenkins detects the source code changes.
3. Jenkins validates the application and builds Docker images.
4. Images are tagged using the application Git commit SHA.
5. Jenkins publishes the images to Amazon ECR.
6. Jenkins updates image references in the development Kustomize overlay.
7. Updated deployment configuration is committed to this repository.
8. Argo CD detects the Git changes.
9. Kubernetes performs a rolling update.
10. Application health and synchronization status are monitored.

## Persistent Storage

PostgreSQL is deployed using a StatefulSet with a PersistentVolumeClaim template.

The development environment uses Minikube's standard StorageClass.

The production-style environment uses a dedicated EBS-backed StorageClass with the following configuration:

| Property | Value |
|---|---|
| Provisioner | ebs.csi.aws.com |
| Volume type | gp3 |
| Encryption | Enabled |
| Reclaim policy | Retain |
| Volume binding | WaitForFirstConsumer |
| Volume expansion | Enabled |
| Requested capacity | 5 GiB |

The production StorageClass is managed separately from the application overlay and is applied during infrastructure deployment.

The Retain policy protects database storage from automatic deletion when its claim is removed. Retained EBS volumes require explicit lifecycle management.

## Application Health and Resource Management

Frontend and backend deployments include:

- Readiness probes.
- Liveness probes.
- CPU resource requests and limits.
- Memory resource requests and limits.
- Kubernetes rolling update behavior.

PostgreSQL includes a readiness probe using `pg_isready`.

These configurations support workload health monitoring, scheduling and controlled application updates.

## Security and Registry Authentication

Database credentials are supplied through Kubernetes Secrets created outside the Git repository.

For development, private Amazon ECR images are accessed through a dedicated image-pull secret associated with the application ServiceAccount.

Because ECR authentication tokens expire, a systemd timer was configured on the Ubuntu host to periodically refresh the Kubernetes registry secret.

For production, EKS worker nodes use IAM permissions to authenticate with Amazon ECR.

The production application ServiceAccount disables automatic mounting of its Kubernetes API token.

Sensitive database passwords and registry credentials are not included in the deployment manifests.

## Failure Recovery and Rollback Testing

The following scenarios were tested in the development environment.

### Scenario 1 — Continuous Delivery

An application source code change triggered Jenkins automatically.

Jenkins published updated container images and committed new image references to the GitOps repository. Argo CD synchronized the changes, and the updated frontend was verified through the application endpoint.

PostgreSQL data remained available after the update.

### Scenario 2 — CI Pipeline Failure

A deliberate frontend syntax error caused the validation stage to fail.

The pipeline stopped before publishing new images or updating deployment configuration. The previously deployed application remained unchanged.

Reverting the faulty application commit restored successful pipeline execution.

### Scenario 3 — Invalid Container Image

An invalid frontend image tag was introduced into the development GitOps overlay.

The new frontend pod entered an image-pull failure state, while the previous healthy frontend pod continued serving requests during the observed checks.

Argo CD reported the application as synchronized but progressing, demonstrating the distinction between synchronization status and application health.

### Scenario 4 — GitOps Rollback

The invalid image configuration was reverted using Git.

Argo CD reconciled the corrected desired state, the failed pod was removed, and the application returned to a healthy synchronized state.

### Scenario 5 — Resource Pruning

A temporary ConfigMap was introduced through Git and subsequently removed.

Argo CD automatically reconciled the changes and pruned the removed resource.

## Configuration Validation

Render the development manifests:

```bash
kustomize build k8s/overlays/dev
```

Render the production manifests:

```bash
kustomize build k8s/overlays/prod
```

These commands generate the final Kubernetes manifests without deploying resources.

## Operational Commands

Inspect the development environment:

```bash
kubectl --context minikube get pods -n minishop-dev
kubectl --context minikube get deployments -n minishop-dev
kubectl --context minikube get statefulsets -n minishop-dev
kubectl --context minikube get services -n minishop-dev
kubectl --context minikube get pvc -n minishop-dev
kubectl --context minikube get ingress -n minishop-dev
```

Inspect Argo CD applications:

```bash
kubectl --context minikube get applications -n argocd
```

Access the local Argo CD interface:

```bash
kubectl --context minikube port-forward \
  svc/argocd-server -n argocd 8081:443
```

The development Argo CD interface is accessible at:

```text
https://localhost:8081
```

## Git-Based Rollback

Review deployment history:

```bash
git log --oneline
```

Revert an incorrect deployment configuration:

```bash
git revert <GITOPS_COMMIT_SHA>
git push origin main
```

Argo CD reconciles the reverted configuration with the development cluster.

Git-based rollback preserves deployment history and maintains Git as the source of truth.

## Implementation Status

| Component | Status |
|---|---|
| Kubernetes base manifests | Implemented and deployed |
| Development Kustomize overlay | Implemented and tested |
| Production Kustomize overlay | Implemented and rendered |
| Argo CD development application | Implemented and tested |
| Argo CD production application | Configured |
| Jenkins GitOps integration | Implemented and tested |
| Automated synchronization | Verified |
| Automated pruning | Verified |
| Self-healing | Configured |
| Git-based rollback | Verified |
| PostgreSQL persistence | Verified in development |
| AWS ALB and EBS integration | Configured for production |
| Live EKS deployment | Not verified |

The development GitOps workflow was successfully implemented and tested using Minikube and Amazon ECR.

The production-style deployment configuration targets Amazon EKS and is integrated with the accompanying Terraform infrastructure implementation.

Reproducing the deployment requires accessible container images, valid AWS credentials where applicable, and environment-specific configuration.

## Author

**Abdelrahman Agha**

DevOps & Cloud Engineering Project

[GitHub Profile](https://github.com/agha177)
