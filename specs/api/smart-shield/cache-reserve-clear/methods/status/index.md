---
title: "Get Cache Reserve Clear"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Cache Reserve Clear

Path: API Reference › Smart Shield › Cache Reserve Clear

`GET /zones/{zone_id}/smart_shield/cache_reserve_clear`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/smart_shield/cache_reserve_clear`

You can use Cache Reserve Clear to clear your Cache Reserve, but you must first disable Cache Reserve. In most cases, this will be accomplished within 24 hours. You cannot re-enable Cache Reserve while this process is ongoing. Keep in mind that you cannot undo or cancel this operation.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`smart-shield-settings-get-cache-reserve-clear.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf smart-shield cache-reserve-clear status
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/smart_shield/cache_reserve_clear \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get Cache Reserve Clear response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "end_ts": "2023-10-02T12:00:00.12345Z",
    "id": "cache_reserve_clear",
    "start_ts": "2023-10-02T10:00:00.12345Z",
    "state": "Completed"
  },
  "success": true
}
```

- `errors` (`smart-shield-settings-get-cache-reserve-clear.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-settings-get-cache-reserve-clear.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-settings-get-cache-reserve-clear.response.200.errors.message`; string, required)
- `messages` (`smart-shield-settings-get-cache-reserve-clear.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-settings-get-cache-reserve-clear.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-settings-get-cache-reserve-clear.response.200.messages.message`; string, required)
- `result` (`smart-shield-settings-get-cache-reserve-clear.response.200.result`; object, required) — You can use Cache Reserve Clear to clear your Cache Reserve, but you must first disable Cache Reserve. In most cases, this will be accomplished within 24 hours. You cannot re-enable Cache Reserve while this process is ongoing. Keep in mind that you cannot undo or cancel this operation.
  - `id` (`smart-shield-settings-get-cache-reserve-clear.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"cache_reserve_clear"` · example: `"cache_reserve_clear"`
  - `start_ts` (`smart-shield-settings-get-cache-reserve-clear.response.200.result.start_ts`; string, required) — The time that the latest Cache Reserve Clear operation started.
    - format: `date-time` · example: `"2023-10-02T10:00:00.12345Z"`
  - `state` (`smart-shield-settings-get-cache-reserve-clear.response.200.result.state`; string, required) — The current state of the Cache Reserve Clear operation.
    - one of `"In-progress"`, `"Completed"` · example: `"In-progress"`
  - `modified_on` (`smart-shield-settings-get-cache-reserve-clear.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `end_ts` (`smart-shield-settings-get-cache-reserve-clear.response.200.result.end_ts`; string, optional) — The time that the latest Cache Reserve Clear operation completed.
    - format: `date-time` · example: `"2023-10-02T12:00:00.12345Z"`
- `success` (`smart-shield-settings-get-cache-reserve-clear.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get Cache Reserve Clear failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 1142,
      "message": "Unable to retrieve cache_reserve_clear setting value. The zone setting does not exist because you never performed a Cache Reserve Clear operation."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`smart-shield-settings-get-cache-reserve-clear.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`smart-shield-settings-get-cache-reserve-clear.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`smart-shield-settings-get-cache-reserve-clear.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`smart-shield-settings-get-cache-reserve-clear.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/smart-shield/cache-reserve-clear/methods/status/index.md
