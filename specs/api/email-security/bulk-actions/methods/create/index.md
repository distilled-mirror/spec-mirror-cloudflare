---
title: "Create a bulk action job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a bulk action job

Path: API Reference › Email Security › Bulk Actions

`POST /accounts/{account_id}/email-security/investigate/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/bulk`

Creates a new bulk action job to move or release messages that match the provided search parameters. To move or release an explicit list of known messages instead of a search, use the move or release endpoints.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_create_bulk_job.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `action` (`email_security_create_bulk_job.action`; string, required) — The action the job performs on every message matching the search parameters.
  - one of `"MOVE"`, `"RELEASE"`
- `search_params` (`email_security_create_bulk_job.search_params`; object, required)
  - `action_log` (`email_security_create_bulk_job.search_params.action_log`; boolean, optional, deprecated) — Deprecated, use `GET /investigate/{investigate_id}/action_log` instead. End of life: November 1, 2026.
    - default: `false`
  - `alert_id` (`email_security_create_bulk_job.search_params.alert_id`; string, optional, nullable) — Alert ID of the detection to filter by.
  - `delivery_status` (`email_security_create_bulk_job.search_params.delivery_status`; string, optional, nullable) — Delivery status to filter by.
    - one of `"delivered"`, `"moved"`, `"quarantined"`, `"rejected"`, `"deferred"`, `"bounced"`, `"queued"`, `"move_failed"`
  - `detections_only` (`email_security_create_bulk_job.search_params.detections_only`; boolean, optional) — Whether to include only detections in search results.
    - default: `true`
  - `domain` (`email_security_create_bulk_job.search_params.domain`; string, optional, nullable) — Match messages that mention this domain — sender domain, recipient domain, or a domain in a link.
  - `end` (`email_security_create_bulk_job.search_params.end`; string, optional) — End of search date range.
    - format: `date-time` · example: `"2022-07-25T14:30:00Z"`
  - `exact_subject` (`email_security_create_bulk_job.search_params.exact_subject`; string, optional, nullable) — Match messages whose subject line equals this value exactly.
  - `final_disposition` (`email_security_create_bulk_job.search_params.final_disposition`; string, optional, nullable) — Dispositions to filter by.
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `message_action` (`email_security_create_bulk_job.search_params.message_action`; string, optional, nullable) — Message actions to filter by.
    - one of `"PREVIEW"`, `"QUARANTINE_RELEASED"`, `"MOVED"`
  - `message_id` (`email_security_create_bulk_job.search_params.message_id`; string, optional, nullable) — Message-ID header value to filter by.
  - `metric` (`email_security_create_bulk_job.search_params.metric`; string, optional, nullable) — Metric name to filter the search by.
  - `query` (`email_security_create_bulk_job.search_params.query`; string, optional, nullable) — Space-delimited search term. Case-insensitive.
  - `recipient` (`email_security_create_bulk_job.search_params.recipient`; string, optional, nullable) — Match messages whose recipient is this email address or domain.
  - `sender` (`email_security_create_bulk_job.search_params.sender`; string, optional, nullable) — Match messages whose sender is this email address or domain.
  - `smtp_helo_ip` (`email_security_create_bulk_job.search_params.smtp_helo_ip`; string, optional, nullable) — Matches messages whose SMTP HELO server IP address equals this value.
  - `start` (`email_security_create_bulk_job.search_params.start`; string, optional) — Beginning of search date range.
    - format: `date-time` · example: `"2022-06-25T14:30:00Z"`
  - `subject` (`email_security_create_bulk_job.search_params.subject`; string, optional, nullable) — Match messages whose subject contains these keywords, in any order.
  - `submissions` (`email_security_create_bulk_job.search_params.submissions`; boolean, optional) — Whether to search reclassification submissions instead of original messages.
    - default: `false`
- `comment` (`email_security_create_bulk_job.comment`; string, optional, nullable) — Optional note describing the job.
- `destination` (`email_security_create_bulk_job.destination`; string, optional) — Required when action is 'MOVE'.
  - one of `"Inbox"`, `"JunkEmail"`, `"DeletedItems"`, `"RecoverableItemsDeletions"`, `"RecoverableItemsPurges"`
- `expected_disposition` (`email_security_create_bulk_job.expected_disposition`; string, optional, nullable, deprecated) — Nonfunctional field. End of life: December 1, 2026.
  - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`

## Example request

```json
{
  "action": "MOVE",
  "comment": "string",
  "destination": "Inbox",
  "expected_disposition": "MALICIOUS",
  "search_params": {
    "action_log": false,
    "alert_id": "string",
    "delivery_status": "delivered",
    "detections_only": true,
    "domain": "string",
    "end": "2022-07-25T14:30:00Z",
    "exact_subject": "string",
    "final_disposition": "MALICIOUS",
    "message_action": "PREVIEW",
    "message_id": "string",
    "metric": "string",
    "query": "string",
    "recipient": "string",
    "sender": "string",
    "smtp_helo_ip": "string",
    "start": "2022-06-25T14:30:00Z",
    "subject": "string",
    "submissions": false
  }
}
```

## Code samples

### cf CLI

```cf
cf email-security bulk-actions create \
    --action <action>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"MOVE","search_params":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bulk = await client.emailSecurity.investigate.bulk.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  action: 'MOVE',
  search_params: {},
});

