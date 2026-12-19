---
title: "Get TLD details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get TLD details

Path: API Reference › Radar › TLDs

`GET /radar/tlds/{tld}`

URL: `https://api.cloudflare.com/client/v4/radar/tlds/{tld}`

Retrieves the requested TLD information.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `tld` (`radar-get-tld-details.path.tld`; string, required) — Top-level domain.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-z0-9](?:[a-z0-9-]*[a-z0-9])$` · example: `"com"`

## Query parameters

- `format` (`radar-get-tld-details.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar tlds get <tld>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/tlds/$TLD \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "tld": {
      "manager": "VeriSign Global Registry Services",
      "tld": "com",
      "type": "GENERIC"
    }
  },
  "success": true
}
```

- `result` (`radar-get-tld-details.response.200.result`; object, required)
  - `tld` (`radar-get-tld-details.response.200.result.tld`; object, required)
    - `manager` (`radar-get-tld-details.response.200.result.tld.manager`; string, required) — The organization that manages the TLD.
      - example: `"VeriSign Global Registry Services"`
    - `tld` (`radar-get-tld-details.response.200.result.tld.tld`; string, required) — The actual TLD.
      - example: `"com"`
    - `type` (`radar-get-tld-details.response.200.result.tld.type`; string, required) — The type of TLD.
      - example: `"GENERIC"`
- `success` (`radar-get-tld-details.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-tld-details.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/tlds/methods/get/index.md
