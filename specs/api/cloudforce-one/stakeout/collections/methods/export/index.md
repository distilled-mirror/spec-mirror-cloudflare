---
title: "Export collection to CSV, JSONL, or Markdown"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Export collection to CSV, JSONL, or Markdown

Path: API Reference › Cloudforce One › Stakeout › Collections

`GET /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/export`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/export`

Streams collection data in the requested format. Supports CSV (default), JSONL, or Markdown via Accept header. Queries items in batches of 1000 to avoid memory/timeout limits.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_CollectionExportEndpoint.path.account_id`; string, required) — Account ID (hex format)
- `collection_id` (`get_CollectionExportEndpoint.path.collection_id`; string, required) — Collection UUID

## Query parameters

- `include_ids` (`get_CollectionExportEndpoint.query.include_ids`; boolean, optional) — Include item IDs in export (default: false)

## Header parameters

- `accept` (`get_CollectionExportEndpoint.header.accept`; string, optional) — Requested format: text/csv (default), application/x-ndjson, text/markdown

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/export \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Streaming export response

#### Body (text/csv)

Type: `string`

##### Example

```text
string
```

#### Body (text/markdown)

Type: `string`

##### Example

```text
string
```

#### Body (application/x-ndjson)

Type: `string`

##### Example

```json
"string"
```

### 404

Collection not found

### 406

Unsupported format requested


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/collections/methods/export/index.md
