# Kubernetes GitOps Setup for WordPress with FluxCD

This repository contains all manifests needed to deploy a complete WordPress stack on Kubernetes using GitOps principles with FluxCD.

## Architecture Overview

- **k3s**: Lightweight Kubernetes distribution
- **FluxCD**: GitOps tool for cluster reconciliation
- **MetalLB**: Bare-metal load balancer
- **ingress-nginx**: Ingress controller with custom Lua plugin for 404 redirects
- **MySQL**: Database for WordPress
- **WordPress**: Application deployment
- **Monitoring Stack**: Prometheus, Loki, Grafana, and Promtail

## Repository Structure

```
gitops/
├── base/              # Base configurations
├── apps/              # Application deployments (MySQL, WordPress)
├── infrastructure/    # Infrastructure components (MetalLB, ingress-nginx)
├── monitoring/        # Monitoring stack (Prometheus, Loki, Grafana)
└── secrets/           # Encrypted secrets
```

## Features

1. **GitOps Deployment**: All deployments are managed declaratively via FluxCD
2. **Secret Encryption**: SOPS with age is used for secret encryption
3. **Custom 404 Redirects**: ingress-nginx configured with Lua plugin to redirect 404s to google.com
4. **Complete Monitoring**: Full observability stack with logs and metrics
5. **Load Balancing**: MetalLB provides LoadBalancer services on bare-metal

## Setup Instructions

1. Generate age key pair:
   ```bash
   age-keygen -o age.agekey
   ```

2. Configure SOPS with the public key

3. Encrypt sensitive data:
   ```bash
   sops --encrypt --in-place gitops/secrets/mysql-secret.sops.yaml
   ```

4. Bootstrap FluxCD to your GitHub repository:
   ```bash
   flux bootstrap github \\
     --owner=<your-username> \\
     --repository=<your-gitops-repo> \\
     --branch=main \\
     --path=./gitops
   ```

## Endpoints

- WordPress: http://app.local
- Grafana: http://app-monitor.local
- Prometheus: http://prometheus.local (when configured)

## Custom 404 Handling

The ingress-nginx controller is configured with a custom Lua script that redirects all 404 (Not Found) responses to google.com. This applies to any incoming request where the ingress-nginx resource is not found.

## Monitoring

All application logs are shipped to Loki via Promtail. Grafana provides dashboards to visualize WordPress logs and other cluster metrics.

## Files Included

- `gitops/` - All Kubernetes manifests for GitOps deployment
- `setup-instructions.md` - Complete setup instructions
- `age.agekey` - Age key pair for secret encryption
- `wordpress-logs-dashboard.json` - Sample Grafana dashboard for WordPress logs