---
title: "List packet capture requests"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List packet capture requests

Path: API Reference › Magic Transit › PCAPs

`GET /accounts/{account_id}/pcaps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pcaps`

Lists all packet capture requests for an account.

Accepted token permissions (at least one required): `Magic Firewall Packet Captures - Write PCAPs API`, `Magic Firewall Packet Captures - Read PCAPs API`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`magic-pcap-collection-list-packet-capture-requests.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit pcaps list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pcaps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const pcapListResponse of client.magicTransit.pcaps.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(pcapListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.magic_transit.pcaps.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.MagicTransit.PCAPs.List(context.TODO(), magic_transit.PCAPListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List packet capture requests response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "filter_v1": {
        "destination_address": "1.2.3.4",
        "destination_port": 80,
        "protocol": 6,
        "source_address": "1.2.3.4",
        "source_port": 123
      },
      "id": "66802ca5668e47a2b82c2e6746e45037",
      "offset_time": "2020-01-01T08:00:00Z",
      "status": "success",
      "submitted": "2020-01-01T08:00:00Z",
      "system": "magic-transit",
      "time_limit": 300,
      "type": "simple"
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

- `errors` (`magic-pcap-collection-list-packet-capture-requests.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-pcap-collection-list-packet-capture-requests.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-pcap-collection-list-packet-capture-requests.response.200.errors.message`; string, required)
- `messages` (`magic-pcap-collection-list-packet-capture-requests.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-pcap-collection-list-packet-capture-requests.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-pcap-collection-list-packet-capture-requests.response.200.messages.message`; string, required)
- `result` (`magic-pcap-collection-list-packet-capture-requests.response.200.result`; array\<any of\>, required)
  - every option has:
    - `filter_v1` (`<option>.filter_v1`; object, optional) — The packet capture filter. When this field is empty, all packets are captured.
      - `destination_address` (`<option>.filter_v1.destination_address`; string, optional) — The destination IP address of the packet.
        - example: `"1.2.3.4"`
      - `destination_port` (`<option>.filter_v1.destination_port`; number, optional) — The destination port of the packet.
        - example: `80`
      - `protocol` (`<option>.filter_v1.protocol`; number, optional) — The protocol number of the packet.
        - example: `6`
      - `source_address` (`<option>.filter_v1.source_address`; string, optional) — The source IP address of the packet.
        - example: `"1.2.3.4"`
      - `source_port` (`<option>.filter_v1.source_port`; number, optional) — The source port of the packet.
        - example: `123`
    - `id` (`<option>.id`; string, optional) — The ID for the packet capture.
      - maxLength: `32` · minLength: `32` · example: `"66802ca5668e47a2b82c2e6746e45037"`
    - `status` (`<option>.status`; string, optional) — The status of the packet capture request.
      - one of `"unknown"`, `"success"`, `"pending"`, `"running"`, `"conversion_pending"`, `"conversion_running"`, `"complete"`, `"failed"` · example: `"success"`
    - `submitted` (`<option>.submitted`; string, optional) — The RFC 3339 timestamp when the packet capture was created.
      - example: `"2020-01-01T08:00:00Z"`
    - `system` (`<option>.system`; string, optional) — The system used to collect packet captures.
      - one of `"magic-transit"` · example: `"magic-transit"`
    - `type` (`<option>.type`; string, optional) — The type of packet capture. `Simple` captures sampled packets, and `full` captures entire payloads and non-sampled packets.
      - one of `"simple"`, `"full"` · example: `"simple"`
  - any of the following, each adding:
    - `magic-visibility-pcaps_pcaps_response_simple`
      - `offset_time` (`magic-visibility-pcaps_pcaps_response_simple.offset_time`; string, optional) — The RFC 3339 offset timestamp from which to query backwards for packets. Must be within the last 24h. When this field is empty, defaults to time of request.
        - format: `date-time` · example: `"2020-01-01T08:00:00Z"`
      - `time_limit` (`magic-visibility-pcaps_pcaps_response_simple.time_limit`; number, optional) — The packet capture duration in seconds.
        - maximum: `300` · minimum: `1` · example: `300`
    - `magic-visibility-pcaps_pcaps_response_full`
      - `byte_limit` (`magic-visibility-pcaps_pcaps_response_full.byte_limit`; number, optional) — The maximum number of bytes to capture. This field only applies to `full` packet captures.
        - maximum: `1000000000` · minimum: `1` · example: `500000`
      - `colo_name` (`magic-visibility-pcaps_pcaps_response_full.colo_name`; string, optional) — The name of the data center used for the packet capture. This can be a specific colo (ord02) or a multi-colo name (ORD). This field only applies to `full` packet captures.
        - example: `"ord02"`
      - `destination_conf` (`magic-visibility-pcaps_pcaps_response_full.destination_conf`; string, optional) — The full URI for the bucket. This field only applies to `full` packet captures.
        - example: `"s3://pcaps-bucket?region=us-east-1"`
      - `error_message` (`magic-visibility-pcaps_pcaps_response_full.error_message`; string, optional) — An error message that describes why the packet capture failed. This field only applies to `full` packet captures.
        - example: `"No packets matched the filter in the time limit given. Please modify the filter or try again."`
      - `packets_captured` (`magic-visibility-pcaps_pcaps_response_full.packets_captured`; integer, optional) — The number of packets captured.
      - `stop_requested` (`magic-visibility-pcaps_pcaps_response_full.stop_requested`; string, optional) — The RFC 3339 timestamp when stopping the packet capture was requested. This field only applies to `full` packet captures.
        - format: `date-time`
      - `time_limit` (`magic-visibility-pcaps_pcaps_response_full.time_limit`; number, optional) — The packet capture duration in seconds.
        - maximum: `86400` · minimum: `1` · example: `86400`
- `success` (`magic-pcap-collection-list-packet-capture-requests.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`magic-pcap-collection-list-packet-capture-requests.response.200.result_info`; object, optional)
  - `count` (`magic-pcap-collection-list-packet-capture-requests.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`magic-pcap-collection-list-packet-capture-requests.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`magic-pcap-collection-list-packet-capture-requests.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`magic-pcap-collection-list-packet-capture-requests.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

List packet capture requests response failure (client error).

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

- `errors` (`magic-pcap-collection-list-packet-capture-requests.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`magic-pcap-collection-list-packet-capture-requests.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-pcap-collection-list-packet-capture-requests.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`magic-pcap-collection-list-packet-capture-requests.response.4XX.messages`; array of object, optional)
  - example: `[]`

### 5XX

List packet capture requests response failure (server error).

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

- `errors` (`magic-pcap-collection-list-packet-capture-requests.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`magic-pcap-collection-list-packet-capture-requests.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-pcap-collection-list-packet-capture-requests.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`magic-pcap-collection-list-packet-capture-requests.response.5XX.messages`; array of object, optional)
  - example: `[]`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/pcaps/methods/list/index.md
