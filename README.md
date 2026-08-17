Hi I'm Star (they/them)

Currently an IT Engineer apprentice, moving into Infrastructure.

## Goals
Leverage my homelab to emulate enterprise infrastructure and develop 
hands-on experience with tooling used in Infrastructure and DevOps roles.

## Daily Driver
Linux across the board — Fedora (desktop), Debian (laptop), AlmaLinux (server).
Terminal-first workflow (Neovim, tmux).

## Languages / Scripting
- Bash
- PowerShell
- YAML
- JSON
- Learning: Python

## Homelab
Proxmox host running AlmaLinux LXCs/VMs, containerised services behind 
Traefik reverse proxy with split-horizon DNS.

### Services (Docker Compose)
- Forgejo
- Nextcloud
- Firefly III
- Calibre-Web Automated
- Home Assistant
- Prometheus + Grafana
- Pi-hole
- Portainer
- Traefik
- OpenBao + Vaultwarden

### Network
- **Router & Firewall:** VyOS on a Protectli VP2420 — scriptable, JunOS-like config
- **Switching:** MikroTik, multiple VLANs isolating Server/Client/IoT/Guest traffic
- **Premise:** fully scriptable, reproducible from config

### Backup & DR
BorgBackup automating off-site backups to a Hetzner Storage Box, 
covering both containerised services and NFS shares.

## Planned additions
- IaC: Terraform/OpenTofu, Ansible
- CI/CD: Forgejo Actions, GitLab, ArgoCD
- K3s cluster on mini PCs/old laptops
- Datadog added to the monitoring stack
