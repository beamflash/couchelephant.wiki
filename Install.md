# Install

You need a tuner (an HDHomeRun, an emulator, or an M3U playlist) and an
XMLTV guide. Plex is not required. If you use Plex's DVR, CouchElephant can
use it instead, and it does not have to run on the same computer as Plex.
See [[Set up without Plex|Set-up-without-Plex]].

Pick one way to install it. For a short walk through with pictures, see
[[Quick Start: the server|Quick-Start-the-server]].

## Hardware requirements

CouchElephant itself is light (under 200 MB of memory and almost no processor
use while idle). What you need depends on how many antenna channels you record
or watch at once, because antenna broadcasts (ATSC 1.0 MPEG-2) are converted
to H.264 for the viewing copy while most IPTV H.264 streams pass through with
very little CPU.

| Setup | Processor | Hardware video (GPU) | Memory | Storage | Network |
| --- | --- | --- | --- | --- | --- |
| **Minimum** (1 to 2 streams, IPTV-only, or Plex does the recording) | 2-core 64-bit x86 or ARM64 (Raspberry Pi 4/5, NAS, older mini PC) | Optional (IPTV H.264 uses almost no CPU; 1 antenna stream works in software) | 2 GB (1 GB free) | 20 GB+ SSD for `/data` and live buffers, plus library space | Wired 100 Mbps+ (1 Gbps recommended) |
| **Recommended** (Typical home DVR: 2 to 4 streams) | 4-core modern processor (Intel N100, Core i3/i5, Apple Silicon Mac, Ryzen) | Intel Quick Sync or AMD VAAPI (`/dev/dri` on Linux/Docker) recommended for antenna channels | 4 GB+ | 50 GB+ SSD for `/data` and `/recordings` scratch, plus 1 TB+ for saved recordings | Wired 1 Gbps Ethernet |
| **Heavy / Multiview** (5 to 9 live tiles or 10,000+ IPTV channels) | 4 to 8 modern cores (Intel Core i5+, Apple Silicon M-series) | Hardware VAAPI / Quick Sync required for multi-stream antenna viewing | 8 GB+ | 100 GB+ SSD for `/data` (large guide search index) and live buffers | Wired 1 Gbps Ethernet |

### Storage and workload guide

- **App data (`/data`):** About 650 MB for 300 channels with 17 days of guide
  data and cached logos. Plan 2 to 5 GB for very large IPTV lineups (10,000+
  channels). Keep `/data` on a local SSD for fast guide search.
- **Antenna recordings (ATSC 1.0):** Plan 2 to 6 GB per hour for the broadcast
  file (for example, 550 to 900 MB for a 30-minute show, or 15 to 16 GB for a
  3-hour NFL game), plus 1.5 to 2.5 GB per hour for the temporary viewing copy
  until it is tidied.
- **IPTV H.264 recordings:** Plan 1.5 to 3 GB per hour. Progressive H.264 + AAC
  streams copy directly without re-encoding video.
- **Scrub preview thumbnails:** About 4 MB per hour of video, built at lowest
  priority beside the recording and deleted with it.
- **Ad detection (`comskip`) and audio mapping:** Uses 1 to 2 processor cores
  briefly after a recording finishes.
- **Apple apps (optional):** iOS 17+, iPadOS 17+, tvOS 17+, or an Apple Silicon
  Mac (running the iPad app).

## Windows

