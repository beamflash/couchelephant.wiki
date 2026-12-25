<!-- Pictures: run `./scripts/test.sh --quickstart` in the main repository.
     See docs/DEVELOPING.md, "Remaking the Quick Start pictures in the wiki". -->
# Quick Start: alerts (Discord and Telegram)

Alerts tell you when something goes wrong, for example when the guide is
running out. They can also say when a recording starts or finishes. Alerts
are off on a new install. See [[Notices and alerts|Notices-and-alerts]] for
every event.

## Discord

You need no bot. You need a webhook.

1. In Discord, open your channel's settings. Go to **Integrations**,
    **Webhooks**, **New Webhook**. Press **Copy Webhook URL**.
2. In CouchElephant, open **Settings, Notifications**.
3. Under **Add a notification**, type a name. Set **Type** to
    **Discord (webhook)**. Paste the webhook URL. Every problem is ticked for you. Under **Activity**, tick what you also
    want, then press **Save**.

    ![A Discord webhook pasted in](images/qs-alerts-01-discord.png)

4. Your notification shows in the list. Press **Send a test**. A message arrives
    in your channel, and the page says it was sent.

    ![The test was sent to Discord](images/qs-alerts-02-discord-test.png)

## Telegram

You need a bot token. Nothing runs or listens.

1. In Telegram, message `@BotFather`. Send `/newbot` and follow the steps. Copy
    the token it gives you.
2. In CouchElephant, open **Settings, Notifications**.
3. Under **Add a notification**, type a name. Set **Type** to **Telegram**.
    Paste the token. Press **Save**.

    ![A Telegram token pasted in](images/qs-alerts-03-telegram.png)

4. In Telegram, send your new bot one message, for example "hello".
5. In CouchElephant, open **Edit** under your notification and press **Find
    chat**. The page says which chat it found.

    ![The chat was found](images/qs-alerts-04-telegram-found.png)

6. Press **Send a test**. A message arrives in Telegram.

    ![The test was sent to Telegram](images/qs-alerts-05-telegram-test.png)

## If the test fails

The page says why. The usual causes:

- **Discord:** the webhook was deleted. Make a new one and paste it in
  **Edit**.
- **Telegram:** **Find chat** found nothing. Send the bot a message first, then
  press **Find chat** again.
