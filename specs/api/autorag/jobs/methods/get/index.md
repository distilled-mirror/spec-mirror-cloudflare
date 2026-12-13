---
title: "Get a Job Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a Job Details

Path: API Reference › Autorag › Jobs

`GET /accounts/{account_id}/autorag/rags/{id}/jobs/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/autorag/rags/{id}/jobs/{job_id}`

Returns details for an AutoRAG job.

Accepted token permissions (at least one required): `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`autorag-config-get-job.path.id`; string, required) — rag id
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-rag"`
- `job_id` (`autorag-config-get-job.path.job_id`; string, required)
- `account_id` (`autorag-config-get-job.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/autorag/rags/$ID/jobs/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a AutoRAG Job Details

#### Example

```json
{
  "result": {
    "end_reason": "string",
    "ended_at": "string",
    "id": "string",
    "last_seen_at": "string",
    "source": "user",
    "started_at": "string"
  },
  "success": true
}
```

- `result` (`autorag-config-get-job.response.200.result`; object, required)
  - `id` (`autorag-config-get-job.response.200.result.id`; string, required)
  - `source` (`autorag-config-get-job.response.200.result.source`; string, required)
    - one of `"user"`, `"schedule"`
  - `end_reason` (`autorag-config-get-job.response.200.result.end_reason`; string, optional)
  - `ended_at` (`autorag-config-get-job.response.200.result.ended_at`; string, optional)
  - `last_seen_at` (`autorag-config-get-job.response.200.result.last_seen_at`; string, optional)
  - `started_at` (`autorag-config-get-job.response.200.result.started_at`; string, optional)
- `success` (`autorag-config-get-job.response.200.success`; boolean, required)

### 404

job_not_found

#### Example

```json
{
  "errors": [
    {
      "code": 7021,
      "message": "job_not_found"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-get-job.response.404.errors`; array of object, required)
  - `code` (`autorag-config-get-job.response.404.errors.code`; number, required)
    - example: `7021`
  - `message` (`autorag-config-get-job.response.404.errors.message`; string, required)
    - example: `"job_not_found"`
- `success` (`autorag-config-get-job.response.404.success`; boolean, required)
  - one of `false`

### 503

unable_to_connect_to_autorag

#### Example

```json
{
  "errors": [
    {
      "code": 7017,
      "message": "unable_to_connect_to_autorag"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-get-job.response.503.errors`; array of object, required)
  - `code` (`autorag-config-get-job.response.503.errors.code`; number, required)
    - example: `7017`
  - `message` (`autorag-config-get-job.response.503.errors.message`; string, required)
    - example: `"unable_to_connect_to_autorag"`
- `success` (`autorag-config-get-job.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/autorag/jobs/methods/get/index.md
