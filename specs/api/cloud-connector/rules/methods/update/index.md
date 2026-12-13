---
title: "Put Rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Put Rules

Path: API Reference › Cloud Connector › Rules

`PUT /zones/{zone_id}/cloud_connector/rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cloud_connector/rules`

Updates Cloud Connector rules for a zone, replacing the existing rule configuration.

Accepted token permissions (at least one required): `Cloud Connector Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cloud-conenctor-rules-put.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `description` (`zone-cloud-conenctor-rules-put.description`; string, optional)
  - example: `"Rule description"`
- `enabled` (`zone-cloud-conenctor-rules-put.enabled`; boolean, optional)
  - example: `true`
- `expression` (`zone-cloud-conenctor-rules-put.expression`; string, optional)
  - example: `"http.cookie eq \"a=b\""`
- `id` (`zone-cloud-conenctor-rules-put.id`; string, optional)
  - example: `"95c365e17e1b46599cd99e5b231fac4e"`
- `parameters` (`zone-cloud-conenctor-rules-put.parameters`; object, optional) — Parameters of Cloud Connector Rule
  - `host` (`zone-cloud-conenctor-rules-put.parameters.host`; string, optional) — Host to perform Cloud Connection to
    - example: `"examplebucket.s3.eu-north-1.amazonaws.com"`
- `provider` (`zone-cloud-conenctor-rules-put.provider`; string, optional) — Cloud Provider type
  - one of `"aws_s3"`, `"cloudflare_r2"`, `"gcp_storage"`, `"azure_storage"`, `"oci_storage"` · example: `"aws_s3"`

## Example request

```json
[
  {
    "description": "Rule description",
    "enabled": true,
    "expression": "http.cookie eq \"a=b\"",
    "id": "95c365e17e1b46599cd99e5b231fac4e",
    "parameters": {
      "host": "examplebucket.s3.eu-north-1.amazonaws.com"
    },
    "provider": "aws_s3"
  }
]
```

## Code samples

### cf CLI

```cf
cf cloud-connector rules update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cloud_connector/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ruleUpdateResponse of client.cloudConnector.rules.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  rules: [{}],
})) {
  console.log(ruleUpdateResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.cloud_connector.rules.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    rules=[{}],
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
  "github.com/cloudflare/cloudflare-go/cloud_connector"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.CloudConnector.Rules.Update(context.TODO(), cloud_connector.RuleUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Rules: []cloud_connector.RuleUpdateParamsRule{cloud_connector.RuleUpdateParamsRule{

    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_cloud_connector_rules" "example_cloud_connector_rules" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  rules = [{
    id = "95c365e17e1b46599cd99e5b231fac4e"
    description = "Rule description"
    enabled = true
    expression = "http.cookie eq \"a=b\""
    parameters = {
      host = "examplebucket.s3.eu-north-1.amazonaws.com"
    }
    cloud_connector_rules_provider = "aws_s3"
  }]
}

# Import an existing cloudflare_cloud_connector_rules:
# terraform import cloudflare_cloud_connector_rules.example '<zone_id>'
```

## Responses

### 200

Cloud Connector rules response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "description": "Rule description",
      "enabled": true,
      "expression": "http.cookie eq \"a=b\"",
      "id": "95c365e17e1b46599cd99e5b231fac4e",
      "parameters": {
        "host": "examplebucket.s3.eu-north-1.amazonaws.com"
      },
      "provider": "aws_s3"
    }
  ]
}
```

- `errors` (`zone-cloud-conenctor-rules-put.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cloud-conenctor-rules-put.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cloud-conenctor-rules-put.response.200.errors.message`; string, required)
  - `documentation_url` (`zone-cloud-conenctor-rules-put.response.200.errors.documentation_url`; string, optional)
  - `source` (`zone-cloud-conenctor-rules-put.response.200.errors.source`; object, optional)
    - `pointer` (`zone-cloud-conenctor-rules-put.response.200.errors.source.pointer`; string, optional)
- `messages` (`zone-cloud-conenctor-rules-put.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cloud-conenctor-rules-put.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cloud-conenctor-rules-put.response.200.messages.message`; string, required)
  - `documentation_url` (`zone-cloud-conenctor-rules-put.response.200.messages.documentation_url`; string, optional)
  - `source` (`zone-cloud-conenctor-rules-put.response.200.messages.source`; object, optional)
    - `pointer` (`zone-cloud-conenctor-rules-put.response.200.messages.source.pointer`; string, optional)
- `success` (`zone-cloud-conenctor-rules-put.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cloud-conenctor-rules-put.response.200.result`; array of object, optional) — List of Cloud Connector rules
  - `description` (`zone-cloud-conenctor-rules-put.response.200.result.description`; string, optional)
    - example: `"Rule description"`
  - `enabled` (`zone-cloud-conenctor-rules-put.response.200.result.enabled`; boolean, optional)
    - example: `true`
  - `expression` (`zone-cloud-conenctor-rules-put.response.200.result.expression`; string, optional)
    - example: `"http.cookie eq \"a=b\""`
  - `id` (`zone-cloud-conenctor-rules-put.response.200.result.id`; string, optional)
    - example: `"95c365e17e1b46599cd99e5b231fac4e"`
  - `parameters` (`zone-cloud-conenctor-rules-put.response.200.result.parameters`; object, optional) — Parameters of Cloud Connector Rule
    - `host` (`zone-cloud-conenctor-rules-put.response.200.result.parameters.host`; string, optional) — Host to perform Cloud Connection to
      - example: `"examplebucket.s3.eu-north-1.amazonaws.com"`
  - `provider` (`zone-cloud-conenctor-rules-put.response.200.result.provider`; string, optional) — Cloud Provider type
    - one of `"aws_s3"`, `"cloudflare_r2"`, `"gcp_storage"`, `"azure_storage"`, `"oci_storage"` · example: `"aws_s3"`

### 4XX

Cloud Connector response failure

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

- `errors` (`zone-cloud-conenctor-rules-put.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cloud-conenctor-rules-put.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cloud-conenctor-rules-put.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cloud-conenctor-rules-put.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Cloud Connector response failure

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

- `errors` (`zone-cloud-conenctor-rules-put.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cloud-conenctor-rules-put.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cloud-conenctor-rules-put.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cloud-conenctor-rules-put.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloud-connector/rules/methods/update/index.md
