---
title: "List instances of a finding"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List instances of a finding

Path: API Reference › Zero Trust › CASB › Findings › Instances

`GET /accounts/{account_id}/data-security/posture/findings/{finding_id}/instances`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/findings/{finding_id}/instances`

Lists all security finding instances for a given security finding.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListFindingInstances.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `finding_id` (`ListFindingInstances.path.finding_id`; string, required) — The `id` of a finding, as returned in each item of the List posture findings response. It is a base64-encoded identifier.
  - format: `byte`

## Query parameters

- `archived` (`ListFindingInstances.query.archived`; boolean, optional) — Archived
- `cursor` (`ListFindingInstances.query.cursor`; string, optional) — A cursor for pagination. Obtained from the `result_info.cursor` field of a previous response.
- `direction` (`ListFindingInstances.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"`
- `max_affliction_date` (`ListFindingInstances.query.max_affliction_date`; string, optional) — Filter to view findings that occurred on or before the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `min_affliction_date` (`ListFindingInstances.query.min_affliction_date`; string, optional) — Filter to view findings that occurred on or after the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `order` (`ListFindingInstances.query.order`; string, optional) — Which field to use when ordering the Finding's instances. When ordering by 'remediation.status', only the most recent non-stale remediation job is considered. Stale jobs (created before the instance's affliction_date) are treated as having no status for ordering purposes.
  - one of `"affliction_date"`, `"asset.name"`, `"remediation.status"`
