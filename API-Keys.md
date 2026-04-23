# API Keys

API keys allow programmatic access to the YipYap API for automation, integrations, and scripting.

## Creating a Key

1. Go to **Settings > API Keys**
2. Click **New API Key**
3. Enter a descriptive name (e.g. "CI/CD pipeline", "Terraform")
4. Select the desired scopes
5. Click **Create**
6. Copy the key immediately. It will not be shown again.

## Key Scopes

| Scope | Permissions |
|-------|-------------|
| `monitors:read` | List and view monitors and their status |
| `monitors:write` | Create, update, and delete monitors |
| `notifications:read` | List notification channels |
| `notifications:write` | Create, update, and delete notification channels |
| `events:write` | Submit events via the [[Events API|Events-API]] |

## Using API Keys

Include the key in the `Authorization` header:

```bash
curl -H "Authorization: Bearer yy_your_api_key_here" \
  https://your-yipyap-instance/api/v1/monitors
```

## Example: List All Monitors

```bash
curl -s -H "Authorization: Bearer yy_abc123" \
  http://localhost:8080/api/v1/monitors | jq .
```

## Security Notes

- Store keys securely. Treat them like passwords.
- Use the narrowest scope necessary for each integration.
- Rotate keys periodically and revoke unused ones.
- API keys inherit the permissions of the user who created them.

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
