---
title: "Archives Security Center Insight"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Archives Security Center Insight

> **Deprecated.**

Path: API Reference › Intel › Attack Surface Report › Issues

`PUT /accounts/{account_id}/intel/attack-surface-report/issues/{issue_id}/dismiss`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/attack-surface-report/issues/{issue_id}/dismiss`

Deprecated endpoint for archiving Security Center insights. Use the newer archive-security-center-insight endpoint instead.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`archive-security-center-insight-deprecated.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issue_id` (`archive-security-center-insight-deprecated.path.issue_id`; string, required)

## Request body

_Required._

- `dismiss` (`archive-security-center-insight-deprecated.dismiss`; boolean, optional)
  - default: `true`

## Example request

```json
{
  "dismiss": true
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/attack-surface-report/issues/$ISSUE_ID/dismiss \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

The request was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`archive-security-center-insight-deprecated.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`archive-security-center-insight-deprecated.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`archive-security-center-insight-deprecated.response.200.errors.message`; string, required)
  - `documentation_url` (`archive-security-center-insight-deprecated.response.200.errors.documentation_url`; string, optional)
  - `source` (`archive-security-center-insight-deprecated.response.200.errors.source`; object, optional)
    - `pointer` (`archive-security-center-insight-deprecated.response.200.errors.source.pointer`; string, optional)
- `messages` (`archive-security-center-insight-deprecated.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`archive-security-center-insight-deprecated.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`archive-security-center-insight-deprecated.response.200.messages.message`; string, required)
  - `documentation_url` (`archive-security-center-insight-deprecated.response.200.messages.documentation_url`; string, optional)
  - `source` (`archive-security-center-insight-deprecated.response.200.messages.source`; object, optional)
    - `pointer` (`archive-security-center-insight-deprecated.response.200.messages.source.pointer`; string, optional)
- `success` (`archive-security-center-insight-deprecated.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

A client error occurred.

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

- `errors` (`archive-security-center-insight-deprecated.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`archive-security-center-insight-deprecated.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`archive-security-center-insight-deprecated.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`archive-security-center-insight-deprecated.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/attack-surface-report/issues/methods/dismiss/index.md
