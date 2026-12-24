---
title: "Create asset remediation jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create asset remediation jobs

Path: API Reference › Zero Trust › CASB › Actions › Jobs

`POST /accounts/{account_id}/data-security/posture/actions/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/actions/jobs`

Create one or more asset-based remediation jobs per asset.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CreateAssetRemediationJobs.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

_Required._

- `action_id` (`CreateAssetRemediationJobs.action_id`; string, required) — The action to run against the provided asset(s).
  - format: `uuid` · example: `"7d736ac5-ed3b-46d5-9375-7025175ba1d9"`
- `asset_ids` (`CreateAssetRemediationJobs.asset_ids`; array of string, required) — The assets to act on. At most 500 per request. Duplicates are ignored.
  - format: `uuid` · example: `["0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f"]`
- `integration_id` (`CreateAssetRemediationJobs.integration_id`; string, required) — The integration that owns every asset in `asset_ids`.
  - format: `uuid` · example: `"46f9b4f6-d274-4cf9-8c90-a5691ab9d163"`
- `parameters` (`CreateAssetRemediationJobs.parameters`; object, optional) — Parameters passed to the remediation action. Defaults to an empty object.
  - example: `{}`

## Example request

```json
{
  "action_id": "7d736ac5-ed3b-46d5-9375-7025175ba1d9",
  "asset_ids": [
    "0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f"
  ],
  "integration_id": "46f9b4f6-d274-4cf9-8c90-a5691ab9d163",
  "parameters": {}
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb actions jobs create \
    --action-id <action-id> \
    --asset-ids <asset-ids> \
    --integration-id <integration-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/actions/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action_id":"7d736ac5-ed3b-46d5-9375-7025175ba1d9","asset_ids":["0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f"],"integration_id":"46f9b4f6-d274-4cf9-8c90-a5691ab9d163"}'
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
    "created": [
      {
        "action_completed_at": "2019-08-24T14:15:22Z",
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
        "asset_class": "GoogleWorkspaceThirdPartyApp",
        "asset_id": "0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f",
        "created_at": "2019-08-24T14:15:22Z",
        "failure_reason": "Permission Denied",
        "id": "0192f1c4-9b3f-7e4c-8a7b-3c8d5f2e9b6a",
        "integration_id": "46f9b4f6-d274-4cf9-8c90-a5691ab9d163",
        "integration_name": "Acme Google Workspace",
        "last_updated_at": "2019-08-24T14:15:22Z",
        "parameters": {},
        "remediation_type": "Google Workspace: Revoke Third-Party App Access",
        "remediation_type_id": "7d736ac5-ed3b-46d5-9375-7025175ba1d9",
        "status": "pending",
        "triggered_by_actor": "user",
        "triggered_by_id": "411ce92c0211a4bbefad792618f76bc8"
      }
    ],
    "existing": [
      {
        "action_completed_at": "2019-08-24T14:15:22Z",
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
        "asset_class": "GoogleWorkspaceThirdPartyApp",
        "asset_id": "0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f",
        "created_at": "2019-08-24T14:15:22Z",
        "failure_reason": "Permission Denied",
        "id": "0192f1c4-9b3f-7e4c-8a7b-3c8d5f2e9b6a",
        "integration_id": "46f9b4f6-d274-4cf9-8c90-a5691ab9d163",
        "integration_name": "Acme Google Workspace",
        "last_updated_at": "2019-08-24T14:15:22Z",
        "parameters": {},
        "remediation_type": "Google Workspace: Revoke Third-Party App Access",
        "remediation_type_id": "7d736ac5-ed3b-46d5-9375-7025175ba1d9",
        "status": "pending",
        "triggered_by_actor": "user",
        "triggered_by_id": "411ce92c0211a4bbefad792618f76bc8"
      }
    ],
    "failed": [
      {
        "asset_id": "0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f",
        "error": "asset not found"
      }
    ]
  }
}
```

