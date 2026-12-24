---
title: "Get Access reusable policy usage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Access reusable policy usage

Path: API Reference › Zero Trust › Access › Policies › Usage

`GET /accounts/{account_id}/access/policies/{policy_id}/usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/policies/{policy_id}/usage`

Lists applications you can read in the policy owner's account that use this policy.
For each other account using the policy, returns only the account tag and application count.
Returns HTTP 403 if you have no read access to policies or no read access to applications.
Pagination and `result_info` apply only to `apps`.
Local applications are sorted by `name` ascending, then `created_at` (oldest first), then `uid` ascending.

Accepted token permissions (at least one required): `Access: Policies Write`, `Access: Policies Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Apps and Policies Write`, `Access: Apps and Policies Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-policies-get-access-reusable-policy-usage.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`access-policies-get-access-reusable-policy-usage.path.policy_id`; string, required) — The UUID of the policy
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `page` (`access-policies-get-access-reusable-policy-usage.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-policies-get-access-reusable-policy-usage.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf zero-trust access policies usage get <policy-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/policies/$POLICY_ID/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Applications using the reusable policy.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "apps": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "Admin Site"
      }
    ],
    "cross_account": [
      {
        "account_tag": "string",
        "app_count": 2
      }
    ]
  },
  "result_info": {
    "page": 0,
    "per_page": 0,
    "total_count": 0
  }
}
```

- `errors` (`access-policies-get-access-reusable-policy-usage.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-get-access-reusable-policy-usage.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-get-access-reusable-policy-usage.response.200.errors.message`; string, required)
  - `documentation_url` (`access-policies-get-access-reusable-policy-usage.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-policies-get-access-reusable-policy-usage.response.200.errors.source`; object, optional)
    - `pointer` (`access-policies-get-access-reusable-policy-usage.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-policies-get-access-reusable-policy-usage.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-get-access-reusable-policy-usage.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-get-access-reusable-policy-usage.response.200.messages.message`; string, required)
  - `documentation_url` (`access-policies-get-access-reusable-policy-usage.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-policies-get-access-reusable-policy-usage.response.200.messages.source`; object, optional)
    - `pointer` (`access-policies-get-access-reusable-policy-usage.response.200.messages.source.pointer`; string, optional)
- `success` (`access-policies-get-access-reusable-policy-usage.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policies-get-access-reusable-policy-usage.response.200.result`; object, optional) — Local applications and application counts for other accounts using the policy.
  - `apps` (`access-policies-get-access-reusable-policy-usage.response.200.result.apps`; array of object, required) — Applications in the policy owner's account on the requested page.
    - `id` (`access-policies-get-access-reusable-policy-usage.response.200.result.apps.id`; string, required) — The application ID.
      - format: `uuid`
    - `name` (`access-policies-get-access-reusable-policy-usage.response.200.result.apps.name`; string, required) — The name of the application.
      - example: `"Admin Site"`
  - `cross_account` (`access-policies-get-access-reusable-policy-usage.response.200.result.cross_account`; array of object, required) — Application counts for all other accounts using the policy.
    - `account_tag` (`access-policies-get-access-reusable-policy-usage.response.200.result.cross_account.account_tag`; string, required) — The consumer account ID.
    - `app_count` (`access-policies-get-access-reusable-policy-usage.response.200.result.cross_account.app_count`; integer, required) — Number of access applications currently using this policy.
      - example: `2`
- `result_info` (`access-policies-get-access-reusable-policy-usage.response.200.result_info`; object, optional) — Pagination details for applications in the policy owner's account.
  - `page` (`access-policies-get-access-reusable-policy-usage.response.200.result_info.page`; integer, optional) — Current page number, starting at 1.
  - `per_page` (`access-policies-get-access-reusable-policy-usage.response.200.result_info.per_page`; integer, optional) — Maximum number of local applications per page.
  - `total_count` (`access-policies-get-access-reusable-policy-usage.response.200.result_info.total_count`; integer, optional) — Number of readable local applications before pagination.

### 4XX

Get Access reusable policy usage response failure.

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

- `errors` (`access-policies-get-access-reusable-policy-usage.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policies-get-access-reusable-policy-usage.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policies-get-access-reusable-policy-usage.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policies-get-access-reusable-policy-usage.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/policies/usage/methods/get/index.md
