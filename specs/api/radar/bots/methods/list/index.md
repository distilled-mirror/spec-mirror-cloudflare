---
title: "List bots"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List bots

Path: API Reference › Radar › Bots

`GET /radar/bots`

URL: `https://api.cloudflare.com/client/v4/radar/bots`

Retrieves a list of bots.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-bots.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-bots.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `botCategory` (`radar-get-bots.query.botCategory`; string, optional) — Filters results by bot category. `ACCESSIBILITY`, `AGGREGATOR`, `AI_SEARCH`, `ARCHIVER`, `SOCIAL_MEDIA_MARKETING` and `WEBHOOKS` are deprecated legacy categories that match only that exact category.
  - one of `"ACADEMIC_RESEARCH"`, `"ADVERTISING_AND_MARKETING"`, `"AI_ASSISTANT"`, `"AI_CRAWLER"`, `"COMMERCE"`, `"FEED_FETCHER"`, `"MONITORING_AND_ANALYTICS"`, `"OTHER"`, `"PAGE_PREVIEW"`, `"SEARCH_ENGINE_CRAWLER"`, `"SEARCH_ENGINE_OPTIMIZATION"`, `"SECURITY"`, `"ACCESSIBILITY"`, `"AGGREGATOR"`, `"AI_SEARCH"`, `"ARCHIVER"`, `"SOCIAL_MEDIA_MARKETING"`, `"WEBHOOKS"`
- `botOperator` (`radar-get-bots.query.botOperator`; string, optional) — Filters results by bot operator.
  - maxLength: `100`
- `kind` (`radar-get-bots.query.kind`; string, optional, deprecated) — Filters results by bot kind. Deprecated: the Verified Bot / Signed Agent distinction is being removed.
  - one of `"AGENT"`, `"BOT"`
- `botVerificationStatus` (`radar-get-bots.query.botVerificationStatus`; string, optional) — Filters results by bot verification status.
  - one of `"VERIFIED"`
- `format` (`radar-get-bots.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bots list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bots \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bots = await client.radar.bots.list();

console.log(bots.bots);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bots = client.radar.bots.list()
print(bots.bots)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bots, err := client.Radar.Bots.List(context.TODO(), radar.BotListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bots.Bots)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "bots": [
      {
        "accessLevel": "DIRECT",
        "categories": [
          "AI_CRAWLER"
        ],
        "category": "AI_CRAWLER",
        "contentUse": "full",
        "description": "OpenAI/ChatGPT's web crawler",
        "kind": "AGENT",
        "name": "GPTBot",
        "operator": "OpenAI",
        "slug": "gptbot",
        "userAgentPatterns": [
          "GPTBot"
        ]
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-bots.response.200.result`; object, required)
  - `bots` (`radar-get-bots.response.200.result.bots`; array of object, required)
    - `accessLevel` (`radar-get-bots.response.200.result.bots.accessLevel`; string, required, nullable) — Who can operate the bot: DIRECT bots reach origins under their own identity, while INTERMEDIARY bots forward requests on behalf of another agent or a person.
      - example: `"DIRECT"`
    - `categories` (`radar-get-bots.response.200.result.bots.categories`; array of string, required) — The categories of the bot.
    - `category` (`radar-get-bots.response.200.result.bots.category`; string, required, deprecated) — The category of the bot. Deprecated: use `categories`.
      - example: `"AI_CRAWLER"`
    - `contentUse` (`radar-get-bots.response.200.result.bots.contentUse`; string, required, nullable) — How the bot uses the content it fetches (e.g., immediate, reference or full).
      - example: `"full"`
    - `description` (`radar-get-bots.response.200.result.bots.description`; string, required) — A summary for the bot (e.g., purpose).
      - example: `"OpenAI/ChatGPT's web crawler"`
    - `kind` (`radar-get-bots.response.200.result.bots.kind`; string, required, deprecated) — The kind of the bot.
      - example: `"AGENT"`
    - `name` (`radar-get-bots.response.200.result.bots.name`; string, required) — The name of the bot.
      - example: `"GPTBot"`
    - `operator` (`radar-get-bots.response.200.result.bots.operator`; string, required) — The organization that owns and operates the bot.
      - example: `"OpenAI"`
    - `slug` (`radar-get-bots.response.200.result.bots.slug`; string, required) — A kebab-case identifier derived from the bot name.
      - example: `"gptbot"`
    - `userAgentPatterns` (`radar-get-bots.response.200.result.bots.userAgentPatterns`; array of string, required)
- `success` (`radar-get-bots.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-bots.response.400.errors`; array of object, required)
  - `message` (`radar-get-bots.response.400.errors.message`; string, required)
- `result` (`radar-get-bots.response.400.result`; object, required)
- `success` (`radar-get-bots.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bots/methods/list/index.md
