---
title: "Update the session identifier"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the session identifier

Path: API Reference › API Security › Session Identifier

`PUT /zones/{zone_id}/session_identifier`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/session_identifier`

Replaces the fields a zone uses to identify sessions. The fields are replaced as one list,
since their order matters. Send `If-Match` with the ETag you read to update only if the
fields are still the ones you read, or `If-None-Match: *` to only set fields on a zone
that has none. Each update resets the zone's rate limiting recommendations, and new ones
can take 24 hours or more to appear.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`api-shield-session-identifier-update.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Header parameters

- `If-Match` (`api-shield-session-identifier-update.header.If-Match`; string, optional) — Writes only if the zone's fields are still the ones this ETag came with, or, with `*`, if the zone has fields. Otherwise the request fails with `412`.
  - example: `"\"0bb653b8c6d96e6d\""`
- `If-None-Match` (`api-shield-session-identifier-update.header.If-None-Match`; string, optional) — With `*`, writes only if the zone has no fields. With an ETag, writes only if the zone's fields are no longer the ones this ETag came with. Otherwise the request fails with `412`.
  - example: `"*"`

## Request body

_Required._

- `fields` (`api-shield-session-identifier-update.fields`; array of api-shield\_session\_identifier\_field, required) — The fields to use, in order. Each header, cookie or claim can appear only once.
  - one of the following:
    - `api-shield_session_identifier_named_field` (`cookie`)
      - `name` (`api-shield_session_identifier_named_field.name`; string, required) — The header or cookie name, up to 128 bytes. Header names are case-insensitive and are returned in lowercase. Cookie names must follow RFC 6265.
        - maxLength: `128` · pattern: ``^[!#$%&'*+.^_`|~0-9A-Za-z-]+$`` · example: `"sid"`
      - `type` (`api-shield_session_identifier_named_field.type`; string, required) — Whether the value comes from a header or a cookie.
        - one of `"header"`, `"cookie"` · example: `"cookie"`
    - `api-shield_session_identifier_named_field` (`header`)
      - `name` (`api-shield_session_identifier_named_field.name`; string, required) — The header or cookie name, up to 128 bytes. Header names are case-insensitive and are returned in lowercase. Cookie names must follow RFC 6265.
        - maxLength: `128` · pattern: ``^[!#$%&'*+.^_`|~0-9A-Za-z-]+$`` · example: `"sid"`
      - `type` (`api-shield_session_identifier_named_field.type`; string, required) — Whether the value comes from a header or a cookie.
        - one of `"header"`, `"cookie"` · example: `"cookie"`
    - `api-shield_session_identifier_claim_field` (`jwt_claim`)
      - `claim` (`api-shield_session_identifier_claim_field.claim`; string, required) — The claim's path as an RFC 9535 JSONPath, up to 128 bytes. It must point to one value, using only names of up to 32 characters and array indexes. `$.exp`, `$.iat`, `$.jti` and `$.nbf` aren't allowed, since they change with every token. The path is returned in dot notation where possible, so `$['user']['id']` comes back as `$.user.id`.
        - maxLength: `128` · example: `"$.sub"`
      - `sources` (`api-shield_session_identifier_claim_field.sources`; array of object, required) — The headers and cookies the token can come in, in the order they're tried. You can send up to 4. A claim set up with Token Configurations shows all of their sources, which can be more than 4.
        - `name` (`api-shield_session_identifier_claim_field.sources.name`; string, required) — The header or cookie name, up to 128 bytes. Header names are case-insensitive and are returned in lowercase. Cookie names must follow RFC 6265.
          - maxLength: `128` · pattern: ``^[!#$%&'*+.^_`|~0-9A-Za-z-]+$`` · example: `"authorization"`
        - `type` (`api-shield_session_identifier_claim_field.sources.type`; string, required) — Whether the token comes in a header or a cookie.
          - one of `"header"`, `"cookie"` · example: `"header"`
      - `type` (`api-shield_session_identifier_claim_field.type`; string, required) — The value comes from a claim of a JWT.
        - one of `"jwt_claim"` · example: `"jwt_claim"`
  - discriminator: `type`

## Example request

```json
{
  "fields": [
    {
      "name": "sid",
      "type": "cookie"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf api-security session-identifier replace \
    --fields <fields>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/session_identifier \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"fields":[{"name":"sid","type":"cookie"}]}'
```

## Responses

### 200

The zone's session identifier.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "fields": [
      {
        "name": "sid",
        "type": "cookie"
      }
    ]
  }
}
```

Headers:

- `ETag` (`api-shield-session-identifier-update.response.200.header.ETag`; string, optional) — Identifies the zone's current fields. Send it back in `If-Match`.
  - example: `"\"0bb653b8c6d96e6d\""`

Body:

- `errors` (`api-shield-session-identifier-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-session-identifier-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-session-identifier-update.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-session-identifier-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-session-identifier-update.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-session-identifier-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-session-identifier-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-session-identifier-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-session-identifier-update.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-session-identifier-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-session-identifier-update.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-session-identifier-update.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-session-identifier-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-session-identifier-update.response.200.result`; object, required) — The fields whose values together identify a session, in order.
  - `fields` (`api-shield-session-identifier-update.response.200.result.fields`; array of api-shield\_session\_identifier\_field, required) — The fields, in order. Empty when the zone has no session identifier.
    - one of the following:
      - `api-shield_session_identifier_named_field` (`cookie`)
        - `name` (`api-shield_session_identifier_named_field.name`; string, required) — The header or cookie name, up to 128 bytes. Header names are case-insensitive and are returned in lowercase. Cookie names must follow RFC 6265.
          - maxLength: `128` · pattern: ``^[!#$%&'*+.^_`|~0-9A-Za-z-]+$`` · example: `"sid"`
        - `type` (`api-shield_session_identifier_named_field.type`; string, required) — Whether the value comes from a header or a cookie.
          - one of `"header"`, `"cookie"` · example: `"cookie"`
      - `api-shield_session_identifier_named_field` (`header`)
        - `name` (`api-shield_session_identifier_named_field.name`; string, required) — The header or cookie name, up to 128 bytes. Header names are case-insensitive and are returned in lowercase. Cookie names must follow RFC 6265.
          - maxLength: `128` · pattern: ``^[!#$%&'*+.^_`|~0-9A-Za-z-]+$`` · example: `"sid"`
        - `type` (`api-shield_session_identifier_named_field.type`; string, required) — Whether the value comes from a header or a cookie.
          - one of `"header"`, `"cookie"` · example: `"cookie"`
      - `api-shield_session_identifier_claim_field` (`jwt_claim`)
        - `claim` (`api-shield_session_identifier_claim_field.claim`; string, required) — The claim's path as an RFC 9535 JSONPath, up to 128 bytes. It must point to one value, using only names of up to 32 characters and array indexes. `$.exp`, `$.iat`, `$.jti` and `$.nbf` aren't allowed, since they change with every token. The path is returned in dot notation where possible, so `$['user']['id']` comes back as `$.user.id`.
          - maxLength: `128` · example: `"$.sub"`
        - `sources` (`api-shield_session_identifier_claim_field.sources`; array of object, required) — The headers and cookies the token can come in, in the order they're tried. You can send up to 4. A claim set up with Token Configurations shows all of their sources, which can be more than 4.
          - `name` (`api-shield_session_identifier_claim_field.sources.name`; string, required) — The header or cookie name, up to 128 bytes. Header names are case-insensitive and are returned in lowercase. Cookie names must follow RFC 6265.
            - maxLength: `128` · pattern: ``^[!#$%&'*+.^_`|~0-9A-Za-z-]+$`` · example: `"authorization"`
          - `type` (`api-shield_session_identifier_claim_field.sources.type`; string, required) — Whether the token comes in a header or a cookie.
            - one of `"header"`, `"cookie"` · example: `"header"`
        - `type` (`api-shield_session_identifier_claim_field.type`; string, required) — The value comes from a claim of a JWT.
          - one of `"jwt_claim"` · example: `"jwt_claim"`
    - discriminator: `type`

### 400

The fields aren't valid, for example a field appears twice.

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

- `errors` (`api-shield-session-identifier-update.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-session-identifier-update.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-session-identifier-update.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-session-identifier-update.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 412

The zone's fields don't match `If-Match` or `If-None-Match`.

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

- `errors` (`api-shield-session-identifier-update.response.412.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-session-identifier-update.response.412.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-session-identifier-update.response.412.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-session-identifier-update.response.412.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

The request failed.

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

- `errors` (`api-shield-session-identifier-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-session-identifier-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-session-identifier-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-session-identifier-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/session-identifier/methods/replace/index.md
