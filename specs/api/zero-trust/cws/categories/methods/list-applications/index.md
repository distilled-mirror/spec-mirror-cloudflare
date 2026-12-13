---
title: "List category applications"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List category applications

Path: API Reference › Zero Trust › CWS › Categories

`GET /cws/categories/applications`

URL: `https://api.cloudflare.com/client/v4/cws/categories/applications`

Returns active applications and their stable keys.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `cursor` (`cws-list-category-applications.query.cursor`; string, optional) — Pagination cursor from previous response
- `per_page` (`cws-list-category-applications.query.per_page`; integer, optional) — Number of items per page (1-100, default 20)
  - format: `int64` · maximum: `100` · minimum: `1` · default: `20`
- `name` (`cws-list-category-applications.query.name`; string, optional) — Case-insensitive substring search over application names.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/cws/categories/applications \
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
      "key": "string",
      "name": "string"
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

- `errors` (`cws-list-category-applications.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-applications.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-applications.response.200.errors.message`; string, required)
  - `details` (`cws-list-category-applications.response.200.errors.details`; object, optional)
    - `references` (`cws-list-category-applications.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-applications.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-applications.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-applications.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-applications.response.200.errors.source`; object, optional)
    - `pointer` (`cws-list-category-applications.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-applications.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-applications.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-applications.response.200.messages.message`; string, required)
  - `details` (`cws-list-category-applications.response.200.messages.details`; object, optional)
    - `references` (`cws-list-category-applications.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-applications.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-applications.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-applications.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-applications.response.200.messages.source`; object, optional)
    - `pointer` (`cws-list-category-applications.response.200.messages.source.pointer`; string, required)
- `result` (`cws-list-category-applications.response.200.result`; array of object, required, nullable)
  - `key` (`cws-list-category-applications.response.200.result.key`; string, required) — Stable application key used by version routes
  - `name` (`cws-list-category-applications.response.200.result.name`; string, required) — Application name
- `result_info` (`cws-list-category-applications.response.200.result_info`; object, required)
  - `count` (`cws-list-category-applications.response.200.result_info.count`; integer, required)
    - format: `int64`
  - `per_page` (`cws-list-category-applications.response.200.result_info.per_page`; integer, required)
    - format: `int64`
  - `total_count` (`cws-list-category-applications.response.200.result_info.total_count`; integer, required)
    - format: `int64`
  - `cursor` (`cws-list-category-applications.response.200.result_info.cursor`; string, optional)
- `success` (`cws-list-category-applications.response.200.success`; boolean, required)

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

- `errors` (`cws-list-category-applications.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-applications.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-applications.response.4XX.errors.message`; string, required)
  - `details` (`cws-list-category-applications.response.4XX.errors.details`; object, optional)
    - `references` (`cws-list-category-applications.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-applications.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-applications.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-applications.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-applications.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-list-category-applications.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-applications.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-applications.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-applications.response.4XX.messages.message`; string, required)
  - `details` (`cws-list-category-applications.response.4XX.messages.details`; object, optional)
    - `references` (`cws-list-category-applications.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-applications.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-applications.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-applications.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-applications.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-list-category-applications.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-list-category-applications.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-category-applications.response.4XX.success`; boolean, required)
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

- `errors` (`cws-list-category-applications.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-applications.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-applications.response.5XX.errors.message`; string, required)
  - `details` (`cws-list-category-applications.response.5XX.errors.details`; object, optional)
    - `references` (`cws-list-category-applications.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-applications.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-applications.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-applications.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-applications.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-list-category-applications.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-applications.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-applications.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-applications.response.5XX.messages.message`; string, required)
  - `details` (`cws-list-category-applications.response.5XX.messages.details`; object, optional)
    - `references` (`cws-list-category-applications.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-applications.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-applications.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-applications.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-applications.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-list-category-applications.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-list-category-applications.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-category-applications.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/categories/methods/list-applications/index.md
