---
title: "Batch sending domain restriction operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch sending domain restriction operations

Path: API Reference › Email Security › Sending Domain Restrictions

`POST /accounts/{account_id}/email-security/settings/sending_domain_restrictions/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/sending_domain_restrictions/batch`

Executes multiple delete operations on sending domain restrictions atomically. All operations succeed or fail together as a transaction. Currently only supports batch deletion. Removes TLS enforcement requirements for the specified domains.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_batch_sending_domain_restrictions.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `deletes` (`email_security_batch_sending_domain_restrictions.deletes`; array of object, required) — IDs of the sending domain restrictions to delete.
  - `id` (`email_security_batch_sending_domain_restrictions.deletes.id`; string, required) — Sending domain restriction identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
{
  "deletes": [
    {
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/sending_domain_restrictions/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deletes":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}]}'
```

## Responses

### 200

Batch operation results.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "deletes": [
      {
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }
    ]
  }
}
```

- `errors` (`email_security_batch_sending_domain_restrictions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_sending_domain_restrictions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_sending_domain_restrictions.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_batch_sending_domain_restrictions.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_batch_sending_domain_restrictions.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_batch_sending_domain_restrictions.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_batch_sending_domain_restrictions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_sending_domain_restrictions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_sending_domain_restrictions.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_batch_sending_domain_restrictions.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_batch_sending_domain_restrictions.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_batch_sending_domain_restrictions.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_batch_sending_domain_restrictions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_batch_sending_domain_restrictions.response.200.result`; object, optional)
  - `deletes` (`email_security_batch_sending_domain_restrictions.response.200.result.deletes`; array of object, required)
    - `id` (`email_security_batch_sending_domain_restrictions.response.200.result.deletes.id`; string, required) — Sending domain restriction identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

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

- `errors` (`email_security_batch_sending_domain_restrictions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_batch_sending_domain_restrictions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_batch_sending_domain_restrictions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_batch_sending_domain_restrictions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/sending-domain-restrictions/methods/bulk-delete/index.md
