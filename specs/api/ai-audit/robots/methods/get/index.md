---
title: "Get robots.txt rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get robots.txt rules

Path: API Reference › AI Audit › Robots

`GET /zones/{zone_id}/ai-audit/robots`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ai-audit/robots`

Fetches and parses the robots.txt file for a zone or a specific subdomain within the zone. Returns parsed user-agent rules, content signals, and sitemaps.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ai-audit-get-robots.path.zone_id`; string, required) — Identifier of the zone.

## Query parameters

- `subdomain` (`ai-audit-get-robots.query.subdomain`; string, optional) — Optional subdomain to fetch robots.txt for. If omitted, fetches robots.txt for the zone apex domain.

## Code samples

### cf CLI

```cf
cf ai-audit robots get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ai-audit/robots \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const robot = await client.aiAudit.robots.get({ zone_id: 'zone_id' });

console.log(robot.userAgents);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
robot = client.ai_audit.robots.get(
    zone_id="zone_id",
)
print(robot.user_agents)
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
  robot, err := client.AIAudit.Robots.Get(context.TODO(), ai_audit.RobotGetParams{
    ZoneID: cloudflare.F("zone_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", robot.UserAgents)
}

```

## Responses

### 200

Successful response with parsed robots.txt rules.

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
```

- `errors` (`ai-audit-get-robots.response.200.errors`; array of object, required)
  - `code` (`ai-audit-get-robots.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.200.errors.message`; string, required)
- `messages` (`ai-audit-get-robots.response.200.messages`; array of object, required)
  - `code` (`ai-audit-get-robots.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.200.messages.message`; string, required)
- `success` (`ai-audit-get-robots.response.200.success`; boolean, required)
  - example: `true`
- `result` (`ai-audit-get-robots.response.200.result`; object, optional) — Parsed robots.txt rules for a single domain.
  - `userAgents` (`ai-audit-get-robots.response.200.result.userAgents`; map of ai-audit\_user\_agent\_rules, required) — Map of user-agent string to its parsed rules.
  - `sitemaps` (`ai-audit-get-robots.response.200.result.sitemaps`; array of string, optional) — List of sitemap URLs found in robots.txt.
  - `status` (`ai-audit-get-robots.response.200.result.status`; integer, optional) — HTTP status code from fetching the robots.txt file.

### 400

Bad request (invalid subdomain or missing parameters).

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

- `errors` (`ai-audit-get-robots.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-get-robots.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.400.errors.message`; string, required)
- `messages` (`ai-audit-get-robots.response.400.messages`; array of object, required)
  - `code` (`ai-audit-get-robots.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.400.messages.message`; string, required)
- `success` (`ai-audit-get-robots.response.400.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-get-robots.response.400.result`; object, optional, nullable)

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

- `errors` (`ai-audit-get-robots.response.401.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-get-robots.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.401.errors.message`; string, required)
- `messages` (`ai-audit-get-robots.response.401.messages`; array of object, required)
  - `code` (`ai-audit-get-robots.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.401.messages.message`; string, required)
- `success` (`ai-audit-get-robots.response.401.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-get-robots.response.401.result`; object, optional, nullable)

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

- `errors` (`ai-audit-get-robots.response.403.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-get-robots.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.403.errors.message`; string, required)
- `messages` (`ai-audit-get-robots.response.403.messages`; array of object, required)
  - `code` (`ai-audit-get-robots.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.403.messages.message`; string, required)
- `success` (`ai-audit-get-robots.response.403.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-get-robots.response.403.result`; object, optional, nullable)

### 404

Domain not found or robots.txt not found.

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

- `errors` (`ai-audit-get-robots.response.404.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-get-robots.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.404.errors.message`; string, required)
- `messages` (`ai-audit-get-robots.response.404.messages`; array of object, required)
  - `code` (`ai-audit-get-robots.response.404.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.404.messages.message`; string, required)
- `success` (`ai-audit-get-robots.response.404.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-get-robots.response.404.result`; object, optional, nullable)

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

- `errors` (`ai-audit-get-robots.response.500.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-get-robots.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.500.errors.message`; string, required)
- `messages` (`ai-audit-get-robots.response.500.messages`; array of object, required)
  - `code` (`ai-audit-get-robots.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.500.messages.message`; string, required)
- `success` (`ai-audit-get-robots.response.500.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-get-robots.response.500.result`; object, optional, nullable)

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

- `errors` (`ai-audit-get-robots.response.503.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`ai-audit-get-robots.response.503.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.503.errors.message`; string, required)
- `messages` (`ai-audit-get-robots.response.503.messages`; array of object, required)
  - `code` (`ai-audit-get-robots.response.503.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-audit-get-robots.response.503.messages.message`; string, required)
- `success` (`ai-audit-get-robots.response.503.success`; boolean, required)
  - one of `false` · example: `false`
- `result` (`ai-audit-get-robots.response.503.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/ai-audit/robots/methods/get/index.md
