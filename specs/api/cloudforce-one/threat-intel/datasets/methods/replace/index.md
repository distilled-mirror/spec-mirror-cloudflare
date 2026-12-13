---
title: "Update a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a dataset

Path: API Reference › Cloudforce One › Threat Intel › Datasets

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}`

Updates a dataset's `name` and `isPublic` setting. Both fields are required.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DatasetUpdate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_DatasetUpdate.path.dataset_id`; string, required) — Dataset ID.
  - format: `uuid`

## Request body

- `isPublic` (`post_DatasetUpdate.isPublic`; boolean, required) — If true, then anyone can search the dataset. If false, then its limited to the account.
- `name` (`post_DatasetUpdate.name`; string, required) — Used to describe the dataset within the account context.
  - minLength: `1`

## Example request

```json
{
  "isPublic": true,
  "name": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"isPublic":true,"name":"<name>"}'
```

## Responses

### 200

Returns dataset information.

#### Example

```json
{
  "isAnalytics": true,
  "isPublic": true,
  "name": "friendly dataset name",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `isAnalytics` (`post_DatasetUpdate.response.200.isAnalytics`; boolean, required)
  - example: `true`
- `isPublic` (`post_DatasetUpdate.response.200.isPublic`; boolean, required)
  - example: `true`
- `name` (`post_DatasetUpdate.response.200.name`; string, required)
  - example: `"friendly dataset name"`
- `uuid` (`post_DatasetUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`post_DatasetUpdate.response.400.errors`; array of object, required)
  - `message` (`post_DatasetUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_DatasetUpdate.response.400.result`; object, required)
- `success` (`post_DatasetUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/methods/replace/index.md
