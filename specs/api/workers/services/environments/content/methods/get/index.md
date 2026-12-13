---
title: "Get Worker Environment Script Content"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Worker Environment Script Content

> **Deprecated.**

Path: API Reference › Workers › Services › Environments › Content

`GET /accounts/{account_id}/workers/services/{service_name}/environments/{environment_name}/content`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/services/{service_name}/environments/{environment_name}/content`

Get Worker script content for an environment.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-environment-get-script-content.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `service_name` (`worker-environment-get-script-content.path.service_name`; string, required) — Name of Worker to bind to.
  - example: `"my-worker"`
- `environment_name` (`worker-environment-get-script-content.path.environment_name`; string, required) — Optional environment if the Worker utilizes one.
  - example: `"production"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/services/$SERVICE_NAME/environments/$ENVIRONMENT_NAME/content \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get script content.

#### Example

```text
string
```

#### Body (*/*)

Type: `string`

- format: `binary`

### 204

The Worker has no script content, such as a Worker that only serves static assets.

### 4XX

Get script content failure.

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

- `errors` (`worker-environment-get-script-content.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-environment-get-script-content.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-environment-get-script-content.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-environment-get-script-content.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/services/environments/content/methods/get/index.md
