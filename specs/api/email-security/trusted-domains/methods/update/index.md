---
title: "Replace a trusted email domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace a trusted email domain

Path: API Reference › Email Security › Trusted Domains

`PUT /accounts/{account_id}/email-security/settings/trusted_domains/{trusted_domain_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/trusted_domains/{trusted_domain_id}`

Replaces an existing trusted domain in full. Unlike PATCH, every field is taken from the request body, so optional fields that are omitted are reset rather than left untouched. Use this when managing trusted domains declaratively.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_replace_trusted_domain.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `trusted_domain_id` (`email_security_replace_trusted_domain.path.trusted_domain_id`; string, required) — Trusted domain identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `is_recent` (`email_security_replace_trusted_domain.is_recent`; boolean, required) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
  - example: `true`
- `is_regex` (`email_security_replace_trusted_domain.is_regex`; boolean, required) — Whether `pattern` is a regular expression instead of a literal domain.
  - example: `false`
- `is_similarity` (`email_security_replace_trusted_domain.is_similarity`; boolean, required) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
  - example: `false`
- `pattern` (`email_security_replace_trusted_domain.pattern`; string, required) — The domain pattern to trust, e.g. `example.com`.
  - maxLength: `1024` · minLength: `1` · example: `"example.com"`
- `comments` (`email_security_replace_trusted_domain.comments`; string, optional, nullable)
  - maxLength: `1024` · example: `"Trusted partner domain"`

## Example request

```json
{
  "comments": "Trusted partner domain",
  "is_recent": true,
  "is_regex": false,
  "is_similarity": false,
  "pattern": "example.com"
}
```

## Code samples

### cf CLI

```cf
cf email-security trusted-domains update <trusted-domain-id> \
    --is-recent \
    --is-regex \
    --is-similarity \
    --pattern <pattern>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/trusted_domains/$TRUSTED_DOMAIN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"is_recent":true,"is_regex":false,"is_similarity":false,"pattern":"example.com"}'
```

## Responses

### 200

Replaced trusted domain.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "comments": "Trusted partner domain",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "is_recent": true,
    "is_regex": false,
    "is_similarity": false,
    "last_modified": "2014-01-01T05:20:00.12345Z",
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "pattern": "example.com"
  }
}
```

- `errors` (`email_security_replace_trusted_domain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_replace_trusted_domain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_replace_trusted_domain.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_replace_trusted_domain.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_replace_trusted_domain.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_replace_trusted_domain.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_replace_trusted_domain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_replace_trusted_domain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_replace_trusted_domain.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_replace_trusted_domain.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_replace_trusted_domain.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_replace_trusted_domain.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_replace_trusted_domain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_replace_trusted_domain.response.200.result`; object, optional) — A trusted email domain.
  - `comments` (`email_security_replace_trusted_domain.response.200.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trusted partner domain"`
  - `created_at` (`email_security_replace_trusted_domain.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`email_security_replace_trusted_domain.response.200.result.id`; string, optional) — Trusted domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_recent` (`email_security_replace_trusted_domain.response.200.result.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
    - example: `true`
  - `is_regex` (`email_security_replace_trusted_domain.response.200.result.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
    - example: `false`
  - `is_similarity` (`email_security_replace_trusted_domain.response.200.result.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
    - example: `false`
  - `last_modified` (`email_security_replace_trusted_domain.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_replace_trusted_domain.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `pattern` (`email_security_replace_trusted_domain.response.200.result.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
    - maxLength: `1024` · minLength: `1` · example: `"example.com"`

### 4XX

Client error.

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

- `errors` (`email_security_replace_trusted_domain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_replace_trusted_domain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_replace_trusted_domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_replace_trusted_domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/trusted-domains/methods/update/index.md
