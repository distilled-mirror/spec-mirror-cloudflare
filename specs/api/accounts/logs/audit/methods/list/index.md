---
title: "Get account audit logs (Version 2)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account audit logs (Version 2)

Path: API Reference › Accounts › Logs › Audit

`GET /accounts/{account_id}/logs/audit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/audit`

Gets a list of audit logs for an account.

Accepted token permissions (at least one required): `Audit Logs Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`audit-logs-v2-get-account-audit-logs.path.account_id`; string, required) — The unique id that identifies the account.
  - example: `"a67e14daa5f8dceeb91fe5449ba496ef"`

## Query parameters

- `since` (`audit-logs-v2-get-account-audit-logs.query.since`; string, required) — Limits the returned results to logs newer than the specified date. This can be a date string 2019-04-30 (interpreted in UTC) or an absolute timestamp that conforms to RFC3339.
  - format: `date` · example: `"2024-10-30"`
- `before` (`audit-logs-v2-get-account-audit-logs.query.before`; string, required) — Limits the returned results to logs older than the specified date. This can be a date string 2019-04-30 (interpreted in UTC) or an absolute timestamp that conforms to RFC3339.
  - format: `date` · example: `"2024-10-31"`
- `account_name` (`audit-logs-v2-get-account-audit-logs.query.account_name`; array of string, optional) — Filters by the account name.
- `action_result` (`audit-logs-v2-get-account-audit-logs.query.action_result`; array of string, optional) — Filters by whether the action was successful or not.
  - example: `"success"`
- `action_type` (`audit-logs-v2-get-account-audit-logs.query.action_type`; array of string, optional) — Filters by the action type.
- `actor_context` (`audit-logs-v2-get-account-audit-logs.query.actor_context`; array of string, optional) — Filters by the actor context. - `api`: The action was performed through the API. The specific credential type was not recorded. - `api_key`: The action was authenticated with a Cloudflare Global API Key. - `api_token`: The action was authenticated with an API token. - `dash`: The action was performed through the Cloudflare dashboard. - `oauth`: The action was authenticated with an OAuth token. - `origin_ca_key`: The action was authenticated with an Origin CA key.
- `actor_email` (`audit-logs-v2-get-account-audit-logs.query.actor_email`; array of string, optional) — Filters by the actor's email address.
- `actor_id` (`audit-logs-v2-get-account-audit-logs.query.actor_id`; array of string, optional) — Filters by the actor ID. This can be either the Account ID or User ID.
- `actor_ip_address` (`audit-logs-v2-get-account-audit-logs.query.actor_ip_address`; array of string, optional) — The IP address where the action was initiated.
- `actor_token_id` (`audit-logs-v2-get-account-audit-logs.query.actor_token_id`; array of string, optional) — Filters by the API token ID when the actor context is an api_token or oauth.
- `actor_token_name` (`audit-logs-v2-get-account-audit-logs.query.actor_token_name`; array of string, optional) — Filters by the API token name when the actor context is an api_token or oauth.
- `actor_type` (`audit-logs-v2-get-account-audit-logs.query.actor_type`; array of string, optional) — Filters by the actor type.
- `audit_log_id` (`audit-logs-v2-get-account-audit-logs.query.audit_log_id`; array of string, optional, deprecated) — Finds a specific log by its ID.
- `id` (`audit-logs-v2-get-account-audit-logs.query.id`; array of string, optional) — Finds a specific log by its ID.
- `raw_cf_ray_id` (`audit-logs-v2-get-account-audit-logs.query.raw_cf_ray_id`; array of string, optional) — Filters by the response CF Ray ID.
- `raw_method` (`audit-logs-v2-get-account-audit-logs.query.raw_method`; array of string, optional) — The HTTP method for the API call.
- `raw_status_code` (`audit-logs-v2-get-account-audit-logs.query.raw_status_code`; array of integer, optional) — The response status code that was returned.
- `raw_uri` (`audit-logs-v2-get-account-audit-logs.query.raw_uri`; array of string, optional) — Filters by the request URI.
- `resource_id` (`audit-logs-v2-get-account-audit-logs.query.resource_id`; array of string, optional) — Filters by the resource ID.
- `resource_product` (`audit-logs-v2-get-account-audit-logs.query.resource_product`; array of string, optional) — Filters audit logs by the Cloudflare product associated with the changed resource.
- `resource_type` (`audit-logs-v2-get-account-audit-logs.query.resource_type`; array of string, optional) — Filters audit logs based on the unique type of resource changed by the action.
- `resource_scope` (`audit-logs-v2-get-account-audit-logs.query.resource_scope`; array of string, optional) — Filters by the resource scope, specifying whether the resource is associated with an user, an account, a zone, or a membership.
- `product_category` (`audit-logs-v2-get-account-audit-logs.query.product_category`; array of string, optional) — Filters audit logs by one or more predefined product categories. Each product category expands into a curated set of resource_product values and is unioned with any explicit resource_product filter. Matched case-insensitively; unknown product categories return 400. Repeatable. Use the audit log product categories endpoint to discover the available values.
- `zone_id` (`audit-logs-v2-get-account-audit-logs.query.zone_id`; array of string, optional) — Filters by the zone ID.
- `zone_name` (`audit-logs-v2-get-account-audit-logs.query.zone_name`; array of string, optional) — Filters by the zone name associated with the change.
- `account_name.not` (`audit-logs-v2-get-account-audit-logs.query.account_name.not`; array of string, optional) — Filters out audit logs by the account name.
- `action_result.not` (`audit-logs-v2-get-account-audit-logs.query.action_result.not`; array of string, optional) — Filters out audit logs by whether the action was successful or not.
  - example: `"success"`
- `action_type.not` (`audit-logs-v2-get-account-audit-logs.query.action_type.not`; array of string, optional) — Filters out audit logs by the action type.
- `actor_context.not` (`audit-logs-v2-get-account-audit-logs.query.actor_context.not`; array of string, optional) — Filters out audit logs by the actor context. - `api`: The action was performed through the API. The specific credential type was not recorded. - `api_key`: The action was authenticated with a Cloudflare Global API Key. - `api_token`: The action was authenticated with an API token. - `dash`: The action was performed through the Cloudflare dashboard. - `oauth`: The action was authenticated with an OAuth token. - `origin_ca_key`: The action was authenticated with an Origin CA key.
- `actor_email.not` (`audit-logs-v2-get-account-audit-logs.query.actor_email.not`; array of string, optional) — Filters out audit logs by the actor's email address.
- `actor_id.not` (`audit-logs-v2-get-account-audit-logs.query.actor_id.not`; array of string, optional) — Filters out audit logs by the actor ID. This can be either the Account ID or User ID.
- `actor_ip_address.not` (`audit-logs-v2-get-account-audit-logs.query.actor_ip_address.not`; array of string, optional) — Filters out audit logs IP address where the action was initiated.
- `actor_token_id.not` (`audit-logs-v2-get-account-audit-logs.query.actor_token_id.not`; array of string, optional) — Filters out audit logs by the API token ID when the actor context is an api_token or oauth.
- `actor_token_name.not` (`audit-logs-v2-get-account-audit-logs.query.actor_token_name.not`; array of string, optional) — Filters out audit logs by the API token name when the actor context is an api_token or oauth.
- `actor_type.not` (`audit-logs-v2-get-account-audit-logs.query.actor_type.not`; array of string, optional) — Filters out audit logs by the actor type.
- `audit_log_id.not` (`audit-logs-v2-get-account-audit-logs.query.audit_log_id.not`; array of string, optional, deprecated) — Filters out audit logs by their IDs.
- `id.not` (`audit-logs-v2-get-account-audit-logs.query.id.not`; array of string, optional) — Filters out audit logs by their IDs.
- `raw_cf_ray_id.not` (`audit-logs-v2-get-account-audit-logs.query.raw_cf_ray_id.not`; array of string, optional) — Filters out audit logs by the response CF Ray ID.
- `raw_method.not` (`audit-logs-v2-get-account-audit-logs.query.raw_method.not`; array of string, optional) — Filters out audit logs by the HTTP method for the API call.
- `raw_status_code.not` (`audit-logs-v2-get-account-audit-logs.query.raw_status_code.not`; array of integer, optional) — Filters out audit logs by the response status code that was returned.
- `raw_uri.not` (`audit-logs-v2-get-account-audit-logs.query.raw_uri.not`; array of string, optional) — Filters out audit logs by the request URI.
- `resource_id.not` (`audit-logs-v2-get-account-audit-logs.query.resource_id.not`; array of string, optional) — Filters out audit logs by the resource ID.
- `resource_product.not` (`audit-logs-v2-get-account-audit-logs.query.resource_product.not`; array of string, optional) — Filters out audit logs by the Cloudflare product associated with the changed resource.
- `resource_type.not` (`audit-logs-v2-get-account-audit-logs.query.resource_type.not`; array of string, optional) — Filters out audit logs based on the unique type of resource changed by the action.
- `resource_scope.not` (`audit-logs-v2-get-account-audit-logs.query.resource_scope.not`; array of string, optional) — Filters out audit logs by the resource scope, specifying whether the resource is associated with an user, an account, a zone, or a membership.
- `zone_id.not` (`audit-logs-v2-get-account-audit-logs.query.zone_id.not`; array of string, optional) — Filters out audit logs by the zone ID.
- `zone_name.not` (`audit-logs-v2-get-account-audit-logs.query.zone_name.not`; array of string, optional) — Filters out audit logs by the zone name associated with the change.
- `direction` (`audit-logs-v2-get-account-audit-logs.query.direction`; string, optional) — Sets sorting order.
  - one of `"desc"`, `"asc"` · default: `"desc"` · example: `"desc"`
- `limit` (`audit-logs-v2-get-account-audit-logs.query.limit`; number, optional) — The number limits the objects to return. The cursor attribute may be used to iterate over the next batch of objects if there are more than the limit.
  - maximum: `1000` · minimum: `1` · default: `100` · example: `25`
- `cursor` (`audit-logs-v2-get-account-audit-logs.query.cursor`; string, optional) — The cursor is an opaque token used to paginate through large sets of records. It indicates the position from which to continue when requesting the next set of records. A valid cursor value can be obtained from the cursor object in the result_info structure of a previous response.
  - example: `"Q1buH-__DQqqig7SVYXT-SsMOTGY2Z3Y80W-fGgva7yaDdmPKveucH5ddOcHsJRhNb-xUK8agZQqkJSMAENGO8NU6g=="`

## Code samples

### cf CLI

```cf
cf accounts logs audit list \
    --since <since> \
    --before <before>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logs/audit \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "since=$SINCE" \
    --url-query "before=$BEFORE"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const auditListResponse of client.accounts.logs.audit.list({
  account_id: 'a67e14daa5f8dceeb91fe5449ba496ef',
  before: '2024-10-31',
  since: '2024-10-30',
})) {
  console.log(auditListResponse.id);
}
```

### Python

```python
import os
from datetime import date
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.accounts.logs.audit.list(
    account_id="a67e14daa5f8dceeb91fe5449ba496ef",
    before=date.fromisoformat("2024-10-31"),
    since=date.fromisoformat("2024-10-30"),
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"
  "time"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Accounts.Logs.Audit.List(context.TODO(), accounts.LogAuditListParams{
    AccountID: cloudflare.F("a67e14daa5f8dceeb91fe5449ba496ef"),
    Before: cloudflare.F(time.Now()),
    Since: cloudflare.F(time.Now()),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get account audit logs successful response

#### Example

```json
{
  "errors": [],
  "result_info": {
    "count": 1,
    "cursor": "ASqdKd7dKgxh-aZ8bm0mZos1BtW4BdEqifCzNkEeGRzi_5SN_-362Y8sF-C1TRn60_6rd3z2dIajf9EAPyQ_NmIeAMkacmaJPXipqvP7PLU4t72wyqBeJfjmjdE="
  },
  "success": true,
  "result": [
    {
      "account": {
        "id": "4bb334f7c94c4a29a045f03944f072e5",
        "name": "Example Account"
      },
      "action": {
        "description": "Add Member",
        "result": "success",
        "time": "2024-04-26T17:31:07Z",
        "type": "create"
      },
      "actor": {
        "context": "dash",
        "email": "alice@example.com",
        "id": "f6b5de0326bb5182b8a4840ee01ec774",
        "ip_address": "198.41.129.166",
        "token_id": "string",
        "token_name": "string",
        "type": "user"
      },
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "raw": {
        "cf_ray_id": "8e9b1c60ef9e1c9a",
        "method": "POST",
        "status_code": 200,
        "uri": "/accounts/4bb334f7c94c4a29a045f03944f072e5/members",
        "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Safari/605.1.15"
      },
      "resource": {
        "id": "string",
        "product": "members",
        "request": {},
        "response": {},
        "scope": "accounts",
        "type": "string"
      },
      "zone": {
        "id": "string",
        "name": "example.com"
      }
    }
  ]
}
```

- `errors` (`audit-logs-v2-get-account-audit-logs.response.200.errors`; array of object, optional)
  - example: `[]`
  - `message` (`audit-logs-v2-get-account-audit-logs.response.200.errors.message`; string, required)
- `result_info` (`audit-logs-v2-get-account-audit-logs.response.200.result_info`; object, optional) — Provides information about the result of the request, including count and cursor.
  - `count` (`audit-logs-v2-get-account-audit-logs.response.200.result_info.count`; string, optional) — The number of records returned in the response.
    - example: `1`
  - `cursor` (`audit-logs-v2-get-account-audit-logs.response.200.result_info.cursor`; string, optional) — The cursor token used for pagination.
    - example: `"ASqdKd7dKgxh-aZ8bm0mZos1BtW4BdEqifCzNkEeGRzi_5SN_-362Y8sF-C1TRn60_6rd3z2dIajf9EAPyQ_NmIeAMkacmaJPXipqvP7PLU4t72wyqBeJfjmjdE="`
- `success` (`audit-logs-v2-get-account-audit-logs.response.200.success`; boolean, optional) — Indicates whether the API call was successful
  - one of `true` · example: `true`
- `result` (`audit-logs-v2-get-account-audit-logs.response.200.result`; array of object, optional)
  - `account` (`audit-logs-v2-get-account-audit-logs.response.200.result.account`; object, optional) — Contains account related information.
    - `id` (`audit-logs-v2-get-account-audit-logs.response.200.result.account.id`; string, optional) — A unique identifier for the account.
      - example: `"4bb334f7c94c4a29a045f03944f072e5"`
    - `name` (`audit-logs-v2-get-account-audit-logs.response.200.result.account.name`; string, optional) — A string that identifies the account name.
      - example: `"Example Account"`
  - `action` (`audit-logs-v2-get-account-audit-logs.response.200.result.action`; object, optional) — Provides information about the action performed.
    - `description` (`audit-logs-v2-get-account-audit-logs.response.200.result.action.description`; string, optional) — A short description of the action performed.
      - example: `"Add Member"`
    - `result` (`audit-logs-v2-get-account-audit-logs.response.200.result.action.result`; string, optional) — The result of the action, indicating success or failure.
      - example: `"success"`
    - `time` (`audit-logs-v2-get-account-audit-logs.response.200.result.action.time`; string, optional) — A timestamp indicating when the action was logged.
      - format: `date-time` · example: `"2024-04-26T17:31:07Z"`
    - `type` (`audit-logs-v2-get-account-audit-logs.response.200.result.action.type`; string, optional) — A short string that describes the action that was performed.
      - example: `"create"`
  - `actor` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor`; object, optional) — Provides details about the actor who performed the action.
    - `context` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor.context`; string, optional) — The context in which the action was initiated. - `api`: The action was performed through the API. The specific credential type was not recorded. - `api_key`: The action was authenticated with a Cloudflare Global API Key. - `api_token`: The action was authenticated with an API token. - `dash`: The action was performed through the Cloudflare dashboard. - `oauth`: The action was authenticated with an OAuth token. - `origin_ca_key`: The action was authenticated with an Origin CA key.
      - one of `"api"`, `"api_key"`, `"api_token"`, `"dash"`, `"oauth"`, `"origin_ca_key"` · example: `"dash"`
    - `email` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor.email`; string, optional) — The email of the actor who performed the action.
      - format: `email` · example: `"alice@example.com"`
    - `id` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor.id`; string, optional) — The ID of the actor who performed the action. If a user performed the action, this will be their User ID.
      - example: `"f6b5de0326bb5182b8a4840ee01ec774"`
    - `ip_address` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor.ip_address`; string, optional) — The IP address of the request that performed the action.
      - example: `"198.41.129.166"`
    - `token_id` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor.token_id`; string, optional) — The API token ID when the actor context is an api_token or oauth.
    - `token_name` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor.token_name`; string, optional) — The API token name when the actor context is an api_token or oauth.
    - `type` (`audit-logs-v2-get-account-audit-logs.response.200.result.actor.type`; string, optional) — The type of actor.
      - one of `"account"`, `"cloudflare_admin"`, `"delegated_service"`, `"system"`, `"user"` · example: `"user"`
  - `id` (`audit-logs-v2-get-account-audit-logs.response.200.result.id`; string, optional) — A unique identifier for the audit log entry.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `raw` (`audit-logs-v2-get-account-audit-logs.response.200.result.raw`; object, optional) — Provides raw information about the request and response.
    - `cf_ray_id` (`audit-logs-v2-get-account-audit-logs.response.200.result.raw.cf_ray_id`; string, optional) — The Cloudflare Ray ID for the request.
      - example: `"8e9b1c60ef9e1c9a"`
    - `method` (`audit-logs-v2-get-account-audit-logs.response.200.result.raw.method`; string, optional) — The HTTP method of the request.
      - example: `"POST"`
    - `status_code` (`audit-logs-v2-get-account-audit-logs.response.200.result.raw.status_code`; integer, optional) — The HTTP response status code returned by the API.
      - example: `200`
    - `uri` (`audit-logs-v2-get-account-audit-logs.response.200.result.raw.uri`; string, optional) — The URI of the request.
      - example: `"/accounts/4bb334f7c94c4a29a045f03944f072e5/members"`
    - `user_agent` (`audit-logs-v2-get-account-audit-logs.response.200.result.raw.user_agent`; string, optional) — The client's user agent string sent with the request.
      - example: `"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Safari/605.1.15"`
  - `resource` (`audit-logs-v2-get-account-audit-logs.response.200.result.resource`; object, optional) — Provides details about the affected resource.
    - `id` (`audit-logs-v2-get-account-audit-logs.response.200.result.resource.id`; string, optional) — The unique identifier for the affected resource.
    - `product` (`audit-logs-v2-get-account-audit-logs.response.200.result.resource.product`; string, optional) — The Cloudflare product associated with the resource.
      - example: `"members"`
    - `request` (`audit-logs-v2-get-account-audit-logs.response.200.result.resource.request`; object, optional)
    - `response` (`audit-logs-v2-get-account-audit-logs.response.200.result.resource.response`; object, optional)
    - `scope` (`audit-logs-v2-get-account-audit-logs.response.200.result.resource.scope`; object, optional) — The scope of the resource.
      - example: `"accounts"`
    - `type` (`audit-logs-v2-get-account-audit-logs.response.200.result.resource.type`; string, optional) — The type of the resource.
  - `zone` (`audit-logs-v2-get-account-audit-logs.response.200.result.zone`; object, optional) — Provides details about the zone affected by the action.
    - `id` (`audit-logs-v2-get-account-audit-logs.response.200.result.zone.id`; string, optional) — A string that identifies the zone id.
    - `name` (`audit-logs-v2-get-account-audit-logs.response.200.result.zone.name`; string, optional) — A string that identifies the zone name.
      - example: `"example.com"`

### 4XX

Get account audit logs failed response

#### Example

```json
{
  "errors": [
    {
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`audit-logs-v2-get-account-audit-logs.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`audit-logs-v2-get-account-audit-logs.response.4XX.errors.message`; string, required) — A text description of this message.
    - example: `"No route for the URI"`
- `success` (`audit-logs-v2-get-account-audit-logs.response.4XX.success`; boolean, required) — Indicates whether the API call was failed
  - one of `false` · example: `false`
- `messages` (`audit-logs-v2-get-account-audit-logs.response.4XX.messages`; array of object, optional)
  - example: `[]`
  - `message` (`audit-logs-v2-get-account-audit-logs.response.4XX.messages.message`; string, optional)


Source: https://docs.cf-api-docs.workers.dev/api/accounts/logs/audit/methods/list/index.md
