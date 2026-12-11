# Project #14: Self-Hosted Music Streaming with Navidrome

> **Status:** ✅ Running / Browser and Mobile Playback Verified  
> **Purpose:** Add a dedicated, privately accessible music-streaming service to the existing Proxmox media environment  
> **Focus:** Proxmox LXC, Debian 13, Navidrome, systemd, read-only bind mounts, Linux permissions, Tailscale, Subsonic-compatible clients, troubleshooting

## Why I Chose This Project

After getting Jellyfin and the media-automation stack working, I wanted a music-focused interface for the collection on my home server. Rather than relying on a commercial streaming catalog or treating my music as just another Jellyfin library, I deployed Navidrome as a separate service that I could access from my devices.

The goal was to reuse my existing 8 TB media drive, avoid unnecessary duplicate copies of the music, keep the music library protected from accidental writes by the streaming service, and retain private remote access.

I did not develop Navidrome or the Tempus client. My work was installing, configuring, integrating, and testing the self-hosted service.

> **Public portfolio note:** Real LAN addresses, tailnet IPs, private URLs, credentials, and device identifiers have been omitted or generalized.

---

## Architecture

```text
                    Proxmox VE host
                          │
                 8 TB media HDD (ext4)
                          │
         /mnt/homelab-media/jellyfin/music
                          │
               read-only LXC bind mount
                          ▼
                   CT 109: navidrome
                     Debian 13 LXC
                          │
            /music (read-only library)
            /var/lib/navidrome (app data)
                          │
                   Navidrome / systemd
                       TCP 4533
                          │
                ┌─────────┴─────────┐
                │                   │
           LAN browser         Tailscale
                                    │
                               Tailscale Serve
                                    │
                           Private HTTPS browser
                           and authorized clients
```

A dedicated LXC keeps the music-streaming application separate from the Jellyfin server. Both can read the same underlying collection without duplicating media. Only the media bind mount is read-only; Navidrome has a separate writable application-data directory for its database and metadata.

## Container Design

The November 21, 2026 deployment used:

| Setting | Configuration |
|---|---|
| Proxmox container | CT 109 (`navidrome`) |
| Operating system | Debian 13 |
| Container type | Unprivileged LXC |
| CPU | 2 cores |
| RAM | 1024 MB |
| Swap | 512 MB |
| Media source | 8 TB HDD mounted on Proxmox at `/mnt/homelab-media` |
| Host music path | `/mnt/homelab-media/jellyfin/music` |
| Container music path | `/music` (read-only) |
| Application data | `/var/lib/navidrome` |
| Service port | TCP 4533 |
| Service manager | systemd |

These are the settings recorded during the installation, not a fresh live inspection of the container.

## Installation and Configuration

I chose a dedicated Debian 13 LXC and installed Navidrome using the project's official `.deb` package rather than putting it into the existing media-stack Docker Compose deployment.

The version recorded during the initial installation was **Navidrome 0.64.2**. This is a historical install version, not a claim about the latest available release or the version currently running.

The key Navidrome configuration was:

```toml
MusicFolder = "/music"
DataFolder = "/var/lib/navidrome"
Address = "0.0.0.0"
Port = 4533
ScanSchedule = "@every 5m"
```

The LAN listener was intentional for local browser and client connections. Remote access was handled through Tailscale rather than a public internet-facing router port forward.

### Reusing the existing media library

The host's music tree was bind-mounted read-only into CT 109:

```text
Proxmox: /mnt/homelab-media/jellyfin/music
    │
    └── CT 109: /music (read-only)
```

Before proceeding, I checked that the Navidrome service account could list the mounted music files and read an MP3. This test succeeded without changing the existing file ownership or permissions.

That mattered because an unprivileged LXC can expose ownership and permission differences that are not obvious when viewing the same directory as root on the Proxmox host. Testing access as the service account was more meaningful than testing only as root.

### Service startup

Navidrome was installed as a native systemd-managed application in CT 109. Useful operational checks for this type of deployment include:

```bash
systemctl status navidrome
journalctl -u navidrome --no-pager -n 100
ss -ltnp | grep ':4533'
```

These are maintenance and verification commands, not a claim that each was captured in the original deployment transcript.

## Private Remote Access

I installed Tailscale inside the Navidrome LXC and configured Tailscale Serve to proxy the music service:

```bash
tailscale serve --bg http://127.0.0.1:4533
```

This provides an authenticated, tailnet-only HTTPS access path without creating a public router port-forward.

```text
Authorized device
       │
       ▼
     Tailscale
       │
       ▼
  Private HTTPS endpoint
       │
       ▼
  Tailscale Serve
       │
       ▼
Navidrome on localhost:4533
```

The ordinary LAN port and the Serve endpoint are **different access paths**. Navidrome's port 4533 is plain HTTP in this configuration; Tailscale Serve adds HTTPS at its private endpoint.

## Client Testing

After the installation, I opened Navidrome's web interface, created the initial account, and confirmed that the music library appeared.

I also configured **Tempus**, a Subsonic-compatible music client, and successfully played tracks from the self-hosted collection. This established an actual end-to-end result, not just a running systemd service.

### Troubleshooting: HTTP versus HTTPS

One client connection initially failed with:

```text
unable to parse TLS packet header
```

The client had been pointed at `https://` on Navidrome's plain-HTTP port. Once I changed that specific client URL to `http://`, the connection worked and music played.

The lesson was to identify *which component actually terminates TLS* instead of assuming that every service supporting remote access listens with HTTPS on its application port.

When using Tailscale Serve's HTTPS hostname, HTTPS is appropriate; when connecting directly to Navidrome's port 4533 in this setup, use HTTP over a trusted/private network.

## Verification

The following outcomes are supported by the original deployment and follow-up tests:

- CT 109 was created and Navidrome installed as a native Debian service.
- The read-only 8 TB music mount was accessible to the Navidrome service account.
- The Navidrome web interface was accessible.
- Initial account creation completed and the music library appeared.
- Tailscale connectivity and a Serve configuration were established.
- Tempus connected after correcting the URL scheme and successfully played music.
- Navidrome continued to be used as the music source in later December workflows.

I have **not** documented a new backup/restore test, a full power-loss recovery test, or an independent current-version audit for this project.

## What I Learned

This project helped connect several subjects I had previously used separately:

- Isolating self-hosted applications in purpose-specific LXCs
- Reusing existing storage instead of duplicating media
- Protecting a source library with read-only bind mounts
- Checking filesystem permissions from the application's actual service account
- Installing and managing a Linux application with systemd
- Understanding a service's listening address and port
- Differentiating direct HTTP from HTTPS terminated by a private reverse proxy
- Testing a server with a real mobile client rather than relying only on service status
- Building on existing homelab infrastructure instead of creating an unrelated installation

The main takeaway was that a successful deployment isn't just seeing a service marked as running. I needed to confirm that it could read the real library and play music from a client, and that I understood the distinction between local and remote access paths.

## Result

Navidrome is now a dedicated music-streaming service for the homelab's existing media collection. It runs in its own Proxmox LXC, uses a read-only library mount from the 8 TB drive, and has been tested through the web interface and a compatible music client.

This project is separate from music acquisition and automation; those workflows belong in **Project #15**.

## Future Improvements

- Document and test a dedicated Navidrome application-data backup and restore
- Review the currently installed version and controlled update procedure
- Verify operation after a future planned host restart
- Review music metadata and artwork consistency
- Consider adding Navidrome monitoring and launch links to the existing Glance dashboard
