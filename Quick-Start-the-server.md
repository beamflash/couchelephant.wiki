<!-- Pictures: run `./scripts/test.sh --quickstart` in the main repository.
     See docs/DEVELOPING.md, "Remaking the Quick Start pictures in the wiki". -->
# Quick Start: the server

This guide takes a new install from nothing to a working guide. It takes about
five minutes. Plex is not required.

You need a tuner (an HDHomeRun box, an emulator, or an M3U playlist) and an
XMLTV guide.

## Install

Pick one way. See [[Install]] for more.

- **Windows, Mac or Linux:** get the installer from
  [couchelephant.app](https://couchelephant.app).
- **Docker:** use host networking, so the apps can find the server:

    ```bash
    docker run -d --name couchelephant --restart unless-stopped \
      --network host \
      -v /opt/couchelephant/data:/data \
      -v /opt/couchelephant/recordings:/recordings \
      -e TZ=UTC \
      ghcr.io/beamflash/couchelephant:latest
    ```

- **Unraid:** search for **CouchElephant** in **Apps**. Set **Network Type**
  to **Host**.

## Set it up with no Plex

1. Open `http://your-computer:8710` in a browser. The setup page asks if you
    use Plex. Press **No Plex**.

    ![The setup page with No Plex picked](images/qs-server-02-no-plex.png)

2. Pick your time zone and TV language. Press **Start**.

3. **Tuners.** CouchElephant lists the HDHomeRun boxes it finds. If yours is
    not listed, type its address and press **Add by address**.

    ![A tuner address typed in](images/qs-server-03-tuners.png)

4. If you have an M3U playlist, press **Add a playlist (M3U)**. Type a name and
    the playlist's link or file, then press **Add this playlist**. Each tuner
    and playlist shows in the list. Press **Next**.

    ![A tuner box and a playlist added](images/qs-server-04-tuner-added.png)

5. **Guide.** Type your XMLTV file or link. Press **Add this guide**. See
    [[XMLTV guides|XMLTV-guides]] if you need one.

    ![An XMLTV link typed in](images/qs-server-05-guide.png)

6. **Library folder.** Leave it blank to keep recordings in the recordings
    folder. Press **Check and finish**.

    ![The library folder step](images/qs-server-06-folder.png)

7. The guide opens. Your channels and their programs are there.

    ![The guide after setup](images/qs-server-07-guide.png)

## Or set it up with Plex

1. On the setup page, press **I use Plex**. Pick the time zone of your Plex
    server and your TV language.
2. Press **Sign in with Plex**. Or press **Enter it yourself**, type your Plex
    server's address and token, and press **Test and save**.

    ![The Plex address and token typed in](images/qs-server-08-plex.png)

3. Setup ends with a QR code to connect the apps. Press **Open the guide**.

    ![Plex is connected and the QR code shows](images/qs-server-09-plex-done.png)

See [[Connect to Plex|Connect-to-Plex]] for the rest.

## Connect the apps

The bottom of the setup page shows the address to type in the apps, for
example `192.168.1.20:8710`. You find it again, with the QR code, in
**Settings, Televisions and sign-in**.

![The QR code and the address in Settings](images/qs-server-10-qr.png)

Next:

- [[Quick Start: Apple TV|Quick-Start-Apple-TV]]
- [[Quick Start: iPhone and iPad|Quick-Start-iPhone-and-iPad]]
- [[Quick Start: alerts (Discord and Telegram)|Quick-Start-alerts]]
- [[Can't find the server?|Cant-find-the-server]]
