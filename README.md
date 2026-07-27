# Hi I'm Star (they/them)

Currently IT Engineer apprentice with goals of moving into Infrastructure

## Goals
Leverage my homelab to emulate enterprise infrastructure and develop hands-on experience with tooling used in roles like Infrastructure and DevOps.

## Languages
- Bash
- YAML
- Python
- JSON
- PowerShell

## Homelab

Infra node running services behind Traefik reverse proxy with split-horizon DNS, on bare metal AlmaLinux.

### Services
- Forgejo
- Nextcloud
- Firefly III
- Calibre-Web Automated
- Home Assistant
- Prometheus + Grafana
- Pi-hole
- Portainer
- Traefik
- HashiCorp Vault

### Network
- **Router & Firewall:** Configured using VyOS, emulating a scriptable environment similar to JunOS, on a Protectli VP2420
- **Switching:** Multiple VLANs configured for network isolation between Server, Client, and IoT
- **Premise:** A fully scriptable environment that can be replicated with consistency

### Planned additions
- Proxmox in place of bare metal AlmaLinux, for running LXC containers and isolated VMs
- Backups using a Hetzner Storage Box with BorgBackup
- IaC tooling like Terraform/OpenTofu, Ansible/Chef/Puppet on my own containers and VMs
- CI/CD tools like GitHub Actions, GitLab, ArgoCD to build my own pipelines
- K3s cluster on mini PCs/old laptops
- Add Datadog to the monitoring stack