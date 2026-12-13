---
title: "Cancel a bulk action job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel a bulk action job

Path: API Reference › Email Security › Bulk Actions

`POST /accounts/{account_id}/email-security/investigate/bulk/{job_id}/cancel`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/bulk/{job_id}/cancel`

Cancels the job, marking it as cancelled and stopping any pending message processing. The job record remains visible in list and detail endpoints.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_cancel_bulk_job.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `job_id` (`email_security_cancel_bulk_job.path.job_id`; string, required) — Identifier of the bulk action job to cancel.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security bulk-actions cancel <job-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/bulk/$JOB_ID/cancel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cancel = await client.emailSecurity.investigate.bulk.cancel.create(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(cancel.job_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cancel = client.email_security.investigate.bulk.cancel.create(
    job_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(cancel.job_id)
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
  cancel, err := client.EmailSecurity.Investigate.Bulk.Cancel.New(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.InvestigateBulkCancelNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cancel.JobID)
}

```

## Responses

### 200

Job cancelled.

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

- `errors` (`email_security_cancel_bulk_job.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_cancel_bulk_job.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_cancel_bulk_job.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_cancel_bulk_job.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_cancel_bulk_job.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_cancel_bulk_job.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_cancel_bulk_job.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_cancel_bulk_job.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_cancel_bulk_job.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_cancel_bulk_job.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_cancel_bulk_job.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_cancel_bulk_job.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_cancel_bulk_job.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_cancel_bulk_job.response.200.result`; object, required)
  - `action_params` (`email_security_cancel_bulk_job.response.200.result.action_params`; email-security\_BulkJobActionParams, required)
    - one of the following:
      - `object`
        - `destination` (`email_security_cancel_bulk_job.response.200.result.action_params.1.destination`; string, required) — The mailbox folder to move messages to.
          - one of `"Inbox"`, `"JunkEmail"`, `"DeletedItems"`, `"RecoverableItemsDeletions"`, `"RecoverableItemsPurges"`
        - `type` (`email_security_cancel_bulk_job.response.200.result.action_params.1.type`; string, required)
          - one of `"MOVE"`
        - `expected_disposition` (`email_security_cancel_bulk_job.response.200.result.action_params.1.expected_disposition`; string, optional, nullable, deprecated) — Nonfunctional field. End of life: December 1, 2026.
          - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
      - `object`
        - `type` (`email_security_cancel_bulk_job.response.200.result.action_params.2.type`; string, required)
          - one of `"RELEASE"`
    - discriminator: `type`
  - `action_type` (`email_security_cancel_bulk_job.response.200.result.action_type`; string, required)
    - one of `"MOVE"`, `"RELEASE"`
  - `created_at` (`email_security_cancel_bulk_job.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `job_id` (`email_security_cancel_bulk_job.response.200.result.job_id`; string, required)
    - format: `uuid`
  - `messages_cancelled` (`email_security_cancel_bulk_job.response.200.result.messages_cancelled`; integer, required) — Messages that were cancelled: rows cancelled via the API before being claimed, and rows whose in-flight attempt ended when the job reached a terminal state. Together the counters satisfy total_messages_discovered = messages_pending + messages_successful + messages_failed + messages_skipped + messages_cancelled.
  - `messages_failed` (`email_security_cancel_bulk_job.response.200.result.messages_failed`; integer, required)
  - `messages_pending` (`email_security_cancel_bulk_job.response.200.result.messages_pending`; integer, required)
  - `messages_skipped` (`email_security_cancel_bulk_job.response.200.result.messages_skipped`; integer, required) — Messages that discovery skipped (for example, phish submissions, which the job cannot action).
  - `messages_successful` (`email_security_cancel_bulk_job.response.200.result.messages_successful`; integer, required)
  - `search_params` (`email_security_cancel_bulk_job.response.200.result.search_params`; object, required)
    - `action_log` (`email_security_cancel_bulk_job.response.200.result.search_params.action_log`; boolean, optional, deprecated) — Deprecated, use `GET /investigate/{investigate_id}/action_log` instead. End of life: November 1, 2026.
      - default: `false`
    - `alert_id` (`email_security_cancel_bulk_job.response.200.result.search_params.alert_id`; string, optional, nullable) — Alert ID of the detection to filter by.
    - `delivery_status` (`email_security_cancel_bulk_job.response.200.result.search_params.delivery_status`; string, optional, nullable) — Delivery status to filter by.
      - one of `"delivered"`, `"moved"`, `"quarantined"`, `"rejected"`, `"deferred"`, `"bounced"`, `"queued"`, `"move_failed"`
    - `detections_only` (`email_security_cancel_bulk_job.response.200.result.search_params.detections_only`; boolean, optional) — Whether to include only detections in search results.
      - default: `true`
    - `domain` (`email_security_cancel_bulk_job.response.200.result.search_params.domain`; string, optional, nullable) — Match messages that mention this domain — sender domain, recipient domain, or a domain in a link.
    - `end` (`email_security_cancel_bulk_job.response.200.result.search_params.end`; string, optional) — End of search date range.
      - format: `date-time` · example: `"2022-07-25T14:30:00Z"`
    - `exact_subject` (`email_security_cancel_bulk_job.response.200.result.search_params.exact_subject`; string, optional, nullable) — Match messages whose subject line equals this value exactly.
    - `final_disposition` (`email_security_cancel_bulk_job.response.200.result.search_params.final_disposition`; string, optional, nullable) — Dispositions to filter by.
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `message_action` (`email_security_cancel_bulk_job.response.200.result.search_params.message_action`; string, optional, nullable) — Message actions to filter by.
      - one of `"PREVIEW"`, `"QUARANTINE_RELEASED"`, `"MOVED"`
    - `message_id` (`email_security_cancel_bulk_job.response.200.result.search_params.message_id`; string, optional, nullable) — Message-ID header value to filter by.
    - `metric` (`email_security_cancel_bulk_job.response.200.result.search_params.metric`; string, optional, nullable) — Metric name to filter the search by.
    - `query` (`email_security_cancel_bulk_job.response.200.result.search_params.query`; string, optional, nullable) — Space-delimited search term. Case-insensitive.
    - `recipient` (`email_security_cancel_bulk_job.response.200.result.search_params.recipient`; string, optional, nullable) — Match messages whose recipient is this email address or domain.
    - `sender` (`email_security_cancel_bulk_job.response.200.result.search_params.sender`; string, optional, nullable) — Match messages whose sender is this email address or domain.
    - `smtp_helo_ip` (`email_security_cancel_bulk_job.response.200.result.search_params.smtp_helo_ip`; string, optional, nullable) — Matches messages whose SMTP HELO server IP address equals this value.
    - `start` (`email_security_cancel_bulk_job.response.200.result.search_params.start`; string, optional) — Beginning of search date range.
      - format: `date-time` · example: `"2022-06-25T14:30:00Z"`
    - `subject` (`email_security_cancel_bulk_job.response.200.result.search_params.subject`; string, optional, nullable) — Match messages whose subject contains these keywords, in any order.
    - `submissions` (`email_security_cancel_bulk_job.response.200.result.search_params.submissions`; boolean, optional) — Whether to search reclassification submissions instead of original messages.
      - default: `false`
  - `status` (`email_security_cancel_bulk_job.response.200.result.status`; string, required) — Status of a bulk action job.
    - one of `"PENDING"`, `"DISCOVERING"`, `"PROCESSING"`, `"COMPLETED"`, `"FAILED"`, `"CANCELLED"`
  - `total_messages_discovered` (`email_security_cancel_bulk_job.response.200.result.total_messages_discovered`; integer, required)
  - `comment` (`email_security_cancel_bulk_job.response.200.result.comment`; string, optional, nullable)
  - `completed_at` (`email_security_cancel_bulk_job.response.200.result.completed_at`; string, optional, nullable)
    - format: `date-time`
  - `started_at` (`email_security_cancel_bulk_job.response.200.result.started_at`; string, optional, nullable)
    - format: `date-time`
  - `status_message` (`email_security_cancel_bulk_job.response.200.result.status_message`; string, optional, nullable)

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

- `errors` (`email_security_cancel_bulk_job.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_cancel_bulk_job.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_cancel_bulk_job.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_cancel_bulk_job.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/bulk-actions/methods/cancel/index.md
