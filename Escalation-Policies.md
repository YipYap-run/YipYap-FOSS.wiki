# Escalation Policies

An escalation policy is an ordered list of steps that run when a monitor fires an alert. Each step notifies a target and then waits a configurable duration. If the alert is acknowledged or resolved mid-flight, the remaining steps are skipped.

## Creating a policy

1. Go to **Settings > Escalation Policies**.
2. Click **New Policy**.
3. Give the policy a name and add one or more steps.

## Step fields

| Field | Default | Description |
|---|---|---|
| `position` | auto | Execution order within the policy. Lower runs first. |
| `target_type` | required | Who or what is notified. See [Target types](#target-types). |
| `target_id` | depends on target | The concrete identifier (user ID, team ID, channel ID). |
| `wait_seconds` | `300` | How long to wait after this step before advancing to the next. |
| `repeat_count` | `1` | How many times this step fires before advancing. |
| `repeat_interval_seconds` | none | Delay between repeats when `repeat_count > 1`. |
| `is_terminal` | `false` | Marks the final step. The policy stops advancing once a terminal step runs. |

## Target types

| `target_type` | Meaning |
|---|---|
| `channel` | A specific [[Notification Channel|Notification-Channels]]. |
| `user` | A specific user in the organisation. |
| `team` | All members of a team. |
| `on_call_primary` | The user currently primary on-call (per the active schedule). |
| `on_call_secondary` | The user currently secondary on-call. |

## Looping

A policy can repeat from the top after its final step. Two fields control this:

| Field | Description |
|---|---|
| `loop` | When `true`, the policy restarts after the last non-terminal step. |
| `max_loops` | Optional cap on the number of loops. Unlimited if unset. |

Looping continues until the alert is acknowledged, resolved, or `max_loops` is reached. All escalation functionality including looping is available in the FOSS edition.

## Example: two-tier policy

1. Notify `channel` #ops-alerts (Slack); `wait_seconds: 300`.
2. Notify `on_call_primary`; `wait_seconds: 600`.
3. Notify `on_call_secondary`; `wait_seconds: 600`.
4. Notify `channel` #incidents (Slack); `is_terminal: true`.

With `loop: true` and `max_loops: 3`, this policy pages the on-call twice more if nobody has acknowledged by step 4 of the first pass.

## Attaching policies to monitors

Open a monitor's settings and select a policy in the **Alerting** section. A monitor can use direct notification channels, an escalation policy, or both. The policy fires on monitor state transitions to **Down** (and to any configured custom state with alerting severity).

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
