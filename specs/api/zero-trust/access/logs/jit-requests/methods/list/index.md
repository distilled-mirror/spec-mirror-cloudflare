---
title: "List Access JIT request logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Access JIT request logs

Path: API Reference › Zero Trust › Access › Logs › JIT Requests

`GET /accounts/{account_id}/access/logs/jit_requests`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/logs/jit_requests`

Lists account-wide Access JIT request logs reconstructed from request lifecycle events.

Accepted token permissions (at least one required): `Access: Audit Logs Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-jit-request-logs-list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`access-jit-request-logs-list.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-jit-request-logs-list.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `25`
- `status` (`access-jit-request-logs-list.query.status`; string, optional) — JIT request status. `SPENT` is deprecated and interpreted as `APPROVED`.
  - one of `"PENDING"`, `"APPROVED"`, `"DENIED"`, `"CANCELED"`, `"SPENT"`
- `search` (`access-jit-request-logs-list.query.search`; string, optional) — Case-insensitive search over request ID, requester email, application audience, and application hostname.
- `since` (`access-jit-request-logs-list.query.since`; string, optional) — The earliest request timestamp to query. Defaults to 366 days before the current time.
  - format: `date-time`
- `until` (`access-jit-request-logs-list.query.until`; string, optional) — The latest request timestamp to query. Defaults to the current time.
  - format: `date-time`

## Code samples

### cf CLI

```cf
cf zero-trust access logs jit-requests list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/logs/jit_requests \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const jitRequestListResponse of client.zeroTrust.access.logs.jitRequests.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(jitRequestListResponse.knock_request_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.logs.jit_requests.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.knock_request_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Logs.JitRequests.List(context.TODO(), zero_trust.AccessLogJitRequestListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Access JIT request logs response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "app_aud": "string",
      "app_hostname": "string",
      "approvals_received": 0,
      "approver_emails": [
        "user@example.com"
      ],
      "created_at": "2014-01-01T05:20:00.12345Z",
      "expires_at": "2014-01-01T05:20:00.12345Z",
      "knock_request_id": "string",
      "purpose_justification": "string",
      "requester_email": "user@example.com",
      "status": "PENDING"
    }
  ]
}
```

- `errors` (`access-jit-request-logs-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-jit-request-logs-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-jit-request-logs-list.response.200.errors.message`; string, required)
  - `documentation_url` (`access-jit-request-logs-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-jit-request-logs-list.response.200.errors.source`; object, optional)
    - `pointer` (`access-jit-request-logs-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-jit-request-logs-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-jit-request-logs-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-jit-request-logs-list.response.200.messages.message`; string, required)
  - `documentation_url` (`access-jit-request-logs-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-jit-request-logs-list.response.200.messages.source`; object, optional)
    - `pointer` (`access-jit-request-logs-list.response.200.messages.source.pointer`; string, optional)
- `success` (`access-jit-request-logs-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-jit-request-logs-list.response.200.result_info`; object, optional)
  - `count` (`access-jit-request-logs-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-jit-request-logs-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-jit-request-logs-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-jit-request-logs-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-jit-request-logs-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-jit-request-logs-list.response.200.result`; array of object, optional)
  - `app_aud` (`access-jit-request-logs-list.response.200.result.app_aud`; string, optional) — Audience of the Access application.
  - `app_hostname` (`access-jit-request-logs-list.response.200.result.app_hostname`; string, optional)
  - `approvals_received` (`access-jit-request-logs-list.response.200.result.approvals_received`; integer, optional) — Number of unique actors who approved the request.
  - `approver_emails` (`access-jit-request-logs-list.response.200.result.approver_emails`; array of string, optional) — Unique actors who approved the request.
    - format: `email`
  - `created_at` (`access-jit-request-logs-list.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `expires_at` (`access-jit-request-logs-list.response.200.result.expires_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `knock_request_id` (`access-jit-request-logs-list.response.200.result.knock_request_id`; string, optional) — Unique identifier for the JIT request.
  - `purpose_justification` (`access-jit-request-logs-list.response.200.result.purpose_justification`; string, optional)
  - `requester_email` (`access-jit-request-logs-list.response.200.result.requester_email`; string, optional)
    - format: `email`
  - `status` (`access-jit-request-logs-list.response.200.result.status`; string, optional) — JIT request status. `SPENT` is deprecated and interpreted as `APPROVED`.
    - one of `"PENDING"`, `"APPROVED"`, `"DENIED"`, `"CANCELED"`, `"SPENT"`

### 4XX

Access JIT request logs response failure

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

- `errors` (`access-jit-request-logs-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-jit-request-logs-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-jit-request-logs-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-jit-request-logs-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/logs/jit-requests/methods/list/index.md
