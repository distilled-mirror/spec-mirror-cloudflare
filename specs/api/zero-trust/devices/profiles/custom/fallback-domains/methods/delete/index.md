---
title: "Reset Local Domain Fallback"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Reset Local Domain Fallback

Path: API Reference › Zero Trust › Devices › Profiles › Custom › Fallback Domains

`DELETE /accounts/{account_id}/devices/policy/{policy_id}/fallback_domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/policy/{policy_id}/fallback_domains`

Restores the default Local Domain Fallback list for a specific device profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `policy_id` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.path.policy_id`; string, required)
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `reset_defaults` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.query.reset_defaults`; boolean, optional, deprecated) — Deprecated and ignored. Deleting the list always restores the defaults.
  - default: `true`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/policy/$POLICY_ID/fallback_domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Reset the Local Domain Fallback list for a device settings profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "description": "Domain bypass for local development",
      "dns_server": [
        "1.1.1.1"
      ],
      "suffix": "example.com"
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

- `errors` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.errors.message`; string, required)
- `messages` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.messages.message`; string, required)
- `result` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result`; array of object, required)
  - `suffix` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result.suffix`; string, required) — The domain suffix to match when resolving locally.
    - example: `"example.com"`
  - `description` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result.description`; string, optional) — A description of the fallback domain, displayed in the client UI.
    - maxLength: `100` · example: `"Domain bypass for local development"`
  - `dns_server` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result.dns_server`; array of string, optional) — A list of IP addresses to handle domain resolution.
- `success` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info`; object, optional)
  - `count` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Reset the Local Domain Fallback list for a device settings profile response failure.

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

- `errors` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-delete-local-domain-fallback-list-for-a-device-settings-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/custom/fallback-domains/methods/delete/index.md
