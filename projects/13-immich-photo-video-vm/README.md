# Project #13: Self-Hosted Photo and Video Management with Immich on a Proxmox VM

> **Status:** ✅ Deployed / Services Healthy / Upload and Storage Verified  
> **Purpose:** Run a private photo and video management platform in a dedicated virtual machine, with persistent media storage separate from its operating-system disk  
> **Focus:** Proxmox VM, Debian 13, VirtIO, VirtioFS, Docker Compose, PostgreSQL, storage design, Tailscale Serve, and service verification

## Why I Chose This Project

As my homelab grew beyond media streaming, I wanted to experiment with self-hosting personal photo and video management. I chose Immich and deliberately gave it a **dedicated virtual machine (VM)** rather than adding another application to an existing LXC.

That introduced a different layer of virtualization to my portfolio. I had already worked with several lightweight Proxmox containers; Immich gave me a chance to manage a full guest operating system, guest integration, Docker services inside the VM, and host-to-guest storage sharing with VirtioFS.

I continued to retain my existing cloud photo copies while evaluating the self-hosted platform. The goal was to build and verify the platform first, not to prematurely assume it was a complete replacement for an established backup system.

> **Public portfolio note:** IP addresses, tailnet identifiers, account names, real credentials, database passwords and personal media are omitted from this write-up.

---

## Architecture

```text
                      Proxmox VE Host
                        │
        ┌───────────────┴─────────────────┐
        │                                 │
  1 TB NVMe system disk             4 TB Toshiba HDD
        │                                 │
  VM 108 system disk                 ext4 filesystem
  64 GiB, local-lvm                       │
        │                          host Immich directory
        ▼                                 │
  VM 108: immich                          │
  Debian 13 guest                         │
  4 vCPU / 8 GiB RAM                       │
        │                           VirtioFS share
        ├── Docker Compose                 │
        │   ├── Immich server              ▼
        │   ├── Machine learning     /mnt/immich-library
        │   ├── PostgreSQL           (photo/video uploads)
        │   └── Redis
        │
        ├── PostgreSQL data
        │   /opt/immich/postgres
        │
        └── Tailscale Serve
               │
          Private HTTPS
               │
          Authorized client
```

The virtual machine's OS, Docker application files, and PostgreSQL database use the NVMe-backed VM disk. The much larger photo/video upload library lives on the separate 4 TB Toshiba HDD shared into the guest through VirtioFS.

That separation is important: the VM boot disk does not need to grow with the photo library, and the media files remain tied to a deliberate host-storage location. **Separate disks do not by themselves constitute a backup.**

## VM Design

The initial deployment, recorded in November 2026, used:

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| Virtual machine | VM 108, `immich` |
| Guest OS | Debian 13 (Trixie) |
| Virtual CPU | 4 vCPU |
| Memory | 8 GiB |
| VM boot disk | 64 GiB on NVMe-backed `local-lvm` |
| Networking | VirtIO NIC attached to `vmbr0` |
| Guest integration | QEMU Guest Agent |
| Host storage | 4 TB Toshiba, ext4 |
| Storage sharing | VirtioFS mapping named `immich-storage` |
| Guest library mount | `/mnt/immich-library` |
| Deployment directory | `/opt/immich` |
| PostgreSQL directory | `/opt/immich/postgres` |
| Application port | 2283 |

These describe the **original verified deployment**, not an independent inspection of the running VM today.

## Host-to-Guest Storage with VirtioFS

I already had an ext4-formatted 4 TB Toshiba HDD mounted on the Proxmox host at:

```text
/mnt/homelab-storage
```

I created or used the dedicated host-side Immich directory:

```text
/mnt/homelab-storage/immich
```

This was exposed to VM 108 as the VirtioFS share `immich-storage`, then mounted in Debian at:

```text
/mnt/immich-library
```

I configured the guest mount persistently through `/etc/fstab` and tested that the guest could write to the shared directory. The mounted filesystem reported approximately 3.6 TiB total and 3.4 TiB free during setup.

This is different from the bind mounts I had been using with Proxmox LXC containers. Here, the host filesystem is shared into a full virtual machine, so guest mount configuration and VM integration matter.

## Docker Compose Deployment

Inside Debian I installed Docker Engine and the Compose plugin, then deployed Immich under:

