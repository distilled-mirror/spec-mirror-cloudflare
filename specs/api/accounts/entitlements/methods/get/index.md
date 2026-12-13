---
title: "Get account or zone Entitlements"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account or zone Entitlements

Path: API Reference › Accounts › Entitlements

`GET /{account_or_zone}/{account_or_zone_id}/entitlements`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/entitlements`

Returns the list of entitlements (features and their allocations) for a given account or zone. Each entitlement describes a product feature the account or zone is permitted to use and the allocation value (boolean, count, range, enum, or string) that governs its behaviour.

Accepted token permissions (at least one required): `Account Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`entitlements-get-account-entitlements.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`entitlements-get-account-entitlements.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts entitlements get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/entitlements \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript (account)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const entitlementListResponse of client.accounts.entitlements.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(entitlementListResponse.id);
}
```

### TypeScript (zone)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const entitlementListResponse of client.zones.entitlements.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(entitlementListResponse.id);
}
```

### Python (account)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.accounts.entitlements.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Python (zone)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zones.entitlements.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go (account)

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Accounts.Entitlements.List(context.TODO(), accounts.EntitlementListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Go (zone)

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Zones.Entitlements.List(context.TODO(), zones.EntitlementListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of entitlements for the account or zone.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "allocation": {
        "type": "string",
        "value": "default"
      },
      "created_date": "2024-01-01T00:00:00.000000",
      "deleted_date": "",
      "edited_date": "2024-01-01T00:00:01.000000",
      "feature": {
        "feature_set": "deployment",
        "id": 99,
        "key": "deployment.cohort",
        "name": "Deployment Cohort"
      },
      "id": "deployment.cohort"
    },
    {
      "allocation": {
        "type": "range",
        "value": {
          "max": 86400,
          "min": 10
        }
      },
      "created_date": "2021-09-17T21:02:02.000000",
      "deleted_date": "",
      "edited_date": "2021-09-17T21:02:10.000000",
      "feature": {
        "feature_set": "rate_limiting",
        "id": 33,
        "key": "rate_limiting.timeout_bounds",
        "name": "rate_limiting.timeout_bounds"
      },
      "id": "rate_limiting.timeout_bounds"
    }
  ],
  "success": true
}
```

- `errors` (`entitlements-get-account-entitlements.response.200.errors`; array of object, required) — List of errors, empty on success.
  - `code` (`entitlements-get-account-entitlements.response.200.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.200.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.200.messages`; array of object, required) — List of informational messages.
  - `code` (`entitlements-get-account-entitlements.response.200.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.200.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.200.result`; array of object, required) — List of entitlements for the requested object.
  - `allocation` (`entitlements-get-account-entitlements.response.200.result.allocation`; object, required) — Represents the allocation value for an entitlement. The shape of `value` depends on `type`: `bool` uses a boolean, `max_count` uses an integer, `enum_number` uses an array of numbers, `range` uses an object with `min` and `max` integer fields, and `string` uses a string.
    - `type` (`entitlements-get-account-entitlements.response.200.result.allocation.type`; string, required) — Allocation type discriminator.
      - one of `"bool"`, `"max_count"`, `"enum_number"`, `"range"`, `"string"` · example: `"max_count"`
    - `value` (`entitlements-get-account-entitlements.response.200.result.allocation.value`; one of, required) — Contains the allocation value whose concrete type the `type` field determines: bool yields a boolean, max_count yields an integer, enum_number yields an array of numbers, range yields an object with `min` and `max`, and string yields a string.
      - example: `25`
      - one of the following:
        - `boolean`
        - `integer`
        - `string`
        - `array<number>`
        - `object`
          - `max` (`entitlements-get-account-entitlements.response.200.result.allocation.value.5.max`; integer, required)
          - `min` (`entitlements-get-account-entitlements.response.200.result.allocation.value.5.min`; integer, required)
  - `created_date` (`entitlements-get-account-entitlements.response.200.result.created_date`; string, required) — ISO 8601 timestamp (microsecond precision, no timezone offset) when the entitlement was created. Format: `YYYY-MM-DDTHH:MM:SS.ffffff`.
    - example: `"2021-09-17T20:33:36.000000"`
  - `deleted_date` (`entitlements-get-account-entitlements.response.200.result.deleted_date`; string, required) — ISO 8601 timestamp when the entitlement was deleted, or empty string if not deleted.
    - example: `""`
  - `edited_date` (`entitlements-get-account-entitlements.response.200.result.edited_date`; string, required) — ISO 8601 timestamp (microsecond precision, no timezone offset) when the entitlement was last edited.
    - example: `"2021-09-17T20:34:01.000000"`
  - `feature` (`entitlements-get-account-entitlements.response.200.result.feature`; object, required) — Describes a product feature associated with an entitlement.
    - `feature_set` (`entitlements-get-account-entitlements.response.200.result.feature.feature_set`; string, required) — The logical grouping (set) this feature belongs to.
      - example: `"page_rules"`
    - `id` (`entitlements-get-account-entitlements.response.200.result.feature.id`; integer, required) — Numeric identifier of the feature.
      - format: `int64` · example: `1`
    - `key` (`entitlements-get-account-entitlements.response.200.result.feature.key`; string, required) — Unique string key for the feature.
      - example: `"page_rules"`
    - `name` (`entitlements-get-account-entitlements.response.200.result.feature.name`; string, required) — Human-readable name of the feature.
      - example: `"Page Rules"`
  - `id` (`entitlements-get-account-entitlements.response.200.result.id`; string, required) — Entitlement identifier — equal to the feature key.
    - example: `"page_rules"`
- `success` (`entitlements-get-account-entitlements.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 204

