---
title: "Delete deployment tail"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete deployment tail

Path: API Reference › Pages › Deployments › Tails

`DELETE /accounts/{account_id}/pages/projects/{project_name}/deployments/{deployment_id}/tails/{tail_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pages/projects/{project_name}/deployments/{deployment_id}/tails/{tail_id}`

Deletes a tail from a Pages deployment.

Accepted token permissions (at least one required): `Pages Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `tail_id` (`pages-deployment-delete-tail.path.tail_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `deployment_id` (`pages-deployment-delete-tail.path.deployment_id`; string, required) — UUID of the Pages deployment, as returned by deployment list or create operations.
  - format: `uuid` · example: `"f64788e9-fccd-4d4a-a28a-cb84f88f6e12"`
- `project_name` (`pages-deployment-delete-tail.path.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
  - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
- `account_id` (`pages-deployment-delete-tail.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pages/projects/$PROJECT_NAME/deployments/$DEPLOYMENT_ID/tails/$TAIL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tail = await client.pages.projects.deployments.tails.delete(
  '023e105f4ecef8ad9ca31a8372d0c353',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    project_name: 'this-is-my-project-01',
    deployment_id: 'f64788e9-fccd-4d4a-a28a-cb84f88f6e12',
  },
);

console.log(tail);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tail = client.pages.projects.deployments.tails.delete(
    tail_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    project_name="this-is-my-project-01",
    deployment_id="f64788e9-fccd-4d4a-a28a-cb84f88f6e12",
)
print(tail)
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
  tail, err := client.Pages.Projects.Deployments.Tails.Delete(
    context.TODO(),
    "this-is-my-project-01",
    "f64788e9-fccd-4d4a-a28a-cb84f88f6e12",
    "023e105f4ecef8ad9ca31a8372d0c353",
    pages.ProjectDeploymentTailDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tail)
}

```

## Responses

### 200

Delete deployment tail response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`pages-deployment-delete-tail.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-deployment-delete-tail.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-deployment-delete-tail.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-deployment-delete-tail.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-deployment-delete-tail.response.200.errors.source`; object, optional)
    - `pointer` (`pages-deployment-delete-tail.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-deployment-delete-tail.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-deployment-delete-tail.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-deployment-delete-tail.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-deployment-delete-tail.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-deployment-delete-tail.response.200.messages.source`; object, optional)
    - `pointer` (`pages-deployment-delete-tail.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-deployment-delete-tail.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-deployment-delete-tail.response.200.result`; object, required, nullable)

### 4XX

Delete deployment tail response failure.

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

- `errors` (`pages-deployment-delete-tail.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-deployment-delete-tail.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-deployment-delete-tail.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-deployment-delete-tail.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/deployments/tails/methods/delete/index.md
