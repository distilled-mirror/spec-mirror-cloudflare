---
title: "Precheck source connectivity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Precheck source connectivity

Path: API Reference › Images › Import › Sources

`POST /accounts/{account_id}/images/v2/sourcingkit/sources/connectivity-precheck`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/sources/connectivity-precheck`

Check S3 credentials without saving a source.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-precheck-source-connectivity.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `bucket` (`cloudflare-images-sourcingkit-precheck-source-connectivity.bucket`; string, required) — The name of the storage bucket.
  - maxLength: `128` · minLength: `1`
- `secret` (`cloudflare-images-sourcingkit-precheck-source-connectivity.secret`; object, required) — Storage credentials for accessing the bucket.
- `vendor` (`cloudflare-images-sourcingkit-precheck-source-connectivity.vendor`; string, required) — The cloud storage vendor of the source bucket.
  - one of `"s3"`, `"r2"` · example: `"s3"`
- `account` (`cloudflare-images-sourcingkit-precheck-source-connectivity.account`; string, optional) — Account identifier for the bucket (required for R2 vendor).
- `region` (`cloudflare-images-sourcingkit-precheck-source-connectivity.region`; string, optional, nullable) — The region hint for the bucket (S3 only).

## Example request

```json
{
  "account": "string",
  "bucket": "string",
  "region": "string",
  "secret": {},
  "vendor": "s3"
}
```

## Code samples

### cf CLI

```cf
cf images import sources pre-check \
    --bucket <bucket> \
    --secret <secret> \
    --vendor <vendor>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/sources/connectivity-precheck \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bucket":"<bucket>","secret":{},"vendor":"s3"}'
```

## Responses

### 200

Connectivity precheck response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "code": "string",
    "connectivityStatus": "ok",
    "reason": "string"
  },
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.result`; object, required)
  - `code` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.result.code`; string, optional, nullable) — Machine-readable error code if connectivity failed.
  - `connectivityStatus` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.result.connectivityStatus`; string, optional) — Whether the connectivity check succeeded.
    - one of `"ok"`, `"error"`
  - `reason` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.result.reason`; string, optional, nullable) — Human-readable error description if connectivity failed.
- `success` (`cloudflare-images-sourcingkit-precheck-source-connectivity.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Connectivity precheck response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "code": "string",
    "connectivityStatus": "ok",
    "reason": "string"
  },
  "success": true
}
```

Any of the following:

- `images_sourcingkit_connectivity_check_response`
  - `errors` (`images_sourcingkit_connectivity_check_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_connectivity_check_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_connectivity_check_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_connectivity_check_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_connectivity_check_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_connectivity_check_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_connectivity_check_response.result`; object, required)
    - `code` (`images_sourcingkit_connectivity_check_response.result.code`; string, optional, nullable) — Machine-readable error code if connectivity failed.
    - `connectivityStatus` (`images_sourcingkit_connectivity_check_response.result.connectivityStatus`; string, optional) — Whether the connectivity check succeeded.
      - one of `"ok"`, `"error"`
    - `reason` (`images_sourcingkit_connectivity_check_response.result.reason`; string, optional, nullable) — Human-readable error description if connectivity failed.
  - `success` (`images_sourcingkit_connectivity_check_response.success`; boolean, required) — Whether the API call was successful
    - one of `true` · example: `true`
- `images_api-response-common-failure`
  - `errors` (`images_api-response-common-failure.errors`; array of object, required)
    - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `messages` (`images_api-response-common-failure.messages`; array of object, required)
    - example: `[]`
  - `result` (`images_api-response-common-failure.result`; object, required, nullable)
    - one of `null`
  - `success` (`images_api-response-common-failure.success`; boolean, required) — Whether the API call was successful
    - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/import/sources/methods/pre-check/index.md
