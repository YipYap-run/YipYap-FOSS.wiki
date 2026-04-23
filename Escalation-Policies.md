# Escalation Policies

Escalation policies define a sequence of notification steps that run when a monitor enters a "down" state. If the alert is not acknowledged, YipYap proceeds to the next step.

## Creating a Policy

1. Go to **Settings > Escalation Policies**
2. Click **New Policy**
3. Add one or more steps

## Step Types

| Step | Description |
|------|-------------|
| **Notify channel** | Send an alert to a [[Notification Channel\|Notification-Channels]] |
| **Notify user** | Send a direct notification to a specific user |
| **Wait** | Pause for a duration before proceeding to the next step |

## Example: Two-tier Escalation

1. **Notify channel**: #ops-alerts (Slack)
2. **Wait**: 5 minutes
3. **Notify user**: on-call engineer (email)
4. **Wait**: 10 minutes
5. **Notify channel**: #incidents (Slack)

If the alert is acknowledged at any point, the remaining steps are skipped.

## Attaching Policies to Monitors

Open a monitor's settings and select an escalation policy in the **Alerting** section. A monitor can use either direct notification channels, an escalation policy, or both.

## Pro Features

Escalation loops (repeating the policy until resolution) require YipYap Pro. In the FOSS edition, the policy runs through its steps once. For more information, see [docs.yipyap.run](https://docs.yipyap.run).
