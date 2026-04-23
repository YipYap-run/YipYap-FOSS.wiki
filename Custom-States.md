# Custom States

By default, monitors use three built-in states: **Up**, **Degraded**, and **Down**. Custom states let you define additional states that better reflect your domain, and match rules let you control when those states apply.

## Defining a Custom State

A custom state has the following properties:

| Property | Description |
|----------|-------------|
| **Name** | A short label shown in the UI (e.g. "Maintenance", "Partial Outage") |
| **Severity** | Controls ordering and colour in the dashboard. Higher severity states take priority in rollups. |
| **Description** | Optional text explaining when this state applies |

Custom states appear alongside the built-in states everywhere in the UI, including the monitor list, detail pages, and notification payloads.

## Match Rules

Match rules determine which state a monitor should enter based on check results. Each rule is evaluated in priority order. The first rule that matches wins.

A match rule consists of:

- **Conditions**: One or more conditions evaluated against the check result. Conditions can inspect status codes, response body content, latency, header values, and more.
- **Target state**: The state the monitor transitions to when the conditions are met.
- **Priority**: An integer that controls evaluation order. Lower numbers are evaluated first.

### Condition Types

| Condition | Applies to | Example |
|-----------|-----------|---------|
| **Status code** | HTTP monitors | Status code equals 503 |
| **Body contains** | HTTP monitors | Response body contains "read-only" |
| **Latency threshold** | All monitor types | Latency exceeds 2000ms |
| **Header match** | HTTP monitors | Header `X-Health` equals "degraded" |
| **DNS result** | DNS monitors | Resolved value does not match expected |
| **Connection refused** | TCP monitors | Connection was refused |

### Evaluation Order

1. Match rules are sorted by priority (lowest number first).
2. Each rule's conditions are evaluated against the check result.
3. The first rule whose conditions all pass determines the monitor's new state.
4. If no custom rule matches, the built-in logic applies (Up, Degraded, or Down based on standard thresholds).

## Example

Suppose you want a "Partial Outage" state when your HTTP endpoint returns 503 with a body containing "maintenance mode."

1. Create a custom state named "Partial Outage" with severity 2.
2. Create a match rule with priority 10 that targets "Partial Outage" and has two conditions: status code equals 503, body contains "maintenance mode."
3. If both conditions match on a check, the monitor enters "Partial Outage" instead of "Down."

## API

Custom states and match rules can be managed through the REST API. See the [[Events API|Events-API]] page for general API conventions.

### Endpoints

- `GET /api/v1/monitors/{id}/states` lists custom states for a monitor.
- `POST /api/v1/monitors/{id}/states` creates a new custom state.
- `PUT /api/v1/monitors/{id}/states/{stateId}` updates an existing custom state.
- `DELETE /api/v1/monitors/{id}/states/{stateId}` removes a custom state.
- `GET /api/v1/monitors/{id}/match-rules` lists match rules.
- `POST /api/v1/monitors/{id}/match-rules` creates a new match rule.
- `PUT /api/v1/monitors/{id}/match-rules/{ruleId}` updates an existing match rule.
- `DELETE /api/v1/monitors/{id}/match-rules/{ruleId}` removes a match rule.
