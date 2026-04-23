# Monitor Groups

Monitor groups let you organise related monitors into logical collections and see a single rolled-up status for the group.

## Creating a group

A monitor group has:

| Property | Description |
|---|---|
| Name | A label for the group, e.g. "Payment Stack", "EU Region". |
| Description | Optional free-text description. |
| Monitors | The set of monitors that belong to this group. |

A monitor can belong to more than one group.

## Status rollup

Each group displays a rolled-up status derived from its member monitors:

- **Up**: every monitor in the group is Up.
- **Degraded**: at least one monitor is Degraded, and none are Down.
- **Down**: at least one monitor is Down.

If any monitor has a [[Custom State|Custom-States]], the rollup uses the highest-severity state present among the group's members. Severity ordering: `down` > `degraded` > `up`.

The group status updates automatically whenever a member monitor changes state.

## Filtering and display

- The monitor list can be filtered by group, showing only the monitors in a selected group.
- The dashboard shows groups with their rolled-up status, giving a quick overview of subsystem health.
- Groups combine with label filters for more precise views.

## API

Monitor groups can be managed through the REST API. See [[API Keys|API-Keys]] for authentication.

### Endpoints

- `GET    /api/v1/monitor-groups` lists all groups.
- `POST   /api/v1/monitor-groups` creates a new group.
- `GET    /api/v1/monitor-groups/{id}` returns a single group with its rolled-up status.
- `PUT    /api/v1/monitor-groups/{id}` updates a group (name, description, member list).
- `DELETE /api/v1/monitor-groups/{id}` deletes a group. Member monitors are not deleted.
- `GET    /api/v1/monitor-groups/{id}/monitors` lists the monitors in a group.
