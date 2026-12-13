---
title: "List messages for an RFI request"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List messages for an RFI request

Path: API Reference › Cloudforce One › Requests › Messages

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/messages`

Retrieves the published, non-deleted messages visible to the agent for an RFI request, with pagination.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_MessageList.path.account_id`; string, required)
- `project_type` (`get_MessageList.path.project_type`; string, required)
- `request_id` (`get_MessageList.path.request_id`; string, required)

## Query parameters

- `page` (`get_MessageList.query.page`; integer, optional)
  - minimum: `1` · default: `1`
- `per_page` (`get_MessageList.query.per_page`; integer, optional)
  - minimum: `1` · default: `10`

## Code samples

### cf CLI

```cf
cf cloudforce-one requests messages list \
    --project-type <project-type> \
    --request-id <request-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/messages \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Messages retrieved successfully

#### Example

```json
{
  "messages": [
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
  ],
  "result_info": {
    "has_more": true,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  }
}
```

- `messages` (`get_MessageList.response.200.messages`; array of object, required)
  - `attachments` (`get_MessageList.response.200.messages.attachments`; array of object, required)
    - `contentType` (`get_MessageList.response.200.messages.attachments.contentType`; string, required)
    - `downloadable` (`get_MessageList.response.200.messages.attachments.downloadable`; boolean, required)
    - `fileName` (`get_MessageList.response.200.messages.attachments.fileName`; string, required)
    - `fileSize` (`get_MessageList.response.200.messages.attachments.fileSize`; integer, required)
    - `id` (`get_MessageList.response.200.messages.attachments.id`; string, required)
    - `is_cloudflare_team` (`get_MessageList.response.200.messages.attachments.is_cloudflare_team`; boolean, required)
    - `origin` (`get_MessageList.response.200.messages.attachments.origin`; string, required)
      - one of `"cloudflare"`, `"self"`
    - `state` (`get_MessageList.response.200.messages.attachments.state`; string, required)
      - one of `"active"`, `"expired"`, `"revoked"`
  - `content` (`get_MessageList.response.200.messages.content`; string, required)
  - `created` (`get_MessageList.response.200.messages.created`; string, required)
  - `id` (`get_MessageList.response.200.messages.id`; integer, required)
  - `is_cloudflare_team` (`get_MessageList.response.200.messages.is_cloudflare_team`; boolean, required)
  - `is_published` (`get_MessageList.response.200.messages.is_published`; boolean, required)
  - `published` (`get_MessageList.response.200.messages.published`; string, required, nullable)
  - `tlp` (`get_MessageList.response.200.messages.tlp`; string, required)
    - one of `"clear"`, `"green"`, `"amber"`, `"amber-strict"`, `"red"`
  - `updated` (`get_MessageList.response.200.messages.updated`; string, required)
- `result_info` (`get_MessageList.response.200.result_info`; object, required)
  - `has_more` (`get_MessageList.response.200.result_info.has_more`; boolean, required)
  - `page` (`get_MessageList.response.200.result_info.page`; integer, required)
  - `per_page` (`get_MessageList.response.200.result_info.per_page`; integer, required)
  - `total_count` (`get_MessageList.response.200.result_info.total_count`; integer, required)

### 404

RFI request not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/messages/methods/list/index.md
