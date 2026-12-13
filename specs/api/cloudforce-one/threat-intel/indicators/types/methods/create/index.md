---
title: "Create an indicator type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an indicator type

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Types

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicatorTypes/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicatorTypes/create`

Creates an indicator type in a dataset.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_IndicatorTypeCreate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_IndicatorTypeCreate.path.dataset_id`; string, required) — Dataset ID.

## Request body

- `indicatorType` (`post_IndicatorTypeCreate.indicatorType`; string, required) — The indicator type to create (e.g., 'DOMAIN', 'IP', 'URL', 'HASH', 'EMAIL')
  - maxLength: `50` · minLength: `1`
- `description` (`post_IndicatorTypeCreate.description`; string, optional) — Optional description for the indicator type

## Example request

```json
{
  "description": "string",
  "indicatorType": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators types create <dataset-id> \
    --indicator-type <indicator-type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicatorTypes/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"indicatorType":"<indicatorType>"}'
```

## Responses

### 200

Indicator type created successfully

#### Example

```json
{
  "durableObjectId": "account:123:DOMAIN",
  "indicatorType": "DOMAIN",
  "message": "Indicator type created successfully"
}
```

- `durableObjectId` (`post_IndicatorTypeCreate.response.200.durableObjectId`; string, required)
  - example: `"account:123:DOMAIN"`
- `indicatorType` (`post_IndicatorTypeCreate.response.200.indicatorType`; string, required)
  - example: `"DOMAIN"`
- `message` (`post_IndicatorTypeCreate.response.200.message`; string, required)
  - example: `"Indicator type created successfully"`

### 400

Bad Request

#### Example

```json
{
  "content": {
    "application/json": {
      "schema": {
        "errors": [
          {
            "message": "An error occurred."
          }
        ],
        "result": {},
        "success": true
      }
    }
  },
  "description": "Bad Request."
}
```

- `content` (`post_IndicatorTypeCreate.response.400.content`; object, required)
  - `application/json` (`post_IndicatorTypeCreate.response.400.content.application/json`; object, required)
    - `schema` (`post_IndicatorTypeCreate.response.400.content.application/json.schema`; object, required)
      - `errors` (`post_IndicatorTypeCreate.response.400.content.application/json.schema.errors`; array of object, required)
        - `message` (`post_IndicatorTypeCreate.response.400.content.application/json.schema.errors.message`; string, required)
          - example: `"An error occurred."`
      - `result` (`post_IndicatorTypeCreate.response.400.content.application/json.schema.result`; object, required)
      - `success` (`post_IndicatorTypeCreate.response.400.content.application/json.schema.success`; boolean, required)
- `description` (`post_IndicatorTypeCreate.response.400.description`; string, required)
  - example: `"Bad Request."`

### 500

Internal Server Error

#### Example

```json
{
  "content": {
    "application/json": {
      "schema": {
        "errors": [
          {
            "message": "An error occurred."
          }
        ],
        "result": {},
        "success": true
      }
    }
  },
  "description": "Bad Request."
}
```

- `content` (`post_IndicatorTypeCreate.response.500.content`; object, required)
  - `application/json` (`post_IndicatorTypeCreate.response.500.content.application/json`; object, required)
    - `schema` (`post_IndicatorTypeCreate.response.500.content.application/json.schema`; object, required)
      - `errors` (`post_IndicatorTypeCreate.response.500.content.application/json.schema.errors`; array of object, required)
        - `message` (`post_IndicatorTypeCreate.response.500.content.application/json.schema.errors.message`; string, required)
          - example: `"An error occurred."`
      - `result` (`post_IndicatorTypeCreate.response.500.content.application/json.schema.result`; object, required)
      - `success` (`post_IndicatorTypeCreate.response.500.content.application/json.schema.success`; boolean, required)
- `description` (`post_IndicatorTypeCreate.response.500.description`; string, required)
  - example: `"Bad Request."`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/types/methods/create/index.md
