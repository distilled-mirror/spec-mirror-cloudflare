---
title: "Get sending subdomain complaint count"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get sending subdomain complaint count

Path: API Reference › Email Sending › Subdomains › Reputation

`GET /zones/{zone_id}/email/sending/subdomains/{subdomain_id}/reputation/complaints`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/sending/subdomains/{subdomain_id}/reputation/complaints`

Returns the matched complaint count for a sending subdomain in a half-open time window of up to seven days.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `subdomain_id` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.path.subdomain_id`; string, required) — Sending subdomain identifier.
  - maxLength: `32` · example: `"aabbccdd11223344aabbccdd11223344"`
- `zone_id` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `start_at` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.query.start_at`; string, required)
  - format: `date-time`
- `end_at` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.query.end_at`; string, required)
  - format: `date-time`

## Code samples

### cf CLI

```cf
cf email-sending subdomains reputation get-complaints <subdomain-id> \
    --start-at <start-at> \
    --end-at <end-at>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/sending/subdomains/$SUBDOMAIN_ID/reputation/complaints \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "start_at=$START_AT" \
    --url-query "end_at=$END_AT"
```

## Responses

### 200

Sending subdomain complaint count response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "complaints": 3
  }
}
```

- `errors` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.result`; object, optional)
  - `complaints` (`email-sending-subdomains-get-sending-subdomain-reputation-complaints.response.200.result.complaints`; integer, required) — The number of matched complaints for the sending subdomain in the requested time window.
    - minimum: `0` · example: `3`

### 400

Error 2028: subdomain_id is not a valid UUID.

### 404

Error 2033: sending subdomain not found.

### 422

Error 2011: invalid time window.

### 502

Error 2045: complaint data is unavailable.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/subdomains/reputation/methods/get-complaints/index.md
