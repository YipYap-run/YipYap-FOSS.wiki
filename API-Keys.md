# API Keys

API keys provide programmatic access to the YipYap REST API for automation, integrations, and scripting.

## Creating a key

1. Go to **Settings > API Keys**.
2. Click **New API Key**.
3. Enter a descriptive name, e.g. "CI/CD pipeline" or "Terraform".
4. Select the desired scopes.
5. Click **Create**.
6. Copy the key immediately. It is shown only once.

All keys have the prefix `yy_` followed by random hex. Lose the plaintext and you must rotate the key.

## Scopes

| Scope | Permissions |
|---|---|
| `monitors:read` | List and view monitors and their current status and history. |
| `monitors:write` | Create, update, and delete monitors. |
| `checks:write` | Submit check results and events, including via the [[Events API|Events-API]]. |

Scopes stack; grant only the narrowest set each integration needs.

## Using a key

Include the key in the `Authorization` header as a bearer token:

```bash
curl -H "Authorization: Bearer yy_your_api_key_here" \
  https://your-yipyap-instance/api/v1/monitors
```

API-key tokens are honoured anywhere the normal session JWT would be, subject to their scopes.

## Example: list all monitors

```bash
curl -s -H "Authorization: Bearer yy_abc123..." \
  http://localhost:8080/api/v1/monitors | jq .
```

## Example: submit a check result

```bash
curl -X POST http://localhost:8080/api/v1/monitors/$MONITOR_ID/checks \
  -H "Authorization: Bearer yy_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"status": "up", "latency_ms": 120}'
```

## Security

- Treat API keys like passwords. Never commit them to version control.
- Use the narrowest scope necessary for each integration.
- Rotate keys periodically; revoke unused ones from **Settings > API Keys**.
- API keys execute with the org scope of the user who created them.
- If the `YIPYAP_API_KEY_SECRET` environment variable is set, API keys are signed with that secret rather than `YIPYAP_JWT_SECRET`. Rotating it invalidates all issued keys immediately.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
