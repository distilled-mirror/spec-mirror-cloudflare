---
title: "Get filter fields"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get filter fields

Path: API Reference › Zero Trust › CWS › Filter Schema

`GET /cws/filter-schema`

URL: `https://api.cloudflare.com/client/v4/cws/filter-schema`

Returns separate policy and workload field catalogs with metadata and UI hints for building filter expressions.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/cws/filter-schema \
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
    "policy_fields": [
      {
        "deprecated": true,
        "false_label": "string",
        "field_type": "string",
        "map": true,
        "operators": [
          "string"
        ],
        "splat": true,
        "true_label": "string",
        "ui_string": "string",
        "values": [
          "string"
        ],
        "wf_string": "string"
      }
    ],
    "workload_fields": [
      {
        "deprecated": true,
        "false_label": "string",
        "field_type": "string",
        "map": true,
        "operators": [
          "string"
        ],
        "splat": true,
        "true_label": "string",
        "ui_string": "string",
        "values": [
          "string"
        ],
        "wf_string": "string"
      }
    ]
  },
  "success": true
}
```

Headers:

- `Cache-Control` (`cws-get-filter-schema.response.200.header.Cache-Control`; string, optional)

Body:

- `errors` (`cws-get-filter-schema.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-get-filter-schema.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-filter-schema.response.200.errors.message`; string, required)
  - `details` (`cws-get-filter-schema.response.200.errors.details`; object, optional)
    - `references` (`cws-get-filter-schema.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-filter-schema.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-filter-schema.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-get-filter-schema.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-filter-schema.response.200.errors.source`; object, optional)
    - `pointer` (`cws-get-filter-schema.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-get-filter-schema.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-get-filter-schema.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-filter-schema.response.200.messages.message`; string, required)
  - `details` (`cws-get-filter-schema.response.200.messages.details`; object, optional)
    - `references` (`cws-get-filter-schema.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-filter-schema.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-filter-schema.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-get-filter-schema.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-filter-schema.response.200.messages.source`; object, optional)
    - `pointer` (`cws-get-filter-schema.response.200.messages.source.pointer`; string, required)
- `result` (`cws-get-filter-schema.response.200.result`; object, required)
  - `policy_fields` (`cws-get-filter-schema.response.200.result.policy_fields`; array of object, required, nullable) — Fields available in policy filter expressions, in display order
    - `deprecated` (`cws-get-filter-schema.response.200.result.policy_fields.deprecated`; boolean, required) — True when the field is retained for compatibility but should be hidden in new UI
    - `field_type` (`cws-get-filter-schema.response.200.result.policy_fields.field_type`; string, required) — Semantic value type of the field (e.g. text, ip_address, host, uri_path, http_method, protocol, int, bool)
    - `map` (`cws-get-filter-schema.response.200.result.policy_fields.map`; boolean, required) — True for a string-keyed (map) field, indexed with wf_string["key"]
    - `operators` (`cws-get-filter-schema.response.200.result.policy_fields.operators`; array of string, required, nullable) — Advisory operator labels for filter builders; some labels are not expression tokens
    - `splat` (`cws-get-filter-schema.response.200.result.policy_fields.splat`; boolean, required) — True for a multi-valued (array) field, membership-tested with any(wf_string[*] == ...)
    - `ui_string` (`cws-get-filter-schema.response.200.result.policy_fields.ui_string`; string, required) — Short human-readable name suitable for a form label
    - `wf_string` (`cws-get-filter-schema.response.200.result.policy_fields.wf_string`; string, required) — Identifier used in filter expressions, e.g. "http.request.host"
    - `false_label` (`cws-get-filter-schema.response.200.result.policy_fields.false_label`; string, optional) — Label for the false state of a bool field
    - `true_label` (`cws-get-filter-schema.response.200.result.policy_fields.true_label`; string, optional) — Label for the true state of a bool field
    - `values` (`cws-get-filter-schema.response.200.result.policy_fields.values`; array of string, optional, nullable) — Advisory value suggestions for an enum field (a hint for populating a builder UI, not a server-enforced set)
  - `workload_fields` (`cws-get-filter-schema.response.200.result.workload_fields`; array of object, required, nullable) — Fields available in workload filter expressions, in display order
    - `deprecated` (`cws-get-filter-schema.response.200.result.workload_fields.deprecated`; boolean, required) — True when the field is retained for compatibility but should be hidden in new UI
    - `field_type` (`cws-get-filter-schema.response.200.result.workload_fields.field_type`; string, required) — Semantic value type of the field (e.g. text, ip_address, host, uri_path, http_method, protocol, int, bool)
    - `map` (`cws-get-filter-schema.response.200.result.workload_fields.map`; boolean, required) — True for a string-keyed (map) field, indexed with wf_string["key"]
    - `operators` (`cws-get-filter-schema.response.200.result.workload_fields.operators`; array of string, required, nullable) — Advisory operator labels for filter builders; some labels are not expression tokens
    - `splat` (`cws-get-filter-schema.response.200.result.workload_fields.splat`; boolean, required) — True for a multi-valued (array) field, membership-tested with any(wf_string[*] == ...)
    - `ui_string` (`cws-get-filter-schema.response.200.result.workload_fields.ui_string`; string, required) — Short human-readable name suitable for a form label
    - `wf_string` (`cws-get-filter-schema.response.200.result.workload_fields.wf_string`; string, required) — Identifier used in filter expressions, e.g. "http.request.host"
    - `false_label` (`cws-get-filter-schema.response.200.result.workload_fields.false_label`; string, optional) — Label for the false state of a bool field
    - `true_label` (`cws-get-filter-schema.response.200.result.workload_fields.true_label`; string, optional) — Label for the true state of a bool field
    - `values` (`cws-get-filter-schema.response.200.result.workload_fields.values`; array of string, optional, nullable) — Advisory value suggestions for an enum field (a hint for populating a builder UI, not a server-enforced set)
- `success` (`cws-get-filter-schema.response.200.success`; boolean, required)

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

- `errors` (`cws-get-filter-schema.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-get-filter-schema.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-filter-schema.response.4XX.errors.message`; string, required)
  - `details` (`cws-get-filter-schema.response.4XX.errors.details`; object, optional)
    - `references` (`cws-get-filter-schema.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-filter-schema.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-filter-schema.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-get-filter-schema.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-filter-schema.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-get-filter-schema.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-get-filter-schema.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-get-filter-schema.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-filter-schema.response.4XX.messages.message`; string, required)
  - `details` (`cws-get-filter-schema.response.4XX.messages.details`; object, optional)
    - `references` (`cws-get-filter-schema.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-filter-schema.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-filter-schema.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-get-filter-schema.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-filter-schema.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-get-filter-schema.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-get-filter-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-get-filter-schema.response.4XX.success`; boolean, required)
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

- `errors` (`cws-get-filter-schema.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-get-filter-schema.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-filter-schema.response.5XX.errors.message`; string, required)
  - `details` (`cws-get-filter-schema.response.5XX.errors.details`; object, optional)
    - `references` (`cws-get-filter-schema.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-filter-schema.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-filter-schema.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-get-filter-schema.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-filter-schema.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-get-filter-schema.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-get-filter-schema.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-get-filter-schema.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-get-filter-schema.response.5XX.messages.message`; string, required)
  - `details` (`cws-get-filter-schema.response.5XX.messages.details`; object, optional)
    - `references` (`cws-get-filter-schema.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-get-filter-schema.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-get-filter-schema.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-get-filter-schema.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-get-filter-schema.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-get-filter-schema.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-get-filter-schema.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-get-filter-schema.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/filter-schema/methods/get/index.md
