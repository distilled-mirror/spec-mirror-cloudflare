---
title: "Delete a worker validator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a worker validator

Path: API Reference › Zero Trust › DLP › Validators › Worker

`DELETE /accounts/{account_id}/dlp/validators/worker/{validator_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/validators/worker/{validator_id}`

Deletes a `worker` validator. Fails with `409` while any detection entry is still attached to
it; detach it from those entries first.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-validators-delete-worker-validator.path.account_id`; string, required)
- `validator_id` (`dlp-validators-delete-worker-validator.path.validator_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp validators worker delete <validator-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/validators/worker/$VALIDATOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete worker validator response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-validators-delete-worker-validator.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-delete-worker-validator.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-delete-worker-validator.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-validators-delete-worker-validator.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-validators-delete-worker-validator.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-validators-delete-worker-validator.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-validators-delete-worker-validator.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-delete-worker-validator.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-delete-worker-validator.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-validators-delete-worker-validator.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-validators-delete-worker-validator.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-validators-delete-worker-validator.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-validators-delete-worker-validator.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-validators-delete-worker-validator.response.200.result`; object, optional, nullable)

### 4XX

Delete worker validator failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`dlp-validators-delete-worker-validator.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-validators-delete-worker-validator.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-validators-delete-worker-validator.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-validators-delete-worker-validator.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/validators/worker/methods/delete/index.md
