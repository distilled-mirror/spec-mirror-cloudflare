---
title: "Create a New Request Asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a New Request Asset

Path: API Reference › Cloudforce One › Requests › Asset New

`POST /accounts/{account_id}/cloudforce-one/requests/{request_id}/asset/new`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/{request_id}/asset/new`

Uploads a new asset to a Cloudforce One intelligence request.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-request-asset-new.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `request_id` (`cloudforce-one-request-asset-new.path.request_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body (multipart/form-data)

_Required._

- `source` (`cloudforce-one-request-asset-new.source`; string, optional) — Asset file to upload.
  - example: `"@/Users/me/example.docx"`

## Example request

```text
{
  "source": "@/Users/me/example.docx"
}
```

## Responses

### 200

Create request asset response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2022-01-01T00:00:00Z",
    "description": "example description",
    "file_type": "docx",
    "id": 0,
    "name": "example.docx"
  }
}
```

- `errors` (`cloudforce-one-request-asset-new.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-new.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-new.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-new.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-new.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-new.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-request-asset-new.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-new.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-new.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-new.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-new.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-new.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-new.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-request-asset-new.response.200.result`; object, optional)
  - `id` (`cloudforce-one-request-asset-new.response.200.result.id`; integer, required) — Asset ID.
  - `name` (`cloudforce-one-request-asset-new.response.200.result.name`; string, required) — Asset name.
    - example: `"example.docx"`
  - `created` (`cloudforce-one-request-asset-new.response.200.result.created`; string, optional) — Defines the asset creation time.
    - format: `date-time` · example: `"2022-01-01T00:00:00Z"`
  - `description` (`cloudforce-one-request-asset-new.response.200.result.description`; string, optional) — Asset description.
    - example: `"example description"`
  - `file_type` (`cloudforce-one-request-asset-new.response.200.result.file_type`; string, optional) — Asset file type.
    - example: `"docx"`

### 4XX

Create request asset response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10433,
      "message": "request error"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`cloudforce-one-request-asset-new.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-request-asset-new.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-new.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-new.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-new.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-new.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-new.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-new.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/asset-new/methods/create/index.md
