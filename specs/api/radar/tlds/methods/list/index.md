---
title: "List TLDs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List TLDs

Path: API Reference › Radar › TLDs

`GET /radar/tlds`

URL: `https://api.cloudflare.com/client/v4/radar/tlds`

Retrieves a list of TLDs.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-tlds.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-tlds.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `tldManager` (`radar-get-tlds.query.tldManager`; string, optional) — Filters results by TLD manager.
  - maxLength: `100`
- `tldType` (`radar-get-tlds.query.tldType`; string, optional) — Filters results by TLD type. GENERIC_RESTRICTED and SPONSORED are deprecated and return no results, as IANA consolidated them into GENERIC. INFRASTRUCTURE is deprecated, as IANA reclassified .arpa as SPECIAL_USE.
  - one of `"GENERIC"`, `"COUNTRY_CODE"`, `"SPECIAL_USE"`, `"GENERIC_RESTRICTED"`, `"INFRASTRUCTURE"`, `"SPONSORED"`
- `tld` (`radar-get-tlds.query.tld`; string, optional) — Filters results by top-level domain. Specify a comma-separated list of TLDs.
  - example: `"com,pt"`
- `format` (`radar-get-tlds.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar tlds list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/tlds \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "tlds": [
      {
        "manager": "VeriSign Global Registry Services",
        "tld": "com",
        "type": "GENERIC"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-tlds.response.200.result`; object, required)
  - `tlds` (`radar-get-tlds.response.200.result.tlds`; array of object, required)
    - `manager` (`radar-get-tlds.response.200.result.tlds.manager`; string, required) — The organization that manages the TLD.
      - example: `"VeriSign Global Registry Services"`
    - `tld` (`radar-get-tlds.response.200.result.tlds.tld`; string, required) — The actual TLD.
      - example: `"com"`
    - `type` (`radar-get-tlds.response.200.result.tlds.type`; string, required) — The type of TLD.
      - example: `"GENERIC"`
- `success` (`radar-get-tlds.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-tlds.response.400.errors`; array of object, required)
  - `message` (`radar-get-tlds.response.400.errors.message`; string, required)
- `result` (`radar-get-tlds.response.400.result`; object, required)
- `success` (`radar-get-tlds.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/tlds/methods/list/index.md
