---
title: "Get a finding instance using an instance ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a finding instance using an instance ID

Path: API Reference › Zero Trust › CASB › Findings › Instances

`GET /accounts/{account_id}/data-security/posture/findings/{finding_id}/instances/{instance_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/findings/{finding_id}/instances/{instance_id}`

Gets a security Finding instance by id.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetFindingInstance.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `finding_id` (`GetFindingInstance.path.finding_id`; string, required) — The `id` of a finding, as returned in each item of the List posture findings response. It is a base64-encoded identifier.
  - format: `byte`
- `instance_id` (`GetFindingInstance.path.instance_id`; string, required) — A uuid ID identifying this Finding instance.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust casb findings instances get <instance-id> \
    --finding-id <finding-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/findings/$FINDING_ID/instances/$INSTANCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const instance = await client.zeroTrust.casb.posture.findings.instances.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6', finding_id: 'U3RhaW5sZXNzIHJvY2tz' },
);

console.log(instance.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
instance = client.zero_trust.casb.posture.findings.instances.get(
    instance_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    finding_id="U3RhaW5sZXNzIHJvY2tz",
)
print(instance.id)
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
  instance, err := client.ZeroTrust.Casb.Posture.Findings.Instances.Get(
    context.TODO(),
    "U3RhaW5sZXNzIHJvY2tz",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureFindingInstanceGetParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", instance.ID)
}

```

## Responses

### 200

OK: Successful HTTP request

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "affliction_date": "2025-03-18T17:25:38.700541Z",
    "asset": {
      "external_id": "external-file-id-123",
      "id": "8a043daf-def4-403e-9d28-da2e93d9b824",
      "link": "https://slack-files.com/TYJH37DCK-E0238GG6B8-92fd5y5674",
      "name": "Public.svg"
    },
    "dlp_contexts": [
      {
        "created": "2025-03-18T17:25:38.695977Z",
        "deleted": "2025-03-18T17:25:38.695977Z",
        "entry_ids": [
          "21befc68-a297-4090-ac10-17a051b901cd",
          "d6dd1e16-f78c-401a-b564-45c4e44aa467"
        ],
        "id": "7653ff3a-d25e-4c10-8034-3460937c045b",
        "match_context_max_extent": 512,
        "match_context_min_extent": 1,
        "match_context_payload": {},
        "profile_id": "ab20a60b-21f2-4b13-ac98-24dcee27ac0e",
        "updated": "2025-03-18T17:25:38.695977Z"
      }
    ],
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "is_archived": false,
    "remediations": [
      {
        "created_at": "2025-03-18T18:30:15.123456Z",
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "stale": false,
        "status": "pending"
      }
    ],
    "webhooks": [
      {
        "latest_job": {
          "created_at": "2025-03-18T18:30:15.123456Z",
          "id": "123e4567-e89b-12d3-a456-426614174000",
          "stale": false,
          "status": "pending"
        },
        "webhook_id": "550e8400-e29b-41d4-a716-446655440000",
        "webhook_label": "Send to Gmail"
      }
    ]
  }
}
```

- `errors` (`GetFindingInstance.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingInstance.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingInstance.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingInstance.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingInstance.response.200.errors.source`; object, optional)
    - `pointer` (`GetFindingInstance.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFindingInstance.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingInstance.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingInstance.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingInstance.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingInstance.response.200.messages.source`; object, optional)
    - `pointer` (`GetFindingInstance.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFindingInstance.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`GetFindingInstance.response.200.result`; object, optional) — A specific instance of a security finding. In the API interface, we refer to the 'finding' table in our DB as finding instances, optimized for the p99 use case.
  - `affliction_date` (`GetFindingInstance.response.200.result.affliction_date`; string, required) — When this specific instance was identified.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700541Z"`
  - `asset` (`GetFindingInstance.response.200.result.asset`; object, required) — Asset information including metadata and categorization.
    - example: `{"external_id":"external-file-id-123","id":"8a043daf-def4-403e-9d28-da2e93d9b824","link":"https://slack-files.com/TYJH37DCK-E0238GG6B8-92fd5y5674","name":"Public.svg"}`
    - `category` (`GetFindingInstance.response.200.result.asset.category`; object, required) — Category information for an asset.
      - example: `{"id":"1a78cbf3-b98f-4289-b1f2-22db64130f4f","service":null,"type":"file","vendor":"Slack"}`
      - `service` (`GetFindingInstance.response.200.result.asset.category.service`; string, required, nullable) — The specific service within the vendor the asset is part of (often none). Example - AWS is the vendor, S3 is the service.
        - example: `"OneDrive"`
      - `type` (`GetFindingInstance.response.200.result.asset.category.type`; string, required) — The type of asset.
        - example: `"file"`
      - `vendor` (`GetFindingInstance.response.200.result.asset.category.vendor`; string, required) — The vendor the asset is part of.
        - example: `"Slack"`
      - `id` (`GetFindingInstance.response.200.result.asset.category.id`; string, optional) — Unique identifier for the asset category.
        - format: `uuid` · example: `"1a78cbf3-b98f-4289-b1f2-22db64130f4f"`
    - `external_id` (`GetFindingInstance.response.200.result.asset.external_id`; string, required) — External identifier from the source system.
      - maxLength: `512` · example: `"external-file-id-123"`
    - `fields` (`GetFindingInstance.response.200.result.asset.fields`; array of object, required) — The fields associated with the asset.
      - `name` (`GetFindingInstance.response.200.result.asset.fields.name`; string, required) — The name of the field.
        - example: `"File Name"`
      - `value` (`GetFindingInstance.response.200.result.asset.fields.value`; string, required) — The value of the field.
        - example: `"sensitive-document.xlsx"`
      - `link` (`GetFindingInstance.response.200.result.asset.fields.link`; string, optional, nullable) — Optional link associated with the field.
        - format: `uri` · example: `"https://example.com"`
    - `name` (`GetFindingInstance.response.200.result.asset.name`; string, required) — Human-readable name of the asset.
      - example: `"Public.svg"`
    - `id` (`GetFindingInstance.response.200.result.asset.id`; string, optional) — Unique identifier for the asset.
      - format: `uuid` · example: `"8a043daf-def4-403e-9d28-da2e93d9b824"`
    - `link` (`GetFindingInstance.response.200.result.asset.link`; string, optional, nullable) — Direct link to the asset.
      - format: `uri` · maxLength: `2048` · example: `"https://slack-files.com/TYJH37DCK-E0238GG6B8-92fd5y5674"`
    - `updated` (`GetFindingInstance.response.200.result.asset.updated`; string, optional) — Timestamp of the asset row version represented by this data.
      - format: `date-time` · example: `"2026-09-10T20:15:30.123456Z"`
  - `dlp_contexts` (`GetFindingInstance.response.200.result.dlp_contexts`; array of object, required) — DLP context information if this is a content finding.
    - `created` (`GetFindingInstance.response.200.result.dlp_contexts.created`; string, required) — When the DLP context was created.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `entry_ids` (`GetFindingInstance.response.200.result.dlp_contexts.entry_ids`; array of string, required) — DLP Entry IDs.
      - format: `uuid` · example: `["21befc68-a297-4090-ac10-17a051b901cd","d6dd1e16-f78c-401a-b564-45c4e44aa467"]`
    - `profile_id` (`GetFindingInstance.response.200.result.dlp_contexts.profile_id`; string, required) — DLP Profile ID.
      - format: `uuid` · example: `"ab20a60b-21f2-4b13-ac98-24dcee27ac0e"`
    - `updated` (`GetFindingInstance.response.200.result.dlp_contexts.updated`; string, required) — When the DLP context was last updated.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `deleted` (`GetFindingInstance.response.200.result.dlp_contexts.deleted`; string, optional, nullable) — When the DLP context was deleted.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `id` (`GetFindingInstance.response.200.result.dlp_contexts.id`; string, optional) — Unique identifier for the DLP context.
      - format: `uuid` · example: `"7653ff3a-d25e-4c10-8034-3460937c045b"`
    - `match_context_max_extent` (`GetFindingInstance.response.200.result.dlp_contexts.match_context_max_extent`; integer, optional, nullable) — DLP Right Boundary of match context.
      - maximum: `2147483647` · minimum: `0` · example: `512`
    - `match_context_min_extent` (`GetFindingInstance.response.200.result.dlp_contexts.match_context_min_extent`; integer, optional, nullable) — DLP Left Boundary of match context.
      - maximum: `2147483647` · minimum: `0` · example: `1`
    - `match_context_payload` (`GetFindingInstance.response.200.result.dlp_contexts.match_context_payload`; object, optional, nullable) — DLP Match context payload that matched the profile in question.
      - example: `{}`
  - `remediations` (`GetFindingInstance.response.200.result.remediations`; array of object, required) — A list of the 10 most recent remediation jobs for this finding instance, ordered by creation time (most recent first). The 'stale' field indicates whether the remediation job was created before the finding instance's affliction_date (true) or after it (false). If there has never been a remediation job for this finding instance, this field will be an empty array.
    - `created_at` (`GetFindingInstance.response.200.result.remediations.created_at`; string, required) — When the remediation job was created.
      - format: `date-time` · example: `"2025-03-18T18:30:15.123456Z"`
    - `id` (`GetFindingInstance.response.200.result.remediations.id`; string, required) — Unique identifier for the remediation job.
      - format: `uuid` · example: `"123e4567-e89b-12d3-a456-426614174000"`
    - `stale` (`GetFindingInstance.response.200.result.remediations.stale`; boolean, required) — Whether this remediation job is stale (created before the finding instance's affliction_date).
      - example: `false`
    - `status` (`GetFindingInstance.response.200.result.remediations.status`; string, required) — Status of a remediation job.
      - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
  - `webhooks` (`GetFindingInstance.response.200.result.webhooks`; array of object, required) — The most recent webhook job invocation for each webhook configuration associated with this finding instance. Each entry represents the latest job (any status) per webhook config. The 'stale' field indicates whether the job was invoked before the finding instance's current affliction_date. If no webhook jobs have been created, this field will be an empty array.
    - `latest_job` (`GetFindingInstance.response.200.result.webhooks.latest_job`; object, required) — The most recent webhook job for this webhook configuration.
      - `created_at` (`GetFindingInstance.response.200.result.webhooks.latest_job.created_at`; string, required) — When the webhook job was created.
        - format: `date-time` · example: `"2025-03-18T18:30:15.123456Z"`
      - `id` (`GetFindingInstance.response.200.result.webhooks.latest_job.id`; string, required) — Unique identifier for the webhook job.
        - format: `uuid` · example: `"123e4567-e89b-12d3-a456-426614174000"`
      - `stale` (`GetFindingInstance.response.200.result.webhooks.latest_job.stale`; boolean, required) — Whether this webhook job is stale (created before the finding instance's current affliction_date).
        - example: `false`
      - `status` (`GetFindingInstance.response.200.result.webhooks.latest_job.status`; string, required) — Current status of the webhook job.
        - one of `"pending"`, `"processing"`, `"completed"` · example: `"pending"`
    - `webhook_id` (`GetFindingInstance.response.200.result.webhooks.webhook_id`; string, required) — Unique identifier for the webhook configuration.
      - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
    - `webhook_label` (`GetFindingInstance.response.200.result.webhooks.webhook_label`; string, required) — Account-specified display label for the webhook configuration.
      - example: `"Send to Gmail"`
  - `id` (`GetFindingInstance.response.200.result.id`; string, optional) — Unique identifier for the finding instance.
    - format: `uuid` · example: `"497f6eca-6276-4993-bfeb-53cbbbba6f08"`
  - `is_archived` (`GetFindingInstance.response.200.result.is_archived`; boolean, optional) — Whether this finding instance has been archived.
    - default: `false` · example: `false`

### 400

Bad Request: Invalid request parameters

### 404

Not Found: Finding instance not found

### 429

Too Many Requests: the request was rate limited. Retry after the number of
seconds in the `Retry-After` header (always present; 1 when no more specific
delay is known).
Errors contain code 11024 (`posture.api.rate_limited`).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`GetFindingInstance.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`GetFindingInstance.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingInstance.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingInstance.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingInstance.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingInstance.response.429.errors.source`; object, optional)
    - `pointer` (`GetFindingInstance.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFindingInstance.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingInstance.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingInstance.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingInstance.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingInstance.response.429.messages.source`; object, optional)
    - `pointer` (`GetFindingInstance.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFindingInstance.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/findings/instances/methods/get/index.md
