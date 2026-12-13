---
title: "Get Threat Signals article content"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals article content

Path: API Reference › Cloudforce One › Threat Signals › Articles

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/content`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/content`

Retrieves the stored content of a Threat Signals article, unchanged. Depending on how the article was captured from its source, the content is HTML, Markdown, or plain text. The format parameter sets only the response Content-Type; it does not convert the content.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleContentGet.path.account_id`; string, required)
- `article_id` (`rssArticleContentGet.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Query parameters

- `format` (`rssArticleContentGet.query.format`; string, optional) — Response Content-Type: text (the default) for text/plain or html for text/html. Neither value converts the content. html is deprecated; use text.
  - one of `"text"`, `"html"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles get-content <article-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/content \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const content = await client.cloudforceOne.threatSignals.articles.content.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
content = client.cloudforce_one.threat_signals.articles.content.get(
    article_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(content)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  content, err := client.CloudforceOne.ThreatSignals.Articles.Content.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalArticleContentGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", content)
}

```

## Responses

### 200

Threat Signals response.

#### Body (text/html)

Type: `string`

##### Example

```text
string
```

#### Body (text/plain)

Type: `string`

##### Example

```text
string
```

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/get-content/index.md
