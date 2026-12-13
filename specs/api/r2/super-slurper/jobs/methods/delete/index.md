---
title: "Delete a job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a job

Path: API Reference › R2 › Super Slurper › Jobs

`DELETE /accounts/{account_id}/slurper/jobs/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/jobs/{job_id}`

Deletes a completed, aborted, or errored R2 Super Slurper migration job. Active jobs cannot be deleted.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-delete-job.path.account_id`; string, required)
- `job_id` (`slurper-delete-job.path.job_id`; string, required)

## Code samples

### cf CLI

```cf
cf r2 super-slurper jobs delete <job-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/jobs/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Job deleted

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": true,
  "result": "string"
}
```

- `errors` (`slurper-delete-job.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-delete-job.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-delete-job.response.200.errors.message`; string, required)
- `messages` (`slurper-delete-job.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-delete-job.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-delete-job.response.200.result`; string, optional)

### 409

Job is still active

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`slurper-delete-job.response.409.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-delete-job.response.409.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-delete-job.response.409.errors.message`; string, required)
- `messages` (`slurper-delete-job.response.409.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-delete-job.response.409.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`

### 4XX

Failure response

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`slurper-delete-job.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-delete-job.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-delete-job.response.4XX.errors.message`; string, required)
- `messages` (`slurper-delete-job.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-delete-job.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/jobs/methods/delete/index.md
