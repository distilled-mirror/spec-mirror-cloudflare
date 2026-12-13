---
title: "Check stored provider credentials"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check stored provider credentials

Path: API Reference › AI Gateway › Gateways › Providers

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/provider_configs/{id}/test`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/provider_configs/{id}/test`

Checks whether stored credentials can list models through the provider implementation in AI Gateway. Requires AI Gateway content update permission. Does not run inference, check credits or inference permissions, or return provider response bodies. HTTP 401 from the model-list request is classified as invalid, as is AWS Bedrock HTTP 403 with an UnrecognizedClientException error type. Other failures are inconclusive, including other HTTP 400 or 403 responses; a 403 alone does not distinguish rejected credentials from insufficient permissions. Unsupported providers or credential formats also return an inconclusive result.

Accepted token permissions (at least one required): `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-test-providers.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-test-providers.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `id` (`aig-config-test-providers.path.id`; string, required)

## Example request

```json
{}
```

## Code samples

### cf CLI

```cf
cf ai-gateway gateways providers test <id> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/provider_configs/$ID/test \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Credential probe outcome; error means validity is unknown

#### Example

```json
{
  "result": {
    "httpStatus": 0,
    "providerSlug": "string",
    "reason": "unsupported_provider",
    "status": "valid"
  },
  "success": true
}
```

- `result` (`aig-config-test-providers.response.200.result`; object, required)
  - `httpStatus` (`aig-config-test-providers.response.200.result.httpStatus`; number, required, nullable)
  - `providerSlug` (`aig-config-test-providers.response.200.result.providerSlug`; string, required)
  - `status` (`aig-config-test-providers.response.200.result.status`; string, required)
    - one of `"valid"`, `"invalid"`, `"error"`
  - `reason` (`aig-config-test-providers.response.200.result.reason`; string, optional)
    - one of `"unsupported_provider"`, `"missing_secret"`, `"provider_error"`, `"permission_denied"`, `"request_failed"`
- `success` (`aig-config-test-providers.response.200.success`; boolean, required)

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-test-providers.response.400.errors`; array of object, required)
  - `code` (`aig-config-test-providers.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-test-providers.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-test-providers.response.400.errors.path`; array of string, required)
- `success` (`aig-config-test-providers.response.400.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-test-providers.response.404.errors`; array of object, required)
  - `code` (`aig-config-test-providers.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-test-providers.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-test-providers.response.404.success`; boolean, required)

### 501

Provider key testing is not available in this environment.

#### Example

```json
{
  "errors": [
    {
      "code": 7022,
      "message": "Provider key testing is not available in this environment."
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-test-providers.response.501.errors`; array of object, required)
  - `code` (`aig-config-test-providers.response.501.errors.code`; number, required)
    - example: `7022`
  - `message` (`aig-config-test-providers.response.501.errors.message`; string, required)
    - example: `"Provider key testing is not available in this environment."`
- `success` (`aig-config-test-providers.response.501.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/gateways/providers/methods/test/index.md
