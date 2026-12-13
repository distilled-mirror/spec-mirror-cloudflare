---
title: "Update/publish a message for an RFI request"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update/publish a message for an RFI request

Path: API Reference › Cloudforce One › Requests › Messages

`PUT /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages/{message_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages/{message_id}`

Updates an existing message, typically to publish a draft by setting publish=true. Workflow-enabled publication requires Idempotency-Key and atomically records message activity and any policy transition.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_MessageUpdate.path.account_id`; string, required)
- `project_type` (`put_MessageUpdate.path.project_type`; string, required)
- `request_id` (`put_MessageUpdate.path.request_id`; string, required)
- `message_id` (`put_MessageUpdate.path.message_id`; string, required)

## Header parameters

- `Idempotency-Key` (`put_MessageUpdate.header.Idempotency-Key`; string, optional) — Client command key. Required when publishing a message for a workflow-enabled project; trimmed and limited to 255 characters.

## Request body

- `content` (`put_MessageUpdate.content`; string, required)
  - minLength: `1`
- `publish` (`put_MessageUpdate.publish`; boolean, required)
- `tlp` (`put_MessageUpdate.tlp`; string, required)
  - one of `"clear"`, `"green"`, `"amber"`, `"amber-strict"`, `"red"`, `"white"`
- `attachment_asset_ids` (`put_MessageUpdate.attachment_asset_ids`; array of string, optional)

## Example request

```json
{
  "attachment_asset_ids": [
    "string"
  ],
  "content": "string",
  "publish": true,
  "tlp": "clear"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests messages update <message-id> \
    --project-type <project-type> \
    --request-id <request-id> \
    --content <content> \
    --publish \
    --tlp <tlp>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/messages/$MESSAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content":"<content>","publish":true,"tlp":"clear"}'
```

## Responses

### 200

Message updated. Returns the updated message (under `message`) with its embedded attachments[], filtered to the dashboard's visible origins.

#### Example

```json
{
  "message": {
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
}
```

- `message` (`put_MessageUpdate.response.200.message`; object, required)
  - `attachments` (`put_MessageUpdate.response.200.message.attachments`; array of object, required)
    - `contentType` (`put_MessageUpdate.response.200.message.attachments.contentType`; string, required)
    - `downloadable` (`put_MessageUpdate.response.200.message.attachments.downloadable`; boolean, required)
    - `fileName` (`put_MessageUpdate.response.200.message.attachments.fileName`; string, required)
    - `fileSize` (`put_MessageUpdate.response.200.message.attachments.fileSize`; integer, required)
    - `id` (`put_MessageUpdate.response.200.message.attachments.id`; string, required)
    - `is_cloudflare_team` (`put_MessageUpdate.response.200.message.attachments.is_cloudflare_team`; boolean, required)
    - `origin` (`put_MessageUpdate.response.200.message.attachments.origin`; string, required)
      - one of `"cloudflare"`, `"self"`
    - `state` (`put_MessageUpdate.response.200.message.attachments.state`; string, required)
      - one of `"active"`, `"expired"`, `"revoked"`
  - `content` (`put_MessageUpdate.response.200.message.content`; string, required)
  - `created` (`put_MessageUpdate.response.200.message.created`; string, required)
  - `id` (`put_MessageUpdate.response.200.message.id`; integer, required)
  - `is_cloudflare_team` (`put_MessageUpdate.response.200.message.is_cloudflare_team`; boolean, required)
  - `is_published` (`put_MessageUpdate.response.200.message.is_published`; boolean, required)
  - `published` (`put_MessageUpdate.response.200.message.published`; string, required, nullable)
  - `tlp` (`put_MessageUpdate.response.200.message.tlp`; string, required)
    - one of `"clear"`, `"green"`, `"amber"`, `"amber-strict"`, `"red"`
  - `updated` (`put_MessageUpdate.response.200.message.updated`; string, required)

### 400

Invalid request body, an attempt to update or modify attachments on an already-published message, or one or more attachment_asset_ids are invalid (not on this request, deleted, or already attached).

### 404

Message or RFI request not found for this account.

### 409

The publication command key was reused for different intent or the target draft was already published.

### 500

Internal server error.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/messages/methods/update/index.md
