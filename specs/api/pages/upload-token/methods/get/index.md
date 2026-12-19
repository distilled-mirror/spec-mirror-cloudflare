---
title: "Get upload token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get upload token

Path: API Reference › Pages › Upload Token

`GET /accounts/{account_id}/pages/projects/{project_name}/upload-token`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pages/projects/{project_name}/upload-token`

Get a short-lived JWT for Pages Direct Upload asset operations. Use it to authenticate
`POST /pages/assets/check-missing`, `POST /pages/assets/upload`, and `POST /pages/assets/upsert-hashes`.
Use the same asset IDs in these requests and in the deployment `manifest`.

Accepted token permissions (at least one required): `Pages Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `project_name` (`pages-project-get-upload-token.path.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
  - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
- `account_id` (`pages-project-get-upload-token.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pages/projects/$PROJECT_NAME/upload-token \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.pages.projects.getUploadToken('this-is-my-project-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.jwt);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.pages.projects.get_upload_token(
    project_name="this-is-my-project-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.jwt)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/pages"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Pages.Projects.GetUploadToken(
    context.TODO(),
    "this-is-my-project-01",
    pages.ProjectGetUploadTokenParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.JWT)
}

```

## Responses

### 200

Upload token response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "jwt": "string"
  }
}
```

- `errors` (`pages-project-get-upload-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-project-get-upload-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-project-get-upload-token.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-project-get-upload-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-project-get-upload-token.response.200.errors.source`; object, optional)
    - `pointer` (`pages-project-get-upload-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-project-get-upload-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-project-get-upload-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-project-get-upload-token.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-project-get-upload-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-project-get-upload-token.response.200.messages.source`; object, optional)
    - `pointer` (`pages-project-get-upload-token.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-project-get-upload-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-project-get-upload-token.response.200.result`; object, required)
  - `jwt` (`pages-project-get-upload-token.response.200.result.jwt`; string, required) — Short-lived JWT used to authenticate Pages Direct Upload asset operations.

### 4XX

Upload token failure.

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

- `errors` (`pages-project-get-upload-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-project-get-upload-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-project-get-upload-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-project-get-upload-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/upload-token/methods/get/index.md
