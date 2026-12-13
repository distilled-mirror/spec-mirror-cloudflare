---
title: "List relays"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List relays

Path: API Reference › Realtime › Moq › Relays

`GET /accounts/{account_id}/moq/relays`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/moq/relays`

Lists all MoQ relays for the account. Returns only metadata.
Config, status, and tokens are omitted.

Results are cursor-paginated (keyset on the `created` timestamp).
Use `created_before` / `created_after` with the `created` value of the
first/last item in a page to fetch the adjacent page. `result_info`
reports the page `count` and the `total` matching the cursor filters.

Accepted token permissions (at least one required): `MoQ Write`, `MoQ Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`moq-relays-list.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `created_before` (`moq-relays-list.query.created_before`; string, optional) — Cursor for pagination. Returns relays created strictly before this RFC 3339 timestamp (typically the `created` value of the first item on the current page, to fetch the previous page).
  - format: `date-time` · example: `"2026-03-27T15:00:00Z"`
- `created_after` (`moq-relays-list.query.created_after`; string, optional) — Cursor for pagination. Returns relays created strictly after this RFC 3339 timestamp (typically the `created` value of the last item on the current page, to fetch the next page).
  - format: `date-time` · example: `"2026-03-27T15:00:00Z"`
- `per_page` (`moq-relays-list.query.per_page`; integer, optional) — Maximum number of relays to return per page. Values above the maximum are clamped to it rather than rejected.
  - maximum: `1000` · minimum: `1` · default: `1000` · example: `50`
- `asc` (`moq-relays-list.query.asc`; boolean, optional) — Sort order by `created`. When true, results are returned oldest-first (ascending); otherwise newest-first (descending, the default).
  - default: `false`

## Code samples

### cf CLI

```cf
cf realtime moq relays list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/moq/relays \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const relayListResponse of client.moq.relays.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(relayListResponse.uid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.moq.relays.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.uid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/moq"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.MoQ.Relays.List(context.TODO(), moq.RelayListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_moq_relay" "example_moq_relay" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  relay_id = "a1b2c3d4e5f67890a1b2c3d4e5f67890"
}

data "cloudflare_moq_relays" "example_moq_relays" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  created_after = "2026-03-27T15:00:00Z"
  created_before = "2026-03-27T15:00:00Z"
}
```

## Responses

### 200

Relay list retrieved successfully.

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
  "success": true,
  "result": [
    {
      "created": "2019-08-24T14:15:22Z",
      "modified": "2019-08-24T14:15:22Z",
      "name": "string",
      "uid": "a1b2c3d4e5f67890a1b2c3d4e5f67890"
    }
  ],
  "result_info": {
    "count": 0,
    "total": 0
  }
}
```

- `errors` (`moq-relays-list.response.200.errors`; array of object, required)
  - `code` (`moq-relays-list.response.200.errors.code`; integer, optional)
  - `message` (`moq-relays-list.response.200.errors.message`; string, optional)
- `messages` (`moq-relays-list.response.200.messages`; array of object, required)
  - `code` (`moq-relays-list.response.200.messages.code`; integer, optional)
  - `message` (`moq-relays-list.response.200.messages.message`; string, optional)
- `success` (`moq-relays-list.response.200.success`; boolean, required)
  - example: `true`
- `result` (`moq-relays-list.response.200.result`; array of object, optional)
  - `created` (`moq-relays-list.response.200.result.created`; string, required)
    - format: `date-time`
  - `modified` (`moq-relays-list.response.200.result.modified`; string, required)
    - format: `date-time`
  - `name` (`moq-relays-list.response.200.result.name`; string, required)
  - `uid` (`moq-relays-list.response.200.result.uid`; string, required)
    - example: `"a1b2c3d4e5f67890a1b2c3d4e5f67890"`
- `result_info` (`moq-relays-list.response.200.result_info`; object, optional)
  - `count` (`moq-relays-list.response.200.result_info.count`; integer, optional)
  - `total` (`moq-relays-list.response.200.result_info.total`; integer, optional)

### 400

Error 10005: Invalid cursor, pagination, or sort parameter.

#### Example

```json
{
  "errors": [
    {
      "code": 21007,
      "message": "A MoQ relay with this ID was not found."
    }
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": false
}
```

- `errors` (`moq-relays-list.response.400.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-list.response.400.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-list.response.400.errors.message`; string, required)
- `messages` (`moq-relays-list.response.400.messages`; array of object, required)
- `success` (`moq-relays-list.response.400.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-list.response.400.result`; object, optional, nullable)

### 500

Error 21006: Unexpected server error.

#### Example

```json
{
  "errors": [
    {
      "code": 21007,
      "message": "A MoQ relay with this ID was not found."
    }
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": false
}
```

- `errors` (`moq-relays-list.response.500.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-list.response.500.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-list.response.500.errors.message`; string, required)
- `messages` (`moq-relays-list.response.500.messages`; array of object, required)
- `success` (`moq-relays-list.response.500.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-list.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/realtime/moq/relays/methods/list/index.md
