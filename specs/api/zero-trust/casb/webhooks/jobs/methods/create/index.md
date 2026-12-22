---
title: "Create webhook jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create webhook jobs

Path: API Reference › Zero Trust › CASB › Webhooks › Jobs

`POST /accounts/{account_id}/data-security/posture/webhooks/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/webhooks/jobs`

Creates webhook jobs to send a finding instance to one or more configured webhooks.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CreateWebhookJobs.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

_Required._

- `finding_instance_ids` (`CreateWebhookJobs.finding_instance_ids`; array of string, required) — Array of finding instance IDs to send to the webhooks.
  - format: `uuid` · example: `["770e8400-e29b-41d4-a716-446655440002","660e8400-e29b-41d4-a716-446655440001"]`
- `webhook_ids` (`CreateWebhookJobs.webhook_ids`; array of string, required) — Array of webhook IDs to trigger jobs for.
  - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000","660e8400-e29b-41d4-a716-446655440001"]`

## Example request

```json
{
  "finding_instance_ids": [
    "770e8400-e29b-41d4-a716-446655440002",
    "660e8400-e29b-41d4-a716-446655440001"
  ],
  "webhook_ids": [
    "550e8400-e29b-41d4-a716-446655440000",
    "660e8400-e29b-41d4-a716-446655440001"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb webhooks jobs create \
    --finding-instance-ids <finding-instance-ids> \
    --webhook-ids <webhook-ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/webhooks/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"finding_instance_ids":["770e8400-e29b-41d4-a716-446655440002","660e8400-e29b-41d4-a716-446655440001"],"webhook_ids":["550e8400-e29b-41d4-a716-446655440000","660e8400-e29b-41d4-a716-446655440001"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.zeroTrust.casb.posture.webhooks.jobs.create({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
  finding_instance_ids: [
    '770e8400-e29b-41d4-a716-446655440002',
    '660e8400-e29b-41d4-a716-446655440001',
  ],
  webhook_ids: ['550e8400-e29b-41d4-a716-446655440000', '660e8400-e29b-41d4-a716-446655440001'],
});

console.log(job.created);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
job = client.zero_trust.casb.posture.webhooks.jobs.create(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    finding_instance_ids=["770e8400-e29b-41d4-a716-446655440002", "660e8400-e29b-41d4-a716-446655440001"],
    webhook_ids=["550e8400-e29b-41d4-a716-446655440000", "660e8400-e29b-41d4-a716-446655440001"],
)
print(job.created)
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
  job, err := client.ZeroTrust.Casb.Posture.Webhooks.Jobs.New(context.TODO(), zero_trust.CasbPostureWebhookJobNewParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    FindingInstanceIDs: cloudflare.F([]string{"770e8400-e29b-41d4-a716-446655440002", "660e8400-e29b-41d4-a716-446655440001"}),
    WebhookIDs: cloudflare.F([]string{"550e8400-e29b-41d4-a716-446655440000", "660e8400-e29b-41d4-a716-446655440001"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", job.Created)
}

```

## Responses

### 200

