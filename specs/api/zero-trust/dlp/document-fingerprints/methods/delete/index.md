---
title: "Delete a single document fingerprint."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a single document fingerprint.

Path: API Reference › Zero Trust › DLP › Document Fingerprints

`DELETE /accounts/{account_id}/dlp/document_fingerprints/{document_fingerprint_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/document_fingerprints/{document_fingerprint_id}`

Removes a document fingerprint from DLP configuration. Documents matching this fingerprint will no longer be detected.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-document-fingerprints-delete.path.account_id`; string, required)
- `document_fingerprint_id` (`dlp-document-fingerprints-delete.path.document_fingerprint_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp document-fingerprints delete <document-fingerprint-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/document_fingerprints/$DOCUMENT_FINGERPRINT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Document fingerprint delete was successful.

### 4XX

Document fingerprint delete failed.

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

- `errors` (`dlp-document-fingerprints-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-document-fingerprints-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-document-fingerprints-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-document-fingerprints-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/document-fingerprints/methods/delete/index.md
