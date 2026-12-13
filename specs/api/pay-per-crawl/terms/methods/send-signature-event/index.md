---
title: "Record pay-per-crawl terms activity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Record pay-per-crawl terms activity

Path: API Reference › Pay Per Crawl › Terms

`POST /accounts/{account_id}/pay-per-crawl/terms/signature`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-crawl/terms/signature`

Records that an account displayed or agreed to the pay-per-crawl terms.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.sendTermsSignatureEvent.path.account_id`; string, required) — account id

## Query parameters

- `event_type` (`pay-per-crawl.sendTermsSignatureEvent.query.event_type`; string, required) — The terms activity to record.
  - one of `"agreed"`, `"displayed"`
- `vid` (`pay-per-crawl.sendTermsSignatureEvent.query.vid`; string, required) — Ironclad contract version ID.

## Code samples

### cf CLI

```cf
cf pay-per-crawl terms send-signature-event \
    --event-type <event-type> \
    --vid <vid>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-crawl/terms/signature \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "event_type=$EVENT_TYPE" \
    --url-query "vid=$VID"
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
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `errors` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.sendTermsSignatureEvent.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.sendTermsSignatureEvent.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result_info` (`pay-per-crawl.sendTermsSignatureEvent.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.sendTermsSignatureEvent.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.sendTermsSignatureEvent.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.sendTermsSignatureEvent.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.sendTermsSignatureEvent.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.sendTermsSignatureEvent.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.sendTermsSignatureEvent.response.200.success`; boolean, optional)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.sendTermsSignatureEvent.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.sendTermsSignatureEvent.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.sendTermsSignatureEvent.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.sendTermsSignatureEvent.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.sendTermsSignatureEvent.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.sendTermsSignatureEvent.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.sendTermsSignatureEvent.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.sendTermsSignatureEvent.response.400.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-crawl/terms/methods/send-signature-event/index.md
