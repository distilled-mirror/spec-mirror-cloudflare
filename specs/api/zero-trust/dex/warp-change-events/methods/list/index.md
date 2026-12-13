---
title: "List WARP change events."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List WARP change events.

Path: API Reference › Zero Trust › DEX › WARP Change Events

`GET /accounts/{account_id}/dex/warp-change-events`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/warp-change-events`

List WARP configuration and enablement toggle change events by device.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`list-warp-change-events.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `page` (`list-warp-change-events.query.page`; number, required) — Page number of paginated results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`list-warp-change-events.query.per_page`; number, required) — Number of results per page.
  - maximum: `50` · minimum: `1` · example: `10`
- `from` (`list-warp-change-events.query.from`; string, required) — Start time for the query in ISO (RFC3339 - ISO 8601) format.
  - example: `"2023-09-20T17:00:00Z"`
- `to` (`list-warp-change-events.query.to`; string, required) — End time for the query in ISO (RFC3339 - ISO 8601) format.
  - example: `"2023-09-20T17:00:00Z"`
- `type` (`list-warp-change-events.query.type`; string, optional) — Filter events by type 'config' or 'toggle'.
  - one of `"config"`, `"toggle"`
- `toggle` (`list-warp-change-events.query.toggle`; string, optional) — Filter events by type toggle value. Applicable to type='toggle' events only.
  - one of `"on"`, `"off"`
- `config_name` (`list-warp-change-events.query.config_name`; string, optional) — Filter events by WARP configuration name changed from or to. Applicable to type='config' events only.
  - example: `"MASQUE"`
- `account_name` (`list-warp-change-events.query.account_name`; string, optional) — Filter events by account name.
  - example: `"Myorg"`
- `sort_order` (`list-warp-change-events.query.sort_order`; string, optional) — Sort response by event timestamp.
  - one of `"ASC"`, `"DESC"` · default: `"ASC"`

## Code samples

### cf CLI

```cf
cf zero-trust dex warp-change-events list \
    --page <page> \
    --per-page <per-page> \
    --from <from> \
    --to <to>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/warp-change-events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "page=$PAGE" \
    --url-query "per_page=$PER_PAGE" \
    --url-query "from=$FROM" \
    --url-query "to=$TO"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const warpChangeEvents = await client.zeroTrust.dex.warpChangeEvents.get({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  from: '2023-09-20T17:00:00Z',
  page: 1,
  per_page: 10,
  to: '2023-09-20T17:00:00Z',
});

console.log(warpChangeEvents);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
warp_change_events = client.zero_trust.dex.warp_change_events.get(
    account_id="01a7362d577a6c3019a474fd6f485823",
    from_="2023-09-20T17:00:00Z",
    page=1,
    per_page=10,
    to="2023-09-20T17:00:00Z",
)
print(warp_change_events)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  warpChangeEvents, err := client.ZeroTrust.DEX.WARPChangeEvents.Get(context.TODO(), zero_trust.DEXWARPChangeEventGetParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    From: cloudflare.F("2023-09-20T17:00:00Z"),
    Page: cloudflare.F(1.000000),
    PerPage: cloudflare.F(10.000000),
    To: cloudflare.F("2023-09-20T17:00:00Z"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", warpChangeEvents)
}

```

## Responses

### 200

Success response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "account_name": "string",
      "account_tag": "string",
      "device_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "device_registration": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "hostname": "string",
      "registration_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "serial_number": "string",
      "timestamp": "2023-10-11T00:00:00Z",
      "toggle": "on",
      "user_email": "string"
    }
  ]
}
```

- `errors` (`list-warp-change-events.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`list-warp-change-events.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-warp-change-events.response.200.errors.message`; string, required)
  - `documentation_url` (`list-warp-change-events.response.200.errors.documentation_url`; string, optional)
  - `source` (`list-warp-change-events.response.200.errors.source`; object, optional)
    - `pointer` (`list-warp-change-events.response.200.errors.source.pointer`; string, optional)
- `messages` (`list-warp-change-events.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`list-warp-change-events.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-warp-change-events.response.200.messages.message`; string, required)
  - `documentation_url` (`list-warp-change-events.response.200.messages.documentation_url`; string, optional)
  - `source` (`list-warp-change-events.response.200.messages.source`; object, optional)
    - `pointer` (`list-warp-change-events.response.200.messages.source.pointer`; string, optional)
- `success` (`list-warp-change-events.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`list-warp-change-events.response.200.result_info`; object, optional)
  - `count` (`list-warp-change-events.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`list-warp-change-events.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`list-warp-change-events.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`list-warp-change-events.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`list-warp-change-events.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`list-warp-change-events.response.200.result`; digital-experience-monitoring\_warp\_events\_response (array), optional)
  - every option has:
    - `device_id` (`<option>.device_id`; string, optional) — The device ID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `device_registration` (`<option>.device_registration`; string, optional, deprecated) — Deprecated: use registration_id. The device registration ID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `hostname` (`<option>.hostname`; string, optional) — The hostname of the machine the event is from.
    - `registration_id` (`<option>.registration_id`; string, optional) — The device registration ID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `serial_number` (`<option>.serial_number`; string, optional) — The serial number of the machine the event is from.
    - `timestamp` (`<option>.timestamp`; string, optional) — The event time.
      - format: `date-time` · example: `"2023-10-11T00:00:00Z"`
    - `user_email` (`<option>.user_email`; string, optional) — Email tied to the device.
  - one of the following, each adding:
    - `digital-experience-monitoring_warp_toggle_change_event`
      - `account_name` (`digital-experience-monitoring_warp_toggle_change_event.account_name`; string, optional) — The account name.
      - `account_tag` (`digital-experience-monitoring_warp_toggle_change_event.account_tag`; string, optional) — The public account identifier.
      - `toggle` (`digital-experience-monitoring_warp_toggle_change_event.toggle`; string, optional) — The state of the WARP toggle.
        - one of `"on"`, `"off"`
    - `digital-experience-monitoring_warp_config_change_event`
      - `from` (`digital-experience-monitoring_warp_config_change_event.from`; object, optional) — The details for the WARP configuration that was switched from.
        - `account_name` (`digital-experience-monitoring_warp_config_change_event.from.account_name`; string, optional) — The account name.
        - `account_tag` (`digital-experience-monitoring_warp_config_change_event.from.account_tag`; string, optional) — The public account identifier.
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `config_name` (`digital-experience-monitoring_warp_config_change_event.from.config_name`; string, optional) — The name of the WARP configuration.
      - `to` (`digital-experience-monitoring_warp_config_change_event.to`; object, optional) — The details for the WARP configuration that was switched to.
        - `account_name` (`digital-experience-monitoring_warp_config_change_event.to.account_name`; string, optional) — The account name.
        - `account_tag` (`digital-experience-monitoring_warp_config_change_event.to.account_tag`; string, optional) — The public account identifier.
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `config_name` (`digital-experience-monitoring_warp_config_change_event.to.config_name`; string, optional) — The name of the WARP configuration.

### 4XX

List WARP change events failure response.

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

- `errors` (`list-warp-change-events.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`list-warp-change-events.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`list-warp-change-events.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`list-warp-change-events.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/warp-change-events/methods/list/index.md
