---
title: "Create an account interest for PIR Option 2"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an account interest for PIR Option 2

Path: API Reference › Cloudforce One › Priority Intelligence › Interests

`POST /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests`

Creates a structured account interest used by Priority Intelligence Option 2 evaluations. Interests are evaluated independently from free-form PIR requirements.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PirInterestCreate.path.account_id`; string, required) — Account ID
  - minLength: `1`

## Request body

- `dimension` (`post_PirInterestCreate.dimension`; string, required)
  - one of `"actor"`, `"targetIndustry"`, `"category"`, `"country"`, `"attackerCountry"`, `"targetCountry"`, `"mitreAttack"`, `"killChain"`, `"mitreCapec"`
- `value` (`post_PirInterestCreate.value`; string, required)
  - maxLength: `255` · minLength: `1`
- `enabled` (`post_PirInterestCreate.enabled`; boolean, optional)
  - default: `true`

## Example request

```json
{
  "dimension": "actor",
  "enabled": true,
  "value": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence interests create \
    --dimension <dimension> \
    --value <value>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/interests \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"dimension":"actor","value":"<value>"}'
```

## Responses

### 200

Interest created

### 400

Invalid interest

### 409

Interest already exists


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/interests/methods/create/index.md
