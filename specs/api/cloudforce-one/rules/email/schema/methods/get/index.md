---
title: "Get email rule schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get email rule schema

Path: API Reference › Cloudforce One › Rules › Email › Schema

`GET /accounts/{account_id}/cloudforce-one/rules/structured/schema`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/structured/schema`

Get the field catalog for structured email rules.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-get-email-rule-schema.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules email schema get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/structured/schema \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Email rule field catalog.

#### Example

```json
{
  "arrays": [
    {
      "counter": "string",
      "fields": [
        {
          "name": "string",
          "type": "string"
        }
      ],
      "path": "string"
    }
  ],
  "headers": {
    "fields": [
      {
        "name": "string",
        "type": "string"
      }
    ],
    "path": "string"
  },
  "operators": {
    "boolean": [
      "string"
    ],
    "float": [
      "string"
    ],
    "integer": [
      "string"
    ],
    "string": [
      "string"
    ]
  },
  "scalars": [
    {
      "path": "string",
      "type": "string"
    }
  ],
  "string_arrays": [
    {
      "counter": "string",
      "path": "string"
    }
  ],
  "structs": [
    {
      "fields": [
        {
          "name": "string",
          "type": "string"
        }
      ],
      "path": "string"
    }
  ]
}
```

- `arrays` (`cloudforce-one-get-email-rule-schema.response.200.arrays`; array of object, required)
  - `counter` (`cloudforce-one-get-email-rule-schema.response.200.arrays.counter`; string, required)
  - `fields` (`cloudforce-one-get-email-rule-schema.response.200.arrays.fields`; array of object, required)
    - `name` (`cloudforce-one-get-email-rule-schema.response.200.arrays.fields.name`; string, required)
    - `type` (`cloudforce-one-get-email-rule-schema.response.200.arrays.fields.type`; string, required)
      - one of `"string"`, `"integer"`, `"float"`, `"boolean"`
  - `path` (`cloudforce-one-get-email-rule-schema.response.200.arrays.path`; string, required)
- `headers` (`cloudforce-one-get-email-rule-schema.response.200.headers`; object, required)
  - `fields` (`cloudforce-one-get-email-rule-schema.response.200.headers.fields`; array of object, required)
    - `name` (`cloudforce-one-get-email-rule-schema.response.200.headers.fields.name`; string, required)
    - `type` (`cloudforce-one-get-email-rule-schema.response.200.headers.fields.type`; string, required)
      - one of `"string"`, `"integer"`, `"float"`, `"boolean"`
  - `path` (`cloudforce-one-get-email-rule-schema.response.200.headers.path`; string, required)
- `operators` (`cloudforce-one-get-email-rule-schema.response.200.operators`; object, required)
  - `boolean` (`cloudforce-one-get-email-rule-schema.response.200.operators.boolean`; array of string, required)
  - `float` (`cloudforce-one-get-email-rule-schema.response.200.operators.float`; array of string, required)
  - `integer` (`cloudforce-one-get-email-rule-schema.response.200.operators.integer`; array of string, required)
  - `string` (`cloudforce-one-get-email-rule-schema.response.200.operators.string`; array of string, required)
- `scalars` (`cloudforce-one-get-email-rule-schema.response.200.scalars`; array of object, required)
  - `path` (`cloudforce-one-get-email-rule-schema.response.200.scalars.path`; string, required)
  - `type` (`cloudforce-one-get-email-rule-schema.response.200.scalars.type`; string, required)
    - one of `"string"`, `"integer"`, `"float"`, `"boolean"`
- `string_arrays` (`cloudforce-one-get-email-rule-schema.response.200.string_arrays`; array of object, required)
  - `counter` (`cloudforce-one-get-email-rule-schema.response.200.string_arrays.counter`; string, required)
  - `path` (`cloudforce-one-get-email-rule-schema.response.200.string_arrays.path`; string, required)
- `structs` (`cloudforce-one-get-email-rule-schema.response.200.structs`; array of object, required)
  - `fields` (`cloudforce-one-get-email-rule-schema.response.200.structs.fields`; array of object, required)
    - `name` (`cloudforce-one-get-email-rule-schema.response.200.structs.fields.name`; string, required)
    - `type` (`cloudforce-one-get-email-rule-schema.response.200.structs.fields.type`; string, required)
      - one of `"string"`, `"integer"`, `"float"`, `"boolean"`
  - `path` (`cloudforce-one-get-email-rule-schema.response.200.structs.path`; string, required)

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-email-rule-schema.response.400.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/email/schema/methods/get/index.md
