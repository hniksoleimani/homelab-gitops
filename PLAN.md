# homelab-gitops: plan

## Goal

Build a small but production-shaped Kubernetes platform from bare servers to canary deploys, run it entirely through Git, and add a complete observability stack with SLOs.

## Context

This is the core Kubernetes project and the base for later work: the observability stack lives here, and `k8s-ai-inference` deploys onto this cluster. Keep running costs low: cheap VPSs or home hardware, AWS only if needed for a final demo.

## Decisions

- k3s instead of managed Kubernetes, to keep costs low and show the full setup.
- Everything after the bootstrap is deployed by Argo CD from this repo (no manual `kubectl apply`).
- The observability stack (portfolio project 4) is part of this repo, as apps on the cluster.

## Workflow

Every feature follows the same steps. Nothing starts until Hani says "go".

1. **Agree:** confirm the "Done when" for the feature.
2. **Branch:** `git switch <branch>` (already created from `main`).
3. **Build:** only that feature; keep notes in `NOTES.md`.
4. **Check:** it runs from a clean state with the documented commands.
5. **Review:** Hani checks it; repeat 3–4 until approved.
6. **Merge:** merge into `main`, mark the feature Done below.

## Features

| # | Feature | Branch | Done when | Status |
|---|---|---|---|---|
| 0 | Infra choice & budget | `docs/infra-choice` | Provider or hardware chosen, monthly cost estimated, diagram of nodes and network | Planned |
| 1 | Provisioning | `feature/provisioning` | OpenTofu creates the servers and DNS; Ansible installs k3s; one command from zero to a working cluster | Planned |
| 2 | GitOps bootstrap | `feature/argocd` | Argo CD installed; app-of-apps syncs everything under `apps/` from Git | Planned |
| 3 | Ingress & TLS | `feature/ingress-tls` | Ingress controller plus cert-manager; a demo app reachable on HTTPS via Cloudflare DNS | Planned |
| 4 | Secrets | `feature/secrets` | Secrets managed without plain text in Git (External Secrets or Sealed Secrets) | Planned |
| 5 | Canary releases | `feature/rollouts` | Argo Rollouts canary for a demo app, with automatic rollback on bad metrics | Planned |
| 6 | Backups & DR | `feature/velero` | Velero backups to object storage; a namespace deleted and restored with measured time | Planned |
| 7 | Observability | `feature/observability` | OTel Collector → Prometheus, Loki, Tempo → Grafana; dashboards for cluster and demo app | Planned |
| 8 | SLOs & alerts | `feature/slo-alerts` | An SLO with error budget for the demo app; alerts to Telegram/Slack; chaos script proves they fire | Planned |
| 9 | Write-up | `docs/case-study` | README, diagrams and case study with numbers (provision time, deploy time, restore time, cost) | Planned |

## Portfolio deliverables

- Portfolio card: "GitOps platform from bare VPS to canary deploys"
- Portfolio card: "From logs to SLOs: observability on Kubernetes"
- Case-study pages for both, linking to this repo

## Open questions

- [ ] Where does the cluster run: which VPS provider, or home hardware?
- [ ] Monthly budget limit?
- [ ] Domain for demo apps (e.g. `*.lab.haniniksoleimani.com`)?
- [ ] Alert channel: Telegram or Slack?
