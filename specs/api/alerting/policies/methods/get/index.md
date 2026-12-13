---
title: "Get a Notification policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a Notification policy

Path: API Reference › Alerting › Policies

`GET /accounts/{account_id}/alerting/v3/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/policies/{policy_id}`

Get details for a single policy.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Zero Trust: PII Read`, `Notifications Write`, `Notifications Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-policies-get-a-notification-policy.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`notification-policies-get-a-notification-policy.path.policy_id`; string, required) — The unique identifier of a notification policy
  - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`

## Code samples

### cf CLI

```cf
cf alerting policies get <policy-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.alerting.policies.get('0da2b59ef118439d8097bdfb215203c9', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(policy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.alerting.policies.get(
    policy_id="0da2b59ef118439d8097bdfb215203c9",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(policy.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/alerting"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  policy, err := client.Alerting.Policies.Get(
    context.TODO(),
    "0da2b59ef118439d8097bdfb215203c9",
    alerting.PolicyGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy.ID)
}

```

### Terraform

```terraform
resource "cloudflare_notification_policy" "example_notification_policy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  alert_type = "universal_ssl_event_type"
  enabled = true
  mechanisms = {
    email = [{
      id = "id"
    }]
    pagerduty = [{
      id = "f174e90afafe4643bbbc4a0ed4fc8415"
    }]
    webhooks = [{
      id = "f174e90afafe4643bbbc4a0ed4fc8415"
    }]
  }
  name = "SSL Notification Event Policy"
  alert_interval = "30m"
  description = "Something describing the policy."
  filters = {
    actions = ["string"]
    affected_asns = ["string"]
    affected_components = ["string"]
    affected_locations = ["string"]
    airport_code = ["string"]
    alert_trigger_preferences = ["string"]
    alert_trigger_preferences_value = ["string"]
    enabled = ["string"]
    environment = ["string"]
    event = ["string"]
    event_source = ["string"]
    event_type = ["string"]
    group_by = ["string"]
    health_check_id = ["string"]
    incident_impact = ["INCIDENT_IMPACT_NONE"]
    input_id = ["string"]
    insight_class = ["string"]
    limit = ["string"]
    logo_tag = ["string"]
    megabits_per_second = ["string"]
    new_health = ["string"]
    new_status = ["string"]
    packets_per_second = ["string"]
    pool_id = ["string"]
    pop_names = ["string"]
    product = ["string"]
    project_id = ["string"]
    protocol = ["string"]
    query_tag = ["string"]
    requests_per_second = ["string"]
    selectors = ["string"]
    services = ["string"]
    slo = ["99.9"]
    status = ["string"]
    target_hostname = ["string"]
    target_ip = ["string"]
    target_zone_name = ["string"]
    token_id = ["x"]
    traffic_exclusions = ["security_events"]
    tunnel_id = ["string"]
    tunnel_name = ["string"]
    type = ["string"]
    where = ["string"]
    zones = ["string"]
  }
}

# Import an existing cloudflare_notification_policy:
# terraform import cloudflare_notification_policy.example '<account_id>/<policy_id>'

data "cloudflare_notification_policy" "example_notification_policy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  policy_id = "0da2b59ef118439d8097bdfb215203c9"
}
```

## Responses

### 200

Get a Notification policy response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "alert_interval": "30m",
    "alert_type": "universal_ssl_event_type",
    "created": "2014-01-01T05:20:00.12345Z",
    "description": "Something describing the policy.",
    "enabled": true,
    "filters": {
      "slo": [
        "99.9"
      ]
    },
    "id": "0da2b59ef118439d8097bdfb215203c9",
    "mechanisms": {
      "email": [
        {
          "id": "test@example.com"
        }
      ],
      "pagerduty": [
        {
          "id": "e8133a15-00a4-4d69-aec1-32f70c51f6e5"
        }
      ],
      "webhooks": [
        {
          "id": "14cc1190-5d2b-4b98-a696-c424cb2ad05f"
        }
      ]
    },
    "modified": "2014-01-01T05:20:00.12345Z",
    "name": "SSL Notification Event Policy"
  }
}
```

