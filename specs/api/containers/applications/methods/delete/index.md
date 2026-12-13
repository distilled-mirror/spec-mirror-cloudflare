---
title: "Delete a single application by id"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a single application by id

Path: API Reference › Containers › Applications

`DELETE /accounts/{account_id}/containers/applications/{application_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/applications/{application_id}`

Deletes a single application by id.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteApplication.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `application_id` (`deleteApplication.path.application_id`; string, required) — An Application ID represents an identifier of an application.

## Code samples

### cf CLI

```cf
cf containers applications delete <application-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/applications/$APPLICATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const application = await client.containers.applications.delete('application_id', {
  account_id: 'account-123',
});

console.log(application.message);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
application = client.containers.applications.delete(
    application_id="application_id",
    account_id="account-123",
)
print(application.message)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/containers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  application, err := client.Containers.Applications.Delete(
    context.TODO(),
    "application_id",
    containers.ApplicationDeleteParams{
      AccountID: cloudflare.F("account-123"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", application.Message)
}

```

## Responses

### 200

Delete application response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "message": "string"
  }
}
```

- `errors` (`deleteApplication.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteApplication.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteApplication.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteApplication.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteApplication.response.200.errors.source`; object, optional)
    - `pointer` (`deleteApplication.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteApplication.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteApplication.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteApplication.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteApplication.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteApplication.response.200.messages.source`; object, optional)
    - `pointer` (`deleteApplication.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteApplication.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`deleteApplication.response.200.result`; object, required) — Result of starting asynchronous deletion for a Containers application.
  - `message` (`deleteApplication.response.200.result.message`; string, required)

### 401

Unauthorized.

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
  "success": true
}
```

- `errors` (`deleteApplication.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteApplication.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteApplication.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteApplication.response.401.success`; boolean, required) — Whether the API call was successful.

### 404

Response body when an Application is not found.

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
  "success": true
}
```

- `errors` (`deleteApplication.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteApplication.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteApplication.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteApplication.response.404.success`; boolean, required) — Whether the API call was successful.

### 500

An internal error has occurred.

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
  "success": true
}
```

- `errors` (`deleteApplication.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteApplication.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteApplication.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteApplication.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/applications/methods/delete/index.md
