---
title: "Delete an IP Access rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an IP Access rule

Path: API Reference › User › Firewall › Access Rules

`DELETE /user/firewall/access_rules/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/user/firewall/access_rules/rules/{rule_id}`

Deletes an IP Access rule at the user level.

Note: Deleting a user-level rule will affect all zones owned by the user.

Accepted token permissions (at least one required): `Account Firewall Access Rules Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.path.rule_id`; string, required) — Unique identifier for a rule.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf user firewall access-rules delete <rule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/user/firewall/access_rules/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete an IP Access rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "92f17202ed8bd63d69a66b86a49a8f6b"
  },
  "success": true
}
```

- `errors` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.errors.message`; string, required)
- `messages` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.messages.message`; string, required)
- `result` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.result`; object, required)
  - `id` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.result.id`; string, optional) — The unique identifier of the IP Access rule.
    - maxLength: `32` · example: `"92f17202ed8bd63d69a66b86a49a8f6b"`
- `success` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete an IP Access rule response failure.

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

- `errors` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-access-rules-for-a-user-delete-an-ip-access-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/firewall/access-rules/methods/delete/index.md
