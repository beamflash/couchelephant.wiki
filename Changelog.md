# Changelog

Every version has release notes on GitHub:

[CouchElephant releases](https://github.com/beamflash/couchelephant/releases)

The notes tell you what was added, changed and fixed in each version. The newest
version is at the top. The full history is also in the
[CHANGELOG file](https://github.com/beamflash/couchelephant/blob/main/CHANGELOG.md).

## Recent highlights

- **1.5.102**: Messages and the apps use the Settings names you see on the web
  page.
- **1.5.101**: A watchable copy that keeps stopping at the same place waits
  longer between tries instead of restarting in a loop.
- **1.5.100**: A recording never stops for good while its channel can come
  back: the watchable copy and the capture start again by themselves. IPTV
  live channels get two minutes to start. Schedules Direct keeps a guide link
  you set when its station drops out.
- **1.5.99**: Caption size (five steps) and Clear captions in the player's
  captions menu. Each recording says which detector found its ad breaks, and
  why an AI check failed. The player says why and stops when the server ends
  a session. Live TV fixes for two devices on one channel.
- **1.5.98**: Live TV and recordings never give up when an IPTV channel stops
  sending. The player says so over a black picture and plays again by itself
  as soon as the channel is back. The server waits longer for a slow IPTV
  provider instead of hanging up.
- **1.5.97**: The web Guide starts at the current time, like the apps.
- **1.5.96**: Recordings use the Guide's filters. The All, Sports, TV and
  Movies row is replaced by the Guide's Filters button (Source, genres and
  channel groups) and Favorites, on the web and in the apps. Unwatched and
  Program or Air time stay as their own controls.
- **1.5.95**: On the web, See all on Home shows every recording newest
  first, clearing any filter or Unwatched choice, the same as the apps. When
  Unwatched hides everything, the list says so.
- **1.5.94**: A new Schedules tab holds everything set to record. Recordings
  has a search box, Program and Air time views, and an Unwatched switch, and
  stays quick with thousands of recordings. Home rows stop at 10 with See all.
  An optional storage bar and a Biggest recordings list in Settings.
- **1.5.93**: AI ad detection is more accurate and uses 30 to 40% fewer
  tokens: the AI says which pictures are ads and CouchElephant finds the
  edges. Skip ad comes 2 to 5 minutes after a live break, not up to 10. AI
  checks finish on recordings of any length.
- **1.5.92**: Live TV has its own lane for AI checks, so a backlog never
  delays Skip ad; older recordings are checked 1 to 4 at a time.
- **1.5.91**: With AI checks on, Skip ad waits until the AI has confirmed the
  whole break, and a failed check no longer hides the standard breaks. The
  guide shows every channel's number, and its legend reads "Will record" and
  "Live".
- **1.5.90**: AI ad detection now checks **live TV**, every 6 minutes. Skip
  ad shows only for a whole break, and **Skip ads automatically** is a new
  switch. A summary line says whether the AI checks are OK. The web player
  gets icon buttons, Back 5 and Forward 10, controls on the picture, bars
  that hide, and a **Small player**. See
  [[AI services and ad detection (beta)|AI-services]] and
  [[The guide|The-guide]].
- **1.5.89**: **OpenRouter** joins AI Services, and the AGY CLI installs and
  signs in like Claude and Codex. AI commercial checks through Claude and
  Codex work again, and OpenAI's newer models work through the API. See
  [[AI services and ad detection (beta)|AI-services]]. A fifth live channel in
  multiview no longer gets a tuner that is busy.
- **1.5.88**: Settings use the names other DVR apps use. **Recording** has
  Recording, Commercials, Storage and Plex tabs, search goes straight to the
  option, and **Users** replaces People.
- **1.5.87**: **Settings, Recording, Storage** shows where recordings are
  saved and how much room is left, and picks another folder on any install
  type. **People** can add a person. **Address the apps use** fixes a wrong QR
  code. **Televisions and sign-in** is now **Devices and remote access**. See
  [[Storage, devices and people|Storage-and-people]].
- **1.5.64**: Live TV shows **one bar that spans the program on now**, from its
  start to its end, with the playhead where you are and the part your server has
  recorded filled in (web, Apple TV, iPad, iPhone). When the program ends the
  bar moves on to the next one and keeps playing. On iPad and iPhone one set of
  controls replaces the player's own (program bar, play and pause, back and
  forward 10 seconds, Picture in Picture, AirPlay, subtitles and audio). On the
  web one control row replaces the browser's own, with keys: Left and Right step
  10 seconds, Home first recorded second, End live, Space or K play and pause,
  M mute, F full screen, C captions. Recordings are unchanged. Apple apps
  (TestFlight TV 49, iPhone and iPad 39).
