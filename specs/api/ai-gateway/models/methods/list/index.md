---
title: "List models for an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List models for an account

Path: API Reference › AI Gateway › Models

`GET /accounts/{account_id}/ai/models`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/models`

Lists public models. Prices may reflect this account's catalog discounts. Examples are omitted unless examples=true is supplied.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-model-catalog-list-account-models.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `search` (`ai-model-catalog-list-account-models.query.search`; string, optional) — Text to find in model IDs, names, and descriptions. The value can be at most 48 bytes in UTF-8, and each %, _, or ! counts as 2 bytes.
  - maxLength: `48` · minLength: `1` · example: `"gemini"`
- `author` (`ai-model-catalog-list-account-models.query.author`; string, optional) — Returns only models from this author. For an author/name ID, the author is the part before the slash, such as google. For a @cf/author/name ID, it is the middle part, such as aisingapore for @cf/aisingapore/gemma-sea-lion-v4-27b-it.
  - maxLength: `128` · minLength: `1` · example: `"google"`
- `modality` (`ai-model-catalog-list-account-models.query.modality`; string, optional) — Returns only models with this modality. Do not combine with task.
  - maxLength: `128` · minLength: `1` · example: `"text-generation"`
- `task` (`ai-model-catalog-list-account-models.query.task`; string, optional, deprecated) — Legacy name for the modality filter. Use modality instead. Do not combine with modality.
  - maxLength: `128` · minLength: `1`
- `provider_id` (`ai-model-catalog-list-account-models.query.provider_id`; string, optional) — Returns only models with this catalog provider ID.
  - maxLength: `128` · minLength: `1`
- `tags` (`ai-model-catalog-list-account-models.query.tags`; string, optional) — Comma-separated tags. Returns only models that have every tag. Send at most 20 tags. Tags longer than 64 characters are ignored.
  - maxLength: `2048` · example: `"chat,reasoning"`
- `order_by` (`ai-model-catalog-list-account-models.query.order_by`; string, optional) — Field to sort the results by.
  - one of `"name"`, `"created_at"` · default: `"name"`
- `order_by_direction` (`ai-model-catalog-list-account-models.query.order_by_direction`; string, optional) — Sort direction for order_by.
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `page` (`ai-model-catalog-list-account-models.query.page`; integer, optional) — Page number to return, starting at 1.
  - maximum: `10000` · minimum: `1` · default: `1`
- `per_page` (`ai-model-catalog-list-account-models.query.per_page`; integer, optional) — Number of models on each page.
  - maximum: `100` · minimum: `1` · default: `20`
- `examples` (`ai-model-catalog-list-account-models.query.examples`; boolean, optional) — Include examples on list results. Detail always includes examples.
  - default: `false`

## Code samples

### cf CLI

```cf
cf ai-gateway models list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/models \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

