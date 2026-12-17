<a href="https://ondrejgomola.com/"><img src="assets/banner.svg" alt="oj@lab:~$ whoami: Ondrej Gomola, IT infrastructure & support engineer in Dublin. I keep the servers up. Mostly." width="100%"></a>

### Hi, I'm Oj 👋

IT infrastructure and support engineer in Dublin, working with Windows and macOS endpoints, Microsoft 365, Azure and site networking at a regulated medical technology site. At home I design, run and secure my own small datacenter, and use it to build real-world infrastructure skills. I test failover by pulling cables and write up what I learn, mistakes included.

**🌐 [ondrejgomola.com](https://ondrejgomola.com/)** · **📝 [Lab notes](https://ondrejgomola.com/lab-notes/)** · **🗄️ [Homelab tour](https://ondrejgomola.com/homelab)** · **📄 [CV](https://ondrejgomola.com/cv)** · **💼 [LinkedIn](https://www.linkedin.com/in/ondrejgomola/)**

**What I work on**
- 3-node **Proxmox VE** cluster with HA, ZFS replication and automated rolling updates
- **Proxmox Backup Server** with encrypted, verified nightly backups
- **UniFi** networking: VLANs, zone-based firewall, IPS, WireGuard VPN
- **Docker** services managed with Portainer
- **Home Assistant** and UniFi Protect for home automation and security
- Documentation, runbooks and least-privilege access as standard

**Tools**

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white)
![Ubiquiti](https://img.shields.io/badge/UniFi-0559C9?logo=ubiquiti&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-D83B01?logo=microsoft&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-18BCF2?logo=homeassistant&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

**Projects**

| Project | What it does |
|---|---|
| [**Labsight**](https://github.com/ojplayerone/labsight) | One self-hosted page for Proxmox VE, PBS, Portainer, UniFi Network & Protect, Home Assistant, GitHub and websites, with alerts. FastAPI + Caddy, HTTPS, 2FA, idle sign-out, read-only APIs. |
| [**labsight-mcp**](https://github.com/ojplayerone/labsight-mcp) | Read-only MCP server that lets Claude check the lab through Labsight. No write tools, no addresses or alarm data, full threat model. |
| [**proxmox-ha-tools**](https://github.com/ojplayerone/proxmox-ha-tools) | Safe reboots and rolling updates for a Proxmox VE HA cluster: moves passthrough VMs that can't live-migrate out of the way, brings them home after boot, updates one node at a time and stops at the first problem. Bash; dry run by default; tested in CI against a simulated cluster. |
| [**homelab-runbooks**](https://github.com/ojplayerone/homelab-runbooks) | Runbooks and blameless incident write-ups from the lab (Proxmox HA on ZFS replication, monthly updates, key-only SSH; a stale-NFS backup failure, Wi-Fi drops on node reboots), plus templates. CI fails on private IPs or secrets. |
| [**nfs-heal**](https://github.com/ojplayerone/nfs-heal) | Self-healing for NFS mounts that go stale after a NAS update: remounts and restarts what depends on them, and leaves slow or busy mounts alone. Bash + systemd; runs on Proxmox VE, PBS and Docker hosts. |
| [**ondrejgomola.com**](https://ondrejgomola.com/) | My portfolio and lab notes. Static HTML/CSS/JS on Cloudflare Workers, strict CSP, no cookies, and an interactive terminal with zsh, PowerShell and CMD. |
| _more coming_ | Small, documented tools for homelabs |

**Recent lab notes**
- [Giving Claude read-only eyes on my homelab](https://ondrejgomola.com/lab-notes/read-only-eyes-for-claude): an MCP server that can look but never touch
- [Pulling the cable on purpose](https://ondrejgomola.com/lab-notes/pulling-the-cable-on-purpose): testing Proxmox HA failover for real
- [From GoDaddy to Cloudflare in one evening](https://ondrejgomola.com/lab-notes/godaddy-to-cloudflare-in-one-evening)
- [Least privilege for API tokens](https://ondrejgomola.com/lab-notes/least-privilege-for-api-tokens)

<sub>📫 ogomola@proton.me · Try <code>quiz</code> in the terminal on <a href="https://ondrejgomola.com/">my homepage</a>.</sub>
