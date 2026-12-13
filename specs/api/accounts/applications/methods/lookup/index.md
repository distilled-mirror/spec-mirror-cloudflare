---
title: "Look up applications in a rule sentence"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Look up applications in a rule sentence

Path: API Reference › Accounts › Applications

`POST /accounts/{account_id}/resource-library/applications/lookup`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/applications/lookup`

Find complete application names mentioned in a rule sentence, ignoring case.
Lookup does not correct misspellings. Matches are ranked by relevance.

This endpoint takes the rule sentence in the request body, so the text stays out
of URLs and request logs. Use it instead of the `lookup` query parameter on the
list endpoint when the text may contain sensitive content.

`fields`, `limit`, and `filter` work the same way as on the list endpoint and are
passed as query parameters. Results are not paged: `offset`, `cursor`, `order_by`,
`search`, and `lookup` query parameters return `400`. Unknown request body properties also
return `400`. Invalid UTF-8 or a NUL character (U+0000) in any query parameter
name or value returns `400`, and so does a query string that does not parse, such
as an unencoded `;` or a `%` not followed by two hex digits.

The authenticated principal must have access to the account identified by
`account_id`.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`, `Resource Library Read`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`lookupResourceLibraryApplications.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `filter` (`lookupResourceLibraryApplications.query.filter`; string, optional) — Filter matches using the same `key:value` filters as the list endpoint.
  - example: `"supported:GATEWAY"`
- `limit` (`lookupResourceLibraryApplications.query.limit`; integer, optional) — Maximum number of matches to return. Defaults to 25; values are clamped to 1–250.
  - default: `25`
- `fields` (`lookupResourceLibraryApplications.query.fields`; string, optional) — Return only the listed properties on each application, as a comma-separated list. Accepts the same properties as the list endpoint. `id` is always returned. Omit this parameter to receive the full application object.
  - example: `"id,name"`

## Request body

_Required._

- `lookup` (`lookupResourceLibraryApplications.lookup`; string, required) — Rule sentence to search for complete application names. Leading and trailing whitespace is trimmed before the length is checked. Control characters other than tab and line breaks return `400`.
  - maxLength: `1000` · minLength: `2` · example: `"block access to Google Chat"`

## Example request

```json
{
  "lookup": "block access to Google Chat"
}
```

## Code samples

### cf CLI

```cf
cf accounts applications lookup \
    --lookup <lookup>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/applications/lookup \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"lookup":"block access to Google Chat"}'
```

## Responses

### 200

Applications mentioned in the rule sentence, ranked by relevance.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 10,
    "cursor": "string",
    "page": 0,
    "per_page": 25,
    "total_count": 2000,
    "total_pages": 80
  },
  "result": [
    {
      "application_confidence_score": 0.92,
      "application_score_composition": {
        "categories": [
          {
            "confidence": 0.95,
            "name": "Security"
          }
        ],
        "plan": "free"
      },
      "application_source": "cloudflare",
      "application_type": "Human Resources",
      "application_type_description": "Applications used to manage employees and workforce tools.",
      "category_id": 12,
      "created_at": "2025-01-01T00:00:00Z",
      "gen_ai_score": 1.5,
      "hostnames": [
        "example.com",
        "foo.com"
      ],
      "human_id": "HR",
      "id": 498,
      "ip_subnets": [
        "192.168.1.0/24",
        "2001:db8::/48"
      ],
      "name": "HR",
      "port_protocols": [
        "tcp/443",
        "udp/10000-20000"
      ],
      "review_status": "approved",
      "support_domains": [
        "example.com",
        "foo.com"
      ],
      "supported": [
        "GATEWAY",
        "ACCESS"
      ],
      "updated_at": "2025-01-01T00:00:00Z",
      "version": "2025-01-01T00:00:00Z"
    }
  ]
}
```

- `errors` (`lookupResourceLibraryApplications.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lookupResourceLibraryApplications.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lookupResourceLibraryApplications.response.200.errors.message`; string, required)
  - `documentation_url` (`lookupResourceLibraryApplications.response.200.errors.documentation_url`; string, optional)
  - `source` (`lookupResourceLibraryApplications.response.200.errors.source`; object, optional)
    - `pointer` (`lookupResourceLibraryApplications.response.200.errors.source.pointer`; string, optional)
- `messages` (`lookupResourceLibraryApplications.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lookupResourceLibraryApplications.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lookupResourceLibraryApplications.response.200.messages.message`; string, required)
  - `documentation_url` (`lookupResourceLibraryApplications.response.200.messages.documentation_url`; string, optional)
  - `source` (`lookupResourceLibraryApplications.response.200.messages.source`; object, optional)
    - `pointer` (`lookupResourceLibraryApplications.response.200.messages.source.pointer`; string, optional)
