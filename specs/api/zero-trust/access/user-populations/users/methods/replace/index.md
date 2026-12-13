---
title: "Replace a user population user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace a user population user

Path: API Reference › Zero Trust › Access › User Populations › Users

`PUT /accounts/{account_id}/access/user_populations/{user_population_id}/users/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/user_populations/{user_population_id}/users/{user_id}`

Replaces a SCIM user in a user population.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-user-populations-replace-user.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `user_population_id` (`access-user-populations-replace-user.path.user_population_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `user_id` (`access-user-populations-replace-user.path.user_id`; string, required) — The SCIM user identifier.

## Request body (application/json)

_Required._

- `active` (`access-user-populations-replace-user.active`; boolean, optional)
- `displayName` (`access-user-populations-replace-user.displayName`; string, optional)
- `emails` (`access-user-populations-replace-user.emails`; array of object, optional)
  - `primary` (`access-user-populations-replace-user.emails.primary`; boolean, optional)
  - `type` (`access-user-populations-replace-user.emails.type`; string, optional)
  - `value` (`access-user-populations-replace-user.emails.value`; string, optional)
- `externalId` (`access-user-populations-replace-user.externalId`; string, optional)
- `meta` (`access-user-populations-replace-user.meta`; object, optional)
  - `created` (`access-user-populations-replace-user.meta.created`; string, optional)
    - format: `date-time`
  - `lastModified` (`access-user-populations-replace-user.meta.lastModified`; string, optional)
    - format: `date-time`
  - `location` (`access-user-populations-replace-user.meta.location`; string, optional)
    - format: `uri`
  - `resourceType` (`access-user-populations-replace-user.meta.resourceType`; string, optional)
  - `version` (`access-user-populations-replace-user.meta.version`; string, optional)
- `name` (`access-user-populations-replace-user.name`; object, optional)
  - `familyName` (`access-user-populations-replace-user.name.familyName`; string, optional)
  - `formatted` (`access-user-populations-replace-user.name.formatted`; string, optional)
  - `givenName` (`access-user-populations-replace-user.name.givenName`; string, optional)
  - `honorificPrefix` (`access-user-populations-replace-user.name.honorificPrefix`; string, optional)
  - `honorificSuffix` (`access-user-populations-replace-user.name.honorificSuffix`; string, optional)
  - `middleName` (`access-user-populations-replace-user.name.middleName`; string, optional)
- `schemas` (`access-user-populations-replace-user.schemas`; array of string, optional) — The SCIM schemas that apply to this resource.
- `userName` (`access-user-populations-replace-user.userName`; string, optional)

## Example request

```json
{
  "active": true,
  "displayName": "string",
  "emails": [
    {
      "primary": true,
      "type": "string",
      "value": "string"
    }
  ],
  "externalId": "string",
  "meta": {
    "created": "2019-08-24T14:15:22Z",
    "lastModified": "2019-08-24T14:15:22Z",
    "location": "http://example.com",
    "resourceType": "string",
    "version": "string"
  },
  "name": {
    "familyName": "string",
    "formatted": "string",
    "givenName": "string",
    "honorificPrefix": "string",
    "honorificSuffix": "string",
    "middleName": "string"
  },
  "schemas": [
    "string"
  ],
  "userName": "string"
}
```

## Request body (application/scim+json)

- `active` (`access-user-populations-replace-user.application-scim-json.active`; boolean, optional)
- `displayName` (`access-user-populations-replace-user.application-scim-json.displayName`; string, optional)
- `emails` (`access-user-populations-replace-user.application-scim-json.emails`; array of object, optional)
  - `primary` (`access-user-populations-replace-user.application-scim-json.emails.primary`; boolean, optional)
  - `type` (`access-user-populations-replace-user.application-scim-json.emails.type`; string, optional)
  - `value` (`access-user-populations-replace-user.application-scim-json.emails.value`; string, optional)
- `externalId` (`access-user-populations-replace-user.application-scim-json.externalId`; string, optional)
- `meta` (`access-user-populations-replace-user.application-scim-json.meta`; object, optional)
  - `created` (`access-user-populations-replace-user.application-scim-json.meta.created`; string, optional)
    - format: `date-time`
  - `lastModified` (`access-user-populations-replace-user.application-scim-json.meta.lastModified`; string, optional)
    - format: `date-time`
  - `location` (`access-user-populations-replace-user.application-scim-json.meta.location`; string, optional)
    - format: `uri`
  - `resourceType` (`access-user-populations-replace-user.application-scim-json.meta.resourceType`; string, optional)
  - `version` (`access-user-populations-replace-user.application-scim-json.meta.version`; string, optional)
- `name` (`access-user-populations-replace-user.application-scim-json.name`; object, optional)
  - `familyName` (`access-user-populations-replace-user.application-scim-json.name.familyName`; string, optional)
  - `formatted` (`access-user-populations-replace-user.application-scim-json.name.formatted`; string, optional)
  - `givenName` (`access-user-populations-replace-user.application-scim-json.name.givenName`; string, optional)
  - `honorificPrefix` (`access-user-populations-replace-user.application-scim-json.name.honorificPrefix`; string, optional)
  - `honorificSuffix` (`access-user-populations-replace-user.application-scim-json.name.honorificSuffix`; string, optional)
  - `middleName` (`access-user-populations-replace-user.application-scim-json.name.middleName`; string, optional)
- `schemas` (`access-user-populations-replace-user.application-scim-json.schemas`; array of string, optional) — The SCIM schemas that apply to this resource.
- `userName` (`access-user-populations-replace-user.application-scim-json.userName`; string, optional)

### Example

```json
{
  "active": true,
  "displayName": "string",
  "emails": [
    {
      "primary": true,
      "type": "string",
      "value": "string"
    }
  ],
  "externalId": "string",
  "meta": {
    "created": "2019-08-24T14:15:22Z",
    "lastModified": "2019-08-24T14:15:22Z",
    "location": "http://example.com",
    "resourceType": "string",
    "version": "string"
  },
  "name": {
    "familyName": "string",
    "formatted": "string",
    "givenName": "string",
    "honorificPrefix": "string",
    "honorificSuffix": "string",
    "middleName": "string"
  },
  "schemas": [
    "string"
  ],
  "userName": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access user-populations users replace <user-id> \
    --user-population-id <user-population-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/user_populations/$USER_POPULATION_ID/users/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.access.userPopulations.users.replace('user_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  user_population_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.access.user_populations.users.replace(
    user_id="user_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    user_population_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
print(response.id)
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
  response, err := client.ZeroTrust.Access.UserPopulations.Users.Replace(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "user_id",
    zero_trust.AccessUserPopulationUserReplaceParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Replace SCIM user response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "active": true,
    "displayName": "string",
    "emails": [
      {
        "primary": true,
        "type": "string",
        "value": "string"
      }
    ],
    "externalId": "string",
    "id": "string",
    "meta": {
      "created": "2019-08-24T14:15:22Z",
      "lastModified": "2019-08-24T14:15:22Z",
      "location": "http://example.com",
      "resourceType": "string",
      "version": "string"
    },
    "name": {
      "familyName": "string",
      "formatted": "string",
      "givenName": "string",
      "honorificPrefix": "string",
      "honorificSuffix": "string",
      "middleName": "string"
    },
    "schemas": [
      "string"
    ],
    "userName": "string"
  }
}
```

- `errors` (`access-user-populations-replace-user.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-replace-user.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-replace-user.response.200.errors.message`; string, required)
  - `documentation_url` (`access-user-populations-replace-user.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-user-populations-replace-user.response.200.errors.source`; object, optional)
    - `pointer` (`access-user-populations-replace-user.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-user-populations-replace-user.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-user-populations-replace-user.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-user-populations-replace-user.response.200.messages.message`; string, required)
  - `documentation_url` (`access-user-populations-replace-user.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-user-populations-replace-user.response.200.messages.source`; object, optional)
    - `pointer` (`access-user-populations-replace-user.response.200.messages.source.pointer`; string, optional)
- `success` (`access-user-populations-replace-user.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-user-populations-replace-user.response.200.result`; object, optional) — A SCIM User resource. Additional SCIM extension attributes are supported.
  - `active` (`access-user-populations-replace-user.response.200.result.active`; boolean, optional)
  - `displayName` (`access-user-populations-replace-user.response.200.result.displayName`; string, optional)
  - `emails` (`access-user-populations-replace-user.response.200.result.emails`; array of object, optional)
    - `primary` (`access-user-populations-replace-user.response.200.result.emails.primary`; boolean, optional)
    - `type` (`access-user-populations-replace-user.response.200.result.emails.type`; string, optional)
    - `value` (`access-user-populations-replace-user.response.200.result.emails.value`; string, optional)
  - `externalId` (`access-user-populations-replace-user.response.200.result.externalId`; string, optional)
  - `id` (`access-user-populations-replace-user.response.200.result.id`; string, optional)
  - `meta` (`access-user-populations-replace-user.response.200.result.meta`; object, optional)
    - `created` (`access-user-populations-replace-user.response.200.result.meta.created`; string, optional)
      - format: `date-time`
    - `lastModified` (`access-user-populations-replace-user.response.200.result.meta.lastModified`; string, optional)
      - format: `date-time`
    - `location` (`access-user-populations-replace-user.response.200.result.meta.location`; string, optional)
      - format: `uri`
    - `resourceType` (`access-user-populations-replace-user.response.200.result.meta.resourceType`; string, optional)
    - `version` (`access-user-populations-replace-user.response.200.result.meta.version`; string, optional)
  - `name` (`access-user-populations-replace-user.response.200.result.name`; object, optional)
    - `familyName` (`access-user-populations-replace-user.response.200.result.name.familyName`; string, optional)
    - `formatted` (`access-user-populations-replace-user.response.200.result.name.formatted`; string, optional)
    - `givenName` (`access-user-populations-replace-user.response.200.result.name.givenName`; string, optional)
    - `honorificPrefix` (`access-user-populations-replace-user.response.200.result.name.honorificPrefix`; string, optional)
    - `honorificSuffix` (`access-user-populations-replace-user.response.200.result.name.honorificSuffix`; string, optional)
    - `middleName` (`access-user-populations-replace-user.response.200.result.name.middleName`; string, optional)
  - `schemas` (`access-user-populations-replace-user.response.200.result.schemas`; array of string, optional) — The SCIM schemas that apply to this resource.
  - `userName` (`access-user-populations-replace-user.response.200.result.userName`; string, optional)

### 4XX

User population request failure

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

- `errors` (`access-user-populations-replace-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-user-populations-replace-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-user-populations-replace-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-user-populations-replace-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/user-populations/users/methods/replace/index.md
