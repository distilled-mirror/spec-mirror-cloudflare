---
title: "List messages for a bulk action job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List messages for a bulk action job

Path: API Reference › Email Security › Bulk Actions › Messages

`GET /accounts/{account_id}/email-security/investigate/bulk/{job_id}/messages`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/bulk/{job_id}/messages`

Returns the individual messages associated with a bulk action job, including their processing status.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_bulk_job_messages.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `job_id` (`email_security_get_bulk_job_messages.path.job_id`; string, required) — Identifier of the bulk action job whose messages to list.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `page` (`email_security_get_bulk_job_messages.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_get_bulk_job_messages.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`
- `status` (`email_security_get_bulk_job_messages.query.status`; string, optional) — Filter the job's messages by their processing status.
  - one of `"PENDING"`, `"PROCESSING"`, `"COMPLETED"`, `"FAILED"`, `"CANCELLED"`, `"SKIPPED"`

## Code samples

### cf CLI

```cf
cf email-security bulk-actions messages list \
    --job-id <job-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/bulk/$JOB_ID/messages \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const messageListResponse of client.emailSecurity.investigate.bulk.messages.list(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(messageListResponse.message_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.investigate.bulk.messages.list(
    job_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.message_id)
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
  page, err := client.EmailSecurity.Investigate.Bulk.Messages.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.InvestigateBulkMessageListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Messages for the bulk job.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "action_params": {
        "client_recipient": "string",
        "destination": "Inbox",
        "expected_disposition": "MALICIOUS",
        "type": "MOVE"
      },
      "action_type": "MOVE",
      "alert_id": "string",
      "created_at": "2019-08-24T14:15:22Z",
      "email_message_id": "string",
      "message": {
        "action_log": [
          {
            "completed_at": "2019-08-24T14:15:22Z",
            "completed_timestamp": "string",
            "operation": "MOVE",
            "properties": {
              "folder": "string",
              "requested_by": "string"
            },
            "status": "string"
          }
        ],
        "alert_id": "string",
        "client_recipients": [
          "string"
        ],
        "delivery_mode": "DIRECT",
        "delivery_status": [
          "delivered"
        ],
        "detection_reasons": [
          "string"
        ],
        "edf_hash": "string",
        "envelope_from": "string",
        "envelope_to": [
          "string"
        ],
        "final_disposition": "MALICIOUS",
        "findings": [
          {
            "attachment": "string",
            "detail": "string",
            "detection": "MALICIOUS",
            "field": "string",
            "name": "string",
            "portion": "string",
            "reason": "string",
            "score": 0.1,
            "value": "string"
          }
        ],
        "from": "string",
        "from_name": "string",
        "htmltext_structure_hash": "string",
        "id": "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
        "is_phish_submission": true,
        "is_quarantined": true,
        "message_id": "string",
        "post_delivery_operations": [
          "PREVIEW"
        ],
        "postfix_id": "4Njp3P0STMz2c02Q",
        "postfix_id_outbound": "string",
        "properties": {
          "allowlisted_pattern": "string",
          "allowlisted_pattern_type": "quarantine_release",
          "blocklisted_message": true,
          "blocklisted_pattern": "string",
          "whitelisted_pattern_type": "quarantine_release"
        },
        "replyto": "string",
        "scanned_at": "2019-08-24T14:15:22Z",
        "sent_at": "2019-08-24T14:15:22Z",
        "sent_date": "string",
        "smtp_helo_server_ip": "string",
        "smtp_previous_hop_ip": "string",
        "subject": "string",
        "threat_categories": [
          "string"
        ],
        "to": [
          "string"
        ],
        "to_name": [
          "string"
        ],
        "ts": "string",
        "validation": {
          "comment": "string",
          "dkim": "pass",
          "dmarc": "pass",
          "spf": "pass"
        },
        "x_originating_ip": "string"
      },
      "message_id": "d7d9d9fd-478f-40e6-b651-49b7f19878a2",
      "postfix_id": "string",
      "processed_at": "2019-08-24T14:15:22Z",
      "retry_after": "2019-08-24T14:15:22Z",
      "retry_count": 0,
      "status": "PENDING",
      "status_message": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "next": "string",
    "page": 0,
    "per_page": 0,
    "previous": "string",
    "total_count": 0
  }
}
```

- `errors` (`email_security_get_bulk_job_messages.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_bulk_job_messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_bulk_job_messages.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_bulk_job_messages.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_bulk_job_messages.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_bulk_job_messages.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_bulk_job_messages.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_bulk_job_messages.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_bulk_job_messages.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_bulk_job_messages.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_bulk_job_messages.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_bulk_job_messages.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_bulk_job_messages.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_bulk_job_messages.response.200.result`; array of object, required)
  - `action_params` (`email_security_get_bulk_job_messages.response.200.result.action_params`; email-security\_BulkMessageActionParams, required)
    - every option has:
      - `client_recipient` (`<option>.client_recipient`; string, required)
    - one of the following, each adding:
      - `object` (`email_security_get_bulk_job_messages.response.200.result.action_params.1`)
        - `destination` (`email_security_get_bulk_job_messages.response.200.result.action_params.1.destination`; string, required) — The mailbox folder to move messages to.
          - one of `"Inbox"`, `"JunkEmail"`, `"DeletedItems"`, `"RecoverableItemsDeletions"`, `"RecoverableItemsPurges"`
        - `type` (`email_security_get_bulk_job_messages.response.200.result.action_params.1.type`; string, required)
          - one of `"MOVE"`
        - `expected_disposition` (`email_security_get_bulk_job_messages.response.200.result.action_params.1.expected_disposition`; string, optional, nullable, deprecated) — Nonfunctional field. End of life: December 1, 2026.
          - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
      - `object` (`email_security_get_bulk_job_messages.response.200.result.action_params.2`)
        - `type` (`email_security_get_bulk_job_messages.response.200.result.action_params.2.type`; string, required)
          - one of `"RELEASE"`
    - discriminator: `type`
  - `action_type` (`email_security_get_bulk_job_messages.response.200.result.action_type`; string, required)
    - one of `"MOVE"`, `"RELEASE"`
  - `created_at` (`email_security_get_bulk_job_messages.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `message_id` (`email_security_get_bulk_job_messages.response.200.result.message_id`; string, required)
    - format: `uuid`
  - `postfix_id` (`email_security_get_bulk_job_messages.response.200.result.postfix_id`; string, required)
  - `retry_count` (`email_security_get_bulk_job_messages.response.200.result.retry_count`; integer, required)
  - `status` (`email_security_get_bulk_job_messages.response.200.result.status`; string, required) — Status of a message within a bulk action job.
    - one of `"PENDING"`, `"PROCESSING"`, `"COMPLETED"`, `"FAILED"`, `"CANCELLED"`, `"SKIPPED"`
  - `alert_id` (`email_security_get_bulk_job_messages.response.200.result.alert_id`; string, optional, nullable)
  - `email_message_id` (`email_security_get_bulk_job_messages.response.200.result.email_message_id`; string, optional, nullable)
  - `message` (`email_security_get_bulk_job_messages.response.200.result.message`; object, optional)
    - `action_log` (`email_security_get_bulk_job_messages.response.200.result.message.action_log`; array of object, required, deprecated) — Deprecated, use `GET /investigate/{investigate_id}/action_log` instead. End of life: November 1, 2026.
      - `completed_at` (`email_security_get_bulk_job_messages.response.200.result.message.action_log.completed_at`; string, required) — Timestamp when action completed.
        - format: `date-time`
      - `operation` (`email_security_get_bulk_job_messages.response.200.result.message.action_log.operation`; string, required) — Type of action performed.
        - one of `"MOVE"`, `"RELEASE"`, `"RECLASSIFY"`, `"SUBMISSION"`, `"QUARANTINE_RELEASE"`, `"PREVIEW"`
      - `completed_timestamp` (`email_security_get_bulk_job_messages.response.200.result.message.action_log.completed_timestamp`; string, optional, deprecated) — Deprecated, use `completed_at` instead. End of life: November 1, 2026.
      - `properties` (`email_security_get_bulk_job_messages.response.200.result.message.action_log.properties`; object, optional) — Additional properties for the action.
        - `folder` (`email_security_get_bulk_job_messages.response.200.result.message.action_log.properties.folder`; string, optional) — Target folder for move operations.
        - `requested_by` (`email_security_get_bulk_job_messages.response.200.result.message.action_log.properties.requested_by`; string, optional) — User who requested the action.
      - `status` (`email_security_get_bulk_job_messages.response.200.result.message.action_log.status`; string, optional, nullable) — Status of the action.
    - `client_recipients` (`email_security_get_bulk_job_messages.response.200.result.message.client_recipients`; array of string, required)
    - `detection_reasons` (`email_security_get_bulk_job_messages.response.200.result.message.detection_reasons`; array of string, required)
    - `id` (`email_security_get_bulk_job_messages.response.200.result.message.id`; string, required) — Unique identifier for a message retrieved from investigation.
      - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`
    - `is_phish_submission` (`email_security_get_bulk_job_messages.response.200.result.message.is_phish_submission`; boolean, required)
    - `is_quarantined` (`email_security_get_bulk_job_messages.response.200.result.message.is_quarantined`; boolean, required)
    - `postfix_id` (`email_security_get_bulk_job_messages.response.200.result.message.postfix_id`; string, required) — The identifier of the message.
      - example: `"4Njp3P0STMz2c02Q"`
    - `properties` (`email_security_get_bulk_job_messages.response.200.result.message.properties`; object, required) — Message processing properties.
      - `allowlisted_pattern` (`email_security_get_bulk_job_messages.response.200.result.message.properties.allowlisted_pattern`; string, optional, nullable) — Pattern that allowlisted this message.
      - `allowlisted_pattern_type` (`email_security_get_bulk_job_messages.response.200.result.message.properties.allowlisted_pattern_type`; string, optional, nullable) — Type of allowlist pattern.
        - one of `"quarantine_release"`, `"acceptable_sender"`, `"allowed_sender"`, `"allowed_recipient"`, `"domain_similarity"`, `"domain_recency"`, `"managed_acceptable_sender"`, `"outbound_ndr"`
      - `blocklisted_message` (`email_security_get_bulk_job_messages.response.200.result.message.properties.blocklisted_message`; boolean, optional, nullable) — Whether message was blocklisted.
      - `blocklisted_pattern` (`email_security_get_bulk_job_messages.response.200.result.message.properties.blocklisted_pattern`; string, optional, nullable) — Pattern that blocklisted this message.
      - `whitelisted_pattern_type` (`email_security_get_bulk_job_messages.response.200.result.message.properties.whitelisted_pattern_type`; string, optional, nullable) — Legacy field for allowlist pattern type.
        - one of `"quarantine_release"`, `"acceptable_sender"`, `"allowed_sender"`, `"allowed_recipient"`, `"domain_similarity"`, `"domain_recency"`, `"managed_acceptable_sender"`, `"outbound_ndr"`
    - `ts` (`email_security_get_bulk_job_messages.response.200.result.message.ts`; string, required, deprecated) — Deprecated, use `scanned_at` instead. End of life: November 1, 2026.
    - `alert_id` (`email_security_get_bulk_job_messages.response.200.result.message.alert_id`; string, optional, nullable)
    - `delivery_mode` (`email_security_get_bulk_job_messages.response.200.result.message.delivery_mode`; string, optional, nullable)
      - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"REVIEW_SUBMISSION"`, `"DMARC_UNVERIFIED"`, `"DMARC_FAILURE_REPORT"`, `"DMARC_AGGREGATE_REPORT"`, `"THREAT_INTEL_SUBMISSION"`, `"SIMULATION_SUBMISSION"`, `"API"`, `"RETRO_SCAN"`
    - `delivery_status` (`email_security_get_bulk_job_messages.response.200.result.message.delivery_status`; array of string, optional, nullable)
      - one of `"delivered"`, `"moved"`, `"quarantined"`, `"rejected"`, `"deferred"`, `"bounced"`, `"queued"`, `"move_failed"`
    - `edf_hash` (`email_security_get_bulk_job_messages.response.200.result.message.edf_hash`; string, optional, nullable)
    - `envelope_from` (`email_security_get_bulk_job_messages.response.200.result.message.envelope_from`; string, optional, nullable)
    - `envelope_to` (`email_security_get_bulk_job_messages.response.200.result.message.envelope_to`; array of string, optional, nullable)
    - `final_disposition` (`email_security_get_bulk_job_messages.response.200.result.message.final_disposition`; string, optional, nullable) — The verdict Email Security assigns to a message.
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `findings` (`email_security_get_bulk_job_messages.response.200.result.message.findings`; array of object, optional, nullable, deprecated) — Deprecated, use the `findings` field from `GET /investigate/{investigate_id}/detections` instead. End of life: November 1, 2026. Detection findings for this message.
      - `attachment` (`email_security_get_bulk_job_messages.response.200.result.message.findings.attachment`; string, optional, nullable)
      - `detail` (`email_security_get_bulk_job_messages.response.200.result.message.findings.detail`; string, optional, nullable)
      - `detection` (`email_security_get_bulk_job_messages.response.200.result.message.findings.detection`; string, optional, nullable) — The verdict Email Security assigns to a message.
        - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
      - `field` (`email_security_get_bulk_job_messages.response.200.result.message.findings.field`; string, optional, nullable)
      - `name` (`email_security_get_bulk_job_messages.response.200.result.message.findings.name`; string, optional, nullable)
      - `portion` (`email_security_get_bulk_job_messages.response.200.result.message.findings.portion`; string, optional, nullable)
      - `reason` (`email_security_get_bulk_job_messages.response.200.result.message.findings.reason`; string, optional, nullable)
      - `score` (`email_security_get_bulk_job_messages.response.200.result.message.findings.score`; number, optional, nullable)
        - format: `double`
      - `value` (`email_security_get_bulk_job_messages.response.200.result.message.findings.value`; string, optional, nullable)
    - `from` (`email_security_get_bulk_job_messages.response.200.result.message.from`; string, optional, nullable)
    - `from_name` (`email_security_get_bulk_job_messages.response.200.result.message.from_name`; string, optional, nullable)
    - `htmltext_structure_hash` (`email_security_get_bulk_job_messages.response.200.result.message.htmltext_structure_hash`; string, optional, nullable)
    - `message_id` (`email_security_get_bulk_job_messages.response.200.result.message.message_id`; string, optional, nullable)
    - `post_delivery_operations` (`email_security_get_bulk_job_messages.response.200.result.message.post_delivery_operations`; array of string, optional, nullable) — Post-delivery operations performed on this message.
      - one of `"PREVIEW"`, `"QUARANTINE_RELEASE"`, `"SUBMISSION"`, `"MOVE"`
    - `postfix_id_outbound` (`email_security_get_bulk_job_messages.response.200.result.message.postfix_id_outbound`; string, optional, nullable)
    - `replyto` (`email_security_get_bulk_job_messages.response.200.result.message.replyto`; string, optional, nullable)
    - `scanned_at` (`email_security_get_bulk_job_messages.response.200.result.message.scanned_at`; string, optional, nullable) — When the message was scanned (UTC).
      - format: `date-time`
    - `sent_at` (`email_security_get_bulk_job_messages.response.200.result.message.sent_at`; string, optional, nullable) — When the message was sent (UTC).
      - format: `date-time`
    - `sent_date` (`email_security_get_bulk_job_messages.response.200.result.message.sent_date`; string, optional, nullable)
    - `smtp_helo_server_ip` (`email_security_get_bulk_job_messages.response.200.result.message.smtp_helo_server_ip`; string, optional, nullable)
    - `smtp_previous_hop_ip` (`email_security_get_bulk_job_messages.response.200.result.message.smtp_previous_hop_ip`; string, optional, nullable)
    - `subject` (`email_security_get_bulk_job_messages.response.200.result.message.subject`; string, optional, nullable)
    - `threat_categories` (`email_security_get_bulk_job_messages.response.200.result.message.threat_categories`; array of string, optional, nullable)
    - `to` (`email_security_get_bulk_job_messages.response.200.result.message.to`; array of string, optional, nullable)
    - `to_name` (`email_security_get_bulk_job_messages.response.200.result.message.to_name`; array of string, optional, nullable)
    - `validation` (`email_security_get_bulk_job_messages.response.200.result.message.validation`; one of, optional)
      - one of the following:
        - `email-security_Validation`
          - `comment` (`email-security_Validation.comment`; string, optional, nullable)
          - `dkim` (`email-security_Validation.dkim`; string, optional, nullable)
            - one of `"pass"`, `"neutral"`, `"fail"`, `"error"`, `"none"`
          - `dmarc` (`email-security_Validation.dmarc`; string, optional, nullable)
            - one of `"pass"`, `"neutral"`, `"fail"`, `"error"`, `"none"`
          - `spf` (`email-security_Validation.spf`; string, optional, nullable)
            - one of `"pass"`, `"neutral"`, `"fail"`, `"error"`, `"none"`
        - `object`: one of `null`
    - `x_originating_ip` (`email_security_get_bulk_job_messages.response.200.result.message.x_originating_ip`; string, optional, nullable)
  - `processed_at` (`email_security_get_bulk_job_messages.response.200.result.processed_at`; string, optional, nullable)
    - format: `date-time`
  - `retry_after` (`email_security_get_bulk_job_messages.response.200.result.retry_after`; string, optional, nullable) — When to retry the action if it failed.
    - format: `date-time`
  - `status_message` (`email_security_get_bulk_job_messages.response.200.result.status_message`; string, optional, nullable)
- `result_info` (`email_security_get_bulk_job_messages.response.200.result_info`; object, required)
  - `count` (`email_security_get_bulk_job_messages.response.200.result_info.count`; integer, required) — Number of items in current page.
    - minimum: `0`
  - `per_page` (`email_security_get_bulk_job_messages.response.200.result_info.per_page`; integer, required) — Number of items per page.
    - minimum: `0`
  - `total_count` (`email_security_get_bulk_job_messages.response.200.result_info.total_count`; integer, required, deprecated) — Deprecated: Always returns 0. End of life: November 1, 2026.
    - minimum: `0`
  - `next` (`email_security_get_bulk_job_messages.response.200.result_info.next`; string, optional, nullable) — Cursor for next page.
  - `page` (`email_security_get_bulk_job_messages.response.200.result_info.page`; integer, optional, deprecated) — Deprecated: Always returns 0. End of life: November 1, 2026.
    - minimum: `0`
  - `previous` (`email_security_get_bulk_job_messages.response.200.result_info.previous`; string, optional, nullable) — Cursor for previous page.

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

- `errors` (`email_security_get_bulk_job_messages.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_bulk_job_messages.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_bulk_job_messages.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_bulk_job_messages.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/bulk-actions/messages/methods/list/index.md
