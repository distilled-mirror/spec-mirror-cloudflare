---
title: "Show email unsubscribe details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Show email unsubscribe details

Path: API Reference › Alerting › Policies › Email

`GET /accounts/{account_id}/alerting/v3/policies/{policy_id}/email/unsubscribe`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/policies/{policy_id}/email/unsubscribe`

Shows details for unsubscribing an email address from a notification policy.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Zero Trust: PII Read`, `Notifications Write`, `Notifications Read`, `Account Settings Write`, `Account Settings Read`.

## Path parameters

- `account_id` (`notification-policies-show-email-unsubscribe-details.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`notification-policies-show-email-unsubscribe-details.path.policy_id`; string, required) — The unique identifier of a notification policy
  - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`

## Query parameters

- `email` (`notification-policies-show-email-unsubscribe-details.query.email`; string, required)
  - format: `email`
- `token` (`notification-policies-show-email-unsubscribe-details.query.token`; string, required)

## Code samples

### cf CLI

```cf
cf alerting policies email details <policy-id> \
    --email <email> \
    --token <token>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/policies/$POLICY_ID/email/unsubscribe \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "email=$EMAIL" \
    --url-query "token=$TOKEN"
```

## Responses

### 200

Show email unsubscribe details response

#### Body (application/json)

- `errors` (`notification-policies-show-email-unsubscribe-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-show-email-unsubscribe-details.response.200.errors.message`; string, required)
  - `code` (`notification-policies-show-email-unsubscribe-details.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-policies-show-email-unsubscribe-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-show-email-unsubscribe-details.response.200.messages.message`; string, required)
  - `code` (`notification-policies-show-email-unsubscribe-details.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-policies-show-email-unsubscribe-details.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-policies-show-email-unsubscribe-details.response.200.result`; object, optional) — Response body for the GET show-unsubscribe-details endpoint. All fields are populated.
  - `account_id` (`notification-policies-show-email-unsubscribe-details.response.200.result.account_id`; string, optional) — The account id
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `email` (`notification-policies-show-email-unsubscribe-details.response.200.result.email`; string, optional)
    - format: `email`
  - `id` (`notification-policies-show-email-unsubscribe-details.response.200.result.id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `name` (`notification-policies-show-email-unsubscribe-details.response.200.result.name`; string, optional) — Name of the policy.
    - example: `"SSL Notification Event Policy"`
  - `token` (`notification-policies-show-email-unsubscribe-details.response.200.result.token`; string, optional)

##### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "email": "user@example.com",
    "id": "0da2b59ef118439d8097bdfb215203c9",
    "name": "SSL Notification Event Policy",
    "token": "string"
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

Show email unsubscribe details response failure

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

- `errors` (`notification-policies-show-email-unsubscribe-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-policies-show-email-unsubscribe-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-policies-show-email-unsubscribe-details.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/policies/email/methods/details/index.md
