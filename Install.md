# Install

You need a Plex Media Server with a DVR set up. CouchElephant does not have to
run on the same computer as Plex. It does not touch your media files.

Pick one way to install it.

## Windows, Mac and Linux

1. Open [couchelephant.app](https://couchelephant.app).
2. Download the installer for your system.
3. Run it.

On Linux, this one line picks the right package for you:

```bash
curl -fsSL https://couchelephant.app/install.sh | sudo sh
```

CouchElephant starts by itself. Its icon is in the tray (Windows) or the menu
bar (Mac). Choose **Open** from that icon to open the web page.

## Docker

```bash
docker run -d --name couchelephant --restart unless-stopped \
  -p 8710:8710 \
  -v /opt/couchelephant/data:/data \
  -e TZ=UTC \
  ghcr.io/beamflash/couchelephant:latest
```

- The image works on `amd64` and `arm64` (a Raspberry Pi is fine).
- The same image is on Docker Hub as `datbird/couchelephant`. Use the
  `ghcr.io` address if you can. Docker Hub limits how many times you can pull.
- To stay on one version, use a number as the tag, for example `:1.5.37`.
  The tag `:1` follows fixes inside version 1.
- The repository also has a `docker-compose.yml` file.

Everything CouchElephant keeps is in the one `/data` folder. That is the only
folder to back up.

### Match the user Plex runs as (PUID and PGID)

CouchElephant must be able to write to the folders Plex makes. The easy way is
to run CouchElephant as the same user as Plex. Add the variables `PUID` and
`PGID`, and set them to match the user Plex runs as. You need them only if you
use CouchElephant DVR (see below). See [[Connect to Plex|Connect-to-Plex]] for
why this matters.

### Let the apps find CouchElephant

On Docker's default network, the container cannot announce itself on your home
network. The iPhone and Apple TV apps then cannot list it. You have two
choices:

- Type its address in the app.
- Run the container with `--network host` instead of `-p 8710:8710`. The apps
  then list it by name.

If the container is on the default network, also set `COUCHELEPHANT_ADDRESS` to
the address of the computer on your home network, for example `192.168.1.20`.
The QR code in Settings uses it.

## Unraid

1. Open **Apps**.
2. Search for **CouchElephant**.
3. Install it. The template sets port 8710 and the appdata path
   `/mnt/user/appdata/couchelephant`.
4. To let the apps list it by name, set **Network Type** to **Host**.
5. If you use CouchElephant DVR, add the variables `PUID` and `PGID`. Set them
   to the user and group Plex runs as. On Unraid this is usually `99` and `100`.

You do not need to change anything else. Everything else is set in the app.

## First run

Open `http://your-computer:8710` in a browser. A setup page opens.

1. Choose the time zone of your Plex server.
2. Choose your preferred TV language. This helps when a game is on two
   channels. You can change it later in **Settings, Plex, Guide**.
3. Press **Sign in with Plex** and follow the steps in
   [[Connect to Plex|Connect-to-Plex]].
4. CouchElephant shows a QR code. Scan it with an iPhone or iPad camera to
   connect the app.

Two things can wait:

- **Sign-in.** A new install does not ask anyone to sign in. That is fine on
  your home network. Before you open CouchElephant to the internet, turn on
  accounts in **Settings, Accounts**.
- **Preview mode.** Preview mode is on at first. Rules show which airing they
  would pick, but nothing goes to your DVR. Watch the choices for a while. Then
  turn Preview mode off in **Settings, Recording**.

## Environment settings

Most settings are in the app. These few are set when you start CouchElephant.

| Setting | What it does |
| --- | --- |
| `TZ` | The clock of the container. |
| `COUCHELEPHANT_ADDRESS` | The address of this computer on your home network. |
| `COUCHELEPHANT_RECORDINGS` | Where CouchElephant DVR keeps its files. It is off unless this folder exists. |
| `PUID` and `PGID` | The user and group CouchElephant runs as. Match the user Plex runs as. Needed only with CouchElephant DVR. |
| `COUCHELEPHANT_LIBRARY` | The Plex library folder that finished recordings move into. |

## CouchElephant DVR (optional)

CouchElephant DVR lets CouchElephant record from your tuner itself, next to
Plex. It lets you watch a recording from its start while it is still being
made. Plex cannot do that. It needs an HDHomeRun tuner. If you skip it, Plex
makes every recording, as before.

Add two folders to the Docker command:

```bash
  -v /opt/couchelephant/recordings:/recordings \
  -v /path/to/your/plex/media:/library \
  --device /dev/dri \
```

| Addition | What it is for |
| --- | --- |
| `/recordings` | Where a recording waits until Plex has it. Use a local disk. Plan for about 4 GB for each hour. Adding this folder turns the recorder on. |
| `/library` | The folder your Plex library reads. A finished recording moves into it. |
| `--device /dev/dri` | Lets an Intel or AMD graphics chip make the copy you watch. Without it, the processor does the work. |

Then open **Settings, Recording, CouchElephant DVR**. It says if the recorder
can run, and it shows the tuner it found.

## Update

- **Installer:** CouchElephant tells you when a new version is ready.
- **Docker and Unraid:** pull the new image and start the container again. Your
  data stays in the `/data` folder.
