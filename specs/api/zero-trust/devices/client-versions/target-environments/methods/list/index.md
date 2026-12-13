---
title: "List available target environments"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List available target environments

Path: API Reference › Zero Trust › Devices › Client Versions › Target Environments

`GET /accounts/{account_id}/devices/client-versions/target-environments`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/client-versions/target-environments`

Retrieves a list of all available target environments with their display names. This endpoint is in Beta.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-client-target-environments.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust devices client-versions target-environments list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/client-versions/target-environments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List target environments response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": [
    {
      "display_name": "Windows",
      "target_environment": "windows"
    }
  ],
  "success": true
}
```

- `errors` (`list-client-target-environments.response.200.errors`; array of object, required)
  - `code` (`list-client-target-environments.response.200.errors.code`; integer, required)
  - `message` (`list-client-target-environments.response.200.errors.message`; string, required)
- `messages` (`list-client-target-environments.response.200.messages`; array of object, required)
  - `code` (`list-client-target-environments.response.200.messages.code`; integer, required)
  - `message` (`list-client-target-environments.response.200.messages.message`; string, required)
- `result` (`list-client-target-environments.response.200.result`; array of object, required)
  - `display_name` (`list-client-target-environments.response.200.result.display_name`; string, required) — A human-readable name for the target environment.
    - example: `"Windows"`
  - `target_environment` (`list-client-target-environments.response.200.result.target_environment`; string, required) — The target environment identifier.
    - example: `"windows"`
- `success` (`list-client-target-environments.response.200.success`; boolean, required) — Indicates whether the API call was successful.

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`list-client-target-environments.response.4XX.errors`; array of object, required)
  - `code` (`list-client-target-environments.response.4XX.errors.code`; integer, required)
  - `message` (`list-client-target-environments.response.4XX.errors.message`; string, required)
- `messages` (`list-client-target-environments.response.4XX.messages`; array of object, required)
  - `code` (`list-client-target-environments.response.4XX.messages.code`; integer, required)
  - `message` (`list-client-target-environments.response.4XX.messages.message`; string, required)
- `result` (`list-client-target-environments.response.4XX.result`; object, required, nullable)
- `success` (`list-client-target-environments.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/client-versions/target-environments/methods/list/index.md
