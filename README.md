# Star (they/them)
*IT infrastructure apprentice → DevOps & automation*

I work at an MSP where I provision and support infrastructure across multiple client environments — Active Directory, M365, networking, and endpoint management at scale. Outside of work I run my own infrastructure lab, where I am learning industry standard toolsing as well providing services that have tangible use case. 

Currently building toward a move into DevOps or infrastructure engineering. The homelab is where that work happens in practice.

---

## Infrastructure lab

### Server

Dell PowerEdge T330 running `Alma Linux` — chosen deliberately as an RHEL-compatible enterprise distribution rather than a consumer desktop distro. Alma is what production Linux environments look like.

### Containerised services

| Service | Purpose |
|---|---|
| **Traefik** | Reverse proxy with automatic TLS — all services routed through a single entry point with proper cert management |
| **Prometheus + Grafana** | Full observability stack with Node Exporter — dashboards covering CPU, memory, disk I/O, and network per host |
| **Pi-hole** | Authoritative DNS for internal network — split-horizon resolution, local records, and upstream forwarding to Cloudflare |
| **Firefly III** | Self-hosted personal finance platform, running behind Traefik with data importer configured |

### Bare metal services

| Service | Purpose |
|---|---|
| **Tailscale** | Zero-trust remote access — all external connectivity runs through the mesh VPN, no open ports |
| **Samba** | SMB file share with per-user permissions — mirrors how file shares are managed in a domain environment |

---

## Network

| | |
|---|---|
| Router | Protectli VP2420 · VyOS · configured via CLI |
| Switch | MikroTik CRS310-8G+2S+IN · RouterOS CLI |
| Segmentation | VLANs — lab, trusted, IoT |
| DNS | Pi-hole internal + Cloudflare public records |
| Remote access | Tailscale mesh — no exposed services |

VyOS and RouterOS are both CLI-first — the network is configured the same way a production environment would be, not through a GUI.

---

## Currently learning

**Automation & IaC**
- Python — scripting against infrastructure APIs
- Ansible — configuration management
- Terraform — provisioning on Oracle Cloud free tier
- Bash — system automation

**CI/CD & orchestration**
- GitHub Actions — pipeline automation
- Gitea/Forgejo — self-hosted Git
- Kubernetes (k3s) — container orchestration

---

## Planned additions

- HashiCorp Vault — secrets management, replacing any plaintext config values
- Home Assistant — home automation, integrated into the existing network segment



<!--
**st4rb4t/st4rb4t** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
