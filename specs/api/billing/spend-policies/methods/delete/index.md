---
title: "Delete Spend Policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Spend Policy

Path: API Reference › Billing › Spend Policies

`DELETE /accounts/{account_id}/billing/spend-policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/spend-policies/{policy_id}`

Soft-deletes the spend policy. The policy is disabled and no longer appears in list, get or audit responses. The `If-Match` header must equal the policy's current `version`.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`spend-policies-delete.path.account_id`; string, required) — Identifies the Cloudflare account (account tag).
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`spend-policies-delete.path.policy_id`; string, required) — Identifies the spend policy.
  - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`

## Header parameters

- `If-Match` (`spend-policies-delete.header.If-Match`; string, required) — The policy `version` the change is based on, as returned in `ETag`. Quoted (`"3"`) and bare (`3`) values are both accepted. Weak ETags (`W/"3"`) and `*` are not.
  - pattern: `^"?[1-9][0-9]*"?$` · example: `"\"3\""`

## Code samples

### cf CLI

```cf
cf billing spend-policies delete <policy-id> \
    --if-match <if-match>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/spend-policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "If-Match: $IF_MATCH"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const spendPolicy = await client.billing.spendPolicies.delete(
  '6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', 'If-Match': '"3"' },
);

console.log(spendPolicy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
spend_policy = client.billing.spend_policies.delete(
    policy_id="6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    if_match="\"3\"",
)
print(spend_policy.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/billing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  spendPolicy, err := client.Billing.SpendPolicies.Delete(
    context.TODO(),
    "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
    billing.SpendPolicyDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      IfMatch: cloudflare.F(`"3"`),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", spendPolicy.ID)
}

```

## Responses

### 200

The spend policy was deleted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"
  }
}
```

- `errors` (`spend-policies-delete.response.200.errors`; array of object, required) — Always empty on success.
  - example: `[]`
  - `message` (`spend-policies-delete.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.200.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `success` (`spend-policies-delete.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spend-policies-delete.response.200.result`; object, required)
  - `id` (`spend-policies-delete.response.200.result.id`; string, required) — The unique identifier of the spend policy.
    - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`

### 400

The request was malformed. Code `1004`: the account ID is invalid.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.400.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.400.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.400.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.400.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.400.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.400.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.400.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.400.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 401

Code `1000`. The caller could not be authenticated.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.401.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.401.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.401.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.401.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.401.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.401.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.401.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.401.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 403

Code `1002`. The caller lacks the required permission (`#billing:read` for reads, `#billing:edit` for writes), or the account in the path does not match the authenticated account.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.403.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.403.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.403.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.403.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.403.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.403.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.403.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 404

Code `1003`. Returned when the policy does not exist or was deleted, and also when the account is not allowlisted. The two cases return the same body.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.404.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.404.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.404.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.404.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.404.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.404.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.404.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.404.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 412

Code `1008`. `If-Match` does not match the policy's current `version`. Fetch the policy again and retry with the new version.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.412.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.412.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.412.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.412.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.412.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.412.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.412.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.412.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 428

Code `1007`. The `If-Match` header is missing or does not hold a positive integer version.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.428.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.428.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.428.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.428.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.428.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.428.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.428.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.428.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 500

Code `1010`. An unexpected server error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.500.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.500.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.500.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.500.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.500.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.500.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.500.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.500.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 503

Code `1001`. The service could not load the gateway signing keys. Retry later.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-delete.response.503.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-delete.response.503.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.503.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-delete.response.503.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-delete.response.503.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-delete.response.503.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-delete.response.503.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-delete.response.503.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/spend-policies/methods/delete/index.md
