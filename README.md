# Homelab Portfolio

> **Learning by building. Breaking things carefully. Writing down what I learn.**

This repository documents the beginning of my homelab journey using a repurposed **HP EliteDesk 800 G4 SFF** running **Proxmox VE**.

I am not presenting this repository as if I already know everything about Linux, networking, virtualization, or self-hosting. The point of the lab is the opposite: I am using real hardware and real services to move those subjects from theory into hands-on experience.

Each project includes what I was trying to accomplish, what I configured, what confused me, what broke, how I tested it, and what I learned from getting it working.

> 🔒 **Public portfolio note:** Documentation is sanitized. Example private IP addresses may be substituted for real values, and passwords, tokens, public IP addresses, private keys, private Tailscale hostnames/domains, device IDs, recovery material, and other sensitive identifiers are not intentionally published.

---

## 🧭 Where I Am Right Now

This is an **active beginner homelab**, not a finished environment.

The current goal is to keep adding useful services while gradually building stronger fundamentals in:

`Linux` · `Networking` · `Proxmox` · `DNS` · `Containers` · `Remote Access` · `Storage` · `Monitoring` · `Backup & Recovery` · `Troubleshooting`

### Current project progress

| # | Project | Status | What it pushed me to learn |
|---|---|---|---|
| 1 | [Proxmox Home Server Deployment](projects/01-proxmox-home-server/README.md) | ✅ Running / Expanded | Hypervisors, Linux bridges, static IPs, remote administration, filesystems, persistent storage |
| 2 | [Pi-hole DNS & DHCP Deployment on Proxmox](projects/02-pihole/README.md) | ✅ Running | DNS, DHCP/DNS interaction, LXC networking, `ping`, `dig`, live logs |
| 3 | [Secure Self-Hosted Application Deployment](projects/03-warroom/README.md) | ✅ Running | Tailscale, HTTPS, browser permissions, privacy-conscious self-hosting |
| 4 | [Self-Hosted Obsidian Vault Synchronization](projects/04-obsidian-syncthing/README.md) | ✅ Running | Syncthing, Linux services, multi-device sync, versioning |
| 5 | [Jellyfin Media Server Deployment on Proxmox](projects/05-jellyfin/README.md) | ✅ Running / Remotely Tested | LXC storage bind mounts, Linux permissions, Intel Quick Sync/VA-API, private remote streaming |
| 6 | [DVD Ripping and Hardware-Accelerated Media Encoding on Proxmox](projects/06-dvd-ripping/README.md) | ✅ Working / Manually Tested | Optical-device passthrough, DVD structure, FFmpeg, VA-API HEVC, stream selection, media troubleshooting |
| 7 | [Physical Homelab Monitoring Dashboard](projects/07-physical-homelab-dashboard/README.md) | ✅ Working / Standalone | Embedded networking, Arduino/C++, I²C sensors, Proxmox APIs, JSON, `lm-sensors`, systemd |
| 8 | [Self-Hosted Bitwarden Lite Password Manager](projects/08-bitwarden-lite/README.md) | ✅ Running / Backed Up / Restore Tested | Security-sensitive self-hosting, Docker, SQLite, Tailscale HTTPS, 2FA, backup automation, disaster recovery |
| 9 | [Self-Hosted Media Automation Stack](projects/09-media-automation-stack/README.md) | ✅ Working / End-to-end tested | Docker Compose, VPN isolation, service APIs, shared storage, path mapping, remote administration |
| 10 | [Raspberry Pi 5 Jellyfin Streaming Client](projects/10-rpi5-jellyfin-streaming-client/README.md) | ✅ Working / Travel Tested | Privacy-focused client design, LibreELEC, Kodi, Jellyfin sync, travel networking, K06 keyboard/IR remote |
| 11 | [Centralized Homelab Dashboard with Glance](projects/11-glance-dashboard/README.md) | ✅ Running / Remotely Accessible | Glance, Docker Compose, service monitoring, custom HTML/CSS, JSON telemetry, Tailscale Serve |
| 12 | [Dedicated 8 TB Media Storage Migration](projects/12-media-storage-migration/README.md) | ✅ Completed / Reboot Verified | SMART, GPT/ext4, rsync, LXC bind mounts, VPN port-sync, recovery testing |
| 13 | [Immich Photo and Video Management VM](projects/13-immich-photo-video-vm/README.md) | ✅ Deployed / Storage Verified | Proxmox VM, Debian 13, VirtioFS, Docker Compose, PostgreSQL, private HTTPS |
| 14 | [Self-Hosted Music Streaming with Navidrome](projects/14-navidrome-music-streaming/README.md) | ✅ Running / Playback Tested | Debian LXC, read-only music bind mount, systemd, Tailscale Serve, mobile client troubleshooting |
| 15 | [Music Acquisition and Automation with Lidarr, Soularr and slskd](projects/15-lidarr-soularr-slskd/README.md) | ✅ End-to-end Tested / Ongoing Troubleshooting | Docker Compose, VPN network isolation, Soulseek, API integration, file imports, storage paths |