1. Open [couchelephant.app](https://couchelephant.app) and download the signed
   Windows installer (64-bit, publisher Robert Brown).
2. Run the installer. It bundles `ffmpeg`, `ffprobe`, `comskip`, and `fpcalc`,
   so you do not need to install extra tools.
3. CouchElephant starts by itself and sits in the system tray. Choose **Open**
   from the tray icon to open `http://localhost:8710`.

Key Windows details:

- **Firewall:** When Windows Defender Firewall prompts on first run, allow
  CouchElephant on **Private networks** so your Apple TV, iPhone, iPad, and
  HDHomeRun tuners can find it (TCP port `8710` plus local discovery).
- **Where files live:** Settings and the database live in
  `C:\ProgramData\CouchElephant` (back up this folder). Recordings live in
  `C:\ProgramData\CouchElephant\recordings` unless you set
  `COUCHELEPHANT_RECORDINGS`.
- **Plex or NAS library folders:** Use full local paths (such as `D:\TV`) or
  UNC network paths (such as `\\NAS\media\tv`). Avoid relying on mapped drive
  letters if you run unattended.
- **Keep the PC awake:** Disable automatic sleep in Windows Power Settings if
  you schedule recordings while away or overnight.
- **Update and uninstall:** Run a newer installer over the existing install;
  `C:\ProgramData\CouchElephant` stays untouched. Remove the app from Windows
  **Settings, Apps**.

## macOS

1. Open [couchelephant.app](https://couchelephant.app) and download the signed,
   notarized disk image (`.dmg`) for **Apple Silicon** or **Intel**.
2. Open the `.dmg` and drag **CouchElephant** into **Applications**.
3. Open **CouchElephant** from Applications. It bundles `ffmpeg`, `ffprobe`,
   `comskip`, and `fpcalc`, and adds an elephant icon to the menu bar. Choose
   **Open** to open `http://localhost:8710`.

Key macOS details:

- **Local Network permission:** When macOS asks to allow local network access,
  choose **Allow** (or enable it under **System Settings, Privacy & Security,
  Local Network**) so CouchElephant can reach HDHomeRun tuners and be found by
  the Apple apps.
- **Where files live:** Settings and the database live in
  `~/Library/Application Support/CouchElephant` (back up this folder).
  Recordings live in `~/Library/Application Support/CouchElephant/recordings`
  unless you set `COUCHELEPHANT_RECORDINGS`.
- **Plex or NAS library folders:** Use full paths (such as `/Volumes/Media/TV`).
  Add mounted SMB/NFS shares to **System Settings, General, Login Items** so
  they reconnect after a restart.
- **Keep the Mac awake:** Turn off automatic sleep when plugged in under
  **System Settings, Energy** (or **Battery**) so scheduled recordings run on
  time.
- **Update and uninstall:** Drag the new app from the `.dmg` into
  **Applications** to replace it; your data in `~/Library/Application Support/CouchElephant`
  stays intact. Drag the app to Trash to uninstall.

## Linux

Both `x86_64` (`amd64`) and `arm64` (`aarch64`, including Raspberry Pi 4/5)
are supported. This one command picks the right package for your distribution
and starts the `couchelephant` systemd service:

```bash
curl -fsSL https://couchelephant.app/install.sh | sudo sh
```

| Distribution family | Package used | Manual install (from GitHub Releases) |
| --- | --- | --- |
| **Debian, Ubuntu, Raspberry Pi OS, Linux Mint, Pop!_OS** | `.deb` (`apt-get`) | `sudo apt install ./couchelephant_*_amd64.deb` (or `arm64`) |
| **Fedora, RHEL, Rocky, AlmaLinux, CentOS, openSUSE** | `.rpm` (`dnf` / `zypper` / `yum`) | `sudo dnf install ./couchelephant-*.x86_64.rpm` (or `zypper install`) |
| **Arch, Manjaro, and other systemd Linux** | `.tar.gz` into `/opt/couchelephant` | Set `COUCHELEPHANT_FORMAT=tar` with `install.sh`, or unpack the release tarball |

To check or restart the service:

```bash
systemctl status couchelephant
sudo systemctl restart couchelephant
```

To use Intel or AMD hardware encoding on native Linux, make sure the
`couchelephant` service user belongs to the `video` and `render` groups.

## Docker

```bash
docker run -d --name couchelephant --restart unless-stopped \
  --network host \
  -v /opt/couchelephant/data:/data \
  -v /opt/couchelephant/recordings:/recordings \
  --device /dev/dri \
  -e TZ=UTC \
  ghcr.io/beamflash/couchelephant:latest
```

- `--network host` lets CouchElephant find HDHomeRun boxes and lets the apps
  find CouchElephant.
- `/recordings` turns the recorder on. With no Plex, finished recordings are
  kept in it.
- `--device /dev/dri` lets an Intel or AMD graphics chip make the copy you
  watch.
- The image works on `amd64` and `arm64` (a Raspberry Pi is fine).
- The same image is on Docker Hub as `datbird/couchelephant`. Use the
  `ghcr.io` address if you can. Docker Hub limits how many times you can pull.
- To stay on one version, use a number as the tag, for example `:1.5.53`.
  The tag `:1` follows fixes inside version 1.
- The repository also has a `docker-compose.yml` file.

Everything CouchElephant keeps is in the one `/data` folder. That is the only
folder to back up.

### Match the user Plex runs as (PUID and PGID)

Only for Plex houses where CouchElephant DVR moves recordings into Plex.
CouchElephant must be able to write to the folders Plex makes. The easy way is
to run CouchElephant as the same user as Plex. Add the variables `PUID` and
`PGID`, and set them to match the user Plex runs as. You need them only if you
use CouchElephant DVR (see below). See [[Connect to Plex|Connect-to-Plex]] for
why this matters.

### Let the apps find CouchElephant

Use `--network host`, as above. The repository's `docker-compose.yml` does too.

On Docker's default bridge network (`-p 8710:8710`), the container cannot
announce itself on your home network, and the apps cannot list it. Then set
`COUCHELEPHANT_ADDRESS` to the address of the computer on your home network,
for example `192.168.1.20`, and type that address in the app. The setup page
and the QR code show it. See [[Can't find the server?|Cant-find-the-server]].

## Unraid

1. Open **Apps**.
2. Search for **CouchElephant**.
3. Install it. The template sets port 8710 and the appdata path
   `/mnt/user/appdata/couchelephant`.
4. To let the apps list it by name, set **Network Type** to **Host**.
5. Add a path for `/recordings` to turn the recorder on.
6. Optional: add Device `/dev/dri` if your Unraid box has an Intel or AMD GPU
   for hardware video encoding.
7. Only if CouchElephant moves recordings into Plex: add the variables
   `PUID` and `PGID`. Set them to the user and group Plex runs as. On Unraid
   this is usually `99` and `100`.

You do not need to change anything else. Everything else is set in the app.

## First run

Open `http://your-computer:8710` in a browser. A setup page opens and asks
if you use Plex.

- **No Plex:** press **No Plex** and follow
  [[Set up without Plex|Set-up-without-Plex]].
- **I use Plex:** choose the time zone and your preferred TV language, then
  press **Sign in with Plex** and follow [[Connect to Plex|Connect-to-Plex]].

See [[XMLTV guides|XMLTV-guides]] and [[IPTV playlists|IPTV-playlists]] for
the guide and the playlists.

The bottom of the setup page shows the address to type in the optional apps.
In a Plex house, setup also ends with a QR code. You find both again in
**Settings, Televisions and sign-in**. Scan the QR code with an iPhone or iPad
camera to connect the app.

Two things can wait:

- **Sign-in.** A new install does not ask anyone to sign in. That is fine on
  your home network. Before you open CouchElephant to the internet, turn on
  accounts in **Settings, Televisions and sign-in**.
- **Preview mode (Plex houses).** Preview mode is on at first. Rules show which airing they
  would pick, but nothing goes to your DVR. Watch the choices for a while. Then
  turn Preview mode off in **Settings, Recording, Behavior**.

## Environment settings

Most settings are in the app. These few are set when you start CouchElephant.

| Setting | What it does |
| --- | --- |
| `TZ` | The clock of the container. |
| `COUCHELEPHANT_ADDRESS` | The address of this computer on your home network. |
| `COUCHELEPHANT_RECORDINGS` | Where CouchElephant DVR keeps its files. It is off unless this folder exists. |
| `PUID` and `PGID` | The user and group CouchElephant runs as. In a Plex house, match the user Plex runs as. |
| `COUCHELEPHANT_LIBRARY` | Plex houses only. The Plex library folder that finished recordings move into. |

## CouchElephant DVR

CouchElephant DVR is CouchElephant's own recorder. It records from HDHomeRun
boxes, emulators and M3U playlists, and it lets you watch a recording from its
start while it is still being made. **With no Plex, it is the recorder, so
turn it on** with the `/recordings` folder above.

In a Plex house it is optional. If you skip it, Plex makes every recording, as
before. To move recordings into your Plex library, add these to the Docker
command:

```bash
  -v /opt/couchelephant/recordings:/recordings \
  -v /path/to/your/plex/media:/library \
  --device /dev/dri \
```

| Addition | What it is for |
| --- | --- |
| `/recordings` | Where a recording is made. With no Plex, finished recordings stay here. In a Plex house, a recording waits here until Plex has it. Use a local disk. Plan for about 4 GB for each hour. Adding this folder turns the recorder on. |
| `/library` | Plex houses only. The folder your Plex library reads. A finished recording moves into it. |
| `--device /dev/dri` | Lets an Intel or AMD graphics chip make the copy you watch. Without it, the processor does the work. |

Then open **Settings, Recording, Who records**. It says if the recorder
can run, and it shows the tuners it found.

## Update

- **Installer:** CouchElephant tells you when a new version is ready.
- **Docker and Unraid:** pull the new image and start the container again. Your
  data stays in the `/data` folder.
