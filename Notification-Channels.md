# Notification Channels

Notification channels define where alerts are delivered. Configure them under **Settings > Notification Channels**. Credentials are encrypted at rest with `YIPYAP_NOTIFICATION_KEY` (see [[Configuration]]).

YipYap FOSS includes seven channel types.

## Slack

Send alerts to a Slack channel with interactive Acknowledge and Resolve buttons.

| Field | Description |
|---|---|
| Bot token | A Slack bot token (`xoxb-...`). |
| Channel ID | The target channel ID. |

Interactivity (button clicks) requires `YIPYAP_SLACK_SIGNING_SECRET` and a public Request URL pointing at `/api/v1/integrations/slack/actions`.

## Discord

Send alerts to a Discord channel with interactive buttons.

| Field | Description |
|---|---|
| Bot token | A Discord bot token. |
| Channel ID | The target channel ID. |

Interactivity requires `YIPYAP_DISCORD_PUBLIC_KEY` (the ed25519 public key from your Discord application) and a public Interactions Endpoint URL pointing at `/api/v1/webhooks/discord`.

## Telegram

Send alerts to a Telegram chat with inline buttons for acknowledgment and resolution.

| Field | Description |
|---|---|
| Bot token | Token from @BotFather. |
| Chat ID | The target chat or group ID. |

Interactivity requires `YIPYAP_TELEGRAM_BOT_TOKEN` and a Telegram webhook pointing at `/api/v1/webhooks/telegram`.

## Email (SMTP)

Send alert emails via SMTP. All credentials (host, port, username, password, from-address) are configured on the channel itself, not as environment variables.

| Field | Description |
|---|---|
| SMTP host | Your SMTP server hostname. |
| SMTP port | Typically 587 for STARTTLS or 465 for TLS. |
| Username / password | SMTP authentication credentials. |
| From | Sender address for outgoing emails. |
| To | Recipient address(es), comma-separated. |

## Webhook

Send a JSON payload to any HTTP endpoint. YipYap auto-detects and formats payloads for several popular platforms based on the URL:

- Slack incoming webhooks
- Discord webhooks
- Microsoft Teams
- Lark / Feishu
- DingTalk
- Synology Chat

For any other endpoint, a generic flat JSON payload is sent:

```json
{
  "alert_id": "...",
  "monitor_id": "...",
  "monitor_name": "API Health Check",
  "severity": "critical",
  "status": "firing",
  "message": "Check failed: connection refused",
  "started_at": "2026-04-22T19:32:10Z"
}
```

| Field | Description |
|---|---|
| URL | Webhook endpoint URL. |
| Custom headers | Optional headers, e.g. an `Authorization` header. |
| Format override | Optional: force a specific payload format if auto-detection picks the wrong one. |

## ntfy

Push notifications via [ntfy.sh](https://ntfy.sh) or a self-hosted ntfy server.

| Field | Description |
|---|---|
| Server URL | ntfy server (default: `https://ntfy.sh`). |
| Topic | The topic name. |
| Token | Optional access token for authenticated topics. |

## Pushover

Push notifications to mobile devices via [Pushover](https://pushover.net).

| Field | Description |
|---|---|
| API token | Your Pushover application token. |
| User key | Your Pushover user key. |
| Device | Optional: target a specific device. |
| Sound | Optional: notification sound name. |

## Pro-only channels

SMS and voice notifications require YipYap Pro. See [docs.yipyap.run](https://docs.yipyap.run) for details.
