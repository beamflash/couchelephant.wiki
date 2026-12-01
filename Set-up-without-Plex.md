# Set up without Plex

CouchElephant does not need Plex. With no Plex, it finds your tuners, reads
your guide, records, and keeps its own library of recordings.

## What you need

- **A tuner.** One or more of these:
  - An HDHomeRun box on your network.
  - An HDHomeRun emulator, such as Threadfin or Dispatcharr.
  - An M3U playlist from your own IPTV provider, as a link or a file.
- **A guide.** An XMLTV file or link. Schedules Direct support is built, and
  it stays off until Schedules Direct approves CouchElephant.
- **A recordings folder.** In Docker, mount `/recordings`. The recorder is off
  unless this folder exists. See [[Install]].

## First run

Open `http://your-computer:8710`. On the setup page, press **No Plex**. Each
step can wait. All of it is also in **Settings**.

1. **Tuners.** CouchElephant lists the HDHomeRun boxes it finds on your
   network. If yours is not listed, type its address. In Docker, use
   `--network host` so it can find them.
2. **Playlists.** Optional. Press **Add a playlist (M3U)** and give its link
   or file path. A long playlist starts with every channel off. Pick the
   groups later in **Settings, Playlists**.
3. **Guide.** Add an XMLTV file or link.
4. **Recordings.** Choose where finished recordings are kept, then press
   **Check and finish**. CouchElephant checks it can write there. The guide
   opens.

## How channels get their guide

CouchElephant links each tuner channel to a guide channel by itself:

1. A playlist channel's `tvg-id` that matches an XMLTV channel id.
2. Else a matching channel number.
3. Else a matching name or call sign.

Change any link in **Settings, Channels**. A channel with no guide shows a
**No guide** row. You can still watch it live and record it by time.

## Where recordings go

A finished recording is filed in `library/` inside the recordings folder. The
folders and names follow the usual TV layout, so other media players can read
it. You choose this folder on the last setup step.

Keep rules on each pass decide what stays: every episode, the newest few, or
each one some days after you watch it. The default keeps everything.

## Watching

Open **Home** or **Recordings** in the browser. A recording plays from its
start while it is still being made. The [[apps|The-apps]] are optional.

## Adding Plex later

You can add Plex at any time in **Settings, Guide, Other server**. Plex channels stay with
Plex. Your playlists and XMLTV guides keep working next to it.
