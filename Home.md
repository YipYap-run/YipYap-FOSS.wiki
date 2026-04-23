# YipYap FOSS

YipYap FOSS is a free, self-hosted monitoring and alerting platform. It bundles uptime monitoring, notification routing, escalation policies, and maintenance windows into a single binary with no external dependencies.

This wiki covers setup, configuration, and usage of the open-source edition. For Pro and Enterprise features (SSO / OIDC, SMS and voice notifications, status pages, service catalog), see the [SaaS documentation at docs.yipyap.run](https://docs.yipyap.run).

## Quick Navigation

* [[Installation]]: Docker, binary, and source builds
* [[Configuration]]: Environment variable reference
* [[Monitors]]: HTTP, TCP, DNS, Ping, Heartbeat
* [[Custom States|Custom-States]]: Domain-specific states beyond Up / Degraded / Down
* [[Monitor Groups|Monitor-Groups]]: Organise monitors and roll up status
* [[Notification Channels|Notification-Channels]]: Slack, Discord, Telegram, Email, Webhook, ntfy, Pushover
* [[Escalation Policies|Escalation-Policies]]: Multi-step alert routing with looping
* [[Maintenance Windows|Maintenance-Windows]]: Scheduled alert suppression
* [[API Keys|API-Keys]]: Programmatic access
* [[Events API|Events-API]]: Ingest alerts from external systems
* [[Docker Compose|Docker-Compose]]: Full docker-compose.yml reference
* [[Contributing]]: Development setup and PR guidelines

## Links

- **Source code**: [github.com/YipYap-run/YipYap-FOSS](https://github.com/YipYap-run/YipYap-FOSS)
- **SaaS docs**: [docs.yipyap.run](https://docs.yipyap.run)
- **License**: AGPL-3.0
