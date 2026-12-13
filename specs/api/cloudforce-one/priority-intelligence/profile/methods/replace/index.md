---
title: "Create or replace the organization profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create or replace the organization profile

Path: API Reference › Cloudforce One › Priority Intelligence › Profile

`PUT /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/profile`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/profile`

Creates or replaces the account's organization profile: who the organization is, such as its name, brands, domains, sector, regions, key systems and suppliers. All of the account's Priority Intelligence Requirements share it. An account has at most one profile, and it does not count against the PIR quota. Send structured `organization` facts, which structured PIRs inherit and from which the profile text is generated, or free `profile` text. `revision` must match the stored profile's, or 0 when there is none; it is required with `organization`. Free `profile` text cannot replace structured facts; delete the profile first to switch back.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_PirProfilePut.path.account_id`; string, required)
  - minLength: `1`

## Request body

Any of the following:

- `object`
  - `organization` (`put_PirProfilePut.1.organization`; object, required) — Structured organization facts. Structured PIRs inherit them, and the profile text is generated from them.
    - `facts` (`put_PirProfilePut.1.organization.facts`; object, required)
      - `organization_name` (`put_PirProfilePut.1.organization.facts.organization_name`; string, required)
        - maxLength: `200` · minLength: `1`
      - `brands` (`put_PirProfilePut.1.organization.facts.brands`; array of string, optional)
        - maxLength: `100` · minLength: `1` · default: `[]`
      - `domains` (`put_PirProfilePut.1.organization.facts.domains`; array of string, optional)
        - maxLength: `253` · pattern: `^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z][a-z0-9-]{0,62}$` · default: `[]`
      - `key_suppliers` (`put_PirProfilePut.1.organization.facts.key_suppliers`; array of object, optional)
        - default: `[]`
        - `name` (`put_PirProfilePut.1.organization.facts.key_suppliers.name`; string, required)
          - maxLength: `200` · minLength: `1`
        - `domains` (`put_PirProfilePut.1.organization.facts.key_suppliers.domains`; array of string, optional)
          - maxLength: `253` · pattern: `^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z][a-z0-9-]{0,62}$` · default: `[]`
      - `operating_countries` (`put_PirProfilePut.1.organization.facts.operating_countries`; array of string, optional)
        - default: `[]`
      - `peers` (`put_PirProfilePut.1.organization.facts.peers`; array of object, optional)
        - default: `[]`
        - `name` (`put_PirProfilePut.1.organization.facts.peers.name`; string, required)
          - maxLength: `200` · minLength: `1`
        - `domains` (`put_PirProfilePut.1.organization.facts.peers.domains`; array of string, optional)
          - maxLength: `253` · pattern: `^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z][a-z0-9-]{0,62}$` · default: `[]`
      - `protected_targets` (`put_PirProfilePut.1.organization.facts.protected_targets`; array of string, optional)
        - one of `"organization"`, `"customers"`, `"employees"`, `"executives"`, `"partners"`, `"events"`, `"products-infrastructure"` · default: `[]`
      - `sectors` (`put_PirProfilePut.1.organization.facts.sectors`; array of string, optional)
        - one of `"aerospace"`, `"agriculture"`, `"automotive"`, `"chemical"`, `"commercial"`, `"communications"`, `"construction"`, `"defense"`, `"education"`, `"energy"`, `"entertainment"`, `"financial-services"`, `"government-local"`, `"government-national"`, `"government-public-services"`, `"government-regional"`, `"healthcare"`, `"hospitality-leisure"`, `"infrastructure"`, `"insurance"`, `"manufacturing"`, `"mining"`, `"non-profit"`, `"pharmaceuticals"`, `"professional-services"`, `"retail"`, `"technology"`, `"telecommunications"`, `"transportation"`, `"utilities"` · default: `[]`
      - `technologies` (`put_PirProfilePut.1.organization.facts.technologies`; array of string, optional)
        - maxLength: `100` · minLength: `1` · default: `[]`
    - `schema_version` (`put_PirProfilePut.1.organization.schema_version`; number, required)
      - one of `1`
    - `additional_context` (`put_PirProfilePut.1.organization.additional_context`; string, optional)
      - maxLength: `2000` · minLength: `1`
  - `revision` (`put_PirProfilePut.1.revision`; integer, required) — The `revision` the change is based on; 0 when the account has no profile yet.
    - minimum: `0`
- `object`
  - `profile` (`put_PirProfilePut.2.profile`; string, required) — Who the organization is: its name, brands, domains, sector, regions, key systems and suppliers. Shared by all of the account's PIRs to judge how relevant intelligence is to the organization.
    - maxLength: `4000` · minLength: `1`
  - `revision` (`put_PirProfilePut.2.revision`; integer, optional) — The `revision` the change is based on; 0 when the account has no profile yet.
    - minimum: `0`

## Example request

```json
{
  "organization": {
    "additional_context": "string",
    "facts": {
      "brands": [],
      "domains": [],
      "key_suppliers": [],
      "operating_countries": [],
      "organization_name": "string",
      "peers": [],
      "protected_targets": [],
      "sectors": [],
      "technologies": []
    },
    "schema_version": 1
  },
  "revision": 0
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence profile replace
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/profile \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"organization":{"facts":{"organization_name":"<organization_name>"},"schema_version":1},"revision":0}'
```

## Responses

### 200

Organization profile saved

### 400

Invalid profile, such as blank or longer than 4,000 characters

### 409

`revision` is not the stored profile's, a concurrent write won, or free text was sent for a structured profile


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/profile/methods/replace/index.md