OK: Webhook jobs successfully created

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": [
      {
        "asset_data": {},
        "created_at": "2025-07-07T18:39:13.123456Z",
        "failure_details": {},
        "failure_reason": "Permission Denied",
        "id": "c416bc38-75db-425f-ae25-c37b5df5c37f",
        "integration_id": "9f8e7d6c-5b4a-3210-fedc-ba0987654321",
        "last_updated_at": "2025-07-07T18:39:13.123456Z",
        "parameters": {
          "finding_instance_id": "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"
        },
        "status": "pending",
        "triggered_by_actor": "user",
        "triggered_by_id": "user@example.com",
        "webhook_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
      }
    ],
    "failed": [
      {
        "error": "Failed to create webhook job",
        "finding_instance_id": "2e6b4c8a-9d1f-4e3b-8c7a-5f9e2d1a6b4c",
        "webhook_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
      }
    ]
  }
}
```

- `errors` (`CreateWebhookJobs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.200.errors.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateWebhookJobs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.200.messages.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateWebhookJobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`CreateWebhookJobs.response.200.result`; object, required)
  - `created` (`CreateWebhookJobs.response.200.result.created`; array of object, required) — Successfully created webhook jobs.
    - `asset_data` (`CreateWebhookJobs.response.200.result.created.asset_data`; object, required) — Asset data associated with this webhook job.
    - `created_at` (`CreateWebhookJobs.response.200.result.created.created_at`; string, required) — When the webhook job was created.
      - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
    - `id` (`CreateWebhookJobs.response.200.result.created.id`; string, required) — Unique identifier for the webhook job.
      - format: `uuid` · example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
    - `integration_id` (`CreateWebhookJobs.response.200.result.created.integration_id`; string, required) — ID of the integration.
      - format: `uuid` · example: `"9f8e7d6c-5b4a-3210-fedc-ba0987654321"`
    - `last_updated_at` (`CreateWebhookJobs.response.200.result.created.last_updated_at`; string, required) — When the webhook job was last updated.
      - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
    - `parameters` (`CreateWebhookJobs.response.200.result.created.parameters`; object, required) — Parameters for a webhook job.
      - `finding_instance_id` (`CreateWebhookJobs.response.200.result.created.parameters.finding_instance_id`; string, required) — ID of the finding instance.
        - format: `uuid` · example: `"3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"`
    - `status` (`CreateWebhookJobs.response.200.result.created.status`; string, required) — Status of a webhook job.
      - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`
    - `triggered_by_actor` (`CreateWebhookJobs.response.200.result.created.triggered_by_actor`; string, required) — Type of actor that triggered the webhook job.
      - one of `"user"`, `"account_token"`
    - `triggered_by_id` (`CreateWebhookJobs.response.200.result.created.triggered_by_id`; string, required) — ID of the actor that triggered the job.
      - example: `"user@example.com"`
    - `webhook_id` (`CreateWebhookJobs.response.200.result.created.webhook_id`; string, required) — ID of the webhook configuration.
      - format: `uuid` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
    - `failure_details` (`CreateWebhookJobs.response.200.result.created.failure_details`; object, optional) — Additional details about the failure.
    - `failure_reason` (`CreateWebhookJobs.response.200.result.created.failure_reason`; string, optional) — Reason for webhook job failure.
      - one of `"Permission Denied"`, `"Integration Unavailable"`, `"Service Temporarily Unavailable"`, `"System Error"`
  - `failed` (`CreateWebhookJobs.response.200.result.failed`; array of object, required) — Failed webhook job creation attempts.
    - `error` (`CreateWebhookJobs.response.200.result.failed.error`; string, required) — Error message describing the failure.
      - example: `"Failed to create webhook job"`
    - `finding_instance_id` (`CreateWebhookJobs.response.200.result.failed.finding_instance_id`; string, required) — ID of the finding instance that failed to create a webhook job.
      - format: `uuid` · example: `"2e6b4c8a-9d1f-4e3b-8c7a-5f9e2d1a6b4c"`
    - `webhook_id` (`CreateWebhookJobs.response.200.result.failed.webhook_id`; string, required) — ID of the webhook configuration.
      - format: `uuid` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

### 400

Bad Request: Invalid request parameters

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateWebhookJobs.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.400.errors.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateWebhookJobs.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.400.messages.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateWebhookJobs.response.400.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 401

Unauthorized: Authentication required

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateWebhookJobs.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.401.errors.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateWebhookJobs.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.401.messages.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateWebhookJobs.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateWebhookJobs.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.403.errors.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateWebhookJobs.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.403.messages.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateWebhookJobs.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 404

Not Found: Webhook or finding instance not found

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateWebhookJobs.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.404.errors.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateWebhookJobs.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.404.messages.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateWebhookJobs.response.404.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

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

- `Retry-After` (`CreateWebhookJobs.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`CreateWebhookJobs.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.429.errors.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateWebhookJobs.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateWebhookJobs.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateWebhookJobs.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateWebhookJobs.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateWebhookJobs.response.429.messages.source`; object, optional)
    - `pointer` (`CreateWebhookJobs.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateWebhookJobs.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/webhooks/jobs/methods/create/index.md
