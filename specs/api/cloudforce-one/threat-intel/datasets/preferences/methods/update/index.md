---
title: "Set default datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set default datasets

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Preferences

`PUT /accounts/{account_id}/cloudforce-one/events/datasets/preferences`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/datasets/preferences`

Sets the datasets to use when a request omits `datasetId`, for you (`scope` `user`) or for the account (`scope` `account`). Your own default datasets take precedence over the account's. Every dataset must exist and be readable by the account, and the list cannot mix analytics and intelligence datasets.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_DatasetPreferencesUpdate.path.account_id`; string, required) — Account ID.

## Request body

- `datasetIds` (`put_DatasetPreferencesUpdate.datasetIds`; array of string, required) — The dataset UUIDs to use when a request omits `datasetId`: 1 to 50 datasets you can read, either all analytics datasets or all intelligence datasets. Duplicates are ignored.
  - format: `uuid`
- `scope` (`put_DatasetPreferencesUpdate.scope`; string, required) — `user` sets your own default datasets. `account` sets the default datasets for everyone in the account who has not set their own, and requires permission to edit the account's Cloudforce One settings.
  - one of `"user"`, `"account"`

## Example request

```json
{
  "datasetIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "scope": "user"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets preferences update \
    --dataset-ids <dataset-ids> \
    --scope <scope>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/datasets/preferences \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"datasetIds":["<value>"],"scope":"user"}'
```

## Responses

### 200

Returns the saved and effective default datasets.

#### Example

```json
{
  "account": {
    "datasetIds": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "mixesDatasetKinds": true,
    "unresolvableDatasetIds": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "updatedAt": "2019-08-24T14:15:22Z",
    "updatedBy": "string"
  },
  "effective": {
    "datasetIds": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "source": "user_preference"
  },
  "user": {
    "datasetIds": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "mixesDatasetKinds": true,
    "unresolvableDatasetIds": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "updatedAt": "2019-08-24T14:15:22Z",
    "updatedBy": "string"
  }
}
```

- `account` (`put_DatasetPreferencesUpdate.response.200.account`; object, required, nullable) — The account's default datasets, or null if they are not set.
  - `datasetIds` (`put_DatasetPreferencesUpdate.response.200.account.datasetIds`; array of string, required) — The saved dataset UUIDs.
    - format: `uuid`
  - `mixesDatasetKinds` (`put_DatasetPreferencesUpdate.response.200.account.mixesDatasetKinds`; boolean, required) — True when the saved datasets mix analytics and intelligence datasets, for example after a dataset's analytics setting changed. Such a preference is skipped.
  - `unresolvableDatasetIds` (`put_DatasetPreferencesUpdate.response.200.account.unresolvableDatasetIds`; array of string, required) — Saved datasets that you can no longer read or that were deleted. While this list is not empty, the preference is skipped.
    - format: `uuid`
  - `updatedAt` (`put_DatasetPreferencesUpdate.response.200.account.updatedAt`; string, required) — When the preference was last set.
    - format: `date-time`
  - `updatedBy` (`put_DatasetPreferencesUpdate.response.200.account.updatedBy`; string, required, nullable) — The email address of the user who last set the preference.
- `effective` (`put_DatasetPreferencesUpdate.response.200.effective`; object, required) — The datasets that event searches use when `datasetId` is omitted.
  - `datasetIds` (`put_DatasetPreferencesUpdate.response.200.effective.datasetIds`; array of string, required)
    - format: `uuid`
  - `source` (`put_DatasetPreferencesUpdate.response.200.effective.source`; string, required) — `user_preference`: your default datasets. `account_preference`: the account's default datasets. `environment`: no usable preference is set, so event searches use the Cloudforce One Threat Events dataset, and indicator and tag lists use every dataset you can read.
    - one of `"user_preference"`, `"account_preference"`, `"environment"`
- `user` (`put_DatasetPreferencesUpdate.response.200.user`; object, required, nullable) — Your default datasets, or null if you have not set them.
  - `datasetIds` (`put_DatasetPreferencesUpdate.response.200.user.datasetIds`; array of string, required) — The saved dataset UUIDs.
    - format: `uuid`
  - `mixesDatasetKinds` (`put_DatasetPreferencesUpdate.response.200.user.mixesDatasetKinds`; boolean, required) — True when the saved datasets mix analytics and intelligence datasets, for example after a dataset's analytics setting changed. Such a preference is skipped.
  - `unresolvableDatasetIds` (`put_DatasetPreferencesUpdate.response.200.user.unresolvableDatasetIds`; array of string, required) — Saved datasets that you can no longer read or that were deleted. While this list is not empty, the preference is skipped.
    - format: `uuid`
  - `updatedAt` (`put_DatasetPreferencesUpdate.response.200.user.updatedAt`; string, required) — When the preference was last set.
    - format: `date-time`
  - `updatedBy` (`put_DatasetPreferencesUpdate.response.200.user.updatedBy`; string, required, nullable) — The email address of the user who last set the preference.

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

- `errors` (`put_DatasetPreferencesUpdate.response.400.errors`; array of object, required)
  - `message` (`put_DatasetPreferencesUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`put_DatasetPreferencesUpdate.response.400.result`; object, required)
- `success` (`put_DatasetPreferencesUpdate.response.400.success`; boolean, required)

### 401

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

- `errors` (`put_DatasetPreferencesUpdate.response.401.errors`; array of object, required)
  - `message` (`put_DatasetPreferencesUpdate.response.401.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`put_DatasetPreferencesUpdate.response.401.result`; object, required)
- `success` (`put_DatasetPreferencesUpdate.response.401.success`; boolean, required)

### 404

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

- `errors` (`put_DatasetPreferencesUpdate.response.404.errors`; array of object, required)
  - `message` (`put_DatasetPreferencesUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`put_DatasetPreferencesUpdate.response.404.result`; object, required)
- `success` (`put_DatasetPreferencesUpdate.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/preferences/methods/update/index.md
