---
title: "Get latest Snapshots"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get latest Snapshots

Path: API Reference › Connector Telemetry Snapshots Latest

`GET /accounts/{account_id}/magic/connectors/{connector_id}/telemetry/snapshots/latest`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/connectors/{connector_id}/telemetry/snapshots/latest`

Gets latest Magic WAN Connector Telemetry Snapshots

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`mconn-connector-telemetry-snapshots-latest-get.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `connector_id` (`mconn-connector-telemetry-snapshots-latest-get.path.connector_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/connectors/$CONNECTOR_ID/telemetry/snapshots/latest \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const latests = await client.magicTransit.connectors.snapshots.latest.list('connector_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(latests.count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
latests = client.magic_transit.connectors.snapshots.latest.list(
    connector_id="connector_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(latests.count)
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
  latests, err := client.MagicTransit.Connectors.Snapshots.Latest.List(
    context.TODO(),
    "connector_id",
    magic_transit.ConnectorSnapshotLatestListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", latests.Count)
}

```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "count": 0,
    "items": [
      {
        "bonds": [
          {
            "name": "string",
            "status": "string"
          }
        ],
        "count_reclaim_failures": 0,
        "count_reclaimed_paths": 0,
        "count_record_failed": 0,
        "count_transmit_failures": 0,
        "cpu_count": 0,
        "cpu_pressure_10s": 0,
        "cpu_pressure_300s": 0,
        "cpu_pressure_60s": 0,
        "cpu_pressure_total_us": 0,
        "cpu_time_guest_ms": 0,
        "cpu_time_guest_nice_ms": 0,
        "cpu_time_idle_ms": 0,
        "cpu_time_iowait_ms": 0,
        "cpu_time_irq_ms": 0,
        "cpu_time_nice_ms": 0,
        "cpu_time_softirq_ms": 0,
        "cpu_time_steal_ms": 0,
        "cpu_time_system_ms": 0,
        "cpu_time_user_ms": 0,
        "delta": 0,
        "dhcp_leases": [
          {
            "client_id": "string",
            "expiry_time": 0,
            "hostname": "string",
            "interface_name": "string",
            "ip_address": "string",
            "mac_address": "string"
          }
        ],
        "disks": [
          {
            "discards": 0,
            "discards_merged": 0,
            "flushes": 0,
            "in_progress": 0,
            "major": 0,
            "merged": 0,
            "minor": 0,
            "name": "string",
            "reads": 0,
            "sectors_discarded": 0,
            "sectors_read": 0,
            "sectors_written": 0,
            "time_discarding_ms": 0,
            "time_flushing_ms": 0,
            "time_in_progress_ms": 0,
            "time_reading_ms": 0,
            "time_writing_ms": 0,
            "weighted_time_in_progress_ms": 0,
            "writes": 0,
            "writes_merged": 0
          }
        ],
        "epsilon": 0,
        "ha_state": "string",
        "ha_value": 0,
        "interfaces": [
          {
            "health_reason": "string",
            "health_score": 0,
            "ip_addresses": [
              {}
            ],
            "name": "string",
            "operstate": "string",
            "speed": 0
          }
        ],
        "io_pressure_full_10s": 0,
        "io_pressure_full_300s": 0,
        "io_pressure_full_60s": 0,
        "io_pressure_full_total_us": 0,
        "io_pressure_some_10s": 0,
        "io_pressure_some_300s": 0,
        "io_pressure_some_60s": 0,
        "io_pressure_some_total_us": 0,
        "kernel_btime": 0,
        "kernel_ctxt": 0,
        "kernel_processes": 0,
        "kernel_processes_blocked": 0,
        "kernel_processes_running": 0,
        "load_average_15m": 0,
        "load_average_1m": 0,
        "load_average_5m": 0,
        "load_average_cur": 0,
        "load_average_max": 0,
        "memory_active_bytes": 0,
        "memory_anon_hugepages_bytes": 0,
        "memory_anon_pages_bytes": 0,
        "memory_available_bytes": 0,
        "memory_bounce_bytes": 0,
        "memory_buffers_bytes": 0,
        "memory_cached_bytes": 0,
        "memory_cma_free_bytes": 0,
        "memory_cma_total_bytes": 0,
        "memory_commit_limit_bytes": 0,
        "memory_committed_as_bytes": 0,
        "memory_dirty_bytes": 0,
        "memory_free_bytes": 0,
        "memory_high_free_bytes": 0,
        "memory_high_total_bytes": 0,
        "memory_hugepages_free": 0,
        "memory_hugepages_rsvd": 0,
        "memory_hugepages_surp": 0,
        "memory_hugepages_total": 0,
        "memory_hugepagesize_bytes": 0,
        "memory_inactive_bytes": 0,
        "memory_k_reclaimable_bytes": 0,
        "memory_kernel_stack_bytes": 0,
        "memory_low_free_bytes": 0,
        "memory_low_total_bytes": 0,
        "memory_mapped_bytes": 0,
        "memory_page_tables_bytes": 0,
        "memory_per_cpu_bytes": 0,
        "memory_pressure_full_10s": 0,
        "memory_pressure_full_300s": 0,
        "memory_pressure_full_60s": 0,
        "memory_pressure_full_total_us": 0,
        "memory_pressure_some_10s": 0,
        "memory_pressure_some_300s": 0,
        "memory_pressure_some_60s": 0,
        "memory_pressure_some_total_us": 0,
        "memory_s_reclaimable_bytes": 0,
        "memory_s_unreclaim_bytes": 0,
        "memory_secondary_page_tables_bytes": 0,
        "memory_shmem_bytes": 0,
        "memory_shmem_hugepages_bytes": 0,
        "memory_shmem_pmd_mapped_bytes": 0,
        "memory_slab_bytes": 0,
        "memory_swap_cached_bytes": 0,
        "memory_swap_free_bytes": 0,
        "memory_swap_total_bytes": 0,
        "memory_total_bytes": 0,
        "memory_vmalloc_chunk_bytes": 0,
        "memory_vmalloc_total_bytes": 0,
        "memory_vmalloc_used_bytes": 0,
        "memory_writeback_bytes": 0,
        "memory_writeback_tmp_bytes": 0,
        "memory_z_swap_bytes": 0,
        "memory_z_swapped_bytes": 0,
        "mounts": [
          {
            "available_bytes": 0,
            "available_inodes": 0,
            "file_system": "string",
            "is_read_only": true,
            "is_removable": true,
            "kind": "string",
            "mount_point": "string",
            "name": "string",
            "total_bytes": 0,
            "total_inodes": 0
          }
        ],
        "netdevs": [
          {
            "name": "string",
            "recv_bytes": 0,
            "recv_compressed": 0,
            "recv_drop": 0,
            "recv_errs": 0,
            "recv_fifo": 0,
            "recv_frame": 0,
            "recv_multicast": 0,
            "recv_packets": 0,
            "sent_bytes": 0,
            "sent_carrier": 0,
            "sent_colls": 0,
            "sent_compressed": 0,
            "sent_drop": 0,
            "sent_errs": 0,
            "sent_fifo": 0,
            "sent_packets": 0
          }
        ],
        "platform": "string",
        "qdiscs": [
          {
            "backlog": 0,
            "bytes": 0,
            "cake_stats": {
              "avg_hdr_offset": 0,
              "capacity_estimate": 0,
              "max_adj_size": 0,
              "max_network_size": 0,
              "memory_limit": 0,
              "memory_used": 0,
              "min_adj_size": 0,
              "min_network_size": 0,
              "options": {},
              "tins": [
                {}
              ]
            },
            "dev": "string",
            "drops": 0,
            "handle": "string",
            "kind": "string",
            "overlimits": 0,
            "packets": 0,
            "parent": "string",
            "qlen": 0,
            "requeues": 0,
            "root": true
          }
        ],
        "routes": [
          {
            "destination": "string",
            "gateway": "string",
            "interface_name": "string",
            "kind": "string",
            "metric": 0,
            "weight": 0
          }
        ],
        "site_id": "string",
        "snmp_icmp_in_addr_mask_reps": 0,
        "snmp_icmp_in_addr_masks": 0,
        "snmp_icmp_in_csum_errors": 0,
        "snmp_icmp_in_dest_unreachs": 0,
        "snmp_icmp_in_echo_reps": 0,
        "snmp_icmp_in_echos": 0,
        "snmp_icmp_in_errors": 0,
        "snmp_icmp_in_msgs": 0,
        "snmp_icmp_in_parm_probs": 0,
        "snmp_icmp_in_redirects": 0,
        "snmp_icmp_in_src_quenchs": 0,
        "snmp_icmp_in_time_excds": 0,
        "snmp_icmp_in_timestamp_reps": 0,
        "snmp_icmp_in_timestamps": 0,
        "snmp_icmp_out_addr_mask_reps": 0,
        "snmp_icmp_out_addr_masks": 0,
        "snmp_icmp_out_dest_unreachs": 0,
        "snmp_icmp_out_echo_reps": 0,
        "snmp_icmp_out_echos": 0,
        "snmp_icmp_out_errors": 0,
        "snmp_icmp_out_msgs": 0,
        "snmp_icmp_out_parm_probs": 0,
        "snmp_icmp_out_redirects": 0,
        "snmp_icmp_out_src_quenchs": 0,
        "snmp_icmp_out_time_excds": 0,
        "snmp_icmp_out_timestamp_reps": 0,
        "snmp_icmp_out_timestamps": 0,
        "snmp_ip_default_ttl": 0,
        "snmp_ip_forw_datagrams": 0,
        "snmp_ip_forwarding_enabled": true,
        "snmp_ip_frag_creates": 0,
        "snmp_ip_frag_fails": 0,
        "snmp_ip_frag_oks": 0,
        "snmp_ip_in_addr_errors": 0,
        "snmp_ip_in_delivers": 0,
        "snmp_ip_in_discards": 0,
        "snmp_ip_in_hdr_errors": 0,
        "snmp_ip_in_receives": 0,
        "snmp_ip_in_unknown_protos": 0,
        "snmp_ip_out_discards": 0,
        "snmp_ip_out_no_routes": 0,
        "snmp_ip_out_requests": 0,
        "snmp_ip_reasm_fails": 0,
        "snmp_ip_reasm_oks": 0,
        "snmp_ip_reasm_reqds": 0,
        "snmp_ip_reasm_timeout": 0,
        "snmp_tcp_active_opens": 0,
        "snmp_tcp_attempt_fails": 0,
        "snmp_tcp_curr_estab": 0,
        "snmp_tcp_estab_resets": 0,
        "snmp_tcp_in_csum_errors": 0,
        "snmp_tcp_in_errs": 0,
        "snmp_tcp_in_segs": 0,
        "snmp_tcp_max_conn": 0,
        "snmp_tcp_out_rsts": 0,
        "snmp_tcp_out_segs": 0,
        "snmp_tcp_passive_opens": 0,
        "snmp_tcp_retrans_segs": 0,
        "snmp_tcp_rto_max": 0,
        "snmp_tcp_rto_min": 0,
        "snmp_udp_in_datagrams": 0,
        "snmp_udp_in_errors": 0,
        "snmp_udp_no_ports": 0,
        "snmp_udp_out_datagrams": 0,
        "system_boot_time_s": 0,
        "t": 0,
        "thermals": [
          {
            "critical_celcius": 0,
            "current_celcius": 0,
            "label": "string",
            "max_celcius": 0
          }
        ],
        "tunnels": [
          {
            "health_state": "string",
            "health_value": 0,
            "interface_name": "string",
            "jitter_ms": 0,
            "latency_ms": 0,
            "natd_result": "string",
            "natd_state": 0,
            "natd_target": "string",
            "probed_mtu": 0,
            "recent_healthy_pings": 0,
            "recent_unhealthy_pings": 0,
            "tunnel_id": "string"
          }
        ],
        "uptime_idle_ms": 0,
        "uptime_total_ms": 0,
        "v": "string"
      }
    ]
  }
}
```

- `success` (`mconn-connector-telemetry-snapshots-latest-get.response.200.success`; boolean, required)
- `result` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result`; object, required)
  - `count` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.count`; number, required)
  - `items` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items`; array of object, required)
    - `count_reclaim_failures` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.count_reclaim_failures`; number, required) — Count of failures to reclaim space
    - `count_reclaimed_paths` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.count_reclaimed_paths`; number, required) — Count of reclaimed paths
    - `count_record_failed` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.count_record_failed`; number, required) — Count of failed snapshot recordings
    - `count_transmit_failures` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.count_transmit_failures`; number, required) — Count of failed snapshot transmissions
    - `t` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.t`; number, required) — Time the Snapshot was recorded (seconds since the Unix epoch)
    - `v` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.v`; string, required) — Version
    - `bonds` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.bonds`; array of object, optional)
      - `name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.bonds.name`; string, required) — Name of the network interface
      - `status` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.bonds.status`; string, required) — Current status of the network interface
    - `cpu_count` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_count`; number, optional) — Count of processors/cores
    - `cpu_pressure_10s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_pressure_10s`; number, optional) — Percentage of time over a 10 second window that tasks were stalled
    - `cpu_pressure_300s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_pressure_300s`; number, optional) — Percentage of time over a 5 minute window that tasks were stalled
    - `cpu_pressure_60s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_pressure_60s`; number, optional) — Percentage of time over a 1 minute window that tasks were stalled
    - `cpu_pressure_total_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_pressure_total_us`; number, optional) — Total stall time (microseconds)
    - `cpu_time_guest_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_guest_ms`; number, optional) — Time spent running a virtual CPU or guest OS (milliseconds)
    - `cpu_time_guest_nice_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_guest_nice_ms`; number, optional) — Time spent running a niced guest (milliseconds)
    - `cpu_time_idle_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_idle_ms`; number, optional) — Time spent in idle state (milliseconds)
    - `cpu_time_iowait_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_iowait_ms`; number, optional) — Time spent wait for I/O to complete (milliseconds)
    - `cpu_time_irq_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_irq_ms`; number, optional) — Time spent servicing interrupts (milliseconds)
    - `cpu_time_nice_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_nice_ms`; number, optional) — Time spent in low-priority user mode (milliseconds)
    - `cpu_time_softirq_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_softirq_ms`; number, optional) — Time spent servicing softirqs (milliseconds)
    - `cpu_time_steal_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_steal_ms`; number, optional) — Time stolen (milliseconds)
    - `cpu_time_system_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_system_ms`; number, optional) — Time spent in system mode (milliseconds)
    - `cpu_time_user_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.cpu_time_user_ms`; number, optional) — Time spent in user mode (milliseconds)
    - `delta` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.delta`; number, optional) — Number of network operations applied during state transition
    - `dhcp_leases` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.dhcp_leases`; array of object, optional)
      - `client_id` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.dhcp_leases.client_id`; string, required) — Client ID of the device the IP Address was leased to
      - `expiry_time` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.dhcp_leases.expiry_time`; number, required) — Expiry time of the DHCP lease (seconds since the Unix epoch)
      - `hostname` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.dhcp_leases.hostname`; string, required) — Hostname of the device the IP Address was leased to
      - `interface_name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.dhcp_leases.interface_name`; string, required) — Name of the network interface
      - `ip_address` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.dhcp_leases.ip_address`; string, required) — IP Address that was leased
      - `mac_address` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.dhcp_leases.mac_address`; string, required) — MAC Address of the device the IP Address was leased to
    - `disks` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks`; array of object, optional)
      - `in_progress` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.in_progress`; number, required) — I/Os currently in progress
      - `major` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.major`; number, required) — Device major number
      - `merged` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.merged`; number, required) — Reads merged
      - `minor` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.minor`; number, required) — Device minor number
      - `name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.name`; string, required) — Device name
      - `reads` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.reads`; number, required) — Reads completed successfully
      - `sectors_read` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.sectors_read`; number, required) — Sectors read successfully
      - `sectors_written` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.sectors_written`; number, required) — Sectors written successfully
      - `time_in_progress_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.time_in_progress_ms`; number, required) — Time spent doing I/Os (milliseconds)
      - `time_reading_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.time_reading_ms`; number, required) — Time spent reading (milliseconds)
      - `time_writing_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.time_writing_ms`; number, required) — Time spent writing (milliseconds)
      - `weighted_time_in_progress_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.weighted_time_in_progress_ms`; number, required) — Weighted time spent doing I/Os (milliseconds)
      - `writes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.writes`; number, required) — Writes completed
      - `writes_merged` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.writes_merged`; number, required) — Writes merged
      - `discards` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.discards`; number, optional) — Discards completed successfully
      - `discards_merged` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.discards_merged`; number, optional) — Discards merged
      - `flushes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.flushes`; number, optional) — Flushes completed successfully
      - `sectors_discarded` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.sectors_discarded`; number, optional) — Sectors discarded
      - `time_discarding_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.time_discarding_ms`; number, optional) — Time spent discarding (milliseconds)
      - `time_flushing_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.disks.time_flushing_ms`; number, optional) — Time spent flushing (milliseconds)
    - `epsilon` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.epsilon`; number, optional) — Simulated number of network operations applied during state transition
    - `ha_state` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.ha_state`; string, optional) — Name of high availability state
    - `ha_value` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.ha_value`; number, optional) — Numeric value associated with high availability state (0 = disabled, 1 = active, 2 = standby, 3 = stopped, 4 = fault)
    - `interfaces` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces`; array of object, optional)
      - `name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.name`; string, required) — Name of the network interface
      - `operstate` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.operstate`; string, required) — UP/DOWN state of the network interface
      - `health_reason` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.health_reason`; string, optional) — Comma-separated list of reasons for health score
      - `health_score` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.health_score`; number, optional) — Aggregate health score (0-100)
      - `ip_addresses` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.ip_addresses`; array of object, optional)
        - `interface_name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.ip_addresses.interface_name`; string, required) — Name of the network interface
        - `ip_address` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.ip_addresses.ip_address`; string, required) — IP address of the network interface
      - `speed` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.interfaces.speed`; number, optional) — Speed of the network interface (bits per second)
    - `io_pressure_full_10s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_full_10s`; number, optional) — Percentage of time over a 10 second window that all tasks were stalled
    - `io_pressure_full_300s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_full_300s`; number, optional) — Percentage of time over a 5 minute window that all tasks were stalled
    - `io_pressure_full_60s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_full_60s`; number, optional) — Percentage of time over a 1 minute window that all tasks were stalled
    - `io_pressure_full_total_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_full_total_us`; number, optional) — Total stall time (microseconds)
    - `io_pressure_some_10s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_some_10s`; number, optional) — Percentage of time over a 10 second window that some tasks were stalled
    - `io_pressure_some_300s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_some_300s`; number, optional) — Percentage of time over a 3 minute window that some tasks were stalled
    - `io_pressure_some_60s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_some_60s`; number, optional) — Percentage of time over a 1 minute window that some tasks were stalled
    - `io_pressure_some_total_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.io_pressure_some_total_us`; number, optional) — Total stall time (microseconds)
    - `kernel_btime` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.kernel_btime`; number, optional) — Boot time (seconds since Unix epoch)
    - `kernel_ctxt` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.kernel_ctxt`; number, optional) — Number of context switches that the system underwent
    - `kernel_processes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.kernel_processes`; number, optional) — Number of forks since boot
    - `kernel_processes_blocked` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.kernel_processes_blocked`; number, optional) — Number of processes blocked waiting for I/O
    - `kernel_processes_running` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.kernel_processes_running`; number, optional) — Number of processes in runnable state
    - `load_average_15m` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.load_average_15m`; number, optional) — The fifteen-minute load average
    - `load_average_1m` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.load_average_1m`; number, optional) — The one-minute load average
    - `load_average_5m` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.load_average_5m`; number, optional) — The five-minute load average
    - `load_average_cur` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.load_average_cur`; number, optional) — Number of currently runnable kernel scheduling entities
    - `load_average_max` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.load_average_max`; number, optional) — Number of kernel scheduling entities that currently exist on the system
    - `memory_active_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_active_bytes`; number, optional) — Memory that has been used more recently
    - `memory_anon_hugepages_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_anon_hugepages_bytes`; number, optional) — Non-file backed huge pages mapped into user-space page tables
    - `memory_anon_pages_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_anon_pages_bytes`; number, optional) — Non-file backed pages mapped into user-space page tables
    - `memory_available_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_available_bytes`; number, optional) — Estimate of how much memory is available for starting new applications
    - `memory_bounce_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_bounce_bytes`; number, optional) — Memory used for block device bounce buffers
    - `memory_buffers_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_buffers_bytes`; number, optional) — Relatively temporary storage for raw disk blocks
    - `memory_cached_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_cached_bytes`; number, optional) — In-memory cache for files read from the disk
    - `memory_cma_free_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_cma_free_bytes`; number, optional) — Free CMA (Contiguous Memory Allocator) pages
    - `memory_cma_total_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_cma_total_bytes`; number, optional) — Total CMA (Contiguous Memory Allocator) pages
    - `memory_commit_limit_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_commit_limit_bytes`; number, optional) — Total amount of memory currently available to be allocated on the system
    - `memory_committed_as_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_committed_as_bytes`; number, optional) — Amount of memory presently allocated on the system
    - `memory_dirty_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_dirty_bytes`; number, optional) — Memory which is waiting to get written back to the disk
    - `memory_free_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_free_bytes`; number, optional) — The sum of LowFree and HighFree
    - `memory_high_free_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_high_free_bytes`; number, optional) — Amount of free highmem
    - `memory_high_total_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_high_total_bytes`; number, optional) — Total amount of highmem
    - `memory_hugepages_free` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_hugepages_free`; number, optional) — The number of huge pages in the pool that are not yet allocated
    - `memory_hugepages_rsvd` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_hugepages_rsvd`; number, optional) — Number of huge pages for which a commitment has been made, but no allocation has yet been made
    - `memory_hugepages_surp` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_hugepages_surp`; number, optional) — Number of huge pages in the pool above the threshold
    - `memory_hugepages_total` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_hugepages_total`; number, optional) — The size of the pool of huge pages
    - `memory_hugepagesize_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_hugepagesize_bytes`; number, optional) — The size of huge pages
    - `memory_inactive_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_inactive_bytes`; number, optional) — Memory which has been less recently used
    - `memory_k_reclaimable_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_k_reclaimable_bytes`; number, optional) — Kernel allocations that the kernel will attempt to reclaim under memory pressure
    - `memory_kernel_stack_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_kernel_stack_bytes`; number, optional) — Amount of memory allocated to kernel stacks
    - `memory_low_free_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_low_free_bytes`; number, optional) — Amount of free lowmem
    - `memory_low_total_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_low_total_bytes`; number, optional) — Total amount of lowmem
    - `memory_mapped_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_mapped_bytes`; number, optional) — Files which have been mapped into memory
    - `memory_page_tables_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_page_tables_bytes`; number, optional) — Amount of memory dedicated to the lowest level of page tables
    - `memory_per_cpu_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_per_cpu_bytes`; number, optional) — Memory allocated to the per-cpu alloctor used to back per-cpu allocations
    - `memory_pressure_full_10s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_full_10s`; number, optional) — Percentage of time over a 10 second window that all tasks were stalled
    - `memory_pressure_full_300s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_full_300s`; number, optional) — Percentage of time over a 5 minute window that all tasks were stalled
    - `memory_pressure_full_60s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_full_60s`; number, optional) — Percentage of time over a 1 minute window that all tasks were stalled
    - `memory_pressure_full_total_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_full_total_us`; number, optional) — Total stall time (microseconds)
    - `memory_pressure_some_10s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_some_10s`; number, optional) — Percentage of time over a 10 second window that some tasks were stalled
    - `memory_pressure_some_300s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_some_300s`; number, optional) — Percentage of time over a 5 minute window that some tasks were stalled
    - `memory_pressure_some_60s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_some_60s`; number, optional) — Percentage of time over a 1 minute window that some tasks were stalled
    - `memory_pressure_some_total_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_pressure_some_total_us`; number, optional) — Total stall time (microseconds)
    - `memory_s_reclaimable_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_s_reclaimable_bytes`; number, optional) — Part of slab that can be reclaimed on memory pressure
    - `memory_s_unreclaim_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_s_unreclaim_bytes`; number, optional) — Part of slab that cannot be reclaimed on memory pressure
    - `memory_secondary_page_tables_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_secondary_page_tables_bytes`; number, optional) — Amount of memory dedicated to the lowest level of page tables
    - `memory_shmem_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_shmem_bytes`; number, optional) — Amount of memory consumed by tmpfs
    - `memory_shmem_hugepages_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_shmem_hugepages_bytes`; number, optional) — Memory used by shmem and tmpfs, allocated with huge pages
    - `memory_shmem_pmd_mapped_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_shmem_pmd_mapped_bytes`; number, optional) — Shared memory mapped into user space with huge pages
    - `memory_slab_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_slab_bytes`; number, optional) — In-kernel data structures cache
    - `memory_swap_cached_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_swap_cached_bytes`; number, optional) — Memory swapped out and back in while still in swap file
    - `memory_swap_free_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_swap_free_bytes`; number, optional) — Amount of swap space that is currently unused
    - `memory_swap_total_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_swap_total_bytes`; number, optional) — Total amount of swap space available
    - `memory_total_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_total_bytes`; number, optional) — Total usable RAM
    - `memory_vmalloc_chunk_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_vmalloc_chunk_bytes`; number, optional) — Largest contiguous block of vmalloc area which is free
    - `memory_vmalloc_total_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_vmalloc_total_bytes`; number, optional) — Total size of vmalloc memory area
    - `memory_vmalloc_used_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_vmalloc_used_bytes`; number, optional) — Amount of vmalloc area which is used
    - `memory_writeback_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_writeback_bytes`; number, optional) — Memory which is actively being written back to the disk
    - `memory_writeback_tmp_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_writeback_tmp_bytes`; number, optional) — Memory used by FUSE for temporary writeback buffers
    - `memory_z_swap_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_z_swap_bytes`; number, optional) — Memory consumed by the zswap backend, compressed
    - `memory_z_swapped_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.memory_z_swapped_bytes`; number, optional) — Amount of anonymous memory stored in zswap, uncompressed
    - `mounts` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts`; array of object, optional)
      - `file_system` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.file_system`; string, required) — File system on disk (EXT4, NTFS, etc.)
      - `kind` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.kind`; string, required) — Kind of disk (HDD, SSD, etc.)
      - `mount_point` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.mount_point`; string, required) — Path where disk is mounted
      - `name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.name`; string, required) — Name of the disk mount
      - `available_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.available_bytes`; number, optional) — Available disk size (bytes)
      - `available_inodes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.available_inodes`; number, optional) — Available inodes on filesystem
      - `is_read_only` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.is_read_only`; boolean, optional) — Determines whether the disk is read-only
      - `is_removable` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.is_removable`; boolean, optional) — Determines whether the disk is removable
      - `total_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.total_bytes`; number, optional) — Total disk size (bytes)
      - `total_inodes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.mounts.total_inodes`; number, optional) — Total inodes on filesystem
    - `netdevs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs`; array of object, optional)
      - `name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.name`; string, required) — Name of the network device
      - `recv_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_bytes`; number, required) — Total bytes received
      - `recv_compressed` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_compressed`; number, required) — Compressed packets received
      - `recv_drop` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_drop`; number, required) — Packets dropped
      - `recv_errs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_errs`; number, required) — Bad packets received
      - `recv_fifo` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_fifo`; number, required) — FIFO overruns
      - `recv_frame` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_frame`; number, required) — Frame alignment errors
      - `recv_multicast` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_multicast`; number, required) — Multicast packets received
      - `recv_packets` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.recv_packets`; number, required) — Total packets received
      - `sent_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_bytes`; number, required) — Total bytes transmitted
      - `sent_carrier` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_carrier`; number, required) — Number of packets not sent due to carrier errors
      - `sent_colls` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_colls`; number, required) — Number of collisions
      - `sent_compressed` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_compressed`; number, required) — Number of compressed packets transmitted
      - `sent_drop` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_drop`; number, required) — Number of packets dropped during transmission
      - `sent_errs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_errs`; number, required) — Number of transmission errors
      - `sent_fifo` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_fifo`; number, required) — FIFO overruns
      - `sent_packets` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.netdevs.sent_packets`; number, required) — Total packets transmitted
    - `platform` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.platform`; string, optional) — Platform identifier
    - `qdiscs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs`; array of object, optional)
      - `backlog` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.backlog`; number, required) — Bytes currently queued
      - `bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.bytes`; number, required) — Total bytes sent
      - `dev` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.dev`; string, required) — Interface the qdisc is attached to
      - `drops` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.drops`; number, required) — Total packets dropped
      - `handle` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.handle`; string, required) — Qdisc handle
      - `kind` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.kind`; string, required) — Kind of qdisc
      - `overlimits` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.overlimits`; number, required) — Total times the qdisc was over its limit
      - `packets` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.packets`; number, required) — Total packets sent
      - `qlen` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.qlen`; number, required) — Packets currently queued
      - `requeues` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.requeues`; number, required) — Total packets requeued
      - `cake_stats` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats`; object, optional) — Snapshot Qdisc CAKE
        - `avg_hdr_offset` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.avg_hdr_offset`; number, required) — Average offset of the network header within packets (bytes)
        - `capacity_estimate` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.capacity_estimate`; number, required) — Estimated link capacity (bytes per second)
        - `max_adj_size` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.max_adj_size`; number, required) — Largest overhead-adjusted packet seen (bytes)
        - `max_network_size` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.max_network_size`; number, required) — Largest network-layer packet seen (bytes)
        - `memory_limit` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.memory_limit`; number, required) — Memory limit for queued packets (bytes)
        - `memory_used` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.memory_used`; number, required) — Peak memory used by queued packets (bytes)
        - `min_adj_size` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.min_adj_size`; number, required) — Smallest overhead-adjusted packet seen (bytes, 65535 until the first packet after creation or an overhead change)
        - `min_network_size` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.min_network_size`; number, required) — Smallest network-layer packet seen (bytes, 65535 until the first packet after creation or an overhead change)
        - `options` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options`; object, required) — Snapshot Qdisc CAKE Options
          - `ack_filter` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.ack_filter`; string, required) — ACK filter mode
          - `bandwidth` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.bandwidth`; number, required) — Shaped rate (bytes per second, 0 when unlimited)
          - `diffserv` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.diffserv`; string, required) — Diffserv mode
          - `flowmode` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.flowmode`; string, required) — Flow isolation mode
          - `fwmark` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.fwmark`; string, required) — Firewall mark mask used to select a tin
          - `ingress` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.ingress`; boolean, required) — Set when shaping in ingress mode
          - `nat` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.nat`; boolean, required) — Set when flow isolation uses post-NAT addresses
          - `overhead` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.overhead`; number, required) — Per-packet overhead compensation (bytes)
          - `raw` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.raw`; boolean, required) — Set when no overhead compensation is applied
          - `rtt` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.rtt`; number, required) — Expected round-trip time (microseconds)
          - `split_gso` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.split_gso`; boolean, required) — Set when GSO super-packets are split
          - `wash` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.wash`; boolean, required) — Set when DSCP markings are cleared on egress
          - `atm` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.atm`; string, optional) — ATM cell compensation mode (absent when raw without ATM or PTM compensation)
          - `autorate` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.autorate`; string, optional) — Automatic rate estimation mode (absent when disabled)
          - `memlimit` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.memlimit`; number, optional) — Configured memory limit for queued packets (bytes, absent when unset)
          - `mpu` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.options.mpu`; number, optional) — Minimum packet size (bytes, absent when unset)
        - `tins` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins`; array of object, required)
          - `ack_drops` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.ack_drops`; number, required) — Total ACKs dropped by the ACK filter
          - `avg_delay_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.avg_delay_us`; number, required) — Average queueing delay (microseconds)
          - `backlog_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.backlog_bytes`; number, required) — Bytes currently queued
          - `base_delay_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.base_delay_us`; number, required) — Minimum queueing delay (microseconds)
          - `bulk_flows` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.bulk_flows`; number, required) — Current number of bulk flows
          - `drops` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.drops`; number, required) — Total packets dropped
          - `ecn_mark` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.ecn_mark`; number, required) — Total packets marked with ECN Congestion Experienced
          - `flow_quantum` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.flow_quantum`; number, required) — Bytes each flow may send per scheduling round
          - `interval_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.interval_us`; number, required) — AQM interval (microseconds)
          - `max_pkt_len` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.max_pkt_len`; number, required) — Largest packet seen (bytes)
          - `peak_delay_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.peak_delay_us`; number, required) — Peak queueing delay (microseconds)
          - `sent_bytes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.sent_bytes`; number, required) — Total bytes sent
          - `sent_packets` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.sent_packets`; number, required) — Total packets sent
          - `sparse_flows` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.sparse_flows`; number, required) — Current number of sparse flows
          - `target_us` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.target_us`; number, required) — Target queueing delay (microseconds)
          - `threshold_rate` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.threshold_rate`; number, required) — Rate above which the tin yields to lower-priority tins (bytes per second)
          - `unresponsive_flows` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.unresponsive_flows`; number, required) — Current number of unresponsive flows
          - `way_collisions` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.way_collisions`; number, required) — Total flow hash collisions
          - `way_indirect_hits` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.way_indirect_hits`; number, required) — Total flow hash lookups resolved by set-associative probing
          - `way_misses` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.cake_stats.tins.way_misses`; number, required) — Total flow hash lookups that allocated a new queue
      - `parent` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.parent`; string, optional) — Parent class handle (absent when root)
      - `root` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.qdiscs.root`; boolean, optional) — Set when attached at the root of the interface
    - `routes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.routes`; array of object, optional)
      - `destination` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.routes.destination`; string, required) — Route destination as default or an IPv4 CIDR
      - `interface_name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.routes.interface_name`; string, required) — Interface used by the next hop
      - `kind` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.routes.kind`; string, required) — Routing decision type: tunnel, breakout, or lan
      - `metric` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.routes.metric`; number, required) — Route metric; lower metrics are preferred
      - `gateway` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.routes.gateway`; string, optional) — Gateway address for the next hop
      - `weight` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.routes.weight`; number, optional) — Relative weight within an equal-cost route
    - `site_id` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.site_id`; string, optional) — Site identifier
    - `snmp_icmp_in_addr_mask_reps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_addr_mask_reps`; number, optional) — Number of ICMP Address Mask Reply messages received
    - `snmp_icmp_in_addr_masks` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_addr_masks`; number, optional) — Number of ICMP Address Mask Request messages received
    - `snmp_icmp_in_csum_errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_csum_errors`; number, optional) — Number of ICMP messages received with bad checksums
    - `snmp_icmp_in_dest_unreachs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_dest_unreachs`; number, optional) — Number of ICMP Destination Unreachable messages received
    - `snmp_icmp_in_echo_reps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_echo_reps`; number, optional) — Number of ICMP Echo Reply messages received
    - `snmp_icmp_in_echos` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_echos`; number, optional) — Number of ICMP Echo (request) messages received
    - `snmp_icmp_in_errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_errors`; number, optional) — Number of ICMP messages received with ICMP-specific errors
    - `snmp_icmp_in_msgs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_msgs`; number, optional) — Number of ICMP messages received
    - `snmp_icmp_in_parm_probs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_parm_probs`; number, optional) — Number of ICMP Parameter Problem messages received
    - `snmp_icmp_in_redirects` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_redirects`; number, optional) — Number of ICMP Redirect messages received
    - `snmp_icmp_in_src_quenchs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_src_quenchs`; number, optional) — Number of ICMP Source Quench messages received
    - `snmp_icmp_in_time_excds` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_time_excds`; number, optional) — Number of ICMP Time Exceeded messages received
    - `snmp_icmp_in_timestamp_reps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_timestamp_reps`; number, optional) — Number of ICMP Address Mask Request messages received
    - `snmp_icmp_in_timestamps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_in_timestamps`; number, optional) — Number of ICMP Timestamp (request) messages received
    - `snmp_icmp_out_addr_mask_reps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_addr_mask_reps`; number, optional) — Number of ICMP Address Mask Reply messages sent
    - `snmp_icmp_out_addr_masks` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_addr_masks`; number, optional) — Number of ICMP Address Mask Request messages sent
    - `snmp_icmp_out_dest_unreachs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_dest_unreachs`; number, optional) — Number of ICMP Destination Unreachable messages sent
    - `snmp_icmp_out_echo_reps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_echo_reps`; number, optional) — Number of ICMP Echo Reply messages sent
    - `snmp_icmp_out_echos` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_echos`; number, optional) — Number of ICMP Echo (request) messages sent
    - `snmp_icmp_out_errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_errors`; number, optional) — Number of ICMP messages which this entity did not send due to ICMP-specific errors
    - `snmp_icmp_out_msgs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_msgs`; number, optional) — Number of ICMP messages attempted to send
    - `snmp_icmp_out_parm_probs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_parm_probs`; number, optional) — Number of ICMP Parameter Problem messages sent
    - `snmp_icmp_out_redirects` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_redirects`; number, optional) — Number of ICMP Redirect messages sent
    - `snmp_icmp_out_src_quenchs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_src_quenchs`; number, optional) — Number of ICMP Source Quench messages sent
    - `snmp_icmp_out_time_excds` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_time_excds`; number, optional) — Number of ICMP Time Exceeded messages sent
    - `snmp_icmp_out_timestamp_reps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_timestamp_reps`; number, optional) — Number of ICMP Timestamp Reply messages sent
    - `snmp_icmp_out_timestamps` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_icmp_out_timestamps`; number, optional) — Number of ICMP Timestamp (request) messages sent
    - `snmp_ip_default_ttl` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_default_ttl`; number, optional) — Default value of the Time-To-Live field of the IP header
    - `snmp_ip_forw_datagrams` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_forw_datagrams`; number, optional) — Number of datagrams forwarded to their final destination
    - `snmp_ip_forwarding_enabled` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_forwarding_enabled`; boolean, optional) — Set when acting as an IP gateway
    - `snmp_ip_frag_creates` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_frag_creates`; number, optional) — Number of datagrams generated by fragmentation
    - `snmp_ip_frag_fails` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_frag_fails`; number, optional) — Number of datagrams discarded because fragmentation failed
    - `snmp_ip_frag_oks` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_frag_oks`; number, optional) — Number of datagrams successfully fragmented
    - `snmp_ip_in_addr_errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_in_addr_errors`; number, optional) — Number of input datagrams discarded due to errors in the IP address
    - `snmp_ip_in_delivers` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_in_delivers`; number, optional) — Number of input datagrams successfully delivered to IP user-protocols
    - `snmp_ip_in_discards` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_in_discards`; number, optional) — Number of input datagrams otherwise discarded
    - `snmp_ip_in_hdr_errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_in_hdr_errors`; number, optional) — Number of input datagrams discarded due to errors in the IP header
    - `snmp_ip_in_receives` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_in_receives`; number, optional) — Number of input datagrams received from interfaces
    - `snmp_ip_in_unknown_protos` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_in_unknown_protos`; number, optional) — Number of input datagrams discarded due unknown or unsupported protocol
    - `snmp_ip_out_discards` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_out_discards`; number, optional) — Number of output datagrams otherwise discarded
    - `snmp_ip_out_no_routes` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_out_no_routes`; number, optional) — Number of output datagrams discarded because no route matched
    - `snmp_ip_out_requests` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_out_requests`; number, optional) — Number of datagrams supplied for transmission
    - `snmp_ip_reasm_fails` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_reasm_fails`; number, optional) — Number of failures detected by the reassembly algorithm
    - `snmp_ip_reasm_oks` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_reasm_oks`; number, optional) — Number of datagrams successfully reassembled
    - `snmp_ip_reasm_reqds` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_reasm_reqds`; number, optional) — Number of fragments received which needed to be reassembled
    - `snmp_ip_reasm_timeout` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_ip_reasm_timeout`; number, optional) — Number of seconds fragments are held while awaiting reassembly
    - `snmp_tcp_active_opens` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_active_opens`; number, optional) — Number of times TCP transitions to SYN-SENT from CLOSED
    - `snmp_tcp_attempt_fails` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_attempt_fails`; number, optional) — Number of times TCP transitions to CLOSED from SYN-SENT or SYN-RCVD, plus transitions to LISTEN from SYN-RCVD
    - `snmp_tcp_curr_estab` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_curr_estab`; number, optional) — Number of TCP connections in ESTABLISHED or CLOSE-WAIT
    - `snmp_tcp_estab_resets` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_estab_resets`; number, optional) — Number of times TCP transitions to CLOSED from ESTABLISHED or CLOSE-WAIT
    - `snmp_tcp_in_csum_errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_in_csum_errors`; number, optional) — Number of TCP segments received with checksum errors
    - `snmp_tcp_in_errs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_in_errs`; number, optional) — Number of TCP segments received in error
    - `snmp_tcp_in_segs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_in_segs`; number, optional) — Number of TCP segments received
    - `snmp_tcp_max_conn` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_max_conn`; number, optional) — Limit on the total number of TCP connections
    - `snmp_tcp_out_rsts` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_out_rsts`; number, optional) — Number of TCP segments sent with RST flag
    - `snmp_tcp_out_segs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_out_segs`; number, optional) — Number of TCP segments sent
    - `snmp_tcp_passive_opens` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_passive_opens`; number, optional) — Number of times TCP transitions to SYN-RCVD from LISTEN
    - `snmp_tcp_retrans_segs` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_retrans_segs`; number, optional) — Number of TCP segments retransmitted
    - `snmp_tcp_rto_max` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_rto_max`; number, optional) — Maximum value permitted by a TCP implementation for the retransmission timeout (milliseconds)
    - `snmp_tcp_rto_min` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_tcp_rto_min`; number, optional) — Minimum value permitted by a TCP implementation for the retransmission timeout (milliseconds)
    - `snmp_udp_in_datagrams` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_udp_in_datagrams`; number, optional) — Number of UDP datagrams delivered to UDP applications
    - `snmp_udp_in_errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_udp_in_errors`; number, optional) — Number of UDP datagrams failed to be delivered for reasons other than lack of application at the destination port
    - `snmp_udp_no_ports` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_udp_no_ports`; number, optional) — Number of UDP datagrams received for which there was not application at the destination port
    - `snmp_udp_out_datagrams` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.snmp_udp_out_datagrams`; number, optional) — Number of UDP datagrams sent
    - `system_boot_time_s` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.system_boot_time_s`; number, optional) — Boottime of the system (seconds since the Unix epoch)
    - `thermals` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.thermals`; array of object, optional)
      - `label` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.thermals.label`; string, required) — Sensor identifier for the component
      - `critical_celcius` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.thermals.critical_celcius`; number, optional) — Critical failure temperature of the component (degrees Celsius)
      - `current_celcius` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.thermals.current_celcius`; number, optional) — Current temperature of the component (degrees Celsius)
      - `max_celcius` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.thermals.max_celcius`; number, optional) — Maximum temperature of the component (degrees Celsius)
    - `tunnels` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels`; array of object, optional)
      - `health_state` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.health_state`; string, required) — Name of tunnel health state (unknown, healthy, degraded, down)
      - `health_value` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.health_value`; number, required) — Numeric value associated with tunnel state (0 = unknown, 1 = healthy, 2 = degraded, 3 = down)
      - `interface_name` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.interface_name`; string, required) — The tunnel interface name (i.e. xfrm1, xfrm3.99, etc.)
      - `tunnel_id` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.tunnel_id`; string, required) — Tunnel identifier
      - `jitter_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.jitter_ms`; number, optional) — Tunnel round-trip latency variation in milliseconds
      - `latency_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.latency_ms`; number, optional) — 50th percentile tunnel round-trip latency in milliseconds
      - `natd_result` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.natd_result`; string, optional) — Public socket address returned by the NAT detector
      - `natd_state` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.natd_state`; number, optional) — Numeric NAT detector state (0 = detected, 1 = missing result, 2 = stale result)
      - `natd_target` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.natd_target`; string, optional) — Target socket address probed by the NAT detector, using the detector source port
      - `probed_mtu` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.probed_mtu`; number, optional) — MTU as measured between the two ends of the tunnel
      - `recent_healthy_pings` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.recent_healthy_pings`; number, optional) — Number of recent healthy pings for this tunnel
      - `recent_unhealthy_pings` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.tunnels.recent_unhealthy_pings`; number, optional) — Number of recent unhealthy pings for this tunnel
    - `uptime_idle_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.uptime_idle_ms`; number, optional) — Sum of how much time each core has spent idle
    - `uptime_total_ms` (`mconn-connector-telemetry-snapshots-latest-get.response.200.result.items.uptime_total_ms`; number, optional) — Uptime of the system, including time spent in suspend
