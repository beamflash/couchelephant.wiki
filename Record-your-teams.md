# Record your teams

## Why a team pass

A game is often in the guide more than once: live on one channel, then as a
repeat on another channel days later. A simple rule, such as a Plex rule, can
pick the repeat.
A CouchElephant **sports pass** always takes the live broadcast.

## Make a sports pass

1. Open the **Recordings** page.
2. Press **+**.
3. Under **What to follow**, choose **Smart Pass**.
4. Choose **Sports team**. The note says: every game it plays, from the live
   broadcast.
5. Search for your team and pick it.
6. Check the options. Press the button to create the pass.

The pass now books every game the team plays. You do not need to look at the
guide. Open a pass to see what it will record next and why it chose that
broadcast.

Your passes are listed on the **Recordings** page, under **Sports pass**.

### Which teams you can follow

CouchElephant has its own list of 1,310 teams. It covers the NFL, NBA, MLB,
NHL, WNBA, MLS, NWSL, 929 US college teams, the main leagues of England, Spain, Italy, Germany, France
and Mexico, and the second divisions of England, Spain, Italy and Germany. You can follow
a team in the off-season.

If the guide has not shown a team yet, the pass says **waiting for this
team to appear in the guide**. It starts booking games when the team first
appears.

### Games the guide has not listed yet

A guide reaches about two weeks ahead. When you follow a team,
CouchElephant also shows the team's published season as plans. A plan is not a
recording. It turns into a real recording when the guide lists the game.
If a game never shows up in the guide, CouchElephant tells you.

Sometimes a station lists a regional game only as "NFL Football". If the
league schedule shows your team at that time, CouchElephant books that slot as
a stand-in. It switches to the named listing when the guide has it.

## Padding

A game can run long. A sports pass starts with 1 minute of padding before and
30 minutes after. You can change both in the options. CouchElephant DVR can
also keep recording while the scoreboard says the game is still on (see
[[Install]]).

## Channels per game

The same game is often on two channels. For example, one game can be on NBC in
English and on Telemundo in Spanish. The option **Channels per game** decides
what the pass books:

| Choice | What the pass books |
| --- | --- |
| **One airing per game** | One airing, the live one. This is the default. |
| **All airings in my preferred language** | Every channel that shows the game in your language. If no channel has your language, it books one airing, so you never lose the game. |
| **All airings, any language** | Every channel that shows the game. |

Before you save, CouchElephant says how many recordings the pass would make in
the next 30 days. It also says how many would run at the same time. It warns
you if that is more than your tuners can do.

A pass that books more than one channel is always kept by CouchElephant,
because a Plex rule cannot hold it.

## Channel languages

A guide does not say what language a channel uses. CouchElephant reads it from
the show titles and descriptions after each sync.

- Set your language in **Settings, Guide, Guide** (in a Plex house, **Settings,
  Plex, Guide**). Setup also asks for it.
- Open **Settings, Channels, Languages** to see what CouchElephant found for
  each channel. If it is wrong, choose the language yourself. Your choice
  always wins, and it is kept in an export.

## Network and channel limits

CouchElephant can limit a rule to "only ABC, CBS and FOX". (A Plex rule takes
one channel, or none.)

In the record panel, open **Filter networks** and **Filter channels**.

- The two lists work together. If you name a network and a channel, a game on
  either one qualifies.
- CouchElephant applies the limit before it picks the airing. It picks the best
  broadcast from the ones you allow. If nothing qualifies, it says so, for
  example "no airing is on ABC or CBS".
- Network names come from the guide. In a Plex house, Plex writes a channel as
  `41.1 KQGGDT (NBC)`. The name in brackets is the network.

In a Plex house, a rule with a limit like this stays with CouchElephant. The
bar at the top of the record panel tells you who will own the rule: amber
means CouchElephant, blue-gray means Plex.

## Other kinds of pass

- **Smart filter.** Records anything that matches your conditions. The panel
  tells you how many programs it would record before you save. A filter that
  would book more than 40 programs asks you to confirm.
- **Program or Series.** Records every episode the guide lists.

A blank value does not count as a match. A guide does not rate every show. Each
condition has an **or blank** switch, off at first, for programs without that
value.

## Plex settings on a pass (Plex houses)

In a Plex house, every pass offers Plex's own settings, such as padding, resolution and
commercial detection. Each setting has Plex's own explanation as a tooltip.
When you change a pass, CouchElephant also changes the recordings it already
booked.

## Keep rules

Each pass decides what happens to its finished recordings. Open the pass and
choose **Keep**:

| Choice | What it does |
| --- | --- |
| **Keep everything** | Deletes nothing. This is the default. |
| **Keep the last** | Keeps the newest N recordings and deletes the older ones. N is from 1 to 3650. |
| **Delete after watched** | Deletes a recording N days after you watched it to the end. |

The box says what it would delete next. The last N counts airings, so one game
recorded on two channels uses two places. Nothing is deleted while someone is
watching it.

## Where recordings are kept

With no Plex, a finished recording is filed in `library/` in your recordings
folder, with the usual TV and movie folder names. Other media players can read
it. In a Plex house, a recording can move into the Plex library instead. See
[[Install]].

When **Who makes a new recording** is set to **Plex** (Mode 1), CouchElephant
still lists and plays finished and in-progress Plex recordings through a
temporary read-only copy, then switches viewers to Plex's saved file. See
[[Plex recordings in CouchElephant|Plex-recordings-in-CouchElephant]].

## Record a channel by time

For a channel with no guide, press **Record by time** on its row in
[[the guide|The-guide]]. See that page for the limits.

## Cancel

Open the recording and cancel it. In a Plex house, CouchElephant removes it from Plex. If a
Plex recording already started, Plex keeps the part it captured. If
CouchElephant DVR is making the recording, canceling stops the tuner and
deletes what was recorded so far.
