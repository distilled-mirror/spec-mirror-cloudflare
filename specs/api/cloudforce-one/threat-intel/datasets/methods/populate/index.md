---
title: "Rebuild dataset lookup lists"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Rebuild dataset lookup lists

Path: API Reference › Cloudforce One › Threat Intel › Datasets

`POST /accounts/{account_id}/cloudforce-one/events/datasets/populate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/datasets/populate`

Rebuilds the lists of attackers, categories, indicator types, and target industries for the account's datasets from their existing events. Datasets are processed in batches.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DatasetPopulate.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets populate
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/datasets/populate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns population results with counts and any errors

#### Example

```json
{
  "properties": {
    "accountId": {
      "type": "string"
    },
    "datasets": {
      "items": {
        "properties": {
          "attackers": {
            "properties": {
              "created": {},
              "errors": {
                "items": {}
              },
              "found": {
                "items": {}
              }
            },
            "type": "object"
          },
          "categories": {
            "properties": {
              "created": {},
              "errors": {
                "items": {}
              },
              "found": {
                "items": {}
              }
            },
            "type": "object"
          },
          "datasetId": {
            "type": "string"
          },
          "indicatorTypes": {
            "properties": {
              "created": {},
              "errors": {
                "items": {}
              },
              "found": {
                "items": {}
              }
            },
            "type": "object"
          },
          "processingTimeMs": {
            "type": "number"
          },
          "targetIndustries": {
            "properties": {
              "created": {},
              "errors": {
                "items": {}
              },
              "found": {
                "items": {}
              }
            },
            "type": "object"
          },
          "totalProcessed": {
            "type": "number"
          }
        },
        "type": "object"
      },
      "type": "array"
    },
    "errors": {
      "items": {
        "type": "string"
      },
      "type": "array"
    },
    "summary": {
      "properties": {
        "failedDatasets": {
          "type": "number"
        },
        "successfulDatasets": {
          "type": "number"
        },
        "totalDatasets": {
          "type": "number"
        },
        "totalIndicatorTypes": {
          "type": "number"
        },
        "totalProcessingTimeMs": {
          "type": "number"
        }
      },
      "type": "object"
    }
  },
  "type": "object"
}
```

