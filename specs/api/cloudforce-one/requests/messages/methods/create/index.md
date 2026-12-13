---
title: "Create a customer follow-on message on an RFI request"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a customer follow-on message on an RFI request

Path: API Reference › Cloudforce One › Requests › Messages

`POST /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages/new`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages/new`

Creates a customer dashboard message on an RFI request. Messages are always published on send. Workflow-enabled projects require Idempotency-Key and atomically record message activity and any policy transition. For token-billed project types, substantive follow-on messages consume message tokens and are subject to quarterly quota enforcement.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_MessageCreate.path.account_id`; string, required)
- `project_type` (`post_MessageCreate.path.project_type`; string, required)
- `request_id` (`post_MessageCreate.path.request_id`; string, required)

## Header parameters

- `Idempotency-Key` (`post_MessageCreate.header.Idempotency-Key`; string, optional) — Client command key. Required when publishing a message for a workflow-enabled project; trimmed and limited to 255 characters.

## Request body

- `content` (`post_MessageCreate.content`; string, required)
  - minLength: `1`
- `attachment_asset_ids` (`post_MessageCreate.attachment_asset_ids`; array of string, optional)
- `author_id` (`post_MessageCreate.author_id`; string, optional)
- `author_name` (`post_MessageCreate.author_name`; string, optional)
- `publish` (`post_MessageCreate.publish`; boolean, optional)
  - default: `false`
- `tlp` (`post_MessageCreate.tlp`; string, optional)
  - one of `"clear"`, `"green"`, `"amber"`, `"amber-strict"`, `"red"`, `"white"` · default: `"red"`

## Example request

```json
{
  "attachment_asset_ids": [
    "string"
  ],
  "author_id": "string",
  "author_name": "string",
  "content": "string",
  "publish": false,
  "tlp": "clear"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests messages create <request-id> \
    --project-type <project-type> \
    --content <content>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/messages/new \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content":"<content>"}'
```

## Responses

### 200

Message created and published. Returns the created message with its embedded attachments[], filtered to the dashboard's visible origins.

#### Example

```json
{
  "attachments": [
    {
      "contentType": "string",
      "downloadable": true,
      "fileName": "string",
      "fileSize": 0,
      "id": "string",
      "is_cloudflare_team": true,
      "origin": "cloudflare",
      "state": "active"
    }
  ],
  "content": "string",
  "created": "string",
  "id": 0,
  "is_cloudflare_team": true,
  "is_published": true,
  "published": "string",
  "tlp": "clear",
  "updated": "string"
}
```

- `attachments` (`post_MessageCreate.response.200.attachments`; array of object, required)
  - `contentType` (`post_MessageCreate.response.200.attachments.contentType`; string, required)
  - `downloadable` (`post_MessageCreate.response.200.attachments.downloadable`; boolean, required)
  - `fileName` (`post_MessageCreate.response.200.attachments.fileName`; string, required)
  - `fileSize` (`post_MessageCreate.response.200.attachments.fileSize`; integer, required)
  - `id` (`post_MessageCreate.response.200.attachments.id`; string, required)
  - `is_cloudflare_team` (`post_MessageCreate.response.200.attachments.is_cloudflare_team`; boolean, required)
  - `origin` (`post_MessageCreate.response.200.attachments.origin`; string, required)
    - one of `"cloudflare"`, `"self"`
  - `state` (`post_MessageCreate.response.200.attachments.state`; string, required)
    - one of `"active"`, `"expired"`, `"revoked"`
- `content` (`post_MessageCreate.response.200.content`; string, required)
- `created` (`post_MessageCreate.response.200.created`; string, required)
- `id` (`post_MessageCreate.response.200.id`; integer, required)
- `is_cloudflare_team` (`post_MessageCreate.response.200.is_cloudflare_team`; boolean, required)
- `is_published` (`post_MessageCreate.response.200.is_published`; boolean, required)
- `published` (`post_MessageCreate.response.200.published`; string, required, nullable)
- `tlp` (`post_MessageCreate.response.200.tlp`; string, required)
  - one of `"clear"`, `"green"`, `"amber"`, `"amber-strict"`, `"red"`
- `updated` (`post_MessageCreate.response.200.updated`; string, required)

### 400

Invalid request body, missing/invalid publication command key, or one or more attachment_asset_ids are invalid (not on this request, deleted, or already attached to another message).

### 404

RFI request not found for this account.

### 409

The publication command key was reused for different intent, or a legacy attachment was concurrently attached to another message.

### 500

Internal server error.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/messages/methods/create/index.md