---

## 🖥️ The Lab

### Main server

| Component | Current hardware |
|---|---|
| System | HP EliteDesk 800 G4 SFF |
| CPU | Intel Core i5-8500 |
| Memory | 32 GB RAM |
| Primary storage | 1 TB NVMe SSD |
| Media storage | 8 TB WD Red SATA HDD |
| Personal / backup storage | 4 TB Toshiba SATA HDD |
| Hypervisor | Proxmox VE |

### Other devices I use while learning

- **Fedora ThinkPad** — Linux workstation and networking practice
- **Windows laptop** — installer creation, administration, general workstation
- **ClockworkPi uConsole** — portable Linux/radio/network experimentation
- **Android phone** — remote administration, synchronized notes, and real-world client testing
- **Raspberry Pi Pico W** — standalone physical monitoring dashboard with local environmental sensing and live Proxmox telemetry
- **Raspberry Pi 5** — dedicated LibreELEC/Kodi Jellyfin streaming client

### Current high-level layout

```text
                         Internet
                            │
                            ▼
                       Home Router
                            │
             ┌──────────────┴──────────────┐
             │                             │
      Normal / client devices          HP EliteDesk
      ├── Fedora ThinkPad                  │
      ├── Android phone                    ▼
      └── Raspberry Pi 5              Proxmox VE
          LibreELEC/Kodi                   │
          Jellyfin client      ┌───────────┼───────────────────────────────┐
                               │           │                               │
                            Pi-hole     Application LXCs             SATA storage
                                       ├── War Room                    ├── Jellyfin
                                       ├── Syncthing                   ├── Backups
                                       ├── Jellyfin                    ├── Ripping
                                       ├── DVD Ripper                  └── Shared data
                                       ├── Bitwarden Lite
                                       ├── Navidrome
                                       ├── Immich (VM)
                                       └── Media Automation
                                           ├── Lidarr / Soularr / slskd
                                           ├── Seerr
                                           ├── Radarr / Sonarr
                                           ├── Prowlarr / Bazarr+
                                           └── qBittorrent → Gluetun → VPN

                              Raspberry Pi Pico W
                                      │
                                      └── Live Proxmox + room monitoring

                       Tailscale provides private remote access
```

This diagram is intentionally simplified and uses no sensitive addressing information.

---

# 📚 Projects

## Project #1: Proxmox Home Server Deployment

**The starting point.** I took a used small-form-factor business PC and turned it into my first dedicated virtualization host.

The install itself was only part of the project. The first real lesson came when Proxmox appeared unreachable and I had to work through Ethernet connectivity, static addressing, the gateway, `vmbr0`, and the management port rather than assume the installation had failed.

The project later expanded with a 4 TB SATA HDD that I health-checked, repartitioned, formatted as `ext4`, and mounted persistently for future bulk application data.

**Things I touched:**

`Proxmox VE` · `Linux bridges` · `Static IPv4` · `Tailscale` · `SSH` · `SMART` · `GPT` · `ext4` · `/etc/fstab` · `Storage planning`

