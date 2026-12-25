# Notices and alerts

CouchElephant records only from what the guide offers it. In a Plex house it checks that Plex
does its own job. It checks again at every sync.

A **notice** is a message about a problem. When there is a problem, a badge
shows on the sync button in the header. A notice clears by itself when the
problem ends. You cannot dismiss it, except the one for a team with no games.

Alerts send the same messages to places you will see them. See
[Alerts](#alerts) below.

## What each notice means

Notices that name Plex show only in a Plex house.

| Notice | What it means | What to do |
| --- | --- | --- |
| **Plex is not refreshing its TV guide** | The Plex task "Refresh EPG Guides" is off. The guide will never grow. | In Plex, open **Settings, Scheduled Tasks** and turn it back on. |
| **Plex's TV guide has not refreshed** | Plex missed its own refresh time. Nothing new reaches the guide, so it gets shorter each day. | In Plex, open **Live TV & DVR** and refresh the guide. If it goes stale again, the fault is in Plex's scheduler. |
| **The guide is running out** | Plex's guide reaches only a few days ahead. Anything further cannot be found or recorded. | A healthy guide reaches about two weeks. Refresh it in Plex. |
| **The (source name) guide is running out** | A guide source (XMLTV or Schedules Direct) reaches less than 12 hours ahead, or has run out. Its channels will show no schedule. It is also sent to your notifications. | Press **Refresh now** on the source in **Settings, Channel sources, Guide data**, and check its address or login. |
| **Plex could not be reached** | The sync could not talk to Plex. | Check that Plex is on. Check the address and token in **Settings, Channel sources, Plex server**. |
| **A team you follow has no games in the guide** | Nothing in the guide matches a team pass. This is normal out of season. | Press **Dismiss** to hide it until the team has had games again. Otherwise, check the team's name and that the guide reaches far enough ahead. |
| **A scheduled recording does not match its pass** | Plex holds a recording that differs from what the pass asks for. It is too close to the game to change safely. | Cancel the recording on the **Schedules** page and book it again, if the difference matters. |
| **A recording could not be put right** | CouchElephant tried to book a recording again and Plex refused. | Check the recording on the **Schedules** page. The next sync tries again. |
| **Something you are waiting for did not reach the guide** | The guide passed the announced date for a series or game, and nothing matched. | CouchElephant keeps looking. Check the title against the guide. Remove the pass if the show is not coming. |
| **A Plex library folder will block a recording** (warning) | CouchElephant cannot write to a show or season folder in your Plex library. A recording is booked that will go into it. | Run the command in the notice. See [[Connect to Plex|Connect-to-Plex]], "Folder permissions". |
| **A recording cannot be saved to Plex** (red) | A recording started or finished, and CouchElephant cannot write to the folder it must go into. | Run the command in the notice. Then the recording is saved. |

More notices:

| Notice | What it means | What to do |
| --- | --- | --- |
| **A pass has found nothing for two weeks** | A series pass booked before, and now nothing in the guide matches. This shows only after your guide source changed. | Check that the channel is linked to a guide that lists the show. See [[XMLTV guides|XMLTV-guides]]. |
| **Schedules Direct stopped** | Schedules Direct refused your account or stopped answering for it, so CouchElephant stopped asking. | Check your Schedules Direct account, then sign in again on its row in **Settings, Channel sources, Guide data**. |
| **A recording could not be given its details** | A recording has no title, and CouchElephant could not find one. | Nothing. It looks again each day. |
| **Channels moved off the Plex guide** (a tip, Plex houses only) | You linked a Plex channel to another guide. Its upcoming recordings moved from Plex to CouchElephant. The notice counts them. | Nothing. CouchElephant records that channel from now on. |
| **Can't read a Plex folder** | CouchElephant cannot read a Plex TV or Movies folder on disk. | Mount the folder read-only where CouchElephant can read it or run the permission hint shown in the notice. |
| **Can't see a Plex recording file yet** | Plex started a recording, but CouchElephant has not found the growing `.grab` file within 2 minutes. | Nothing. Clears automatically when the file appears. |
| **Not enough room to copy a Plex recording** | Free space on the recordings volume is too low for a temporary copy; Plex's own recording is unaffected. | Free space on the recordings volume or lower **Most copies at once** under **Settings, Recording, Plex, Plex DVR recordings**. |
| **Part of a Plex recording could not be copied** | The `.grab` file shrank or stopped early; the partial copy plays up to the copied time. | Wait for Plex's final file or check disk/mount stability. |
| **Can't find Plex's final recording file** | 2 hours after the recording ended, CouchElephant still could not locate Plex's saved file. | CouchElephant keeps playing its copy. Check the Plex library mount and logs if it persists. |
| **Playing a Plex recording from its copy** | Plex altered or cut commercials from the final file and the sound match was not confident. | CouchElephant keeps playing its copy and offers **Plex's cut version** in the menu. |
| **Plex DVR still has recording rules. CouchElephant records for you, so you can remove them in Plex.** | Mode 2 only: CouchElephant is set to record, and Plex still has its own recording rules. | Open Plex, then Live TV and DVR, then Manage Recordings, and remove rules CouchElephant did not make. |

See [[Plex recordings in CouchElephant|Plex-recordings-in-CouchElephant]] for
details on the Plex recording notices.

A suggestion can also show, for example "Two optional keys would fill in more
of what you follow". Press **Not now** to dismiss a suggestion.

## Alerts

A notice on a page nobody has open is a notice nobody reads. Alerts send
messages out. They are off for a new install.

Open **Settings, Notifications** and press **Add a notification**. Give each
one a name. Pick its **Type**. The form then shows only the fields for that
type. Under **Problems**, choose which faults it carries. Under **Activity**,
choose which everyday events it carries. For example, send faults to one
channel and finished recordings to another.

| Type | What you need |
| --- | --- |
| **Discord (webhook)** | A webhook URL. In your Discord channel: Channel settings, Integrations, Webhooks, New Webhook, Copy URL. You need no bot. |
| **Discord (bot)** | A Discord bot token and the channel ID to post in. Turn on Developer Mode in Discord. Right-click the channel. Choose Copy Channel ID. |
| **Telegram** | A bot token from `@BotFather`. Paste it and save. Send your bot one message. Then press **Find chat**. CouchElephant finds the chat for you. |
| **Notifiarr** | Your **global** Notifiarr API key, and a Discord channel ID. Turn on Developer Mode in Discord. Right-click the channel. Choose Copy Channel ID. |
| **Webhook (JSON)** | The full address, and a bearer token if you want one. Use it for your own script, Home Assistant or n8n. See below. |

Press **Send a test** on each notification. The answer says what happened.

### Webhook (JSON)

Pick **Webhook (JSON)** to send each message to your own script, Home
Assistant or n8n. Enter the full address. Add a bearer token if your script
wants one. CouchElephant then sends it as an `Authorization: Bearer` header.

A webhook gets one POST for each message, like this:

```json
{"source": "couchelephant", "severity": "bad", "title": "Plex has not refreshed its guide", "body": "Plex last refreshed 5 days ago.", "event": "epg_stale", "sent_at": "2026-11-20T15:04:05Z"}
```

| Field | Meaning |
| --- | --- |
| `source` | Always `couchelephant`. |
| `severity` | `ok`, `warn` or `bad`. Your script can pick the channel from it. |
| `title` | The short headline. |
| `body` | The longer message. |
| `event` | The name of the event, for example `epg_stale`. |
| `sent_at` | When it was sent, in UTC. |

Any 2xx answer means "delivered", unless the reply is JSON with
`"ok": false`. That counts as failed.

### Which events you can send

- Every fault in the table above. The folder warning is not sent as an alert
  while it is only a warning. It is sent when it turns red, because a recording
  is then stuck behind the folder.
- A pass booked a recording.
- A recording started.
- A recording finished.
- A sync failed.

### How often you are told

- A fault is announced when it opens. It is mentioned again at the interval you
  choose under **Repeat a problem alert** while it stays open. It is announced once more when it clears.
- A one-time event (for example a pass booked a recording) is sent once.
- A new notification does not get a list of old problems.
- A suggestion is never sent.

### Keep it private

CouchElephant keeps the Discord webhook URL and the Telegram, Notifiarr and
webhook tokens like passwords. It hides them on the page and never writes them
to a log. Anyone who has a Discord webhook URL can post in your channel, so do
not share it.

All alerts go out from CouchElephant. Nothing listens, and you do not need to
forward a port.

## Push notifications

The iPhone, iPad and Apple TV apps do not receive push messages from
CouchElephant today. To get messages on your phone, add a Discord, Telegram or
Notifiarr notification, and install that app on your phone.
