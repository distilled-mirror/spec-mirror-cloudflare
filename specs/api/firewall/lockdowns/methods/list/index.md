---
title: "List Zone Lockdown rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zone Lockdown rules

Path: API Reference › Firewall › Lockdowns

`GET /zones/{zone_id}/firewall/lockdowns`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/lockdowns`

Fetches Zone Lockdown rules. You can filter the results using several optional parameters.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`zone-lockdown-list-zone-lockdown-rules.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`zone-lockdown-list-zone-lockdown-rules.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `description` (`zone-lockdown-list-zone-lockdown-rules.query.description`; string, optional) — A string to search for in the description of existing rules.
- `modified_on` (`zone-lockdown-list-zone-lockdown-rules.query.modified_on`; string, optional) — The timestamp of when the rule was last modified.
  - format: `date-time`
- `ip` (`zone-lockdown-list-zone-lockdown-rules.query.ip`; string, optional) — A single IP address to search for in existing rules.
- `priority` (`zone-lockdown-list-zone-lockdown-rules.query.priority`; number, optional) — The priority of the rule to control the processing order. A lower number indicates higher priority. If not provided, any rules with a configured priority will be processed before rules without a priority.
- `uri_search` (`zone-lockdown-list-zone-lockdown-rules.query.uri_search`; string, optional) — A single URI to search for in the list of URLs of existing rules.
- `ip_range_search` (`zone-lockdown-list-zone-lockdown-rules.query.ip_range_search`; string, optional) — A single IP address range to search for in existing rules.
- `per_page` (`zone-lockdown-list-zone-lockdown-rules.query.per_page`; number, optional) — The maximum number of results per page. You can only set the value to `1` or to a multiple of 5 such as `5`, `10`, `15`, or `20`.
  - maximum: `1000` · minimum: `1` · default: `20`
- `created_on` (`zone-lockdown-list-zone-lockdown-rules.query.created_on`; string, optional) — The timestamp of when the rule was created.
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `description_search` (`zone-lockdown-list-zone-lockdown-rules.query.description_search`; string, optional) — A string to search for in the description of existing rules.
  - example: `"endpoints"`
- `ip_search` (`zone-lockdown-list-zone-lockdown-rules.query.ip_search`; string, optional) — A single IP address to search for in existing rules.
  - example: `"1.2.3.4"`

## Code samples

### cf CLI

```cf
cf firewall lockdowns list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/lockdowns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const lockdown of client.firewall.lockdowns.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(lockdown.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.firewall.lockdowns.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Firewall.Lockdowns.List(context.TODO(), firewall.LockdownListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zone_lockdown" "example_zone_lockdown" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  lock_downs_id = "372e67954025e0ba6aaa6d586b9e0b59"
}

data "cloudflare_zone_lockdowns" "example_zone_lockdowns" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  created_on = "2014-01-01T05:20:00.12345Z"
  description = "endpoints"
  description_search = "endpoints"
  ip = "1.2.3.4"
  ip_range_search = "1.2.3.0/16"
  ip_search = "1.2.3.4"
  modified_on = "2014-01-01T05:20:00.12345Z"
  priority = 5
  uri_search = "/some/path"
}
```

## Responses

### 200

List Zone Lockdown rules response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "configurations": [
        {
          "target": "ip",
          "value": "198.51.100.4"
        }
      ],
      "created_on": "2014-01-01T05:20:00.12345Z",
      "description": "Restrict access to these endpoints to requests from a known IP address",
      "id": "372e67954025e0ba6aaa6d586b9e0b59",
      "modified_on": "2014-01-01T05:20:00.12345Z",
      "paused": false,
      "urls": [
        "api.mysite.com/some/endpoint*"
      ]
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

- `errors` (`zone-lockdown-list-zone-lockdown-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-lockdown-list-zone-lockdown-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-lockdown-list-zone-lockdown-rules.response.200.errors.message`; string, required)
- `messages` (`zone-lockdown-list-zone-lockdown-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-lockdown-list-zone-lockdown-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-lockdown-list-zone-lockdown-rules.response.200.messages.message`; string, required)
- `result` (`zone-lockdown-list-zone-lockdown-rules.response.200.result`; array of object, required)
  - `configurations` (`zone-lockdown-list-zone-lockdown-rules.response.200.result.configurations`; firewall\_configurations (array), required) — A list of IP addresses or CIDR ranges that will be allowed to access the URLs specified in the Zone Lockdown rule. You can include any number of `ip` or `ip_range` configurations.
    - any of the following:
      - `firewall_schemas-ip_configuration`
        - `target` (`firewall_schemas-ip_configuration.target`; string, optional) — The configuration target. You must set the target to `ip` when specifying an IP address in the Zone Lockdown rule.
          - one of `"ip"` · example: `"ip"`
        - `value` (`firewall_schemas-ip_configuration.value`; string, optional) — The IP address to match. This address will be compared to the IP address of incoming requests.
          - example: `"198.51.100.4"`
      - `firewall_schemas-cidr_configuration`
        - `target` (`firewall_schemas-cidr_configuration.target`; string, optional) — The configuration target. You must set the target to `ip_range` when specifying an IP address range in the Zone Lockdown rule.
          - one of `"ip_range"` · example: `"ip_range"`
        - `value` (`firewall_schemas-cidr_configuration.value`; string, optional) — The IP address range to match. You can only use prefix lengths `/16` and `/24`.
          - example: `"198.51.100.4/16"`
  - `created_on` (`zone-lockdown-list-zone-lockdown-rules.response.200.result.created_on`; string, required) — The timestamp of when the rule was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zone-lockdown-list-zone-lockdown-rules.response.200.result.description`; string, required) — An informative summary of the rule.
    - maxLength: `1024` · example: `"Restrict access to these endpoints to requests from a known IP address"`
  - `id` (`zone-lockdown-list-zone-lockdown-rules.response.200.result.id`; string, required) — The unique identifier of the Zone Lockdown rule.
    - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
  - `modified_on` (`zone-lockdown-list-zone-lockdown-rules.response.200.result.modified_on`; string, required) — The timestamp of when the rule was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `paused` (`zone-lockdown-list-zone-lockdown-rules.response.200.result.paused`; boolean, required) — When true, indicates that the rule is currently paused.
    - example: `false`
  - `urls` (`zone-lockdown-list-zone-lockdown-rules.response.200.result.urls`; array of string, required) — The URLs to include in the rule definition. You can use wildcards. Each entered URL will be escaped before use, which means you can only use simple wildcard patterns.
- `success` (`zone-lockdown-list-zone-lockdown-rules.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zone-lockdown-list-zone-lockdown-rules.response.200.result_info`; object, optional)
  - `count` (`zone-lockdown-list-zone-lockdown-rules.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`zone-lockdown-list-zone-lockdown-rules.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`zone-lockdown-list-zone-lockdown-rules.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`zone-lockdown-list-zone-lockdown-rules.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

List Zone Lockdown rules response failure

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

- `errors` (`zone-lockdown-list-zone-lockdown-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-lockdown-list-zone-lockdown-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-lockdown-list-zone-lockdown-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-lockdown-list-zone-lockdown-rules.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/lockdowns/methods/list/index.md