➡️ **[Read Project #1](projects/01-proxmox-home-server/README.md)**

---

## Project #2: Pi-hole DNS & DHCP Deployment on Proxmox

I wanted my second project to actually do something useful for the home network, so I deployed Pi-hole inside its own Debian LXC.

This project became much more about troubleshooting than I originally expected. At different points I had to separate raw internet connectivity from DNS resolution, inspect routes and neighbor behavior, test Pi-hole directly with `dig`, and watch live queries before I could be confident devices were really using it.

**Things I touched:**

`Debian 13` · `LXC` · `Pi-hole` · `DNS` · `DHCP/DNS interaction` · `ping` · `dig` · `Live logs`

➡️ **[Read Project #2](projects/02-pihole/README.md)**

---

## Project #3: Secure Self-Hosted Application Deployment

For the third project, I deployed a third-party War Room web application related to one of my hobbies.

I did **not** develop the application. My work was on the infrastructure side: hosting it, accessing it remotely through Tailscale, moving from the original HTTP access path to HTTPS using Tailscale Serve, and stopping to investigate password handling and browser geolocation permissions instead of blindly clicking through them.

**Things I touched:**

`Self-hosting` · `Tailscale` · `Tailscale Serve` · `HTTPS` · `Browser permissions` · `Privacy review`

➡️ **[Read Project #3](projects/03-warroom/README.md)**

---

## Project #4: Self-Hosted Obsidian Vault Synchronization

As my CCNA and networking notes started becoming something I actually relied on, I wanted the same Obsidian vault available from both my Fedora ThinkPad and Android phone.

For this project I used Syncthing with an always-on copy in the homelab rather than manually transferring notes between devices. I paired each device, located the actual Obsidian vault from Linux, configured folder sharing and versioning, and then tested changes in both directions before considering it finished.

**Things I touched:**

`Syncthing` · `Obsidian` · `systemd` · `Linux permissions` · `Device discovery` · `File versioning` · `Android/Linux sync`

➡️ **[Read Project #4](projects/04-obsidian-syncthing/README.md)**

---

## Project #5: Jellyfin Media Server Deployment on Proxmox

After adding the 4 TB HDD, I wanted to turn that storage into a useful service rather than leave it as unused capacity. I deployed Jellyfin in its own Debian 13 LXC and bind-mounted the media directory from the bulk-storage drive into the container.

This project pulled several parts of the homelab together. I had to work through LXC storage mapping and permissions, fix an initial Debian repository mismatch during installation, pass the Intel UHD 630 render device into the unprivileged container, verify the Intel `iHD` VA-API driver from inside the LXC, and test access from the Android Jellyfin app over Tailscale while away from home.

**Things I touched:**

`Jellyfin` · `Debian 13` · `LXC bind mounts` · `Linux permissions` · `Intel Quick Sync` · `VA-API` · `i915` · `Tailscale` · `Remote client testing`

➡️ **[Read Project #5](projects/05-jellyfin/README.md)**

---

## Project #6: DVD Ripping and Hardware-Accelerated Media Encoding on Proxmox

After Jellyfin was working, I wanted a separate ingestion workflow for moving media from personally owned DVDs into the library without turning the Jellyfin container into a ripping workstation.

I built another Debian LXC, passed the physical optical drive and Intel render device into it, initially bind-mounted working and media directories from the 4 TB HDD, and tested a manual workflow based around `dvdbackup`, FFmpeg's `dvdvideo` demuxer, `ffprobe`, Intel VA-API HEVC encoding, and software fallback when a disc did not behave cleanly.

This became one of the more troubleshooting-heavy projects in the lab. Different discs exposed differences in DVD navigation, aspect ratio, audio/subtitle layouts, progressive versus interlaced material, timestamp behavior, and even a mid-stream video-parameter change that required splitting an encode into sections and joining the verified results afterward.

**Things I touched:**

`DVD-Video` · `LXC device passthrough` · `/dev/sr0` · `/dev/sg0` · `FFmpeg` · `ffprobe` · `dvdbackup` · `VA-API` · `HEVC` · `libx265` · `Audio/subtitle mapping` · `Media verification`

➡️ **[Read Project #6](projects/06-dvd-ripping/README.md)**

---

## Project #7: Physical Homelab Monitoring Dashboard

I wanted the lab's health visible without needing to open the Proxmox interface, so I built a standalone physical dashboard around a Raspberry Pi Pico W and a 3.5-inch LCD.

The display combines two kinds of telemetry. It reads room temperature and humidity directly from an SHT41 over I²C, while live host and service information comes over Wi-Fi from Proxmox. A dedicated read-only Proxmox API token provides CPU, RAM, uptime, and LXC/VM state. Because the Proxmox status endpoint I was using did not expose CPU package temperature directly, I also created a minimal Python helper backed by `lm-sensors` and managed it with systemd.

The finished unit runs from a wall power adapter and boots into the dashboard without a development laptop attached.

**Things I touched:**

`Raspberry Pi Pico W` · `Arduino/C++` · `TFT_eSPI` · `I²C` · `SHT41` · `Wi-Fi` · `REST APIs` · `JSON` · `Proxmox API tokens` · `lm-sensors` · `Python` · `systemd`

➡️ **[Read Project #7](projects/07-physical-homelab-dashboard/README.md)**

---

## Project #8: Self-Hosted Bitwarden Lite Password Manager

I wanted to deploy a service where security, availability, and recovery mattered more than convenience alone, so I built a private self-hosted password-management service using Bitwarden Lite.

The application runs in a dedicated unprivileged Debian LXC with Docker and SQLite. Remote access is provided through private HTTPS over Tailscale rather than a public router port-forward. I tested synchronization between a mobile client and a Linux browser extension, verified that previously synchronized credentials remained available offline, enabled two-factor authentication, disabled open registration, and stored recovery information separately from the vault.

The project also pushed backup work beyond simply creating archive files. I automated daily backups to a separate physical HDD with systemd, added retention handling and failure-safe service restart behavior, then restored a production backup into a fresh temporary LXC. The restored Bitwarden instance started successfully and the SQLite database passed an integrity check before the temporary environment was removed.

**Things I touched:**

`Bitwarden Lite` · `Docker` · `Docker Compose` · `SQLite` · `Debian 13` · `LXC` · `Tailscale Serve` · `HTTPS` · `2FA` · `systemd timers` · `Backup automation` · `Disaster recovery`

➡️ **[Read Project #8](projects/08-bitwarden-lite/README.md)**

---

## Project #9: Self-Hosted Media Automation Stack

After the Jellyfin server and DVD-ingestion workflow were working, I built a separate automation stack to understand how request management, library managers, download clients, subtitles, storage paths, VPN routing, and remote administration fit together.

The stack runs in its own Debian LXC with Docker Compose. qBittorrent is isolated behind Gluetun and the VPN path, while Seerr, Radarr, Sonarr, Prowlarr, and Bazarr+ remain on the normal container network so their APIs and local administration stay straightforward. I also tested the complete request-to-playback workflow and added a mirrored configuration backup with `rsync`.

**Things I touched:**

`Docker Compose` · `Gluetun` · `VPN isolation` · `qBittorrent` · `Prowlarr` · `Radarr` · `Sonarr` · `Bazarr+` · `Provider Hub` · `Seerr` · `Bind mounts` · `Path mapping` · `Tailscale` · `rsync`

➡️ **[Read Project #9](projects/09-media-automation-stack/README.md)**

---

## Project #10: Raspberry Pi 5 Jellyfin Streaming Client

I wanted a dedicated Jellyfin endpoint that I could understand and control without relying on the advertising, telemetry, and account ecosystems of mainstream streaming-device vendors, so I built a Raspberry Pi 5 streaming appliance around LibreELEC and Kodi.

The Pi boots directly into Kodi, uses Jellyfin for Kodi to synchronize the server's movies and TV shows into Kodi's native library, and runs inside an Argon NEO enclosure. I use a K06 mini keyboard with an integrated trackpad and IR-learning TV controls, and I have verified the box away from home through my travel router over both Wi-Fi and Ethernet. I also customized the Kodi power action so the visible Quit option performs a real safe shutdown instead of merely closing the menu.

**Things I touched:**

`Raspberry Pi 5` · `LibreELEC` · `Kodi` · `Jellyfin for Kodi` · `Privacy-conscious design` · `Travel networking` · `Wi-Fi/Ethernet testing` · `K06 keyboard/IR remote` · `SSH` · `Library synchronization` · `Safe shutdown`

➡️ **[Read Project #10](projects/10-rpi5-jellyfin-streaming-client/README.md)**


---

## Project #11: Centralized Homelab Dashboard with Glance

As the number of self-hosted services increased, I wanted one browser-based landing page that could show the health of the lab and provide fast access to the interfaces I actually use.

I deployed Glance in its own Debian LXC with Docker Compose, added private remote access through Tailscale Serve, reused my existing Proxmox telemetry endpoint for CPU/RAM/temperature/storage/uptime data, expanded service monitoring across the lab, and built a responsive launcher with separate LAN and Tailscale buttons for each service.

The project also gave me a useful troubleshooting exercise when a malformed YAML paste caused Glance to restart repeatedly. I worked backward from failed local HTTP checks to Docker logs, corrected the configuration, and then verified the service locally before testing the remote path again.

**Things I touched:**

`Glance` · `Docker Compose` · `Debian 13` · `LXC` · `Tailscale Serve` · `YAML` · `HTML/CSS` · `JSON APIs` · `Service monitoring` · `Responsive UI`

➡️ **[Read Project #11](projects/11-glance-dashboard/README.md)**


---

## Project #12: Dedicated 8 TB Media Storage Migration

I added a dedicated WD Red media drive and migrated approximately 450 GB from the existing Toshiba disk without rebuilding the media applications. I validated SMART health, GPT/ext4 formatting, UUID mounting, preserved LXC bind paths, Linux ownership/ACLs, Docker/VPN functionality, and Jellyfin playback after a full Proxmox reboot.

**Things I touched:** `SMART` · `GPT` · `ext4` · `rsync` · `tmux` · `LXC` · `systemd` · `Docker` · `Tailscale SSH` · `Rollback planning`

➡️ **[Read Project #12](projects/12-media-storage-migration/README.md)**

---

## Project #13: Self-Hosted Photo and Video Management with Immich on a VM

I deployed Immich in a **dedicated Proxmox virtual machine** rather than another LXC to gain experience managing a full guest operating system. The Debian 13 VM runs Immich's four-service Docker Compose stack, while VirtioFS connects its photo library to the existing 4 TB Toshiba storage drive.

I verified the persistent guest mount, container health, private Tailscale Serve HTTPS access, and a real upload written to the bulk-storage drive. Backups and full restore testing remain future improvements.

**Things I touched:**

`Proxmox VM` · `Debian 13` · `VirtIO` · `VirtioFS` · `Docker Compose` · `PostgreSQL` · `Redis` · `Tailscale Serve` · `Storage verification`

➡️ **[Read Project #13](projects/13-immich-photo-video-vm/README.md)**

---

## Project #14: Self-Hosted Music Streaming with Navidrome

I expanded my homelab's media services with a dedicated music-streaming platform, reusing the existing library on the 8 TB media drive without duplicating the files.

I installed Navidrome in its own Debian LXC, configured a read-only music bind mount, enabled private access through Tailscale Serve, and tested playback from a Subsonic-compatible music client. A client-side HTTP/HTTPS mismatch provided a practical troubleshooting lesson about where TLS is terminated.

**Things I touched:**

`Navidrome` · `Debian 13` · `Proxmox LXC` · `Read-only bind mounts` · `systemd` · `Tailscale Serve` · `Subsonic clients` · `HTTP/HTTPS troubleshooting`

➡️ **[Read Project #14](projects/14-navidrome-music-streaming/README.md)**

---

## Project #15: Music Acquisition and Automation with Lidarr, Soularr and slskd

To complement Navidrome, I expanded my existing media-stack LXC with a music acquisition and library-management workflow. Lidarr manages wanted and missing music, Soularr coordinates searches and transfers, and slskd provides a Soulseek client isolated behind its own Gluetun/Proton VPN connection.

I verified the complete sequence—from identifying missing music through download and import to playback in Jellyfin—and later investigated slskd connection and transfer timeout issues rather than assuming a healthy container meant the peer connection was functioning.

**Things I touched:**

`Lidarr` · `Soularr` · `slskd` · `Soulseek` · `Docker Compose` · `Gluetun` · `Proton VPN` · `API integration` · `Linux storage paths` · `Troubleshooting`

➡️ **[Read Project #15](projects/15-lidarr-soularr-slskd/README.md)**

---

## 🧠 What I Am Trying to Get Better At

A big reason I started documenting this is so I can look back and see the difference between what I understood at the beginning and what I understand later.

Right now I am deliberately working on:

- Understanding *why* a command or configuration works instead of only copying it.
- Troubleshooting one layer at a time.
- Getting more comfortable in Linux terminals.
- Learning IPv4 addressing and subnetting well enough that they become intuitive.
- Understanding DNS, DHCP, routing, switching, VLANs, and firewalling through actual use.
- Building toward CCNA-level networking knowledge.
- Writing documentation that another person could follow without having been there when I built it.
- Treating backups and restore testing as part of operating a service rather than as an afterthought.

---

## 🔧 What Is Coming Next

The lab is still young, so there is a lot left to build.

The homelab now has separate 8 TB media storage and 4 TB personal/backup storage, with a tested migration and successful reboot recovery. A dedicated Immich VM provides private photo and video management using VirtioFS shared storage, and Navidrome serves the music collection. Lidarr, Soularr and slskd provide a tested music-acquisition and importing workflow. The ripping process is working as a manual, verified workflow. The physical monitoring dashboard is working as a standalone device, the password-manager project has automated local backups plus a verified restore procedure, the media automation stack is working end-to-end, the Raspberry Pi 5 now serves as a dedicated LibreELEC/Kodi Jellyfin client, and Glance provides a centralized web dashboard for host health, service monitoring, and LAN/Tailscale launch links.

Planned or developing projects include:

- Immich automated backups and restore testing
- Native Tailscale validation on the Raspberry Pi 5 streaming client
- Encrypted off-site backup for critical service data
- DVD-ingestion automation and validation
- Additional monitoring, alerting, and dashboard pages
- Local DNS improvements
- VLANs and network segmentation
- Firewall rules and access-control experiments
- Additional virtual networking labs
- CCNA-focused labs and packet analysis
- More detailed architecture diagrams

Some of those plans will probably change as I learn more. That is part of what I want this repository to capture.

---

## 🛠️ Technologies I Have Used So Far

![Proxmox](https://img.shields.io/badge/Proxmox-VE-informational)
![Debian](https://img.shields.io/badge/Debian-13-informational)
![Linux](https://img.shields.io/badge/Linux-CLI-informational)
![Pi-hole](https://img.shields.io/badge/Pi--hole-DNS-informational)
![Tailscale](https://img.shields.io/badge/Tailscale-Remote%20Access-informational)
![Syncthing](https://img.shields.io/badge/Syncthing-File%20Sync-informational)
![Obsidian](https://img.shields.io/badge/Obsidian-Notes-informational)
![Jellyfin](https://img.shields.io/badge/Jellyfin-Media%20Server-informational)
![Bitwarden](https://img.shields.io/badge/Bitwarden-Lite-informational)
![Docker](https://img.shields.io/badge/Docker-Containers-informational)
![SQLite](https://img.shields.io/badge/SQLite-Database-informational)
![FFmpeg](https://img.shields.io/badge/FFmpeg-Media%20Processing-informational)
![Intel Quick Sync](https://img.shields.io/badge/Intel-Quick%20Sync-informational)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-Pico%20W%20%2B%20Pi%205-informational)
![LibreELEC](https://img.shields.io/badge/LibreELEC-Kodi-informational)
![Kodi](https://img.shields.io/badge/Kodi-Jellyfin%20Client-informational)
![Gluetun](https://img.shields.io/badge/Gluetun-VPN%20Gateway-informational)
![Bazarr+](https://img.shields.io/badge/Bazarr%2B-Subtitles-informational)
![Glance](https://img.shields.io/badge/Glance-Homelab%20Dashboard-informational)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-informational)
![systemd](https://img.shields.io/badge/systemd-Service-informational)
![SSH](https://img.shields.io/badge/SSH-Administration-informational)

Badges here mean **"I have used this in the lab"**, not **"I am an expert in this technology."**

---

## Why This Repository Exists

I could wait until I know much more and build a polished portfolio afterward, but that would erase the most useful part of the story.

I would rather document the journey from the beginning—including the mistakes and the moments where I had to stop and figure out what was actually happening.

The goal is that, over time, this repository shows two things:

1. The infrastructure becoming more capable.
2. My understanding becoming more capable with it.

---

**Current status:** 🟢 Homelab online and actively evolving.
