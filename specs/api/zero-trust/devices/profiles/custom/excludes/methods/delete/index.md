---
title: "Reset Split Tunnel exclude list"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Reset Split Tunnel exclude list

Path: API Reference › Zero Trust › Devices › Profiles › Custom › Excludes

`DELETE /accounts/{account_id}/devices/policy/{policy_id}/exclude`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/policy/{policy_id}/exclude`

Resets the Split Tunnel exclude list to the default value for the selected device profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `policy_id` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.path.policy_id`; string, required)
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `reset_defaults` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.query.reset_defaults`; boolean, optional, deprecated) — Deprecated and ignored. Deleting the list always restores the defaults.
  - default: `true`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/policy/$POLICY_ID/exclude \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Reset the Split Tunnel exclude list for a device settings profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "address": "192.0.2.0/24",
      "description": "Exclude testing domains from the tunnel"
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

- `errors` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.errors.message`; string, required)
- `messages` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.messages.message`; string, required)
- `result` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result`; array of teams-devices\_split\_tunnel, required)
  - every option has:
    - `description` (`<option>.description`; string, optional) — A description of the Split Tunnel item, displayed in the client UI.
      - maxLength: `100` · example: `"Exclude testing domains from the tunnel"`
  - one of the following, each adding:
    - `teams-devices_exclude_split_tunnel_with_address`
      - `address` (`teams-devices_exclude_split_tunnel_with_address.address`; string, required) — The address in CIDR format to exclude from the tunnel. If `address` is present, `host` must not be present.
        - example: `"192.0.2.0/24"`
    - `teams-devices_exclude_split_tunnel_with_host`
      - `host` (`teams-devices_exclude_split_tunnel_with_host.host`; string, required) — The domain name to exclude from the tunnel. If `host` is present, `address` must not be present.
        - example: `"*.example.com"`
- `success` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info`; object, optional)
  - `count` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Reset the Split Tunnel exclude list for a device settings profile response failure.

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

- `errors` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-delete-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/custom/excludes/methods/delete/index.md
