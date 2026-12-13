---
title: "Update rules in bulk"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update rules in bulk

Path: API Reference › Magic Network Monitoring › Rules › Bulk

`PUT /accounts/{account_id}/mnm/rules/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/mnm/rules/bulk`

Update multiple network monitoring rules for account in a single request. Supports up to 100 rules per request. All rules in a single request must be of the same type.

Accepted token permissions (at least one required): `Magic Network Monitoring Admin`, `Magic Network Monitoring Config Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`magic-network-monitoring-rules-update-rules-bulk.path.account_id`; string, required)
  - example: `"6f91088a406011ed95aed352566e8d4c"`

## Request body

_Required._

- `automatic_advertisement` (`magic-network-monitoring-rules-update-rules-bulk.automatic_advertisement`; boolean, required, nullable) — Toggle on if you would like Cloudflare to automatically advertise the IP Prefixes within the rule via Magic Transit when the rule is triggered. Only available for users of Magic Transit.
  - example: `"false"`
- `name` (`magic-network-monitoring-rules-update-rules-bulk.name`; string, required) — The name of the rule. Must be unique. Supports characters A-Z, a-z, 0-9, underscore (_), dash (-), period (.), and tilde (~). You can’t have a space in the rule name. Max 256 characters.
  - example: `"my_rule_1"`
- `prefixes` (`magic-network-monitoring-rules-update-rules-bulk.prefixes`; array of string, required)
- `type` (`magic-network-monitoring-rules-update-rules-bulk.type`; string, required) — MNM rule type.
  - one of `"threshold"`, `"zscore"`, `"advanced_ddos"` · example: `"zscore"`
- `bandwidth_threshold` (`magic-network-monitoring-rules-update-rules-bulk.bandwidth_threshold`; number, optional) — The number of bits per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
  - minimum: `1` · example: `1000`
- `duration` (`magic-network-monitoring-rules-update-rules-bulk.duration`; string, optional) — The amount of time that the rule threshold must be exceeded to send an alert notification. The final value must be equivalent to one of the following 8 values ["1m","5m","10m","15m","20m","30m","45m","60m"].
  - one of `"1m"`, `"5m"`, `"10m"`, `"15m"`, `"20m"`, `"30m"`, `"45m"`, `"60m"` · default: `"1m"` · example: `"300s"`
- `packet_threshold` (`magic-network-monitoring-rules-update-rules-bulk.packet_threshold`; number, optional) — The number of packets per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
  - minimum: `1` · example: `10000`
- `prefix_match` (`magic-network-monitoring-rules-update-rules-bulk.prefix_match`; string, optional, nullable) — Prefix match type to be applied for a prefix auto advertisement when using an advanced_ddos rule.
  - one of `"exact"`, `"subnet"`, `"supernet"` · example: `"exact"`
- `zscore_sensitivity` (`magic-network-monitoring-rules-update-rules-bulk.zscore_sensitivity`; string, optional, nullable) — Level of sensitivity set for zscore rules.
  - one of `"low"`, `"medium"`, `"high"` · example: `"high"`
- `zscore_target` (`magic-network-monitoring-rules-update-rules-bulk.zscore_target`; string, optional, nullable) — Target of the zscore rule analysis.
  - one of `"bits"`, `"packets"` · example: `"bits"`

## Example request

```json
[
  {
    "automatic_advertisement": "false",
    "bandwidth_threshold": 1000,
    "duration": "300s",
    "name": "my_rule_1",
    "packet_threshold": 10000,
    "prefix_match": "exact",
    "prefixes": [
      "203.0.113.1/32"
    ],
    "type": "zscore",
    "zscore_sensitivity": "high",
    "zscore_target": "bits"
  }
]
```

## Code samples

### cf CLI

```cf
cf magic-network-monitoring rules bulk update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/mnm/rules/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"automatic_advertisement":"false","name":"my_rule_1","prefixes":["203.0.113.1/32"],"type":"zscore"}]'
```

## Responses

### 200

Update rules in bulk response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "automatic_advertisement": "false",
      "bandwidth_threshold": 1000,
      "duration": "300s",
      "id": "2890e6fa406311ed9b5a23f70f6fb8cf",
      "name": "my_rule_1",
      "packet_threshold": 10000,
      "prefix_match": "exact",
      "prefixes": [
        "203.0.113.1/32"
      ],
      "type": "zscore",
      "zscore_sensitivity": "high",
      "zscore_target": "bits"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`magic-network-monitoring-rules-update-rules-bulk.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-rules-update-rules-bulk.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-rules-update-rules-bulk.response.200.errors.message`; string, required)
- `messages` (`magic-network-monitoring-rules-update-rules-bulk.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-rules-update-rules-bulk.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-rules-update-rules-bulk.response.200.messages.message`; string, required)
- `result` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result`; array of object, required, nullable)
  - `automatic_advertisement` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.automatic_advertisement`; boolean, required, nullable) — Toggle on if you would like Cloudflare to automatically advertise the IP Prefixes within the rule via Magic Transit when the rule is triggered. Only available for users of Magic Transit.
    - example: `"false"`
  - `id` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.id`; string, required) — The id of the rule. Must be unique.
    - example: `"2890e6fa406311ed9b5a23f70f6fb8cf"`
  - `name` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.name`; string, required) — The name of the rule. Must be unique. Supports characters A-Z, a-z, 0-9, underscore (_), dash (-), period (.), and tilde (~). You can’t have a space in the rule name. Max 256 characters.
    - example: `"my_rule_1"`
  - `prefixes` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.prefixes`; array of string, required)
  - `type` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.type`; string, required) — MNM rule type.
    - one of `"threshold"`, `"zscore"`, `"advanced_ddos"` · example: `"zscore"`
  - `bandwidth_threshold` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.bandwidth_threshold`; number, optional) — The number of bits per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
    - minimum: `1` · example: `1000`
  - `duration` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.duration`; string, optional) — The amount of time that the rule threshold must be exceeded to send an alert notification. The final value must be equivalent to one of the following 8 values ["1m","5m","10m","15m","20m","30m","45m","60m"].
    - one of `"1m"`, `"5m"`, `"10m"`, `"15m"`, `"20m"`, `"30m"`, `"45m"`, `"60m"` · default: `"1m"` · example: `"300s"`
  - `packet_threshold` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.packet_threshold`; number, optional) — The number of packets per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
    - minimum: `1` · example: `10000`
  - `prefix_match` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.prefix_match`; string, optional, nullable) — Prefix match type to be applied for a prefix auto advertisement when using an advanced_ddos rule.
    - one of `"exact"`, `"subnet"`, `"supernet"` · example: `"exact"`
  - `zscore_sensitivity` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.zscore_sensitivity`; string, optional, nullable) — Level of sensitivity set for zscore rules.
    - one of `"low"`, `"medium"`, `"high"` · example: `"high"`
  - `zscore_target` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result.zscore_target`; string, optional, nullable) — Target of the zscore rule analysis.
    - one of `"bits"`, `"packets"` · example: `"bits"`
- `success` (`magic-network-monitoring-rules-update-rules-bulk.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result_info`; object, optional)
  - `count` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`magic-network-monitoring-rules-update-rules-bulk.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

Update rules in bulk response failure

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

- `errors` (`magic-network-monitoring-rules-update-rules-bulk.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-network-monitoring-rules-update-rules-bulk.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-network-monitoring-rules-update-rules-bulk.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-network-monitoring-rules-update-rules-bulk.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-network-monitoring/rules/bulk/methods/update/index.md