A page of public models.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "author": "google",
      "banner": {
        "dismissible": true,
        "id": "string",
        "link": {
          "label": "string",
          "url": "string"
        },
        "severity": "string",
        "text": "string",
        "title": "string"
      },
      "catalog_only": true,
      "code_snippets": [
        {
          "code": "string",
          "label": "string",
          "language": "string"
        }
      ],
      "context_length": 0,
      "cover_image_url": "string",
      "created_at": "2026-05-22 17:52:52",
      "default_example": {},
      "description": "string",
      "examples": [
        {
          "code_snippets": [
            {
              "code": "string",
              "label": "string",
              "language": "string"
            }
          ],
          "description": "string",
          "error": {
            "kind": "string",
            "message": "string",
            "timestamp": "string"
          },
          "input": {},
          "name": "string",
          "output": {},
          "raw_response": {}
        }
      ],
      "external_info": "string",
      "max_output_tokens": 0,
      "metadata": {},
      "modality": "text-generation",
      "model_id": "google/gemini-2.5-flash",
      "model_providers": [
        {
          "byok_only": true,
          "discounted_pricing": {},
          "pricing": {},
          "provider": "workers-ai",
          "rates": [
            {
              "description": "string",
              "key": "string",
              "label": "string",
              "rates": [
                {}
              ]
            }
          ]
        }
      ],
      "name": "string",
      "pinned": true,
      "pricing": {},
      "provider_details": [
        {
          "id": "string",
          "pricing": {}
        }
      ],
      "provider_id": "string",
      "providers": [
        "string"
      ],
      "request_formats": [
        "string"
      ],
      "schema": {
        "input": {},
        "output": {}
      },
      "schema_version": "string",
      "supports_async": true,
      "tags": [
        "string"
      ],
      "task": "Text Generation",
      "terms": "string",
      "zdr": true,
      "zdr_comment": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  }
}
```

- `errors` (`ai-model-catalog-list-account-models.response.200.errors`; array of object, required) — Always empty for a successful request.
- `messages` (`ai-model-catalog-list-account-models.response.200.messages`; array of object, required) — Always empty.
- `success` (`ai-model-catalog-list-account-models.response.200.success`; boolean, required) — Always true for a successful request.
  - one of `true`
- `result` (`ai-model-catalog-list-account-models.response.200.result`; array of object, required) — The models on this page.
  - `code_snippets` (`ai-model-catalog-list-account-models.response.200.result.code_snippets`; array of object, required) — Always empty. Code snippets are on each example. Kept for compatibility.
    - `code` (`ai-model-catalog-list-account-models.response.200.result.code_snippets.code`; string, required) — The code.
    - `label` (`ai-model-catalog-list-account-models.response.200.result.code_snippets.label`; string, required) — Display name, such as cURL.
    - `language` (`ai-model-catalog-list-account-models.response.200.result.code_snippets.language`; string, optional) — Programming language, for syntax highlighting.
  - `created_at` (`ai-model-catalog-list-account-models.response.200.result.created_at`; string, required) — When the model was added to the catalog, in UTC. The value is usually in the form YYYY-MM-DD HH:MM:SS, which is not an RFC 3339 date-time, so parse it leniently.
    - example: `"2026-05-22 17:52:52"`
  - `default_example` (`ai-model-catalog-list-account-models.response.200.result.default_example`; object, required, nullable) — Always null. Kept for compatibility.
  - `description` (`ai-model-catalog-list-account-models.response.200.result.description`; string, required) — Description of the model.
  - `metadata` (`ai-model-catalog-list-account-models.response.200.result.metadata`; object, required) — Other model attributes, as key-value pairs.
  - `modality` (`ai-model-catalog-list-account-models.response.200.result.modality`; string, required) — What the model does, such as text-generation.
    - example: `"text-generation"`
  - `model_id` (`ai-model-catalog-list-account-models.response.200.result.model_id`; string, required) — Canonical model ID, in the form author/name, such as google/gemini-2.5-flash, or @cf/author/name for Workers AI models.
    - example: `"google/gemini-2.5-flash"`
  - `name` (`ai-model-catalog-list-account-models.response.200.result.name`; string, required) — Display name.
  - `pinned` (`ai-model-catalog-list-account-models.response.200.result.pinned`; boolean, required) — True when the model is pinned. Clients show pinned models first.
  - `pricing` (`ai-model-catalog-list-account-models.response.200.result.pricing`; object, required) — Display prices for the model, keyed by rate name.
  - `supports_async` (`ai-model-catalog-list-account-models.response.200.result.supports_async`; boolean, required) — True when the model accepts asynchronous requests.
  - `tags` (`ai-model-catalog-list-account-models.response.200.result.tags`; array of string, required) — Tags that describe the model.
  - `task` (`ai-model-catalog-list-account-models.response.200.result.task`; string, required) — Legacy title-case name of the modality, such as Text Generation.
    - example: `"Text Generation"`
  - `zdr` (`ai-model-catalog-list-account-models.response.200.result.zdr`; boolean, required) — True when the model is available with zero data retention.
  - `author` (`ai-model-catalog-list-account-models.response.200.result.author`; string, optional, nullable) — Author of the model, such as google. For a @cf/author/name ID, this is the middle part, such as aisingapore.
    - example: `"google"`
  - `banner` (`ai-model-catalog-list-account-models.response.200.result.banner`; object, optional, nullable) — Announcement to show with the model, such as a deprecation notice.
    - `severity` (`ai-model-catalog-list-account-models.response.200.result.banner.severity`; string, required) — How important the banner is, such as info, warning, or critical.
    - `text` (`ai-model-catalog-list-account-models.response.200.result.banner.text`; string, required) — Banner text.
    - `dismissible` (`ai-model-catalog-list-account-models.response.200.result.banner.dismissible`; boolean, optional) — True when users can close the banner.
    - `id` (`ai-model-catalog-list-account-models.response.200.result.banner.id`; string, optional) — Revision ID. Changes when the banner content changes.
    - `link` (`ai-model-catalog-list-account-models.response.200.result.banner.link`; object, optional) — Link to show in the banner.
      - `url` (`ai-model-catalog-list-account-models.response.200.result.banner.link.url`; string, required) — Link URL.
      - `label` (`ai-model-catalog-list-account-models.response.200.result.banner.link.label`; string, optional) — Link text.
    - `title` (`ai-model-catalog-list-account-models.response.200.result.banner.title`; string, optional) — Banner title.
  - `catalog_only` (`ai-model-catalog-list-account-models.response.200.result.catalog_only`; boolean, optional) — Present only on imported, catalog-only Workers AI listings.
    - one of `true`
  - `context_length` (`ai-model-catalog-list-account-models.response.200.result.context_length`; integer, optional, nullable) — Maximum number of tokens in the context window. Null when unknown.
  - `cover_image_url` (`ai-model-catalog-list-account-models.response.200.result.cover_image_url`; string, optional, nullable) — URL of the model's cover image.
  - `examples` (`ai-model-catalog-list-account-models.response.200.result.examples`; array of object, optional) — Example requests, with recorded responses when available.
    - `code_snippets` (`ai-model-catalog-list-account-models.response.200.result.examples.code_snippets`; array of object, optional) — Code that sends this example request.
      - `code` (`ai-model-catalog-list-account-models.response.200.result.examples.code_snippets.code`; string, required) — The code.
      - `label` (`ai-model-catalog-list-account-models.response.200.result.examples.code_snippets.label`; string, required) — Display name, such as cURL.
      - `language` (`ai-model-catalog-list-account-models.response.200.result.examples.code_snippets.language`; string, optional) — Programming language, for syntax highlighting.
    - `description` (`ai-model-catalog-list-account-models.response.200.result.examples.description`; string, optional) — What the example shows.
    - `error` (`ai-model-catalog-list-account-models.response.200.result.examples.error`; object, optional) — The error from the last attempt to record a response, when it failed.
      - `kind` (`ai-model-catalog-list-account-models.response.200.result.examples.error.kind`; string, required) — Error category.
      - `message` (`ai-model-catalog-list-account-models.response.200.result.examples.error.message`; string, required) — Error message.
      - `timestamp` (`ai-model-catalog-list-account-models.response.200.result.examples.error.timestamp`; string, required) — When the error occurred.
    - `input` (`ai-model-catalog-list-account-models.response.200.result.examples.input`; object, optional) — Request body.
    - `name` (`ai-model-catalog-list-account-models.response.200.result.examples.name`; string, optional) — Example name.
    - `output` (`ai-model-catalog-list-account-models.response.200.result.examples.output`; any of, optional) — Provider response, when recorded.
      - any of the following:
        - `object`
        - `string`
        - `array<any of>`
          - any of the following:
            - `object`
            - `string`
    - `raw_response` (`ai-model-catalog-list-account-models.response.200.result.examples.raw_response`; any of, optional) — Raw provider response, when recorded.
      - any of the following: `object`, `array<object>`
  - `external_info` (`ai-model-catalog-list-account-models.response.200.result.external_info`; string, optional, nullable) — Link to more information about the model.
  - `max_output_tokens` (`ai-model-catalog-list-account-models.response.200.result.max_output_tokens`; integer, optional, nullable) — Maximum number of tokens in one response. Null when unknown.
  - `model_providers` (`ai-model-catalog-list-account-models.response.200.result.model_providers`; array of object, optional, nullable) — Providers that serve the model, in routing order, highest priority first.
    - `byok_only` (`ai-model-catalog-list-account-models.response.200.result.model_providers.byok_only`; boolean, required) — True when the provider runs only with your own provider key. Cloudflare does not bill for these requests.
    - `pricing` (`ai-model-catalog-list-account-models.response.200.result.model_providers.pricing`; object, required, nullable) — Prices for this provider, keyed by rate name. Null when unknown.
    - `provider` (`ai-model-catalog-list-account-models.response.200.result.model_providers.provider`; string, required) — Provider ID, such as workers-ai.
      - example: `"workers-ai"`
    - `rates` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates`; array of object, required, nullable) — The prices in pricing, grouped and labelled. Null when they cannot be labelled.
      - `description` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.description`; string, required, nullable) — Description of the condition for the group.
      - `key` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.key`; string, required, nullable) — Path of the group in pricing, such as under_512k.
      - `label` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.label`; string, required, nullable) — Display name of the group.
      - `rates` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.rates`; array of object, required) — The rates in this group.
        - `key` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.rates.key`; string, required) — Key of the rate in the group.
        - `label` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.rates.label`; string, required) — Display name of the rate.
        - `unit` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.rates.unit`; string, required, nullable) — What the price is for, such as one million input tokens.
        - `value` (`ai-model-catalog-list-account-models.response.200.result.model_providers.rates.rates.value`; number, required) — Price in USD for one unit.
    - `discounted_pricing` (`ai-model-catalog-list-account-models.response.200.result.model_providers.discounted_pricing`; object, optional) — Present only for verified account-scoped prices.
  - `provider_details` (`ai-model-catalog-list-account-models.response.200.result.provider_details`; array of object, optional, nullable) — Legacy list of providers with their prices. Use model_providers instead.
    - `id` (`ai-model-catalog-list-account-models.response.200.result.provider_details.id`; string, required) — Provider ID.
    - `pricing` (`ai-model-catalog-list-account-models.response.200.result.provider_details.pricing`; object, required, nullable) — Prices for this provider, keyed by rate name. Null when unknown.
  - `provider_id` (`ai-model-catalog-list-account-models.response.200.result.provider_id`; string, optional, nullable) — ID of the catalog provider for the model.
  - `providers` (`ai-model-catalog-list-account-models.response.200.result.providers`; array of string, optional, nullable) — IDs of the providers that serve the model.
  - `request_formats` (`ai-model-catalog-list-account-models.response.200.result.request_formats`; array of string, optional, nullable) — Request formats that the model accepts, such as openai.
  - `schema` (`ai-model-catalog-list-account-models.response.200.result.schema`; one of, optional) — Input and output JSON Schemas. Null when the model has no published schema.
    - one of the following:
      - `ai-model-catalog_InputOutputSchema`
        - `input` (`ai-model-catalog_InputOutputSchema.input`; object, required) — JSON Schema for the request body.
        - `output` (`ai-model-catalog_InputOutputSchema.output`; object, required) — JSON Schema for the response body.
      - `object`: one of `null`
  - `schema_version` (`ai-model-catalog-list-account-models.response.200.result.schema_version`; string, optional, nullable) — Version of the schema format, 1.0.0. Null when the model has no published schema. On list results this is a hint: the schema route can still return 404 if the schema cannot be read.
  - `terms` (`ai-model-catalog-list-account-models.response.200.result.terms`; string, optional, nullable) — Link to the model's terms of use.
  - `zdr_comment` (`ai-model-catalog-list-account-models.response.200.result.zdr_comment`; string, optional, nullable) — Notes about zero data retention for this model.
- `result_info` (`ai-model-catalog-list-account-models.response.200.result_info`; object, required) — Pagination details for a list.
  - `count` (`ai-model-catalog-list-account-models.response.200.result_info.count`; integer, required) — Number of models on this page.
  - `page` (`ai-model-catalog-list-account-models.response.200.result_info.page`; integer, required) — Page number of this page, starting at 1.
  - `per_page` (`ai-model-catalog-list-account-models.response.200.result_info.per_page`; integer, required) — Maximum number of models on each page.
  - `total_count` (`ai-model-catalog-list-account-models.response.200.result_info.total_count`; integer, required) — Number of models that match the filters, on all pages.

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

- `errors` (`ai-model-catalog-list-account-models.response.400.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-list-account-models.response.400.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-list-account-models.response.400.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-list-account-models.response.400.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-list-account-models.response.400.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-list-account-models.response.400.success`; boolean, required) — Always false for a failed request.
  - one of `false`

### 401

Authentication required.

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

- `errors` (`ai-model-catalog-list-account-models.response.401.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-list-account-models.response.401.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-list-account-models.response.401.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-list-account-models.response.401.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-list-account-models.response.401.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-list-account-models.response.401.success`; boolean, required) — Always false for a failed request.
  - one of `false`

### 403

Account permission required.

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

- `errors` (`ai-model-catalog-list-account-models.response.403.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-list-account-models.response.403.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-list-account-models.response.403.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-list-account-models.response.403.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-list-account-models.response.403.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-list-account-models.response.403.success`; boolean, required) — Always false for a failed request.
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

- `errors` (`ai-model-catalog-list-account-models.response.500.errors`; array of object, required) — The errors that caused the request to fail.
  - `code` (`ai-model-catalog-list-account-models.response.500.errors.code`; integer, required) — Cloudflare API error code.
    - example: `7004`
  - `message` (`ai-model-catalog-list-account-models.response.500.errors.message`; string, required) — Human-readable error message.
    - example: `"Model not found"`
- `messages` (`ai-model-catalog-list-account-models.response.500.messages`; array of object, required) — Always empty.
- `result` (`ai-model-catalog-list-account-models.response.500.result`; object, required, nullable) — Always null for a failed request.
- `success` (`ai-model-catalog-list-account-models.response.500.success`; boolean, required) — Always false for a failed request.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/models/methods/list/index.md
