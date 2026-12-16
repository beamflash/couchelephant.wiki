# AI services and AI ad detection (beta)

CouchElephant finds commercials in recordings by itself. An AI service can
check its work: it looks at pictures from the recording and moves the start
and end of each break to the right place. This is optional. Without an AI
service, commercials are still found the standard way.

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
- **Also check shows while they record**: checks live TV and recordings while
  they are still airing. It uses the AI service all through the show, so it
  costs more. It is off by default.
- **Check recordings again that failed, once the AI service works**: retries
  recordings the service could not check, for example while it was signed
  out.

The first time you turn it on, CouchElephant offers to check the recordings
you already have.

## When something goes wrong

A notice tells you when a service is signed out, needs an update, reached its
limit, or could not finish a check. Commercials are still found the standard
way while it is down. Fix the cause, then press **Test** on the service's row.
A passing test starts the service again at once.
