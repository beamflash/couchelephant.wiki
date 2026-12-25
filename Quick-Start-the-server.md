<!-- Pictures: run `./scripts/test.sh --quickstart` in the main repository.
     See docs/DEVELOPING.md, "Remaking the Quick Start pictures in the wiki". -->
# Quick Start: the server

This guide takes a new install from nothing to a working guide, in about five
minutes. Plex is not required.

## Which setup is yours?

| You have | Who records | Follow |
| --- | --- | --- |
| Plex with its DVR, and you want to keep it | Plex. CouchElephant picks the live airing for each recording. | [Setup 1: Plex records](#setup-1-plex-records) |
| Plex, and you want to watch recordings while they record | CouchElephant. Finished recordings move into your Plex library. | [Setup 2: CouchElephant records into Plex](#setup-2-couchelephant-records-into-plex) |
| No Plex | CouchElephant, with its own guide and library. | [Setup 3: No Plex](#setup-3-no-plex) |

## Install

Pick one way. See [[Install]] for more.

- **Windows or Mac:** get the signed installer from
  [couchelephant.app](https://couchelephant.app).
- **Linux (Debian, Ubuntu, Raspberry Pi OS, Fedora, RHEL/Rocky/Alma, openSUSE,
  Arch):** run `curl -fsSL https://couchelephant.app/install.sh | sudo sh` (both
  `x86_64` and `arm64`).
- **Unraid (Docker):** search for **CouchElephant** in **Apps**, set **Network
  Type** to **Host**, and add a `/recordings` path (plus `/dev/dri` for
  hardware video and `PUID`/`PGID` in a Plex house).
- **Docker:** use host networking, so the apps can find the server:

```bash
docker run -d --name couchelephant --restart unless-stopped \
  --network host \
  -v /opt/couchelephant/data:/data \
  -v /opt/couchelephant/recordings:/recordings \
  -e TZ=UTC \
  ghcr.io/beamflash/couchelephant:latest
```

Then open `http://your-computer:8710` in a browser. The setup page opens.

## Setup 1: Plex records

Plex keeps making every recording. CouchElephant tells Plex which airing to
record, so a game is recorded live and not from a repeat.

If CouchElephant has a recordings folder (the installers and the Docker command
above give it one), it records new shows itself. To keep Plex recording, open
**Settings, Recording, Recording** after setup and set **Default DVR** to
**Plex DVR**.

1. On the setup page, press **I use Plex**. Pick the time zone of your Plex
   server and your TV language.
2. Press **Sign in with Plex**. Or press **Enter it yourself**, type your Plex
   server's address and token, and press **Test and save**.

    ![The Plex address and token typed in](images/qs-plex-01-address.png)

3. Setup ends with a QR code to connect the apps. Press **Open the guide**.

    ![Plex is connected and the QR code shows](images/qs-plex-02-done.png)

4. Open a program. The live airing is highlighted. Press **Record** next to
   it, or **Follow** a team to record every game.

    ![A game with its live airing and its repeat](images/qs-plex-03-program.png)

5. Preview mode is on at first. CouchElephant shows which airing it would pick,
   but changes nothing in Plex. When the choices look right, turn it off in
   **Settings, Recording, Plex**.

See [[Connect to Plex|Connect-to-Plex]] for more.

## Setup 2: CouchElephant records into Plex

CouchElephant records from your tuners itself, so you can watch a recording
from its start while it is still recording. When it ends, CouchElephant moves
it into your Plex library and asks Plex to scan it.

For Docker, also mount your Plex media folder as `/library`, and set `PUID`
and `PGID` to the user Plex runs as. See [[Install]].

1. Do steps 1 to 3 of [Setup 1](#setup-1-plex-records).
2. Open **Settings, Recording, Recording**. Check that **Default DVR** is
   **CouchElephant**.
3. Open the **Plex** tab. Under **Send finished recordings to Plex**, press
   **Use these folders**. Or pick the folder and the Plex library for TV and for movies
   yourself. Press **Save**.

    ![The Plex folders and libraries for recordings](images/qs-plexdvr-01-folders.png)

4. Record something from the guide. **Recorded by** says **CouchElephant**.
   You can change it for one recording or one pass.

    ![A recording made by CouchElephant](images/qs-plexdvr-02-record.png)

## Setup 3: No Plex

CouchElephant finds your tuners, gets the guide, records, and keeps its own
library.

1. On the setup page, press **No Plex**. Pick your time zone and TV language.
   Press **Start**.

    ![The setup page with No Plex picked](images/qs-noplex-01-start.png)

2. **Tuners.** CouchElephant lists the HDHomeRun boxes it finds on your
   network. If yours is missing, type its address and press **Add by
   address**. Press **Add a playlist (M3U)** for an IPTV playlist. Press
   **Next**.

    ![A tuner box found on the network](images/qs-noplex-02-tuners.png)

3. **Guide.** Press **Use Schedules Direct**. Type your Schedules Direct
   username and password and press **Sign in**. You need your own account from
   [schedulesdirect.org](https://www.schedulesdirect.org). Or type an XMLTV
   file or link instead (see [[XMLTV guides|XMLTV-guides]]).

    ![The Schedules Direct sign-in](images/qs-noplex-03-sd-signin.png)

4. Type your postal code and press **Find lineups**. Press **Add** on your
   lineup. Press **Done**.

    ![A lineup added](images/qs-noplex-04-sd-lineup.png)

5. **Library folder.** Leave it blank to keep recordings in the recordings
   folder. Press **Check and finish**.

    ![The library folder step](images/qs-noplex-05-folder.png)

6. The guide opens with your channels and their programs.

    ![The guide after setup](images/qs-noplex-06-guide.png)

### Also send recordings to a Plex server

You can keep this setup and still have finished recordings land in a Plex
library. CouchElephant stays your guide and your recorder. Plex only gets the
recordings.

1. Open **Settings, Recording, Recording**. At the bottom, tick **Also send
   recordings to Plex**. It is off until you do.
2. Press **Sign in with Plex** and pick your server. Or type your Plex
   server's address and token and press **Connect**. The server needs a TV or
   movie library. It does not need a DVR.
3. Pick the folder and the Plex library for **TV and sports** and for
   **Movies**. Press **Save**.

    ![Also send recordings to Plex, with the folders picked](images/qs-noplex-07-plex.png)

When a recording ends and nobody is watching it, CouchElephant moves it into
that folder and asks Plex to scan it. Recordings already in the CouchElephant
library move too. For Docker, mount your Plex media folder as `/library` (see
[[Install]]).

To stop, open **Settings, Recording, Plex** and untick
**Also send recordings to Plex**. New recordings stay in the
CouchElephant library again. Recordings already in Plex stay there.

## Connect the apps

The bottom of the setup page shows the address to type in the apps, for
example `192.168.1.20:8710`. You find it again, with the QR code, in
**Settings, Devices and remote access, Devices**.

![The QR code and the address in Settings](images/qs-server-10-qr.png)

Next:

- [[Quick Start: Apple TV|Quick-Start-Apple-TV]]
- [[Quick Start: iPhone and iPad|Quick-Start-iPhone-and-iPad]]
- [[Quick Start: alerts (Discord and Telegram)|Quick-Start-alerts]]
- [[Can't find the server?|Cant-find-the-server]]
