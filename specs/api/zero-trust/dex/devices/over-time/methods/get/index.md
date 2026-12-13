---
title: "Get the status over time for a device"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the status over time for a device

Path: API Reference › Zero Trust › DEX › Devices › Over Time

`GET /accounts/{account_id}/dex/devices/{device_id}/fleet-status/over-time`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/devices/{device_id}/fleet-status/over-time`

Get time-bucketed status metrics for a specific device.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-device-status-over-time.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `device_id` (`dex-device-status-over-time.path.device_id`; string, required) — Device-specific ID, given as UUID.
  - example: `"cb49c27f-7f97-49c5-b6f3-f7c01ead0fd7"`

## Query parameters

- `from` (`dex-device-status-over-time.query.from`; string, required) — Start of the time range to query. Timestamp can be provided in ISO 8601 datetime format or milliseconds since epoch.
  - example: `"2023-10-11 00:00:00+00"`
- `to` (`dex-device-status-over-time.query.to`; string, required) — End of the time range to query. Timestamp can be provided in ISO 8601 datetime format or milliseconds since epoch.
  - example: `"2023-10-11 00:00:00+00"`
- `interval` (`dex-device-status-over-time.query.interval`; string, required) — Time interval for aggregate time slots.
  - one of `"minute"`, `"hour"`
- `colo` (`dex-device-status-over-time.query.colo`; string, optional) — List of data centers to filter results.
  - example: `"SJC"`

## Code samples

### cf CLI

```cf
cf zero-trust dex devices over-time get <device-id> \
    --from <from> \
    --to <to> \
    --interval <interval>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/devices/$DEVICE_ID/fleet-status/over-time \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "from=$FROM" \
    --url-query "to=$TO" \
    --url-query "interval=$INTERVAL"
```

## Responses

### 200

Device status over time response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "over_time": {
      "battery_cycles": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ],
      "battery_pct": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0.1
        }
      ],
      "connection_type": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": "string"
        }
      ],
      "cpu_pct": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0.1
        }
      ],
      "disk_read_bps": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ],
      "disk_usage_pct": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0.1
        }
      ],
      "disk_write_bps": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ],
      "mode": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": "string"
        }
      ],
      "network_rcvd_bps": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ],
      "network_sent_bps": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ],
      "network_ssid": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": "string"
        }
      ],
      "ram_available_kb": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ],
      "ram_used_pct": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0.1
        }
      ],
      "rtt": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": {
            "minRttUs": {
              "downstream": 0,
              "upstream": 0
            },
            "rttUs": {
              "downstream": 0,
              "upstream": 0
            },
            "rttVarUs": {
              "downstream": 0,
              "upstream": 0
            }
          }
        }
      ],
      "status": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": "string"
        }
      ],
      "top_cpu_applications": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": [
            {
              "cpu_pct": 100,
              "name": "string"
            }
          ]
        }
      ],
      "top_ram_applications": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": [
            {
              "name": "string",
              "ram_used_pct": 100
            }
          ]
        }
      ],
      "tunnel_stats": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": {
            "bytesLost": {
              "downstream": 0,
              "upstream": 0
            },
            "bytesReceived": {
              "downstream": 0,
              "upstream": 0
            },
            "bytesRetransmitted": {
              "downstream": 0,
              "upstream": 0
            },
            "bytesSent": {
              "downstream": 0,
              "upstream": 0
            },
            "packetsLost": {
              "downstream": 0,
              "upstream": 0
            },
            "packetsReceived": {
              "downstream": 0,
              "upstream": 0
            },
            "packetsRetransmitted": {
              "downstream": 0,
              "upstream": 0
            },
            "packetsSent": {
              "downstream": 0,
              "upstream": 0
            },
            "statsWindowMs": 0
          }
        }
      ],
      "tunnel_type": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": "string"
        }
      ],
      "unique_networks": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ],
      "wifi_strength_dbm": [
        {
          "timestamp": "2023-07-16 15:00:00+00",
          "value": 0
        }
      ]
    },
    "top_networks": [
      {
        "count": 0,
        "name": "string"
      }
    ]
  }
}
```

