# homelab-gitops

A small production-style Kubernetes platform: provisioned as code, deployed by **GitOps**, with canary releases, backups and full observability.

> Status: planning. See [PLAN.md](PLAN.md) for milestones.

## What this is

k3s on 1–3 cheap VPSs (or home machines), built from code and managed entirely from this repo by Argo CD. It also hosts the observability stack and is the cluster the `k8s-ai-inference` project deploys onto.

## Planned stack

OpenTofu/Terraform · Ansible · k3s · Argo CD (app-of-apps) · Traefik or ingress-nginx · cert-manager · External Secrets / Sealed Secrets · Argo Rollouts · Velero · OpenTelemetry · Prometheus · Loki · Tempo · Grafana

## Repository layout (planned)

```
infra/        # OpenTofu: servers, network, DNS
ansible/      # node setup, k3s install
clusters/     # Argo CD app-of-apps entry point
apps/         # platform and demo apps (Helm/Kustomize)
docs/         # diagrams, runbooks, write-up notes
```
