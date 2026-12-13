# Network storage and cross-OS setups

CouchElephant works on local disks and across network shares, whether you run it as a standalone DVR or alongside an optional Plex server on another machine. Keeping the right folders on local storage while sharing your finished library avoids database locks, permission errors, and playback stutters.

## Recommended order of share protocols

Pick the fastest, most direct storage your setup allows:

1. **Local disk or direct mount (best for `/data` and `/recordings` scratch)**
  - Keep `/data` (the SQLite database and FTS5 guide search index) on a local SSD. Never put `/data` on NFS or SMB, because network share file locking causes SQLite `database is locked` errors or database corruption.
  - Keep `/recordings` (the live recording scratch folder and temporary viewing copy) on a fast local disk whenever possible, then move finished recordings to a network library share if needed.

2. **NFS (best for Linux, macOS, and Unraid)**
  - Fast and reliable for moving finished recordings and reading live `.grab` buffers across hosts.
  - **Root-squash trap:** NFS exports often map `root` to `nobody` (`root_squash`). If CouchElephant runs as `root` in Docker without `PUID` and `PGID`, new folders are created as `nobody` and Plex cannot write to or delete them. Set `PUID` and `PGID` to match Plex's user on Linux, Docker, or Unraid.
  - **Mount options:** Add `nolock` if your client does not run `rpc.statd`. Add `actimeo=1` (1-second attribute cache) when reading live Mode 1 `.grab` recordings so CouchElephant sees growing file sizes promptly.
  - **Group write bits (1.5.80+):** Since version 1.5.80, CouchElephant inherits the parent directory's group and world write bits (`0775`/`0777` for folders, `0664`/`0666` for files) instead of stripping them down to `0755`/`0644`.

3. **SMB / CIFS (best cross-OS choice when mixing Windows with Linux or a NAS)**
  - Works across Windows, macOS, Linux, Unraid, Synology, and TrueNAS.
  - **Linux CIFS mount options:** Pass `uid=` and `gid=` matching CouchElephant (`PUID` and `PGID`), plus `actimeo=1` for timely attribute refreshes on live files:

```bash
sudo mount -t cifs //NAS/media /mnt/media \
  -o credentials=/etc/smb-creds,uid=99,gid=100,actimeo=1
```

  - **Cross-filesystem behavior (1.5.80+):** Since version 1.5.80, CouchElephant cleanly tolerates `chmod` refusals on CIFS, NTFS, and exFAT mounts, escapes Windows reserved names (`CON`, `AUX`, `NUL`, `COM1` through `LPT9`) automatically, and retries brief `.part` rename locks (`WinError 5` and `WinError 32`).

4. **SSHFS (last resort)**
  - Usable for transferring finished library files (`-o reconnect,cache=no`), but directory scans are noticeably slower over SFTP.
  - Not recommended for `/recordings` live recording buffers or live Mode 1 `.grab` playback.

## Mixed OS combinations

You can run CouchElephant on one operating system and your NAS or optional Plex server on another.

### Windows CouchElephant with Linux or Unraid NAS / Plex

- Use UNC network paths (such as `\\NAS\media\tv`) in CouchElephant instead of mapped drive letters (`Z:\`). Mapped drive letters belong to an interactive desktop session and disappear when CouchElephant runs unattended or as a background service.
- Ensure the Windows account running CouchElephant has read/write access to the SMB share (and saved credentials in Windows Credential Manager if the share requires login).
- **Automatic path normalization (1.5.80+):** Since version 1.5.80, CouchElephant normalizes path separators (`\` and `/`) automatically when telling Plex which folder to scan and when checking file paths that Plex reports back.

### macOS CouchElephant with NAS or Linux Plex

- Mount your SMB or NFS shares under `/Volumes/...` (for example `/Volumes/Media/TV`).
- Add the mounted shares to **System Settings, General, Login Items** so macOS reconnects them automatically after a reboot.
- Allow **Local Network** access under **System Settings, Privacy & Security, Local Network** so CouchElephant can reach your NAS, HDHomeRun tuners, and Apple apps.

### Linux, Docker, or Unraid CouchElephant with a NAS

- Always keep `/data` on a local SSD (for example `/opt/couchelephant/data` or `/mnt/user/appdata/couchelephant`), never on an NFS or SMB share.
- Keep `/recordings` on local SSD scratch space if available.
- Mount your NAS share for `/library` (or directly in your host's `/mnt/...`) using NFS or CIFS with `PUID` and `PGID` matching the NAS or Plex user.
- If you mount a network share inside Docker via a bind mount on the host, add `:rslave` (or `:shared`) propagation only if the host mounts the share dynamically after Docker starts, or configure systemd mount dependencies so the share is ready before Docker starts.

## Troubleshooting quick checks

### Plex delete fails (`HTTP 400` or `HTTP 403`)

- Confirm `PUID` and `PGID` match the user Plex runs as so CouchElephant does not create `nobody`-owned folders over NFS root-squash.
- Check ownership and permissions on existing show and season folders on the NAS (`chown` to Plex's user, run `chmod -R a+rwX "/path/to/the/folder"`, or run **New Permissions** on Unraid).
- In Plex, confirm **Allow media deletion** is enabled under **Settings, Library**.

### Antivirus or indexer locking `.part` files on Windows

- Windows Defender, third-party antivirus tools, or Windows Search indexing can briefly lock `.part` files right as a recording finishes and moves or renames.
- CouchElephant 1.5.80+ automatically retries brief Windows lock errors (`WinError 5` / `WinError 32`), but if handovers slow down, exclude your recordings scratch folder (`C:\ProgramData\CouchElephant\recordings` or your `COUCHELEPHANT_RECORDINGS` path) from real-time scanning.
