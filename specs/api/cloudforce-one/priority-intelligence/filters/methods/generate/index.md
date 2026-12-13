---
title: "Generate event filters from a PIR"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate event filters from a PIR

Path: API Reference › Cloudforce One › Priority Intelligence › Filters

`POST /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/filters/generate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/filters/generate`

Translates a natural-language Priority Intelligence Requirement into Threat Events `searchBranches` with Workers AI. Terms that cannot be expressed as event filters are returned in `unresolved_terms`. Nothing is stored or executed.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PirFilterGenerate.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `requirement` (`post_PirFilterGenerate.requirement`; string, required) — Natural-language Priority Intelligence Requirement.
  - maxLength: `4000` · minLength: `1` · example: `"Track North Korean or Russian actors phishing banks in the United States"`

## Example request

```json
{
  "requirement": "Track North Korean or Russian actors phishing banks in the United States"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence filters generate \
    --requirement <requirement>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/filters/generate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"requirement":"Track North Korean or Russian actors phishing banks in the United States"}'
```

## Responses

### 200

Generated filters

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "result": {
    "branches": [
      [
        {
          "field": "attacker",
          "op": "equals",
          "value": "string"
        }
      ]
    ],
    "coverage": "full",
    "intent": {
      "clauses": [
        {
          "actors": [
            "string"
          ],
          "attacker_countries": [
            "string"
          ],
          "categories": [
            "string"
          ],
          "cves": [
            "string"
          ],
          "keywords": [
            "string"
          ],
          "target_countries": [
            "string"
          ],
          "target_industries": [
            "string"
          ],
          "techniques": [
            "string"
          ]
        }
      ],
      "exclusions": {
        "actors": [],
        "attacker_countries": [],
        "categories": [],
        "cves": [],
        "keywords": [],
        "target_countries": [],
        "target_industries": [],
        "techniques": []
      },
      "indicators": [
        "string"
      ],
      "unsupported_terms": [
        "string"
      ]
    },
    "model": "string",
    "unresolved_terms": [
      {
        "reason": "unknown_country",
        "term": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`post_PirFilterGenerate.response.200.errors`; array of object, required)
  - `message` (`post_PirFilterGenerate.response.200.errors.message`; string, required)
  - `code` (`post_PirFilterGenerate.response.200.errors.code`; number, optional)
  - `expected` (`post_PirFilterGenerate.response.200.errors.expected`; string, optional)
  - `path` (`post_PirFilterGenerate.response.200.errors.path`; array of string, optional)
- `messages` (`post_PirFilterGenerate.response.200.messages`; array of object, required)
  - `message` (`post_PirFilterGenerate.response.200.messages.message`; string, required)
  - `code` (`post_PirFilterGenerate.response.200.messages.code`; number, optional)
  - `expected` (`post_PirFilterGenerate.response.200.messages.expected`; string, optional)
  - `path` (`post_PirFilterGenerate.response.200.messages.path`; array of string, optional)
- `result` (`post_PirFilterGenerate.response.200.result`; object, required)
  - `branches` (`post_PirFilterGenerate.response.200.result.branches`; array of array\<any of\>, required) — Event List `searchBranches`: filters within a branch are ANDed, branches are ORed. Empty when coverage is `none`.
  - `coverage` (`post_PirFilterGenerate.response.200.result.coverage`; string, required) — `full`: every term resolved. `partial`: some terms are unresolved. `none`: no filter could be generated.
    - one of `"full"`, `"partial"`, `"none"`
  - `intent` (`post_PirFilterGenerate.response.200.result.intent`; object, required) — Structured intent extracted from the requirement, before catalog resolution.
    - `clauses` (`post_PirFilterGenerate.response.200.result.intent.clauses`; array of object, required)
      - `actors` (`post_PirFilterGenerate.response.200.result.intent.clauses.actors`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `attacker_countries` (`post_PirFilterGenerate.response.200.result.intent.clauses.attacker_countries`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `categories` (`post_PirFilterGenerate.response.200.result.intent.clauses.categories`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `cves` (`post_PirFilterGenerate.response.200.result.intent.clauses.cves`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `keywords` (`post_PirFilterGenerate.response.200.result.intent.clauses.keywords`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `target_countries` (`post_PirFilterGenerate.response.200.result.intent.clauses.target_countries`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `target_industries` (`post_PirFilterGenerate.response.200.result.intent.clauses.target_industries`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `techniques` (`post_PirFilterGenerate.response.200.result.intent.clauses.techniques`; array of string, required)
        - maxLength: `200` · minLength: `1`
    - `indicators` (`post_PirFilterGenerate.response.200.result.intent.indicators`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `unsupported_terms` (`post_PirFilterGenerate.response.200.result.intent.unsupported_terms`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `exclusions` (`post_PirFilterGenerate.response.200.result.intent.exclusions`; object, optional)
      - default: `{"actors":[],"attacker_countries":[],"categories":[],"cves":[],"keywords":[],"target_countries":[],"target_industries":[],"techniques":[]}`
      - `actors` (`post_PirFilterGenerate.response.200.result.intent.exclusions.actors`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `attacker_countries` (`post_PirFilterGenerate.response.200.result.intent.exclusions.attacker_countries`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `categories` (`post_PirFilterGenerate.response.200.result.intent.exclusions.categories`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `cves` (`post_PirFilterGenerate.response.200.result.intent.exclusions.cves`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `keywords` (`post_PirFilterGenerate.response.200.result.intent.exclusions.keywords`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `target_countries` (`post_PirFilterGenerate.response.200.result.intent.exclusions.target_countries`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `target_industries` (`post_PirFilterGenerate.response.200.result.intent.exclusions.target_industries`; array of string, required)
        - maxLength: `200` · minLength: `1`
      - `techniques` (`post_PirFilterGenerate.response.200.result.intent.exclusions.techniques`; array of string, required)
        - maxLength: `200` · minLength: `1`
  - `model` (`post_PirFilterGenerate.response.200.result.model`; string, required) — Workers AI model used for intent extraction.
  - `unresolved_terms` (`post_PirFilterGenerate.response.200.result.unresolved_terms`; array of object, required) — Requirement terms that could not be expressed as event filters.
    - `reason` (`post_PirFilterGenerate.response.200.result.unresolved_terms.reason`; string, required)
      - one of `"unknown_country"`, `"unknown_industry"`, `"unknown_category"`, `"no_matching_category"`, `"invalid_keyword"`, `"branch_limit"`, `"filter_limit"`, `"indicators_not_supported"`, `"no_matching_field"`
    - `term` (`post_PirFilterGenerate.response.200.result.unresolved_terms.term`; string, required)
- `success` (`post_PirFilterGenerate.response.200.success`; boolean, required)
  - one of `true`

### 400

Invalid requirement

### 429

Rate limit exceeded

### 502

Filter generation failed

### 503

Filter generation is not configured


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/filters/methods/generate/index.md
