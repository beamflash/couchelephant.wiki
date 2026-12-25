# Multiview

Watch up to 9 live channels at once on a newer Apple TV (up to 4 on older Apple
TVs and iPads), each on its own tuner. The channel with the focus has the sound.
It is part of the apps (see [[The apps|The-apps]]); the server needs nothing
turned on for it.

## Start it

**From the guide.** Press and hold a channel (on an iPad, touch and hold it)
and choose **Add to multiview**. You can also press and hold a program airing
now and choose **Add to a new multiview session**. With live TV playing, the
channel playing becomes tile 1 and the chosen channel becomes tile 2. With
nothing playing, that channel starts as live TV and the guide opens to pick a
second channel. With multiview open, the channel becomes a new tile.

**From live TV on Apple TV.** Press **Multiview** on the player bar.

**From live TV on iPad.** Tap the screen and tap **Multiview** at the top.

**Multiview** offers **Resume previous multiview session** (when you used
multiview before) and **Start new multiview session** (opens the guide to pick
the first channel). Resuming starts the same channels in the same order. If a
tuner runs out on the way, it stops there and says how many started, for example
"Started 2 of 3 channels." Nothing starts by itself when the app opens.

While the guide is open to pick, a line at its top says how many tuners are
busy, for example **Adding to multiview: 2 of 4 tuners in use**, and each
channel says what it costs:

- **On screen**: it is already a tile. A second tile of it uses no tuner.
- **Recording, no extra tuner**: it is being recorded, so a tile joins the
  recording.
- **No free tuner**: every tuner that carries it is busy. It cannot be added.

## The screen

| Tiles | Layout |
|---|---|
| 2 | two halves side by side, with **Add a channel** under them |
| 3 | a 2x2 grid, the empty corner is **Add a channel** |
| 4 | a 2x2 grid |
| 5 to 9 | a 3x3 grid, empty cells are **Add a channel** up to the cap |

At the most this device plays, the line under the grid says
**Most this device plays: 4** (or **9** on Apple TV 4K 3rd gen and newer).

## Auto-hiding controls and saved layouts

Next to **Add a channel** (or at the trailing edge of the cap line) sits the
circular **Multiview sessions** button. Both controls fade out after 5 seconds
of idle time and wake on any remote press, tap, pointer move, or key press.

Press **Multiview sessions** to manage household-wide saved layouts stored on
the CouchElephant server (up to 30 layouts):

- **Save this multiview...** saves the current channels (2 to 9 tiles), focus
  ring, and Focus view featured tile under a name you choose.
- Choose any saved layout in the list to load it, keeping channels that are
  already playing and starting the rest.
- Hold Select on Apple TV (or touch and hold on iPad) on a saved layout to
  **Rename** or **Delete** it.

## Focus view

For 2 to 9 tiles, choose **Focus view** from any tile's menu to make that tile
large at the top left while the remaining tiles line down the right side and
then right to left along the bottom. Choose **Focus view** on a small tile to
swap it into the large spot, or choose **Return to regular view** on the
featured tile to return to equal tiles in the same order. Focus view is saved
with both named layouts and your last multiview session.

## Controls

| | Apple TV (Siri Remote) | iPad |
|---|---|---|
| Move the focus and the sound | swipe or click to another tile | tap a tile, or arrow keys on a keyboard |
| Full screen | Select | tap the focused tile again, double tap, pinch out, or Return |
| Back to the grid | Menu | pinch in, or Escape on a keyboard |
| Tile menu | hold Select | touch and hold |
| Pause the focused tile | Play/Pause | Space on a keyboard |
| Leave | Menu, then **Stop** | the close button top left, or swipe down with two fingers |

The tile menu has **Full screen**, **Swap with...**, **Change channel**,
**Record** (or disabled **Recording** once active, with a red dot beside the
tile name), **Focus view** (or **Return to regular view** on the featured tile),
**Closed captions** (on the focused tile), and **Remove**. Swap moves two
tiles without reloading them. On an iPad you can also drag a tile onto
another. Change channel starts the new channel before it stops the old one,
so a change that fails leaves the tile as it was. **Record** records the live
program on that tile using the same tuner without interrupting any tile.

Leaving asks **Stop all 3 channels?** with **Stop** and **Keep watching**.
Stop gives every tuner back within a few seconds. Leaving the app (the Home
button, or another app) for more than 5 seconds stops multiview too.

The tile with the focus ring follows your normal captions choice. In the app,
**Settings, Multiview, Captions on the smaller tiles** chooses what the other
tiles show:
**Always** (the default), **Never**, or **Only when I have subtitles on**.

## Tuners, and what each tile costs

Each channel on screen uses one tuner. Two tiles of the same channel share
one, and a channel being recorded joins the recording. Small tiles ask the
server for a smaller picture (720 lines for 2 tiles, 540 for 3 or 4, 360 for 5
to 9), which costs the server less work and uses no extra tuner. A tile made
full screen switches to full size after 3 seconds.

A recording always comes first. If a recording needs a tuner a tile holds,
that tile ends with **Ended: a recording of Chiefs at Bills needed this tuner.**
and its place becomes **Add a channel**.

## Why 4 or 9 at most

Each tile is a video the device decodes. Apple does not say how many an Apple
TV or iPad can play at once. Apple TV 4K (3rd generation, `AppleTV14,1`) and
newer passed 9-tile testing and allow up to 9. Older Apple TVs and iPads stay
at 4 until real devices have been measured with more.

## What the messages mean

- **No free tuner for 41.1. All 4 are in use: 3 by multiview, 1 by a recording of Chiefs at Bills. Remove a tile or wait for the recording to end.**
  No tuner was free for that channel. The sentence counts what holds them:
  "3 by multiview" (your tiles), "1 by a recording of ..." and
  "1 by another app (Plex or something else)".
- **Remove this tile first, then add.** A change of channel needs a free
  tuner for a moment, and none was free. Remove the tile, then add the
  channel.
- **The server ended this channel.** The server stopped that tile's channel
  (it restarted, or it was told to). **Try again** starts it again; **Remove**
  takes the tile away.
- **Tuning**, **Buffering**, **Paused**: a tile's state. A tile that stays
  buffering is asked for again once, then says
  "The channel stopped and did not come back."

## The server's limit

A small server may not make many live copies at once. **Settings, Live TV,
Maximum live streams at once** sets the most (0 means no limit). Settings then
says, for example, "This server can feed 4 live channels
at once.", and a tile past it is refused with
"This server is already making 4 live channels. Remove a tile first."
