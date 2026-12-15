---
title: "List fields"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List fields

Path: API Reference › Logpush › Account Datasets › Fields

`GET /{account_or_zone}/{account_or_zone_id}/logpush/datasets/{dataset_id}/fields`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logpush/datasets/{dataset_id}/fields`

Lists all fields available for a dataset. The response result is. an object with key-value pairs, where keys are field names, and values are descriptions.

Accepted token permissions (at least one required): `Logs Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `dataset_id` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.path.dataset_id`; string, required) — Name of the dataset. A list of supported datasets can be found on the [Developer Docs](https://developers.cloudflare.com/logs/reference/log-fields/).
  - one of `"access_requests"`, `"account_abuse_protection_events"`, `"ai_gateway_events"`, `"audit_logs"`, `"audit_logs_v2"`, `"biso_user_actions"`, `"casb_findings"`, `"device_posture_results"`, `"dex_application_tests"`, `"dex_device_state_events"`, `"dlp_forensic_copies"`, `"dns_firewall_logs"`, `"dns_logs"`, `"email_security_alerts"`, `"email_security_post_delivery_events"`, `"firewall_events"`, `"gateway_dns"`, `"gateway_http"`, `"gateway_network"`, `"http_requests"`, `"ipsec_logs"`, `"magic_bgp_logs"`, `"magic_ids_detections"`, `"mcp_portal_logs"`, `"mnm_flow_logs"`, `"nel_reports"`, `"network_analytics_logs"`, `"page_shield_events"`, `"sinkhole_http_logs"`, `"spectrum_events"`, `"ssh_logs"`, `"turnstile_events"`, `"warp_config_changes"`, `"warp_toggle_changes"`, `"websocket_analytics"`, `"workers_trace_events"`, `"zaraz_events"`, `"zero_trust_network_sessions"`, `"zero_trust_risk_events"` · default: `"http_requests"` · example: `"gateway_dns"`
- `account_or_zone_id` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf logpush account-datasets fields get <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logpush/datasets/$DATASET_ID/fields \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const field = await client.logpush.datasets.fields.get('gateway_dns', { account_id: 'account_id' });

console.log(field);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
field = client.logpush.datasets.fields.get(
    dataset_id="gateway_dns",
    account_id="account_id",
)
print(field)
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
  field, err := client.Logpush.Datasets.Fields.Get(
    context.TODO(),
    logpush.DatasetFieldGetParamsDatasetIDGatewayDNS,
    logpush.DatasetFieldGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", field)
}

```

### Terraform

```terraform
data "cloudflare_logpush_dataset_field" "example_logpush_dataset_field" {
  dataset_id = "gateway_dns"
  account_id = "account_id"
  zone_id = "zone_id"
}
```

## Responses

### 200

List fields response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "property1": "string",
    "property2": "string"
  }
}
```

- `errors` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.errors.message`; string, required)
  - `documentation_url` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.errors.source`; object, optional)
    - `pointer` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.messages.message`; string, required)
  - `documentation_url` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.messages.source`; object, optional)
    - `pointer` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.messages.source.pointer`; string, optional)
- `success` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.200.result`; map of string, optional)

### 4XX

List fields response failure.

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

- `errors` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-accounts-account_id-logpush-datasets-dataset_id-fields.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/account-datasets/fields/methods/get/index.md
