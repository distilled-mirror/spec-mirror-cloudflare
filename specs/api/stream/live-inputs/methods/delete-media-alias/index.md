---
title: "Delete a live input"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a live input

Path: API Reference › Stream › Live Inputs

`DELETE /accounts/{account_id}/media/live_inputs/{live_input_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/live_inputs/{live_input_identifier}`

Permanently delete a live input, making it inaccessible and blocking current and future broadcasts to it. Existing recordings will be retained.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `live_input_identifier` (`stream-live-inputs-delete-a-live-input-media-alias.path.live_input_identifier`; string, required) — A unique identifier for a live input.
  - maxLength: `32` · example: `"66be4bf738797e01e1fca35a7bdecdcd"`
- `account_id` (`stream-live-inputs-delete-a-live-input-media-alias.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/live_inputs/$LIVE_INPUT_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete a live input response.

### 4XX

Delete a live input response failure.


Source: https://docs.cf-api-docs.workers.dev/api/stream/live-inputs/methods/delete-media-alias/index.md
