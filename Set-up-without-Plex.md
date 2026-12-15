# Set up without Plex

CouchElephant does not need Plex. With no Plex, it finds your tuners, reads
your guide, records, and keeps its own library of recordings.

## What you need

- **A tuner.** One or more of these:
  - An HDHomeRun box on your network.
  - An HDHomeRun emulator, such as Threadfin or Dispatcharr. See
    [[Threadfin and Dispatcharr|Threadfin-and-Dispatcharr]].
  - An M3U playlist from your own IPTV provider, as a link or a file. See
    [[IPTV playlists|IPTV-playlists]].
- **A guide.** An XMLTV file or link (see [[XMLTV guides|XMLTV-guides]]), or
  your own [[Schedules Direct|Schedules-Direct]] account.
- **A recordings folder.** In Docker, mount `/recordings`. The recorder is off
  unless this folder exists. See [[Install]]. You can pick another folder later
  in **Settings, Recording, Storage**.

## First run

Open `http://your-computer:8710`. On the setup page, press **No Plex**. Pick your
time zone and TV language, then press **Start**. Each step after that can
wait. All of it is also in **Settings**.

The setup page opens once. When setup is done it stays closed, even if you
later remove every tuner or guide. After that, change things in **Settings**.

1. **Tuners.** CouchElephant lists the HDHomeRun boxes it finds on your
   network. If yours is not listed, type its address and press **Add by
   address**. In Docker, use `--network host` so it can find them. You can
   also press **Add a playlist (M3U)** here and give its link or file path. A
   playlist of more than 500 channels starts with every channel off. Pick the
   groups later in **Settings, Channel sources, IPTV playlists**. Its channels are numbered from
   1000.
2. **Guide.** Add an XMLTV file or link, or sign in to Schedules Direct and pick
   your lineups.
3. **Library folder.** Choose where finished recordings are kept, or leave it
   blank for the default. Press **Check and finish**. CouchElephant checks it
   can write there. The guide opens.

## How channels get their guide

CouchElephant links each tuner channel to a guide channel by itself:

1. A playlist channel's `tvg-id` that matches an XMLTV channel id.
2. Else a matching channel number.
3. Else a matching name or call sign.

Change any link in **Settings, Guide, Channels**. A channel with no guide shows a
**No guide** row in the guide. You can still watch it live and record it by
time: press **Record by time**, give a title, a start and an end, and press
**Record**. One recording by time can run up to 12 hours, and can start up to
30 days ahead. Preview mode must be off.

## Where recordings go

A finished recording is filed in `library/` inside the recordings folder. The
folders and names follow the usual TV and movie layout, so other media players
can read it. You choose this folder on the last setup step, and you can change
it later in **Settings, Recording, Storage**. See
[[Recording files and ad skipping|Record-your-teams#recording-files-and-ad-skipping]]
for exact file naming rules and how commercial detection works.

Keep rules on each pass decide what stays: keep everything, keep the last
some number, or delete each one some days after it is watched. The default
keeps everything. Nothing is deleted while someone is watching it.

## Watching

Open **Home** or **Recordings** in the browser. A recording plays from its
start while it is still being made. The [[apps|The-apps]] are optional.

## Removing a guide or a playlist

Press **Remove** next to it in **Settings**. A window says what goes with it:
its channels, and the recordings booked from it that have not started. It does
nothing until you press the red **Remove** button. A recording on the air is
not stopped, and finished recordings stay.

## Sending recordings to Plex

To keep CouchElephant as your guide and recorder and only put finished
recordings in a Plex library, tick **Also send recordings to Plex** in
**Settings, Recording, Recording** (at the bottom of the tab). See
[[Quick Start: the server|Quick-Start-the-server#also-send-recordings-to-a-plex-server]].

## Adding Plex later (mixed houses)

You can add Plex at any time in **Settings, Channel sources, Other server**. Plex
channels stay with Plex. Your playlists and XMLTV guides keep working next to
it, in the same guide.

- A channel that Plex guides is booked with Plex. A channel from a playlist is
  booked by CouchElephant.
- If you link a Plex channel to another guide, CouchElephant takes it over and
  books its future recordings itself.
- With no Plex, you can choose which of an antenna and a playlist goes first
  when both carry a channel, in **Settings, Guide, Channels**. That
  choice is hidden once Plex is added.
