---
title: "Delete Health Check"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Health Check

Path: API Reference › Smart Shield › Health Checks

`DELETE /zones/{zone_id}/smart_shield/healthchecks/{healthcheck_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/smart_shield/healthchecks/{healthcheck_id}`

Delete a health check.

Accepted token permissions (at least one required): `Health Checks Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `healthcheck_id` (`smart-shield-delete-health-check.path.healthcheck_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`smart-shield-delete-health-check.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf smart-shield health-checks delete <healthcheck-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/smart_shield/healthchecks/$HEALTHCHECK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Health Check response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  },
  "success": true
}
```

- `errors` (`smart-shield-delete-health-check.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-delete-health-check.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-delete-health-check.response.200.errors.message`; string, required)
- `messages` (`smart-shield-delete-health-check.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-delete-health-check.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-delete-health-check.response.200.messages.message`; string, required)
- `result` (`smart-shield-delete-health-check.response.200.result`; object, required)
  - `id` (`smart-shield-delete-health-check.response.200.result.id`; string, optional) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `success` (`smart-shield-delete-health-check.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete Health Check response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "An error occurred."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`smart-shield-delete-health-check.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`smart-shield-delete-health-check.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`smart-shield-delete-health-check.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`smart-shield-delete-health-check.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/smart-shield/health-checks/methods/delete/index.md
