---
title: "Create a priority intelligence requirement"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a priority intelligence requirement

Path: API Reference › Cloudforce One › Priority Intelligence

`POST /accounts/{account_id}/cloudforce-one/v2/priority-intelligence`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence`

Creates a new PIR for the account. The cfone.priority_intelligence_requirement_limit entitlement sets how many PIRs can be active; drafts do not count, but the account can hold at most five times that many PIRs in total. A free-form PIR has a `requirement`, and an active one requires a query. A structured PIR has a `definition` instead; its requirement and event query are generated, and the response includes them in `resolved`.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PirCreate.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `based_on` (`post_PirCreate.based_on`; object, optional) — `resolved.based_on` from the resolution the user reviewed. Required with `definition`; if the organization profile or topic has changed since, the save fails with 409 and must be resolved again.
  - `profile_revision` (`post_PirCreate.based_on.profile_revision`; integer, required)
    - minimum: `0`
  - `topic_fingerprint` (`post_PirCreate.based_on.topic_fingerprint`; string, required, nullable)
    - pattern: `^[0-9a-f]{64}$`
- `dataset_scope` (`post_PirCreate.dataset_scope`; one of, optional) — `default`: every event dataset the account can read: Cloudforce One intelligence, datasets shared with the account, and the account's own datasets, such as Threat Signals. `datasets`: explicit dataset IDs. Analytics datasets are not matched. For a structured PIR, explicit datasets must be readable and match its `definition.event_source`. An active PIR can cover at most 50 datasets. Access is rechecked whenever the PIR is matched.
  - one of the following:
    - `object`
      - `type` (`post_PirCreate.dataset_scope.1.type`; string, required)
        - one of `"default"`
    - `object`
      - `dataset_ids` (`post_PirCreate.dataset_scope.2.dataset_ids`; array of string, required)
        - format: `uuid`
      - `type` (`post_PirCreate.dataset_scope.2.type`; string, required)
        - one of `"datasets"`
- `definition` (`post_PirCreate.definition`; cloudforce-one-events\_PirDefinition, optional) — Structured PIR answers. `managed` follows a topic from `GET /topics`; `custom` has its own question and criteria. The requirement text and event query are generated from it.
  - every option has:
    - `schema_version` (`<option>.schema_version`; number, required)
      - one of `1`
    - `event_source` (`<option>.event_source`; string, optional) — The event datasets the PIR searches: `operational` (the default) or `analytics`. Its event query only fits datasets of this kind. Required when replacing the definition of an `analytics` PIR.
      - one of `"operational"`, `"analytics"`
    - `selections` (`<option>.selections`; object, optional)
      - default: `{}`
      - `actor_notes` (`<option>.selections.actor_notes`; string, optional)
        - maxLength: `500` · minLength: `1`
      - `actor_types` (`<option>.selections.actor_types`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.actor_types.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.actor_types.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.actor_types.2.value`; array of string, required)
              - one of `"nation-state"`, `"crime-syndicate"`, `"criminal"`, `"activist"`, `"hacker"`, `"insider-disgruntled"`, `"insider-accidental"`, `"spy"`, `"terrorist"`, `"competitor"`, `"sensationalist"`
      - `actors` (`<option>.selections.actors`; object, optional)
        - default: `{"add":[],"remove":[]}`
        - `add` (`<option>.selections.actors.add`; array of string, optional)
          - format: `uuid` · default: `[]`
        - `remove` (`<option>.selections.actors.remove`; array of string, optional)
          - format: `uuid` · default: `[]`
      - `attributed_countries` (`<option>.selections.attributed_countries`; array of string, optional)
        - default: `[]`
      - `countries` (`<option>.selections.countries`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.countries.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.countries.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.countries.2.value`; array of string, required)
      - `cves` (`<option>.selections.cves`; array of string, optional)
        - pattern: `^CVE-\d{4}-\d{4,}$` · default: `[]`
      - `excluded_actors` (`<option>.selections.excluded_actors`; array of string, optional)
        - format: `uuid` · default: `[]`
      - `key_suppliers` (`<option>.selections.key_suppliers`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.key_suppliers.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.key_suppliers.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.key_suppliers.2.value`; array of object, required)
              - `name` (`<option>.selections.key_suppliers.2.value.name`; string, required)
                - maxLength: `200` · minLength: `1`
              - `domains` (`<option>.selections.key_suppliers.2.value.domains`; array of string, optional)
                - maxLength: `253` · pattern: `^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z][a-z0-9-]{0,62}$` · default: `[]`
      - `malware_tools` (`<option>.selections.malware_tools`; array of string, optional)
        - maxLength: `100` · minLength: `1` · default: `[]`
      - `motivations` (`<option>.selections.motivations`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.motivations.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.motivations.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.motivations.2.value`; array of string, required)
              - one of `"personal-gain"`, `"organizational-gain"`, `"ideology"`, `"dominance"`, `"notoriety"`, `"coercion"`, `"revenge"`
      - `peers` (`<option>.selections.peers`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.peers.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.peers.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.peers.2.value`; array of object, required)
              - `name` (`<option>.selections.peers.2.value.name`; string, required)
                - maxLength: `200` · minLength: `1`
              - `domains` (`<option>.selections.peers.2.value.domains`; array of string, optional)
                - maxLength: `253` · pattern: `^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z][a-z0-9-]{0,62}$` · default: `[]`
      - `sectors` (`<option>.selections.sectors`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.sectors.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.sectors.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.sectors.2.value`; array of string, required)
              - one of `"aerospace"`, `"agriculture"`, `"automotive"`, `"chemical"`, `"commercial"`, `"communications"`, `"construction"`, `"defense"`, `"education"`, `"energy"`, `"entertainment"`, `"financial-services"`, `"government-local"`, `"government-national"`, `"government-public-services"`, `"government-regional"`, `"healthcare"`, `"hospitality-leisure"`, `"infrastructure"`, `"insurance"`, `"manufacturing"`, `"mining"`, `"non-profit"`, `"pharmaceuticals"`, `"professional-services"`, `"retail"`, `"technology"`, `"telecommunications"`, `"transportation"`, `"utilities"`
      - `targets` (`<option>.selections.targets`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.targets.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.targets.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.targets.2.value`; array of string, required)
              - one of `"organization"`, `"customers"`, `"employees"`, `"executives"`, `"partners"`, `"events"`, `"products-infrastructure"`
      - `technique_ids` (`<option>.selections.technique_ids`; array of string, optional)
        - pattern: `^T\d{4}(?:\.\d{3})?$` · default: `[]`
      - `technologies` (`<option>.selections.technologies`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`<option>.selections.technologies.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`<option>.selections.technologies.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`<option>.selections.technologies.2.value`; array of string, required)
              - maxLength: `100` · minLength: `1`
  - one of the following, each adding:
    - `object` (`post_PirCreate.definition.1`)
      - `mode` (`post_PirCreate.definition.1.mode`; string, required)
        - one of `"managed"`
      - `topic_id` (`post_PirCreate.definition.1.topic_id`; string, required)
        - maxLength: `100` · minLength: `1`
      - `additional_criteria` (`post_PirCreate.definition.1.additional_criteria`; array of object, optional)
        - default: `[]`
        - `band` (`post_PirCreate.definition.1.additional_criteria.band`; string, required)
          - one of `"highly"`, `"somewhat"`, `"not"`
        - `id` (`post_PirCreate.definition.1.additional_criteria.id`; string, required)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$`
        - `text` (`post_PirCreate.definition.1.additional_criteria.text`; string, required)
          - maxLength: `300` · minLength: `1`
      - `criterion_selections` (`post_PirCreate.definition.1.criterion_selections`; object, optional)
        - default: `{"add":[],"remove":[]}`
        - `add` (`post_PirCreate.definition.1.criterion_selections.add`; array of string, optional)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$` · default: `[]`
        - `remove` (`post_PirCreate.definition.1.criterion_selections.remove`; array of string, optional)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$` · default: `[]`
      - `question` (`post_PirCreate.definition.1.question`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`post_PirCreate.definition.1.question.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`post_PirCreate.definition.1.question.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`post_PirCreate.definition.1.question.2.value`; string, required)
              - maxLength: `1000` · minLength: `1`
      - `title` (`post_PirCreate.definition.1.title`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`post_PirCreate.definition.1.title.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`post_PirCreate.definition.1.title.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`post_PirCreate.definition.1.title.2.value`; string, required)
              - maxLength: `200` · minLength: `1`
    - `object` (`post_PirCreate.definition.2`)
      - `mode` (`post_PirCreate.definition.2.mode`; string, required)
        - one of `"custom"`
      - `question` (`post_PirCreate.definition.2.question`; string, required)
        - maxLength: `1000` · minLength: `1`
      - `relevance_criteria` (`post_PirCreate.definition.2.relevance_criteria`; array of object, required)
        - `band` (`post_PirCreate.definition.2.relevance_criteria.band`; string, required)
          - one of `"highly"`, `"somewhat"`, `"not"`
        - `id` (`post_PirCreate.definition.2.relevance_criteria.id`; string, required)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$`
        - `text` (`post_PirCreate.definition.2.relevance_criteria.text`; string, required)
          - maxLength: `300` · minLength: `1`
      - `title` (`post_PirCreate.definition.2.title`; string, required)
        - maxLength: `200` · minLength: `1`
