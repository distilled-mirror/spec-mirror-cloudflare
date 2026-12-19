---
title: "Replace tags on existing targets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace tags on existing targets

Path: API Reference › Zero Trust › Access › Targets

`POST /accounts/{account_id}/infrastructure/targets/batch_tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/infrastructure/targets/batch_tags`

Replaces tags for one or more existing infrastructure access targets.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`infra-targets-post-batch-tags.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `items` (`infra-targets-post-batch-tags.items`; array of object, required)
  - `tags` (`infra-targets-post-batch-tags.items.tags`; map of string, required)
  - `target_id` (`infra-targets-post-batch-tags.items.target_id`; string, required) — Target identifier
    - format: `uuid` · maxLength: `36` · example: `"0191dce4-9ab4-7fce-b660-8e5dec5172da"`

## Example request

```json
{
  "items": [
    {
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "target_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access targets bulk-replace-tags \
    --items <items>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/infrastructure/targets/batch_tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"items":[{"tags":{},"target_id":"0191dce4-9ab4-7fce-b660-8e5dec5172da"}]}'
```

## Responses

### 200

Successfully replaced the targets' tags.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "hostname": "infra-access-target",
      "id": "0191dce4-9ab4-7fce-b660-8e5dec5172da",
      "ip": {
        "ipv4": {
          "ip_addr": "187.26.29.249",
          "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
        },
        "ipv6": {
          "ip_addr": "64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0",
          "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
        }
      },
      "modified_at": "2019-08-24T14:15:22Z",
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "target_type": "ip"
    }
  ]
}
```

- `errors` (`infra-targets-post-batch-tags.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`infra-targets-post-batch-tags.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`infra-targets-post-batch-tags.response.200.errors.message`; string, required)
  - `documentation_url` (`infra-targets-post-batch-tags.response.200.errors.documentation_url`; string, optional)
  - `source` (`infra-targets-post-batch-tags.response.200.errors.source`; object, optional)
    - `pointer` (`infra-targets-post-batch-tags.response.200.errors.source.pointer`; string, optional)
- `messages` (`infra-targets-post-batch-tags.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`infra-targets-post-batch-tags.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`infra-targets-post-batch-tags.response.200.messages.message`; string, required)
  - `documentation_url` (`infra-targets-post-batch-tags.response.200.messages.documentation_url`; string, optional)
  - `source` (`infra-targets-post-batch-tags.response.200.messages.source`; object, optional)
    - `pointer` (`infra-targets-post-batch-tags.response.200.messages.source.pointer`; string, optional)
- `success` (`infra-targets-post-batch-tags.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`infra-targets-post-batch-tags.response.200.result`; array of object, optional)
  - `created_at` (`infra-targets-post-batch-tags.response.200.result.created_at`; string, required) — Date and time at which the target was created
    - format: `date-time` · example: `"2019-08-24T14:15:22Z"`
  - `hostname` (`infra-targets-post-batch-tags.response.200.result.hostname`; string, required) — For an IP target, a non-unique label for the target. For a hostname target, the canonical fully qualified domain name that identifies the target.
    - example: `"infra-access-target"`
  - `id` (`infra-targets-post-batch-tags.response.200.result.id`; string, required) — Target identifier
    - format: `uuid` · maxLength: `36` · example: `"0191dce4-9ab4-7fce-b660-8e5dec5172da"`
  - `modified_at` (`infra-targets-post-batch-tags.response.200.result.modified_at`; string, required) — Date and time at which the target was modified
    - format: `date-time` · example: `"2019-08-24T14:15:22Z"`
  - `target_type` (`infra-targets-post-batch-tags.response.200.result.target_type`; string, required) — The type of target: `ip` or `hostname`. Only IP targets have `ip`.
    - one of `"ip"`, `"hostname"` · example: `"ip"`
  - `ip` (`infra-targets-post-batch-tags.response.200.result.ip`; object, optional) — The IPv4/IPv6 address that identifies where to reach a target
    - `ipv4` (`infra-targets-post-batch-tags.response.200.result.ip.ipv4`; object, optional) — The target's IPv4 address
      - `ip_addr` (`infra-targets-post-batch-tags.response.200.result.ip.ipv4.ip_addr`; string, optional) — IP address of the target
        - example: `"187.26.29.249"`
      - `virtual_network_id` (`infra-targets-post-batch-tags.response.200.result.ip.ipv4.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
        - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
    - `ipv6` (`infra-targets-post-batch-tags.response.200.result.ip.ipv6`; object, optional) — The target's IPv6 address
      - `ip_addr` (`infra-targets-post-batch-tags.response.200.result.ip.ipv6.ip_addr`; string, optional) — IP address of the target
        - example: `"64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0"`
      - `virtual_network_id` (`infra-targets-post-batch-tags.response.200.result.ip.ipv6.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
        - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
  - `tags` (`infra-targets-post-batch-tags.response.200.result.tags`; map of string, optional, nullable) — Tags assigned to the target. Empty when no tags are assigned.

### 4XX

Failed to replace the targets' tags.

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

- `errors` (`infra-targets-post-batch-tags.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`infra-targets-post-batch-tags.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`infra-targets-post-batch-tags.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`infra-targets-post-batch-tags.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/targets/methods/bulk-replace-tags/index.md
