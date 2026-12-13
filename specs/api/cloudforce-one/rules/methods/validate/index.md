---
title: "Validate rule with context"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate rule with context

Path: API Reference › Cloudforce One › Rules

`POST /accounts/{account_id}/cloudforce-one/rules/validate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/validate`

Validates rule syntax, name uniqueness, namespace, and metadata.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-validate-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `content` (`cloudforce-one-validate-rule.content`; string, required)
  - minLength: `1`
- `name` (`cloudforce-one-validate-rule.name`; string, required)
  - maxLength: `255` · minLength: `1`
- `excludeRuleId` (`cloudforce-one-validate-rule.excludeRuleId`; string, optional)
  - format: `uuid`
- `namespaces` (`cloudforce-one-validate-rule.namespaces`; array of string, optional)
  - maxLength: `255` · minLength: `1` · default: `[]`
- `path` (`cloudforce-one-validate-rule.path`; string, optional)
  - minLength: `1`

## Example request

```json
{
  "content": "string",
  "excludeRuleId": "54982e7b-e8f4-4462-a3a1-73cef9500b2a",
  "name": "string",
  "namespaces": [],
  "path": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules validate \
    --content <content> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/validate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content":"<content>","name":"<name>"}'
```

## Responses

### 200

Validation result.

#### Example

```json
{
  "error": "Invalid YARA syntax",
  "valid": true
}
```

- `valid` (`cloudforce-one-validate-rule.response.200.valid`; boolean, required)
  - example: `true`
- `error` (`cloudforce-one-validate-rule.response.200.error`; string, optional)
  - example: `"Invalid YARA syntax"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-validate-rule.response.401.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/methods/validate/index.md
