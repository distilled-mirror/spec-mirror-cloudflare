---
title: "Get an application version"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an application version

Path: API Reference › Zero Trust › CWS › Categories › Versions

`GET /cws/categories/applications/{application_key}/versions/{version_tag}`

URL: `https://api.cloudflare.com/client/v4/cws/categories/applications/{application_key}/versions/{version_tag}`

Returns a pinned immutable category bundle version.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `application_key` (`cws-get-category-application-version.path.application_key`; string, required) — Stable application key.
  - maxLength: `255` · minLength: `1` · pattern: `^[a-z0-9]+(?:-[a-z0-9]+)*$`
- `version_tag` (`cws-get-category-application-version.path.version_tag`; string, required) — Immutable application version identifier.
  - maxLength: `255` · minLength: `1` · pattern: `^[A-Za-z0-9][A-Za-z0-9._~-]*$`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/cws/categories/applications/$APPLICATION_KEY/versions/$VERSION_TAG \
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
  "result": {
    "bundle": {},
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
      "property2": {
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
      }
    },
    "version": "string"
  },
  "success": true
}
```

Headers:

- `Cache-Control` (`cws-get-category-application-version.response.200.header.Cache-Control`; string, optional) — Caching policy for this immutable version.
- `ETag` (`cws-get-category-application-version.response.200.header.ETag`; string, optional) — Opaque quoted immutable version validator, possibly with a weak-validator prefix.

Body:

- `errors` (`cws-get-category-application-version.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.200.errors.message`; string, required)
  - `details` (`cws-get-category-application-version.response.200.errors.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.200.errors.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-get-category-application-version.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.200.messages.message`; string, required)
  - `details` (`cws-get-category-application-version.response.200.messages.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.200.messages.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.200.messages.source.pointer`; string, required)
- `result` (`cws-get-category-application-version.response.200.result`; object, required)
  - `bundle` (`cws-get-category-application-version.response.200.result.bundle`; object, required) — Immutable category bundle.
  - `bundle_format` (`cws-get-category-application-version.response.200.result.bundle_format`; string, required)
    - one of `"v1"`
  - `bundle_hash` (`cws-get-category-application-version.response.200.result.bundle_hash`; string, required)
  - `category_count` (`cws-get-category-application-version.response.200.result.category_count`; integer, required)
    - format: `int64`
  - `created_at` (`cws-get-category-application-version.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `definition_count` (`cws-get-category-application-version.response.200.result.definition_count`; integer, required)
    - format: `int64`
  - `group_count` (`cws-get-category-application-version.response.200.result.group_count`; integer, required)
    - format: `int64`
  - `id` (`cws-get-category-application-version.response.200.result.id`; string, required)
    - format: `uuid`
  - `metadata` (`cws-get-category-application-version.response.200.result.metadata`; map of cws\_JSONValue, required)
  - `version` (`cws-get-category-application-version.response.200.result.version`; string, required)
- `success` (`cws-get-category-application-version.response.200.success`; boolean, required)

### 503

Service Unavailable — retry the request after the indicated delay.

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

Headers:

- `Retry-After` (`cws-get-category-application-version.response.503.header.Retry-After`; string, optional) — Suggested delay in seconds before retrying.

Body:

- `errors` (`cws-get-category-application-version.response.503.errors`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.503.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.503.errors.message`; string, required)
  - `details` (`cws-get-category-application-version.response.503.errors.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.503.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.503.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.503.errors.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.503.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.503.errors.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.503.errors.source.pointer`; string, required)
- `messages` (`cws-get-category-application-version.response.503.messages`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.503.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.503.messages.message`; string, required)
  - `details` (`cws-get-category-application-version.response.503.messages.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.503.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.503.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.503.messages.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.503.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.503.messages.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.503.messages.source.pointer`; string, required)
- `result` (`cws-get-category-application-version.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-get-category-application-version.response.503.success`; boolean, required)
  - one of `false`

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

- `errors` (`cws-get-category-application-version.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.4XX.errors.message`; string, required)
  - `details` (`cws-get-category-application-version.response.4XX.errors.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-get-category-application-version.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.4XX.messages.message`; string, required)
  - `details` (`cws-get-category-application-version.response.4XX.messages.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-get-category-application-version.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-get-category-application-version.response.4XX.success`; boolean, required)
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

- `errors` (`cws-get-category-application-version.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.5XX.errors.message`; string, required)
  - `details` (`cws-get-category-application-version.response.5XX.errors.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-get-category-application-version.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-get-category-application-version.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-category-application-version.response.5XX.messages.message`; string, required)
  - `details` (`cws-get-category-application-version.response.5XX.messages.details`; object, optional)
    - `references` (`cws-get-category-application-version.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-category-application-version.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-category-application-version.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-get-category-application-version.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-category-application-version.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-get-category-application-version.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-get-category-application-version.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-get-category-application-version.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/categories/versions/methods/get/index.md
