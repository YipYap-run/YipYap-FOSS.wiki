# Custom States

By default, monitors resolve to one of three built-in states: **Up**, **Degraded**, or **Down**. Custom states let you define additional states that better reflect your domain (for example, "Partial Outage", "Maintenance", "Degraded - Cache Cold"). Match rules decide when each custom state applies.

## Defining a custom state

A custom state has the following properties.

| Property | Description |
|---|---|
| Name | A short label shown in the UI and alerts. |
| Severity | One of `up`, `degraded`, `down`. Determines how the state is treated for alerting, rollups, and sorting. |
| Colour | Optional colour override for dashboard display. |
| Description | Optional free text explaining when this state applies. |

Custom states appear alongside the built-in states everywhere in the UI, including the monitor list, detail pages, and notification payloads.

## Match rules

Each custom state is paired with one or more match rules. A rule is a set of conditions evaluated against the latest check result. If all conditions match, the monitor enters the rule's target state.

A match rule consists of:

- **Conditions**: one or more conditions that inspect fields of the check result.
- **Target state**: the state the monitor transitions to when every condition matches.
- **Priority**: an integer controlling evaluation order. Lower numbers are evaluated first.

### Condition types

| Condition | Applies to | Example |
|---|---|---|
| Status code | HTTP | Status equals `503`. |
| Body contains | HTTP | Response body contains the case-sensitive substring `read-only`. |
| Header contains | HTTP | The value of the `X-Health` header contains `degraded`. |
| Latency threshold | All | Latency exceeds `2000ms`. |
| DNS value | DNS | Any returned record contains the expected substring. |
| Connection refused | TCP | Connection was refused. |

String-based matching (body, header, DNS value) is case-sensitive substring match only. Regular expressions are not supported.

### Evaluation order

1. Match rules are sorted by priority (lowest number first).
2. Each rule's conditions are evaluated against the check result.
3. The first rule whose conditions all match determines the monitor's state.
4. If no custom rule matches, the built-in Up / Degraded / Down logic applies.

## Example

Suppose you want a "Partial Outage" state when your HTTP endpoint returns `503` with a body containing `maintenance mode`.

1. Create a custom state named "Partial Outage" with severity `degraded`.
2. Create a match rule with priority `10` that targets "Partial Outage" and has two conditions: status code equals `503` AND body contains `maintenance mode`.
3. When both conditions match on a check, the monitor enters "Partial Outage" instead of "Down".

## API

Custom states and match rules can be managed through the REST API. See the [[Events API|Events-API]] page for general API conventions, or [[API Keys|API-Keys]] for authentication.

### Endpoints

- `GET    /api/v1/monitors/{id}/states` lists custom states for a monitor.
- `POST   /api/v1/monitors/{id}/states` creates a new custom state.
- `PUT    /api/v1/monitors/{id}/states/{stateId}` updates a state.
- `DELETE /api/v1/monitors/{id}/states/{stateId}` removes a state.
- `GET    /api/v1/monitors/{id}/match-rules` lists match rules.
- `POST   /api/v1/monitors/{id}/match-rules` creates a match rule.
- `PUT    /api/v1/monitors/{id}/match-rules/{ruleId}` updates a rule.
- `DELETE /api/v1/monitors/{id}/match-rules/{ruleId}` removes a rule.