```text
/opt/immich
```

The setup used four application services:

- `immich_server` — main application and API
- `immich_machine_learning` — machine-learning workloads
- `immich_postgres` — application database
- `immich_redis` — cache and supporting service

All four services were confirmed healthy during deployment.

The historical installation record shows **Immich v3.3.6**, Docker Engine **29.9.3**, and Compose **v5.7.0**. These are recorded installation versions; they should not be interpreted as the newest available releases or a current live-version check.

The upload library was configured on `/mnt/immich-library`, while PostgreSQL data was maintained on the NVMe-backed guest disk under `/opt/immich/postgres`.

For ongoing diagnostics, useful commands inside the VM include:

```bash
cd /opt/immich
docker compose ps
docker compose logs --tail=100
df -hT /mnt/immich-library
findmnt /mnt/immich-library
```

These are operational reference commands, not a claim that every command appears in the original installation transcript.

## Private Remote Access

I installed Tailscale in VM 108 and configured **Tailscale Serve** to provide private HTTPS access to the Immich service running on port 2283.

The application was verified through its local service path, and the remote-access configuration proxied to loopback:

```text
Authorized client
      │
      ▼
  Tailscale
      │
      ▼
Private HTTPS URL
      │
      ▼
Tailscale Serve
      │
      ▼
127.0.0.1:2283
      │
      ▼
 Immich server
```

**Tailscale Funnel was disabled.** The service was not deliberately published through a public router port-forward.

Keeping the service private was particularly important here because a personal photo library may contain sensitive family, location and device information.

## Verification and Results

The recorded deployment tests confirmed:

- Debian 13 VM 108 was created with the planned CPU, memory, boot disk and network configuration.
- QEMU guest integration and a VirtioFS storage mapping were configured.
- The guest could mount and write to the Toshiba-backed upload directory.
- The VirtioFS mount was configured persistently.
- Docker and Compose ran inside the VM.
- All four Immich application services reported healthy.
- The application responded over its configured HTTP service.
- Tailscale Serve provided a private HTTPS access path, with Funnel disabled.
- A test upload was confirmed on the 4 TB HDD rather than the VM boot disk.

The evidence demonstrates an operating self-hosted platform with real persistent storage. It does **not** yet demonstrate a full disaster-recovery exercise or an encrypted off-site backup.

## Why This Was Different From My LXC Projects

Most of my earlier services were installed as Proxmox LXCs. This project added a full guest OS managed as a VM.

That gave me hands-on experience with:

- allocating virtual CPU, memory and boot-disk resources
- VirtIO networking on the existing Proxmox bridge
- QEMU guest integration
- mapping host storage into a VM using VirtioFS
- managing a persistent guest mount in `/etc/fstab`
- separating an application database from bulk photo/video storage
- running a multi-service Docker Compose stack inside the guest
- validating private network access and actual upload persistence

The main lesson was that the storage and virtualization design are just as important as getting the application containers to report healthy.

## Backup Strategy and Limitations

At the time of deployment, my existing Google Photos copies were retained while I worked toward a more complete self-hosted backup strategy.

The future plan included a separate backup system with additional capacity and encrypted off-site copies. Those were **plans**, not features claimed as completed or tested by this project.

A future recovery procedure needs to account for **both** the photo/video library on the Toshiba HDD **and** the PostgreSQL database and configuration on the VM disk. Protecting only one side could leave the application inconsistent or incomplete.

I do not claim a successful cold restore, disaster simulation, full backup verification or replacement of cloud backups in this entry.

## Result

I deployed Immich into dedicated Proxmox **VM 108** running Debian 13, with four healthy Docker services, NVMe-backed application/database storage, and a VirtioFS-mounted photo library on the 4 TB Toshiba HDD.

The service has a verified private Tailscale HTTPS access path and a successful upload-to-disk test. This project expands my homelab portfolio from container-based self-hosting into full virtual-machine deployment and guest/host storage integration.

## Future Improvements

- Verify full mobile-client backup behavior across a representative photo collection
- Build and test coordinated backups of the Immich library, database and configuration
- Add encrypted off-site backup for irreplaceable photographs
- Test restoration into an isolated fresh VM
- Monitor storage usage and service health
- Plan controlled Immich upgrades with rollback and backup checks
