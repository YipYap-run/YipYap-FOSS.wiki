# Events API

The Events API lets you ingest alerts from external systems into YipYap. Use it to consolidate alerts from Prometheus AlertManager, Grafana, custom scripts, or any tool that can send HTTP requests.

## Endpoint

```
POST /api/v1/events
```

Authentication is via `routing_key` in the request body (no Bearer token required).

## Payload Format

The Events API uses a PagerDuty v2-compatible format:

```json
{
  "routing_key": "yy_rk_abc123",
  "event_action": "trigger",
  "dedup_key": "my-service/high-error-rate",
  "payload": {
    "summary": "High error rate detected on payment-service",
    "severity": "critical",
    "source": "prometheus"
  }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `routing_key` | Yes | The integration routing key that identifies the target organization and escalation policy. |
| `event_action` | Yes | One of: `trigger`, `acknowledge`, `resolve` |
| `dedup_key` | Yes | A unique identifier for this alert. Used to deduplicate, acknowledge, or resolve existing alerts. |
| `payload` | Yes (for `trigger`) | Object containing `summary`, `severity`, and optional `source`. |
| `payload.summary` | Yes | Human-readable description of the event. |
| `payload.severity` | Yes | One of: `critical`, `warning`, `info`. |
| `payload.source` | No | The system that generated the event. |

## Event Actions

- **`trigger`**: Creates a new alert or re-triggers an existing one with the same `dedup_key`.
- **`acknowledge`**: Acknowledges an existing alert, pausing escalation.
- **`resolve`**: Resolves an existing alert.

## Example: Trigger

```bash
curl -X POST http://localhost:8080/api/v1/events \
  -H "Content-Type: application/json" \
  -d '{
    "routing_key": "yy_rk_abc123",
    "event_action": "trigger",
    "dedup_key": "payment-service/5xx",
    "payload": {
      "summary": "5xx rate above 5% for 2 minutes",
      "severity": "critical",
      "source": "prometheus"
    }
  }'
```

## Example: Resolve

```bash
curl -X POST http://localhost:8080/api/v1/events \
  -H "Content-Type: application/json" \
  -d '{
    "routing_key": "yy_rk_abc123",
    "event_action": "resolve",
    "dedup_key": "payment-service/5xx"
  }'
```

## Use Cases

- **Prometheus AlertManager**: Configure a webhook receiver pointing to `/api/v1/events`
- **Grafana**: Use a webhook contact point
- **Custom scripts**: Post events from CI/CD pipelines, cron jobs, or health check scripts
- **Third-party tools**: Any system that supports outgoing webhooks

## Response

A successful request returns HTTP 202:

```json
{
  "status": "success",
  "message": "Event processed",
  "dedup_key": "payment-service/5xx"
}
```

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
