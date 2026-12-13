---
title: "Test a Notification policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Test a Notification policy

Path: API Reference › Alerting › Policies

`POST /accounts/{account_id}/alerting/v3/policies/{policy_id}/test`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/policies/{policy_id}/test`

Send a test notification for a policy to verify delivery mechanisms are working as expected.

Accepted token permissions (at least one required): `Observability Write`, `Notifications Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-policies-test-a-notification-policy.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`notification-policies-test-a-notification-policy.path.policy_id`; string, required) — The unique identifier of a notification policy
  - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`

## Request body

Optional configuration for the test notification. When omitted, a default INFO-severity test alert is sent.

- `severity` (`notification-policies-test-a-notification-policy.severity`; integer, optional) — Severity level for the test alert. Defaults to INFO (1) if omitted.
  - one of `0`, `1`, `2`, `3`, `4` · example: `1`
- `source` (`notification-policies-test-a-notification-policy.source`; string, optional) — Source identifier for the test alert.
- `state_correlation_id` (`notification-policies-test-a-notification-policy.state_correlation_id`; string, optional) — Correlation ID for stateful test alerts. Required when state_event is set.
- `state_event` (`notification-policies-test-a-notification-policy.state_event`; integer, optional) — State event type for stateful test alerts. Use with state_correlation_id.
  - one of `0`, `1`, `2`

## Example request

```json
{
  "severity": 1,
  "source": "string",
  "state_correlation_id": "string",
  "state_event": 0
}
```

## Code samples

### cf CLI

```cf
cf alerting policies test <policy-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/policies/$POLICY_ID/test \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"severity":1}'
```

## Responses

### 200

Test a Notification policy response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`notification-policies-test-a-notification-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-test-a-notification-policy.response.200.errors.message`; string, required)
  - `code` (`notification-policies-test-a-notification-policy.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-policies-test-a-notification-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-test-a-notification-policy.response.200.messages.message`; string, required)
  - `code` (`notification-policies-test-a-notification-policy.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-policies-test-a-notification-policy.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Test a Notification policy response failure. Common causes include an invalid or non-existent policy ID, or a delivery mechanism that is unreachable.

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

- `errors` (`notification-policies-test-a-notification-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-policies-test-a-notification-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-policies-test-a-notification-policy.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/policies/methods/test/index.md
