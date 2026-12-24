---
title: "Get the session identifier"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the session identifier

Path: API Reference › API Security › Session Identifier

`GET /zones/{zone_id}/session_identifier`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/session_identifier`

Returns the fields a zone uses to identify sessions, and the ETag to update them.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`api-shield-session-identifier-get.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Code samples

### cf CLI

```cf
cf api-security session-identifier get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/session_identifier \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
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

- `ETag` (`api-shield-session-identifier-get.response.200.header.ETag`; string, optional) — Identifies the zone's current fields. Send it back in `If-Match`.
  - example: `"\"0bb653b8c6d96e6d\""`

Body:

- `errors` (`api-shield-session-identifier-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-session-identifier-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-session-identifier-get.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-session-identifier-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-session-identifier-get.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-session-identifier-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-session-identifier-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-session-identifier-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-session-identifier-get.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-session-identifier-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-session-identifier-get.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-session-identifier-get.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-session-identifier-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-session-identifier-get.response.200.result`; object, required) — The fields whose values together identify a session, in order.
  - `fields` (`api-shield-session-identifier-get.response.200.result.fields`; array of api-shield\_session\_identifier\_field, required) — The fields, in order. Empty when the zone has no session identifier.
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

- `errors` (`api-shield-session-identifier-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-session-identifier-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-session-identifier-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-session-identifier-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/session-identifier/methods/get/index.md
