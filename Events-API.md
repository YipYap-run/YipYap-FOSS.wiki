# Events API

The Events API ingests alerts from external systems into YipYap. Use it to consolidate alerts from Prometheus Alertmanager, Grafana, custom scripts, or any tool that can send an HTTP request.

## Endpoint

```
POST /api/v1/events
```

Authentication is via the `routing_key` field in the request body. No bearer token is required.

## Routing keys

A routing key is a free-form string attached to a specific monitor (or to a "virtual" monitor created solely for ingestion). Events with that routing key land on that monitor. Set a monitor's routing key under **Monitor Settings > Integration Key**.

Routing keys are secret; anyone with the key can fire alerts on the monitor. Use a long random value and rotate if leaked.

## Payload

The Events API accepts a PagerDuty v2-compatible payload.

```json
{
  "routing_key": "your-integration-key",
  "event_action": "trigger",
  "dedup_key": "payment-service/high-error-rate",
  "payload": {
    "summary": "5xx rate above 5% for 2 minutes",
    "severity": "critical",
    "source": "prometheus"
  }
}
```

| Field | Required | Description |
|---|---|---|
| `routing_key` | always | Identifies the target monitor. |
| `event_action` | always | One of `trigger`, `acknowledge`, `resolve`. |
| `dedup_key` | always | Stable identifier for this alert. Reuse to update or resolve. |
| `payload` | `trigger` only | Object containing `summary`, `severity`, and optional `source`. |
| `payload.summary` | `trigger` only | Human-readable description. |
| `payload.severity` | `trigger` only | One of `critical`, `warning`, `info`. |
| `payload.source` | optional | System that generated the event. |

## Event actions

- **`trigger`**: creates a new alert, or re-triggers / updates an existing one with the same `dedup_key`.
- **`acknowledge`**: acknowledges an existing alert, pausing escalation.
- **`resolve`**: resolves an existing alert.

## Example: trigger

```bash
curl -X POST http://localhost:8080/api/v1/events \
  -H "Content-Type: application/json" \
  -d '{
    "routing_key": "prom-payment-service",
    "event_action": "trigger",
    "dedup_key": "payment-service/5xx",
    "payload": {
      "summary": "5xx rate above 5% for 2 minutes",
      "severity": "critical",
      "source": "prometheus"
    }
  }'
```

## Example: resolve

```bash
curl -X POST http://localhost:8080/api/v1/events \
  -H "Content-Type: application/json" \
  -d '{
    "routing_key": "prom-payment-service",
    "event_action": "resolve",
    "dedup_key": "payment-service/5xx"
  }'
```

## Response

On success, the endpoint returns `202 Accepted`:

```json
{
  "status": "success",
  "message": "Event processed",
  "dedup_key": "payment-service/5xx"
}
```

On error, a `400` / `401` / `404` with an `{"error": "..."}` body describing the issue.

## Rate limits

The endpoint is rate-limited per source IP (default 100 requests per minute). Behind a trusted proxy, set `YIPYAP_TRUSTED_PROXY_CIDRS` (see [[Configuration]]) so limits count against the real client rather than the proxy.

## Use cases

- **Prometheus Alertmanager**: configure a webhook receiver pointing at `/api/v1/events`.
- **Grafana**: use a Webhook contact point.
- **Custom scripts**: post events from CI/CD pipelines, cron jobs, or health checks.
- **Third-party tools**: anything that can send an outgoing webhook.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
