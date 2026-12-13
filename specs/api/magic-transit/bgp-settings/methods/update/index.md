---
title: "Update BGP Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update BGP Settings

Path: API Reference › Magic Transit › BGP Settings

`PUT /accounts/{account_id}/magic/bgp/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/bgp/settings`

Modifies the BGP settings for an account, including the default ASN and redistribution configuration.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-bgp-update-settings.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `cloudflare_asn` (`magic-bgp-update-settings.cloudflare_asn`; integer, optional) — The ASN Cloudflare uses for BGP sessions with all of the account's BGP-enabled GRE tunnels, IPsec tunnels, and interconnects. Route advertisements from Cloudflare to these on-ramps use this ASN. Defaults to 13335 if never set. It must not equal the customer ASN of any BGP-enabled tunnel or interconnect in the account, and cannot be 23456 (AS_TRANS), 65535, or 4294967295.
  - format: `uint32` · minimum: `1` · example: `13335`
- `redistribute` (`magic-bgp-update-settings.redistribute`; object, optional) — Per-source toggles controlling which route sources are redistributed into BGP. Each property enables redistribution for one route source. Sources that are omitted or null keep their current values.
  - `static:wan` (`magic-bgp-update-settings.redistribute.static:wan`; boolean, optional) — Whether the account's static WAN routes are redistributed into BGP and advertised to BGP peers. Defaults to true if never set.

## Example request

```json
{
  "cloudflare_asn": 13335,
  "redistribute": {
    "static:wan": true
  }
}
```

## Code samples

### cf CLI

```cf
cf magic-transit bgp-settings update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/bgp/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cloudflare_asn":13335}'
```

## Responses

### 200

Update BGP Settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "cloudflare_asn": 13335,
    "modified_on": "2019-08-24T14:15:22Z",
    "redistribute": {
      "static:wan": true
    }
  },
  "success": true
}
```

- `errors` (`magic-bgp-update-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-bgp-update-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-bgp-update-settings.response.200.errors.message`; string, required)
- `messages` (`magic-bgp-update-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-bgp-update-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-bgp-update-settings.response.200.messages.message`; string, required)
- `result` (`magic-bgp-update-settings.response.200.result`; object, required)
  - `cloudflare_asn` (`magic-bgp-update-settings.response.200.result.cloudflare_asn`; integer, required) — The ASN Cloudflare uses for BGP sessions with all of the account's BGP-enabled GRE tunnels, IPsec tunnels, and interconnects. Route advertisements from Cloudflare to these on-ramps use this ASN. Defaults to 13335 if never set.
    - format: `uint32` · minimum: `1` · default: `13335` · example: `13335`
  - `redistribute` (`magic-bgp-update-settings.response.200.result.redistribute`; object, required) — Per-source toggles controlling which route sources are redistributed into BGP. Each property enables redistribution for one route source.
    - `static:wan` (`magic-bgp-update-settings.response.200.result.redistribute.static:wan`; boolean, required) — Whether the account's static WAN routes are redistributed into BGP and advertised to BGP peers. Defaults to true if never set.
      - default: `true`
  - `modified_on` (`magic-bgp-update-settings.response.200.result.modified_on`; string, optional) — When the BGP settings were last modified. Absent if the account's BGP settings have never been updated.
    - format: `date-time`
- `success` (`magic-bgp-update-settings.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update BGP Settings response failure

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

- `errors` (`magic-bgp-update-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-bgp-update-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-bgp-update-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-bgp-update-settings.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/bgp-settings/methods/update/index.md
