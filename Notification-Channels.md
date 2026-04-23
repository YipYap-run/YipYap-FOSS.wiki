# Notification Channels

Notification channels define where alerts are delivered. YipYap FOSS includes the following channel types.

## Slack

Send alerts to a Slack channel with interactive Acknowledge and Resolve buttons.

| Field | Description |
|-------|-------------|
| Bot token | A Slack bot token (`xoxb-...`) |
| Channel ID | The target channel ID |

## Discord

Send alerts to a Discord channel with interactive buttons.

| Field | Description |
|-------|-------------|
| Bot token | A Discord bot token |
| Channel ID | The target channel ID |

## Telegram

Send alerts to a Telegram chat with inline buttons for acknowledgment and resolution.

| Field | Description |
|-------|-------------|
| Bot token | Token from @BotFather |
| Chat ID | The target chat or group ID |

## Email (SMTP)

Send alert emails via SMTP. Requires SMTP settings in [[Configuration]].

| Field | Description |
|-------|-------------|
| To | Recipient email address(es), comma-separated |

## Webhooks

Send a JSON payload to any HTTP endpoint. YipYap auto-detects compatible formats for:

- Slack (incoming webhooks)
- Discord (webhooks)
- Microsoft Teams
- Google Chat
- Lark / Feishu
- DingTalk
- Synology Chat

| Field | Description |
|-------|-------------|
| URL | Webhook endpoint URL |
| Custom headers | Optional headers (e.g. authorization) |

## ntfy.sh

Push notifications via [ntfy.sh](https://ntfy.sh) or a self-hosted ntfy server.

| Field | Description |
|-------|-------------|
| Server URL | ntfy server (default: `https://ntfy.sh`) |
| Topic | The topic name |
| Token | Optional access token |

## Pushover

Push notifications to mobile devices via [Pushover](https://pushover.net).

| Field | Description |
|-------|-------------|
| API token | Your Pushover application token |
| User key | Your Pushover user key |
| Device | Optional: target a specific device |
| Sound | Optional: notification sound name |

## Pro-only Channels

SMS and Voice notifications require YipYap Pro. See [docs.yipyap.run](https://docs.yipyap.run) for details.
