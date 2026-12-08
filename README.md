# SafeShip

SafeShip is a planned deployment platform for building, securing, and releasing
applications with deployment risk checks, shadow verification, and canary
rollouts. This repository currently contains the target monorepo scaffold; it
is not yet a working implementation.

## Project goals

- Connect GitHub repositories and configure projects and environments.
- Build and scan application images, then sign and publish approved artifacts.
- Deploy through GitOps and monitor rollout health.
- Use security, shadow, cost, and historical incident evidence to inform release
  decisions.
- Support promotion, hold, rollback, and block actions with an audit trail.

## Repository layout

```text
.
├── apps/
│   ├── website/                 # Public product website
│   ├── user-dashboard/          # Customer project and deployment UI
│   ├── admin-dashboard/         # Platform administration UI
│   ├── documentation/
│   └── status-page/
├── services/                    # Node.js and Express backend services
├── packages/                    # Shared TypeScript libraries
├── database/                    # SQL schemas, migrations, and seed data
├── infrastructure/              # Terraform, Kubernetes, Helm, and Docker
├── gitops/                      # GitOps configuration in this repository
├── safeship-gitops/             # Example separate GitOps repository layout
├── security/                    # Scanning, signing, and policy configuration
├── observability/               # Metrics, dashboards, logs, and SLOs
├── chaos/                       # Fault scenarios and recovery tests
├── evaluation/                  # Baselines, benchmarks, and outcome metrics
├── examples/                    # Example applications for deployment
├── tests/
├── scripts/
└── docs/
```

### Applications

The web applications use React, TypeScript, and Vite. Shared UI components,
API clients, types, authentication, permissions, validation, logging, events,
and configuration belong in `packages/`.

### Services

The planned Node.js/Express services are:

| Service | Responsibility |
| --- | --- |
| `api-gateway` | HTTP/WebSocket entry point, routing, and request middleware |
| `auth-service` | Authentication, sessions, tokens, MFA, and RBAC |
| `project-service` | Workspaces, projects, environments, variables, and policies |
| `github-service` | GitHub OAuth/app integration, repositories, webhooks, and detection |
| `build-orchestrator` | Source checkout, builds, scans, signing, and artifacts |
| `deployment-service` | Deployment lifecycle, GitOps updates, and rollout strategies |
| `runtime-service` | Application runtime, scaling, networking, and health |
| `domain-service` | Generated/custom domains, DNS, certificates, and ingress |
| `notification-service` | User and platform notifications |
| `risk-engine` | Release signals, hard gates, scoring, and decisions |
| `shadow-analyzer` | Traffic mirroring and release comparison evidence |
| `cost-analyzer` | Resource cost estimates, forecasts, and budget policies |
| `incident-memory` | Incident storage, similarity search, and feedback |
| `ai-assistant` | Evidence-based explanations and fix recommendations |

## Planned deployment flow

```text
GitHub
  → queue and build
  → security scan and image signing
  → image registry
  → GitOps deployment
  → shadow verification and cost checks
  → canary rollout and risk decision
  → promote, hold, rollback, or block
```

The intended deployment lifecycle includes creation, queueing, cloning, building,
scanning, signing, image publishing, deployment, shadow verification, cost
checks, progressive canary traffic, and a final healthy/live state. First
deployments use synthetic tests and health checks because no stable baseline is
available yet.

## Technology direction

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Zustand,
  TanStack Query, Recharts, React Flow, and xterm.js
- **Backend:** Node.js, Express, TypeScript, PostgreSQL, Prisma, Redis,
  BullMQ, Socket.IO, JWT, and GitHub OAuth
- **Platform:** AWS EKS/ECR, BuildKit/Buildpacks, Terraform, Helm, Argo CD,
  Argo Rollouts, and Istio
- **Security and observability:** Trivy, Gitleaks, SonarQube, Syft, cosign,
  Kyverno, Prometheus, Grafana, Loki, Alloy, OpenTelemetry, and OpenCost
- **Repository tooling:** pnpm and Turborepo

These are planned technologies; their configuration and integrations may not
be implemented yet.

## Development status

The folders and files represent the target structure only. Placeholder files
do not contain application logic, and package scripts, service startup, tests,
and deployment workflows may need implementation before they can be run.
No AWS resources are provisioned by this scaffold.

The repository includes `.env.example` as a place for documented environment
variable names. Put local values in an untracked `.env` file and never commit
credentials, tokens, or other secrets.

Git does not track empty directories. Since `.gitkeep` placeholders were
removed, an empty folder will only appear in a clone after a real file is added
to it.

## Planned delivery phases

1. **Semester 5:** GitHub import, Docker builds, live application URL,
   deployment history, and authentication.
2. **Semester 6:** EKS, GitOps, tenancy, security, monitoring, and canary
   deployments.
3. **Semester 7:** Shadow verification, risk and cost analysis, incident
   memory, AI assistance, chaos testing, and evaluation.