- **1.5.63**: Live TV shows one scrub bar again; the separate program bar from
  1.5.62 was taken out while the player's own bar was reworked.
- **1.5.62**: Live TV now has a **program bar**: the bottom bar spans the
  program on now, with the playhead inside it and only the part your server has
  kept in blue (web, Apple TV, iPad, iPhone). Commercial detection finds more
  breaks on syndicated and IPTV recordings. A **The guide is running out**
  notice (also sent to your alert destinations) warns when a guide source
  reaches less than 12 hours ahead. M3U playlists get **Ignore playlist
  numbers, start at**. Channels linked to a guide channel that was later
  dropped are relinked on refresh. Starting live TV is more reliable and
  leaving multiview gives its tuners back at once. Apple apps (TestFlight TV 47,
  iPhone and iPad 37): the native Apple TV search with keyboard and Siri ready,
  **Record by time** on No guide channels, a long press anywhere on a channel
  box on iPad, and a calendar that uses your local day.
- **1.5.61**: [[Schedules Direct|Schedules-Direct]] guide support is now turned
  on, with 14 days of listings and local artwork caching. Added household-wide
  saved multiview layouts and live-tile recording (`POST /api/tv/live/{id}/record`).
  Apple apps (TestFlight TV 46, iPhone and iPad 36): one **Multiview** button
  offering **Resume previous multiview session** or **Start new multiview
  session**; **Add to a new multiview session** on live guide programs; a
  **Multiview sessions** button to save, load, rename, and delete layouts;
  auto-hiding multiview controls after 5 seconds of idle time; **Record** from
  a tile menu; **Focus view** (1 large tile top-left, remaining tiles along the
  side and bottom); **Subtitles on other tiles** setting; and one pinned
  **Search Filters** box over every filter list.
- **1.5.60**: Live TV can wait for the whole buffer: new **Start playback
  before the buffer is full** setting (on by default) and **Longest wait before
  starting anyway** (10 s by default). A channel that sends nothing for a minute
  now shows an error instead of spinning. Apple apps (TestFlight TV 43, iPhone
  and iPad 33): holding a direction in the Apple TV guide now moves one way
  only, everywhere; Multiview is on the first player bar; the focus ring
  follows the remote onto Add a channel.
- **1.5.59**: Unified the `Filters` button (Source, Category/Group, and airing
  filters) with a standalone `Favorites` toggle across Web, iPhone, iPad, Apple
  TV, and overlays; added the Day bar to Apple TV and iOS guides; added
  Top, 1/4, Halfway, 3/4, and Bottom Quick-Jump (triggered from Jump or left of
  a channel); fixed Apple TV Search Back/Menu returning to Home when search
  text is present; fixed HTTPS reverse-proxy URLs that caused blank recording
  thumbnails and Web `manifestLoadError`; and fixed M3U playlist refreshes
  adopting shifted `tvg-id` entries in place without disabling enabled IPTV
  channels.
- **1.5.58**: IPTV and live stream stabilization: per-source Live buffer
  setting (`0s` default for HDHomeRun, `10s` default for M3U playlists) using
  HLS `#EXT-X-START`, direct `-c copy` HLS remuxing for progressive H.264 +
  AAC streams, raw MPEG-TS HTTP capture without an extra `ffmpeg` hop, and a
  fix for 1080p60 progressive streams misclassified as interlaced.
- **1.5.57**: Large Guide redesign for 50 OTA to 100,000 IPTV channels: 2D
  keyset paging, an adaptive Source, Category, and Favorites filter bar, direct
  channel Jump with temporary filter restore, split Channels and Programs search
  powered by FTS5, and a compact live TV overlay bar across web, iOS, and Apple
  TV. See [[The guide|The-guide]].
- **1.5.56**: Multiview on Apple TV and iPad: watch up to 9 live channels at
  once on Apple TV 4K (3rd gen) and newer (up to 4 on older Apple TVs and
  iPads), with automatic stream downscaling, recording priority, and an
  optional server live-channel limit. See [[Multiview]].
- **1.5.55**: Optional playback of Plex DVR recordings in Mode 1 Plex houses
  (finished and in progress), switching smoothly to Plex's saved file and
  mapping timestamps if Plex removes commercials. See
  [[Plex recordings in CouchElephant|Plex-recordings-in-CouchElephant]].
