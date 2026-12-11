# Project #15: Self-Hosted Music Acquisition and Automation with Lidarr, Soularr and slskd

> **Status:** ✅ End-to-end workflow verified / Connection reliability requires ongoing monitoring  
> **Purpose:** Expand the homelab's media stack with a music acquisition and library-management workflow for music I am authorized to obtain and share  
> **Focus:** Lidarr, Soularr, slskd, Soulseek, Docker Compose, Gluetun, Proton VPN, Linux storage paths, service networking, automated importing and troubleshooting

## Why I Chose This Project

After building Jellyfin and the movie/TV media automation stack, I wanted to manage a growing personal music library more systematically. I had also started using Navidrome as a dedicated music-streaming server. The missing piece was a way to find tracks absent from the collection, transfer authorized music, and import it into the organized library without treating the download folder itself as the permanent music collection.

I already had Lidarr in the existing media-stack LXC, so I extended that installation instead of deploying another Proxmox container. I added **slskd**, a web-managed Soulseek client, and **Soularr**, a companion automation tool that bridges Lidarr's missing items and slskd's search/download interface.

The work described here concerns deploying and operating third-party tools. I did not develop Lidarr, Soularr, slskd, or the Soulseek protocol. The workflow is intended for music I have the right to obtain or distribute.

> **Public portfolio note:** Private IP addresses, Tailscale identities, Soulseek username, application API keys, VPN credentials, downloaded filenames, personal library contents, and other identifying details are not included.

---

## Architecture

```text
                     Proxmox VE host
                            │
              CT 106: media-stack (Debian LXC)
                            │
                       Docker Compose
                            │
            ┌───────────────┴────────────────┐
            │                                │
        Lidarr (normal                Soularr automation
       Docker network)                      │
            ▲                               │
            │ missing items / import        ▼
            └──────────────────────────── slskd
                                            │
                                     shares VPN network
                                            │
                                     gluetun-slskd
                                            │
                                        Proton VPN
                                            │
                                         Soulseek
                                            │
                                            ▼
                        8 TB media drive on Proxmox
                             /mnt/homelab-media
                                    │
                          CT 106 mount: /data
                                    │
                     /data/downloads/slskd/complete
                                    │
                              Lidarr import
                                    │
                       Organized music collection
                                    │
                       ┌────────────┴────────────┐
                       ▼                         ▼
                    Jellyfin                  Navidrome
```

The critical design choice was to put **slskd behind its own dedicated Gluetun VPN container**, rather than share the existing qBittorrent VPN namespace or route every application through a VPN.

Lidarr remained on the ordinary `media-stack_default` Docker network. Soularr coordinated the application-level workflow. The final library was stored on the existing 8 TB media disk, not the LXC root disk.

## Existing Infrastructure

This project extended **CT 106**, the already-running media-stack LXC:

| Component | Configuration recorded during setup |
|---|---|
| Proxmox LXC | CT 106, `media-stack` |
| Guest operating system | Debian, unprivileged LXC |
| CPU / memory | 2 cores / 4 GB RAM |
| Root disk | 20 GB |
| Application management | Docker Compose |
| Host media storage | 8 TB HDD at `/mnt/homelab-media` |
| LXC media mount | `/data` |
| Separate personal/backup drive | 4 TB HDD at `/mnt/homelab-storage` |
| Lidarr networking | Normal Docker application network |
| slskd networking | Dedicated `gluetun-slskd` network namespace |

The media and backup drives have different roles. The 8 TB HDD hosts active media and downloads; the 4 TB Toshiba remains for personal data and backups. These are historical setup details, not a new live inspection.

## Components and Their Responsibilities

### Lidarr — Music library manager

Lidarr tracks artists, albums, and missing tracks and manages the organized music library. It provides the inventory that the automation workflow uses to determine what still needs to be acquired.

### slskd — Soulseek client

slskd provides a remotely administered Soulseek client, including searching peers, transfer queues and downloads. Its job is to transfer files into a staging directory. The transfer directory is **not** itself the finished music library.

### Soularr — Automation bridge

Soularr coordinates searches and downloads against Lidarr's wanted items, working through slskd to locate and transfer matching releases. Lidarr can then import the acquired files into its managed library.

### Gluetun — Dedicated VPN gateway

I used a separate Gluetun instance for slskd, with Proton VPN as the outbound transport. Keeping the Soulseek and qBittorrent download clients in separate VPN namespaces made it easier to configure, restart and troubleshoot them independently.

## Network Separation and Port Forwarding

The tested design was:

```text
Lidarr ─────────── normal application network
Soularr ────────── application/API coordination
slskd ──────────── dedicated Gluetun namespace
                          │
                      Proton VPN
                          │
                      Soulseek peers
```

The dedicated VPN gateway was configured to provide an isolated egress route and a kill-switch behavior for slskd. I verified the forwarded port and the corresponding slskd listener during the initial setup.

At one point the VPN provided forwarded port **34996**. That is only an observed value from one session, not a permanent configuration value: forwarded ports can change after reconnection. A reliable deployment must use or synchronize the active port rather than hard-coding a historical value.

I also verified that the Soularr-to-Lidarr and Soularr-to-slskd application HTTP endpoints returned successful responses during setup. These tests matter because a working VPN route does not automatically prove that the application APIs can communicate.

**Security distinction:** An encrypted VPN tunnel and a restricted Docker network are useful safeguards, but they do not remove the need to understand what files are shared with other Soulseek peers or make every peer and transfer trustworthy.

## Storage and Import Paths

