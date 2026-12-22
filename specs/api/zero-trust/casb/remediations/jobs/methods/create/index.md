---
title: "Creates remediation jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates remediation jobs

Path: API Reference › Zero Trust › CASB › Remediations › Jobs

`POST /accounts/{account_id}/data-security/posture/remediations/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/remediations/jobs`

Create one or more remediation jobs tied to a specific Cloudflare Account.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CreateRemediationJobs.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

- `finding_instance_ids` (`CreateRemediationJobs.finding_instance_ids`; array of string, required) — UUIDs identifying Finding Instances.
  - format: `uuid` · example: `["3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e","ab7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d7g"]`
- `remediation_type_id` (`CreateRemediationJobs.remediation_type_id`; string, required) — A UUID identifying this Remediation Type.
  - format: `uuid` · example: `"5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"`

## Example request

```json
{
  "finding_instance_ids": [
    "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e",
    "ab7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d7g"
  ],
  "remediation_type_id": "5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb remediations jobs create \
    --finding-instance-ids <finding-instance-ids> \
    --remediation-type-id <remediation-type-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/remediations/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"finding_instance_ids":["3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e","ab7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d7g"],"remediation_type_id":"5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.zeroTrust.casb.posture.remediations.jobs.create({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
  finding_instance_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'],
  remediation_type_id: '5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a',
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
job = client.zero_trust.casb.posture.remediations.jobs.create(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    finding_instance_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
    remediation_type_id="5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a",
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
  job, err := client.ZeroTrust.Casb.Posture.Remediations.Jobs.New(context.TODO(), zero_trust.CasbPostureRemediationJobNewParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    FindingInstanceIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
    RemediationTypeID: cloudflare.F("5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", job.Created)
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
  "result": {
    "created": [
      {
        "asset": {
          "category": {
            "service": "OneDrive",
            "type": "SaaS",
            "vendor": "Google Workspace"
          },
          "external_id": "c416bc38-75db-425f-ae25-c37b5df5c37f",
          "fields": [
            {
              "link": "https://dashboard.microsoft.com/files/details",
              "name": "File Name",
              "value": "sensitive-document.xlsx"
            }
          ],
          "id": "a1b2c3d4-5678-9abc-def0-123456789abc",
          "link": "https://dashboard.microsoft.com/files/details",
          "name": "Microsoft File Publicly Accessible"
        },
        "created_at": "2025-07-07T18:39:13.123456Z",
        "finding_id": "MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo=",
        "finding_instance_id": "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e",
        "finding_type_id": "775c5f38-efcf-4b2b-93db-8428979eb6a2",
        "finding_type_name": "Microsoft: File publicly accessible with edit access",
        "id": "c416bc38-75db-425f-ae25-c37b5df5c37f",
        "integration_name": "Microsoft",
        "last_updated": "2025-07-07T18:39:13.123456Z",
        "remediation_type": "Remove publicly accessible edit url",
        "status": "pending",
        "triggered_by_actor": "user",
        "triggered_by_id": "0123456789abcdef0123456789abcdef",
        "triggered_by_user": "user@example.com"
      }
    ],
    "failed": [
      {
        "error": "Failed to create remediation job",
        "finding_instance_id": "2e6b4c8a-9d1f-4e3b-8c7a-5f9e2d1a6b4c"
      }
    ]
  },
  "success": true
}
```

- `errors` (`CreateRemediationJobs.response.200.errors`; array of object, required) — Array of error messages.
  - example: `[]`
- `messages` (`CreateRemediationJobs.response.200.messages`; array of object, required) — Array of informational messages.
  - example: `[]`
