# Monitors

Monitors are the core of YipYap. Each monitor periodically checks a target and reports its status as **Up**, **Degraded**, **Down**, or a [[Custom State|Custom-States]].

## Monitor types

### HTTP

Performs an HTTP request and validates the response.

| Field | Default | Notes |
|---|---|---|
| URL | required | Full URL including scheme. |
| Method | `GET` | One of `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`. |
| Expected status | `200` | Integer. The check fails if the response status does not match. |
| Body match | optional | Case-sensitive substring the response body must contain. No regex. |
| Headers | optional | Custom request headers. |
| Follow redirects | disabled | YipYap does not follow 3xx responses; configure a monitor per hop if needed. |

### TCP

Opens a TCP connection to a host and port. The check passes if the handshake completes within the timeout.

| Field | Notes |
|---|---|
| Host | Hostname or IP. |
| Port | TCP port number. |

### DNS

Queries a DNS record and optionally validates the result.

| Field | Default | Notes |
|---|---|---|
| Hostname | required | The name to resolve. |
| Record type | `A` | One of `A`, `AAAA`, `CNAME`, `MX`, `TXT`. |
| Expected value | optional | Case-sensitive substring; any returned record matching wins. |
| Timeout | `10s` | Resolver deadline. |

### Ping (ICMP)

Sends ICMP echo requests and measures round-trip time.

| Field | Notes |
|---|---|
| Host | Hostname or IP. Requires the binary to have ICMP capabilities (typically cap_net_raw or running as root). |

### Heartbeat

A passive monitor. YipYap assigns a unique URL; your application sends a `POST` to that URL at regular intervals. If no heartbeat arrives within the expected interval, the monitor transitions to **Down**.

| Field | Notes |
|---|---|
| Expected interval | How often the heartbeat should arrive. |

Only `POST` requests are accepted at the heartbeat URL.

## Common settings

All monitor types share these settings.

| Setting | Description |
|---|---|
| Interval | How often the check runs, e.g. `60s`, `5m`. |
| Timeout | Maximum time to wait for a response. |
| Warning latency | Latency threshold that transitions the monitor to **Degraded**. |
| Critical latency | Latency threshold that transitions the monitor to **Down**. |
| Enabled | Whether the monitor runs. Disabled monitors are preserved but skipped. |
| Muted | Whether alerts are suppressed. The monitor still runs and records results. |
| Auto-resolve | Whether alerts automatically resolve when the monitor recovers. Enabled by default. |
| Description | Free-text field for context, runbook links, etc. |
| Labels | Key-value pairs for filtering and grouping. |
| Group | Optional [[Monitor Group|Monitor-Groups]] membership. |

## Status states

- **Up**: the check passed and latency is within acceptable limits.
- **Degraded**: the check passed but latency exceeded the warning threshold, or a custom state with matching rules applied.
- **Down**: the check failed or latency exceeded the critical threshold.

See [[Custom States|Custom-States]] to define additional states with custom match rules.

## Notifications

Attach one or more [[Notification Channels|Notification-Channels]] or an [[Escalation Policy|Escalation-Policies]] to a monitor. Alerts fire on state transitions.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
