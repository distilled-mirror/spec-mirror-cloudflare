---
title: "Create indicator feed provider"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create indicator feed provider

Path: API Reference › Intel › Indicator Feeds › Providers

`PUT /accounts/{account_id}/intel/indicator-feeds/permissions/createProvider`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/permissions/createProvider`

Creates a new indicator feed provider for an account. Only available to Intel accounts.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-create-provider.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `account_id` (`custom-indicator-feeds-create-provider.account_id`; integer, required) — The numeric account ID to create the provider for. Distinct from the path `account_id` parameter, which carries the account identifier string used for routing.
  - example: `12345`
- `name` (`custom-indicator-feeds-create-provider.name`; string, required) — The name of the provider
  - example: `"my_provider"`

## Example request

```json
{
  "account_id": 12345,
  "name": "my_provider"
}
```

## Code samples

### cf CLI

```cf
cf intel indicator-feeds providers create \
    --account-id-body <account-id-body> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/indicator-feeds/permissions/createProvider \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"account_id":12345,"name":"my_provider"}'
```

## Responses

### 200

Create provider response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": 12345,
    "name": "my_provider",
    "provider_id": 1
  }
}
```

- `errors` (`custom-indicator-feeds-create-provider.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-create-provider.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-create-provider.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-create-provider.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-create-provider.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-create-provider.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-create-provider.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-create-provider.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-create-provider.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-create-provider.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-create-provider.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-create-provider.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-create-provider.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-create-provider.response.200.result`; object, optional)
  - `account_id` (`custom-indicator-feeds-create-provider.response.200.result.account_id`; integer, required) — The numeric account ID the provider was created for. Distinct from the path `account_id` parameter, which carries the account identifier string used for routing.
    - example: `12345`
  - `name` (`custom-indicator-feeds-create-provider.response.200.result.name`; string, required) — The name of the provider
    - example: `"my_provider"`
  - `provider_id` (`custom-indicator-feeds-create-provider.response.200.result.provider_id`; integer, required) — The unique identifier for the created provider
    - example: `1`

### 4XX

Create provider response failure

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

- `errors` (`custom-indicator-feeds-create-provider.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-create-provider.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-create-provider.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-create-provider.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/providers/methods/create/index.md
