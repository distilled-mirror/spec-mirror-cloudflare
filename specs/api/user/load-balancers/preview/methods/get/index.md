---
title: "Preview Result"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Preview Result

Path: API Reference › User › Load Balancers › Preview

`GET /user/load_balancers/preview/{preview_id}`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/preview/{preview_id}`

Get the result of a previous preview operation using the provided preview_id.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `preview_id` (`load-balancer-monitors-preview-result.path.preview_id`; unknown, required)
  - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`

## Code samples

### cf CLI

```cf
cf user load-balancers preview get <preview-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/load_balancers/preview/$PREVIEW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Preview Result response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "abwlnp5jbqn45ecgxd03erbgtxtqai0d": {
      "healthy": true,
      "origins": [
        {
          "originone.example.com.": {
            "failure_reason": "No failures",
            "healthy": true,
            "response_code": 200,
            "rtt": "66ms"
          }
        }
      ]
    }
  }
}
```

- `errors` (`load-balancer-monitors-preview-result.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-preview-result.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-preview-result.response.200.errors.message`; string, required)
- `messages` (`load-balancer-monitors-preview-result.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-preview-result.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-preview-result.response.200.messages.message`; string, required)
- `success` (`load-balancer-monitors-preview-result.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-monitors-preview-result.response.200.result`; map of object, required) — Resulting health data from a preview operation.
  - example: `{"abwlnp5jbqn45ecgxd03erbgtxtqai0d":{"healthy":true,"origins":[{"originone.example.com.":{"failure_reason":"No failures","healthy":true,"response_code":200,"rtt":"66ms"}}]}}`

### 4XX

Preview Result response failure.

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

- `errors` (`load-balancer-monitors-preview-result.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-monitors-preview-result.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-monitors-preview-result.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-monitors-preview-result.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/preview/methods/get/index.md
