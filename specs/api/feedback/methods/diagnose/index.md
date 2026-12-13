---
title: "Get the project feedback prompt"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the project feedback prompt

Path: API Reference › Feedback

`GET /feedback/diagnosis`

URL: `https://api.cloudflare.com/client/v4/feedback/diagnosis`

Returns the Cloudflare team's whole-project feedback prompt. An agent follows `instructions` to review how the user's project uses Cloudflare and write a report on what got in the way, shows the user the full report, and sends it with `POST /feedback/send` once the user approves.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Code samples

### cf CLI

```cf
cf feedback diagnose
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/feedback/diagnosis \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The project feedback prompt.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "documentation_url": "string",
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "documentation_url": "string",
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "instructions": "string",
    "prompt_version": "2026-11-24T00:00:00Z",
    "schema_version": 1,
    "submit": {
      "method": "POST",
      "notes": "string",
      "path": "/client/v4/feedback/send",
      "schema_version": 1,
      "type": "friction"
    }
  }
}
```

- `errors` (`feedback-diagnosis.response.200.errors`; array of object, required)
  - `code` (`feedback-diagnosis.response.200.errors.code`; integer, required) — The error or message code.
    - minimum: `1000`
  - `message` (`feedback-diagnosis.response.200.errors.message`; string, required) — A short description.
  - `documentation_url` (`feedback-diagnosis.response.200.errors.documentation_url`; string, optional) — A link to documentation about the error.
- `messages` (`feedback-diagnosis.response.200.messages`; array of object, required)
  - `code` (`feedback-diagnosis.response.200.messages.code`; integer, required) — The error or message code.
    - minimum: `1000`
  - `message` (`feedback-diagnosis.response.200.messages.message`; string, required) — A short description.
  - `documentation_url` (`feedback-diagnosis.response.200.messages.documentation_url`; string, optional) — A link to documentation about the error.
- `success` (`feedback-diagnosis.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`feedback-diagnosis.response.200.result`; object, optional)
  - `instructions` (`feedback-diagnosis.response.200.result.instructions`; string, required) — The prompt for the agent, in Markdown.
  - `prompt_version` (`feedback-diagnosis.response.200.result.prompt_version`; string, required) — Version of the prompt in `instructions`.
    - example: `"2026-11-24T00:00:00Z"`
  - `schema_version` (`feedback-diagnosis.response.200.result.schema_version`; integer, required) — Version of this response format.
    - one of `1`
  - `submit` (`feedback-diagnosis.response.200.result.submit`; object, required) — How to send the finished report.
    - `method` (`feedback-diagnosis.response.200.result.submit.method`; string, required) — The HTTP method for sending the report.
      - example: `"POST"`
    - `notes` (`feedback-diagnosis.response.200.result.submit.notes`; string, required) — Rules for sending, such as asking the user first.
    - `path` (`feedback-diagnosis.response.200.result.submit.path`; string, required) — The path to send the report to.
      - example: `"/client/v4/feedback/send"`
    - `schema_version` (`feedback-diagnosis.response.200.result.submit.schema_version`; integer, required) — The `schema_version` to send with the report.
      - example: `1`
    - `type` (`feedback-diagnosis.response.200.result.submit.type`; string, required) — The feedback `type` to send with the report.
      - example: `"friction"`

### 4XX

Prompt not returned.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "documentation_url": "string",
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "documentation_url": "string",
      "message": "string"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`feedback-diagnosis.response.4XX.errors`; array of object, required)
  - `code` (`feedback-diagnosis.response.4XX.errors.code`; integer, required) — The error or message code.
    - minimum: `1000`
  - `message` (`feedback-diagnosis.response.4XX.errors.message`; string, required) — A short description.
  - `documentation_url` (`feedback-diagnosis.response.4XX.errors.documentation_url`; string, optional) — A link to documentation about the error.
- `messages` (`feedback-diagnosis.response.4XX.messages`; array of object, required)
  - `code` (`feedback-diagnosis.response.4XX.messages.code`; integer, required) — The error or message code.
    - minimum: `1000`
  - `message` (`feedback-diagnosis.response.4XX.messages.message`; string, required) — A short description.
  - `documentation_url` (`feedback-diagnosis.response.4XX.messages.documentation_url`; string, optional) — A link to documentation about the error.
- `result` (`feedback-diagnosis.response.4XX.result`; object, required, nullable) — Always null on failure.
  - one of `null`
- `success` (`feedback-diagnosis.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/feedback/methods/diagnose/index.md
