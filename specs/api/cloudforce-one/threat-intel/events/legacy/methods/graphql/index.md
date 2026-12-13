---
title: "Run a GraphQL aggregation over events (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run a GraphQL aggregation over events (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy

`POST /accounts/{account_id}/cloudforce-one/v2/events/graphql`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/events/graphql`

Legacy. Use `threat-intel events graphql` (`POST /events/graphql`) instead. Both commands run the same query.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventGraphQLV2.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy graphql
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/events/graphql \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

GraphQL response payload (data and errors).

#### Example

```json
{
  "data": {},
  "errors": [
    {}
  ]
}
```

- `data` (`post_EventGraphQLV2.response.200.data`; object, optional, nullable)
- `errors` (`post_EventGraphQLV2.response.200.errors`; array of object, optional, nullable)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`post_EventGraphQLV2.response.400.errors`; array of object, required)
  - `message` (`post_EventGraphQLV2.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventGraphQLV2.response.400.result`; object, required)
- `success` (`post_EventGraphQLV2.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/methods/graphql/index.md
