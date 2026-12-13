---
title: "Bind mTLS Certificate"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Bind mTLS Certificate

Path: API Reference › Hyperdrive › Mtls

`POST /accounts/{account_id}/hyperdrive/mtls/bind`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/hyperdrive/mtls/bind`

Enables or disables an uploaded mTLS client or CA certificate for use by Hyperdrive. Enabling a certificate starts deploying it to the Cloudflare network so Hyperdrive configurations can reference it. A certificate cannot be disabled while a Hyperdrive configuration still references it; remove it from those configurations first. Requires Account SSL and Certificates Read in addition to Hyperdrive Write.

Accepted token permissions (at least one required): `Hyperdrive Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`bind-hyperdrive-mtls-certificate.path.account_id`; string, required) — The Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`bind-hyperdrive-mtls-certificate.enabled`; boolean, required) — Set to true to enable the certificate for Hyperdrive, or false to disable it.
  - example: `true`
- `mtls_certificate_id` (`bind-hyperdrive-mtls-certificate.mtls_certificate_id`; string, required) — Specifies the ID of the uploaded mTLS client or CA certificate.
  - format: `uuid` · example: `"00000000-0000-0000-0000-000000000000"`

## Example request

```json
{
  "enabled": true,
  "mtls_certificate_id": "00000000-0000-0000-0000-000000000000"
}
```

## Code samples

### cf CLI

```cf
cf hyperdrive mtls bind \
    --enabled \
    --mtls-certificate-id <mtls-certificate-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/hyperdrive/mtls/bind \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"mtls_certificate_id":"00000000-0000-0000-0000-000000000000"}'
```

## Responses

### 200

Bind mTLS Certificate Response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "binding_status": "pending_deployment",
    "id": "00000000-0000-0000-0000-000000000000",
    "mtls_certificate_id": "00000000-0000-0000-0000-000000000000"
  }
}
```

- `errors` (`bind-hyperdrive-mtls-certificate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`bind-hyperdrive-mtls-certificate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`bind-hyperdrive-mtls-certificate.response.200.errors.message`; string, required)
- `messages` (`bind-hyperdrive-mtls-certificate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`bind-hyperdrive-mtls-certificate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`bind-hyperdrive-mtls-certificate.response.200.messages.message`; string, required)
- `success` (`bind-hyperdrive-mtls-certificate.response.200.success`; boolean, required) — Return the status of the API call success.
  - one of `true` · example: `true`
- `result` (`bind-hyperdrive-mtls-certificate.response.200.result`; object, required)
  - `binding_status` (`bind-hyperdrive-mtls-certificate.response.200.result.binding_status`; string, required) — Defines the deployment status of the certificate for Hyperdrive.
    - one of `"active"`, `"inactive"`, `"pending_deployment"`, `"pending_deletion"`, `"deleted"` · example: `"pending_deployment"`
  - `id` (`bind-hyperdrive-mtls-certificate.response.200.result.id`; string, required) — Defines the ID of the certificate.
    - example: `"00000000-0000-0000-0000-000000000000"`
  - `mtls_certificate_id` (`bind-hyperdrive-mtls-certificate.response.200.result.mtls_certificate_id`; string, required) — Defines the ID of the certificate.
    - example: `"00000000-0000-0000-0000-000000000000"`

### 4XX

Bind mTLS Certificate Failure Response.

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

- `errors` (`bind-hyperdrive-mtls-certificate.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`bind-hyperdrive-mtls-certificate.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`bind-hyperdrive-mtls-certificate.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`bind-hyperdrive-mtls-certificate.response.4XX.success`; boolean, required) — Return the status of the API call success.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/hyperdrive/mtls/methods/bind/index.md
