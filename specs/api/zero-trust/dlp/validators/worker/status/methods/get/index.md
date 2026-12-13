---
title: "Get a worker validator status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a worker validator status

Path: API Reference › Zero Trust › DLP › Validators › Worker › Status

`GET /accounts/{account_id}/dlp/validators/worker/{validator_id}/status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/validators/worker/{validator_id}/status`

Reports whether the validator's Worker can be used. Returns `worker_not_found` if the Worker
cannot be found, and `worker_error` if the Worker does not have a valid validation entrypoint
or is returning incorrect responses.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-validators-get-worker-validator-status.path.account_id`; string, required)
- `validator_id` (`dlp-validators-get-worker-validator-status.path.validator_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp validators worker status get <validator-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/validators/worker/$VALIDATOR_ID/status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Worker validator status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "status": "worker_not_found"
  }
}
```

- `errors` (`dlp-validators-get-worker-validator-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-get-worker-validator-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-get-worker-validator-status.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-validators-get-worker-validator-status.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-validators-get-worker-validator-status.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-validators-get-worker-validator-status.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-validators-get-worker-validator-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-get-worker-validator-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-get-worker-validator-status.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-validators-get-worker-validator-status.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-validators-get-worker-validator-status.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-validators-get-worker-validator-status.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-validators-get-worker-validator-status.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-validators-get-worker-validator-status.response.200.result`; object, optional)
  - `status` (`dlp-validators-get-worker-validator-status.response.200.result.status`; string, required)
    - one of `"worker_not_found"`, `"worker_error"`, `"configured"`, `"active"`

### 4XX

Worker validator status failure response.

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

- `errors` (`dlp-validators-get-worker-validator-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-validators-get-worker-validator-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-validators-get-worker-validator-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-validators-get-worker-validator-status.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/validators/worker/status/methods/get/index.md
