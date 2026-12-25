# IPTV playlists

A playlist is an M3U file from your own IPTV provider. CouchElephant treats it
as a tuner. It ships no playlists and no stream links.

You need a guide as well. See [[XMLTV guides|XMLTV-guides]]. Without one, a
playlist channel shows **No guide**. You can still watch it and record it by
time.

## Add a playlist

1. Open **Settings, Channel sources, IPTV playlists**.
2. Under **Add a playlist (M3U)**, give a name, and its link or its file path.
3. Set **Streams at once**, **Update every (hours)** and **Buffer**. Press
   **Add**.

CouchElephant reads the playlist right then. If it cannot, it says why and
keeps nothing. The link is hidden while you type, because it often carries
your login.

## The knobs

The add form has the first three and **Number channels myself, starting at**.
Press **Edit** on a playlist to change them later and to set the rest.

| Setting | What it does |
| --- | --- |
| **Streams at once** | How many channels the provider lets you watch together, from 1 to 16. 1 at first. Most providers allow one or two. CouchElephant will not start more than this. |
| **Update every (hours)** (**Refresh hours** under **Edit**) | How often it reads the playlist again. 24 at first. From 1 to 168. |
| **Buffer** (**Live buffer** under **Edit**) | How much live video to save before playing. Standard (10s) at first. |
| **User agent** | The name CouchElephant gives the provider. It sends `CouchElephant` unless you set one. Some providers want a player's name. |
| **Headers** | Extra request headers, one per line, as `Name: value`. They go to the provider's host only. |
| **First number** | Where this playlist's channel numbers start. |
| **Number channels myself, starting at** (**Ignore playlist numbers, start at the first number** under **Edit**) | Drop the numbers the playlist gives its channels and number them from the one you choose, in the playlist's own order. |
| **Take a number from the channel name** | Use a number at the front of a channel's name, such as `5 News`, as its channel number. |
| **Turn off** | Turn the whole playlist off without losing it. **Turn on** brings it back. **Refresh now** reads it again at once. |

A playlist file can be up to 200 MB, and CouchElephant waits up to 5 minutes
for it. A stream link may use `http`, `https`, `rtmp`, `rtmps`, `rtsp`, `udp`
or `rtp`.

## A long playlist starts with every channel off

A playlist with more than 500 channels starts with all of them off. Nobody
wants 20,000 channels in the guide.

Open **Settings, Channel sources, IPTV playlists**, and press **Groups and channels** on the
playlist. Turn on the groups you want. A group is the playlist's own
`group-title`. You can also turn one channel on or off, and search a group. Channels with no group are listed under a blank group.

## Channel numbers

Every playlist channel gets a number. They never take a number an antenna
channel holds.

- The first playlist numbers from **1000**, the second from **2000**, and so
  on. Set **First number** to choose another start.
- A number you set yourself in **Settings, Guide, Channels** wins first.
- Then the playlist's own number (`tvg-chno` or `channel-number`).
  With **Number channels myself** (or **Ignore playlist numbers**) on, those numbers are dropped and the channels count up from the number you gave.
- Then, if **Take a number from the channel name** is on, the number in the name.
- If two channels want the same number, the first keeps it and the other moves
  to the next free number. It is marked as a clash so you can see it.
- A channel keeps its number from one read to the next.
- A channel you turn off gives its number back.

## Antenna and playlist together

If an antenna box and a playlist carry the same channel, choose which comes
first in **Settings, Guide, Channels**: use the antenna first, use the playlist first, or no
preference. This choice shows only when Plex is not connected.

## Removing a playlist

Press **Remove**. A window says how many channels and upcoming recordings go.
Press the red **Remove** button to confirm. A recording that is on the air is
not stopped. Finished recordings stay.
