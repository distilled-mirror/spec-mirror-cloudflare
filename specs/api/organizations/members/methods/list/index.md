---
title: "List organization members"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List organization members

Path: API Reference › Organizations › Members

`GET /organizations/{organization_id}/members`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/members`

List memberships for an Organization.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Members_list.path.organization_id`; string, required) — The ID of the organization whose members to list.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Query parameters

- `status` (`Members_list.query.status`; array of string, optional) — Filter the list of memberships by membership status. Defaults to `active`, `pending`, and `rejected`; pass `canceled` explicitly to include canceled memberships.
- `user.email` (`Members_list.query.user.email`; string, optional) — Filter the list of memberships for a specific email.
- `user.email.contains` (`Members_list.query.user.email.contains`; string, optional) — Filter the list of memberships for a specific email that contains a substring.
- `user.email.startsWith` (`Members_list.query.user.email.startsWith`; string, optional) — Filter the list of memberships for a specific email that starts with a substring.
- `user.email.endsWith` (`Members_list.query.user.email.endsWith`; string, optional) — Filter the list of memberships for a specific email that ends with a substring.
- `page_token` (`Members_list.query.page_token`; string, optional) — An opaque token returned from the last list response that when provided will retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
- `page_size` (`Members_list.query.page_size`; integer, optional) — The amount of items to return. Defaults to 10.
  - maximum: `1000` · minimum: `0`

## Code samples

### cf CLI

```cf
cf organizations members list \
    --organization-id <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/members \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/organizations"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.Organizations.Members.List(
    context.TODO(),
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
    organizations.MemberListParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

The request has succeeded.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": [
    {
      "create_time": "2019-08-24T14:15:22Z",
      "id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
      "meta": {
        "property1": {},
        "property2": {}
      },
      "policies": [
        {
          "id": "string",
          "roles": [
            {
              "id": "string"
            }
          ],
          "scopes": [
            {
              "key": "string",
              "subset_of": [
                {}
              ]
            }
          ]
        }
      ],
      "status": "active",
      "update_time": "2019-08-24T14:15:22Z",
      "user": {
        "email": "string",
        "id": "string",
        "name": "string",
        "two_factor_authentication_enabled": true
      }
    }
  ],
  "result_info": {
    "next_page_token": "string",
    "total_size": 0
  }
}
```

- `errors` (`Members_list.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Members_list.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_list.response.200.messages.code`; integer, required)
  - `message` (`Members_list.response.200.messages.message`; string, required)
- `success` (`Members_list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Members_list.response.200.result`; array of object, required) — Organization memberships matching the query.
  - `create_time` (`Members_list.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Members_list.response.200.result.id`; string, required) — Organization Member ID
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Members_list.response.200.result.meta`; map of object, required)
  - `status` (`Members_list.response.200.result.status`; string, required)
    - one of `"active"`, `"pending"`, `"rejected"`, `"canceled"`
  - `update_time` (`Members_list.response.200.result.update_time`; string, required)
    - format: `date-time`
  - `user` (`Members_list.response.200.result.user`; object, required)
    - `email` (`Members_list.response.200.result.user.email`; string, required)
    - `id` (`Members_list.response.200.result.user.id`; string, required)
    - `name` (`Members_list.response.200.result.user.name`; string, required)
    - `two_factor_authentication_enabled` (`Members_list.response.200.result.user.two_factor_authentication_enabled`; boolean, required)
  - `policies` (`Members_list.response.200.result.policies`; array of object, optional) — Direct policies of the membership. Omitted when Organization Roles are unavailable for this member.
    - `roles` (`Members_list.response.200.result.policies.roles`; array of object, required)
      - `id` (`Members_list.response.200.result.policies.roles.id`; string, required)
    - `scopes` (`Members_list.response.200.result.policies.scopes`; array of object, required)
      - `key` (`Members_list.response.200.result.policies.scopes.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
      - `subset_of` (`Members_list.response.200.result.policies.scopes.subset_of`; array of object, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
        - `key` (`Members_list.response.200.result.policies.scopes.subset_of.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
        - `subset_of` (`Members_list.response.200.result.policies.scopes.subset_of.subset_of`; array of organizations\_MemberPolicyScope, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
    - `id` (`Members_list.response.200.result.policies.id`; string, optional) — Omit to create a policy. An unchanged policy keeps its ID; a changed policy is replaced under a new ID.
- `result_info` (`Members_list.response.200.result_info`; object, required) — Pagination metadata for the returned list.
  - `next_page_token` (`Members_list.response.200.result_info.next_page_token`; string, optional) — Use this opaque token in the next request to retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
  - `total_size` (`Members_list.response.200.result_info.total_size`; integer, optional) — Counts the total amount of items in a list with the applied filters. The API omits next_page_token to indicate no more items in a particular list.

### 4XX

The request failed due to a client error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Members_list.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Members_list.response.4XX.errors.code`; integer, required)
  - `message` (`Members_list.response.4XX.errors.message`; string, required)
- `messages` (`Members_list.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_list.response.4XX.messages.code`; integer, required)
  - `message` (`Members_list.response.4XX.messages.message`; string, required)
- `success` (`Members_list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Members_list.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

### 5XX

The request failed due to a server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Members_list.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Members_list.response.5XX.errors.code`; integer, required)
  - `message` (`Members_list.response.5XX.errors.message`; string, required)
- `messages` (`Members_list.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_list.response.5XX.messages.code`; integer, required)
  - `message` (`Members_list.response.5XX.messages.message`; string, required)
- `success` (`Members_list.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Members_list.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/members/methods/list/index.md
