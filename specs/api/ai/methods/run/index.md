---
title: "Run an AI model with request options"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run an AI model with request options

Path: API Reference › AI

`POST /accounts/{account_id}/ai/run`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/run`

Runs an AI model using a JSON body containing model, input, and optional options fields. Unlike the model-specific URL endpoint, this endpoint takes the model identifier in the body and nests the model's inputs under input.

Use options.extraHeaders to pass additional provider headers. Accepts Workers AI model identifiers and AI Gateway provider model identifiers.

See the [Workers AI model catalog](https://developers.cloudflare.com/workers-ai/models/) for Workers AI model inputs, or the provider's documentation for models accessed through AI Gateway.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-post-run-generic.path.account_id`; string, required) — Cloudflare account ID used for this AI model request.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `input` (`workers-ai-post-run-generic.input`; object, required) — JSON object containing the selected model's input fields, such as prompt or messages. Do not include model or options inside this object.
  - example: `{"prompt":"Tell me a joke"}`
- `model` (`workers-ai-post-run-generic.model`; string, required) — The AI model to execute (e.g., @cf/google/gemma-4-26b-a4b-it, openai/gpt-5.5, anthropic/claude-opus-4.7)
  - example: `"openai/gpt-5.5"`
- `options` (`workers-ai-post-run-generic.options`; object, optional)
  - `extraHeaders` (`workers-ai-post-run-generic.options.extraHeaders`; map of string, optional) — Additional headers to pass to the AI provider
  - `gateway` (`workers-ai-post-run-generic.options.gateway`; object, optional)
    - `cacheTtl` (`workers-ai-post-run-generic.options.gateway.cacheTtl`; number, optional) — Cache TTL in seconds
      - example: `3600`
    - `id` (`workers-ai-post-run-generic.options.gateway.id`; string, optional) — AI Gateway ID for caching and logging
      - example: `"my-gateway"`
    - `skipCache` (`workers-ai-post-run-generic.options.gateway.skipCache`; boolean, optional) — Skip cache lookup for this request

## Example request

```json
{
  "input": {
    "prompt": "Tell me a joke"
  },
  "model": "openai/gpt-5.5",
  "options": {
    "extraHeaders": {
      "property1": "string",
      "property2": "string"
    },
    "gateway": {
      "cacheTtl": 3600,
      "id": "my-gateway",
      "skipCache": true
    }
  }
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/run \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"input":{"prompt":"Tell me a joke"},"model":"openai/gpt-5.5"}'
```

## Responses

### 200

Model response

#### Example

```json
{
  "errors": [
    {}
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": true
}
```

- `errors` (`workers-ai-post-run-generic.response.200.errors`; array of object, required)
- `messages` (`workers-ai-post-run-generic.response.200.messages`; array of object, required)
- `result` (`workers-ai-post-run-generic.response.200.result`; object, required) — Model-specific output. Format varies by model type.
- `success` (`workers-ai-post-run-generic.response.200.success`; boolean, required)

### 400

Bad request - missing required fields or invalid input

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `errors` (`workers-ai-post-run-generic.response.400.errors`; array of object, required)
  - `code` (`workers-ai-post-run-generic.response.400.errors.code`; number, required)
  - `message` (`workers-ai-post-run-generic.response.400.errors.message`; string, required)
- `success` (`workers-ai-post-run-generic.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai/methods/run/index.md
