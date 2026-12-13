---
title: "Delete takedown notice"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete takedown notice

Path: API Reference › Cloudforce One › Stakeout › Takedown Notices

`DELETE /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}`

Delete a takedown notice and all associated letters. PDFs are also removed from storage.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_TakedownNoticeDelete.path.account_id`; string, required)
  - minLength: `1`
- `notice_id` (`delete_TakedownNoticeDelete.path.notice_id`; integer, required)
  - minimum: `0`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/$NOTICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Takedown notice deleted successfully

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_TakedownNoticeDelete.response.200.message`; string, required)
- `success` (`delete_TakedownNoticeDelete.response.200.success`; boolean, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-notices/methods/delete/index.md
