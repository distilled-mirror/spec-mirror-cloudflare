---
title: "List Priority Intelligence Requirements"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Priority Intelligence Requirements

Path: API Reference › Cloudforce One › Requests › Priority

`POST /accounts/{account_id}/cloudforce-one/requests/priority`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/priority`

Lists priority intelligence requests in Cloudforce One.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-priority-list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `page` (`cloudforce-one-priority-list.page`; integer, required) — Page number of results.
- `per_page` (`cloudforce-one-priority-list.per_page`; integer, required) — Number of results per page.
  - example: `10`

## Example request

```json
{
  "page": 0,
  "per_page": 10
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/priority \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"page":0,"per_page":10}'
```

## Responses

### 200

List priorities response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created": "2022-04-01T05:20:00Z",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "labels": [
        "DoS",
        "CVE"
      ],
      "priority": 1,
      "requirement": "DoS attacks carried out by CVEs",
      "tlp": "clear",
      "updated": "2022-04-01T05:20:00Z"
    }
  ]
}
```

- `errors` (`cloudforce-one-priority-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-list.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-list.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-priority-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-list.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-list.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-list.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-priority-list.response.200.result`; array of object, optional)
  - `created` (`cloudforce-one-priority-list.response.200.result.created`; string, required) — Priority creation time.
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`
  - `id` (`cloudforce-one-priority-list.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `labels` (`cloudforce-one-priority-list.response.200.result.labels`; array of string, required) — List of labels.
    - example: `["DoS","CVE"]`
  - `priority` (`cloudforce-one-priority-list.response.200.result.priority`; integer, required) — Priority.
    - example: `1`
  - `requirement` (`cloudforce-one-priority-list.response.200.result.requirement`; string, required) — Requirement.
    - example: `"DoS attacks carried out by CVEs"`
  - `tlp` (`cloudforce-one-priority-list.response.200.result.tlp`; string, required) — The CISA defined Traffic Light Protocol (TLP).
    - one of `"clear"`, `"amber"`, `"amber-strict"`, `"green"`, `"red"`
  - `updated` (`cloudforce-one-priority-list.response.200.result.updated`; string, required) — Priority last updated time.
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`

### 4XX

List priorities response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10433,
      "message": "request error"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`cloudforce-one-priority-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-priority-list.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-list.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-list.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-list.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-list.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-list.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/priority/methods/list/index.md
