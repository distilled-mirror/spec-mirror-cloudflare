---
title: "Get bot details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get bot details

Path: API Reference › Radar › Bots

`GET /radar/bots/{bot_slug}`

URL: `https://api.cloudflare.com/client/v4/radar/bots/{bot_slug}`

Retrieves the requested bot information.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `bot_slug` (`radar-get-bot-details.path.bot_slug`; string, required) — Bot slug.
  - maxLength: `100` · example: `"gptbot"`

## Query parameters

- `format` (`radar-get-bot-details.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bots get <bot-slug>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bots/$BOT_SLUG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bot = await client.radar.bots.get('gptbot');

console.log(bot.bot);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bot = client.radar.bots.get(
    bot_slug="gptbot",
)
print(bot.bot)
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
  bot, err := client.Radar.Bots.Get(
    context.TODO(),
    "gptbot",
    radar.BotGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bot.Bot)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "bot": {
      "accessLevel": "DIRECT",
      "categories": [
        "AI_CRAWLER"
      ],
      "category": "AI_CRAWLER",
      "contentUse": "full",
      "description": "OpenAI/ChatGPT's web crawler",
      "documentationUrl": "https://platform.openai.com/docs/bots",
      "kind": "AGENT",
      "name": "GPTBot",
      "operator": "OpenAI",
      "operatorUrl": "https://platform.openai.com/docs/bots",
      "operatorWebsiteUrl": "https://openai.com",
      "signatureAgentUrl": "https://example.com/signature-agent",
      "slug": "gptbot",
      "userAgentPatterns": [
        "GPTBot"
      ],
      "userAgents": [
        "GPTBot"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-bot-details.response.200.result`; object, required)
  - `bot` (`radar-get-bot-details.response.200.result.bot`; object, required)
    - `accessLevel` (`radar-get-bot-details.response.200.result.bot.accessLevel`; string, required, nullable) — Who can operate the bot: DIRECT bots reach origins under their own identity, while INTERMEDIARY bots forward requests on behalf of another agent or a person.
      - example: `"DIRECT"`
    - `categories` (`radar-get-bot-details.response.200.result.bot.categories`; array of string, required) — The categories of the bot.
    - `category` (`radar-get-bot-details.response.200.result.bot.category`; string, required, deprecated) — The category of the bot. Deprecated: use `categories`.
      - example: `"AI_CRAWLER"`
    - `contentUse` (`radar-get-bot-details.response.200.result.bot.contentUse`; string, required, nullable) — How the bot uses the content it fetches (e.g., immediate, reference or full).
      - example: `"full"`
    - `description` (`radar-get-bot-details.response.200.result.bot.description`; string, required) — A summary for the bot (e.g., purpose).
      - example: `"OpenAI/ChatGPT's web crawler"`
    - `documentationUrl` (`radar-get-bot-details.response.200.result.bot.documentationUrl`; string, required, nullable) — The link to the bot documentation.
      - example: `"https://platform.openai.com/docs/bots"`
    - `kind` (`radar-get-bot-details.response.200.result.bot.kind`; string, required, deprecated) — The kind of the bot.
      - example: `"AGENT"`
    - `name` (`radar-get-bot-details.response.200.result.bot.name`; string, required) — The name of the bot.
      - example: `"GPTBot"`
    - `operator` (`radar-get-bot-details.response.200.result.bot.operator`; string, required) — The organization that owns and operates the bot.
      - example: `"OpenAI"`
    - `operatorUrl` (`radar-get-bot-details.response.200.result.bot.operatorUrl`; string, required, deprecated) — The link to the bot documentation. Deprecated: use `documentationUrl`.
      - example: `"https://platform.openai.com/docs/bots"`
    - `operatorWebsiteUrl` (`radar-get-bot-details.response.200.result.bot.operatorWebsiteUrl`; string, required, nullable) — The link to the operator's website.
      - example: `"https://openai.com"`
    - `slug` (`radar-get-bot-details.response.200.result.bot.slug`; string, required) — A kebab-case identifier derived from the bot name.
      - example: `"gptbot"`
    - `userAgentPatterns` (`radar-get-bot-details.response.200.result.bot.userAgentPatterns`; array of string, required)
    - `userAgents` (`radar-get-bot-details.response.200.result.bot.userAgents`; array of string, required)
    - `signatureAgentUrl` (`radar-get-bot-details.response.200.result.bot.signatureAgentUrl`; string, optional, nullable) — The URL of the agent's [Web Bot Auth](https://blog.cloudflare.com/web-bot-auth/) resource. Null for bots not verified via request signature.
      - example: `"https://example.com/signature-agent"`
- `success` (`radar-get-bot-details.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-bot-details.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bots/methods/get/index.md