- `page` (`ListFindingInstances.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`ListFindingInstances.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`
- `search` (`ListFindingInstances.query.search`; string, optional) — A search term.
- `remediation_statuses` (`ListFindingInstances.query.remediation_statuses`; array of string, optional) — Filter finding instances by most recent remediation job status. Supports multiple comma-separated values. Use 'none' to filter instances with no remediation jobs or instances where the most recent job is stale. Note: Stale jobs (created before the instance's affliction_date) are ignored for filtering purposes, but are still included in the 'remediations' array with stale=true.
  - example: `["pending","completed","none"]`
- `finding_instance_ids` (`ListFindingInstances.query.finding_instance_ids`; array of string, optional) — Filter finding instances by an array of finding instance IDs. Supports multiple comma-separated values.
  - example: `["c416bc38-75db-425f-ae25-c37b5df5c37f","b555bc38-75db-425f-ae25-c37b5df5c37f"]`
- `asset_ids` (`ListFindingInstances.query.asset_ids`; array of string, optional) — Filter finding instances by an array of asset IDs. Supports multiple comma-separated values.
  - example: `["c416bc38-75db-425f-ae25-c37b5df5c37f","qw45mm66-75db-425f-ae25-c37b5df5c37f"]`

## Code samples

### cf CLI

```cf
cf zero-trust casb findings instances list \
    --finding-id <finding-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/findings/$FINDING_ID/instances \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const instanceListResponse of client.zeroTrust.casb.posture.findings.instances.list(
  'U3RhaW5sZXNzIHJvY2tz',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6' },
)) {
  console.log(instanceListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.findings.instances.list(
    finding_id="U3RhaW5sZXNzIHJvY2tz",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Casb.Posture.Findings.Instances.List(
    context.TODO(),
    "U3RhaW5sZXNzIHJvY2tz",
    zero_trust.CasbPostureFindingInstanceListParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result_info": {
    "count": 1,
    "cursor": "eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9",
    "next": "http://example.com",
    "page": 1,
    "per_page": 20,
    "previous": "http://example.com",
    "total_count": 2000
  },
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`ListFindingInstances.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingInstances.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingInstances.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingInstances.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingInstances.response.200.errors.source`; object, optional)
    - `pointer` (`ListFindingInstances.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindingInstances.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingInstances.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingInstances.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingInstances.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingInstances.response.200.messages.source`; object, optional)
    - `pointer` (`ListFindingInstances.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `result_info` (`ListFindingInstances.response.200.result_info`; object, required) — Pagination and result information.
  - `count` (`ListFindingInstances.response.200.result_info.count`; integer, optional) — Total number of results for the requested service.
    - example: `1`
  - `cursor` (`ListFindingInstances.response.200.result_info.cursor`; string, optional, nullable) — Cursor for cursor-based pagination.
    - example: `"eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9"`
  - `next` (`ListFindingInstances.response.200.result_info.next`; string, optional, nullable) — URL to the next page of results.
    - format: `uri`
  - `page` (`ListFindingInstances.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ListFindingInstances.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `previous` (`ListFindingInstances.response.200.result_info.previous`; string, optional, nullable) — URL to the previous page of results.
    - format: `uri`
  - `total_count` (`ListFindingInstances.response.200.result_info.total_count`; integer, optional) — Total results available without any search parameters.
    - example: `2000`
- `success` (`ListFindingInstances.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListFindingInstances.response.200.result`; array of object, optional) — Array of finding instance objects.
  - `affliction_date` (`ListFindingInstances.response.200.result.affliction_date`; string, required) — When this specific instance was identified.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700541Z"`
  - `asset` (`ListFindingInstances.response.200.result.asset`; object, required) — Asset information including metadata and categorization.
    - example: `{"external_id":"external-file-id-123","id":"8a043daf-def4-403e-9d28-da2e93d9b824","link":"https://slack-files.com/TYJH37DCK-E0238GG6B8-92fd5y5674","name":"Public.svg"}`
    - `category` (`ListFindingInstances.response.200.result.asset.category`; object, required) — Category information for an asset.
      - example: `{"id":"1a78cbf3-b98f-4289-b1f2-22db64130f4f","service":null,"type":"file","vendor":"Slack"}`
      - `service` (`ListFindingInstances.response.200.result.asset.category.service`; string, required, nullable) — The specific service within the vendor the asset is part of (often none). Example - AWS is the vendor, S3 is the service.
        - example: `"OneDrive"`
      - `type` (`ListFindingInstances.response.200.result.asset.category.type`; string, required) — The type of asset.
        - example: `"file"`
      - `vendor` (`ListFindingInstances.response.200.result.asset.category.vendor`; string, required) — The vendor the asset is part of.
        - example: `"Slack"`
      - `id` (`ListFindingInstances.response.200.result.asset.category.id`; string, optional) — Unique identifier for the asset category.
        - format: `uuid` · example: `"1a78cbf3-b98f-4289-b1f2-22db64130f4f"`
    - `external_id` (`ListFindingInstances.response.200.result.asset.external_id`; string, required) — External identifier from the source system.
      - maxLength: `512` · example: `"external-file-id-123"`
    - `fields` (`ListFindingInstances.response.200.result.asset.fields`; array of object, required) — The fields associated with the asset.
      - `name` (`ListFindingInstances.response.200.result.asset.fields.name`; string, required) — The name of the field.
        - example: `"File Name"`
      - `value` (`ListFindingInstances.response.200.result.asset.fields.value`; string, required) — The value of the field.
        - example: `"sensitive-document.xlsx"`
      - `link` (`ListFindingInstances.response.200.result.asset.fields.link`; string, optional, nullable) — Optional link associated with the field.
        - format: `uri` · example: `"https://example.com"`
    - `name` (`ListFindingInstances.response.200.result.asset.name`; string, required) — Human-readable name of the asset.
      - example: `"Public.svg"`
    - `id` (`ListFindingInstances.response.200.result.asset.id`; string, optional) — Unique identifier for the asset.
      - format: `uuid` · example: `"8a043daf-def4-403e-9d28-da2e93d9b824"`
    - `link` (`ListFindingInstances.response.200.result.asset.link`; string, optional, nullable) — Direct link to the asset.
      - format: `uri` · maxLength: `2048` · example: `"https://slack-files.com/TYJH37DCK-E0238GG6B8-92fd5y5674"`
    - `updated` (`ListFindingInstances.response.200.result.asset.updated`; string, optional) — Timestamp of the asset row version represented by this data.
      - format: `date-time` · example: `"2026-09-10T20:15:30.123456Z"`
  - `dlp_contexts` (`ListFindingInstances.response.200.result.dlp_contexts`; array of object, required) — DLP context information if this is a content finding.
    - `created` (`ListFindingInstances.response.200.result.dlp_contexts.created`; string, required) — When the DLP context was created.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `entry_ids` (`ListFindingInstances.response.200.result.dlp_contexts.entry_ids`; array of string, required) — DLP Entry IDs.
      - format: `uuid` · example: `["21befc68-a297-4090-ac10-17a051b901cd","d6dd1e16-f78c-401a-b564-45c4e44aa467"]`
    - `profile_id` (`ListFindingInstances.response.200.result.dlp_contexts.profile_id`; string, required) — DLP Profile ID.
      - format: `uuid` · example: `"ab20a60b-21f2-4b13-ac98-24dcee27ac0e"`
    - `updated` (`ListFindingInstances.response.200.result.dlp_contexts.updated`; string, required) — When the DLP context was last updated.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `deleted` (`ListFindingInstances.response.200.result.dlp_contexts.deleted`; string, optional, nullable) — When the DLP context was deleted.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `id` (`ListFindingInstances.response.200.result.dlp_contexts.id`; string, optional) — Unique identifier for the DLP context.
      - format: `uuid` · example: `"7653ff3a-d25e-4c10-8034-3460937c045b"`
    - `match_context_max_extent` (`ListFindingInstances.response.200.result.dlp_contexts.match_context_max_extent`; integer, optional, nullable) — DLP Right Boundary of match context.
      - maximum: `2147483647` · minimum: `0` · example: `512`
    - `match_context_min_extent` (`ListFindingInstances.response.200.result.dlp_contexts.match_context_min_extent`; integer, optional, nullable) — DLP Left Boundary of match context.
      - maximum: `2147483647` · minimum: `0` · example: `1`
    - `match_context_payload` (`ListFindingInstances.response.200.result.dlp_contexts.match_context_payload`; object, optional, nullable) — DLP Match context payload that matched the profile in question.
      - example: `{}`
  - `remediations` (`ListFindingInstances.response.200.result.remediations`; array of object, required) — A list of the 10 most recent remediation jobs for this finding instance, ordered by creation time (most recent first). The 'stale' field indicates whether the remediation job was created before the finding instance's affliction_date (true) or after it (false). If there has never been a remediation job for this finding instance, this field will be an empty array.
    - `created_at` (`ListFindingInstances.response.200.result.remediations.created_at`; string, required) — When the remediation job was created.
      - format: `date-time` · example: `"2025-03-18T18:30:15.123456Z"`
    - `id` (`ListFindingInstances.response.200.result.remediations.id`; string, required) — Unique identifier for the remediation job.
      - format: `uuid` · example: `"123e4567-e89b-12d3-a456-426614174000"`
    - `stale` (`ListFindingInstances.response.200.result.remediations.stale`; boolean, required) — Whether this remediation job is stale (created before the finding instance's affliction_date).
      - example: `false`
    - `status` (`ListFindingInstances.response.200.result.remediations.status`; string, required) — Status of a remediation job.
      - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
  - `webhooks` (`ListFindingInstances.response.200.result.webhooks`; array of object, required) — The most recent webhook job invocation for each webhook configuration associated with this finding instance. Each entry represents the latest job (any status) per webhook config. The 'stale' field indicates whether the job was invoked before the finding instance's current affliction_date. If no webhook jobs have been created, this field will be an empty array.
    - `latest_job` (`ListFindingInstances.response.200.result.webhooks.latest_job`; object, required) — The most recent webhook job for this webhook configuration.
      - `created_at` (`ListFindingInstances.response.200.result.webhooks.latest_job.created_at`; string, required) — When the webhook job was created.
        - format: `date-time` · example: `"2025-03-18T18:30:15.123456Z"`
      - `id` (`ListFindingInstances.response.200.result.webhooks.latest_job.id`; string, required) — Unique identifier for the webhook job.
        - format: `uuid` · example: `"123e4567-e89b-12d3-a456-426614174000"`
      - `stale` (`ListFindingInstances.response.200.result.webhooks.latest_job.stale`; boolean, required) — Whether this webhook job is stale (created before the finding instance's current affliction_date).
        - example: `false`
      - `status` (`ListFindingInstances.response.200.result.webhooks.latest_job.status`; string, required) — Current status of the webhook job.
        - one of `"pending"`, `"processing"`, `"completed"` · example: `"pending"`
    - `webhook_id` (`ListFindingInstances.response.200.result.webhooks.webhook_id`; string, required) — Unique identifier for the webhook configuration.
      - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
    - `webhook_label` (`ListFindingInstances.response.200.result.webhooks.webhook_label`; string, required) — Account-specified display label for the webhook configuration.
      - example: `"Send to Gmail"`
  - `id` (`ListFindingInstances.response.200.result.id`; string, optional) — Unique identifier for the finding instance.
    - format: `uuid` · example: `"497f6eca-6276-4993-bfeb-53cbbbba6f08"`
  - `is_archived` (`ListFindingInstances.response.200.result.is_archived`; boolean, optional) — Whether this finding instance has been archived.
    - default: `false` · example: `false`

### 400

Bad Request: Invalid request parameters

### 404

Not Found: Finding not found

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

- `Retry-After` (`ListFindingInstances.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListFindingInstances.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingInstances.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingInstances.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingInstances.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingInstances.response.429.errors.source`; object, optional)
    - `pointer` (`ListFindingInstances.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindingInstances.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindingInstances.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindingInstances.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindingInstances.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindingInstances.response.429.messages.source`; object, optional)
    - `pointer` (`ListFindingInstances.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListFindingInstances.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/findings/instances/methods/list/index.md