- `result` (`CreateRemediationJobs.response.200.result`; object, required)
  - `created` (`CreateRemediationJobs.response.200.result.created`; array of object, required) — Successfully created remediation jobs.
    - `asset` (`CreateRemediationJobs.response.200.result.created.asset`; object, required) — Asset information for a remediation job.
      - `category` (`CreateRemediationJobs.response.200.result.created.asset.category`; object, required) — Category information for a remediation job asset.
        - `service` (`CreateRemediationJobs.response.200.result.created.asset.category.service`; string, required) — Specific service within the vendor.
          - example: `"OneDrive"`
        - `type` (`CreateRemediationJobs.response.200.result.created.asset.category.type`; string, required) — Asset type.
          - example: `"SaaS"`
        - `vendor` (`CreateRemediationJobs.response.200.result.created.asset.category.vendor`; string, required) — Display names for vendor types.
          - one of `"AWS"`, `"Anthropic"`, `"Bitbucket"`, `"Box"`, `"Confluence"`, `"Dropbox"`, `"GitHub"`, `"Google Cloud Platform"`, `"Google Workspace"`, `"Jira"`, `"Microsoft"`, `"Microsoft Internal"`, `"OpenAI"`, `"Slack"`, `"Salesforce"`, `"ServiceNow"`, `"Zoom"` · example: `"Google Workspace"`
      - `external_id` (`CreateRemediationJobs.response.200.result.created.asset.external_id`; string, required) — External identifier from the source system.
        - example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
      - `fields` (`CreateRemediationJobs.response.200.result.created.asset.fields`; array of object, required) — Additional fields associated with the asset.
        - `name` (`CreateRemediationJobs.response.200.result.created.asset.fields.name`; string, required) — Field name.
          - example: `"File Name"`
        - `value` (`CreateRemediationJobs.response.200.result.created.asset.fields.value`; one of, required) — Field value (can be string, number, or boolean).
          - example: `"sensitive-document.xlsx"`
          - one of the following: `string`, `number`, `boolean`
        - `link` (`CreateRemediationJobs.response.200.result.created.asset.fields.link`; string, optional, nullable) — Optional link associated with the field.
          - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
      - `id` (`CreateRemediationJobs.response.200.result.created.asset.id`; string, required) — Unique identifier for the asset.
        - format: `uuid` · example: `"a1b2c3d4-5678-9abc-def0-123456789abc"`
      - `name` (`CreateRemediationJobs.response.200.result.created.asset.name`; string, required) — Human-readable name of the asset.
        - example: `"Microsoft File Publicly Accessible"`
      - `link` (`CreateRemediationJobs.response.200.result.created.asset.link`; string, optional, nullable) — Direct link to the asset.
        - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
    - `created_at` (`CreateRemediationJobs.response.200.result.created.created_at`; string, required) — When the remediation job was created.
      - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
    - `finding_id` (`CreateRemediationJobs.response.200.result.created.finding_id`; string, required) — Encoded finding ID.
      - example: `"MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo="`
    - `finding_instance_id` (`CreateRemediationJobs.response.200.result.created.finding_instance_id`; string, required) — ID of the finding instance being remediated.
      - format: `uuid` · example: `"3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"`
    - `finding_type_id` (`CreateRemediationJobs.response.200.result.created.finding_type_id`; string, required) — ID of the finding type.
      - format: `uuid` · example: `"775c5f38-efcf-4b2b-93db-8428979eb6a2"`
    - `finding_type_name` (`CreateRemediationJobs.response.200.result.created.finding_type_name`; string, required) — Name of the finding type.
      - example: `"Microsoft: File publicly accessible with edit access"`
    - `id` (`CreateRemediationJobs.response.200.result.created.id`; string, required) — Unique identifier for the remediation job.
      - format: `uuid` · example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
    - `integration_name` (`CreateRemediationJobs.response.200.result.created.integration_name`; string, required) — Name of the integration.
      - example: `"Microsoft"`
    - `last_updated` (`CreateRemediationJobs.response.200.result.created.last_updated`; string, required) — When the remediation job was last updated.
      - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
    - `remediation_type` (`CreateRemediationJobs.response.200.result.created.remediation_type`; string, required) — Type of remediation being performed.
      - example: `"Remove publicly accessible edit url"`
    - `status` (`CreateRemediationJobs.response.200.result.created.status`; string, required) — Status of a remediation job.
      - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
    - `triggered_by_user` (`CreateRemediationJobs.response.200.result.created.triggered_by_user`; string, required) — Email of the user who triggered the remediation. For account-token actors this is the literal "Account API Token"; for policy actors this is empty.
      - example: `"user@example.com"`
    - `triggered_by_actor` (`CreateRemediationJobs.response.200.result.created.triggered_by_actor`; string, optional, nullable) — Type of actor that triggered the remediation job. Null on legacy rows created before this column was populated.
      - one of `"user"`, `"account_token"`, `null` · example: `"user"`
    - `triggered_by_id` (`CreateRemediationJobs.response.200.result.created.triggered_by_id`; string, optional, nullable) — ID of the actor that triggered the job. Meaning depends on triggered_by_actor. Null on legacy rows.
      - example: `"0123456789abcdef0123456789abcdef"`
  - `failed` (`CreateRemediationJobs.response.200.result.failed`; array of object, required) — Failed remediation job creation attempts.
    - `error` (`CreateRemediationJobs.response.200.result.failed.error`; string, required) — Error message describing the failure.
      - example: `"Failed to create remediation job"`
    - `finding_instance_id` (`CreateRemediationJobs.response.200.result.failed.finding_instance_id`; string, required) — ID of the finding instance that failed to create a remediation job.
      - format: `uuid` · example: `"2e6b4c8a-9d1f-4e3b-8c7a-5f9e2d1a6b4c"`
