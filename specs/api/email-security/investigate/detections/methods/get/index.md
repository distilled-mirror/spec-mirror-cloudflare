---
title: "Get message detection details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get message detection details

Path: API Reference › Email Security › Investigate › Detections

`GET /accounts/{account_id}/email-security/investigate/{investigate_id}/detections`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/{investigate_id}/detections`

Returns detection details such as threat categories and sender information for messages with a detection.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_message_detections.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `investigate_id` (`email_security_get_message_detections.path.investigate_id`; string, required) — Unique identifier for a message retrieved from investigation.
  - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`

## Code samples

### cf CLI

```cf
cf email-security investigate detections get <investigate-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/$INVESTIGATE_ID/detections \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const detection = await client.emailSecurity.investigate.detections.get(
  '4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(detection.validation);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
detection = client.email_security.investigate.detections.get(
    investigate_id="4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(detection.validation)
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
  detection, err := client.EmailSecurity.Investigate.Detections.Get(
    context.TODO(),
    "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    email_security.InvestigateDetectionGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", detection.Validation)
}

```

## Responses

### 200

Email message detection details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "action": "string",
    "attachments": [
      {
        "content_type": "string",
        "detection": "MALICIOUS",
        "encrypted": true,
        "filename": "string",
        "md5": "string",
        "name": "string",
        "sha1": "string",
        "sha256": "string",
        "size": 0
      }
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
    "headers": [
      {
        "name": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "href": "string",
        "text": "string"
      }
    ],
    "sender_info": {
      "as_name": "string",
      "as_number": 0,
      "geo": "string",
      "ip": "string",
      "pld": "string"
    },
    "threat_categories": [
      {
        "description": "string",
        "id": 0,
        "name": "string"
      }
    ],
    "validation": {
      "comment": "string",
      "dkim": "pass",
      "dmarc": "pass",
      "spf": "pass"
    }
  }
}
```

- `errors` (`email_security_get_message_detections.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message_detections.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message_detections.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_message_detections.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_message_detections.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_message_detections.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_message_detections.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message_detections.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message_detections.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_message_detections.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_message_detections.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_message_detections.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_message_detections.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_message_detections.response.200.result`; object, required)
  - `action` (`email_security_get_message_detections.response.200.result.action`; string, required)
  - `attachments` (`email_security_get_message_detections.response.200.result.attachments`; array of object, required)
    - `size` (`email_security_get_message_detections.response.200.result.attachments.size`; integer, required) — Size of the attachment in bytes.
      - minimum: `0`
    - `content_type` (`email_security_get_message_detections.response.200.result.attachments.content_type`; string, optional, nullable) — MIME type of the attachment.
    - `detection` (`email_security_get_message_detections.response.200.result.attachments.detection`; string, optional, nullable) — Detection result for this attachment.
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `encrypted` (`email_security_get_message_detections.response.200.result.attachments.encrypted`; boolean, optional, nullable) — Whether the attachment is encrypted.
    - `filename` (`email_security_get_message_detections.response.200.result.attachments.filename`; string, optional, nullable) — Name of the attached file.
    - `md5` (`email_security_get_message_detections.response.200.result.attachments.md5`; string, optional, nullable) — MD5 hash of the attachment.
    - `name` (`email_security_get_message_detections.response.200.result.attachments.name`; string, optional, nullable) — Attachment name (alternative to filename).
    - `sha1` (`email_security_get_message_detections.response.200.result.attachments.sha1`; string, optional, nullable) — SHA1 hash of the attachment.
    - `sha256` (`email_security_get_message_detections.response.200.result.attachments.sha256`; string, optional, nullable) — SHA256 hash of the attachment.
  - `findings` (`email_security_get_message_detections.response.200.result.findings`; array of object, required, nullable)
    - `attachment` (`email_security_get_message_detections.response.200.result.findings.attachment`; string, optional, nullable)
    - `detail` (`email_security_get_message_detections.response.200.result.findings.detail`; string, optional, nullable)
    - `detection` (`email_security_get_message_detections.response.200.result.findings.detection`; string, optional, nullable) — Detection result associated with this finding.
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `field` (`email_security_get_message_detections.response.200.result.findings.field`; string, optional, nullable)
    - `name` (`email_security_get_message_detections.response.200.result.findings.name`; string, optional, nullable)
    - `portion` (`email_security_get_message_detections.response.200.result.findings.portion`; string, optional, nullable)
    - `reason` (`email_security_get_message_detections.response.200.result.findings.reason`; string, optional, nullable)
    - `score` (`email_security_get_message_detections.response.200.result.findings.score`; number, optional, nullable)
      - format: `double`
    - `value` (`email_security_get_message_detections.response.200.result.findings.value`; string, optional, nullable)
  - `headers` (`email_security_get_message_detections.response.200.result.headers`; array of object, required)
    - `name` (`email_security_get_message_detections.response.200.result.headers.name`; string, required)
    - `value` (`email_security_get_message_detections.response.200.result.headers.value`; string, required)
  - `links` (`email_security_get_message_detections.response.200.result.links`; array of object, required)
    - `href` (`email_security_get_message_detections.response.200.result.links.href`; string, required)
    - `text` (`email_security_get_message_detections.response.200.result.links.text`; string, optional, nullable)
  - `sender_info` (`email_security_get_message_detections.response.200.result.sender_info`; object, required)
    - `as_name` (`email_security_get_message_detections.response.200.result.sender_info.as_name`; string, optional, nullable) — The name of the autonomous system.
    - `as_number` (`email_security_get_message_detections.response.200.result.sender_info.as_number`; integer, optional, nullable) — The number of the autonomous system.
    - `geo` (`email_security_get_message_detections.response.200.result.sender_info.geo`; string, optional, nullable)
    - `ip` (`email_security_get_message_detections.response.200.result.sender_info.ip`; string, optional, nullable)
    - `pld` (`email_security_get_message_detections.response.200.result.sender_info.pld`; string, optional, nullable)
  - `threat_categories` (`email_security_get_message_detections.response.200.result.threat_categories`; array of object, required)
    - `description` (`email_security_get_message_detections.response.200.result.threat_categories.description`; string, optional, nullable)
    - `id` (`email_security_get_message_detections.response.200.result.threat_categories.id`; integer, optional)
    - `name` (`email_security_get_message_detections.response.200.result.threat_categories.name`; string, optional, nullable)
  - `validation` (`email_security_get_message_detections.response.200.result.validation`; object, required)
    - `comment` (`email_security_get_message_detections.response.200.result.validation.comment`; string, optional, nullable)
    - `dkim` (`email_security_get_message_detections.response.200.result.validation.dkim`; string, optional, nullable)
      - one of `"pass"`, `"neutral"`, `"fail"`, `"error"`, `"none"`
    - `dmarc` (`email_security_get_message_detections.response.200.result.validation.dmarc`; string, optional, nullable)
      - one of `"pass"`, `"neutral"`, `"fail"`, `"error"`, `"none"`
    - `spf` (`email_security_get_message_detections.response.200.result.validation.spf`; string, optional, nullable)
      - one of `"pass"`, `"neutral"`, `"fail"`, `"error"`, `"none"`
  - `final_disposition` (`email_security_get_message_detections.response.200.result.final_disposition`; string, optional, nullable) — The verdict Email Security assigns to a message.
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`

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

- `errors` (`email_security_get_message_detections.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_message_detections.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_message_detections.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_message_detections.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/detections/methods/get/index.md
