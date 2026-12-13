---
title: "Bulk get robots.txt rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Bulk get robots.txt rules

Path: API Reference › AI Audit › Robots

`POST /zones/{zone_id}/ai-audit/robots/bulk`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ai-audit/robots/bulk`

Fetches and parses robots.txt files for multiple domains within a zone in a single request. Each domain must belong to the specified zone. Results are keyed by hostname.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ai-audit-bulk-get-robots.path.zone_id`; string, required) — Identifier of the zone.

## Request body

_Required._

Type: `array<string>`

- example: `["example.com","blog.example.com"]`

## Example request

```json
[
  "example.com",
  "blog.example.com"
]
```

## Code samples

### cf CLI

```cf
cf ai-audit robots bulk-get
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ai-audit/robots/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '["example.com","blog.example.com"]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiAudit.robots.bulkGet({
  zone_id: 'zone_id',
  body: ['example.com', 'blog.example.com'],
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_audit.robots.bulk_get(
    zone_id="zone_id",
    body=["example.com", "blog.example.com"],
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_audit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AIAudit.Robots.BulkGet(context.TODO(), ai_audit.RobotBulkGetParams{
    ZoneID: cloudflare.F("zone_id"),
    Body: []string{"example.com", "blog.example.com"},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Successful response with parsed robots.txt rules keyed by hostname.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "property1": {
      "sitemaps": [
        "string"
      ],
      "status": 0,
      "userAgents": {
        "property1": {
          "allow": [
            "string"
          ],
          "contentSignals": {
            "ai-input": "yes",
            "ai-train": "yes",
            "search": "yes"
          },
          "crawlDelay": 0,
          "disallow": [
            "string"
          ]
        },
        "property2": {
          "allow": [
            "string"
          ],
          "contentSignals": {
            "ai-input": "yes",
            "ai-train": "yes",
            "search": "yes"
          },
          "crawlDelay": 0,
          "disallow": [
            "string"
          ]
        }
      }
    },
    "property2": {
      "sitemaps": [
        "string"
      ],
      "status": 0,
      "userAgents": {
        "property1": {
          "allow": [
            "string"
          ],
          "contentSignals": {
            "ai-input": "yes",
            "ai-train": "yes",
            "search": "yes"
          },
          "crawlDelay": 0,
          "disallow": [
            "string"
          ]
        },
        "property2": {
          "allow": [
            "string"
          ],
          "contentSignals": {
            "ai-input": "yes",
            "ai-train": "yes",
            "search": "yes"
          },
          "crawlDelay": 0,
          "disallow": [
            "string"
          ]
        }
      }
    }
  }
}
```

- `errors` (`ai-audit-bulk-get-robots.response.200.errors`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.200.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.200.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.200.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.200.success`; boolean, required)
  - example: `true`
- `result` (`ai-audit-bulk-get-robots.response.200.result`; map of ai-audit\_robots\_rules, optional) — Map of hostname to parsed robots.txt rules.

### 400

Bad request (invalid domains, exceeds 25-domain limit, or domain not in zone).

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ai-audit-bulk-get-robots.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-bulk-get-robots.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.400.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.400.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.400.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.400.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-bulk-get-robots.response.400.result`; object, optional, nullable)

### 401

Unauthorized (missing or invalid authentication).

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ai-audit-bulk-get-robots.response.401.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-bulk-get-robots.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.401.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.401.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.401.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.401.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-bulk-get-robots.response.401.result`; object, optional, nullable)

### 403

Forbidden (insufficient permissions or entitlement).

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ai-audit-bulk-get-robots.response.403.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-bulk-get-robots.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.403.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.403.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.403.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.403.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-bulk-get-robots.response.403.result`; object, optional, nullable)

### 404

Domain not found.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ai-audit-bulk-get-robots.response.404.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-bulk-get-robots.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.404.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.404.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.404.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.404.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.404.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-bulk-get-robots.response.404.result`; object, optional, nullable)

### 408

Request timeout (bulk fetch exceeded global timeout).

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ai-audit-bulk-get-robots.response.408.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-bulk-get-robots.response.408.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.408.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.408.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.408.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.408.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.408.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-bulk-get-robots.response.408.result`; object, optional, nullable)

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ai-audit-bulk-get-robots.response.500.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-bulk-get-robots.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.500.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.500.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.500.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.500.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-bulk-get-robots.response.500.result`; object, optional, nullable)

### 503

Upstream authentication service unavailable.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ai-audit-bulk-get-robots.response.503.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-bulk-get-robots.response.503.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.503.errors.message`; string, required)
- `messages` (`ai-audit-bulk-get-robots.response.503.messages`; array of object, required)
  - `code` (`ai-audit-bulk-get-robots.response.503.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-bulk-get-robots.response.503.messages.message`; string, required)
- `success` (`ai-audit-bulk-get-robots.response.503.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-bulk-get-robots.response.503.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/ai-audit/robots/methods/bulk-get/index.md
