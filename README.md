<div align="center">

# Jayden Hill

**DevOps Engineer | Platform Engineering | Kubernetes & GitOps | Terraform | CI/CD | Azure | Cloud Security**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jayden-hill-08ba02329/)
[![Portfolio](https://img.shields.io/badge/3D%20Portfolio-222222?style=for-the-badge&logo=threedotjs&logoColor=white)](https://portfolio.crimsonbadger.org)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jayden.d.h04@gmail.com)

---

B.S. Cybersecurity & Information Assurance | 10x Industry Certified | Azure Cloud Security | M.S. Software Engineering (DevOps) — In Progress

I build infrastructure that deploys from Git: Terraform pipelines on Azure that sign in without stored cloud keys, and a bare-metal Kubernetes cluster at home that Argo CD keeps in step with its repository. Focused on automation, least-privilege access, secrets management, and monitoring.

</div>

---

## Certifications

<div align="center">

![AZ-104](https://img.shields.io/badge/Microsoft-AZ--104%20Azure%20Administrator-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
[![Terraform Associate](https://img.shields.io/badge/HashiCorp-Terraform%20Associate-7B42BC?style=flat-square&logo=terraform&logoColor=white)](https://www.credly.com/users/jaydendh)
[![AZ-900](https://img.shields.io/badge/Microsoft-AZ--900-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/api/credentials/share/en-us/jayden-7296/8E3C21D2CD7CE40A?sharingId=5911BDD371A0D73C)
[![CySA+](https://img.shields.io/badge/CompTIA-CySA%2B-red?style=flat-square&logo=comptia&logoColor=white)](https://www.credly.com/users/jaydendh)
[![Security+](https://img.shields.io/badge/CompTIA-Security%2B-red?style=flat-square&logo=comptia&logoColor=white)](https://www.credly.com/badges/aa112932-79d3-4bfb-9e5a-2251abcbb71f/public_url)
[![Network+](https://img.shields.io/badge/CompTIA-Network%2B-red?style=flat-square&logo=comptia&logoColor=white)](https://www.credly.com/badges/8e79ce47-c453-4ede-9813-7f68effddfe1/public_url)
[![A+](https://img.shields.io/badge/CompTIA-A%2B-red?style=flat-square&logo=comptia&logoColor=white)](https://www.credly.com/badges/7a63b311-913c-4de8-8f73-d20db31c66d2/public_url)
[![PenTest+](https://img.shields.io/badge/CompTIA-PenTest%2B-red?style=flat-square&logo=comptia&logoColor=white)](https://www.credly.com/users/jaydendh)
[![ITIL](https://img.shields.io/badge/ITIL-Foundations-purple?style=flat-square)](https://www.credly.com/users/jaydendh)
[![Linux](https://img.shields.io/badge/LPI-Linux%20Essentials-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.credly.com/users/jaydendh)

</div>

---

## Featured DevOps Projects

| Project | Description | Tech |
|---------|-------------|------|
| [GitOps Homelab](https://github.com/jaydendh/Homelab) | Bare-metal 3-node Kubernetes platform where a `git push` is the deployment: Argo CD finds every app folder, applies it, and reverts manual changes. Runs behind its own firewall, with metrics, alerts, and HTTPS | k3s, Argo CD, Helm, Traefik, Prometheus, Grafana, Proxmox, OPNsense |
| [Kubernetes MCP Server](https://github.com/jaydendh/k3s-mcp) | Python service that lets an AI assistant troubleshoot my cluster through 8 read-only tools. Runs as a non-root container with a least-privilege ServiceAccount, and has tests | Python, FastAPI, Docker, GHCR, Kubernetes RBAC, Argo CD |
| [Azure Cloud Security Baseline](https://github.com/jaydendh/Azure-Cloud-Security-Baseline) | CIS Azure Foundations policy-as-code, Key Vault reachable only over a Private Endpoint, and a least-privilege custom RBAC role. Terraform plans on pull requests and applies on merge | Terraform, GitHub Actions, OIDC, Key Vault, Azure Policy, Defender for Cloud, KQL |
| [Azure Uptime Monitor](https://github.com/jaydendh/Uptime-Monitor) | Serverless check of a site every 5 minutes for availability, latency, and content, with email and SMS alerts on failure. Same plan-and-apply pipeline | Terraform, GitHub Actions, OIDC, Azure Functions, Python, App Insights |
| [Azure VM Security Hardening](https://github.com/jaydendh/Security-Hardening-Linux-IaC) | CIS Level 1 hardening of Ubuntu and Windows Server VMs on first boot, with every control verified, a drift test, and least-privilege users. Same plan-and-apply pipeline | Terraform, GitHub Actions, OIDC, CIS Benchmark, auditd, PAM, UFW |
| [Azure Automated Backup](https://github.com/jaydendh/Automated-Backup) | Geo-redundant backups with versioning and lifecycle tiers, an alert when no backup arrives for 24 hours, and a daily confirmation email | Terraform, Blob Storage, Logic Apps, Azure Monitor, Log Analytics |
| [3D Portfolio](https://portfolio.crimsonbadger.org) | Live site: a 3D studio you walk through in the browser, with these projects, an animated map of my homelab, and my own music. Every push to `main` deploys it | JavaScript, Three.js, Blender, Web Audio, Vercel |

The Baseline, Uptime Monitor, and VM Hardening pipelines sign in to Azure with OIDC federated credentials, so no long-lived cloud secrets are stored in GitHub.

---

## Home Lab Projects

Everything below runs on my [Homelab](https://github.com/jaydendh/Homelab): bare metal behind an OPNsense firewall, a Proxmox hypervisor, a 3-node k3s cluster deployed through GitOps with Argo CD, and a Netcup VPS outside the house.

| Project | Description | Tech |
|---------|-------------|------|
| [Argo CD](https://github.com/jaydendh/Homelab/blob/main/kubernetes/argocd/README.md) | GitOps controller installed with Helm; a `git push` to the repo deploys changes to the cluster | Argo CD, Helm, Traefik, k3s |
| [Monitoring](https://github.com/jaydendh/Homelab/blob/main/kubernetes/monitoring/README.md) | Cluster metrics, dashboards, and alert rules from the kube-prometheus-stack chart | Prometheus, Grafana, Alertmanager, Helm |
| [Security Hub](https://github.com/jaydendh/Homelab/blob/main/kubernetes/apps/security/README.md) | Scans images and machines for known holes, watches for trouble, and has local AI agents explain what to fix first | Python, Trivy, Kubernetes, Ollama, Argo CD |
| [Lab HTTPS](https://github.com/jaydendh/Homelab/blob/main/kubernetes/apps/https/README.md) | Wildcard Let's Encrypt certificate requested, renewed, and served to every app automatically | cert-manager, Traefik, Cloudflare DNS |
| [Homepage](https://github.com/jaydendh/Homelab/blob/main/kubernetes/apps/homepage/README.md) | Status page I wrote for the whole lab: alerts, services, and load of the cluster, Proxmox, and the VPS | Python, JavaScript, Prometheus, Kubernetes |
| [Uptime Kuma](https://github.com/jaydendh/Homelab/blob/main/kubernetes/apps/uptime-kuma/README.md) | Uptime monitor deployed from hand-written manifests, reached by hostname through Traefik, synced by Argo CD | Kubernetes, Traefik, Argo CD |
| [TrueNAS](https://github.com/jaydendh/Homelab/blob/main/proxmox/truenas/README.md) | ZFS storage VM sharing data over NFS and SMB to Jellyfin, desktops, and the cluster | TrueNAS, ZFS, NFS, SMB |
| [Jellyfin](https://github.com/jaydendh/Homelab/blob/main/proxmox/jellyfin/README.md) | Self-hosted media server in an LXC container with GPU (NVENC) transcoding | Jellyfin, LXC, NVIDIA NVENC |

---

## Technical Skills

<div align="center">

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat-square&logo=opnsense&logoColor=white)
![TrueNAS](https://img.shields.io/badge/TrueNAS-0095D5?style=flat-square&logo=truenas&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

</div>

<div align="center">

**Platform Engineering:** Terraform Modules | Reusable IaC | Multi-Cloud Infrastructure | Environment Parity

**Azure Administration:** Entra ID & RBAC | Virtual Networking | Compute | Storage | Monitoring & Governance

**Kubernetes & GitOps:** k3s | Helm | Argo CD | Traefik Ingress | Hand-Written Manifests | Persistent Storage

**Observability:** Prometheus | Grafana | Alertmanager | Uptime Kuma

**Virtualization & Storage:** Proxmox VE (VMs, LXC) | TrueNAS | ZFS | NFS

**Cloud Security:** SIEM | Threat Detection | Incident Response | Vulnerability Scanning | Malware Analysis | EDR

**Compliance:** NIST 800-171 | CMMC Level 2 | MITRE ATT&CK | ITIL

**Networking:** OPNsense | VLANs | VPN (Tailscale / WireGuard) | Firewalls | Network Segmentation | DNS | Zero Trust

</div>
