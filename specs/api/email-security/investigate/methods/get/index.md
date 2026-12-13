---
title: "Get message details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get message details

Path: API Reference › Email Security › Investigate

`GET /accounts/{account_id}/email-security/investigate/{investigate_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/{investigate_id}`

Retrieves comprehensive details for a specific email message including headers, recipients, sender information, and current quarantine status. Use the investigate_id from search results to fetch detailed information.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_message.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `investigate_id` (`email_security_get_message.path.investigate_id`; string, required) — Unique identifier for a message retrieved from investigation.
  - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`

## Query parameters

- `submission` (`email_security_get_message.query.submission`; boolean, optional) — When true, search the submissions datastore only. When false or omitted, search the regular datastore only.

## Code samples

### cf CLI

```cf
cf email-security investigate get <investigate-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/$INVESTIGATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const investigate = await client.emailSecurity.investigate.get(
  '4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(investigate.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
investigate = client.email_security.investigate.get(
    investigate_id="4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(investigate.id)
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
  investigate, err := client.EmailSecurity.Investigate.Get(
    context.TODO(),
    "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    email_security.InvestigateGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", investigate.ID)
}

```

## Responses

### 200

Email message details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
  }
}
```

- `errors` (`email_security_get_message.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_message.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_message.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_message.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_message.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_message.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_message.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_message.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_message.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_message.response.200.result`; object, required)
  - `action_log` (`email_security_get_message.response.200.result.action_log`; array of object, required, deprecated) — Deprecated, use `GET /investigate/{investigate_id}/action_log` instead. End of life: November 1, 2026.
    - `completed_at` (`email_security_get_message.response.200.result.action_log.completed_at`; string, required) — Timestamp when action completed.
      - format: `date-time`
    - `operation` (`email_security_get_message.response.200.result.action_log.operation`; string, required) — Type of action performed.
      - one of `"MOVE"`, `"RELEASE"`, `"RECLASSIFY"`, `"SUBMISSION"`, `"QUARANTINE_RELEASE"`, `"PREVIEW"`
    - `completed_timestamp` (`email_security_get_message.response.200.result.action_log.completed_timestamp`; string, optional, deprecated) — Deprecated, use `completed_at` instead. End of life: November 1, 2026.
    - `properties` (`email_security_get_message.response.200.result.action_log.properties`; object, optional) — Additional properties for the action.
      - `folder` (`email_security_get_message.response.200.result.action_log.properties.folder`; string, optional) — Target folder for move operations.
      - `requested_by` (`email_security_get_message.response.200.result.action_log.properties.requested_by`; string, optional) — User who requested the action.
    - `status` (`email_security_get_message.response.200.result.action_log.status`; string, optional, nullable) — Status of the action.
  - `client_recipients` (`email_security_get_message.response.200.result.client_recipients`; array of string, required)
  - `detection_reasons` (`email_security_get_message.response.200.result.detection_reasons`; array of string, required)
  - `id` (`email_security_get_message.response.200.result.id`; string, required) — Unique identifier for a message retrieved from investigation.
    - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`
  - `is_phish_submission` (`email_security_get_message.response.200.result.is_phish_submission`; boolean, required)
  - `is_quarantined` (`email_security_get_message.response.200.result.is_quarantined`; boolean, required)
  - `postfix_id` (`email_security_get_message.response.200.result.postfix_id`; string, required) — The identifier of the message.
    - example: `"4Njp3P0STMz2c02Q"`
  - `properties` (`email_security_get_message.response.200.result.properties`; object, required) — Message processing properties.
    - `allowlisted_pattern` (`email_security_get_message.response.200.result.properties.allowlisted_pattern`; string, optional, nullable) — Pattern that allowlisted this message.
    - `allowlisted_pattern_type` (`email_security_get_message.response.200.result.properties.allowlisted_pattern_type`; string, optional, nullable) — Type of allowlist pattern.
      - one of `"quarantine_release"`, `"acceptable_sender"`, `"allowed_sender"`, `"allowed_recipient"`, `"domain_similarity"`, `"domain_recency"`, `"managed_acceptable_sender"`, `"outbound_ndr"`
    - `blocklisted_message` (`email_security_get_message.response.200.result.properties.blocklisted_message`; boolean, optional, nullable) — Whether message was blocklisted.
    - `blocklisted_pattern` (`email_security_get_message.response.200.result.properties.blocklisted_pattern`; string, optional, nullable) — Pattern that blocklisted this message.
    - `whitelisted_pattern_type` (`email_security_get_message.response.200.result.properties.whitelisted_pattern_type`; string, optional, nullable) — Legacy field for allowlist pattern type.
      - one of `"quarantine_release"`, `"acceptable_sender"`, `"allowed_sender"`, `"allowed_recipient"`, `"domain_similarity"`, `"domain_recency"`, `"managed_acceptable_sender"`, `"outbound_ndr"`
  - `ts` (`email_security_get_message.response.200.result.ts`; string, required, deprecated) — Deprecated, use `scanned_at` instead. End of life: November 1, 2026.
  - `alert_id` (`email_security_get_message.response.200.result.alert_id`; string, optional, nullable)
  - `delivery_mode` (`email_security_get_message.response.200.result.delivery_mode`; string, optional, nullable)
    - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"REVIEW_SUBMISSION"`, `"DMARC_UNVERIFIED"`, `"DMARC_FAILURE_REPORT"`, `"DMARC_AGGREGATE_REPORT"`, `"THREAT_INTEL_SUBMISSION"`, `"SIMULATION_SUBMISSION"`, `"API"`, `"RETRO_SCAN"`
  - `delivery_status` (`email_security_get_message.response.200.result.delivery_status`; array of string, optional, nullable)
    - one of `"delivered"`, `"moved"`, `"quarantined"`, `"rejected"`, `"deferred"`, `"bounced"`, `"queued"`, `"move_failed"`
  - `edf_hash` (`email_security_get_message.response.200.result.edf_hash`; string, optional, nullable)
  - `envelope_from` (`email_security_get_message.response.200.result.envelope_from`; string, optional, nullable)
  - `envelope_to` (`email_security_get_message.response.200.result.envelope_to`; array of string, optional, nullable)
  - `final_disposition` (`email_security_get_message.response.200.result.final_disposition`; string, optional, nullable) — The verdict Email Security assigns to a message.
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `findings` (`email_security_get_message.response.200.result.findings`; array of object, optional, nullable, deprecated) — Deprecated, use the `findings` field from `GET /investigate/{investigate_id}/detections` instead. End of life: November 1, 2026. Detection findings for this message.
    - `attachment` (`email_security_get_message.response.200.result.findings.attachment`; string, optional, nullable)
    - `detail` (`email_security_get_message.response.200.result.findings.detail`; string, optional, nullable)
    - `detection` (`email_security_get_message.response.200.result.findings.detection`; string, optional, nullable) — The verdict Email Security assigns to a message.
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `field` (`email_security_get_message.response.200.result.findings.field`; string, optional, nullable)
    - `name` (`email_security_get_message.response.200.result.findings.name`; string, optional, nullable)
    - `portion` (`email_security_get_message.response.200.result.findings.portion`; string, optional, nullable)
    - `reason` (`email_security_get_message.response.200.result.findings.reason`; string, optional, nullable)
    - `score` (`email_security_get_message.response.200.result.findings.score`; number, optional, nullable)
      - format: `double`
    - `value` (`email_security_get_message.response.200.result.findings.value`; string, optional, nullable)
  - `from` (`email_security_get_message.response.200.result.from`; string, optional, nullable)
  - `from_name` (`email_security_get_message.response.200.result.from_name`; string, optional, nullable)
  - `htmltext_structure_hash` (`email_security_get_message.response.200.result.htmltext_structure_hash`; string, optional, nullable)
  - `message_id` (`email_security_get_message.response.200.result.message_id`; string, optional, nullable)
  - `post_delivery_operations` (`email_security_get_message.response.200.result.post_delivery_operations`; array of string, optional, nullable) — Post-delivery operations performed on this message.
    - one of `"PREVIEW"`, `"QUARANTINE_RELEASE"`, `"SUBMISSION"`, `"MOVE"`
  - `postfix_id_outbound` (`email_security_get_message.response.200.result.postfix_id_outbound`; string, optional, nullable)
  - `replyto` (`email_security_get_message.response.200.result.replyto`; string, optional, nullable)
  - `scanned_at` (`email_security_get_message.response.200.result.scanned_at`; string, optional, nullable) — When the message was scanned (UTC).
    - format: `date-time`
  - `sent_at` (`email_security_get_message.response.200.result.sent_at`; string, optional, nullable) — When the message was sent (UTC).
    - format: `date-time`
  - `sent_date` (`email_security_get_message.response.200.result.sent_date`; string, optional, nullable)
  - `smtp_helo_server_ip` (`email_security_get_message.response.200.result.smtp_helo_server_ip`; string, optional, nullable)
  - `smtp_previous_hop_ip` (`email_security_get_message.response.200.result.smtp_previous_hop_ip`; string, optional, nullable)
  - `subject` (`email_security_get_message.response.200.result.subject`; string, optional, nullable)
  - `threat_categories` (`email_security_get_message.response.200.result.threat_categories`; array of string, optional, nullable)
  - `to` (`email_security_get_message.response.200.result.to`; array of string, optional, nullable)
  - `to_name` (`email_security_get_message.response.200.result.to_name`; array of string, optional, nullable)
  - `validation` (`email_security_get_message.response.200.result.validation`; one of, optional)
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
  - `x_originating_ip` (`email_security_get_message.response.200.result.x_originating_ip`; string, optional, nullable)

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

- `errors` (`email_security_get_message.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_message.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_message.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_message.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/methods/get/index.md
