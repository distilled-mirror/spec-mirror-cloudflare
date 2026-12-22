---
title: "Initiate video uploads using TUS"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Initiate video uploads using TUS

Path: API Reference › Stream › Videos

`POST /accounts/{account_id}/media`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media`

Initiates a video upload using the TUS protocol. On success, the server responds with a status code 201 (created) and includes a `location` header to indicate where the content should be uploaded. Refer to https://tus.io for protocol details.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-videos-initiate-video-uploads-using-tus-media-alias.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `direct_user` (`stream-videos-initiate-video-uploads-using-tus-media-alias.query.direct_user`; boolean, optional) — Provisions a URL to let your end users upload videos directly to Cloudflare Stream without exposing your API token to clients.
  - default: `false` · example: `true`

## Header parameters

- `Tus-Resumable` (`stream-videos-initiate-video-uploads-using-tus-media-alias.header.Tus-Resumable`; string, required) — Specifies the TUS protocol version. This value must be included in every upload request. Notes: The only supported version of TUS protocol is 1.0.0.
  - one of `"1.0.0"` · example: `"1.0.0"`
- `Upload-Length` (`stream-videos-initiate-video-uploads-using-tus-media-alias.header.Upload-Length`; integer, required) — Indicates the size of the entire upload in bytes. The value must be a non-negative integer.
  - minimum: `0`
- `Upload-Creator` (`stream-videos-initiate-video-uploads-using-tus-media-alias.header.Upload-Creator`; string, optional) — A user-defined identifier for the media creator.
  - maxLength: `64` · example: `"creator-id_abcde12345"`
- `Upload-Metadata` (`stream-videos-initiate-video-uploads-using-tus-media-alias.header.Upload-Metadata`; string, optional) — Comma-separated key-value pairs following the TUS protocol specification. Values are Base-64 encoded. Supported keys: `name`, `requiresignedurls`, `allowedorigins`, `thumbnailtimestamppct`, `watermark`, `scheduleddeletion`, `maxdurationseconds`, `encodingmode`. `encodingmode` accepts `default` or `previewFirst`.
  - example: `"name aGVsbG8gd29ybGQ=, requiresignedurls, allowedorigins ZXhhbXBsZS5jb20sdGVzdC5jb20=, encodingmode cHJldmlld0ZpcnN0"`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "Tus-Resumable: $TUS_RESUMABLE" \
    -H "Upload-Length: $UPLOAD_LENGTH"
```

## Responses

### 201

Initiate video uploads using TUS response. Returns a 201 Created status with Location header for TUS uploads.

Headers:

- `Location` (`stream-videos-initiate-video-uploads-using-tus-media-alias.response.201.header.Location`; string, optional) — The URL where the upload should be sent.
- `Stream-Media-ID` (`stream-videos-initiate-video-uploads-using-tus-media-alias.response.201.header.Stream-Media-ID`; string, optional) — The unique identifier for the video being uploaded.
- `Tus-Resumable` (`stream-videos-initiate-video-uploads-using-tus-media-alias.response.201.header.Tus-Resumable`; string, optional) — The TUS protocol version.
  - example: `"1.0.0"`

### 4XX

Initiate video uploads using TUS response failure.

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

- `errors` (`stream-videos-initiate-video-uploads-using-tus-media-alias.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-videos-initiate-video-uploads-using-tus-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-videos-initiate-video-uploads-using-tus-media-alias.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-videos-initiate-video-uploads-using-tus-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/methods/create-media-alias/index.md
