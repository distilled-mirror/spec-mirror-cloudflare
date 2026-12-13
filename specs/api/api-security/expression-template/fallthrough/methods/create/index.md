---
title: "Generate a fallthrough WAF expression template"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate a fallthrough WAF expression template

> **Deprecated.**

Path: API Reference › API Security › Expression Template › Fallthrough

`POST /zones/{zone_id}/api_gateway/expression-template/fallthrough`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/expression-template/fallthrough`

Generates a WAF expression template that matches fallthrough traffic for the supplied API hosts. This operation is deprecated and should not be used for new integrations.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-expression-templates-fallthrough.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `hosts` (`api-shield-expression-templates-fallthrough.hosts`; array of string, required) — List of hosts to be targeted in the expression
  - example: `["{zone}.domain1.tld","domain2.tld"]`

## Example request

```json
{
  "hosts": [
    "{zone}.domain1.tld",
    "domain2.tld"
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/expression-template/fallthrough \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hosts":["{zone}.domain1.tld","domain2.tld"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const fallthrough = await client.apiGateway.expressionTemplate.fallthrough.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  hosts: ['{zone}.domain1.tld', 'domain2.tld'],
});

console.log(fallthrough.expression);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
fallthrough = client.api_gateway.expression_template.fallthrough.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    hosts=["{zone}.domain1.tld", "domain2.tld"],
)
print(fallthrough.expression)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  fallthrough_, err := client.APIGateway.ExpressionTemplate.Fallthrough.New(context.TODO(), api_gateway.ExpressionTemplateFallthroughNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Hosts: cloudflare.F([]string{"{zone}.domain1.tld", "domain2.tld"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", fallthrough_.Expression)
}

```

## Responses

### 200

Generate fallthrough WAF expression template response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "expression": "(cf.api_gateway.fallthrough_detected)",
    "title": "Fallthrough Expression for [zone.domain.tld]"
  }
}
```

- `errors` (`api-shield-expression-templates-fallthrough.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-expression-templates-fallthrough.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-expression-templates-fallthrough.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-expression-templates-fallthrough.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-expression-templates-fallthrough.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-expression-templates-fallthrough.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-expression-templates-fallthrough.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-expression-templates-fallthrough.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-expression-templates-fallthrough.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-expression-templates-fallthrough.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-expression-templates-fallthrough.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-expression-templates-fallthrough.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-expression-templates-fallthrough.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-expression-templates-fallthrough.response.200.result`; object, required)
  - `expression` (`api-shield-expression-templates-fallthrough.response.200.result.expression`; string, required) — WAF Expression for fallthrough
    - example: `"(cf.api_gateway.fallthrough_detected)"`
  - `title` (`api-shield-expression-templates-fallthrough.response.200.result.title`; string, required) — Title for the expression
    - example: `"Fallthrough Expression for [zone.domain.tld]"`

### 4XX

Generate fallthrough WAF expression template failure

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

- `errors` (`api-shield-expression-templates-fallthrough.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-expression-templates-fallthrough.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-expression-templates-fallthrough.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-expression-templates-fallthrough.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/expression-template/fallthrough/methods/create/index.md
