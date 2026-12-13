---
title: "Delete multiple key-value pairs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete multiple key-value pairs

> **Deprecated.**

Path: API Reference › KV › Bulk Deprecated

`DELETE /accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk`

Remove multiple KV pairs from the namespace. Body should be an array of up to 10,000 keys to be removed.

Accepted token permissions (at least one required): `Workers KV Storage Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `namespace_id` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Type: `array<string>`

- maxLength: `512`

## Example request

```json
[
  "My-Key"
]
```

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '["My-Key"]'
```

## Responses

### 200

Delete multiple key-value pairs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "successful_key_count": 100,
    "unsuccessful_keys": [
      "string"
    ]
  }
}
```

- `errors` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.result`; object, optional)
  - `successful_key_count` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.result.successful_key_count`; number, optional) — Number of keys successfully written or deleted by the bulk operation.
    - example: `100`
  - `unsuccessful_keys` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.200.result.unsuccessful_keys`; array of string, optional) — Names of keys that failed to be written or deleted. Retry the operation for these keys.

### 4XX

Delete multiple key-value pairs response failure.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "successful_key_count": 100,
    "unsuccessful_keys": [
      "string"
    ]
  }
}
```

- `errors` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.errors.message`; string, required)
- `messages` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.messages.message`; string, required)
- `success` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.result`; object, optional)
  - `successful_key_count` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.result.successful_key_count`; number, optional) — Number of keys successfully written or deleted by the bulk operation.
    - example: `100`
  - `unsuccessful_keys` (`workers-kv-namespace-delete-multiple-key-value-pairs-deprecated.response.4XX.result.unsuccessful_keys`; array of string, optional) — Names of keys that failed to be written or deleted. Retry the operation for these keys.


Source: https://docs.cf-api-docs.workers.dev/api/kv/bulk-deprecated/methods/delete/index.md
