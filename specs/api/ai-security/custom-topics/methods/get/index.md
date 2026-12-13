---
title: "Get the AI Security for Apps custom topics of a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the AI Security for Apps custom topics of a zone.

Path: API Reference › AI Security › Custom Topics

`GET /zones/{zone_id}/ai-security/custom-topics`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ai-security/custom-topics`

Get the custom topic categories defined for the zone. While AI Security for Apps is enabled, it scores every incoming prompt against these topics and writes the scores to the `cf.llm.prompt.custom_topic_categories` field, keyed by topic label. Topics can be configured while the detection is disabled, but no prompt is scored until you enable it.

Accepted token permissions (at least one required): `Firewall for AI Write`, `Firewall for AI Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`ai-security-custom-topics-get.path.zone_id`; string, required) — Defines the zone.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ai-security custom-topics get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ai-security/custom-topics \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customTopic = await client.aiSecurity.customTopics.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(customTopic.topics);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_topic = client.ai_security.custom_topics.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(custom_topic.topics)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customTopic, err := client.AISecurity.CustomTopics.Get(context.TODO(), ai_security.CustomTopicGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customTopic.Topics)
}

```

### Terraform

```terraform
resource "cloudflare_ai_security_custom_topics" "example_ai_security_custom_topics" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  topics = [{
    label = "credit-cards"
    topic = "credit card numbers"
  }]
}

# Import an existing cloudflare_ai_security_custom_topics:
# terraform import cloudflare_ai_security_custom_topics.example '<zone_id>'

data "cloudflare_ai_security_custom_topics" "example_ai_security_custom_topics" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get AI Security for Apps custom topics response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "topics": [
      {
        "label": "credit-cards",
        "topic": "credit card numbers"
      }
    ]
  },
  "success": true
}
```

- `errors` (`ai-security-custom-topics-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ai-security-custom-topics-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-security-custom-topics-get.response.200.errors.message`; string, required)
- `messages` (`ai-security-custom-topics-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ai-security-custom-topics-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-security-custom-topics-get.response.200.messages.message`; string, required)
- `result` (`ai-security-custom-topics-get.response.200.result`; object, required)
  - `topics` (`ai-security-custom-topics-get.response.200.result.topics`; array of object, optional) — Custom topic categories for AI Security for Apps content detection.
    - `label` (`ai-security-custom-topics-get.response.200.result.topics.label`; string, required) — Unique label identifier. Must contain only lowercase letters (a–z), digits (0–9), and hyphens.
      - maxLength: `20` · minLength: `2` · pattern: `^[a-z0-9-]+$` · example: `"credit-cards"`
    - `topic` (`ai-security-custom-topics-get.response.200.result.topics.topic`; string, required) — Description of the topic category. Must contain 2–50 UTF-8 bytes. Text in any language is supported, including spaces, numbers, punctuation, and symbols. Tabs, line breaks, invalid text, and invisible formatting characters are not allowed.
      - example: `"credit card numbers"`
- `success` (`ai-security-custom-topics-get.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get AI Security for Apps custom topics failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 13900,
      "message": "internal server error"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`ai-security-custom-topics-get.response.4XX.errors`; array of object, required)
  - example: `[{"code":13900,"message":"internal server error"}]`
- `messages` (`ai-security-custom-topics-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ai-security-custom-topics-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ai-security-custom-topics-get.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-security/custom-topics/methods/get/index.md