The media-stack container uses `/data` as its mount of the dedicated 8 TB media disk. slskd's staging/download area was organized under:

```text
/data/downloads/slskd/complete
```

The application-side completed-download path was recorded as:

```text
/downloads/complete
```

Those two paths represent the same workflow at different container/mount layers. Understanding this distinction was essential: a path that exists inside slskd's container is not automatically valid from Lidarr's point of view.

The intended workflow is:

```text
Missing music identified in Lidarr
               │
               ▼
        Soularr searches
               │
               ▼
       slskd downloads files
               │
               ▼
     Completed download directory
               │
               ▼
          Lidarr imports
               │
               ▼
       Organized music library
               │
               ▼
       Jellyfin / Navidrome
```

I kept downloaded/staging files separate from the final library so the streaming services could use organized media rather than a changing transfer folder.

## Automation Behavior

During the November 2026 setup, Soularr was configured around a recurring check approximately every five minutes, with one album handled per run.

This was an intentional conservative starting point while I observed its interaction with slskd and Lidarr instead of immediately submitting large batches to an unfamiliar workflow.

The initial testing also involved watching the transfer queue and checking the state of downloads and imports rather than assuming a successful search would always result in a completed album.

## End-to-End Verification

The most valuable test was a real music workflow, rather than individual services merely showing as running.

During initial testing I confirmed:

1. Lidarr had missing items to acquire.
2. Soularr could communicate with Lidarr and slskd.
3. slskd could connect through its dedicated Proton/Gluetun path.
4. A music transfer completed into the 8 TB download location.
5. Soularr was able to act on missing tracks after I manually removed test tracks.
6. Lidarr imported the resulting music into its managed library.
7. The acquired music was successfully played through Jellyfin.

This established a working path from the library manager through network transfer to final playback.

The tests did **not** prove every future release would match or import correctly, that every peer would stay available, or that the automation was indefinitely reliable without attention.

## Troubleshooting and Reliability

### Connection stuck in “Disconnecting”

A later incident exposed an important distinction between container health and application health. Gluetun's API remained responsive and the containers appeared healthy, but the slskd Soulseek connection was stuck in a **“Disconnecting”** state, preventing searches.

The least-disruptive troubleshooting response was to restart **only slskd** first, then check whether the Soulseek session reconnected. Rebuilding the media stack or restarting every VPN-dependent service would have introduced unnecessary changes before the fault had been isolated.

That incident is recorded as a connection-reliability issue; this write-up does **not** claim a later permanent fix or repeated recovery test that was not established in the available history.

### Transfer timeouts

I also encountered slskd completed-transfer timeout/retry messages. This reinforced the need to distinguish peer availability, transfer completion, client queue state, and the later Lidarr import step.

A transfer error is not necessarily a filesystem failure or a Lidarr problem. Each stage should be examined separately before changing storage mappings or network configuration.

### Layered checks

Useful operational checks include:

```bash
# On Proxmox: verify the media-stack LXC
pct status 106
pct config 106

# Inside CT 106: inspect the Docker services
cd /opt/media-stack
docker compose ps
docker compose logs --tail=100 slskd

# Verify the shared media and completed-download paths
findmnt /data
ls -lah /data/downloads/slskd/complete
```

Compose service names and paths should be checked against the live Compose file before executing commands. These commands are included as troubleshooting references, not as evidence of additional tests performed during this documentation update.

## Backups and Maintenance

The larger media stack already has a separate configuration-backup workflow documented in **Project #9**. That backup design uses the 4 TB Toshiba drive and requires stopping live Docker services before copying application state so active databases are not casually copied mid-write.

I have not completed or verified a dedicated slskd/Soularr restore test as part of this project. That remains a future improvement. A backup should protect configuration and any persistent application state needed to rebuild the automation, while the full 8 TB music collection requires its own data-protection plan.

## What I Learned

This project gave me more practical experience with:

- Extending an existing Docker Compose application stack
- Separating individual download clients into dedicated VPN network namespaces
- Understanding dynamically forwarded VPN peer ports
- Connecting applications through local APIs
- Coordinating acquisition, staging, importing and final library storage
- Mapping paths across Docker and Proxmox LXC boundaries
- Using the 8 TB HDD for working data without mixing it with personal/backup storage
- Verifying an automated workflow through real playback
- Distinguishing a healthy Docker container from a working application session
- Troubleshooting one failing component before restarting an entire stack
- Recognizing that Soulseek transfers and third-party peers can be unreliable

The biggest lesson was that **an automated pipeline is only proven when the final result is correct**. Healthy containers, a successful API response or a completed download are each intermediate steps; the meaningful outcome is that Lidarr imports the intended music and the finished file plays from the library.

## Result

I expanded my existing Proxmox media stack into a working music acquisition and import system built around Lidarr, Soularr and slskd. slskd uses a dedicated Gluetun/Proton VPN path, completed downloads go to the 8 TB media disk, and the organized collection is available to the music and media streaming services.

The initial end-to-end workflow was verified, including automatic recovery of missing tracks and Jellyfin playback. Subsequent slskd connection and timeout issues remain valuable ongoing troubleshooting material rather than something to conceal or label permanently resolved.

## Future Improvements

- Confirm that slskd recovers reliably after VPN or host restarts
- Monitor peer-session state separately from Docker container health
- Validate consistent metadata, featured-artist handling and album artwork
- Test backup and restoration of the music automation configuration
- Assess client/network permissions and shared-folder exposure periodically
- Verify longer-term automated importing without manual intervention
