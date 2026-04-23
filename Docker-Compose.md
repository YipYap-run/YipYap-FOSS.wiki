# Docker Compose

A complete `docker-compose.yml` reference for running YipYap FOSS.

## Basic Setup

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
      YIPYAP_JWT_SECRET: change-me-to-a-random-string

volumes:
  yipyap-data:
```

## Full Example with SMTP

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
      YIPYAP_REGISTRATION_ENABLED: "true"
      # SMTP for email notifications
      YIPYAP_SMTP_HOST: smtp.example.com
      YIPYAP_SMTP_PORT: "587"
      YIPYAP_SMTP_USER: alerts@example.com
      YIPYAP_SMTP_PASS: ${SMTP_PASSWORD}
      YIPYAP_SMTP_FROM: alerts@example.com

volumes:
  yipyap-data:
```

## With a Reverse Proxy (Caddy)

```yaml
services:
  yipyap:
    image: ghcr.io/yipyap-run/yipyap-foss:latest
    container_name: yipyap
    restart: unless-stopped
    volumes:
      - yipyap-data:/data
    environment:
      YIPYAP_DB_DSN: /data/yipyap.db
      YIPYAP_JWT_SECRET: ${YIPYAP_JWT_SECRET}

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy-data:/data

volumes:
  yipyap-data:
  caddy-data:
```

Example `Caddyfile`:

```
yipyap.example.com {
    reverse_proxy yipyap:8080
}
```

## Generating Secrets

Use `openssl` to generate secure random values for your `.env` file:

```bash
echo "YIPYAP_JWT_SECRET=$(openssl rand -base64 32)" >> .env
echo "YIPYAP_NOTIFICATION_KEY=$(openssl rand -hex 16)" >> .env
```

## Volume Mounts

| Path | Purpose |
|------|---------|
| `/data` | Persistent storage for the SQLite database |

See [[Configuration]] for all environment variables.

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