- `success` (`lookupResourceLibraryApplications.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`lookupResourceLibraryApplications.response.200.result_info`; object, optional)
  - `count` (`lookupResourceLibraryApplications.response.200.result_info.count`; number, optional) — Returns the number of results in this response.
    - example: `10`
  - `cursor` (`lookupResourceLibraryApplications.response.200.result_info.cursor`; string, optional) — Returns an opaque cursor for the next page when more results follow. Send it as the `cursor` query parameter. Omitted on the last page.
  - `page` (`lookupResourceLibraryApplications.response.200.result_info.page`; number, optional) — Returns the zero-based result offset, not a page number. Returns 0 when the request used a cursor.
    - example: `0`
  - `per_page` (`lookupResourceLibraryApplications.response.200.result_info.per_page`; number, optional) — Returns the effective `limit` for this response.
    - example: `25`
  - `total_count` (`lookupResourceLibraryApplications.response.200.result_info.total_count`; number, optional) — Returns the number of results matching the request before pagination.
    - example: `2000`
  - `total_pages` (`lookupResourceLibraryApplications.response.200.result_info.total_pages`; number, optional) — Returns the number of pages at the effective `limit`, including 0 when there are no matches.
    - example: `80`
- `result` (`lookupResourceLibraryApplications.response.200.result`; array of object, optional) — Returns the list of applications.
  - `id` (`lookupResourceLibraryApplications.response.200.result.id`; integer, required) — Numeric identifier for the application.
    - format: `int64` · maximum: `4294967295` · minimum: `0` · example: `498`
  - `application_confidence_score` (`lookupResourceLibraryApplications.response.200.result.application_confidence_score`; number, optional) — Confidence score for the application. Returns -1 when no score is available.
    - format: `float` · example: `0.92`
  - `application_score_composition` (`lookupResourceLibraryApplications.response.200.result.application_score_composition`; object, optional, nullable) — Returns the score composition breakdown for the application.
    - example: `{"categories":[{"confidence":0.95,"name":"Security"}],"plan":"free"}`
  - `application_source` (`lookupResourceLibraryApplications.response.200.result.application_source`; string, optional) — Returns the application source.
    - example: `"cloudflare"`
  - `application_type` (`lookupResourceLibraryApplications.response.200.result.application_type`; string, optional) — Returns the application type.
    - example: `"Human Resources"`
  - `application_type_description` (`lookupResourceLibraryApplications.response.200.result.application_type_description`; string, optional) — Returns the application type description.
    - example: `"Applications used to manage employees and workforce tools."`
  - `category_id` (`lookupResourceLibraryApplications.response.200.result.category_id`; integer, optional) — Numeric identifier for an application category.
    - format: `int64` · maximum: `4294967295` · minimum: `1` · example: `12`
  - `created_at` (`lookupResourceLibraryApplications.response.200.result.created_at`; string, optional) — Returns the application creation time.
    - example: `"2025-01-01T00:00:00Z"`
  - `gen_ai_score` (`lookupResourceLibraryApplications.response.200.result.gen_ai_score`; number, optional) — GenAI score for the application. Returns -1 when no score is available.
    - format: `float` · example: `1.5`
  - `hostnames` (`lookupResourceLibraryApplications.response.200.result.hostnames`; array of string, optional) — Hostnames matched by the application.
    - example: `["example.com","foo.com"]`
  - `human_id` (`lookupResourceLibraryApplications.response.200.result.human_id`; string, optional) — Human-readable identifier for the application.
    - example: `"HR"`
  - `ip_subnets` (`lookupResourceLibraryApplications.response.200.result.ip_subnets`; array of string, optional) — IP subnets for this application. Custom application create and update requests accept IPv4 prefix lengths /8 through /32 and IPv6 prefix lengths /32 through /128.
    - example: `["192.168.1.0/24","2001:db8::/48"]`
  - `name` (`lookupResourceLibraryApplications.response.200.result.name`; string, optional) — Application name.
    - example: `"HR"`
  - `port_protocols` (`lookupResourceLibraryApplications.response.200.result.port_protocols`; array of string, optional) — Ports matched by the application, in `protocol/port` or inclusive `protocol/start-end` format (for example, `tcp/443` or `udp/10000-20000`). TCP and UDP ports must be between 0 and 65535.
    - example: `["tcp/443","udp/10000-20000"]`
  - `review_status` (`lookupResourceLibraryApplications.response.200.result.review_status`; string, optional) — The account-specific Gateway review status. Applications with no assigned review status are returned as `unreviewed`.
    - one of `"approved"`, `"unapproved"`, `"in_review"`, `"unreviewed"`
  - `support_domains` (`lookupResourceLibraryApplications.response.200.result.support_domains`; array of string, optional) — Support domains matched by the application.
    - example: `["example.com","foo.com"]`
  - `supported` (`lookupResourceLibraryApplications.response.200.result.supported`; array of string, optional) — Cloudflare products that support this application.
    - one of `"GATEWAY"`, `"ACCESS"`, `"CASB"` · example: `["GATEWAY","ACCESS"]`
  - `updated_at` (`lookupResourceLibraryApplications.response.200.result.updated_at`; string, optional) — Returns the application update time.
    - example: `"2025-01-01T00:00:00Z"`
  - `version` (`lookupResourceLibraryApplications.response.200.result.version`; string, optional) — Returns the application version.
    - example: `"2025-01-01T00:00:00Z"`

### 403

The authenticated principal does not have access to the requested account.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`lookupResourceLibraryApplications.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lookupResourceLibraryApplications.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`lookupResourceLibraryApplications.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`lookupResourceLibraryApplications.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 502

Application review statuses could not be retrieved.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`lookupResourceLibraryApplications.response.502.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lookupResourceLibraryApplications.response.502.messages`; array of object, required)
  - example: `[]`
- `result` (`lookupResourceLibraryApplications.response.502.result`; object, required, nullable)
  - one of `null`
- `success` (`lookupResourceLibraryApplications.response.502.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 503

Application review statuses were requested but are not available.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`lookupResourceLibraryApplications.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lookupResourceLibraryApplications.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`lookupResourceLibraryApplications.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`lookupResourceLibraryApplications.response.503.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Lookup applications response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`lookupResourceLibraryApplications.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lookupResourceLibraryApplications.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lookupResourceLibraryApplications.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lookupResourceLibraryApplications.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/applications/methods/lookup/index.md
