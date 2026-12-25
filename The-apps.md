# The apps

CouchElephant has an app for iPhone, iPad and Apple TV. The apps play what
CouchElephant records, tune live channels, show the guide, and record from it.
The apps are optional, and the server works fully without them.
They need CouchElephant DVR turned on (see [[Install]]). With no Plex, it
already is.

## Get the apps

Get [CouchElephant on the App Store](https://apps.apple.com/app/id6835290009).
It is available in all countries except China mainland. In EU countries it
appears after Apple finishes a review.

The download is free, and you can use everything free for 30 days. After that,
one in-app purchase unlocks the app for good. There is no subscription. One
purchase covers every iPhone, iPad, Apple TV and Mac on the same Apple Account.

After you connect to your server, press **Start your 30-day free trial**. When
the trial ends, the app shows only the unlock screen and **Settings** until you
buy it. Your server and its web pages stay free. If you already bought it,
press **Restore Purchases**.

## Connect an app

Step by step, with pictures: [[Quick Start: Apple TV|Quick-Start-Apple-TV]] and
[[Quick Start: iPhone and iPad|Quick-Start-iPhone-and-iPad]].

1. Open the app. It lists every CouchElephant on your home network by name.
2. Pick yours.

If the list stays empty after a few seconds, or you did not allow the app to
find devices on your network, type the address instead, for example
`192.168.1.20:8710`. You can also scan the QR code in **Settings,
Devices and remote access, Devices** with an iPhone or iPad camera.

If you turned off **Let apps find this server on your network** in the
same place, the apps cannot list the server.

If the address of the server changes later, a paired app finds it again by
itself.

### Pairing when sign-in is on

If you turned on accounts, the app shows a six-letter code. Type that code in
**Settings, Devices and remote access, Devices** in the web app. Press **Approve**. That lets the device in.
A phone is listed there too. Each device has its own settings.

## The five tabs

- **Home.** What is recording now (with **Start from beginning** and **Join
  live**), recent recordings, and what is on now. Each row shows up to 10 items,
  then **See all**. In a Plex house where Plex makes recordings (Mode 1), Plex recordings appear
  here too and play from the start while recording when copying is on. When Plex
  finishes a recording you are watching, the player moves to Plex's saved copy
  and briefly shows a banner at the edge of the screen: "Plex finished
  recording. You are now watching Plex's saved copy." (and "Plex removed the ad
  break you were in." if Plex cut a commercial you were inside).
- **Guide.** Channels down the side and time across, paged in windows so large
  IPTV lineups stay fast. An orange line marks the time now. The filter bar at
  the top has one **Filters** button (Source, Category or Group, and airing
  Include/Exclude filters), a standalone **Favorites** toggle, and **Jump**
  (Top, 1/4 down, Halfway, 3/4 down, Bottom, plus direct channel numbers, also
  opened by pressing Left from a channel on Apple TV or tapping the left edge of
  a channel on iPhone and iPad), plus split **Channels** and **Programs** search
  and a **Day bar** (`Today` plus upcoming days). Open a program to see its
  details and every way to record it. While you watch live TV, press down on the
  Apple TV remote (or swipe up or down, or press Guide, on a phone) to open a
  compact guide over the picture with its own Filters, Favorites, and Jump bar.
- **Recordings.** Everything recorded, with a search box at the top that
  looks only through your recordings (title, episode name, channel). Pick
  **Program** to group episodes under their show, or **Air time** for newest
  first. **Filters** and **Favorites** work as they do in the Guide, and
  **Unwatched** hides what was watched to the end. With thousands of
  recordings the list shows 100 at a time, with **Show more**.
- **Schedules.** What is set to record: Scheduled (an agenda and a calendar),
  Sports pass, and Season pass. Open a pass to change who records it, its
  padding and the networks it may use, or to pause or remove it.

- **Settings.** **Unlock**, this device's settings, many of your server's
  settings, and **Report an issue** (under **Help and about**). On Apple TV and
  iPad, **Multiview** has **Captions on the smaller tiles**: **Always**,
  **Never**, or **Only when I have subtitles on**.

On Apple TV and iPad, **multiview** plays up to 9 live channels at once
(up to 4 on older Apple TVs and iPads), each on its own tuner. See
[[Multiview]].

Long-press anything to open a menu for it. A recording's menu has **Delete**.
If this device may not delete yet, the app offers to allow it. You can also
turn on **Allow deleting recordings on this device** under **Settings, This
device** in the app. With sign-in on, only a signed-in administrator can turn it
on.

On the web, open **Settings, Devices and remote access, Devices** and press
**Settings** next to a device. There you can tick **Can delete recordings** and,
with sign-in on, **Can change settings**.

## Top Shelf (Apple TV)

When you leave the CouchElephant app on the Apple TV home screen, the Top Shelf
shows two rows: **Recording now** and **Recent recordings**. Each recording has
its picture. Choose one to open it. In a Mode 1 Plex house, finished and in-progress Plex recordings appear here
too when **Show Plex recordings in the list** is on.

## Background play and AirPlay (iPhone and iPad)

- If you leave the app while a video plays, it keeps playing. Going Home floats
  the video in Picture in Picture. Locking the screen keeps the sound on, with
  controls on the lock screen. To turn this off, open **Settings, This device**
  and turn off **Keep playing after I leave the app**.
- The AirPlay button sends the video to a TV.

## Watching away from home

By default, CouchElephant answers only on your home network. To use the apps
away from home:

1. Turn on accounts in **Settings, Devices and remote access, Remote access**.
2. Turn on **Allow access from outside your home network** under **Settings, Devices and remote access, Remote access**. It will
   not turn on while any way in has no password.
3. On your router, forward the CouchElephant port (8710) to the computer. Give
   the computer a fixed address on your router.
4. For a trusted certificate, also enter a domain under **Your own domain**. The domain must point at your home's internet address. Forward
   port 443 to the CouchElephant port.

If you reach your home by VPN, leave **Allow access from outside your home network** off. A VPN looks
like your home network. For VPN, Caddy, Nginx, and Cloudflare Tunnel setups, see
[[Reverse proxy and remote access|Reverse-proxy-and-remote-access]].

With the switch on, a visitor from the internet can reach only the sign-in page
and paired apps. Settings, setup and pairing stay at home only. Pair each
device at home first.

Safety notes: if something fails, see [[Troubleshooting]]. Use a strong password. Five wrong passwords in ten minutes lock
that account or address for a minute, and longer after more tries. The check
next to the switch tells you in plain words if something is not safe. If you
use a reverse proxy on the same computer, add its address to **Trusted
proxies**.

## Sending a report from the app

Settings has **Report an issue**. See [[Send a report|Send-a-report]].
