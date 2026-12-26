# Azure Static Web App + GitHub Actions CI/CD

**Built December 25, 2026 by LaRon Telford**

Live site: https://witty-ground-0add4cd10.8.azurestaticapps.net
Source repo: https://github.com/RonTelford/bosstech-it-lab

## What I built
- Azure Static Web App **bosstechIT** (Free tier) in resource group `vm-course01_group`
- Public GitHub repo with a Boss Tech IT Lab landing page (`index.html`)
- GitHub Actions workflow (`.github/workflows/azure-static-web-apps.yml`) that deploys on every push to `main`
- Deployment token stored as a GitHub Actions repository secret (`AZURE_STATIC_WEB_APPS_API_TOKEN`) — never in code

## The pipeline
Push to GitHub → GitHub Actions builds → Azure Static Web Apps publishes live worldwide with HTTPS.

First run: **Success in 49 seconds**, verified live showing "Boss Tech IT Lab" and "Optimization drives outcomes."

## What I learned
- **Static vs dynamic:** static serves the same files to every visitor from cache; dynamic builds pages per user from a database. A static front end can call an API (Azure Functions) for dynamic data.
- **App Service quota:** my Azure free-trial subscription has 0 App Service quota (Free F1 and Basic B1, Central US and East US), so App Service creation was blocked. I pivoted to Static Web Apps Free tier instead of upgrading the subscription and removing spending-limit protection.
- **Secrets handling:** the Azure deployment token lives only in GitHub Actions secrets; the workflow references it by name.
- **Cost control:** Free tier ($0, 100 GB bandwidth/month). The trial subscription clock still applies — code is safe in GitHub and redeploys in minutes.
- **CI/CD:** Continuous Integration builds/tests on every push; Continuous Deployment publishes automatically. IaC (ARM/Bicep) deploys infrastructure, CI/CD deploys the app on it.

## Proof links
- Live site: https://witty-ground-0add4cd10.8.azurestaticapps.net
- Source repo: https://github.com/RonTelford/bosstech-it-lab
- Actions run #1 (Success, 49s): https://github.com/RonTelford/bosstech-it-lab/actions/runs/51868899687
