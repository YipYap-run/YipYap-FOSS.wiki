# Maintenance Windows

Maintenance windows suppress alerts during planned downtime. While a window is active, monitors continue to run and record results, but alerts are not fired and running escalations are paused.

## Creating a window

1. Go to **Settings > Maintenance Windows**.
2. Click **New Window**.
3. Set a name, start time, and end time.
4. Select the monitors that should be affected.
5. Optionally set a recurrence pattern.

## Behaviour

- Monitors keep running and checking during the window; results are recorded normally.
- Alerts that would fire during the window are suppressed.
- When the window ends, if a monitor is still in a failing state, a new alert is created.
- Maintenance status is visible on the dashboard and via the API.

## Recurrence

| Type | Description |
|---|---|
| `none` | Single occurrence at the given start time. |
| `daily` | Repeats every day at the same time-of-day for the same duration. |
| `weekly` | Repeats on the selected days of the week (e.g. Mon, Wed, Fri). Provide `days_of_week` as integers 0-6 (Sun-Sat). |
| `monthly` | Repeats on the selected day of the month (e.g. the 15th). Provide `day_of_month`. |

A recurring window can optionally end on a specific date (`recurrence_end_at`). If omitted, the window recurs indefinitely until deleted.

## Example

To silence alerts for a database server every Sunday from 02:00 to 04:00 UTC:

1. Create a new maintenance window.
2. Name: "DB weekly maintenance".
3. Start: Sunday 02:00 UTC.
4. End: Sunday 04:00 UTC.
5. Recurrence: `weekly`, `days_of_week: [0]`.
6. Select the database monitor(s).

## Tips

- Create maintenance windows **before** starting work. Otherwise the first 5-10 minutes generate noise.
- Use descriptive names so on-call engineers know why alerts are suppressed.
- Review active windows on the dashboard if you suspect an alert was silenced.
- Maintenance windows pause in-flight escalation policies for the affected monitor; resolution notifications still fire when the monitor recovers on its own.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