Request canceled by the client before the upstream could respond. No response body.

### 400

Bad request — invalid account or zone identifier or object type.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "failed to fetch entitlements: internal server error"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`entitlements-get-account-entitlements.response.400.errors`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.400.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.400.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.400.messages`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.400.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.400.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.400.result`; object, required, nullable) — Always null for error responses.
- `success` (`entitlements-get-account-entitlements.response.400.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 401

Authentication required.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "failed to fetch entitlements: internal server error"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`entitlements-get-account-entitlements.response.401.errors`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.401.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.401.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.401.messages`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.401.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.401.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.401.result`; object, required, nullable) — Always null for error responses.
- `success` (`entitlements-get-account-entitlements.response.401.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 403

Insufficient permissions.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "failed to fetch entitlements: internal server error"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`entitlements-get-account-entitlements.response.403.errors`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.403.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.403.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.403.messages`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.403.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.403.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.403.result`; object, required, nullable) — Always null for error responses.
- `success` (`entitlements-get-account-entitlements.response.403.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 404

account or zone not found or unknown route.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "failed to fetch entitlements: internal server error"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`entitlements-get-account-entitlements.response.404.errors`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.404.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.404.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.404.messages`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.404.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.404.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.404.result`; object, required, nullable) — Always null for error responses.
- `success` (`entitlements-get-account-entitlements.response.404.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 405

HTTP method not allowed.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "failed to fetch entitlements: internal server error"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`entitlements-get-account-entitlements.response.405.errors`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.405.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.405.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.405.messages`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.405.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.405.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.405.result`; object, required, nullable) — Always null for error responses.
- `success` (`entitlements-get-account-entitlements.response.405.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "failed to fetch entitlements: internal server error"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`entitlements-get-account-entitlements.response.500.errors`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.500.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.500.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.500.messages`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.500.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.500.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.500.result`; object, required, nullable) — Always null for error responses.
- `success` (`entitlements-get-account-entitlements.response.500.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 503

Upstream entitlements service unavailable or timed out.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "failed to fetch entitlements: internal server error"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`entitlements-get-account-entitlements.response.503.errors`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.503.errors.code`; integer, required) — Numeric error code.
    - example: `2000`
  - `message` (`entitlements-get-account-entitlements.response.503.errors.message`; string, required) — Human-readable error message.
    - example: `"failed to fetch entitlements: internal server error"`
- `messages` (`entitlements-get-account-entitlements.response.503.messages`; array of object, required)
  - `code` (`entitlements-get-account-entitlements.response.503.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`entitlements-get-account-entitlements.response.503.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`entitlements-get-account-entitlements.response.503.result`; object, required, nullable) — Always null for error responses.
- `success` (`entitlements-get-account-entitlements.response.503.success`; boolean, required) — Always false for error responses.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/entitlements/methods/get/index.md
