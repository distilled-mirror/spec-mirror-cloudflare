---
title: "Create Database Signature"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Database Signature

Path: API Reference › Hyperdrive

`POST /accounts/{account_id}/hyperdrive/integrationsOperations/planetScale/createDatabaseSignature`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/hyperdrive/integrationsOperations/planetScale/createDatabaseSignature`

Returns a short-lived signed authorization for creating a database that is billed through Cloudflare. The caller passes these values to the integration partner's own CLI, which verifies the signature before creating the database. Requires the account to be entitled to Cloudflare-billed databases for the integration.

Accepted token permissions (at least one required): `Hyperdrive PlanetScale Setup`, `Billing Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`create-hyperdrive-database-signature.path.account_id`; string, required) — The Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf hyperdrive integration planetscale signature
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/hyperdrive/integrationsOperations/planetScale/createDatabaseSignature \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Create Database Signature Response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "signature": "9f2b8c1d4e6a7b3c5d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c",
    "timestamp": "1700000000"
  }
}
```

- `errors` (`create-hyperdrive-database-signature.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`create-hyperdrive-database-signature.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-hyperdrive-database-signature.response.200.errors.message`; string, required)
- `messages` (`create-hyperdrive-database-signature.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`create-hyperdrive-database-signature.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-hyperdrive-database-signature.response.200.messages.message`; string, required)
- `success` (`create-hyperdrive-database-signature.response.200.success`; boolean, required) — Return the status of the API call success.
  - one of `true` · example: `true`
- `result` (`create-hyperdrive-database-signature.response.200.result`; object, required)
  - `account_id` (`create-hyperdrive-database-signature.response.200.result.account_id`; string, required) — The Cloudflare account the signature authorizes. This is the identifier the signature is computed over, and is passed to the integration partner's CLI.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `signature` (`create-hyperdrive-database-signature.response.200.result.signature`; string, required) — Hex-encoded signature authorizing the database creation.
    - example: `"9f2b8c1d4e6a7b3c5d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c"`
  - `timestamp` (`create-hyperdrive-database-signature.response.200.result.timestamp`; string, required) — Unix timestamp, in seconds, at which the signature was issued. The integration partner uses it to verify the signature and reject stale authorizations.
    - example: `"1700000000"`

### 4XX

Create Database Signature Failure Response.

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

- `errors` (`create-hyperdrive-database-signature.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`create-hyperdrive-database-signature.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`create-hyperdrive-database-signature.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`create-hyperdrive-database-signature.response.4XX.success`; boolean, required) — Return the status of the API call success.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/hyperdrive/methods/create-database-signature/index.md