console.log(bulk.job_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bulk = client.email_security.investigate.bulk.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    action="MOVE",
    search_params={},
)
print(bulk.job_id)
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
  bulk, err := client.EmailSecurity.Investigate.Bulk.New(context.TODO(), email_security.InvestigateBulkNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Action: cloudflare.F(email_security.InvestigateBulkNewParamsActionMove),
    SearchParams: cloudflare.F(email_security.InvestigateBulkNewParamsSearchParams{

    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bulk.JobID)
}

```

## Responses

### 201

Bulk job created.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "action_params": {
      "destination": "Inbox",
      "expected_disposition": "MALICIOUS",
      "type": "MOVE"
    },
    "action_type": "MOVE",
    "comment": "string",
    "completed_at": "2019-08-24T14:15:22Z",
    "created_at": "2019-08-24T14:15:22Z",
    "job_id": "453bd7d7-5355-4d6d-a38e-d9e7eb218c3f",
    "messages_cancelled": 0,
    "messages_failed": 0,
    "messages_pending": 0,
    "messages_skipped": 0,
    "messages_successful": 0,
    "search_params": {
      "action_log": false,
      "alert_id": "string",
      "delivery_status": "delivered",
      "detections_only": true,
      "domain": "string",
      "end": "2022-07-25T14:30:00Z",
      "exact_subject": "string",
      "final_disposition": "MALICIOUS",
      "message_action": "PREVIEW",
      "message_id": "string",
      "metric": "string",
      "query": "string",
      "recipient": "string",
      "sender": "string",
      "smtp_helo_ip": "string",
      "start": "2022-06-25T14:30:00Z",
      "subject": "string",
      "submissions": false
    },
    "started_at": "2019-08-24T14:15:22Z",
    "status": "PENDING",
    "status_message": "string",
    "total_messages_discovered": 0
  }
}
```

- `errors` (`email_security_create_bulk_job.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_bulk_job.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_bulk_job.response.201.errors.message`; string, required)
  - `documentation_url` (`email_security_create_bulk_job.response.201.errors.documentation_url`; string, optional)
  - `source` (`email_security_create_bulk_job.response.201.errors.source`; object, optional)
    - `pointer` (`email_security_create_bulk_job.response.201.errors.source.pointer`; string, optional)
- `messages` (`email_security_create_bulk_job.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_bulk_job.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_bulk_job.response.201.messages.message`; string, required)
  - `documentation_url` (`email_security_create_bulk_job.response.201.messages.documentation_url`; string, optional)
  - `source` (`email_security_create_bulk_job.response.201.messages.source`; object, optional)
    - `pointer` (`email_security_create_bulk_job.response.201.messages.source.pointer`; string, optional)
- `success` (`email_security_create_bulk_job.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_create_bulk_job.response.201.result`; object, required)
  - `action_params` (`email_security_create_bulk_job.response.201.result.action_params`; email-security\_BulkJobActionParams, required)
    - one of the following:
      - `object`
        - `destination` (`email_security_create_bulk_job.response.201.result.action_params.1.destination`; string, required) — The mailbox folder to move messages to.
          - one of `"Inbox"`, `"JunkEmail"`, `"DeletedItems"`, `"RecoverableItemsDeletions"`, `"RecoverableItemsPurges"`
        - `type` (`email_security_create_bulk_job.response.201.result.action_params.1.type`; string, required)
          - one of `"MOVE"`
        - `expected_disposition` (`email_security_create_bulk_job.response.201.result.action_params.1.expected_disposition`; string, optional, nullable, deprecated) — Nonfunctional field. End of life: December 1, 2026.
          - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
      - `object`
        - `type` (`email_security_create_bulk_job.response.201.result.action_params.2.type`; string, required)
          - one of `"RELEASE"`
    - discriminator: `type`
  - `action_type` (`email_security_create_bulk_job.response.201.result.action_type`; string, required)
    - one of `"MOVE"`, `"RELEASE"`
  - `created_at` (`email_security_create_bulk_job.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `job_id` (`email_security_create_bulk_job.response.201.result.job_id`; string, required)
    - format: `uuid`
  - `messages_cancelled` (`email_security_create_bulk_job.response.201.result.messages_cancelled`; integer, required) — Messages that were cancelled: rows cancelled via the API before being claimed, and rows whose in-flight attempt ended when the job reached a terminal state. Together the counters satisfy total_messages_discovered = messages_pending + messages_successful + messages_failed + messages_skipped + messages_cancelled.
  - `messages_failed` (`email_security_create_bulk_job.response.201.result.messages_failed`; integer, required)
  - `messages_pending` (`email_security_create_bulk_job.response.201.result.messages_pending`; integer, required)
  - `messages_skipped` (`email_security_create_bulk_job.response.201.result.messages_skipped`; integer, required) — Messages that discovery skipped (for example, phish submissions, which the job cannot action).
  - `messages_successful` (`email_security_create_bulk_job.response.201.result.messages_successful`; integer, required)
  - `search_params` (`email_security_create_bulk_job.response.201.result.search_params`; object, required)
    - `action_log` (`email_security_create_bulk_job.response.201.result.search_params.action_log`; boolean, optional, deprecated) — Deprecated, use `GET /investigate/{investigate_id}/action_log` instead. End of life: November 1, 2026.
      - default: `false`
    - `alert_id` (`email_security_create_bulk_job.response.201.result.search_params.alert_id`; string, optional, nullable) — Alert ID of the detection to filter by.
    - `delivery_status` (`email_security_create_bulk_job.response.201.result.search_params.delivery_status`; string, optional, nullable) — Delivery status to filter by.
      - one of `"delivered"`, `"moved"`, `"quarantined"`, `"rejected"`, `"deferred"`, `"bounced"`, `"queued"`, `"move_failed"`
    - `detections_only` (`email_security_create_bulk_job.response.201.result.search_params.detections_only`; boolean, optional) — Whether to include only detections in search results.
      - default: `true`
    - `domain` (`email_security_create_bulk_job.response.201.result.search_params.domain`; string, optional, nullable) — Match messages that mention this domain — sender domain, recipient domain, or a domain in a link.
    - `end` (`email_security_create_bulk_job.response.201.result.search_params.end`; string, optional) — End of search date range.
      - format: `date-time` · example: `"2022-07-25T14:30:00Z"`
    - `exact_subject` (`email_security_create_bulk_job.response.201.result.search_params.exact_subject`; string, optional, nullable) — Match messages whose subject line equals this value exactly.
    - `final_disposition` (`email_security_create_bulk_job.response.201.result.search_params.final_disposition`; string, optional, nullable) — Dispositions to filter by.
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `message_action` (`email_security_create_bulk_job.response.201.result.search_params.message_action`; string, optional, nullable) — Message actions to filter by.
      - one of `"PREVIEW"`, `"QUARANTINE_RELEASED"`, `"MOVED"`
    - `message_id` (`email_security_create_bulk_job.response.201.result.search_params.message_id`; string, optional, nullable) — Message-ID header value to filter by.
    - `metric` (`email_security_create_bulk_job.response.201.result.search_params.metric`; string, optional, nullable) — Metric name to filter the search by.
    - `query` (`email_security_create_bulk_job.response.201.result.search_params.query`; string, optional, nullable) — Space-delimited search term. Case-insensitive.
    - `recipient` (`email_security_create_bulk_job.response.201.result.search_params.recipient`; string, optional, nullable) — Match messages whose recipient is this email address or domain.
    - `sender` (`email_security_create_bulk_job.response.201.result.search_params.sender`; string, optional, nullable) — Match messages whose sender is this email address or domain.
    - `smtp_helo_ip` (`email_security_create_bulk_job.response.201.result.search_params.smtp_helo_ip`; string, optional, nullable) — Matches messages whose SMTP HELO server IP address equals this value.
    - `start` (`email_security_create_bulk_job.response.201.result.search_params.start`; string, optional) — Beginning of search date range.
      - format: `date-time` · example: `"2022-06-25T14:30:00Z"`
    - `subject` (`email_security_create_bulk_job.response.201.result.search_params.subject`; string, optional, nullable) — Match messages whose subject contains these keywords, in any order.
    - `submissions` (`email_security_create_bulk_job.response.201.result.search_params.submissions`; boolean, optional) — Whether to search reclassification submissions instead of original messages.
      - default: `false`
  - `status` (`email_security_create_bulk_job.response.201.result.status`; string, required) — Status of a bulk action job.
    - one of `"PENDING"`, `"DISCOVERING"`, `"PROCESSING"`, `"COMPLETED"`, `"FAILED"`, `"CANCELLED"`
  - `total_messages_discovered` (`email_security_create_bulk_job.response.201.result.total_messages_discovered`; integer, required)
  - `comment` (`email_security_create_bulk_job.response.201.result.comment`; string, optional, nullable)
  - `completed_at` (`email_security_create_bulk_job.response.201.result.completed_at`; string, optional, nullable)
    - format: `date-time`
  - `started_at` (`email_security_create_bulk_job.response.201.result.started_at`; string, optional, nullable)
    - format: `date-time`
  - `status_message` (`email_security_create_bulk_job.response.201.result.status_message`; string, optional, nullable)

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

- `errors` (`email_security_create_bulk_job.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_create_bulk_job.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_create_bulk_job.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_create_bulk_job.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/bulk-actions/methods/create/index.md
