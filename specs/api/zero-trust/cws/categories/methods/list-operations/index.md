---
title: "List category operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List category operations

Path: API Reference › Zero Trust › CWS › Categories

`GET /cws/categories/operations`

URL: `https://api.cloudflare.com/client/v4/cws/categories/operations`

Returns distinct active operation names across every path and supports independent exact application and API ancestor filters.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `cursor` (`cws-list-category-operations.query.cursor`; string, optional) — Pagination cursor from previous response
- `per_page` (`cws-list-category-operations.query.per_page`; integer, optional) — Number of items per page (1-100, default 20)
  - format: `int64` · maximum: `100` · minimum: `1` · default: `20`
- `application` (`cws-list-category-operations.query.application`; string, optional) — Exact case-sensitive application ancestor name. Omit to search every application.
  - minLength: `1`
- `api` (`cws-list-category-operations.query.api`; string, optional) — Exact case-sensitive API ancestor name. Omit to search every API.
  - minLength: `1`
- `name` (`cws-list-category-operations.query.name`; string, optional) — Case-insensitive substring search over operation names.
- `variants` (`cws-list-category-operations.query.variants`; boolean, optional) — Include the routing identities represented by each operation name. Defaults to false.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/cws/categories/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": [
    {
      "ancestors": [
        {
          "kind": "string",
          "name": "string"
        }
      ],
      "name": "string",
      "variants": [
        {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "key": "string",
          "parent_id": "1c6ca187-e61f-4301-8dcb-0e9749e89eef"
        }
      ]
    }
  ],
  "result_info": {
    "count": 0,
    "cursor": "string",
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`cws-list-category-operations.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-operations.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-operations.response.200.errors.message`; string, required)
  - `details` (`cws-list-category-operations.response.200.errors.details`; object, optional)
    - `references` (`cws-list-category-operations.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-operations.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-operations.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-operations.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-operations.response.200.errors.source`; object, optional)
    - `pointer` (`cws-list-category-operations.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-operations.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-operations.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-operations.response.200.messages.message`; string, required)
  - `details` (`cws-list-category-operations.response.200.messages.details`; object, optional)
    - `references` (`cws-list-category-operations.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-operations.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-operations.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-operations.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-operations.response.200.messages.source`; object, optional)
    - `pointer` (`cws-list-category-operations.response.200.messages.source.pointer`; string, required)
- `result` (`cws-list-category-operations.response.200.result`; array of object, required, nullable)
  - `ancestors` (`cws-list-category-operations.response.200.result.ancestors`; array of object, required) — Application and API paths associated with this name
    - `kind` (`cws-list-category-operations.response.200.result.ancestors.kind`; string, required)
    - `name` (`cws-list-category-operations.response.200.result.ancestors.name`; string, required)
  - `name` (`cws-list-category-operations.response.200.result.name`; string, required) — API or operation name
  - `variants` (`cws-list-category-operations.response.200.result.variants`; array of object, optional, nullable) — Routing identities represented by this name
    - `id` (`cws-list-category-operations.response.200.result.variants.id`; string, required)
      - format: `uuid`
    - `key` (`cws-list-category-operations.response.200.result.variants.key`; string, required)
    - `parent_id` (`cws-list-category-operations.response.200.result.variants.parent_id`; string, optional)
      - format: `uuid`
- `result_info` (`cws-list-category-operations.response.200.result_info`; object, required)
  - `count` (`cws-list-category-operations.response.200.result_info.count`; integer, required)
    - format: `int64`
  - `per_page` (`cws-list-category-operations.response.200.result_info.per_page`; integer, required)
    - format: `int64`
  - `total_count` (`cws-list-category-operations.response.200.result_info.total_count`; integer, required)
    - format: `int64`
  - `cursor` (`cws-list-category-operations.response.200.result_info.cursor`; string, optional)
- `success` (`cws-list-category-operations.response.200.success`; boolean, required)

### 4XX

Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`cws-list-category-operations.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-operations.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-operations.response.4XX.errors.message`; string, required)
  - `details` (`cws-list-category-operations.response.4XX.errors.details`; object, optional)
    - `references` (`cws-list-category-operations.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-operations.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-operations.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-operations.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-operations.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-list-category-operations.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-operations.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-operations.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-operations.response.4XX.messages.message`; string, required)
  - `details` (`cws-list-category-operations.response.4XX.messages.details`; object, optional)
    - `references` (`cws-list-category-operations.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-operations.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-operations.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-operations.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-operations.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-list-category-operations.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-list-category-operations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-category-operations.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`cws-list-category-operations.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-operations.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-operations.response.5XX.errors.message`; string, required)
  - `details` (`cws-list-category-operations.response.5XX.errors.details`; object, optional)
    - `references` (`cws-list-category-operations.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-operations.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-operations.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-operations.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-operations.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-list-category-operations.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-operations.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-operations.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-operations.response.5XX.messages.message`; string, required)
  - `details` (`cws-list-category-operations.response.5XX.messages.details`; object, optional)
    - `references` (`cws-list-category-operations.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-operations.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-operations.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-operations.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-operations.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-list-category-operations.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-list-category-operations.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-category-operations.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/categories/methods/list-operations/index.md
