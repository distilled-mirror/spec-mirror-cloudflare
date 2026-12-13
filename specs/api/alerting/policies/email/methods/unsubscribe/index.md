---
title: "Unsubscribe email from a Notification policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Unsubscribe email from a Notification policy

Path: API Reference › Alerting › Policies › Email

`POST /accounts/{account_id}/alerting/v3/policies/{policy_id}/email/unsubscribe`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/policies/{policy_id}/email/unsubscribe`

Unsubscribes an email address from a notification policy.

## Path parameters

- `account_id` (`notification-policies-unsubscribe-email-from-notification-policy.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`notification-policies-unsubscribe-email-from-notification-policy.path.policy_id`; string, required) — The unique identifier of a notification policy
  - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`

## Query parameters

- `email` (`notification-policies-unsubscribe-email-from-notification-policy.query.email`; string, required)
  - format: `email`
- `token` (`notification-policies-unsubscribe-email-from-notification-policy.query.token`; string, required)

## Code samples

### cf CLI

```cf
cf alerting policies email unsubscribe <policy-id> \
    --email <email> \
    --token <token>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/policies/$POLICY_ID/email/unsubscribe \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "email=$EMAIL" \
    --url-query "token=$TOKEN"
```

## Responses

### 200

Unsubscribe email from Notification policy response

#### Body (application/json)

- `errors` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.errors.message`; string, required)
  - `code` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.messages.message`; string, required)
  - `code` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.result`; object, optional) — Response body for the POST unsubscribe endpoint. name and token are not returned.
  - `account_id` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.result.account_id`; string, optional) — The account id
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `email` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.result.email`; string, optional)
    - format: `email`
  - `id` (`notification-policies-unsubscribe-email-from-notification-policy.response.200.result.id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`

##### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "email": "user@example.com",
    "id": "0da2b59ef118439d8097bdfb215203c9"
  }
}
```

#### Body (text/html)

Type: `string`

##### Example

```text
string
```

### 4XX

Unsubscribe email from Notification policy response failure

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
  "success": false
}
```

- `errors` (`notification-policies-unsubscribe-email-from-notification-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-policies-unsubscribe-email-from-notification-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-policies-unsubscribe-email-from-notification-policy.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/policies/email/methods/unsubscribe/index.md
