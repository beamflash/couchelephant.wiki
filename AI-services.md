# AI services and AI ad detection (beta)

CouchElephant finds commercials in recordings by itself. An AI service can
check its work: it looks at pictures from the recording and says which ones
are ads, and CouchElephant works out where each break starts and ends. This
is optional. Without an AI service, commercials are still found the standard
way.

Both settings are power-user settings. Turn on **Show advanced settings** at
the top of Settings to see them.

## Set up a service

Open **Settings, AI Services (Beta)**. Each service has its own row. Press
**Set up** on the one you want.

You can use a program you already pay for (a CLI), or an API key.

### A CLI (Claude, Codex, AGY, OpenCode)

A CLI uses your own subscription, such as Claude Pro or ChatGPT Plus. It runs
on the CouchElephant server.

1. Press **Open terminal** on the service's row.
2. Press **Install**. The terminal installs the CLI with its maker's own
   installer.
3. Press **Sign in**. The terminal shows a web link. Open it on any computer or
   phone, sign in, and paste the code it gives you back into the terminal.
4. Press **Check** to see that you are signed in, then close the terminal and
   press **Test** on the row.

**Update** in the terminal updates the CLI. The row says **Update needed**
when it is time.

| Service | Installs with | Signs in with |
| --- | --- | --- |
| Claude CLI | `curl -fsSL https://claude.ai/install.sh \| bash` | A Claude account |
| Codex CLI | `npm install -g @openai/codex` | A ChatGPT account |
| AGY CLI | `curl -fsSL https://antigravity.google/cli/install.sh \| bash` | A Google account |
| OpenCode | `npm install -g opencode-ai` | The service you pick in OpenCode |

### An API key

| Service | What to paste | Where to get it |
| --- | --- | --- |
| Anthropic API | An API key | console.anthropic.com |
| OpenAI API | An API key | platform.openai.com |
| Google Gemini API | An API key | aistudio.google.com |
| OpenRouter | An API key | openrouter.ai/keys. One key reaches hundreds of models from many makers. CouchElephant lists only the ones that can read a picture. |
| OpenAI-compatible / Ollama | The server's address, and a key if it needs one | Your own server, for example Ollama at `http://192.168.1.20:11434` |

Paste the key, press **Save**, then **Test**.

### Limits and cost

Each row has a **Daily input token limit** and a **Daily output token limit**.
0 means no limit. When a service reaches its limit, it pauses until midnight
and you get a notice. **Today** shows what it used today.

## Turn on AI ad detection

Open **Settings, Recording, Commercials** and turn on **Use AI-assisted ad
detection**.

- **AI service** and **Model**: the service that checks each recording after
  it finishes. **Auto: Fast / lower cost** picks a small, cheap model for you.
  In tests on real recordings, a fast model (Claude Haiku) found the same
  breaks as a bigger one (Claude Sonnet) for the same tokens, so the fast
  model is the right choice for most people.
- **Also check live TV and shows while they record**: checks live TV, and a
  recording you are watching while it records, every 4 minutes. Recordings
  nobody is watching are checked every 12 minutes. It uses the AI service
  all through the show, so it costs more. It is off by default.
- **Check recordings again that failed, once the AI service works**: retries
  recordings the service could not check, for example while it was signed
  out.
- **Finished recordings checked at once** (1 to 4, default 1): how many older
  recordings the AI checks side by side. Live TV is always checked right
  away in a lane of its own, so a long backlog never delays Skip ad on what
  you are watching.

The first time you turn it on, CouchElephant offers to check the recordings
you already have.

## Skip ad and automatic skipping

In live TV and recordings, a **Skip ad** button shows during a break.
CouchElephant offers a break only when it is whole: every ad in it is found,
the show is back, and the end is known. Until then nothing shows, so a skip
never lands in the next ad. With AI checks on for live TV, a break is offered
once the AI has checked it, usually 2 to 5 minutes after it ends. A check
that ends in the middle of a break looks again 2.5 minutes later. If an AI
check fails, the standard detector's breaks are offered instead.

To skip every break with no button, turn on **Skip ads automatically** in
**Settings, Recording, Commercials**. It is off by default. In the web player
a short message says when a break was skipped.

## Is it working?

When AI ad detection is on, a line at the top of its settings sums up the
last 24 hours: how many checks ran, how many failed, how many breaks were
found, and how the AI's breaks differ from the standard detector's (the same,
moved, added or removed). It ends in a verdict:

| Verdict | What it means |
| --- | --- |
| **OK** | Checks run and finish, and the AI corrects some breaks. |
| **Check settings** | The AI almost never changes anything (it costs tokens for no gain), or it throws away almost everything (it may be wrong). Try another model. |
| **Failing** | Most checks did not finish. A notice says why. |

The server log (Settings, Help and about, Server log, or `docker logs`) has
one line for each check and the same summary every 6 hours.

## Long recordings

A check reads a recording in pieces of 12 to 16 minutes, so a 4-hour game
or an 8-hour block takes more steps than a 20-minute show, not a different
path. A 4-hour game takes about 10 minutes with a fast model. One bad step
does not fail the check:

- A spot that cannot be read (a damaged part of the file) is skipped. The
  standard detector's breaks still cover it.
- An AI reply that is not the JSON asked for is asked again once.
- A busy database is waited out.

A check fails only when more than half of its steps fail, or when the
service is signed out, out of quota or paused.

## When something goes wrong

A notice tells you when a service is signed out, needs an update, reached its
limit, or could not finish a check. Commercials are still found the standard
way while it is down. Fix the cause, then press **Test** on the service's row.
A passing test starts the service again at once.
