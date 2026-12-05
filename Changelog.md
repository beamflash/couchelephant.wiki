# Changelog

Every version has release notes on GitHub:

[CouchElephant releases](https://github.com/beamflash/couchelephant/releases)

The notes tell you what was added, changed and fixed in each version. The newest
version is at the top. The full history is also in the
[CHANGELOG file](https://github.com/beamflash/couchelephant/blob/main/CHANGELOG.md).

## Recent highlights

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