- `success` (`CreateRemediationJobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 400

Bad Request: Invalid request parameters

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created": [
      {
        "asset": {
          "category": {
            "service": "OneDrive",
            "type": "SaaS",
            "vendor": "Google Workspace"
          },
          "external_id": "c416bc38-75db-425f-ae25-c37b5df5c37f",
          "fields": [
            {
              "link": "https://dashboard.microsoft.com/files/details",
              "name": "File Name",
              "value": "sensitive-document.xlsx"
            }
          ],
          "id": "a1b2c3d4-5678-9abc-def0-123456789abc",
          "link": "https://dashboard.microsoft.com/files/details",
          "name": "Microsoft File Publicly Accessible"
        },
        "created_at": "2025-07-07T18:39:13.123456Z",
        "finding_id": "MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo=",
        "finding_instance_id": "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e",
        "finding_type_id": "775c5f38-efcf-4b2b-93db-8428979eb6a2",
        "finding_type_name": "Microsoft: File publicly accessible with edit access",
        "id": "c416bc38-75db-425f-ae25-c37b5df5c37f",
        "integration_name": "Microsoft",
        "last_updated": "2025-07-07T18:39:13.123456Z",
        "remediation_type": "Remove publicly accessible edit url",
        "status": "pending",
        "triggered_by_actor": "user",
        "triggered_by_id": "0123456789abcdef0123456789abcdef",
        "triggered_by_user": "user@example.com"
      }
    ],
    "failed": [
      {
        "error": "Failed to create remediation job",
        "finding_instance_id": "2e6b4c8a-9d1f-4e3b-8c7a-5f9e2d1a6b4c"
      }
    ]
  },
  "success": true
}
```

- `errors` (`CreateRemediationJobs.response.400.errors`; array of object, required) — Array of error messages.
  - example: `[]`
- `messages` (`CreateRemediationJobs.response.400.messages`; array of object, required) — Array of informational messages.
  - example: `[]`
- `result` (`CreateRemediationJobs.response.400.result`; object, required)
  - `created` (`CreateRemediationJobs.response.400.result.created`; array of object, required) — Successfully created remediation jobs.
    - `asset` (`CreateRemediationJobs.response.400.result.created.asset`; object, required) — Asset information for a remediation job.
      - `category` (`CreateRemediationJobs.response.400.result.created.asset.category`; object, required) — Category information for a remediation job asset.
        - `service` (`CreateRemediationJobs.response.400.result.created.asset.category.service`; string, required) — Specific service within the vendor.
          - example: `"OneDrive"`
        - `type` (`CreateRemediationJobs.response.400.result.created.asset.category.type`; string, required) — Asset type.
          - example: `"SaaS"`
        - `vendor` (`CreateRemediationJobs.response.400.result.created.asset.category.vendor`; string, required) — Display names for vendor types.
          - one of `"AWS"`, `"Anthropic"`, `"Bitbucket"`, `"Box"`, `"Confluence"`, `"Dropbox"`, `"GitHub"`, `"Google Cloud Platform"`, `"Google Workspace"`, `"Jira"`, `"Microsoft"`, `"Microsoft Internal"`, `"OpenAI"`, `"Slack"`, `"Salesforce"`, `"ServiceNow"`, `"Zoom"` · example: `"Google Workspace"`
      - `external_id` (`CreateRemediationJobs.response.400.result.created.asset.external_id`; string, required) — External identifier from the source system.
        - example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
      - `fields` (`CreateRemediationJobs.response.400.result.created.asset.fields`; array of object, required) — Additional fields associated with the asset.
        - `name` (`CreateRemediationJobs.response.400.result.created.asset.fields.name`; string, required) — Field name.
          - example: `"File Name"`
        - `value` (`CreateRemediationJobs.response.400.result.created.asset.fields.value`; one of, required) — Field value (can be string, number, or boolean).
          - example: `"sensitive-document.xlsx"`
          - one of the following: `string`, `number`, `boolean`
        - `link` (`CreateRemediationJobs.response.400.result.created.asset.fields.link`; string, optional, nullable) — Optional link associated with the field.
          - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
      - `id` (`CreateRemediationJobs.response.400.result.created.asset.id`; string, required) — Unique identifier for the asset.
        - format: `uuid` · example: `"a1b2c3d4-5678-9abc-def0-123456789abc"`
      - `name` (`CreateRemediationJobs.response.400.result.created.asset.name`; string, required) — Human-readable name of the asset.
        - example: `"Microsoft File Publicly Accessible"`
      - `link` (`CreateRemediationJobs.response.400.result.created.asset.link`; string, optional, nullable) — Direct link to the asset.
        - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
    - `created_at` (`CreateRemediationJobs.response.400.result.created.created_at`; string, required) — When the remediation job was created.
      - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
    - `finding_id` (`CreateRemediationJobs.response.400.result.created.finding_id`; string, required) — Encoded finding ID.
      - example: `"MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo="`
    - `finding_instance_id` (`CreateRemediationJobs.response.400.result.created.finding_instance_id`; string, required) — ID of the finding instance being remediated.
      - format: `uuid` · example: `"3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"`
    - `finding_type_id` (`CreateRemediationJobs.response.400.result.created.finding_type_id`; string, required) — ID of the finding type.
      - format: `uuid` · example: `"775c5f38-efcf-4b2b-93db-8428979eb6a2"`
    - `finding_type_name` (`CreateRemediationJobs.response.400.result.created.finding_type_name`; string, required) — Name of the finding type.
      - example: `"Microsoft: File publicly accessible with edit access"`
    - `id` (`CreateRemediationJobs.response.400.result.created.id`; string, required) — Unique identifier for the remediation job.
      - format: `uuid` · example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
    - `integration_name` (`CreateRemediationJobs.response.400.result.created.integration_name`; string, required) — Name of the integration.
      - example: `"Microsoft"`
    - `last_updated` (`CreateRemediationJobs.response.400.result.created.last_updated`; string, required) — When the remediation job was last updated.
      - format: `date-time` · example: `"2025-07-07T18:39:13.123456Z"`
    - `remediation_type` (`CreateRemediationJobs.response.400.result.created.remediation_type`; string, required) — Type of remediation being performed.
      - example: `"Remove publicly accessible edit url"`
    - `status` (`CreateRemediationJobs.response.400.result.created.status`; string, required) — Status of a remediation job.
      - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
    - `triggered_by_user` (`CreateRemediationJobs.response.400.result.created.triggered_by_user`; string, required) — Email of the user who triggered the remediation. For account-token actors this is the literal "Account API Token"; for policy actors this is empty.
      - example: `"user@example.com"`
    - `triggered_by_actor` (`CreateRemediationJobs.response.400.result.created.triggered_by_actor`; string, optional, nullable) — Type of actor that triggered the remediation job. Null on legacy rows created before this column was populated.
      - one of `"user"`, `"account_token"`, `null` · example: `"user"`
    - `triggered_by_id` (`CreateRemediationJobs.response.400.result.created.triggered_by_id`; string, optional, nullable) — ID of the actor that triggered the job. Meaning depends on triggered_by_actor. Null on legacy rows.
      - example: `"0123456789abcdef0123456789abcdef"`
  - `failed` (`CreateRemediationJobs.response.400.result.failed`; array of object, required) — Failed remediation job creation attempts.
    - `error` (`CreateRemediationJobs.response.400.result.failed.error`; string, required) — Error message describing the failure.
      - example: `"Failed to create remediation job"`
    - `finding_instance_id` (`CreateRemediationJobs.response.400.result.failed.finding_instance_id`; string, required) — ID of the finding instance that failed to create a remediation job.
      - format: `uuid` · example: `"2e6b4c8a-9d1f-4e3b-8c7a-5f9e2d1a6b4c"`
- `success` (`CreateRemediationJobs.response.400.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 409

Conflict: No supplied finding instances are currently eligible for remediation

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateRemediationJobs.response.409.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobs.response.409.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobs.response.409.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobs.response.409.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobs.response.409.errors.source`; object, optional)
    - `pointer` (`CreateRemediationJobs.response.409.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateRemediationJobs.response.409.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobs.response.409.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobs.response.409.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobs.response.409.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobs.response.409.messages.source`; object, optional)
    - `pointer` (`CreateRemediationJobs.response.409.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateRemediationJobs.response.409.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`CreateRemediationJobs.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`CreateRemediationJobs.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobs.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobs.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobs.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobs.response.429.errors.source`; object, optional)
    - `pointer` (`CreateRemediationJobs.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateRemediationJobs.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateRemediationJobs.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateRemediationJobs.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateRemediationJobs.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateRemediationJobs.response.429.messages.source`; object, optional)
    - `pointer` (`CreateRemediationJobs.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateRemediationJobs.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/remediations/jobs/methods/create/index.md
