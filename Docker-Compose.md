# Docker Compose

A complete `docker-compose.yml` reference for running YipYap FOSS.

## Minimal

```yaml
services:
  yipyap:
    image: ghcr.io/yipyap-run/yipyap-foss:latest
    container_name: yipyap
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - yipyap-data:/data
    environment:
      YIPYAP_DB_DSN: /data/yipyap.db
      YIPYAP_JWT_SECRET: ${YIPYAP_JWT_SECRET}
      YIPYAP_NOTIFICATION_KEY: ${YIPYAP_NOTIFICATION_KEY}

volumes:
  yipyap-data:
```

Put the secrets in a `.env` file next to your compose file (see [Generating secrets](#generating-secrets) below).

## Full example

```yaml
services:
  yipyap:
    image: ghcr.io/yipyap-run/yipyap-foss:latest
    container_name: yipyap
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - yipyap-data:/data
    environment:
      YIPYAP_LISTEN: ":8080"
      YIPYAP_DB_DSN: /data/yipyap.db
      YIPYAP_JWT_SECRET: ${YIPYAP_JWT_SECRET}
      YIPYAP_JWT_EXPIRY: "24h"
      YIPYAP_NOTIFICATION_KEY: ${YIPYAP_NOTIFICATION_KEY}
      YIPYAP_REGISTRATION_ENABLED: "false"
      YIPYAP_ALLOW_PRIVATE_TARGETS: "true"
      # Interactivity callback signing secrets (optional, only if you wire
      # button-click handlers from these platforms).
      YIPYAP_SLACK_SIGNING_SECRET: ${YIPYAP_SLACK_SIGNING_SECRET}
      YIPYAP_DISCORD_PUBLIC_KEY: ${YIPYAP_DISCORD_PUBLIC_KEY}
      YIPYAP_TELEGRAM_BOT_TOKEN: ${YIPYAP_TELEGRAM_BOT_TOKEN}
      YIPYAP_TELEGRAM_WEBHOOK_SECRET: ${YIPYAP_TELEGRAM_WEBHOOK_SECRET}

volumes:
  yipyap-data:
```

SMTP credentials are configured from the UI under **Settings > Notification Channels > Email**, not in environment variables. They are encrypted at rest with `YIPYAP_NOTIFICATION_KEY`.

## With a reverse proxy (Caddy)

Caddy terminates TLS and forwards to YipYap. Replace `yipyap.example.com` with your hostname.

```yaml
services:
  yipyap:
    image: ghcr.io/yipyap-run/yipyap-foss:latest
    container_name: yipyap
    restart: unless-stopped
    expose:
      - "8080"
    volumes:
      - yipyap-data:/data
    environment:
      YIPYAP_DB_DSN: /data/yipyap.db
      YIPYAP_JWT_SECRET: ${YIPYAP_JWT_SECRET}
      YIPYAP_NOTIFICATION_KEY: ${YIPYAP_NOTIFICATION_KEY}
      YIPYAP_TRUSTED_PROXY_CIDRS: "172.16.0.0/12"

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy-data:/data
      - caddy-config:/config

volumes:
  yipyap-data:
  caddy-data:
  caddy-config:
```

Example `Caddyfile`:

```
yipyap.example.com {
    reverse_proxy yipyap:8080
}
```

`YIPYAP_TRUSTED_PROXY_CIDRS` tells YipYap to honour `X-Forwarded-For` from the Caddy container's network so rate-limiting and audit logs show the real client IP. Adjust the CIDR to match your Docker network.

## Generating secrets

```bash
cat > .env <<EOF
YIPYAP_JWT_SECRET=$(openssl rand -base64 32)
YIPYAP_NOTIFICATION_KEY=$(openssl rand -hex 32)
EOF
chmod 600 .env
```

## Volume mounts

| Path | Purpose |
|------|---------|
| `/data` | SQLite database, uploaded avatars, any persistent state. |

See [[Configuration]] for every environment variable the binary accepts.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
