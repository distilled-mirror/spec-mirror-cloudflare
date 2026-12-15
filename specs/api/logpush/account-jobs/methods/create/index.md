---
title: "Create Logpush job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Logpush job

Path: API Reference › Logpush › Account Jobs

`POST /{account_or_zone}/{account_or_zone_id}/logpush/jobs`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logpush/jobs`

Creates a new Logpush job for an account or zone.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`post-accounts-account_id-logpush-jobs.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`post-accounts-account_id-logpush-jobs.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `destination_conf` (`post-accounts-account_id-logpush-jobs.destination_conf`; string, required) — Uniquely identifies a resource (such as an s3 bucket) where data. will be pushed. Additional configuration parameters supported by the destination may be included.
  - format: `uri` · maxLength: `4096` · example: `"s3://mybucket/logs?region=us-west-2"`
- `dataset` (`post-accounts-account_id-logpush-jobs.dataset`; string, optional, nullable) — Name of the dataset. A list of supported datasets can be found on the [Developer Docs](https://developers.cloudflare.com/logs/reference/log-fields/).
  - one of `"access_requests"`, `"account_abuse_protection_events"`, `"ai_gateway_events"`, `"audit_logs"`, `"audit_logs_v2"`, `"biso_user_actions"`, `"casb_findings"`, `"device_posture_results"`, `"dex_application_tests"`, `"dex_device_state_events"`, `"dlp_forensic_copies"`, `"dns_firewall_logs"`, `"dns_logs"`, `"email_security_alerts"`, `"email_security_post_delivery_events"`, `"firewall_events"`, `"gateway_dns"`, `"gateway_http"`, `"gateway_network"`, `"http_requests"`, `"ipsec_logs"`, `"magic_bgp_logs"`, `"magic_ids_detections"`, `"mcp_portal_logs"`, `"mnm_flow_logs"`, `"nel_reports"`, `"network_analytics_logs"`, `"page_shield_events"`, `"sinkhole_http_logs"`, `"spectrum_events"`, `"ssh_logs"`, `"turnstile_events"`, `"warp_config_changes"`, `"warp_toggle_changes"`, `"websocket_analytics"`, `"workers_trace_events"`, `"zaraz_events"`, `"zero_trust_network_sessions"`, `"zero_trust_risk_events"` · default: `"http_requests"` · example: `"http_requests"`
- `enabled` (`post-accounts-account_id-logpush-jobs.enabled`; boolean, optional) — Flag that indicates if the job is enabled.
  - default: `false` · example: `false`
- `filter` (`post-accounts-account_id-logpush-jobs.filter`; string, optional, nullable) — The filters to select the events to include and/or remove from your logs. For more information, refer to [Filters](https://developers.cloudflare.com/logs/reference/filters/).
  - example: `"{\"where\":{\"and\":[{\"key\":\"ClientRequestPath\",\"operator\":\"contains\",\"value\":\"/static\"},{\"key\":\"ClientRequestHost\",\"operator\":\"eq\",\"value\":\"example.com\"}]}}"`
- `filter_attack_traffic` (`post-accounts-account_id-logpush-jobs.filter_attack_traffic`; boolean, optional) — When true, excludes DDoS attack traffic from logs. This option is supported for the `http_requests`, `firewall_events`, and `network_analytics_logs` datasets.
  - default: `false`
- `frequency` (`post-accounts-account_id-logpush-jobs.frequency`; string, optional, nullable, deprecated) — This field is deprecated. Please use `max_upload_*` parameters instead. . The frequency at which Cloudflare sends batches of logs to your destination. Setting frequency to high sends your logs in larger quantities of smaller files. Setting frequency to low sends logs in smaller quantities of larger files.
  - one of `"high"`, `"low"` · default: `"high"` · example: `"high"`
- `kind` (`post-accounts-account_id-logpush-jobs.kind`; string, optional) — The kind parameter (optional) is used to differentiate between Logpush and Edge Log Delivery jobs (when supported by the dataset).
  - one of `""`, `"edge"` · default: `""` · example: `""`
- `logpull_options` (`post-accounts-account_id-logpush-jobs.logpull_options`; string, optional, nullable, deprecated) — This field is deprecated. Use `output_options` instead. Configuration string. It specifies things like requested fields and timestamp formats. If migrating from the logpull api, copy the url (full url or just the query string) of your call here, and logpush will keep on making this call for you, setting start and end times appropriately.
  - format: `uri-reference` · maxLength: `4096` · example: `"fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"`
- `max_upload_bytes` (`post-accounts-account_id-logpush-jobs.max_upload_bytes`; logpush\_max\_upload\_bytes, optional, nullable) — The maximum uncompressed file size of a batch of logs. This setting value must be between `5 MB` and `1 GB`, or `0` to disable it. Note that you cannot set a minimum file size; this means that log files may be much smaller than this batch size.
  - example: `5000000`
  - one of the following:
    - `integer`: one of `0`
    - `integer`
- `max_upload_interval_seconds` (`post-accounts-account_id-logpush-jobs.max_upload_interval_seconds`; logpush\_max\_upload\_interval\_seconds, optional, nullable) — The maximum interval in seconds for log batches. This setting must be between 30 and 300 seconds (5 minutes), or `0` to disable it. Note that you cannot specify a minimum interval for log batches; this means that log files may be sent in shorter intervals than this.
  - example: `30`
  - one of the following:
    - `integer`: one of `0`
    - `integer`
- `max_upload_records` (`post-accounts-account_id-logpush-jobs.max_upload_records`; logpush\_max\_upload\_records, optional, nullable) — The maximum number of log lines per batch. This setting must be between 1000 and 1,000,000 lines, or `0` to disable it. Note that you cannot specify a minimum number of log lines per batch; this means that log files may contain many fewer lines than this.
  - example: `1000`
  - one of the following:
    - `integer`: one of `0`
    - `integer`
- `name` (`post-accounts-account_id-logpush-jobs.name`; string, optional, nullable) — Optional human readable job name. Not unique. Cloudflare suggests. that you set this to a meaningful string, like the domain name, to make it easier to identify your job.
  - maxLength: `512` · pattern: `^[a-zA-Z0-9\._-]*$` · example: `"example.com"`
- `output_options` (`post-accounts-account_id-logpush-jobs.output_options`; object, optional, nullable) — The structured replacement for `logpull_options`. When including this field, the `logpull_option` field will be ignored.
  - `CVE-2021-44228` (`post-accounts-account_id-logpush-jobs.output_options.CVE-2021-44228`; boolean, optional, nullable) — If set to true, will cause all occurrences of `${` in the generated files to be replaced with `x{`.
  - `batch_prefix` (`post-accounts-account_id-logpush-jobs.output_options.batch_prefix`; string, optional, nullable) — String to be prepended before each batch.
  - `batch_suffix` (`post-accounts-account_id-logpush-jobs.output_options.batch_suffix`; string, optional, nullable) — String to be appended after each batch.
  - `field_delimiter` (`post-accounts-account_id-logpush-jobs.output_options.field_delimiter`; string, optional, nullable) — String to join fields. This field be ignored when `record_template` is set.
  - `field_names` (`post-accounts-account_id-logpush-jobs.output_options.field_names`; array of string, optional) — List of field names to be included in the Logpush output. For the moment, there is no option to add all fields at once, so you must specify all the fields names you are interested in.
    - example: `["ClientIP","EdgeStartTimestamp","RayID"]`
  - `merge_subrequests` (`post-accounts-account_id-logpush-jobs.output_options.merge_subrequests`; boolean, optional, nullable) — If set to true, subrequests will be merged into the parent request. Only supported for the `http_requests` dataset.
  - `output_type` (`post-accounts-account_id-logpush-jobs.output_options.output_type`; string, optional) — Specifies the output type, such as `ndjson` or `csv`. This sets default values for the rest of the settings, depending on the chosen output type. Some formatting rules, like string quoting, are different between output types.
    - one of `"ndjson"`, `"csv"` · example: `"ndjson"`
  - `record_delimiter` (`post-accounts-account_id-logpush-jobs.output_options.record_delimiter`; string, optional, nullable) — String to be inserted in-between the records as separator.
  - `record_prefix` (`post-accounts-account_id-logpush-jobs.output_options.record_prefix`; string, optional, nullable) — String to be prepended before each record.
  - `record_suffix` (`post-accounts-account_id-logpush-jobs.output_options.record_suffix`; string, optional, nullable) — String to be appended after each record.
  - `record_template` (`post-accounts-account_id-logpush-jobs.output_options.record_template`; string, optional, nullable) — String to use as template for each record instead of the default json key value mapping. All fields used in the template must be present in `field_names` as well, otherwise they will end up as null. Format as a Go `text/template` without any standard functions, like conditionals, loops, sub-templates, etc.
  - `sample_rate` (`post-accounts-account_id-logpush-jobs.output_options.sample_rate`; number, optional, nullable) — Specifies the sampling rate as a floating number greater than 0 and at most 1. Sampling is applied on top of filtering, and regardless of the current `sample_interval` of the data.
    - format: `float` · maximum: `1` · minimum: `0`
  - `timestamp_format` (`post-accounts-account_id-logpush-jobs.output_options.timestamp_format`; string, optional) — String to specify the format for timestamps, such as `unixnano`, `unix`, `rfc3339`, `rfc3339ms` or `rfc3339ns`.
    - one of `"unixnano"`, `"unix"`, `"rfc3339"`, `"rfc3339ms"`, `"rfc3339ns"`
- `ownership_challenge` (`post-accounts-account_id-logpush-jobs.ownership_challenge`; string, optional) — Ownership challenge token to prove destination ownership.
  - maxLength: `4096` · pattern: `^[a-zA-Z0-9/\+\._-]*$` · example: `"00000000000000000000"`

## Example request

```json
{
  "dataset": "gateway_dns",
  "destination_conf": "s3://mybucket/logs?region=us-west-2",
  "enabled": false,
  "filter": "{\"where\":{\"and\":[{\"key\":\"ClientRequestPath\",\"operator\":\"contains\",\"value\":\"/static\"},{\"key\":\"ClientRequestHost\",\"operator\":\"eq\",\"value\":\"example.com\"}]}}",
  "kind": "",
  "max_upload_bytes": 5000000,
  "max_upload_interval_seconds": 30,
  "max_upload_records": 1000,
  "name": "example.com",
  "output_options": {
    "CVE-2021-44228": false,
    "batch_prefix": "",
    "batch_suffix": "",
    "field_delimiter": ",",
    "field_names": [
      "Datetime",
      "DstIP",
      "SrcIP"
    ],
    "output_type": "ndjson",
    "record_delimiter": "",
    "record_prefix": "{",
    "record_suffix": "}\n",
    "sample_rate": 1,
    "timestamp_format": "unixnano"
  },
  "ownership_challenge": "00000000000000000000"
}
```

## Code samples

### cf CLI

```cf
cf logpush account-jobs create \
    --destination-conf <destination-conf>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logpush/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"dataset":"gateway_dns","destination_conf":"s3://mybucket/logs?region=us-west-2","enabled":false,"filter":"{\"where\":{\"and\":[{\"key\":\"ClientRequestPath\",\"operator\":\"contains\",\"value\":\"/static\"},{\"key\":\"ClientRequestHost\",\"operator\":\"eq\",\"value\":\"example.com\"}]}}","kind":"","max_upload_bytes":5000000,"max_upload_interval_seconds":30,"max_upload_records":1000,"name":"example.com","output_options":{"CVE-2021-44228":false,"batch_prefix":"","batch_suffix":"","field_delimiter":",","field_names":["Datetime","DstIP","SrcIP"],"output_type":"ndjson","record_delimiter":"","record_prefix":"{","record_suffix":"}\n","sample_rate":1,"timestamp_format":"unixnano"},"ownership_challenge":"00000000000000000000"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const logpushJob = await client.logpush.jobs.create({
  destination_conf: 's3://mybucket/logs?region=us-west-2',
  account_id: 'account_id',
});

console.log(logpushJob.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
logpush_job = client.logpush.jobs.create(
    destination_conf="s3://mybucket/logs?region=us-west-2",
    account_id="account_id",
)
print(logpush_job.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logpush"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  logpushJob, err := client.Logpush.Jobs.New(context.TODO(), logpush.JobNewParams{
    DestinationConf: cloudflare.F("s3://mybucket/logs?region=us-west-2"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", logpushJob.ID)
}

```

### Terraform

```terraform
resource "cloudflare_logpush_job" "example_logpush_job" {
  destination_conf = "s3://mybucket/logs?region=us-west-2"
  zone_id = "zone_id"
  dataset = "http_requests"
  enabled = false
  filter = "{\"where\":{\"and\":[{\"key\":\"ClientRequestPath\",\"operator\":\"contains\",\"value\":\"/static\"},{\"key\":\"ClientRequestHost\",\"operator\":\"eq\",\"value\":\"example.com\"}]}}"
  filter_attack_traffic = true
  frequency = "high"
  kind = ""
  logpull_options = "fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"
  max_upload_bytes = 5000000
  max_upload_interval_seconds = 30
  max_upload_records = 1000
  name = "example.com"
  output_options = {
    batch_prefix = "batch_prefix"
    batch_suffix = "batch_suffix"
    cve_2021_44228 = true
    field_delimiter = "field_delimiter"
    field_names = ["ClientIP", "EdgeStartTimestamp", "RayID"]
    merge_subrequests = true
    output_type = "ndjson"
    record_delimiter = "record_delimiter"
    record_prefix = "record_prefix"
    record_suffix = "record_suffix"
    record_template = "record_template"
    sample_rate = 1
    timestamp_format = "unixnano"
  }
  ownership_challenge = "00000000000000000000"
}

# Import an existing cloudflare_logpush_job:
# terraform import cloudflare_logpush_job.example '<{accounts|zones}/{account_id|zone_id}>/<job_id>'
```

## Responses

### 200

Create Logpush job response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "dataset": "gateway_dns",
    "destination_conf": "s3://mybucket/logs?region=us-west-2",
    "destination_name": "s3://mybucket?region=us-west-2",
    "enabled": false,
    "error_message": null,
    "filter": "{\"where\":{\"and\":[{\"key\":\"ClientRequestPath\",\"operator\":\"contains\",\"value\":\"/static\"},{\"key\":\"ClientRequestHost\",\"operator\":\"eq\",\"value\":\"example.com\"}]}}",
    "id": 1,
    "kind": "",
    "last_complete": null,
    "last_error": null,
    "max_upload_bytes": 5000000,
    "max_upload_interval_seconds": 30,
    "max_upload_records": 1000,
    "name": "example.com",
    "output_options": {
      "CVE-2021-44228": false,
      "batch_prefix": "",
      "batch_suffix": "",
      "field_delimiter": ",",
      "field_names": [
        "Datetime",
        "DstIP",
        "SrcIP"
      ],
      "output_type": "ndjson",
      "record_delimiter": "",
      "record_prefix": "{",
      "record_suffix": "}\n",
      "sample_rate": 1,
      "timestamp_format": "unixnano"
    }
  },
  "success": true
}
```

- `errors` (`post-accounts-account_id-logpush-jobs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-jobs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-jobs.response.200.errors.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-jobs.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-jobs.response.200.errors.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-jobs.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-accounts-account_id-logpush-jobs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-jobs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-jobs.response.200.messages.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-jobs.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-jobs.response.200.messages.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-jobs.response.200.messages.source.pointer`; string, optional)
- `success` (`post-accounts-account_id-logpush-jobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-accounts-account_id-logpush-jobs.response.200.result`; object, optional, nullable)
  - `dataset` (`post-accounts-account_id-logpush-jobs.response.200.result.dataset`; string, optional, nullable) — Name of the dataset. A list of supported datasets can be found on the [Developer Docs](https://developers.cloudflare.com/logs/reference/log-fields/).
    - one of `"access_requests"`, `"account_abuse_protection_events"`, `"ai_gateway_events"`, `"audit_logs"`, `"audit_logs_v2"`, `"biso_user_actions"`, `"casb_findings"`, `"device_posture_results"`, `"dex_application_tests"`, `"dex_device_state_events"`, `"dlp_forensic_copies"`, `"dns_firewall_logs"`, `"dns_logs"`, `"email_security_alerts"`, `"email_security_post_delivery_events"`, `"firewall_events"`, `"gateway_dns"`, `"gateway_http"`, `"gateway_network"`, `"http_requests"`, `"ipsec_logs"`, `"magic_bgp_logs"`, `"magic_ids_detections"`, `"mcp_portal_logs"`, `"mnm_flow_logs"`, `"nel_reports"`, `"network_analytics_logs"`, `"page_shield_events"`, `"sinkhole_http_logs"`, `"spectrum_events"`, `"ssh_logs"`, `"turnstile_events"`, `"warp_config_changes"`, `"warp_toggle_changes"`, `"websocket_analytics"`, `"workers_trace_events"`, `"zaraz_events"`, `"zero_trust_network_sessions"`, `"zero_trust_risk_events"` · default: `"http_requests"` · example: `"http_requests"`
  - `destination_conf` (`post-accounts-account_id-logpush-jobs.response.200.result.destination_conf`; string, optional) — Uniquely identifies a resource (such as an s3 bucket) where data. will be pushed. Additional configuration parameters supported by the destination may be included.
    - format: `uri` · maxLength: `4096` · example: `"s3://mybucket/logs?region=us-west-2"`
  - `destination_name` (`post-accounts-account_id-logpush-jobs.response.200.result.destination_name`; string, optional) — Sanitized destination descriptor with credentials removed.
    - format: `uri` · maxLength: `4096` · example: `"s3://mybucket?region=us-west-2"`
  - `enabled` (`post-accounts-account_id-logpush-jobs.response.200.result.enabled`; boolean, optional) — Flag that indicates if the job is enabled.
    - default: `false` · example: `false`
  - `error_message` (`post-accounts-account_id-logpush-jobs.response.200.result.error_message`; string, optional, nullable) — If not null, the job is currently failing. Failures are usually. repetitive (example: no permissions to write to destination bucket). Only the last failure is recorded. On successful execution of a job the error_message and last_error are set to null.
  - `filter_attack_traffic` (`post-accounts-account_id-logpush-jobs.response.200.result.filter_attack_traffic`; boolean, optional) — When true, excludes DDoS attack traffic from logs. This option is supported for the `http_requests`, `firewall_events`, and `network_analytics_logs` datasets.
    - default: `false`
  - `frequency` (`post-accounts-account_id-logpush-jobs.response.200.result.frequency`; string, optional, nullable, deprecated) — This field is deprecated. Please use `max_upload_*` parameters instead. . The frequency at which Cloudflare sends batches of logs to your destination. Setting frequency to high sends your logs in larger quantities of smaller files. Setting frequency to low sends logs in smaller quantities of larger files.
    - one of `"high"`, `"low"` · default: `"high"` · example: `"high"`
  - `id` (`post-accounts-account_id-logpush-jobs.response.200.result.id`; integer, optional) — Unique id of the job.
    - minimum: `1`
  - `kind` (`post-accounts-account_id-logpush-jobs.response.200.result.kind`; string, optional) — The kind parameter (optional) is used to differentiate between Logpush and Edge Log Delivery jobs (when supported by the dataset).
    - one of `""`, `"edge"` · default: `""` · example: `""`
  - `last_complete` (`post-accounts-account_id-logpush-jobs.response.200.result.last_complete`; string, optional, nullable) — Records the last time for which logs have been successfully pushed. If the last successful push was for logs range 2018-07-23T10:00:00Z to 2018-07-23T10:01:00Z then the value of this field will be 2018-07-23T10:01:00Z. If the job has never run or has just been enabled and hasn't run yet then the field will be empty.
    - format: `date-time`
  - `last_error` (`post-accounts-account_id-logpush-jobs.response.200.result.last_error`; string, optional, nullable) — Records the last time the job failed. If not null, the job is currently. failing. If null, the job has either never failed or has run successfully at least once since last failure. See also the error_message field.
    - format: `date-time`
  - `logpull_options` (`post-accounts-account_id-logpush-jobs.response.200.result.logpull_options`; string, optional, nullable, deprecated) — This field is deprecated. Use `output_options` instead. Configuration string. It specifies things like requested fields and timestamp formats. If migrating from the logpull api, copy the url (full url or just the query string) of your call here, and logpush will keep on making this call for you, setting start and end times appropriately.
    - format: `uri-reference` · maxLength: `4096` · example: `"fields=RayID,ClientIP,EdgeStartTimestamp&timestamps=rfc3339"`
  - `max_upload_bytes` (`post-accounts-account_id-logpush-jobs.response.200.result.max_upload_bytes`; logpush\_max\_upload\_bytes, optional, nullable) — The maximum uncompressed file size of a batch of logs. This setting value must be between `5 MB` and `1 GB`, or `0` to disable it. Note that you cannot set a minimum file size; this means that log files may be much smaller than this batch size.
    - example: `5000000`
    - one of the following:
      - `integer`: one of `0`
      - `integer`
  - `max_upload_interval_seconds` (`post-accounts-account_id-logpush-jobs.response.200.result.max_upload_interval_seconds`; logpush\_max\_upload\_interval\_seconds, optional, nullable) — The maximum interval in seconds for log batches. This setting must be between 30 and 300 seconds (5 minutes), or `0` to disable it. Note that you cannot specify a minimum interval for log batches; this means that log files may be sent in shorter intervals than this.
    - example: `30`
    - one of the following:
      - `integer`: one of `0`
      - `integer`
  - `max_upload_records` (`post-accounts-account_id-logpush-jobs.response.200.result.max_upload_records`; logpush\_max\_upload\_records, optional, nullable) — The maximum number of log lines per batch. This setting must be between 1000 and 1,000,000 lines, or `0` to disable it. Note that you cannot specify a minimum number of log lines per batch; this means that log files may contain many fewer lines than this.
    - example: `1000`
    - one of the following:
      - `integer`: one of `0`
      - `integer`
  - `name` (`post-accounts-account_id-logpush-jobs.response.200.result.name`; string, optional, nullable) — Optional human readable job name. Not unique. Cloudflare suggests. that you set this to a meaningful string, like the domain name, to make it easier to identify your job.
    - maxLength: `512` · pattern: `^[a-zA-Z0-9\._-]*$` · example: `"example.com"`
  - `output_options` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options`; object, optional, nullable) — The structured replacement for `logpull_options`. When including this field, the `logpull_option` field will be ignored.
    - `CVE-2021-44228` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.CVE-2021-44228`; boolean, optional, nullable) — If set to true, will cause all occurrences of `${` in the generated files to be replaced with `x{`.
    - `batch_prefix` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.batch_prefix`; string, optional, nullable) — String to be prepended before each batch.
    - `batch_suffix` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.batch_suffix`; string, optional, nullable) — String to be appended after each batch.
    - `field_delimiter` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.field_delimiter`; string, optional, nullable) — String to join fields. This field be ignored when `record_template` is set.
    - `field_names` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.field_names`; array of string, optional) — List of field names to be included in the Logpush output. For the moment, there is no option to add all fields at once, so you must specify all the fields names you are interested in.
      - example: `["ClientIP","EdgeStartTimestamp","RayID"]`
    - `merge_subrequests` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.merge_subrequests`; boolean, optional, nullable) — If set to true, subrequests will be merged into the parent request. Only supported for the `http_requests` dataset.
    - `output_type` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.output_type`; string, optional) — Specifies the output type, such as `ndjson` or `csv`. This sets default values for the rest of the settings, depending on the chosen output type. Some formatting rules, like string quoting, are different between output types.
      - one of `"ndjson"`, `"csv"` · example: `"ndjson"`
    - `record_delimiter` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.record_delimiter`; string, optional, nullable) — String to be inserted in-between the records as separator.
    - `record_prefix` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.record_prefix`; string, optional, nullable) — String to be prepended before each record.
    - `record_suffix` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.record_suffix`; string, optional, nullable) — String to be appended after each record.
    - `record_template` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.record_template`; string, optional, nullable) — String to use as template for each record instead of the default json key value mapping. All fields used in the template must be present in `field_names` as well, otherwise they will end up as null. Format as a Go `text/template` without any standard functions, like conditionals, loops, sub-templates, etc.
    - `sample_rate` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.sample_rate`; number, optional, nullable) — Specifies the sampling rate as a floating number greater than 0 and at most 1. Sampling is applied on top of filtering, and regardless of the current `sample_interval` of the data.
      - format: `float` · maximum: `1` · minimum: `0`
    - `timestamp_format` (`post-accounts-account_id-logpush-jobs.response.200.result.output_options.timestamp_format`; string, optional) — String to specify the format for timestamps, such as `unixnano`, `unix`, `rfc3339`, `rfc3339ms` or `rfc3339ns`.
      - one of `"unixnano"`, `"unix"`, `"rfc3339"`, `"rfc3339ms"`, `"rfc3339ns"`

### 4XX

Create Logpush job response failure.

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

- `errors` (`post-accounts-account_id-logpush-jobs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-accounts-account_id-logpush-jobs.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-accounts-account_id-logpush-jobs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-accounts-account_id-logpush-jobs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/account-jobs/methods/create/index.md
