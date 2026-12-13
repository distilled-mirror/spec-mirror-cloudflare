---
title: "Delete organization member"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete organization member

Path: API Reference › Organizations › Members

`DELETE /organizations/{organization_id}/members/{member_id}`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/members/{member_id}`

Delete a membership to a particular Organization.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Members_delete.path.organization_id`; string, required)
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
- `member_id` (`Members_delete.path.member_id`; string, required) — Organization Member ID
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Code samples

### cf CLI

```cf
cf organizations members delete <member-id> \
    --organization-id <organization-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/members/$MEMBER_ID \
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
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  member, err := client.Organizations.Members.Delete(
    context.TODO(),
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", member.ID)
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
  "result": {
    "id": "string"
  },
  "success": true
}
```

- `errors` (`Members_delete.response.200.errors`; array of object, required)
- `messages` (`Members_delete.response.200.messages`; array of object, required)
  - `code` (`Members_delete.response.200.messages.code`; integer, required)
  - `message` (`Members_delete.response.200.messages.message`; string, required)
- `result` (`Members_delete.response.200.result`; object, required)
  - `id` (`Members_delete.response.200.result.id`; string, required)
- `success` (`Members_delete.response.200.success`; boolean, required)
  - one of `true`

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

- `errors` (`Members_delete.response.4XX.errors`; array of object, required)
  - `code` (`Members_delete.response.4XX.errors.code`; integer, required)
  - `message` (`Members_delete.response.4XX.errors.message`; string, required)
- `messages` (`Members_delete.response.4XX.messages`; array of object, required)
  - `code` (`Members_delete.response.4XX.messages.code`; integer, required)
  - `message` (`Members_delete.response.4XX.messages.message`; string, required)
- `success` (`Members_delete.response.4XX.success`; boolean, required)
  - one of `false`
- `result` (`Members_delete.response.4XX.result`; object, optional, nullable)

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

- `errors` (`Members_delete.response.5XX.errors`; array of object, required)
  - `code` (`Members_delete.response.5XX.errors.code`; integer, required)
  - `message` (`Members_delete.response.5XX.errors.message`; string, required)
- `messages` (`Members_delete.response.5XX.messages`; array of object, required)
  - `code` (`Members_delete.response.5XX.messages.code`; integer, required)
  - `message` (`Members_delete.response.5XX.messages.message`; string, required)
- `success` (`Members_delete.response.5XX.success`; boolean, required)
  - one of `false`
- `result` (`Members_delete.response.5XX.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/organizations/members/methods/delete/index.md