- `errors` (`notification-policies-get-a-notification-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-get-a-notification-policy.response.200.errors.message`; string, required)
  - `code` (`notification-policies-get-a-notification-policy.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-policies-get-a-notification-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-policies-get-a-notification-policy.response.200.messages.message`; string, required)
  - `code` (`notification-policies-get-a-notification-policy.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-policies-get-a-notification-policy.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-policies-get-a-notification-policy.response.200.result`; object, optional)
  - `alert_interval` (`notification-policies-get-a-notification-policy.response.200.result.alert_interval`; string, optional) — Optional specification of how often to re-alert from the same incident, not support on all alert types.
    - example: `"30m"`
  - `alert_type` (`notification-policies-get-a-notification-policy.response.200.result.alert_type`; string, optional) — Refers to which event will trigger a Notification dispatch. You can use the endpoint to get available alert types which then will give you a list of possible values. This enum lists every alert type, not the ones a given account can create, since some types depend on entitlements or account type. To get the alert types an account can create, call `GET /accounts/{account_id}/alerting/v3/available_alerts`.
    - one of `"abuse_report_alert"`, `"access_custom_certificate_expiration_type"`, `"advanced_ddos_attack_l4_alert"`, `"advanced_ddos_attack_l7_alert"`, `"advanced_http_alert_error"`, `"attack_lifecycle"`, `"bgp_advertisement_change"`, `"bgp_hijack_notification"`, `"billing_budget_alert"`, `"billing_usage_alert"`, `"block_notification_block_removed"`, `"block_notification_new_block"`, `"block_notification_review_rejected"`, `"bot_traffic_basic_alert"`, `"brand_protection_alert"`, `"brand_protection_digest"`, `"casb_weekly_digest"`, `"clickhouse_alert_fw_anomaly"`, `"clickhouse_alert_fw_ent_anomaly"`, `"closed_port_scan_alert"`, `"cloudforce_one_request_notification"`, `"cmd_managed_defense_notification"`, `"cni_maintenance_notification"`, `"containers_security_alert"`, `"custom_analytics"`, `"custom_bot_detection_alert"`, `"custom_ssl_certificate_event_type"`, `"dedicated_ssl_certificate_event_type"`, `"device_connectivity_anomaly_alert"`, `"dex_device_connectivity_alert"`, `"dex_synthetic_test_availability_alert"`, `"dex_synthetic_test_latency_alert"`, `"dos_attack_l4"`, `"dos_attack_l7"`, `"executive_communications"`, `"expiring_service_token_alert"`, `"failing_logpush_job_disabled_alert"`, `"fbm_auto_advertisement"`, `"fbm_dosd_attack"`, `"fbm_volumetric_attack"`, `"health_check_status_notification"`, `"hostname_aop_custom_certificate_expiration_type"`, `"http_alert_edge_error"`, `"http_alert_origin_error"`, `"image_notification"`, `"image_resizing_notification"`, `"incident_alert"`, `"leaked_service_token_alert"`, `"load_balancing_health_alert"`, `"load_balancing_pool_enablement_alert"`, `"log_explorer_ingest_rate_limit"`, `"log_explorer_scheduled_query_results_alert"`, `"logo_match_alert"`, `"magic_endpoint_healthcheck_alert"`, `"magic_tunnel_health_check_event"`, `"magic_wan_tunnel_health"`, `"maintenance_event_notification"`, `"mtls_certificate_store_certificate_expiration_type"`, `"open_port_scan_alert"`, `"pages_event_alert"`, `"radar_notification"`, `"real_origin_monitoring"`, `"scriptmonitor_alert_new_code_change_detections"`, `"scriptmonitor_alert_new_hosts"`, `"scriptmonitor_alert_new_malicious_hosts"`, `"scriptmonitor_alert_new_malicious_scripts"`, `"scriptmonitor_alert_new_malicious_url"`, `"scriptmonitor_alert_new_max_length_resource_url"`, `"scriptmonitor_alert_new_resources"`, `"secondary_dns_all_primaries_failing"`, `"secondary_dns_primaries_failing"`, `"secondary_dns_warning"`, `"secondary_dns_zone_successfully_updated"`, `"secondary_dns_zone_validation_warning"`, `"security_insights_alert"`, `"sentinel_alert"`, `"stakeout_credential_leak_alert"`, `"stakeout_saved_query_daily_digest_alert"`, `"stakeout_saved_query_immediate_alert"`, `"stream_live_notifications"`, `"synthetic_test_latency_alert"`, `"synthetic_test_low_availability_alert"`, `"traffic_anomalies_alert"`, `"tunnel_health_event"`, `"tunnel_update_event"`, `"universal_ssl_event_type"`, `"web_analytics_metrics_update"`, `"workers_for_platforms_security_alert"`, `"workers_observability_alert"`, `"workers_observability_real_time_issue"`, `"zone_aop_custom_certificate_expiration_type"` · example: `"universal_ssl_event_type"`
  - `created` (`notification-policies-get-a-notification-policy.response.200.result.created`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`notification-policies-get-a-notification-policy.response.200.result.description`; string, optional) — Optional description for the Notification policy.
    - example: `"Something describing the policy."`
  - `enabled` (`notification-policies-get-a-notification-policy.response.200.result.enabled`; boolean, optional) — Whether or not the Notification policy is enabled.
    - default: `true` · example: `true`
  - `filters` (`notification-policies-get-a-notification-policy.response.200.result.filters`; object, optional) — Optional filters that allow you to be alerted only on a subset of events for that alert type based on some criteria. This is only available for select alert types. See alert type documentation for more details.
    - example: `{"slo":["99.9"]}`
    - `actions` (`notification-policies-get-a-notification-policy.response.200.result.filters.actions`; array of string, optional) — Usage depends on specific alert type
    - `affected_asns` (`notification-policies-get-a-notification-policy.response.200.result.filters.affected_asns`; array of string, optional) — Used for configuring radar_notification
    - `affected_components` (`notification-policies-get-a-notification-policy.response.200.result.filters.affected_components`; array of string, optional) — Used for configuring incident_alert
      - example: `"4c231tkdlpcl"`
    - `affected_locations` (`notification-policies-get-a-notification-policy.response.200.result.filters.affected_locations`; array of string, optional) — Used for configuring radar_notification
    - `airport_code` (`notification-policies-get-a-notification-policy.response.200.result.filters.airport_code`; array of string, optional) — Used for configuring maintenance_event_notification
    - `alert_trigger_preferences` (`notification-policies-get-a-notification-policy.response.200.result.filters.alert_trigger_preferences`; array of string, optional) — Usage depends on specific alert type
    - `alert_trigger_preferences_long_window` (`notification-policies-get-a-notification-policy.response.200.result.filters.alert_trigger_preferences_long_window`; array of string, optional) — Usage depends on specific alert type. Takes at most one value, a duration such as `4h`. custom_analytics requires it when alert_trigger_preferences is slo, zscore_spike, zscore_drop or zscore_spike_and_drop. There it must be at most 24h, and for the z-score types at least six times alert_trigger_preferences_short_window.
      - example: `["4h"]`
    - `alert_trigger_preferences_minimum_threshold` (`notification-policies-get-a-notification-policy.response.200.result.filters.alert_trigger_preferences_minimum_threshold`; array of string, optional) — Usage depends on specific alert type. Takes at most one value, a number as a string.
    - `alert_trigger_preferences_operator` (`notification-policies-get-a-notification-policy.response.200.result.filters.alert_trigger_preferences_operator`; array of string, optional) — Used for configuring custom_analytics, which requires it. Takes exactly one value, the operator that compares the result with alert_trigger_preferences_value. It must be `<` unless alert_trigger_preferences is threshold.
      - one of `"<"`, `">"`, `"<="`, `">="`, `"=="`, `"!="` · example: `[">"]`
    - `alert_trigger_preferences_short_window` (`notification-policies-get-a-notification-policy.response.200.result.filters.alert_trigger_preferences_short_window`; array of string, optional) — Usage depends on specific alert type. Takes at most one value, a duration such as `5m`. custom_analytics requires it, and it must be at least 1m there. queues_lag_alert requires it, at least 5m.
      - example: `["5m"]`
    - `alert_trigger_preferences_value` (`notification-policies-get-a-notification-policy.response.200.result.filters.alert_trigger_preferences_value`; array of string, optional) — Usage depends on specific alert type
    - `check_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.check_id`; array of string, optional) — Used for configuring magic_endpoint_healthcheck_alert. Takes one or more health check IDs, each a UUID. That alert type requires check_id together with alert_trigger_preferences set to slo, a numeric alert_trigger_preferences_value, and selectors set to failures.
      - format: `uuid` · example: `["699d9864-2c56-4d2e-855e-9661899b7252"]`
    - `enabled` (`notification-policies-get-a-notification-policy.response.200.result.filters.enabled`; array of string, optional) — Used for configuring load_balancing_pool_enablement_alert
    - `environment` (`notification-policies-get-a-notification-policy.response.200.result.filters.environment`; array of string, optional) — Used for configuring pages_event_alert
    - `event` (`notification-policies-get-a-notification-policy.response.200.result.filters.event`; array of string, optional) — Used for configuring pages_event_alert
    - `event_source` (`notification-policies-get-a-notification-policy.response.200.result.filters.event_source`; array of string, optional) — Used for configuring load_balancing_health_alert
    - `event_type` (`notification-policies-get-a-notification-policy.response.200.result.filters.event_type`; array of string, optional) — Usage depends on specific alert type
    - `execution_interval` (`notification-policies-get-a-notification-policy.response.200.result.filters.execution_interval`; array of string, optional) — Used for configuring custom_analytics when source is sql_api. Other sources reject it. Takes at most one value, how often the query runs, as a duration in whole seconds such as `5m`. It can't be shorter than the minimum for the query, which is 1m, or 10m for Log Explorer datasets. If it's omitted, the API sets it to that minimum.
      - example: `["5m"]`
    - `group_by` (`notification-policies-get-a-notification-policy.response.200.result.filters.group_by`; array of string, optional) — Usage depends on specific alert type
    - `health_check_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.health_check_id`; array of string, optional) — Used for configuring health_check_status_notification
    - `incident_impact` (`notification-policies-get-a-notification-policy.response.200.result.filters.incident_impact`; array of string, optional) — Used for configuring incident_alert
      - one of `"INCIDENT_IMPACT_NONE"`, `"INCIDENT_IMPACT_MINOR"`, `"INCIDENT_IMPACT_MAJOR"`, `"INCIDENT_IMPACT_CRITICAL"`
    - `input_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.input_id`; array of string, optional) — Used for configuring stream_live_notifications
    - `insight_class` (`notification-policies-get-a-notification-policy.response.200.result.filters.insight_class`; array of string, optional) — Used for configuring security_insights_alert
    - `limit` (`notification-policies-get-a-notification-policy.response.200.result.filters.limit`; array of string, optional) — Used for configuring billing_usage_alert
    - `logo_tag` (`notification-policies-get-a-notification-policy.response.200.result.filters.logo_tag`; array of string, optional) — Used for configuring logo_match_alert
    - `megabits_per_second` (`notification-policies-get-a-notification-policy.response.200.result.filters.megabits_per_second`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `new_health` (`notification-policies-get-a-notification-policy.response.200.result.filters.new_health`; array of string, optional) — Used for configuring load_balancing_health_alert
    - `new_status` (`notification-policies-get-a-notification-policy.response.200.result.filters.new_status`; array of string, optional) — Used for configuring tunnel_health_event
    - `packets_per_second` (`notification-policies-get-a-notification-policy.response.200.result.filters.packets_per_second`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `pool_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.pool_id`; array of string, optional) — Usage depends on specific alert type
    - `pop_names` (`notification-policies-get-a-notification-policy.response.200.result.filters.pop_names`; array of string, optional) — Usage depends on specific alert type
    - `product` (`notification-policies-get-a-notification-policy.response.200.result.filters.product`; array of string, optional) — Used for configuring billing_usage_alert
    - `project_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.project_id`; array of string, optional) — Used for configuring pages_event_alert
    - `protocol` (`notification-policies-get-a-notification-policy.response.200.result.filters.protocol`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `query_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.query_id`; array of string, optional) — Used for configuring stakeout_saved_query_daily_digest_alert and stakeout_saved_query_immediate_alert, which require it. Takes exactly one value, the saved query ID.
    - `query_tag` (`notification-policies-get-a-notification-policy.response.200.result.filters.query_tag`; array of string, optional) — Usage depends on specific alert type
    - `requests_per_second` (`notification-policies-get-a-notification-policy.response.200.result.filters.requests_per_second`; array of string, optional) — Used for configuring advanced_ddos_attack_l7_alert
    - `selectors` (`notification-policies-get-a-notification-policy.response.200.result.filters.selectors`; array of string, optional) — Usage depends on specific alert type
    - `services` (`notification-policies-get-a-notification-policy.response.200.result.filters.services`; array of string, optional) — Used for configuring clickhouse_alert_fw_ent_anomaly
    - `slo` (`notification-policies-get-a-notification-policy.response.200.result.filters.slo`; array of string, optional) — Usage depends on specific alert type
    - `source` (`notification-policies-get-a-notification-policy.response.200.result.filters.source`; array of string, optional) — Used for configuring custom_analytics, which requires it. Takes exactly one value, the dataset the alert queries.
      - one of `"workers_analytics_engine"`, `"sql_api"` · example: `["sql_api"]`
    - `status` (`notification-policies-get-a-notification-policy.response.200.result.filters.status`; array of string, optional) — Used for configuring health_check_status_notification
    - `target_hostname` (`notification-policies-get-a-notification-policy.response.200.result.filters.target_hostname`; array of string, optional) — Used for configuring advanced_ddos_attack_l7_alert
    - `target_ip` (`notification-policies-get-a-notification-policy.response.200.result.filters.target_ip`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `target_zone_name` (`notification-policies-get-a-notification-policy.response.200.result.filters.target_zone_name`; array of string, optional) — Used for configuring advanced_ddos_attack_l7_alert
    - `token_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.token_id`; array of string, optional) — Access service token IDs to include for expiring_service_token_alert. Omit this property to include all current and future service tokens.
      - minLength: `1` · pattern: `\S`
    - `total_spend_dollars` (`notification-policies-get-a-notification-policy.response.200.result.filters.total_spend_dollars`; array of string, optional) — Used for configuring billing_budget_alert. Takes exactly one value, the budget threshold in US dollars, as a string greater than zero.
      - example: `["100"]`
    - `traffic_exclusions` (`notification-policies-get-a-notification-policy.response.200.result.filters.traffic_exclusions`; array of string, optional) — Used for configuring traffic_anomalies_alert
      - one of `"security_events"`
    - `tunnel_id` (`notification-policies-get-a-notification-policy.response.200.result.filters.tunnel_id`; array of string, optional) — Used for configuring tunnel_health_event
    - `tunnel_name` (`notification-policies-get-a-notification-policy.response.200.result.filters.tunnel_name`; array of string, optional) — Usage depends on specific alert type
    - `type` (`notification-policies-get-a-notification-policy.response.200.result.filters.type`; array of string, optional) — Usage depends on specific alert type
    - `where` (`notification-policies-get-a-notification-policy.response.200.result.filters.where`; array of string, optional) — Usage depends on specific alert type
    - `zones` (`notification-policies-get-a-notification-policy.response.200.result.filters.zones`; array of string, optional) — Usage depends on specific alert type
  - `id` (`notification-policies-get-a-notification-policy.response.200.result.id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `mechanisms` (`notification-policies-get-a-notification-policy.response.200.result.mechanisms`; object, optional) — List of IDs that will be used when dispatching a notification. IDs for email type will be the email address.
    - example: `{"email":[{"id":"test@example.com"}],"pagerduty":[{"id":"e8133a15-00a4-4d69-aec1-32f70c51f6e5"}],"webhooks":[{"id":"14cc1190-5d2b-4b98-a696-c424cb2ad05f"}]}`
    - `email` (`notification-policies-get-a-notification-policy.response.200.result.mechanisms.email`; array of object, optional)
      - `id` (`notification-policies-get-a-notification-policy.response.200.result.mechanisms.email.id`; string, optional) — The email address
    - `pagerduty` (`notification-policies-get-a-notification-policy.response.200.result.mechanisms.pagerduty`; array of object, optional)
      - `id` (`notification-policies-get-a-notification-policy.response.200.result.mechanisms.pagerduty.id`; string, optional) — UUID
        - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
    - `webhooks` (`notification-policies-get-a-notification-policy.response.200.result.mechanisms.webhooks`; array of object, optional)
      - `id` (`notification-policies-get-a-notification-policy.response.200.result.mechanisms.webhooks.id`; string, optional) — UUID
        - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
  - `modified` (`notification-policies-get-a-notification-policy.response.200.result.modified`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`notification-policies-get-a-notification-policy.response.200.result.name`; string, optional) — Name of the policy.
    - example: `"SSL Notification Event Policy"`

### 4XX

Get a Notification policy response failure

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
  "success": false,
  "result": {
    "alert_interval": "30m",
    "alert_type": "universal_ssl_event_type",
    "created": "2014-01-01T05:20:00.12345Z",
    "description": "Something describing the policy.",
    "enabled": true,
    "filters": {
      "slo": [
        "99.9"
      ]
    },
    "id": "0da2b59ef118439d8097bdfb215203c9",
    "mechanisms": {
      "email": [
        {
          "id": "test@example.com"
        }
      ],
      "pagerduty": [
        {
          "id": "e8133a15-00a4-4d69-aec1-32f70c51f6e5"
        }
      ],
      "webhooks": [
        {
          "id": "14cc1190-5d2b-4b98-a696-c424cb2ad05f"
        }
      ]
    },
    "modified": "2014-01-01T05:20:00.12345Z",
    "name": "SSL Notification Event Policy"
  }
}
```

- `errors` (`notification-policies-get-a-notification-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-policies-get-a-notification-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-policies-get-a-notification-policy.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result` (`notification-policies-get-a-notification-policy.response.4XX.result`; object, optional)
  - `alert_interval` (`notification-policies-get-a-notification-policy.response.4XX.result.alert_interval`; string, optional) — Optional specification of how often to re-alert from the same incident, not support on all alert types.
    - example: `"30m"`
  - `alert_type` (`notification-policies-get-a-notification-policy.response.4XX.result.alert_type`; string, optional) — Refers to which event will trigger a Notification dispatch. You can use the endpoint to get available alert types which then will give you a list of possible values. This enum lists every alert type, not the ones a given account can create, since some types depend on entitlements or account type. To get the alert types an account can create, call `GET /accounts/{account_id}/alerting/v3/available_alerts`.
    - one of `"abuse_report_alert"`, `"access_custom_certificate_expiration_type"`, `"advanced_ddos_attack_l4_alert"`, `"advanced_ddos_attack_l7_alert"`, `"advanced_http_alert_error"`, `"attack_lifecycle"`, `"bgp_advertisement_change"`, `"bgp_hijack_notification"`, `"billing_budget_alert"`, `"billing_usage_alert"`, `"block_notification_block_removed"`, `"block_notification_new_block"`, `"block_notification_review_rejected"`, `"bot_traffic_basic_alert"`, `"brand_protection_alert"`, `"brand_protection_digest"`, `"casb_weekly_digest"`, `"clickhouse_alert_fw_anomaly"`, `"clickhouse_alert_fw_ent_anomaly"`, `"closed_port_scan_alert"`, `"cloudforce_one_request_notification"`, `"cmd_managed_defense_notification"`, `"cni_maintenance_notification"`, `"containers_security_alert"`, `"custom_analytics"`, `"custom_bot_detection_alert"`, `"custom_ssl_certificate_event_type"`, `"dedicated_ssl_certificate_event_type"`, `"device_connectivity_anomaly_alert"`, `"dex_device_connectivity_alert"`, `"dex_synthetic_test_availability_alert"`, `"dex_synthetic_test_latency_alert"`, `"dos_attack_l4"`, `"dos_attack_l7"`, `"executive_communications"`, `"expiring_service_token_alert"`, `"failing_logpush_job_disabled_alert"`, `"fbm_auto_advertisement"`, `"fbm_dosd_attack"`, `"fbm_volumetric_attack"`, `"health_check_status_notification"`, `"hostname_aop_custom_certificate_expiration_type"`, `"http_alert_edge_error"`, `"http_alert_origin_error"`, `"image_notification"`, `"image_resizing_notification"`, `"incident_alert"`, `"leaked_service_token_alert"`, `"load_balancing_health_alert"`, `"load_balancing_pool_enablement_alert"`, `"log_explorer_ingest_rate_limit"`, `"log_explorer_scheduled_query_results_alert"`, `"logo_match_alert"`, `"magic_endpoint_healthcheck_alert"`, `"magic_tunnel_health_check_event"`, `"magic_wan_tunnel_health"`, `"maintenance_event_notification"`, `"mtls_certificate_store_certificate_expiration_type"`, `"open_port_scan_alert"`, `"pages_event_alert"`, `"radar_notification"`, `"real_origin_monitoring"`, `"scriptmonitor_alert_new_code_change_detections"`, `"scriptmonitor_alert_new_hosts"`, `"scriptmonitor_alert_new_malicious_hosts"`, `"scriptmonitor_alert_new_malicious_scripts"`, `"scriptmonitor_alert_new_malicious_url"`, `"scriptmonitor_alert_new_max_length_resource_url"`, `"scriptmonitor_alert_new_resources"`, `"secondary_dns_all_primaries_failing"`, `"secondary_dns_primaries_failing"`, `"secondary_dns_warning"`, `"secondary_dns_zone_successfully_updated"`, `"secondary_dns_zone_validation_warning"`, `"security_insights_alert"`, `"sentinel_alert"`, `"stakeout_credential_leak_alert"`, `"stakeout_saved_query_daily_digest_alert"`, `"stakeout_saved_query_immediate_alert"`, `"stream_live_notifications"`, `"synthetic_test_latency_alert"`, `"synthetic_test_low_availability_alert"`, `"traffic_anomalies_alert"`, `"tunnel_health_event"`, `"tunnel_update_event"`, `"universal_ssl_event_type"`, `"web_analytics_metrics_update"`, `"workers_for_platforms_security_alert"`, `"workers_observability_alert"`, `"workers_observability_real_time_issue"`, `"zone_aop_custom_certificate_expiration_type"` · example: `"universal_ssl_event_type"`
  - `created` (`notification-policies-get-a-notification-policy.response.4XX.result.created`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`notification-policies-get-a-notification-policy.response.4XX.result.description`; string, optional) — Optional description for the Notification policy.
    - example: `"Something describing the policy."`
  - `enabled` (`notification-policies-get-a-notification-policy.response.4XX.result.enabled`; boolean, optional) — Whether or not the Notification policy is enabled.
    - default: `true` · example: `true`
  - `filters` (`notification-policies-get-a-notification-policy.response.4XX.result.filters`; object, optional) — Optional filters that allow you to be alerted only on a subset of events for that alert type based on some criteria. This is only available for select alert types. See alert type documentation for more details.
    - example: `{"slo":["99.9"]}`
    - `actions` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.actions`; array of string, optional) — Usage depends on specific alert type
    - `affected_asns` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.affected_asns`; array of string, optional) — Used for configuring radar_notification
    - `affected_components` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.affected_components`; array of string, optional) — Used for configuring incident_alert
      - example: `"4c231tkdlpcl"`
    - `affected_locations` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.affected_locations`; array of string, optional) — Used for configuring radar_notification
    - `airport_code` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.airport_code`; array of string, optional) — Used for configuring maintenance_event_notification
    - `alert_trigger_preferences` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.alert_trigger_preferences`; array of string, optional) — Usage depends on specific alert type
    - `alert_trigger_preferences_long_window` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.alert_trigger_preferences_long_window`; array of string, optional) — Usage depends on specific alert type. Takes at most one value, a duration such as `4h`. custom_analytics requires it when alert_trigger_preferences is slo, zscore_spike, zscore_drop or zscore_spike_and_drop. There it must be at most 24h, and for the z-score types at least six times alert_trigger_preferences_short_window.
      - example: `["4h"]`
    - `alert_trigger_preferences_minimum_threshold` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.alert_trigger_preferences_minimum_threshold`; array of string, optional) — Usage depends on specific alert type. Takes at most one value, a number as a string.
    - `alert_trigger_preferences_operator` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.alert_trigger_preferences_operator`; array of string, optional) — Used for configuring custom_analytics, which requires it. Takes exactly one value, the operator that compares the result with alert_trigger_preferences_value. It must be `<` unless alert_trigger_preferences is threshold.
      - one of `"<"`, `">"`, `"<="`, `">="`, `"=="`, `"!="` · example: `[">"]`
    - `alert_trigger_preferences_short_window` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.alert_trigger_preferences_short_window`; array of string, optional) — Usage depends on specific alert type. Takes at most one value, a duration such as `5m`. custom_analytics requires it, and it must be at least 1m there. queues_lag_alert requires it, at least 5m.
      - example: `["5m"]`
    - `alert_trigger_preferences_value` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.alert_trigger_preferences_value`; array of string, optional) — Usage depends on specific alert type
    - `check_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.check_id`; array of string, optional) — Used for configuring magic_endpoint_healthcheck_alert. Takes one or more health check IDs, each a UUID. That alert type requires check_id together with alert_trigger_preferences set to slo, a numeric alert_trigger_preferences_value, and selectors set to failures.
      - format: `uuid` · example: `["699d9864-2c56-4d2e-855e-9661899b7252"]`
    - `enabled` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.enabled`; array of string, optional) — Used for configuring load_balancing_pool_enablement_alert
    - `environment` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.environment`; array of string, optional) — Used for configuring pages_event_alert
    - `event` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.event`; array of string, optional) — Used for configuring pages_event_alert
    - `event_source` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.event_source`; array of string, optional) — Used for configuring load_balancing_health_alert
    - `event_type` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.event_type`; array of string, optional) — Usage depends on specific alert type
    - `execution_interval` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.execution_interval`; array of string, optional) — Used for configuring custom_analytics when source is sql_api. Other sources reject it. Takes at most one value, how often the query runs, as a duration in whole seconds such as `5m`. It can't be shorter than the minimum for the query, which is 1m, or 10m for Log Explorer datasets. If it's omitted, the API sets it to that minimum.
      - example: `["5m"]`
    - `group_by` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.group_by`; array of string, optional) — Usage depends on specific alert type
    - `health_check_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.health_check_id`; array of string, optional) — Used for configuring health_check_status_notification
    - `incident_impact` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.incident_impact`; array of string, optional) — Used for configuring incident_alert
      - one of `"INCIDENT_IMPACT_NONE"`, `"INCIDENT_IMPACT_MINOR"`, `"INCIDENT_IMPACT_MAJOR"`, `"INCIDENT_IMPACT_CRITICAL"`
    - `input_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.input_id`; array of string, optional) — Used for configuring stream_live_notifications
    - `insight_class` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.insight_class`; array of string, optional) — Used for configuring security_insights_alert
    - `limit` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.limit`; array of string, optional) — Used for configuring billing_usage_alert
    - `logo_tag` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.logo_tag`; array of string, optional) — Used for configuring logo_match_alert
    - `megabits_per_second` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.megabits_per_second`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `new_health` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.new_health`; array of string, optional) — Used for configuring load_balancing_health_alert
    - `new_status` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.new_status`; array of string, optional) — Used for configuring tunnel_health_event
    - `packets_per_second` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.packets_per_second`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `pool_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.pool_id`; array of string, optional) — Usage depends on specific alert type
    - `pop_names` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.pop_names`; array of string, optional) — Usage depends on specific alert type
    - `product` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.product`; array of string, optional) — Used for configuring billing_usage_alert
    - `project_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.project_id`; array of string, optional) — Used for configuring pages_event_alert
    - `protocol` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.protocol`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `query_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.query_id`; array of string, optional) — Used for configuring stakeout_saved_query_daily_digest_alert and stakeout_saved_query_immediate_alert, which require it. Takes exactly one value, the saved query ID.
    - `query_tag` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.query_tag`; array of string, optional) — Usage depends on specific alert type
    - `requests_per_second` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.requests_per_second`; array of string, optional) — Used for configuring advanced_ddos_attack_l7_alert
    - `selectors` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.selectors`; array of string, optional) — Usage depends on specific alert type
    - `services` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.services`; array of string, optional) — Used for configuring clickhouse_alert_fw_ent_anomaly
    - `slo` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.slo`; array of string, optional) — Usage depends on specific alert type
    - `source` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.source`; array of string, optional) — Used for configuring custom_analytics, which requires it. Takes exactly one value, the dataset the alert queries.
      - one of `"workers_analytics_engine"`, `"sql_api"` · example: `["sql_api"]`
    - `status` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.status`; array of string, optional) — Used for configuring health_check_status_notification
    - `target_hostname` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.target_hostname`; array of string, optional) — Used for configuring advanced_ddos_attack_l7_alert
    - `target_ip` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.target_ip`; array of string, optional) — Used for configuring advanced_ddos_attack_l4_alert
    - `target_zone_name` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.target_zone_name`; array of string, optional) — Used for configuring advanced_ddos_attack_l7_alert
    - `token_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.token_id`; array of string, optional) — Access service token IDs to include for expiring_service_token_alert. Omit this property to include all current and future service tokens.
      - minLength: `1` · pattern: `\S`
    - `total_spend_dollars` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.total_spend_dollars`; array of string, optional) — Used for configuring billing_budget_alert. Takes exactly one value, the budget threshold in US dollars, as a string greater than zero.
      - example: `["100"]`
    - `traffic_exclusions` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.traffic_exclusions`; array of string, optional) — Used for configuring traffic_anomalies_alert
      - one of `"security_events"`
    - `tunnel_id` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.tunnel_id`; array of string, optional) — Used for configuring tunnel_health_event
    - `tunnel_name` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.tunnel_name`; array of string, optional) — Usage depends on specific alert type
    - `type` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.type`; array of string, optional) — Usage depends on specific alert type
    - `where` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.where`; array of string, optional) — Usage depends on specific alert type
    - `zones` (`notification-policies-get-a-notification-policy.response.4XX.result.filters.zones`; array of string, optional) — Usage depends on specific alert type
  - `id` (`notification-policies-get-a-notification-policy.response.4XX.result.id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `mechanisms` (`notification-policies-get-a-notification-policy.response.4XX.result.mechanisms`; object, optional) — List of IDs that will be used when dispatching a notification. IDs for email type will be the email address.
    - example: `{"email":[{"id":"test@example.com"}],"pagerduty":[{"id":"e8133a15-00a4-4d69-aec1-32f70c51f6e5"}],"webhooks":[{"id":"14cc1190-5d2b-4b98-a696-c424cb2ad05f"}]}`
    - `email` (`notification-policies-get-a-notification-policy.response.4XX.result.mechanisms.email`; array of object, optional)
      - `id` (`notification-policies-get-a-notification-policy.response.4XX.result.mechanisms.email.id`; string, optional) — The email address
    - `pagerduty` (`notification-policies-get-a-notification-policy.response.4XX.result.mechanisms.pagerduty`; array of object, optional)
      - `id` (`notification-policies-get-a-notification-policy.response.4XX.result.mechanisms.pagerduty.id`; string, optional) — UUID
        - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
    - `webhooks` (`notification-policies-get-a-notification-policy.response.4XX.result.mechanisms.webhooks`; array of object, optional)
      - `id` (`notification-policies-get-a-notification-policy.response.4XX.result.mechanisms.webhooks.id`; string, optional) — UUID
        - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
  - `modified` (`notification-policies-get-a-notification-policy.response.4XX.result.modified`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`notification-policies-get-a-notification-policy.response.4XX.result.name`; string, optional) — Name of the policy.
    - example: `"SSL Notification Event Policy"`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/policies/methods/get/index.md