- `digest_interval_hours` (`post_PirCreate.digest_interval_hours`; integer, optional) — Hours between digests: 6, 12, or 24. Used only when `notification_mode` is `digest`.
  - one of `6`, `12`, `24` · default: `24`
- `intent` (`post_PirCreate.intent`; object, optional)
  - `clauses` (`post_PirCreate.intent.clauses`; array of object, required)
    - `actors` (`post_PirCreate.intent.clauses.actors`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `attacker_countries` (`post_PirCreate.intent.clauses.attacker_countries`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `categories` (`post_PirCreate.intent.clauses.categories`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `cves` (`post_PirCreate.intent.clauses.cves`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `keywords` (`post_PirCreate.intent.clauses.keywords`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `target_countries` (`post_PirCreate.intent.clauses.target_countries`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `target_industries` (`post_PirCreate.intent.clauses.target_industries`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `techniques` (`post_PirCreate.intent.clauses.techniques`; array of string, required)
      - maxLength: `200` · minLength: `1`
  - `indicators` (`post_PirCreate.intent.indicators`; array of string, required)
    - maxLength: `200` · minLength: `1`
  - `unsupported_terms` (`post_PirCreate.intent.unsupported_terms`; array of string, required)
    - maxLength: `200` · minLength: `1`
  - `exclusions` (`post_PirCreate.intent.exclusions`; object, optional)
    - default: `{"actors":[],"attacker_countries":[],"categories":[],"cves":[],"keywords":[],"target_countries":[],"target_industries":[],"techniques":[]}`
    - `actors` (`post_PirCreate.intent.exclusions.actors`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `attacker_countries` (`post_PirCreate.intent.exclusions.attacker_countries`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `categories` (`post_PirCreate.intent.exclusions.categories`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `cves` (`post_PirCreate.intent.exclusions.cves`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `keywords` (`post_PirCreate.intent.exclusions.keywords`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `target_countries` (`post_PirCreate.intent.exclusions.target_countries`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `target_industries` (`post_PirCreate.intent.exclusions.target_industries`; array of string, required)
      - maxLength: `200` · minLength: `1`
    - `techniques` (`post_PirCreate.intent.exclusions.techniques`; array of string, required)
      - maxLength: `200` · minLength: `1`
- `labels` (`post_PirCreate.labels`; array of string, optional)
  - maxLength: `100` · default: `[]`
- `model` (`post_PirCreate.model`; string, optional)
  - maxLength: `200` · minLength: `1`
- `notification_mode` (`post_PirCreate.notification_mode`; string, optional) — `none` or `digest`. Notifications are opt-in. `immediate` is reserved and currently rejected.
  - one of `"none"`, `"immediate"`, `"digest"` · default: `"none"`
- `priority` (`post_PirCreate.priority`; integer, optional)
  - minimum: `0` · default: `0`
- `query` (`post_PirCreate.query`; object, optional)
  - `branches` (`post_PirCreate.query.branches`; array of array\<any of\>, required) — Event List `searchBranches`: filters within a branch are ANDed, branches are ORed.
  - `version` (`post_PirCreate.query.version`; integer, optional) — Ignored. Accepted so a PIR read from the API can be sent back unchanged.
- `query_source` (`post_PirCreate.query_source`; string, optional)
  - one of `"generated"`, `"edited"`
- `requirement` (`post_PirCreate.requirement`; string, optional) — Free-form requirement. Required unless `definition` is sent.
  - maxLength: `4000` · minLength: `1`
- `status` (`post_PirCreate.status`; string, optional) — `draft`: not monitored. `active`: monitored, unless `pause_reason` is set. Setting `active` on a PIR with a `pause_reason` resumes it. Moving a PIR back to `draft` and activating it again starts matching afresh with a 30-day backfill.
  - one of `"draft"`, `"active"` · default: `"draft"`
- `title` (`post_PirCreate.title`; string, optional)
  - maxLength: `200` · minLength: `1`
- `tlp` (`post_PirCreate.tlp`; string, optional)
  - default: `"amber"`

## Example request

```json
{
  "based_on": {
    "profile_revision": 0,
    "topic_fingerprint": "string"
  },
  "dataset_scope": {
    "type": "default"
  },
  "definition": {
    "additional_criteria": [],
    "criterion_selections": {
      "add": [],
      "remove": []
    },
    "event_source": "operational",
    "mode": "managed",
    "question": {
      "mode": "inherit"
    },
    "schema_version": 1,
    "selections": {},
    "title": {
      "mode": "inherit"
    },
    "topic_id": "string"
  },
  "digest_interval_hours": 6,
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
  "labels": [],
  "model": "string",
  "notification_mode": "none",
  "priority": 0,
  "query": {
    "branches": [
      [
        {
          "field": "attacker",
          "op": "equals",
          "value": "string"
        }
      ]
    ],
    "version": 0
  },
  "query_source": "generated",
  "requirement": "string",
  "status": "draft",
  "title": "string",
  "tlp": "amber"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

PIR created successfully

### 400

Invalid PIR, such as an active free-form PIR without a query, or a definition with an unknown topic or a problem that blocks saving

### 403

Account not entitled to create PIRs

### 429

Active PIR quota or total PIR limit exceeded


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/methods/create/index.md
