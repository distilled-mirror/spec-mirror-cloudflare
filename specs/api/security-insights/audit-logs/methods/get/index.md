---
title: "Retrieves Issue Audit Log"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Issue Audit Log

Path: API Reference › Security Insights › Audit Logs

`GET /{account_or_zone}/{account_or_zone_id}/security-center/insights/{issue_id}/audit-log`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/security-center/insights/{issue_id}/audit-log`

Lists audit log entries for a specific Security Center insight, showing changes to its status and classification over time.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`get-security-center-issue-audit-log.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`get-security-center-issue-audit-log.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issue_id` (`get-security-center-issue-audit-log.path.issue_id`; string, required)

## Query parameters

- `per_page` (`get-security-center-issue-audit-log.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `25`
- `cursor` (`get-security-center-issue-audit-log.query.cursor`; string, optional) — Opaque cursor for pagination. Use the cursor value from result_info of the previous response.
- `field_changed` (`get-security-center-issue-audit-log.query.field_changed`; string, optional) — Filter by the field that was changed.
  - one of `"status"`, `"user_classification"`
- `changed_by` (`get-security-center-issue-audit-log.query.changed_by`; string, optional) — Filter by the actor that made the change.
- `since` (`get-security-center-issue-audit-log.query.since`; string, optional) — Filter entries changed at or after this timestamp (RFC 3339).
  - format: `date-time`
- `before` (`get-security-center-issue-audit-log.query.before`; string, optional) — Filter entries changed before this timestamp (RFC 3339).
  - format: `date-time`
- `order` (`get-security-center-issue-audit-log.query.order`; string, optional) — Sort order for results. Use 'asc' for oldest first or 'desc' for newest first.
  - one of `"asc"`, `"desc"` · default: `"desc"`

## Code samples

### cf CLI

```cf
cf security-insights audit-logs get <issue-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/security-center/insights/$ISSUE_ID/audit-log \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const auditLogListByInsightResponse of client.securityCenter.insights.auditLogs.listByInsight(
  'issue_id',
  { account_id: 'account_id' },
)) {
  console.log(auditLogListByInsightResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.security_center.insights.audit_logs.list_by_insight(
    issue_id="issue_id",
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/security_center"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.SecurityCenter.Insights.AuditLogs.ListByInsight(
    context.TODO(),
    "issue_id",
    security_center.InsightAuditLogListByInsightParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

The request was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "changed_at": "2019-08-24T14:15:22Z",
      "changed_by": "system",
      "current_value": "string",
      "field_changed": "status",
      "id": "019b0000-0000-7000-8000-000000000001",
      "issue_id": "string",
      "previous_value": "string",
      "rationale": "string",
      "zone_id": 0
    }
  ],
  "result_info": {
    "count": 25,
    "cursor": "string",
    "per_page": 25
  }
}
```

- `errors` (`get-security-center-issue-audit-log.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issue-audit-log.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issue-audit-log.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-issue-audit-log.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-issue-audit-log.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-issue-audit-log.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-issue-audit-log.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issue-audit-log.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issue-audit-log.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-issue-audit-log.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-issue-audit-log.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-issue-audit-log.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-issue-audit-log.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-issue-audit-log.response.200.result`; array of object, optional)
  - `changed_at` (`get-security-center-issue-audit-log.response.200.result.changed_at`; string, optional) — The timestamp when the change occurred.
    - format: `date-time`
  - `changed_by` (`get-security-center-issue-audit-log.response.200.result.changed_by`; string, optional) — The actor that made the change. 'system' for automated changes, or a user identifier.
    - example: `"system"`
  - `current_value` (`get-security-center-issue-audit-log.response.200.result.current_value`; string, optional, nullable) — The value of the field after the change. Null if the field was cleared.
  - `field_changed` (`get-security-center-issue-audit-log.response.200.result.field_changed`; string, optional) — The field that was changed.
    - one of `"status"`, `"user_classification"`
  - `id` (`get-security-center-issue-audit-log.response.200.result.id`; string, optional) — UUIDv7 identifier for the audit log entry, time-ordered.
    - format: `uuid` · example: `"019b0000-0000-7000-8000-000000000001"`
  - `issue_id` (`get-security-center-issue-audit-log.response.200.result.issue_id`; string, optional) — The ID of the insight this audit log entry relates to.
  - `previous_value` (`get-security-center-issue-audit-log.response.200.result.previous_value`; string, optional, nullable) — The value of the field before the change. Null if the field was not previously set.
  - `rationale` (`get-security-center-issue-audit-log.response.200.result.rationale`; string, optional, nullable) — Optional rationale provided for the change.
  - `zone_id` (`get-security-center-issue-audit-log.response.200.result.zone_id`; integer, optional) — The zone ID associated with the insight. Only present for zone-level insights.
    - format: `int64`
- `result_info` (`get-security-center-issue-audit-log.response.200.result_info`; object, optional)
  - `count` (`get-security-center-issue-audit-log.response.200.result_info.count`; integer, optional) — The number of items in the current result set.
    - example: `25`
  - `cursor` (`get-security-center-issue-audit-log.response.200.result_info.cursor`; string, optional) — Opaque cursor for the next page of results. Absent when there are no more results.
  - `per_page` (`get-security-center-issue-audit-log.response.200.result_info.per_page`; integer, optional) — The requested number of items per page.
    - example: `25`

### 4XX

A client error occurred.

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

- `errors` (`get-security-center-issue-audit-log.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-issue-audit-log.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-issue-audit-log.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-issue-audit-log.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/audit-logs/methods/get/index.md
