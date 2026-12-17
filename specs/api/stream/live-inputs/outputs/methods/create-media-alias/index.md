---
title: "Create a new output, connected to a live input"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new output, connected to a live input

Path: API Reference › Stream › Live Inputs › Outputs

`POST /accounts/{account_id}/media/live_inputs/{live_input_identifier}/outputs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/live_inputs/{live_input_identifier}/outputs`

Creates a new output that can be used to simulcast or restream live video to other RTMP or SRT destinations. Outputs are always linked to a specific live input — one live input can have many outputs.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `live_input_identifier` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.path.live_input_identifier`; string, required) — A unique identifier for a live input.
  - maxLength: `32` · example: `"66be4bf738797e01e1fca35a7bdecdcd"`
- `account_id` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `streamKey` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.streamKey`; string, required) — The streamKey used to authenticate against an output's target.
  - example: `"uzya-f19y-g2g9-a2ee-51j2"`
- `url` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.url`; string, required) — The URL an output uses to restream.
  - example: `"rtmp://a.rtmp.youtube.com/live2"`
- `enabled` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.enabled`; boolean, optional) — When enabled, live video streamed to the associated live input will be sent to the output URL. When disabled, live video will not be sent to the output URL, even when streaming to the associated live input. Use this to control precisely when you start and stop simulcasting to specific destinations like YouTube and Twitch.
  - default: `true` · example: `true`

## Example request

```json
{
  "enabled": true,
  "streamKey": "uzya-f19y-g2g9-a2ee-51j2",
  "url": "rtmp://a.rtmp.youtube.com/live2"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/live_inputs/$LIVE_INPUT_IDENTIFIER/outputs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"streamKey":"uzya-f19y-g2g9-a2ee-51j2","url":"rtmp://a.rtmp.youtube.com/live2"}'
```

## Responses

### 200

Create a new output, connected to a live input response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enabled": true,
    "streamKey": "uzya-f19y-g2g9-a2ee-51j2",
    "uid": "baea4d9c515887b80289d5c33cf01145",
    "url": "rtmp://a.rtmp.youtube.com/live2"
  }
}
```

- `errors` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.errors.source`; object, optional)
    - `pointer` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.messages.source`; object, optional)
    - `pointer` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.result`; object, optional)
  - `enabled` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.result.enabled`; boolean, optional) — When enabled, live video streamed to the associated live input will be sent to the output URL. When disabled, live video will not be sent to the output URL, even when streaming to the associated live input. Use this to control precisely when you start and stop simulcasting to specific destinations like YouTube and Twitch.
    - default: `true` · example: `true`
  - `streamKey` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.result.streamKey`; string, optional) — The streamKey used to authenticate against an output's target.
    - example: `"uzya-f19y-g2g9-a2ee-51j2"`
  - `uid` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.result.uid`; string, optional) — A unique identifier for the output.
    - maxLength: `32` · example: `"baea4d9c515887b80289d5c33cf01145"`
  - `url` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.200.result.url`; string, optional) — The URL an output uses to restream.
    - example: `"rtmp://a.rtmp.youtube.com/live2"`

### 4XX

Create a new output, connected to a live input response failure.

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

- `errors` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-live-inputs-create-a-new-output,-connected-to-a-live-input-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/live-inputs/outputs/methods/create-media-alias/index.md
