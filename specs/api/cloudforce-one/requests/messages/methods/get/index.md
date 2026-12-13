---
title: "Read a single message for an RFI request"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Read a single message for an RFI request

Path: API Reference › Cloudforce One › Requests › Messages

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages/{message_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages/{message_id}`

Returns the details for a specific message belonging to an RFI request.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_MessageRead.path.account_id`; string, required)
- `project_type` (`get_MessageRead.path.project_type`; string, required)
- `request_id` (`get_MessageRead.path.request_id`; string, required)
- `message_id` (`get_MessageRead.path.message_id`; string, required)

## Code samples

### cf CLI

```cf
cf cloudforce-one requests messages get <message-id> \
    --project-type <project-type> \
    --request-id <request-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/messages/$MESSAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Message retrieved successfully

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

- `attachments` (`get_MessageRead.response.200.attachments`; array of object, required)
  - `contentType` (`get_MessageRead.response.200.attachments.contentType`; string, required)
  - `downloadable` (`get_MessageRead.response.200.attachments.downloadable`; boolean, required)
  - `fileName` (`get_MessageRead.response.200.attachments.fileName`; string, required)
  - `fileSize` (`get_MessageRead.response.200.attachments.fileSize`; integer, required)
  - `id` (`get_MessageRead.response.200.attachments.id`; string, required)
  - `is_cloudflare_team` (`get_MessageRead.response.200.attachments.is_cloudflare_team`; boolean, required)
  - `origin` (`get_MessageRead.response.200.attachments.origin`; string, required)
    - one of `"cloudflare"`, `"self"`
  - `state` (`get_MessageRead.response.200.attachments.state`; string, required)
    - one of `"active"`, `"expired"`, `"revoked"`
- `content` (`get_MessageRead.response.200.content`; string, required)
- `created` (`get_MessageRead.response.200.created`; string, required)
- `id` (`get_MessageRead.response.200.id`; integer, required)
- `is_cloudflare_team` (`get_MessageRead.response.200.is_cloudflare_team`; boolean, required)
- `is_published` (`get_MessageRead.response.200.is_published`; boolean, required)
- `published` (`get_MessageRead.response.200.published`; string, required, nullable)
- `tlp` (`get_MessageRead.response.200.tlp`; string, required)
  - one of `"clear"`, `"green"`, `"amber"`, `"amber-strict"`, `"red"`
- `updated` (`get_MessageRead.response.200.updated`; string, required)

### 404

Message not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/messages/methods/get/index.md
