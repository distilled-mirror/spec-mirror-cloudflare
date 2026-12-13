---
title: "Delete Zone Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Zone Subscription

Path: API Reference › Zones › Subscriptions

`DELETE /zones/{zone_id}/subscriptions`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/subscriptions`

Deletes a zone's subscription. Retained for audit-log coverage. Use the singular `/zones/{zone_id}/subscription` path instead.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`zone-subscription-delete-zone-subscriptions.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/subscriptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Zone Subscription response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "subscription_id": "506e3185e9c882d175a2d0cb0093d9f2"
  },
  "success": true
}
```

- `errors` (`zone-subscription-delete-zone-subscriptions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-subscription-delete-zone-subscriptions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-subscription-delete-zone-subscriptions.response.200.errors.message`; string, required)
- `messages` (`zone-subscription-delete-zone-subscriptions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-subscription-delete-zone-subscriptions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-subscription-delete-zone-subscriptions.response.200.messages.message`; string, required)
- `result` (`zone-subscription-delete-zone-subscriptions.response.200.result`; object, required)
  - `subscription_id` (`zone-subscription-delete-zone-subscriptions.response.200.result.subscription_id`; string, optional) — Subscription identifier tag.
    - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`
- `success` (`zone-subscription-delete-zone-subscriptions.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete Zone Subscription response failure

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

- `errors` (`zone-subscription-delete-zone-subscriptions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-subscription-delete-zone-subscriptions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-subscription-delete-zone-subscriptions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-subscription-delete-zone-subscriptions.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/subscriptions/methods/delete-bulk/index.md
