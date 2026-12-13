---
title: "Generate an uninstall protection override code"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate an uninstall protection override code

Path: API Reference › Zero Trust › Devices › Override Codes

`POST /accounts/{account_id}/devices/override_codes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/override_codes`

Generates an account-wide or device-specific uninstall protection override code.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`create-override-code.path.account_id`; string, required)

## Request body

_Required._

- `duration_hours` (`create-override-code.duration_hours`; integer, required) — Number of hours for which the override code should remain valid.
  - maximum: `24` · minimum: `1`
- `scope` (`create-override-code.scope`; string, required) — Whether the code applies to every device in the account or one physical device.
  - one of `"account"`, `"device"`
- `type` (`create-override-code.type`; string, required) — The feature that the override code applies to.
  - one of `"uninstall_protection"`
- `device_id` (`create-override-code.device_id`; string, optional) — Physical device ID. Required when scope is device and forbidden when scope is account.
  - format: `uuid`

## Example request

```json
{
  "device_id": "3bafab7b-4400-4bcf-8e6e-09f954699940",
  "duration_hours": 1,
  "scope": "account",
  "type": "uninstall_protection"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices override-codes create \
    --duration-hours <duration-hours> \
    --scope <scope> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/override_codes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"duration_hours":0,"scope":"account","type":"uninstall_protection"}'
```

## Responses

### 200

Override code response.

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
  "result": {
    "code": "string"
  },
  "success": true
}
```

- `errors` (`create-override-code.response.200.errors`; array of object, required)
  - `code` (`create-override-code.response.200.errors.code`; integer, required)
  - `message` (`create-override-code.response.200.errors.message`; string, required)
- `messages` (`create-override-code.response.200.messages`; array of object, required)
  - `code` (`create-override-code.response.200.messages.code`; integer, required)
  - `message` (`create-override-code.response.200.messages.message`; string, required)
- `result` (`create-override-code.response.200.result`; object, required)
  - `code` (`create-override-code.response.200.result.code`; string, required) — Uninstall protection override code.
- `success` (`create-override-code.response.200.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`create-override-code.response.4XX.errors`; array of object, required)
  - `code` (`create-override-code.response.4XX.errors.code`; integer, required)
  - `message` (`create-override-code.response.4XX.errors.message`; string, required)
- `messages` (`create-override-code.response.4XX.messages`; array of object, required)
  - `code` (`create-override-code.response.4XX.messages.code`; integer, required)
  - `message` (`create-override-code.response.4XX.messages.message`; string, required)
- `result` (`create-override-code.response.4XX.result`; object, required, nullable)
- `success` (`create-override-code.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/override-codes/methods/create/index.md
