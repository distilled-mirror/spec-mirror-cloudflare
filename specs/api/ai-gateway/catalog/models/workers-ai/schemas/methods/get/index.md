---
title: "Get a public Workers AI model schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a public Workers AI model schema

Path: API Reference › AI Gateway › Catalog › Models › Workers AI › Schemas

`GET /ai/catalog/models/@cf/{author}/{name}/schema`

URL: `https://api.cloudflare.com/client/v4/ai/catalog/models/@cf/{author}/{name}/schema`

Gets the input and output JSON Schemas for a published Workers AI model whose ID has the form @cf/author/name. Returns 404 when the model has no published schema, such as a catalog-only Workers AI listing without an imported schema.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- 

## Path parameters

- `author` (`ai-model-catalog-get-workers-ai-model-schema.path.author`; string, required) — The middle part of a Workers AI model ID. For @cf/aisingapore/gemma-sea-lion-v4-27b-it, use aisingapore.
  - example: `"aisingapore"`
- `name` (`ai-model-catalog-get-workers-ai-model-schema.path.name`; string, required) — The last part of a Workers AI model ID. For @cf/aisingapore/gemma-sea-lion-v4-27b-it, use gemma-sea-lion-v4-27b-it.
  - example: `"gemma-sea-lion-v4-27b-it"`

## Code samples

### cf CLI

```cf
cf ai-gateway catalog models workers-ai schemas get <name> \
    --author <author>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/ai/catalog/models/@cf/$AUTHOR/$NAME/schema \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Input and output JSON Schemas for a model.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "model_id": "google/gemini-2.5-flash",
    "schema": {
      "input": {},
      "output": {}
    },
    "version": "1.0.0"
  }
}
```

- `errors` (`ai-model-catalog-get-workers-ai-model-schema.response.200.errors`; array of object, required) — Always empty for a successful request.
- `messages` (`ai-model-catalog-get-workers-ai-model-schema.response.200.messages`; array of object, required) — Always empty.
- `success` (`ai-model-catalog-get-workers-ai-model-schema.response.200.success`; boolean, required) — Always true for a successful request.
  - one of `true`
- `result` (`ai-model-catalog-get-workers-ai-model-schema.response.200.result`; object, required) — The model's input and output JSON Schemas.
  - `model_id` (`ai-model-catalog-get-workers-ai-model-schema.response.200.result.model_id`; string, required) — Canonical model ID.
    - example: `"google/gemini-2.5-flash"`
  - `schema` (`ai-model-catalog-get-workers-ai-model-schema.response.200.result.schema`; object, required) — JSON Schemas for the model's request and response bodies.
    - `input` (`ai-model-catalog-get-workers-ai-model-schema.response.200.result.schema.input`; object, required) — JSON Schema for the request body.
    - `output` (`ai-model-catalog-get-workers-ai-model-schema.response.200.result.schema.output`; object, required) — JSON Schema for the response body.
  - `version` (`ai-model-catalog-get-workers-ai-model-schema.response.200.result.version`; string, required) — Version of the schema format.
    - example: `"1.0.0"`

### 400

Invalid path or query parameter.

#### Example

```json
{
  "errors": [
    {
      "code": 7004,
      "message": "Model not found"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`ai-model-catalog-get-workers-ai-model-schema.response.400.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-get-workers-ai-model-schema.response.400.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-get-workers-ai-model-schema.response.400.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-get-workers-ai-model-schema.response.400.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-get-workers-ai-model-schema.response.400.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-get-workers-ai-model-schema.response.400.success`; boolean, required) — Always false for a failed request.
  - one of `false`

### 404

Model not found, private, or without a published schema.

#### Example

```json
{
  "errors": [
    {
      "code": 7004,
      "message": "Model not found"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`ai-model-catalog-get-workers-ai-model-schema.response.404.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-get-workers-ai-model-schema.response.404.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-get-workers-ai-model-schema.response.404.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-get-workers-ai-model-schema.response.404.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-get-workers-ai-model-schema.response.404.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-get-workers-ai-model-schema.response.404.success`; boolean, required) — Always false for a failed request.
  - one of `false`

### 429

Anonymous request limit exceeded. Retry after 60 seconds.

#### Example

```json
{
  "errors": [
    {
      "code": 7004,
      "message": "Model not found"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

Headers:

- `Retry-After` (`ai-model-catalog-get-workers-ai-model-schema.response.429.header.Retry-After`; integer, optional) — Seconds to wait before you send the request again.
  - example: `60`

Body:

- `errors` (`ai-model-catalog-get-workers-ai-model-schema.response.429.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-get-workers-ai-model-schema.response.429.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-get-workers-ai-model-schema.response.429.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-get-workers-ai-model-schema.response.429.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-get-workers-ai-model-schema.response.429.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-get-workers-ai-model-schema.response.429.success`; boolean, required) — Always false for a failed request.
  - one of `false`

### 500

Internal error, such as a stored model record that cannot be read.

#### Example

```json
{
  "errors": [
    {
      "code": 7004,
      "message": "Model not found"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`ai-model-catalog-get-workers-ai-model-schema.response.500.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-get-workers-ai-model-schema.response.500.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-get-workers-ai-model-schema.response.500.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-get-workers-ai-model-schema.response.500.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-get-workers-ai-model-schema.response.500.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-get-workers-ai-model-schema.response.500.success`; boolean, required) — Always false for a failed request.
  - one of `false`

### 503

Anonymous rate limiter unavailable. Retry after 60 seconds.

#### Example

```json
{
  "errors": [
    {
      "code": 7004,
      "message": "Model not found"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

Headers:

- `Retry-After` (`ai-model-catalog-get-workers-ai-model-schema.response.503.header.Retry-After`; integer, optional) — Seconds to wait before you send the request again.
  - example: `60`

Body:

- `errors` (`ai-model-catalog-get-workers-ai-model-schema.response.503.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-get-workers-ai-model-schema.response.503.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-get-workers-ai-model-schema.response.503.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-get-workers-ai-model-schema.response.503.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-get-workers-ai-model-schema.response.503.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-get-workers-ai-model-schema.response.503.success`; boolean, required) — Always false for a failed request.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/catalog/models/workers-ai/schemas/methods/get/index.md
