# Threadfin and Dispatcharr

Threadfin and Dispatcharr are programs that sit between your IPTV provider and
your DVR. They can act like an HDHomeRun box. CouchElephant works with them
without any special setting. It ships neither one, and neither one is made by
CouchElephant.

## Use one as a tuner

1. Set up the emulator first, so it shows channels. Its own help pages tell
   you how.
2. In CouchElephant, open the setup page (the **Tuners** step) or **Settings,
   Recording, CouchElephant DVR**, and look at the tuner list.
3. If the emulator is not listed, type its address, for example
   `http://your-computer:34400`. Use the port its own page shows.
4. CouchElephant reads the channel list and adds the channels.

An emulator is not a real HDHomeRun, so CouchElephant streams from the port
you typed, not from the usual HDHomeRun port.

## Channel limits

Set the number of streams at the emulator, in its own settings. That is where
your provider's limit is kept. CouchElephant's own **Streams at once** setting
is only for playlists it reads itself. If the emulator has no stream free, a
recording says the tuners are in use, and nothing is broken.

## The guide

An emulator's channels still need a guide in CouchElephant. Add an XMLTV guide
and CouchElephant links the channels to it by number and name. See
[[XMLTV guides|XMLTV-guides]]. If a channel stays unlinked, pick its guide
channel by hand in **Settings, Channels, Numbers and guide**.

## Or skip the emulator

CouchElephant reads an M3U playlist itself. If you only use the emulator to
turn a playlist into a tuner, you do not need it. See
[[IPTV playlists|IPTV-playlists]].
