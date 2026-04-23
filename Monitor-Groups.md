# Monitor Groups

Monitor groups let you organise related monitors into logical collections and see a single rolled-up status for the group.

## Creating a Group

A monitor group has:

| Property | Description |
|----------|-------------|
| **Name** | A label for the group (e.g. "Payment Stack", "EU Region") |
| **Description** | Optional free-text description |
| **Monitors** | The set of monitors that belong to this group |

A monitor can belong to more than one group.

## Status Rollup

Each group displays a rolled-up status derived from its member monitors:

- **Up**: All monitors in the group are Up.
- **Degraded**: At least one monitor is Degraded, but none are Down.
- **Down**: At least one monitor is Down.

If any monitor has a custom state (see [[Custom States|Custom-States]]), the rollup uses the highest severity state present among the group's members.

The group status updates automatically whenever a member monitor changes state.

## Filtering and Display

- The monitor list can be filtered by group, showing only the monitors in a selected group.
- The dashboard shows groups with their rolled-up status, giving you a quick overview of subsystem health.
- Groups can be combined with tag filters for more precise views.

## API

Monitor groups can be managed through the REST API. See the [[Events API|Events-API]] page for general API conventions.

### Endpoints

- `GET /api/v1/monitor-groups` lists all groups.
- `POST /api/v1/monitor-groups` creates a new group.
- `GET /api/v1/monitor-groups/{id}` returns a single group with its rolled-up status.
- `PUT /api/v1/monitor-groups/{id}` updates a group (name, description, member list).
- `DELETE /api/v1/monitor-groups/{id}` deletes a group. Member monitors are not deleted.
- `GET /api/v1/monitor-groups/{id}/monitors` lists the monitors in a group.
