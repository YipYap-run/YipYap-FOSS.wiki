# Configuration

YipYap is configured at startup through environment variables. Runtime data (organisations, users, monitors, notification channels, escalation policies, maintenance windows) is stored in SQLite and managed from the web UI.

`YIPYAP_JWT_SECRET` and `YIPYAP_NOTIFICATION_KEY` should be set to strong random values in any production deployment. The other variables have sensible defaults.

## Core

| Variable | Default | Description |
|----------|---------|-------------|
| `YIPYAP_LISTEN` | `:8080` | Address and port to listen on. |
| `YIPYAP_DB_DSN` | `yipyap.db` | SQLite database path. |
| `YIPYAP_JWT_SECRET` | (none) | Secret used to sign session and API JWTs. Required in production. |
| `YIPYAP_JWT_EXPIRY` | `24h` | Session token lifetime (Go duration format, e.g. `1h`, `24h`, `7d`). |
| `YIPYAP_API_KEY_SECRET` | (none) | Optional separate secret for API key signing. Falls back to `YIPYAP_JWT_SECRET` if unset. |
| `YIPYAP_NOTIFICATION_KEY` | (none) | AES-256 key (hex-encoded, 32 bytes) used to encrypt notification channel credentials at rest. Required if you configure any channel with credentials. |
| `YIPYAP_REGISTRATION_ENABLED` | `true` | Whether the public registration endpoint is open. Set to `false` to lock down after onboarding. |
| `YIPYAP_DEV_SEED` | `false` | Seed the database with sample data on first startup. Development use only. |
| `YIPYAP_ALLOW_PRIVATE_TARGETS` | `false` | Allow monitors to target RFC1918 / loopback / link-local addresses. Needed when monitoring internal services; leave off if monitors are user-configurable and the instance is on a private network you don't want probed. |
| `YIPYAP_TRUSTED_PROXY_CIDRS` | (none) | Comma-separated CIDR ranges whose `X-Forwarded-For` and `X-Real-IP` headers YipYap will trust for client IP determination. |

## Webhook platform secrets

These are only needed if you wire the corresponding platform's interactivity callbacks (button clicks to acknowledge or resolve alerts). The matching bot token goes in the notification channel, configured from the UI.

| Variable | Description |
|----------|-------------|
| `YIPYAP_SLACK_SIGNING_SECRET` | Validates incoming Slack interactivity payloads. |
| `YIPYAP_DISCORD_PUBLIC_KEY` | Validates incoming Discord interactivity payloads (ed25519 public key from the Discord developer portal). |
| `YIPYAP_TELEGRAM_BOT_TOKEN` | Used when Telegram sends button-callback updates back to YipYap. |
| `YIPYAP_TELEGRAM_WEBHOOK_SECRET` | Optional shared secret header for Telegram webhook validation. |

## Notification channel credentials

SMTP, bot tokens, API keys, and other notification-channel credentials are **not** configured via environment variables. They live in the database, encrypted with `YIPYAP_NOTIFICATION_KEY`, and are set through **Settings > Notification Channels** in the UI. See [[Notification Channels|Notification-Channels]].

## Example

```bash
export YIPYAP_LISTEN=":8080"
export YIPYAP_DB_DSN="/data/yipyap.db"
export YIPYAP_JWT_SECRET="$(openssl rand -base64 32)"
export YIPYAP_NOTIFICATION_KEY="$(openssl rand -hex 32)"
export YIPYAP_REGISTRATION_ENABLED="false"
./yipyap
```

See [[Docker Compose|Docker-Compose]] for a Compose-based deployment.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