- `errors` (`mconn-connector-telemetry-snapshots-latest-get.response.200.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.200.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.200.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-latest-get.response.200.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.200.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.200.messages.message`; string, required)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-latest-get.response.400.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-latest-get.response.400.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.400.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.400.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-latest-get.response.400.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.400.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.400.messages.message`; string, required)

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-latest-get.response.401.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-latest-get.response.401.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.401.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.401.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-latest-get.response.401.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.401.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.401.messages.message`; string, required)

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-latest-get.response.403.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-latest-get.response.403.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.403.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.403.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-latest-get.response.403.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.403.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.403.messages.message`; string, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-latest-get.response.404.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-latest-get.response.404.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.404.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.404.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-latest-get.response.404.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.404.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.404.messages.message`; string, required)

### 429

Too Many Requests

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-latest-get.response.429.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-latest-get.response.429.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.429.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.429.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-latest-get.response.429.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.429.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.429.messages.message`; string, required)

### 500

Internal Server Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`mconn-connector-telemetry-snapshots-latest-get.response.500.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-snapshots-latest-get.response.500.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.500.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.500.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-snapshots-latest-get.response.500.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-snapshots-latest-get.response.500.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-snapshots-latest-get.response.500.messages.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/connector-telemetry-snapshots-latest/methods/get/index.md
