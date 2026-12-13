---
title: "Analyze domains for brand impersonation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Analyze domains for brand impersonation

Path: API Reference › Brand Protection › Trial

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/trial`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/trial`

Uses AI to scan all domains in the lookback table and identify potential phishing or impersonation attempts against the given brand string.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DomainTrial.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `brand` (`post_DomainTrial.brand`; string, required)
  - maxLength: `200` · minLength: `1` · pattern: `^[\w\s.-]+$`

## Example request

```json
{
  "brand": "string"
}
```

## Code samples

### cf CLI

```cf
cf brand-protection trial create \
    --brand <brand>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/domain/trial \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"brand":"<brand>"}'
```

## Responses

### 200

Domain analysis results

#### Example

```json
{
  "matches": [
    {
      "confidence": 1,
      "domain": "string",
      "domain_id": 0,
      "first_seen": "2019-08-24T14:15:22Z",
      "reason": "string"
    }
  ],
  "total_analyzed": 0,
  "total_matches": 0,
  "truncated": true
}
```

- `matches` (`post_DomainTrial.response.200.matches`; array of object, required)
  - `confidence` (`post_DomainTrial.response.200.matches.confidence`; number, required)
    - maximum: `1` · minimum: `0`
  - `domain` (`post_DomainTrial.response.200.matches.domain`; string, required)
  - `domain_id` (`post_DomainTrial.response.200.matches.domain_id`; integer, required)
    - minimum: `0`
  - `first_seen` (`post_DomainTrial.response.200.matches.first_seen`; string, required)
    - format: `date-time`
  - `reason` (`post_DomainTrial.response.200.matches.reason`; string, required)
    - maxLength: `500`
- `total_analyzed` (`post_DomainTrial.response.200.total_analyzed`; number, required)
- `total_matches` (`post_DomainTrial.response.200.total_matches`; number, required)
- `truncated` (`post_DomainTrial.response.200.truncated`; boolean, required)

### 403

Brand is not a zone belonging to this account

### 502

Zone ownership check failed (upstream error)

### 503

Zone ownership check is not configured


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/trial/methods/create/index.md