- `properties` (`post_DatasetPopulate.response.200.properties`; object, required)
  - `accountId` (`post_DatasetPopulate.response.200.properties.accountId`; object, required)
    - `type` (`post_DatasetPopulate.response.200.properties.accountId.type`; string, required)
      - example: `"string"`
  - `datasets` (`post_DatasetPopulate.response.200.properties.datasets`; object, required)
    - `items` (`post_DatasetPopulate.response.200.properties.datasets.items`; object, required)
      - `properties` (`post_DatasetPopulate.response.200.properties.datasets.items.properties`; object, required)
        - `attackers` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers`; object, required)
          - `properties` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties`; object, required)
            - `created` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.created`; object, required)
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.created.type`; string, required)
                - example: `"number"`
            - `errors` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.errors`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.errors.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.errors.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.errors.type`; string, required)
                - example: `"array"`
            - `found` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.found`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.found.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.found.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.properties.found.type`; string, required)
                - example: `"array"`
          - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.attackers.type`; string, required)
            - example: `"object"`
        - `categories` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories`; object, required)
          - `properties` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties`; object, required)
            - `created` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.created`; object, required)
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.created.type`; string, required)
                - example: `"number"`
            - `errors` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.errors`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.errors.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.errors.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.errors.type`; string, required)
                - example: `"array"`
            - `found` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.found`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.found.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.found.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.properties.found.type`; string, required)
                - example: `"array"`
          - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.categories.type`; string, required)
            - example: `"object"`
        - `datasetId` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.datasetId`; object, required)
          - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.datasetId.type`; string, required)
            - example: `"string"`
        - `indicatorTypes` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes`; object, required)
          - `properties` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties`; object, required)
            - `created` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.created`; object, required)
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.created.type`; string, required)
                - example: `"number"`
            - `errors` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.errors`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.errors.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.errors.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.errors.type`; string, required)
                - example: `"array"`
            - `found` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.found`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.found.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.found.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.properties.found.type`; string, required)
                - example: `"array"`
          - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.indicatorTypes.type`; string, required)
            - example: `"object"`
        - `processingTimeMs` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.processingTimeMs`; object, required)
          - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.processingTimeMs.type`; string, required)
            - example: `"number"`
        - `targetIndustries` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries`; object, required)
          - `properties` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties`; object, required)
            - `created` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.created`; object, required)
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.created.type`; string, required)
                - example: `"number"`
            - `errors` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.errors`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.errors.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.errors.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.errors.type`; string, required)
                - example: `"array"`
            - `found` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.found`; object, required)
              - `items` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.found.items`; object, required)
                - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.found.items.type`; string, required)
                  - example: `"string"`
              - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.properties.found.type`; string, required)
                - example: `"array"`
          - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.targetIndustries.type`; string, required)
            - example: `"object"`
        - `totalProcessed` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.totalProcessed`; object, required)
          - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.properties.totalProcessed.type`; string, required)
            - example: `"number"`
      - `type` (`post_DatasetPopulate.response.200.properties.datasets.items.type`; string, required)
        - example: `"object"`
    - `type` (`post_DatasetPopulate.response.200.properties.datasets.type`; string, required)
      - example: `"array"`
  - `errors` (`post_DatasetPopulate.response.200.properties.errors`; object, required)
    - `items` (`post_DatasetPopulate.response.200.properties.errors.items`; object, required)
      - `type` (`post_DatasetPopulate.response.200.properties.errors.items.type`; string, required)
        - example: `"string"`
    - `type` (`post_DatasetPopulate.response.200.properties.errors.type`; string, required)
      - example: `"array"`
  - `summary` (`post_DatasetPopulate.response.200.properties.summary`; object, required)
    - `properties` (`post_DatasetPopulate.response.200.properties.summary.properties`; object, required)
      - `failedDatasets` (`post_DatasetPopulate.response.200.properties.summary.properties.failedDatasets`; object, required)
        - `type` (`post_DatasetPopulate.response.200.properties.summary.properties.failedDatasets.type`; string, required)
          - example: `"number"`
      - `successfulDatasets` (`post_DatasetPopulate.response.200.properties.summary.properties.successfulDatasets`; object, required)
        - `type` (`post_DatasetPopulate.response.200.properties.summary.properties.successfulDatasets.type`; string, required)
          - example: `"number"`
      - `totalDatasets` (`post_DatasetPopulate.response.200.properties.summary.properties.totalDatasets`; object, required)
        - `type` (`post_DatasetPopulate.response.200.properties.summary.properties.totalDatasets.type`; string, required)
          - example: `"number"`
      - `totalIndicatorTypes` (`post_DatasetPopulate.response.200.properties.summary.properties.totalIndicatorTypes`; object, required)
        - `type` (`post_DatasetPopulate.response.200.properties.summary.properties.totalIndicatorTypes.type`; string, required)
          - example: `"number"`
      - `totalProcessingTimeMs` (`post_DatasetPopulate.response.200.properties.summary.properties.totalProcessingTimeMs`; object, required)
        - `type` (`post_DatasetPopulate.response.200.properties.summary.properties.totalProcessingTimeMs.type`; string, required)
          - example: `"number"`
    - `type` (`post_DatasetPopulate.response.200.properties.summary.type`; string, required)
      - example: `"object"`
- `type` (`post_DatasetPopulate.response.200.type`; string, required)
  - example: `"object"`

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

- `errors` (`post_DatasetPopulate.response.400.errors`; array of object, required)
  - `message` (`post_DatasetPopulate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_DatasetPopulate.response.400.result`; object, required)
- `success` (`post_DatasetPopulate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/methods/populate/index.md