- `errors` (`dex-device-status-over-time.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-device-status-over-time.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-device-status-over-time.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-device-status-over-time.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-device-status-over-time.response.200.errors.source`; object, optional)
    - `pointer` (`dex-device-status-over-time.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-device-status-over-time.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-device-status-over-time.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-device-status-over-time.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-device-status-over-time.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-device-status-over-time.response.200.messages.source`; object, optional)
    - `pointer` (`dex-device-status-over-time.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-device-status-over-time.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-device-status-over-time.response.200.result`; object, optional)
  - `over_time` (`dex-device-status-over-time.response.200.result.over_time`; object, required) — Time-bucketed device metrics.
    - `battery_cycles` (`dex-device-status-over-time.response.200.result.over_time.battery_cycles`; array of object, optional) — Battery cycle count over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.battery_cycles.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.battery_cycles.value`; integer, required) — Integer metric value for the time slot.
    - `battery_pct` (`dex-device-status-over-time.response.200.result.over_time.battery_pct`; array of object, optional) — Battery percentage over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.battery_pct.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.battery_pct.value`; number, required) — Float metric value for the time slot.
        - format: `float`
    - `connection_type` (`dex-device-status-over-time.response.200.result.over_time.connection_type`; array of object, optional) — Connection type over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.connection_type.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.connection_type.value`; string, required) — String metric value for the time slot.
    - `cpu_pct` (`dex-device-status-over-time.response.200.result.over_time.cpu_pct`; array of object, optional) — CPU usage percentage over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.cpu_pct.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.cpu_pct.value`; number, required) — Float metric value for the time slot.
        - format: `float`
    - `disk_read_bps` (`dex-device-status-over-time.response.200.result.over_time.disk_read_bps`; array of object, optional) — Disk read throughput in bytes per second over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.disk_read_bps.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.disk_read_bps.value`; integer, required) — Integer metric value for the time slot.
    - `disk_usage_pct` (`dex-device-status-over-time.response.200.result.over_time.disk_usage_pct`; array of object, optional) — Disk usage percentage over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.disk_usage_pct.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.disk_usage_pct.value`; number, required) — Float metric value for the time slot.
        - format: `float`
    - `disk_write_bps` (`dex-device-status-over-time.response.200.result.over_time.disk_write_bps`; array of object, optional) — Disk write throughput in bytes per second over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.disk_write_bps.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.disk_write_bps.value`; integer, required) — Integer metric value for the time slot.
    - `mode` (`dex-device-status-over-time.response.200.result.over_time.mode`; array of object, optional) — WARP mode over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.mode.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.mode.value`; string, required) — String metric value for the time slot.
    - `network_rcvd_bps` (`dex-device-status-over-time.response.200.result.over_time.network_rcvd_bps`; array of object, optional) — Network bytes received per second over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.network_rcvd_bps.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.network_rcvd_bps.value`; integer, required) — Integer metric value for the time slot.
    - `network_sent_bps` (`dex-device-status-over-time.response.200.result.over_time.network_sent_bps`; array of object, optional) — Network bytes sent per second over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.network_sent_bps.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.network_sent_bps.value`; integer, required) — Integer metric value for the time slot.
    - `network_ssid` (`dex-device-status-over-time.response.200.result.over_time.network_ssid`; array of object, optional) — Network SSID over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.network_ssid.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.network_ssid.value`; string, required) — String metric value for the time slot.
    - `ram_available_kb` (`dex-device-status-over-time.response.200.result.over_time.ram_available_kb`; array of object, optional) — Available RAM in kilobytes over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.ram_available_kb.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.ram_available_kb.value`; integer, required) — Integer metric value for the time slot.
    - `ram_used_pct` (`dex-device-status-over-time.response.200.result.over_time.ram_used_pct`; array of object, optional) — RAM usage percentage over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.ram_used_pct.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.ram_used_pct.value`; number, required) — Float metric value for the time slot.
        - format: `float`
    - `rtt` (`dex-device-status-over-time.response.200.result.over_time.rtt`; array of object, optional) — Round-trip time stats over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.rtt.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.rtt.value`; object, required) — Round-trip time statistics for the time slot.
        - `minRttUs` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.minRttUs`; object, optional, nullable) — Minimum round-trip time in microseconds.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.minRttUs.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.minRttUs.upstream`; integer, optional, nullable)
        - `rttUs` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.rttUs`; object, optional, nullable) — Round-trip time in microseconds.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.rttUs.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.rttUs.upstream`; integer, optional, nullable)
        - `rttVarUs` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.rttVarUs`; object, optional, nullable) — Round-trip time variance in microseconds.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.rttVarUs.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.rtt.value.rttVarUs.upstream`; integer, optional, nullable)
    - `status` (`dex-device-status-over-time.response.200.result.over_time.status`; array of object, optional) — Device status over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.status.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.status.value`; string, required) — String metric value for the time slot.
    - `top_cpu_applications` (`dex-device-status-over-time.response.200.result.over_time.top_cpu_applications`; array of object, optional) — Top CPU-consuming applications over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.top_cpu_applications.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.top_cpu_applications.value`; array of object, required) — Top CPU-consuming applications for the time slot.
        - `cpu_pct` (`dex-device-status-over-time.response.200.result.over_time.top_cpu_applications.value.cpu_pct`; number, optional, nullable) — CPU usage percentage, on a scale of 0 to 100.
          - format: `float` · maximum: `100` · minimum: `0`
        - `name` (`dex-device-status-over-time.response.200.result.over_time.top_cpu_applications.value.name`; string, optional, nullable) — Application name.
    - `top_ram_applications` (`dex-device-status-over-time.response.200.result.over_time.top_ram_applications`; array of object, optional) — Top RAM-consuming applications over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.top_ram_applications.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.top_ram_applications.value`; array of object, required) — Top RAM-consuming applications for the time slot.
        - `name` (`dex-device-status-over-time.response.200.result.over_time.top_ram_applications.value.name`; string, optional, nullable) — Application name.
        - `ram_used_pct` (`dex-device-status-over-time.response.200.result.over_time.top_ram_applications.value.ram_used_pct`; number, optional, nullable) — RAM usage percentage, on a scale of 0 to 100.
          - format: `float` · maximum: `100` · minimum: `0`
    - `tunnel_stats` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats`; array of object, optional) — Tunnel stats over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value`; object, required) — WARP tunnel packet and byte counters measured within the stats window for the time slot.
        - `bytesLost` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesLost`; object, optional, nullable) — Number of bytes lost, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesLost.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesLost.upstream`; integer, optional, nullable)
        - `bytesReceived` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesReceived`; object, optional, nullable) — Number of bytes received, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesReceived.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesReceived.upstream`; integer, optional, nullable)
        - `bytesRetransmitted` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesRetransmitted`; object, optional, nullable) — Number of bytes retransmitted, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesRetransmitted.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesRetransmitted.upstream`; integer, optional, nullable)
        - `bytesSent` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesSent`; object, optional, nullable) — Number of bytes sent, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesSent.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.bytesSent.upstream`; integer, optional, nullable)
        - `packetsLost` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsLost`; object, optional, nullable) — Number of packets lost, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsLost.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsLost.upstream`; integer, optional, nullable)
        - `packetsReceived` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsReceived`; object, optional, nullable) — Number of packets received, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsReceived.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsReceived.upstream`; integer, optional, nullable)
        - `packetsRetransmitted` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsRetransmitted`; object, optional, nullable) — Number of packets retransmitted, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsRetransmitted.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsRetransmitted.upstream`; integer, optional, nullable)
        - `packetsSent` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsSent`; object, optional, nullable) — Number of packets sent, split by direction.
          - `downstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsSent.downstream`; integer, optional, nullable)
          - `upstream` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.packetsSent.upstream`; integer, optional, nullable)
        - `statsWindowMs` (`dex-device-status-over-time.response.200.result.over_time.tunnel_stats.value.statsWindowMs`; integer, optional, nullable) — The measurement window duration in milliseconds.
    - `tunnel_type` (`dex-device-status-over-time.response.200.result.over_time.tunnel_type`; array of object, optional) — Tunnel type over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.tunnel_type.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.tunnel_type.value`; string, required) — String metric value for the time slot.
    - `unique_networks` (`dex-device-status-over-time.response.200.result.over_time.unique_networks`; array of object, optional) — Unique network count over time.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.unique_networks.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.unique_networks.value`; integer, required) — Integer metric value for the time slot.
    - `wifi_strength_dbm` (`dex-device-status-over-time.response.200.result.over_time.wifi_strength_dbm`; array of object, optional) — Wi-Fi signal strength over time in dBm.
      - `timestamp` (`dex-device-status-over-time.response.200.result.over_time.wifi_strength_dbm.timestamp`; string, required) — Timestamp of the time slot.
        - example: `"2023-07-16 15:00:00+00"`
      - `value` (`dex-device-status-over-time.response.200.result.over_time.wifi_strength_dbm.value`; integer, required) — Integer metric value for the time slot.
  - `top_networks` (`dex-device-status-over-time.response.200.result.top_networks`; array of object, required) — Top networks observed for the device.
    - `count` (`dex-device-status-over-time.response.200.result.top_networks.count`; integer, required) — Number of observations.
    - `name` (`dex-device-status-over-time.response.200.result.top_networks.name`; string, required) — Network name.

### 4XX

Device status over time failure response.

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

- `errors` (`dex-device-status-over-time.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-device-status-over-time.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-device-status-over-time.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-device-status-over-time.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/devices/over-time/methods/get/index.md