- `errors` (`CreateAssetRemediationJobs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.200.errors.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateAssetRemediationJobs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.200.messages.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateAssetRemediationJobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`CreateAssetRemediationJobs.response.200.result`; object, required) — Created, existing, and failed asset remediation jobs for the request.
  - `created` (`CreateAssetRemediationJobs.response.200.result.created`; array of object, required) — Jobs created by this request and handed to the remediation queue.
    - `asset` (`CreateAssetRemediationJobs.response.200.result.created.asset`; object, required) — Asset information for a remediation job.
      - `category` (`CreateAssetRemediationJobs.response.200.result.created.asset.category`; object, required) — Category information for a remediation job asset.
        - `service` (`CreateAssetRemediationJobs.response.200.result.created.asset.category.service`; string, required) — Specific service within the vendor.
          - example: `"OneDrive"`
        - `type` (`CreateAssetRemediationJobs.response.200.result.created.asset.category.type`; string, required) — Asset type.
          - example: `"SaaS"`
        - `vendor` (`CreateAssetRemediationJobs.response.200.result.created.asset.category.vendor`; string, required) — Display names for vendor types.
          - one of `"AWS"`, `"Anthropic"`, `"Bitbucket"`, `"Box"`, `"Confluence"`, `"Dropbox"`, `"GitHub"`, `"Google Cloud Platform"`, `"Google Workspace"`, `"Jira"`, `"Microsoft"`, `"Microsoft Internal"`, `"OpenAI"`, `"Slack"`, `"Salesforce"`, `"ServiceNow"`, `"Zoom"` · example: `"Google Workspace"`
      - `external_id` (`CreateAssetRemediationJobs.response.200.result.created.asset.external_id`; string, required) — External identifier from the source system.
        - example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
      - `fields` (`CreateAssetRemediationJobs.response.200.result.created.asset.fields`; array of object, required) — Additional fields associated with the asset.
        - `name` (`CreateAssetRemediationJobs.response.200.result.created.asset.fields.name`; string, required) — Field name.
          - example: `"File Name"`
        - `value` (`CreateAssetRemediationJobs.response.200.result.created.asset.fields.value`; one of, required) — Field value (can be string, number, or boolean).
          - example: `"sensitive-document.xlsx"`
          - one of the following: `string`, `number`, `boolean`
        - `link` (`CreateAssetRemediationJobs.response.200.result.created.asset.fields.link`; string, optional, nullable) — Optional link associated with the field.
          - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
      - `id` (`CreateAssetRemediationJobs.response.200.result.created.asset.id`; string, required) — Unique identifier for the asset.
        - format: `uuid` · example: `"a1b2c3d4-5678-9abc-def0-123456789abc"`
      - `name` (`CreateAssetRemediationJobs.response.200.result.created.asset.name`; string, required) — Human-readable name of the asset.
        - example: `"Microsoft File Publicly Accessible"`
      - `link` (`CreateAssetRemediationJobs.response.200.result.created.asset.link`; string, optional, nullable) — Direct link to the asset.
        - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
    - `asset_class` (`CreateAssetRemediationJobs.response.200.result.created.asset_class`; string, required) — The asset class (PascalCase) of the asset.
      - example: `"GoogleWorkspaceThirdPartyApp"`
    - `asset_id` (`CreateAssetRemediationJobs.response.200.result.created.asset_id`; string, required) — The identifier of the asset the job acts on.
      - format: `uuid` · example: `"0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f"`
    - `created_at` (`CreateAssetRemediationJobs.response.200.result.created.created_at`; string, required) — When the job was created.
      - format: `date-time`
    - `id` (`CreateAssetRemediationJobs.response.200.result.created.id`; string, required) — The job identifier. Also the workflow instance identifier suffix.
      - format: `uuid` · example: `"0192f1c4-9b3f-7e4c-8a7b-3c8d5f2e9b6a"`
    - `integration_id` (`CreateAssetRemediationJobs.response.200.result.created.integration_id`; string, required) — The integration that owns the asset.
      - format: `uuid` · example: `"46f9b4f6-d274-4cf9-8c90-a5691ab9d163"`
    - `integration_name` (`CreateAssetRemediationJobs.response.200.result.created.integration_name`; string, required) — The name of the integration that owns the asset.
      - example: `"Acme Google Workspace"`
    - `last_updated_at` (`CreateAssetRemediationJobs.response.200.result.created.last_updated_at`; string, required) — When the job last changed.
      - format: `date-time`
    - `parameters` (`CreateAssetRemediationJobs.response.200.result.created.parameters`; object, required) — Parameters supplied when the job was created.
      - example: `{}`
    - `remediation_type` (`CreateAssetRemediationJobs.response.200.result.created.remediation_type`; string, required) — The machine name of the asset remediation type.
      - example: `"Google Workspace: Revoke Third-Party App Access"`
    - `remediation_type_id` (`CreateAssetRemediationJobs.response.200.result.created.remediation_type_id`; string, required) — The asset remediation type the job runs.
      - format: `uuid` · example: `"7d736ac5-ed3b-46d5-9375-7025175ba1d9"`
    - `status` (`CreateAssetRemediationJobs.response.200.result.created.status`; string, required) — Status of a remediation job.
      - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
    - `triggered_by_actor` (`CreateAssetRemediationJobs.response.200.result.created.triggered_by_actor`; string, required) — The kind of principal that created the job.
      - one of `"user"`, `"account_token"` · example: `"user"`
    - `triggered_by_id` (`CreateAssetRemediationJobs.response.200.result.created.triggered_by_id`; string, required) — The user tag or account tag of the principal that created the job.
      - example: `"411ce92c0211a4bbefad792618f76bc8"`
    - `action_completed_at` (`CreateAssetRemediationJobs.response.200.result.created.action_completed_at`; string, optional) — When the vendor-side action succeeded. Absent until the action completes.
      - format: `date-time`
    - `failure_reason` (`CreateAssetRemediationJobs.response.200.result.created.failure_reason`; string, optional) — Why the job failed. Only present on failed jobs.
      - example: `"Permission Denied"`
  - `existing` (`CreateAssetRemediationJobs.response.200.result.existing`; array of object, required) — Jobs already active for an asset in the request. At most one job per asset is active at a time, so no new job was created for these assets.
    - `asset` (`CreateAssetRemediationJobs.response.200.result.existing.asset`; object, required) — Asset information for a remediation job.
      - `category` (`CreateAssetRemediationJobs.response.200.result.existing.asset.category`; object, required) — Category information for a remediation job asset.
        - `service` (`CreateAssetRemediationJobs.response.200.result.existing.asset.category.service`; string, required) — Specific service within the vendor.
          - example: `"OneDrive"`
        - `type` (`CreateAssetRemediationJobs.response.200.result.existing.asset.category.type`; string, required) — Asset type.
          - example: `"SaaS"`
        - `vendor` (`CreateAssetRemediationJobs.response.200.result.existing.asset.category.vendor`; string, required) — Display names for vendor types.
          - one of `"AWS"`, `"Anthropic"`, `"Bitbucket"`, `"Box"`, `"Confluence"`, `"Dropbox"`, `"GitHub"`, `"Google Cloud Platform"`, `"Google Workspace"`, `"Jira"`, `"Microsoft"`, `"Microsoft Internal"`, `"OpenAI"`, `"Slack"`, `"Salesforce"`, `"ServiceNow"`, `"Zoom"` · example: `"Google Workspace"`
      - `external_id` (`CreateAssetRemediationJobs.response.200.result.existing.asset.external_id`; string, required) — External identifier from the source system.
        - example: `"c416bc38-75db-425f-ae25-c37b5df5c37f"`
      - `fields` (`CreateAssetRemediationJobs.response.200.result.existing.asset.fields`; array of object, required) — Additional fields associated with the asset.
        - `name` (`CreateAssetRemediationJobs.response.200.result.existing.asset.fields.name`; string, required) — Field name.
          - example: `"File Name"`
        - `value` (`CreateAssetRemediationJobs.response.200.result.existing.asset.fields.value`; one of, required) — Field value (can be string, number, or boolean).
          - example: `"sensitive-document.xlsx"`
          - one of the following: `string`, `number`, `boolean`
        - `link` (`CreateAssetRemediationJobs.response.200.result.existing.asset.fields.link`; string, optional, nullable) — Optional link associated with the field.
          - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
      - `id` (`CreateAssetRemediationJobs.response.200.result.existing.asset.id`; string, required) — Unique identifier for the asset.
        - format: `uuid` · example: `"a1b2c3d4-5678-9abc-def0-123456789abc"`
      - `name` (`CreateAssetRemediationJobs.response.200.result.existing.asset.name`; string, required) — Human-readable name of the asset.
        - example: `"Microsoft File Publicly Accessible"`
      - `link` (`CreateAssetRemediationJobs.response.200.result.existing.asset.link`; string, optional, nullable) — Direct link to the asset.
        - format: `uri` · example: `"https://dashboard.microsoft.com/files/details"`
    - `asset_class` (`CreateAssetRemediationJobs.response.200.result.existing.asset_class`; string, required) — The asset class (PascalCase) of the asset.
      - example: `"GoogleWorkspaceThirdPartyApp"`
    - `asset_id` (`CreateAssetRemediationJobs.response.200.result.existing.asset_id`; string, required) — The identifier of the asset the job acts on.
      - format: `uuid` · example: `"0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f"`
    - `created_at` (`CreateAssetRemediationJobs.response.200.result.existing.created_at`; string, required) — When the job was created.
      - format: `date-time`
    - `id` (`CreateAssetRemediationJobs.response.200.result.existing.id`; string, required) — The job identifier. Also the workflow instance identifier suffix.
      - format: `uuid` · example: `"0192f1c4-9b3f-7e4c-8a7b-3c8d5f2e9b6a"`
    - `integration_id` (`CreateAssetRemediationJobs.response.200.result.existing.integration_id`; string, required) — The integration that owns the asset.
      - format: `uuid` · example: `"46f9b4f6-d274-4cf9-8c90-a5691ab9d163"`
    - `integration_name` (`CreateAssetRemediationJobs.response.200.result.existing.integration_name`; string, required) — The name of the integration that owns the asset.
      - example: `"Acme Google Workspace"`
    - `last_updated_at` (`CreateAssetRemediationJobs.response.200.result.existing.last_updated_at`; string, required) — When the job last changed.
      - format: `date-time`
    - `parameters` (`CreateAssetRemediationJobs.response.200.result.existing.parameters`; object, required) — Parameters supplied when the job was created.
      - example: `{}`
    - `remediation_type` (`CreateAssetRemediationJobs.response.200.result.existing.remediation_type`; string, required) — The machine name of the asset remediation type.
      - example: `"Google Workspace: Revoke Third-Party App Access"`
    - `remediation_type_id` (`CreateAssetRemediationJobs.response.200.result.existing.remediation_type_id`; string, required) — The asset remediation type the job runs.
      - format: `uuid` · example: `"7d736ac5-ed3b-46d5-9375-7025175ba1d9"`
    - `status` (`CreateAssetRemediationJobs.response.200.result.existing.status`; string, required) — Status of a remediation job.
      - one of `"pending"`, `"processing"`, `"completed"`, `"failed"`, `"validating"` · example: `"pending"`
    - `triggered_by_actor` (`CreateAssetRemediationJobs.response.200.result.existing.triggered_by_actor`; string, required) — The kind of principal that created the job.
      - one of `"user"`, `"account_token"` · example: `"user"`
    - `triggered_by_id` (`CreateAssetRemediationJobs.response.200.result.existing.triggered_by_id`; string, required) — The user tag or account tag of the principal that created the job.
      - example: `"411ce92c0211a4bbefad792618f76bc8"`
    - `action_completed_at` (`CreateAssetRemediationJobs.response.200.result.existing.action_completed_at`; string, optional) — When the vendor-side action succeeded. Absent until the action completes.
      - format: `date-time`
    - `failure_reason` (`CreateAssetRemediationJobs.response.200.result.existing.failure_reason`; string, optional) — Why the job failed. Only present on failed jobs.
      - example: `"Permission Denied"`
  - `failed` (`CreateAssetRemediationJobs.response.200.result.failed`; array of object, required) — Assets no job could be created or enqueued for.
    - `asset_id` (`CreateAssetRemediationJobs.response.200.result.failed.asset_id`; string, required) — The asset the failure refers to.
      - format: `uuid` · example: `"0192f1c4-8a2e-7d3b-9f6a-2b7c4e1d8a5f"`
    - `error` (`CreateAssetRemediationJobs.response.200.result.failed.error`; string, required) — Why no job was created for the asset.
      - example: `"asset not found"`

### 400

Bad Request: Invalid request body, remediation type not supported yet for this account, or unhealthy integration

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateAssetRemediationJobs.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.400.errors.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateAssetRemediationJobs.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.400.messages.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateAssetRemediationJobs.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`CreateAssetRemediationJobs.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.401.errors.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateAssetRemediationJobs.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.401.messages.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateAssetRemediationJobs.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions, integration missing required scopes (code 11040), or feature gate disabled

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateAssetRemediationJobs.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.403.errors.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateAssetRemediationJobs.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.403.messages.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateAssetRemediationJobs.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 404

Not Found: Asset remediation type or integration not found

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateAssetRemediationJobs.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.404.errors.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateAssetRemediationJobs.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.404.messages.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateAssetRemediationJobs.response.404.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`CreateAssetRemediationJobs.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`CreateAssetRemediationJobs.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.429.errors.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateAssetRemediationJobs.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateAssetRemediationJobs.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateAssetRemediationJobs.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateAssetRemediationJobs.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateAssetRemediationJobs.response.429.messages.source`; object, optional)
    - `pointer` (`CreateAssetRemediationJobs.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateAssetRemediationJobs.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/actions/jobs/methods/create/index.md
