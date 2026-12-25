# Record your teams

## Why a team pass

A game is often in the guide more than once: live on one channel, then as a
repeat on another channel days later. A simple rule, such as a Plex rule, can
pick the repeat.
A CouchElephant **sports pass** always takes the live broadcast.

## Make a sports pass

1. Open the **Schedules** page.
2. Press **+**.
3. Under **What to follow**, choose **Smart Pass**.
4. Choose **Sports team**. The note says: every game it plays, from the live
   broadcast.
5. Search for your team and pick it.
6. Check the options. Press **Create schedule**.

The pass now books every game the team plays. You do not need to look at the
guide. Open a pass to see what it will record next and why it chose that
broadcast.

Your passes are listed on the **Schedules** page, under **Sports pass**.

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
30 minutes after. You can change both in the options. CouchElephant DVR also
keeps recording while the scoreboard says the game is still on, up to 180
minutes extra. To change this, open **Settings, Recording, Recording, Games
that run long**.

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

- Set your language in **Settings, Guide, Guide**. Setup also asks for it.
- Open **Settings, Guide, Channels** to see what CouchElephant found for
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
bar at the top of the record panel tells you who will own the rule: teal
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

When **Default DVR** is set to **Plex DVR** (Mode 1), CouchElephant
still lists and plays finished and in-progress Plex recordings through a
temporary read-only copy, then switches viewers to Plex's saved file. See
[[Plex recordings in CouchElephant|Plex-recordings-in-CouchElephant]].

## Recording files and ad skipping

While a recording is running, CouchElephant writes the broadcast stream to a
working folder inside `/recordings` alongside the viewing copy and scrub preview
thumbnails. Once the recording finishes, nobody is watching it, and the final ad
scan finishes, CouchElephant moves the `.ts` file into place:

- **Without Plex (or without Plex handover):** Filed inside `library/` in your
  recordings folder (or the library folder chosen during setup). Other media
  players can read these folders directly.
- **With Plex handover:** Copied into your chosen Plex library folder as a
  `.part` file, renamed when complete, scanned into Plex, and removed from
  CouchElephant's working folder only after Plex lists it.

Folder and file names follow standard media player layouts:

- **TV series** (guide provides season and episode):
  `Show/Season 01/Show - S01E02 - Episode Title.ts` (omits the episode title
  when it matches the show name; matches existing `Show (Year)` or `Season 1`
  folders when handing over to Plex).
- **Sports, news, and undated shows** (no season or episode number):
  `Show/Season YYYY/Show - YYYY-MM-DD - Title.ts` (for example,
  `NFL Football/Season 2026/NFL Football - 2026-11-15 - Chiefs at Bills.ts`).
- **Movies:** `Title (Year)/Title (Year).ts` (or `Title/Title.ts` if no year is
  in the guide).
- **Same-name airings:** Appends ` (2)`, ` (3)`, and so on if a file with that
  name already exists in the CouchElephant library.

### How ad skipping works

CouchElephant bundles `comskip` to mark commercial breaks non-destructively.
Nothing is ever cut out of the `.ts` file. The web player and Apple apps show a
**Skip ad** button during each detected break. Nothing is skipped until you
press it, unless you turn on **Skip ads automatically** under **Settings,
Recording, Commercials**.

- **While airing or recording live:** Under **Settings, Recording, Commercials**,
  **Skip ad button**, **In live TV and recordings still in progress** is on by default. `comskip` follows the
  growing broadcast and waits until a break has settled at least 60 seconds
  behind the live edge before offering **Skip ad**, so it does not skip into
  the show. For sports, breaks detected in the first second of the broadcast
  are hidden so team intros are not treated as ads.
- **After a recording finishes:** Under **Settings, Recording, Commercials**,
  **Skip ad button**, **In finished recordings** is on by default. CouchElephant runs a
  final whole-file `comskip` scan at lowest CPU priority (one finished
  recording at a time) before filing into `library/` (or reuses the live scan
  if it already reached the end).

Why some breaks take a minute or miss an ad: final scans run one at a time at
low priority, so back-to-back recordings wait briefly in queue after finishing.
`comskip` looks for black frames, aspect-ratio changes, and station logo drops;
broadcasts or IPTV streams that keep a channel logo on screen during
commercials or cut with no black frames may miss a break or need manual
skipping.

## Record a channel by time

For a channel with no guide, press **Record by time** on its row in
[[the guide|The-guide]]. See that page for the limits.

## Cancel

Open the recording and cancel it. In a Plex house, CouchElephant removes it from Plex. If a
Plex recording already started, Plex keeps the part it captured. If
CouchElephant DVR is making the recording, canceling stops the tuner and
deletes what was recorded so far.
