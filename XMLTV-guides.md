# XMLTV guides

XMLTV is a plain file that lists channels and what is on them. Many guide
services and free tools make one. CouchElephant reads it, links its channels
to your tuner channels, and uses it to book recordings.

CouchElephant ships no guide. You bring your own.

## Add a guide

1. Open **Settings, Channel sources, Guide data**. (In a Plex house, it is **Settings,
   Plex, Sources**.)
2. Add an XMLTV guide. Give it a name, and its link or its file path.
3. Press **Add**. CouchElephant reads it right then. If it cannot, it says why
   and saves nothing.

A link looks like `https://example.com/guide.xml`. A file path is a file on
the computer that runs CouchElephant. In Docker, it has to be a path inside
the container.

The link can carry a login, so CouchElephant treats it as a secret. It never
shows it in a log or a report.

## What it accepts

- A plain `.xml` file, or a gzip file (`.xml.gz`). It sees which one it got
  from the first bytes, so the name does not matter.
- A download of up to 2 GB that finishes in 30 minutes.
- Not a file that declares entities. CouchElephant refuses those on purpose.

## Settings for each guide

| Setting | What it does |
| --- | --- |
| **Update every (hours)** | How often it reads the guide. 12 at first. From 1 to 168. |
| **Time correction (hours)** | Hours to add or take off every time in the file, from -24 to 24. Use it when a guide writes its times in the wrong zone. 0 at first. |
| **Turn off** | Turn a guide off without losing it. **Turn on** brings it back. |

The add form has the name, the address and these two. Press **Edit** on a guide to change them later.
You can add more than one guide. Press **Refresh now** to read one now.

## How channels get their guide

CouchElephant links each tuner channel to a guide channel by itself:

1. A playlist channel's `tvg-id` that matches an XMLTV channel id.
2. Else a matching channel number.
3. Else a matching name or call sign.

It leaves a doubtful match unlinked rather than guess. Change any link in
**Settings, Guide, Channels**, or pick **No guide**. A link you choose is kept.

## Removing a guide

Press **Remove** next to the guide. A window tells you what goes with it: the
channels it listed, the programs, and the recordings that were booked from
it and have not started. Nothing happens until you press the red **Remove**
button. **Keep it** closes the window and changes nothing.

A recording that is on the air is not stopped, and recordings that are done
stay in your library.
