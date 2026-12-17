---
title: "Delete an output"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an output

Path: API Reference › Stream › Live Inputs › Outputs

`DELETE /accounts/{account_id}/media/live_inputs/{live_input_identifier}/outputs/{output_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/live_inputs/{live_input_identifier}/outputs/{output_identifier}`

Deletes an output and removes it from the associated live input.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `output_identifier` (`stream-live-inputs-delete-an-output-media-alias.path.output_identifier`; string, required) — A unique identifier for the output.
  - maxLength: `32` · example: `"baea4d9c515887b80289d5c33cf01145"`
- `live_input_identifier` (`stream-live-inputs-delete-an-output-media-alias.path.live_input_identifier`; string, required) — A unique identifier for a live input.
  - maxLength: `32` · example: `"66be4bf738797e01e1fca35a7bdecdcd"`
- `account_id` (`stream-live-inputs-delete-an-output-media-alias.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/live_inputs/$LIVE_INPUT_IDENTIFIER/outputs/$OUTPUT_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete an output response.

### 4XX

Delete an output response failure.


Source: https://docs.cf-api-docs.workers.dev/api/stream/live-inputs/outputs/methods/delete-media-alias/index.md
