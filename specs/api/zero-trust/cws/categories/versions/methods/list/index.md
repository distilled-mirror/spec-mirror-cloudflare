---
title: "List application versions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List application versions

Path: API Reference › Zero Trust › CWS › Categories › Versions

`GET /cws/categories/applications/{application_key}/versions`

URL: `https://api.cloudflare.com/client/v4/cws/categories/applications/{application_key}/versions`

Lists immutable category bundle versions for an application.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `application_key` (`cws-list-category-application-versions.path.application_key`; string, required) — Stable application key.
  - maxLength: `255` · minLength: `1` · pattern: `^[a-z0-9]+(?:-[a-z0-9]+)*$`

## Query parameters

- `cursor` (`cws-list-category-application-versions.query.cursor`; string, optional) — Pagination cursor from previous response
- `per_page` (`cws-list-category-application-versions.query.per_page`; integer, optional) — Number of items per page (1-100, default 20)
  - format: `int64` · maximum: `100` · minimum: `1` · default: `20`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/cws/categories/applications/$APPLICATION_KEY/versions \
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
      "bundle_format": "v1",
      "bundle_hash": "string",
      "category_count": 0,
      "created_at": "2019-08-24T14:15:22Z",
      "definition_count": 0,
      "group_count": 0,
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "metadata": {
        "property1": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        },
        "property2": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        }
      },
      "version": "string"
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

- `errors` (`cws-list-category-application-versions.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-application-versions.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-application-versions.response.200.errors.message`; string, required)
  - `details` (`cws-list-category-application-versions.response.200.errors.details`; object, optional)
    - `references` (`cws-list-category-application-versions.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-application-versions.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-application-versions.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-application-versions.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-application-versions.response.200.errors.source`; object, optional)
    - `pointer` (`cws-list-category-application-versions.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-application-versions.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-application-versions.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-application-versions.response.200.messages.message`; string, required)
  - `details` (`cws-list-category-application-versions.response.200.messages.details`; object, optional)
    - `references` (`cws-list-category-application-versions.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-application-versions.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-application-versions.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-application-versions.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-application-versions.response.200.messages.source`; object, optional)
    - `pointer` (`cws-list-category-application-versions.response.200.messages.source.pointer`; string, required)
- `result` (`cws-list-category-application-versions.response.200.result`; array of object, required, nullable)
  - `bundle_format` (`cws-list-category-application-versions.response.200.result.bundle_format`; string, required)
    - one of `"v1"`
  - `bundle_hash` (`cws-list-category-application-versions.response.200.result.bundle_hash`; string, required)
  - `category_count` (`cws-list-category-application-versions.response.200.result.category_count`; integer, required)
    - format: `int64`
  - `created_at` (`cws-list-category-application-versions.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `definition_count` (`cws-list-category-application-versions.response.200.result.definition_count`; integer, required)
    - format: `int64`
  - `group_count` (`cws-list-category-application-versions.response.200.result.group_count`; integer, required)
    - format: `int64`
  - `id` (`cws-list-category-application-versions.response.200.result.id`; string, required)
    - format: `uuid`
  - `metadata` (`cws-list-category-application-versions.response.200.result.metadata`; map of cws\_JSONValue, required)
  - `version` (`cws-list-category-application-versions.response.200.result.version`; string, required)
- `result_info` (`cws-list-category-application-versions.response.200.result_info`; object, required)
  - `count` (`cws-list-category-application-versions.response.200.result_info.count`; integer, required)
    - format: `int64`
  - `per_page` (`cws-list-category-application-versions.response.200.result_info.per_page`; integer, required)
    - format: `int64`
  - `total_count` (`cws-list-category-application-versions.response.200.result_info.total_count`; integer, required)
    - format: `int64`
  - `cursor` (`cws-list-category-application-versions.response.200.result_info.cursor`; string, optional)
- `success` (`cws-list-category-application-versions.response.200.success`; boolean, required)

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

- `errors` (`cws-list-category-application-versions.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-application-versions.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-application-versions.response.4XX.errors.message`; string, required)
  - `details` (`cws-list-category-application-versions.response.4XX.errors.details`; object, optional)
    - `references` (`cws-list-category-application-versions.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-application-versions.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-application-versions.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-application-versions.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-application-versions.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-list-category-application-versions.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-application-versions.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-application-versions.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-application-versions.response.4XX.messages.message`; string, required)
  - `details` (`cws-list-category-application-versions.response.4XX.messages.details`; object, optional)
    - `references` (`cws-list-category-application-versions.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-application-versions.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-application-versions.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-application-versions.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-application-versions.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-list-category-application-versions.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-list-category-application-versions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-category-application-versions.response.4XX.success`; boolean, required)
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

- `errors` (`cws-list-category-application-versions.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-list-category-application-versions.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-application-versions.response.5XX.errors.message`; string, required)
  - `details` (`cws-list-category-application-versions.response.5XX.errors.details`; object, optional)
    - `references` (`cws-list-category-application-versions.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-application-versions.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-application-versions.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-application-versions.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-application-versions.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-list-category-application-versions.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-list-category-application-versions.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-list-category-application-versions.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-list-category-application-versions.response.5XX.messages.message`; string, required)
  - `details` (`cws-list-category-application-versions.response.5XX.messages.details`; object, optional)
    - `references` (`cws-list-category-application-versions.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-list-category-application-versions.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-list-category-application-versions.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-list-category-application-versions.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-list-category-application-versions.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-list-category-application-versions.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-list-category-application-versions.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-list-category-application-versions.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/categories/versions/methods/list/index.md
