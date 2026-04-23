# Configuration

YipYap is configured entirely through environment variables. All variables are optional except `YIPYAP_JWT_SECRET` in production.

## Core Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `YIPYAP_LISTEN` | `:8080` | Address and port to listen on |
| `YIPYAP_DB_DSN` | `yipyap.db` | SQLite database path |
| `YIPYAP_JWT_SECRET` | (none) | Secret key for signing JWT tokens. Required in production. |
| `YIPYAP_JWT_EXPIRY` | `24h` | JWT token lifetime (Go duration format) |
| `YIPYAP_NOTIFICATION_KEY` | (none) | AES-256 key used to encrypt notification channel credentials at rest |
| `YIPYAP_REGISTRATION_ENABLED` | `true` | Whether new user registration is open |
| `YIPYAP_DEV_SEED` | `false` | Seed the database with sample data on startup (development only) |

## SMTP (Email Notifications)

| Variable | Default | Description |
|----------|---------|-------------|
| `YIPYAP_SMTP_HOST` | (none) | SMTP server hostname |
| `YIPYAP_SMTP_PORT` | (none) | SMTP server port (587 for STARTTLS, 465 for TLS) |
| `YIPYAP_SMTP_USER` | (none) | SMTP username |
| `YIPYAP_SMTP_PASS` | (none) | SMTP password |
| `YIPYAP_SMTP_FROM` | (none) | Sender address for outgoing emails |

## Example

```bash
export YIPYAP_LISTEN=":8080"
export YIPYAP_DB_DSN="/data/yipyap.db"
export YIPYAP_JWT_SECRET="$(openssl rand -base64 32)"
export YIPYAP_NOTIFICATION_KEY="$(openssl rand -hex 16)"
export YIPYAP_SMTP_HOST="smtp.example.com"
export YIPYAP_SMTP_PORT="587"
export YIPYAP_SMTP_USER="alerts@example.com"
export YIPYAP_SMTP_PASS="your-smtp-password"
export YIPYAP_SMTP_FROM="alerts@example.com"
```

See [[Docker Compose|Docker-Compose]] for a complete Docker example with all variables.

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
