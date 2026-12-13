---
title: "List PhishGuard reports"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List PhishGuard reports

Path: API Reference › Email Security › Phishguard › Reports

`GET /accounts/{account_id}/email-security/phishguard/reports`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/phishguard/reports`

Retrieves PhishGuard security alert reports for a specified date range. Reports include detected threats, dispositions, and contextual information. Use for security monitoring and threat analysis.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_phishguard_reports.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `start` (`email_security_get_phishguard_reports.query.start`; string, optional) — Start of the time range (RFC3339). Takes precedence over from_date.
  - format: `date-time` · example: `"2020-08-01T00:00:00Z"`
- `end` (`email_security_get_phishguard_reports.query.end`; string, optional) — End of the time range (RFC3339). Takes precedence over to_date.
  - format: `date-time` · example: `"2020-09-01T00:00:00Z"`
- `from_date` (`email_security_get_phishguard_reports.query.from_date`; string, optional, deprecated) — Deprecated, use `start` instead. Start date in YYYY-MM-DD format.
  - format: `date` · example: `"2020-08-01T00:00:00Z"`
- `to_date` (`email_security_get_phishguard_reports.query.to_date`; string, optional, deprecated) — Deprecated, use `end` instead. End date in YYYY-MM-DD format.
  - format: `date` · example: `"2020-09-01T00:00:00Z"`
- `page` (`email_security_get_phishguard_reports.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_get_phishguard_reports.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf email-security phishguard reports list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/phishguard/reports \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const reportListResponse of client.emailSecurity.phishguard.reports.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(reportListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.phishguard.reports.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailSecurity.Phishguard.Reports.List(context.TODO(), email_security.PhishguardReportListParams{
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

List of PhishGuard reports.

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
    "total_count": 2000
  },
  "result": [
    {
      "content": "string",
      "created_at": "2019-08-24T14:15:22Z",
      "disposition": "MALICIOUS",
      "fields": {
        "from": "string",
        "occurred_at": "2019-08-24T14:15:22Z",
        "postfix_id": "string",
        "to": [
          "string"
        ],
        "ts": "2019-08-24T14:15:22Z"
      },
      "id": 0,
      "priority": "string",
      "tags": [
        {
          "category": "string",
          "value": "string"
        }
      ],
      "title": "string",
      "ts": "2019-08-24T14:15:22Z",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

- `errors` (`email_security_get_phishguard_reports.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_phishguard_reports.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_phishguard_reports.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_phishguard_reports.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_phishguard_reports.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_phishguard_reports.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_phishguard_reports.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_phishguard_reports.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_phishguard_reports.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_phishguard_reports.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_phishguard_reports.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_phishguard_reports.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_phishguard_reports.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_phishguard_reports.response.200.result`; array of object, required)
  - `content` (`email_security_get_phishguard_reports.response.200.result.content`; string, required)
  - `disposition` (`email_security_get_phishguard_reports.response.200.result.disposition`; string, required) — The verdict Email Security assigns to a message.
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `fields` (`email_security_get_phishguard_reports.response.200.result.fields`; object, required)
    - `to` (`email_security_get_phishguard_reports.response.200.result.fields.to`; array of string, required)
    - `from` (`email_security_get_phishguard_reports.response.200.result.fields.from`; string, optional, nullable)
    - `occurred_at` (`email_security_get_phishguard_reports.response.200.result.fields.occurred_at`; string, optional)
      - format: `date-time`
    - `postfix_id` (`email_security_get_phishguard_reports.response.200.result.fields.postfix_id`; string, optional, nullable)
    - `ts` (`email_security_get_phishguard_reports.response.200.result.fields.ts`; string, optional, deprecated) — Deprecated, use `occurred_at` instead.
      - format: `date-time`
  - `id` (`email_security_get_phishguard_reports.response.200.result.id`; integer, required)
  - `priority` (`email_security_get_phishguard_reports.response.200.result.priority`; string, required)
  - `title` (`email_security_get_phishguard_reports.response.200.result.title`; string, required)
  - `created_at` (`email_security_get_phishguard_reports.response.200.result.created_at`; string, optional, nullable)
    - format: `date-time`
  - `tags` (`email_security_get_phishguard_reports.response.200.result.tags`; array of object, optional, nullable)
    - `category` (`email_security_get_phishguard_reports.response.200.result.tags.category`; string, required)
    - `value` (`email_security_get_phishguard_reports.response.200.result.tags.value`; string, required)
  - `ts` (`email_security_get_phishguard_reports.response.200.result.ts`; string, optional, deprecated) — Deprecated, use `created_at` instead.
    - format: `date-time`
  - `updated_at` (`email_security_get_phishguard_reports.response.200.result.updated_at`; string, optional, nullable)
    - format: `date-time`
- `result_info` (`email_security_get_phishguard_reports.response.200.result_info`; object, optional)
  - `count` (`email_security_get_phishguard_reports.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_get_phishguard_reports.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_get_phishguard_reports.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_get_phishguard_reports.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Client error.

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

- `errors` (`email_security_get_phishguard_reports.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_phishguard_reports.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_phishguard_reports.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_phishguard_reports.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/phishguard/reports/methods/list/index.md
