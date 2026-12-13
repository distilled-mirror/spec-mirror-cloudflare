---
title: "Delete a Finetune"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Finetune

Path: API Reference › AI › Finetunes

`DELETE /accounts/{account_id}/ai/finetunes/{finetune_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/finetunes/{finetune_id}`

Delete a finetune. Any in-flight requests referencing the lora will fail after the files are deleted.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-delete-finetune.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `finetune_id` (`workers-ai-delete-finetune.path.finetune_id`; string, required)
  - example: `"bc451aef-f723-4b26-a6b2-901afd2e7a8a"`

## Code samples

### cf CLI

```cf
cf ai finetunes delete <finetune-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/finetunes/$FINETUNE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Finetune deleted successfully.

#### Example

```json
{
  "result": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string"
  },
  "success": true
}
```

- `result` (`workers-ai-delete-finetune.response.200.result`; object, required)
  - `id` (`workers-ai-delete-finetune.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`workers-ai-delete-finetune.response.200.result.name`; string, required)
- `success` (`workers-ai-delete-finetune.response.200.success`; boolean, required)

### 404

Finetune not found.

#### Example

```json
{
  "errors": [
    {}
  ],
  "success": true
}
```

- `errors` (`workers-ai-delete-finetune.response.404.errors`; array of object, required)
- `success` (`workers-ai-delete-finetune.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai/finetunes/methods/delete/index.md
