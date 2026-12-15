# home-unit-x – Overview

A small home server for media streaming, file storage, remote access and, later, cloud storage, smart home and more.

## Hardware

- **Lenovo ThinkCentre M720q Tiny** (refurbed.se, 3 265 kr)
  - Intel Core i5-8500T (6 cores), Intel UHD 630 with Quick Sync
  - 16 GB RAM, 512 GB SSD
  - Gigabit Ethernet, no Wi-Fi (connected by cable to the router)
  - Power adapter included
- **For the first install:** 32 GB USB stick (installer), borrowed monitor and keyboard
- **To ask the seller (optional):** RAM 2×8 or 1×16 GB, SSD NVMe or SATA, warranty length

## Storage

| Phase | Plan |
|---|---|
| Start | Existing 2 TB external drive (reformatted to ext4) mounted at `/mnt/data`. Its 42 GB of files are copied to the Mac first. Later replaced by a new drive, with the 2 TB kept as backup. |
| Later | 2-bay USB enclosure (e.g. TerraMaster D2-320) with 2× CMR NAS drives (WD Red Plus / IronWolf / N300, 8 TB or larger), mirrored with mdadm or Btrfs RAID1. Move data with rsync and keep the same mount path. |
| Backup | Offsite backup of photos and documents only (Hetzner Storage Box or Backblaze B2, using Restic or Kopia). |
| Internal SSD | OS, Docker, app databases and config. |

Data layout:

```
/mnt/data/
├── media/{movies,tv,music}
├── photos/
├── nextcloud/
├── games/
└── quizzes/
```

## Software

- **OS:** Ubuntu Server LTS
- **Apps:** Docker Compose; all paths configured in `.env`

### Core

| App | Purpose |
|---|---|
| Jellyfin | Media streaming with Quick Sync hardware transcoding (free, chosen over Plex) |
| Samba | Network drive accessible from Finder |
| Tailscale | Secure remote access, no open router ports |

### Later, as needed

| App | Purpose |
|---|---|
| AdGuard Home | Ad and tracker blocking for the whole network |
| Nextcloud | Personal cloud storage |
| Immich | Photo and video backup |
| RomM | Retro games played in the browser |
| Home Assistant | Smart home (Zigbee USB adapter, IKEA bulbs and remotes to start) |
| Gluetun + qBittorrent | Torrenting only through Proton VPN, with kill switch and port forwarding (`torrent` profile) |
| Quiz | Live team quiz for phones, public only on quiz nights via Tailscale Funnel (`quiz` profile, see [quiz-instruction.md](quiz-instruction.md)) |

## Privacy and network security

- **Ad blocking:** AdGuard Home on the server
- **VPN:** Proton VPN Plus. On the server, via Gluetun for qBittorrent only (kill switch, hidden IP). On devices, via the Proton app (or Asus VPN Fusion) for streaming from other countries
- **Public Wi-Fi:** optionally use a Tailscale exit node through home
- **Wi-Fi:** WPA3/WPA2-AES, router firmware kept up to date, guest network for IoT devices, no open ports

## Limitations

- UHD 630 has no AV1 hardware decoding; 4K HDR tone mapping handles about 1–2 streams
- Remote viewers are limited by home internet upload speed (~5–20 Mbit/s per 1080p stream)
- A single drive has no redundancy until the mirrored setup is in place
