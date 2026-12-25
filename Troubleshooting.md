# Troubleshooting

Start with the notice. If the sync button in the header has a badge, press it
and read the notice. See [[Notices and alerts|Notices-and-alerts]].

## Plex recorded the wrong airing (Plex houses)

This is the problem CouchElephant exists to fix. Plex picks a repeat when it
should pick the live game.

1. Make a **sports pass** in CouchElephant for the team. See
   [[Record your teams|Record-your-teams]].
2. If Plex has its own rule for the same team, remove it. Then Plex does not
   book the repeat too.
3. Check that **Preview mode** is off in **Settings, Recording, Plex**. In Preview
   mode, CouchElephant shows its choice and writes nothing to Plex.

## A recording is missing

- In a Plex house, is **Preview mode** on? Then nothing was booked. Turn it off.
- Open the pass. It shows what it will record next, and why it skipped a game.
- Is the game in the guide? A guide reaches about two weeks ahead. A game
  further out is only a plan until the guide lists it.
- Did the pass say "waiting for this team to appear in the guide"? The team has
  not been in the guide yet. It will start when the team appears.
- Was the channel encrypted (DRM) or an ATSC 3.0 channel? Nobody can record
  those. Record the same station on its ordinary channel number.
- Did the sync fail? Check the notice, and press the sync icon.
- Did you set a limit on networks or channels? The game may not be on one of
  them.

## A tuner is busy

In a Plex house, CouchElephant never takes a tuner that Plex is using. A
playlist has its own stream limit, set when you add or edit the playlist, in **Settings, Channel sources, IPTV playlists**. If every tuner is busy
when a recording is due, CouchElephant DVR keeps trying until the broadcast
ends. You get a short recording, not none.

If you record one game on two channels (see **Channels per game** in
[[Record your teams|Record-your-teams]]), each recording needs its own tuner.
Before you save, CouchElephant warns you if that is more than your tuners can do.
Set **Channels per game** back to **One airing per game**, or add a tuner.

## Folder permissions and deleting (Plex houses)

A recording fails to copy into Plex, or deleting a recording from CouchElephant
fails with `HTTP 400`, when CouchElephant and Plex do not run as the same user
(for example, CouchElephant running as `root` on an NFS share with root squash
creates `nobody`-owned folders that Plex cannot delete).

- Run CouchElephant as the same user as Plex. Set `PUID` and `PGID` to match
  the user Plex runs as. See [[Install]].
- In Plex, confirm **Allow media deletion** is on under **Settings, Library**.
- Fix existing folders: `chown` them to Plex's user (or run
  `chmod -R a+rwX "/path/to/the/folder"`) on the computer that owns the share.
- On Unraid, use the **New Permissions** tool.

See [[Connect to Plex|Connect-to-Plex]] for the folder check and warning, and
[[Network storage and cross-OS setups|Network-storage-and-cross-OS]] for NFS,
SMB/CIFS, and cross-OS path setup.

## The apps cannot find the server

See [[Can't find the server?|Cant-find-the-server]] for the full list.

- Is the container on Docker's default network? Run it with `--network host`, or
  type the address in the app. See [[Install]].
- Did you allow the app to find devices on your local network? Check the iPhone
  or iPad settings for the app.
- Is **Let apps find this server on your network** on? It is in
  **Settings, Devices and remote access, Devices**.
- Is the address in the app still right? A paired app finds a moved server by
  itself. If it does not, forget the server in the app and pair again.

## Remote access does not work

See [[Reverse proxy and remote access|Reverse-proxy-and-remote-access]] for VPN,
Caddy, Nginx, and Cloudflare Tunnel setups.

- Is **Allow access from outside your home network** on? See [[The apps]].
- Did you forward the port on your router? Forward the CouchElephant port
  (8710). If you use your own domain, forward port 443 to it as well.
- Is the computer's address fixed in your router?
- Do you reach your home by VPN? Then leave **Allow access from outside your home network** off.
- The app says "This is not the server you paired with"? The server's key
  changed (for example you restored onto a new computer). Forget the server in the
  app. Pair again at home.

## CouchElephant cannot reach Plex (Plex houses)

- The address must work from inside the container. `127.0.0.1` does not.
- Press **Test connection** in **Settings, Channel sources, Plex server**. See
  [[Connect to Plex|Connect-to-Plex]].
- Right after Plex starts, it can answer "Maintenance" for more than a minute.
  This is normal. CouchElephant waits.

## Why CouchElephant never streams video from Plex

CouchElephant never proxies or streams video from Plex's server, by design. It
reads Plex's library and `.grab` files locally and read-only so playback,
seeking, live start-from-beginning, and ad skipping work reliably without Plex
transcoding or dropping the stream. If a Plex recording cannot play here, mount
your Plex library folders read-only where CouchElephant can read them and
check the **Can't read a Plex folder** notice. See
[[Plex recordings in CouchElephant|Plex-recordings-in-CouchElephant]].

## Live TV stutters or stops on a playlist channel

Some playlist sources send video in bursts, with gaps of several seconds. Give
the player more video before it starts:

1. In **Settings, Channel sources, IPTV playlists**, press **Edit** on the
   playlist and raise **Live buffer** (for example **Extra large (20s)**).
2. In **Settings, Live TV**, turn off **Start playing before the buffer is
   full**, or raise **Wait at most** (10 seconds at first).

With the first setting off, live TV waits for the whole buffer and the spinner
stays up until then. A playlist channel that does not start within two minutes
shows an error.

## Multiview says no free tuner

Each channel in multiview uses a tuner, and a recording always comes
first. The message says what holds each tuner ("3 by multiview, 1 by a
recording of ..."). Remove a tile, or wait for the recording to end. A
second tile of a channel already on screen, or of a channel being
recorded, needs no extra tuner. See [[Multiview]].

## Still stuck?

[[Send a report|Send-a-report]] first so we have the logs. It gives the maker
what is needed to find the problem.

If you still need help, email [support@beamflash.com](mailto:support@beamflash.com)
and say what you tried.
