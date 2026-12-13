---
title: "Get domain verification details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get domain verification details

Path: API Reference › Email Security › Domains › Verification

`GET /accounts/{account_id}/email-security/settings/domains/{domain_id}/verification`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/domains/{domain_id}/verification`

Returns the DNS TXT record information when the domain ownership isn't
verified through Cloudflare zone ownership or CASB integration.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_domain_verification.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_id` (`email_security_get_domain_verification.path.domain_id`; string, required) — Domain identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security domains verification get <domain-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/domains/$DOMAIN_ID/verification \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

DNS TXT verification details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "last_checked_at": "2019-08-24T14:15:22Z",
    "status": "PENDING",
    "txt_record_name": "string",
    "txt_record_value": "string"
  }
}
```

- `errors` (`email_security_get_domain_verification.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_domain_verification.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_domain_verification.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_domain_verification.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_domain_verification.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_domain_verification.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_domain_verification.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_domain_verification.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_domain_verification.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_domain_verification.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_domain_verification.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_domain_verification.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_domain_verification.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_domain_verification.response.200.result`; object, optional)
  - `status` (`email_security_get_domain_verification.response.200.result.status`; string, required, nullable)
    - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`
  - `last_checked_at` (`email_security_get_domain_verification.response.200.result.last_checked_at`; string, optional, nullable) — When the last DNS TXT check was attempted, if any.
    - format: `date-time`
  - `txt_record_name` (`email_security_get_domain_verification.response.200.result.txt_record_name`; string, optional) — Full DNS TXT record name (e.g. `_cf-email-sec-challenge.example.com`).
  - `txt_record_value` (`email_security_get_domain_verification.response.200.result.txt_record_value`; string, optional) — Token value to publish in the TXT record.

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

- `errors` (`email_security_get_domain_verification.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_domain_verification.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_domain_verification.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_domain_verification.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/domains/verification/methods/get/index.md
