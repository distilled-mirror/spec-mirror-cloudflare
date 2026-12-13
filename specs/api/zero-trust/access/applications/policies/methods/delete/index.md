---
title: "Delete an Access application policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an Access application policy

> **Deprecated.**

Path: API Reference › Zero Trust › Access › Applications › Policies

`DELETE /{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/policies/{policy_id}`

Deletes an Access policy specific to an application. To delete a reusable policy, use the /account or zones/{account or zone_id}/policies/{uid} endpoint.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-policies-delete-an-access-policy.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `app_id` (`access-policies-delete-an-access-policy.path.app_id`; string, required) — The application ID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `policy_id` (`access-policies-delete-an-access-policy.path.policy_id`; string, required) — The policy ID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-policies-delete-an-access-policy.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/$APP_ID/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.zeroTrust.access.applications.policies.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { app_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415', account_id: 'account_id' },
);

console.log(policy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.zero_trust.access.applications.policies.delete(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    app_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="account_id",
)
print(policy.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  policy, err := client.ZeroTrust.Access.Applications.Policies.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessApplicationPolicyDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy.ID)
}

```

## Responses

### 202

Delete an Access application policy response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-policies-delete-an-access-policy.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-delete-an-access-policy.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-delete-an-access-policy.response.202.errors.message`; string, required)
  - `documentation_url` (`access-policies-delete-an-access-policy.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-policies-delete-an-access-policy.response.202.errors.source`; object, optional)
    - `pointer` (`access-policies-delete-an-access-policy.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-policies-delete-an-access-policy.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-delete-an-access-policy.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-delete-an-access-policy.response.202.messages.message`; string, required)
  - `documentation_url` (`access-policies-delete-an-access-policy.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-policies-delete-an-access-policy.response.202.messages.source`; object, optional)
    - `pointer` (`access-policies-delete-an-access-policy.response.202.messages.source.pointer`; string, optional)
- `success` (`access-policies-delete-an-access-policy.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policies-delete-an-access-policy.response.202.result`; object, optional)
  - `id` (`access-policies-delete-an-access-policy.response.202.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete an Access application policy response failure.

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

- `errors` (`access-policies-delete-an-access-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policies-delete-an-access-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policies-delete-an-access-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policies-delete-an-access-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/policies/methods/delete/index.md
