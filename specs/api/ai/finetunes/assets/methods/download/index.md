---
title: "Download a Finetune Asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download a Finetune Asset

Path: API Reference › AI › Finetunes › Assets

`GET /accounts/{account_id}/ai/finetunes/{finetune_id}/finetune-assets/{file_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/finetunes/{finetune_id}/finetune-assets/{file_name}`

Returns a pre-signed R2 URL for downloading a finetune asset file.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-download-finetune-asset.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `finetune_id` (`workers-ai-download-finetune-asset.path.finetune_id`; string, required)
  - example: `"bc451aef-f723-4b26-a6b2-901afd2e7a8a"`
- `file_name` (`workers-ai-download-finetune-asset.path.file_name`; string, required)
  - example: `"adapter_model.safetensors"`

## Code samples

### cf CLI

```cf
cf ai finetunes assets download <file-name> \
    --finetune-id <finetune-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/finetunes/$FINETUNE_ID/finetune-assets/$FILE_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Pre-signed download URL.

#### Example

```json
{
  "result": {
    "file_name": "string",
    "file_url": "string"
  },
  "success": true
}
```

- `result` (`workers-ai-download-finetune-asset.response.200.result`; object, required)
  - `file_name` (`workers-ai-download-finetune-asset.response.200.result.file_name`; string, required)
  - `file_url` (`workers-ai-download-finetune-asset.response.200.result.file_url`; string, required)
- `success` (`workers-ai-download-finetune-asset.response.200.success`; boolean, required)

### 404

Finetune or asset not found.

#### Example

```json
{
  "errors": [
    {}
  ],
  "success": true
}
```

- `errors` (`workers-ai-download-finetune-asset.response.404.errors`; array of object, required)
- `success` (`workers-ai-download-finetune-asset.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai/finetunes/assets/methods/download/index.md
