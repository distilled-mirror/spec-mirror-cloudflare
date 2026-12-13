---
title: "Create a worker validator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a worker validator

Path: API Reference › Zero Trust › DLP › Validators › Worker

`POST /accounts/{account_id}/dlp/validators/worker`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/validators/worker`

Registers a customer Worker as a validator. An account may own at most 100 validators across
all kinds.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-validators-create-worker-validator.path.account_id`; string, required)

## Request body

_Required._

Attributes of the new validator.

- `name` (`dlp-validators-create-worker-validator.name`; string, required) — A name for this validator, at most 50 characters.
  - example: `"Invoice scorer"`
- `script_tag` (`dlp-validators-create-worker-validator.script_tag`; string, required) — The public script tag of the customer's Worker that scores matches.
  - example: `"0123456789abcdef0123456789abcdef"`
- `default` (`dlp-validators-create-worker-validator.default`; one of, optional)
  - one of the following:
    - `number`
    - `string`: one of `"veto"`

## Example request

```json
{
  "default": 0,
  "name": "Invoice scorer",
  "script_tag": "0123456789abcdef0123456789abcdef"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp validators worker create \
    --name <name> \
    --script-tag <script-tag>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/validators/worker \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Invoice scorer","script_tag":"0123456789abcdef0123456789abcdef"}'
```

## Responses

### 200

Create worker validator response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "default": 0,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "Invoice Validator",
    "referenced_by": {
      "entries": [
        {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "name": "US Social Security Number",
          "type": "custom"
        }
      ],
      "entry_count": 3
    },
    "script_tag": "0123456789abcdef0123456789abcdef",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-validators-create-worker-validator.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-create-worker-validator.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-create-worker-validator.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-validators-create-worker-validator.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-validators-create-worker-validator.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-validators-create-worker-validator.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-validators-create-worker-validator.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-create-worker-validator.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-create-worker-validator.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-validators-create-worker-validator.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-validators-create-worker-validator.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-validators-create-worker-validator.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-validators-create-worker-validator.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-validators-create-worker-validator.response.200.result`; object, optional) — A customer Worker registered as a validator.
  - `created_at` (`dlp-validators-create-worker-validator.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-validators-create-worker-validator.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-validators-create-worker-validator.response.200.result.name`; string, required) — A name for this validator, at most 50 characters.
    - example: `"Invoice Validator"`
  - `referenced_by` (`dlp-validators-create-worker-validator.response.200.result.referenced_by`; object, required) — What currently uses a validator. Deleting a validator that is still in use returns `409`, so check this first. Read-only. A validator is attached or detached by updating the detection entry that uses it, not by writing this back.
    - `entries` (`dlp-validators-create-worker-validator.response.200.result.referenced_by.entries`; array of object, required) — The detection entries using this validator, ordered by name.
      - `id` (`dlp-validators-create-worker-validator.response.200.result.referenced_by.entries.id`; string, required)
        - format: `uuid`
      - `name` (`dlp-validators-create-worker-validator.response.200.result.referenced_by.entries.name`; string, required)
        - example: `"US Social Security Number"`
      - `type` (`dlp-validators-create-worker-validator.response.200.result.referenced_by.entries.type`; string, required) — The type of a detection entry.
        - one of `"custom"`, `"custom_prompt_topic"`, `"predefined"`, `"integration"`, `"exact_data"`, `"document_fingerprint"`, `"word_list"`
    - `entry_count` (`dlp-validators-create-worker-validator.response.200.result.referenced_by.entry_count`; integer, required) — Number of detection entries this validator is attached to.
      - format: `int32` · minimum: `0` · example: `3`
  - `script_tag` (`dlp-validators-create-worker-validator.response.200.result.script_tag`; string, required) — The public script tag of the customer's Worker that scores matches.
    - example: `"0123456789abcdef0123456789abcdef"`
  - `updated_at` (`dlp-validators-create-worker-validator.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `default` (`dlp-validators-create-worker-validator.response.200.result.default`; one of, optional)
    - one of the following:
      - `number`
      - `string`: one of `"veto"`

### 4XX

Create worker validator failure response.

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

- `errors` (`dlp-validators-create-worker-validator.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-validators-create-worker-validator.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-validators-create-worker-validator.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-validators-create-worker-validator.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/validators/worker/methods/create/index.md
