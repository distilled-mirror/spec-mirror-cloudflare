---
title: "Get gateway egress CIDRs pairs assigned to this account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get gateway egress CIDRs pairs assigned to this account

Path: API Reference › Zero Trust › Gateway › Egress CIDR Pairs

`GET /accounts/{account_id}/gateway/egress_cidr_pairs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/egress_cidr_pairs`

Retrieve the list of egress CIDRs allocated to this Zero Trust account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-accounts-get-egress-cidr-pairs.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/egress_cidr_pairs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of egress CIDR pairs.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "geolocation": {
        "city": "string",
        "country": "string"
      },
      "ipv4": "string",
      "ipv4_colo_name": "string",
      "ipv6_cidr": "string"
    }
  ]
}
```

- `errors` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.errors.message`; string, required)
- `messages` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.messages.message`; string, required)
- `success` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.result`; array of object, optional)
  - `geolocation` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.result.geolocation`; object, required) — Specify the geographic location of this CIDR pair.
    - `city` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.result.geolocation.city`; string, optional) — Specify the city of this egress IP.
    - `country` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.result.geolocation.country`; string, optional) — Specify the country of this egress IP.
  - `ipv4` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.result.ipv4`; string, required) — Specify the IPv4 address of this egress CIDR pair.
  - `ipv4_colo_name` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.result.ipv4_colo_name`; string, required) — Specify the colocation from which this IPv4 address egresses.
  - `ipv6_cidr` (`zero-trust-accounts-get-egress-cidr-pairs.response.200.result.ipv6_cidr`; string, required) — Specify the IPv6 network address of this egress CIDR pair.

### 4XX

List of egress CIDR pairs response failure.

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

- `errors` (`zero-trust-accounts-get-egress-cidr-pairs.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-get-egress-cidr-pairs.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-get-egress-cidr-pairs.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-get-egress-cidr-pairs.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-accounts-get-egress-cidr-pairs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-get-egress-cidr-pairs.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/egress-cidr-pairs/methods/list/index.md
