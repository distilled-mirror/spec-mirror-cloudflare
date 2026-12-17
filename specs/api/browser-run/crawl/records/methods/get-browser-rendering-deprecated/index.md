---
title: "Get crawl record asset."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get crawl record asset.

> **Deprecated.**

Path: API Reference › Browser Run › Crawl › Records

`GET /accounts/{account_id}/browser-rendering/crawl/{job_id}/records/{record_id}/{format}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/crawl/{job_id}/records/{record_id}/{format}`

Streams the raw stored output for a single format of a crawl record.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`, `Browser Run Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `job_id` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.path.job_id`; string, required) — Crawl job ID.
  - minLength: `1`
- `record_id` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.path.record_id`; integer, required) — Crawl record ID.
  - minimum: `0`
- `format` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.path.format`; string, required) — Crawl output format to download.
  - one of `"html"`, `"markdown"`, `"json"`, `"links"`, `"screenshot"`, `"pdf"`, `"scrape"`, `"accessibilityTree"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/crawl/$JOB_ID/records/$RECORD_ID/$FORMAT \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Streams the stored asset in its native content type.

#### Body (application/json)

Type: `string`

##### Example

```json
"string"
```

#### Body (text/html)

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

#### Body (text/plain)

Type: `string`

##### Example

```text
string
```

#### Body (application/pdf)

Type: `string`

##### Example

```text
string
```

#### Body (image/jpeg)

Type: `string`

##### Example

```text
string
```

#### Body (image/png)

Type: `string`

##### Example

```text
string
```

#### Body (image/webp)

Type: `string`

##### Example

```text
string
```

### 400

The request contains invalid parameters.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

### 404

Crawl job or record asset not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.

### 503

Crawl record asset temporarily unavailable, please retry.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.503.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.503.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.503.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlRecordAsset-browser-rendering-deprecated.response.503.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/crawl/records/methods/get-browser-rendering-deprecated/index.md
