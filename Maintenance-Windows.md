# Maintenance Windows

Maintenance windows let you suppress alerts during planned downtime. While a window is active, monitors continue to run but notifications are silenced.

## Creating a Window

1. Go to **Settings > Maintenance Windows**
2. Click **New Window**
3. Set a name, start time, and end time
4. Select the monitors that should be affected

## Behavior

- Monitors keep running during the window and record check results as normal
- Alerts that would fire during the window are suppressed
- When the window ends, if a monitor is still in a failing state, a new alert is created
- Maintenance status is visible on the dashboard and status page

## Recurring Windows

You can create recurring maintenance windows for regular maintenance schedules (e.g. weekly patching). Set the recurrence pattern when creating the window:

- Daily
- Weekly (select days)
- Monthly (select day of month)

## Example

To silence alerts for a database server every Sunday from 02:00 to 04:00 UTC:

1. Create a new maintenance window
2. Name: "DB weekly maintenance"
3. Start: Sunday 02:00 UTC
4. End: Sunday 04:00 UTC
5. Recurrence: Weekly, Sunday
6. Select the database monitor(s)

## Tips

- Create maintenance windows before you begin work to avoid unnecessary alerts
- Use descriptive names so the team knows why alerts are suppressed
- Review active windows on the dashboard if you suspect an alert was silenced

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
