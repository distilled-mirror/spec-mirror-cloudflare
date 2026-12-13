---
title: "List ingresses for a sinkhole"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List ingresses for a sinkhole

Path: API Reference › Intel › Sinkholes › Ingresses

`GET /{account_or_zone}/{account_or_zone_id}/intel/sinkholes/{sinkhole_id}/ingresses`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/intel/sinkholes/{sinkhole_id}/ingresses`

Returns all ingress rules associated with the specified sinkhole.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`sinkhole-config-list-sinkhole-ingresses.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`sinkhole-config-list-sinkhole-ingresses.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sinkhole_id` (`sinkhole-config-list-sinkhole-ingresses.path.sinkhole_id`; string, required) — The unique identifier for the sinkhole.
  - example: `"93defa6e909e464e8c89a85859f36d3c"`

## Code samples

### cf CLI

```cf
cf intel sinkholes ingresses list \
    --sinkhole-id <sinkhole-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/intel/sinkholes/$SINKHOLE_ID/ingresses \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "cidr": "192.0.2.0/24",
      "created_on": "2023-06-01T10:00:00Z",
      "id": "de32ae5203724ed08dcc26e971a4d22f",
      "modified_on": "2023-06-15T14:30:00Z",
      "sinkhole_id": "93defa6e909e464e8c89a85859f36d3c",
      "zone_tag": "4c961e9d94f40aa922775483b9ee18cf"
    }
  ]
}
```

- `errors` (`sinkhole-config-list-sinkhole-ingresses.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-list-sinkhole-ingresses.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-list-sinkhole-ingresses.response.200.errors.message`; string, required)
  - `documentation_url` (`sinkhole-config-list-sinkhole-ingresses.response.200.errors.documentation_url`; string, optional)
  - `source` (`sinkhole-config-list-sinkhole-ingresses.response.200.errors.source`; object, optional)
    - `pointer` (`sinkhole-config-list-sinkhole-ingresses.response.200.errors.source.pointer`; string, optional)
- `messages` (`sinkhole-config-list-sinkhole-ingresses.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-list-sinkhole-ingresses.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-list-sinkhole-ingresses.response.200.messages.message`; string, required)
  - `documentation_url` (`sinkhole-config-list-sinkhole-ingresses.response.200.messages.documentation_url`; string, optional)
  - `source` (`sinkhole-config-list-sinkhole-ingresses.response.200.messages.source`; object, optional)
    - `pointer` (`sinkhole-config-list-sinkhole-ingresses.response.200.messages.source.pointer`; string, optional)
- `success` (`sinkhole-config-list-sinkhole-ingresses.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`sinkhole-config-list-sinkhole-ingresses.response.200.result`; array of object, optional)
  - `cidr` (`sinkhole-config-list-sinkhole-ingresses.response.200.result.cidr`; string, optional) — The CIDR block for the ingress rule.
  - `created_on` (`sinkhole-config-list-sinkhole-ingresses.response.200.result.created_on`; string, optional) — The date and time when the ingress rule was created.
    - format: `date-time`
  - `id` (`sinkhole-config-list-sinkhole-ingresses.response.200.result.id`; string, optional) — The unique identifier for the ingress rule.
  - `modified_on` (`sinkhole-config-list-sinkhole-ingresses.response.200.result.modified_on`; string, optional) — The date and time when the ingress rule was last modified.
    - format: `date-time`
  - `sinkhole_id` (`sinkhole-config-list-sinkhole-ingresses.response.200.result.sinkhole_id`; string, optional) — The sinkhole this ingress rule belongs to.
  - `zone_tag` (`sinkhole-config-list-sinkhole-ingresses.response.200.result.zone_tag`; string, optional) — The zone tag associated with this ingress rule.

### 4XX

Error response.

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

- `errors` (`sinkhole-config-list-sinkhole-ingresses.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sinkhole-config-list-sinkhole-ingresses.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sinkhole-config-list-sinkhole-ingresses.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sinkhole-config-list-sinkhole-ingresses.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/sinkholes/ingresses/methods/list/index.md
