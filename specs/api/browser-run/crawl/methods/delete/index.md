---
title: "Cancel a crawl job."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel a crawl job.

Path: API Reference › Browser Run › Crawl

`DELETE /accounts/{account_id}/browser-rendering/crawl/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/crawl/{job_id}`

Cancels an ongoing crawl job by setting its status to cancelled and stopping all queued URLs.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-delete_CancelCrawl.path.account_id`; string, required) — Account ID.
- `job_id` (`brapi-delete_CancelCrawl.path.job_id`; string, required) — The ID of the crawl job to cancel.

## Code samples

### cf CLI

```cf
cf browser-run crawl delete <job-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/crawl/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const crawl = await client.browserRendering.crawl.delete('job_id', { account_id: 'account_id' });

console.log(crawl.job_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
crawl = client.browser_rendering.crawl.delete(
    job_id="job_id",
    account_id="account_id",
)
print(crawl.job_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/browser_rendering"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  crawl, err := client.BrowserRendering.Crawl.Delete(
    context.TODO(),
    "job_id",
    browser_rendering.CrawlDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", crawl.JobID)
}

```

## Responses

### 200

Crawl job cancelled successfully.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "job_id": "string",
    "message": "string"
  },
  "success": true
}
```

- `result` (`brapi-delete_CancelCrawl.response.200.result`; object, required)
  - `job_id` (`brapi-delete_CancelCrawl.response.200.result.job_id`; string, required) — The ID of the cancelled job.
  - `message` (`brapi-delete_CancelCrawl.response.200.result.message`; string, required) — Cancellation confirmation message.
- `success` (`brapi-delete_CancelCrawl.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-delete_CancelCrawl.response.200.errors`; array of object, optional)
  - `code` (`brapi-delete_CancelCrawl.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-delete_CancelCrawl.response.200.errors.message`; string, required) — Error message.

### 400

Job is already in final status and cannot be cancelled.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-delete_CancelCrawl.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-delete_CancelCrawl.response.400.errors`; array of object, optional)
  - `code` (`brapi-delete_CancelCrawl.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-delete_CancelCrawl.response.400.errors.message`; string, required) — Error message.

### 404

Crawl job not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-delete_CancelCrawl.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-delete_CancelCrawl.response.404.errors`; array of object, optional)
  - `code` (`brapi-delete_CancelCrawl.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-delete_CancelCrawl.response.404.errors.message`; string, required) — Error message.

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-delete_CancelCrawl.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-delete_CancelCrawl.response.500.errors`; array of object, optional)
  - `code` (`brapi-delete_CancelCrawl.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-delete_CancelCrawl.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/crawl/methods/delete/index.md
