---
title: "Task Search"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Task Search

Path: API Reference › AI › Tasks

`GET /accounts/{account_id}/ai/tasks/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/tasks/search`

Searches Workers AI models by task type (e.g., text-generation, embeddings).

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-search-task.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ai tasks list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/tasks/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const taskListResponse of client.ai.tasks.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(taskListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai.tasks.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.AI.Tasks.List(context.TODO(), ai.TaskListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns a list of tasks

#### Example

```json
{
  "errors": [
    {}
  ],
  "messages": [
    "string"
  ],
  "result": [
    {}
  ],
  "success": true
}
```

- `errors` (`workers-ai-search-task.response.200.errors`; array of object, required)
- `messages` (`workers-ai-search-task.response.200.messages`; array of string, required)
- `result` (`workers-ai-search-task.response.200.result`; array of object, required)
- `success` (`workers-ai-search-task.response.200.success`; boolean, required)

### 404

Object not found.

#### Example

```json
{
  "errors": [
    {}
  ],
  "success": true
}
```

- `errors` (`workers-ai-search-task.response.404.errors`; array of object, required)
- `success` (`workers-ai-search-task.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai/tasks/methods/list/index.md
