# Monitors

Monitors are the core of YipYap. Each monitor periodically checks a target and reports its status.

## Monitor Types

### HTTP
Checks a URL and validates the response status code, body content, or response time.

- **URL**: The endpoint to check
- **Method**: GET, POST, HEAD, etc.
- **Expected status**: e.g. 200
- **Body match** (optional): A string the response body must contain

### TCP
Opens a TCP connection to a host and port. The check passes if the connection succeeds within the timeout.

- **Host**: Hostname or IP
- **Port**: Port number

### DNS
Queries a DNS record and validates the result.

- **Hostname**: The name to resolve
- **Record type**: A, AAAA, CNAME, MX, TXT
- **Expected value** (optional): The expected resolved value

### Ping (ICMP)
Sends ICMP echo requests and measures round-trip time.

- **Host**: Hostname or IP

### Heartbeat
A passive monitor that expects your application to send periodic pings to a unique URL. If no ping arrives within the expected interval, the monitor transitions to "down."

- **Expected interval**: How often a heartbeat should arrive

## Common Settings

All monitor types share these settings:

| Setting | Description |
|---------|-------------|
| **Interval** | How often the check runs (e.g. 60s, 5m) |
| **Timeout** | Maximum time to wait for a response |
| **Warning latency** | Latency threshold that triggers a "degraded" state |
| **Critical latency** | Latency threshold that triggers a "down" state |

## Status States

- **Up**: The check passed and latency is within acceptable limits
- **Degraded**: The check passed but latency exceeded the warning threshold
- **Down**: The check failed or latency exceeded the critical threshold

## Notifications

Attach one or more [[Notification Channels|Notification-Channels]] or [[Escalation Policies|Escalation-Policies]] to a monitor. Alerts fire when the monitor changes state.

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
