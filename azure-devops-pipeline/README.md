# Azure DevOps Pipeline CI/CD Lab

**Date:** December 26, 2026
**Built and verified by:** LaRon Telford

Deployed the same Boss Tech IT Lab page through **Azure DevOps Pipelines** that
GitHub Actions deployed on December 25, 2026 — same site, second delivery truck.
Azure DevOps is Microsoft's house version of the GitHub toolset (Repos, Pipelines,
Boards), which is why hybrid Microsoft shops often standardize on it.

## What was built

- Azure DevOps organization: `bosstech-it`, private project `BossTechITLab`
- Repo imported from GitHub: `bosstech-it-lab` (index.html, README.md)
- Pipeline defined in `azure-pipelines.yml` at the repo root:
  - Trigger: push to `main`
  - Agent: Microsoft-hosted `ubuntu-latest` (the `AzureStaticWebApp@0` task
    runs on Linux agents only)
  - Step: `AzureStaticWebApp@0` deploy with `skip_app_build: true`
    (plain HTML, nothing to compile)
- Deployment token stored as a **secret pipeline variable**
  (`deployment_token`) — never in YAML, never in chat
- Free-tier parallel jobs unlocked by linking the Azure free-trial
  subscription for billing: 1 Microsoft-hosted job, 1,800 minutes/month

## Proof

- Pipeline run **#20261226.1** — Success, 51s total (deploy step 40s),
  December 26, 2026, 3:39 PM CST
- Live site verified after deploy:
  https://witty-ground-0add4cd10.8.azurestaticapps.net
- Source repo: https://github.com/RonTelford/bosstech-it-lab
- Previous GitHub Actions deploy of the same site:
  `../azure-static-web-app-cicd/`

## Key learning

GitHub Actions and Azure Pipelines do the same CI/CD job. The differences that
matter: where the code lives (GitHub vs Azure Repos), where secrets live
(GitHub Actions secrets vs pipeline variables), and the agent pool. New Azure
DevOps organizations start with zero Microsoft-hosted parallel jobs — linking
an Azure subscription for billing enables the free grant.
