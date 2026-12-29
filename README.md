<a href="https://ondrejgomola.com/"><img src="assets/banner.svg" alt="oj@lab:~$ whoami: Ondrej Gomola, IT infrastructure & support engineer in Dublin. Built with AI. Broken by me. Fixed by both." width="100%"></a>

### Hi, I'm Oj 👋

IT infrastructure and support engineer in Dublin, working with Windows and macOS endpoints, Microsoft 365, Azure and site networking at a regulated medical technology site. At home I design, run and secure my own small datacenter, and use it to build real-world infrastructure skills. I test failover by pulling cables and write up what I learn, mistakes included.

**🌐 [ondrejgomola.com](https://ondrejgomola.com/)** · **🏔️ [everestlab.ai](https://everestlab.ai)** · **📝 [Lab notes](https://ondrejgomola.com/lab-notes/)** · **🗄️ [Homelab tour](https://ondrejgomola.com/homelab)** · **📄 [CV](https://ondrejgomola.com/cv)** · **💼 [LinkedIn](https://www.linkedin.com/in/ondrejgomola/)**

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

**EverestLab: three platforms for people who run their own servers**

Website: [everestlab.ai](https://everestlab.ai) · GitHub: [everestlab-ai](https://github.com/everestlab-ai)

| Platform | What it does | Status |
|---|---|---|
| [**Labsight**](https://github.com/ojplayerone/labsight) | See your whole lab from one place: Proxmox VE, PBS, Portainer, UniFi Network & Protect, Home Assistant, GitHub and websites, with alerts, a live topology map (network, compute, storage, power) and two years of history as charts. FastAPI + Caddy, HTTPS, passkeys and 2FA, read-only APIs. | ready to use |
| [**SouthCol**](https://everestlab.ai/#southcol) | Check your oxygen before the summit: records every change in Proxmox VE and restores backups in a sandbox to prove that they boot. | runs in my lab, code not public yet |
| [**Crevasse**](https://everestlab.ai/#crevasse) | Find the cracks before you fall in: daily checks for connections that a quantum computer could open later, and for known vulnerabilities on Debian and Ubuntu. | runs in my lab, code not public yet |

**More projects**

| Project | What it does |
|---|---|
| [**labsight-mcp**](https://github.com/ojplayerone/labsight-mcp) | Read-only MCP server that lets Claude check the lab through Labsight, including "what goes down if this fails?" and "what happened during this morning's updates?". No write tools, no addresses or alarm data, full threat model. |
| [**proxmox-ha-tools**](https://github.com/ojplayerone/proxmox-ha-tools) | Safe reboots and rolling updates for a Proxmox VE HA cluster: moves passthrough VMs that can't live-migrate out of the way, brings them home after boot, updates one node at a time and stops at the first problem. Bash; dry run by default; tested in CI against a simulated cluster. |
| [**homelab-runbooks**](https://github.com/ojplayerone/homelab-runbooks) | Runbooks and blameless incident write-ups from the lab (Proxmox HA on ZFS replication, monthly updates, key-only SSH; a stale-NFS backup failure, Wi-Fi drops on node reboots), plus templates. CI fails on private IPs or secrets. |
| [**nfs-heal**](https://github.com/ojplayerone/nfs-heal) | Self-healing for NFS mounts that go stale after a NAS update: remounts and restarts what depends on them, and leaves slow or busy mounts alone. Bash + systemd; runs on Proxmox VE, PBS and Docker hosts. |
| [**ondrejgomola.com**](https://ondrejgomola.com/) | My portfolio and lab notes. Static HTML/CSS/JS on Cloudflare Workers, strict CSP, no cookies, and an interactive terminal with zsh, PowerShell and CMD. |
| _more coming_ | Small, documented tools for homelabs |

**Recent lab notes**
- [My security checker was wrong on day one](https://ondrejgomola.com/lab-notes/my-security-checker-was-wrong-on-day-one): 18 good results, one missed kernel, and why every tool needs a second opinion
- [My homelab has a memory now](https://ondrejgomola.com/lab-notes/my-homelab-has-a-memory-now): two years of history in my dashboard, and its first job explaining my own morning
- [A map that draws itself](https://ondrejgomola.com/lab-notes/a-map-that-draws-itself): my dashboard draws the lab, and an AI checks the map against my inventory
- [A flight recorder for my homelab](https://ondrejgomola.com/lab-notes/a-flight-recorder-for-my-homelab): recording every config change, and the two bugs the first real run found
- [Passkeys don't do IP addresses](https://ondrejgomola.com/lab-notes/passkeys-dont-do-ip-addresses): my dashboard on the phone's home screen, and the iPhone setting that "installed" isn't
- [The reboot that knocked my cameras off Wi-Fi](https://ondrejgomola.com/lab-notes/the-reboot-that-knocked-my-cameras-off-wifi): blaming Home Assistant, then finding a network loop

<sub>📫 ogomola@proton.me · Try <code>quiz</code> in the terminal on <a href="https://ondrejgomola.com/">my homepage</a>.</sub>
