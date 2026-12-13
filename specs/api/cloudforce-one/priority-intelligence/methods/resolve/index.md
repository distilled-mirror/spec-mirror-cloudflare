---
title: "Resolve structured PIR answers without saving"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Resolve structured PIR answers without saving

Path: API Reference › Cloudforce One › Priority Intelligence

`POST /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/resolve`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/resolve`

Returns the requirement and event query that saving `definition` would generate, using the account's current organization profile and topic. `resolved.issues` lists problems that would block saving, and `resolved.notices` inputs that would be ignored. The query is compiled for `resolved.event_source`, `operational` unless `definition.event_source` is `analytics`: search only datasets of that kind. Analytics events have no tags, so their CVEs are matched in event text. Search events with `resolved.event_plan.branches`: a beta value for running searches, not a stable contract, which changes whenever a topic's event rules change. Show `resolved.event_plan.rules[].explanation` to explain matches. Send `resolved.based_on` with the save so it fails with 409 if the profile or topic changes in between. Nothing is saved, and no model is called.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PirResolve.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `definition` (`post_PirResolve.definition`; cloudforce-one-events\_PirDefinition, required) — Structured PIR answers. `managed` follows a topic from `GET /topics`; `custom` has its own question and criteria. The requirement text and event query are generated from it.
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
    - `object` (`post_PirResolve.definition.1`)
      - `mode` (`post_PirResolve.definition.1.mode`; string, required)
        - one of `"managed"`
      - `topic_id` (`post_PirResolve.definition.1.topic_id`; string, required)
        - maxLength: `100` · minLength: `1`
      - `additional_criteria` (`post_PirResolve.definition.1.additional_criteria`; array of object, optional)
        - default: `[]`
        - `band` (`post_PirResolve.definition.1.additional_criteria.band`; string, required)
          - one of `"highly"`, `"somewhat"`, `"not"`
        - `id` (`post_PirResolve.definition.1.additional_criteria.id`; string, required)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$`
        - `text` (`post_PirResolve.definition.1.additional_criteria.text`; string, required)
          - maxLength: `300` · minLength: `1`
      - `criterion_selections` (`post_PirResolve.definition.1.criterion_selections`; object, optional)
        - default: `{"add":[],"remove":[]}`
        - `add` (`post_PirResolve.definition.1.criterion_selections.add`; array of string, optional)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$` · default: `[]`
        - `remove` (`post_PirResolve.definition.1.criterion_selections.remove`; array of string, optional)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$` · default: `[]`
      - `question` (`post_PirResolve.definition.1.question`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`post_PirResolve.definition.1.question.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`post_PirResolve.definition.1.question.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`post_PirResolve.definition.1.question.2.value`; string, required)
              - maxLength: `1000` · minLength: `1`
      - `title` (`post_PirResolve.definition.1.title`; one of, optional)
        - default: `{"mode":"inherit"}`
        - one of the following:
          - `object`
            - `mode` (`post_PirResolve.definition.1.title.1.mode`; string, required)
              - one of `"inherit"`
          - `object`
            - `mode` (`post_PirResolve.definition.1.title.2.mode`; string, required)
              - one of `"replace"`
            - `value` (`post_PirResolve.definition.1.title.2.value`; string, required)
              - maxLength: `200` · minLength: `1`
    - `object` (`post_PirResolve.definition.2`)
      - `mode` (`post_PirResolve.definition.2.mode`; string, required)
        - one of `"custom"`
      - `question` (`post_PirResolve.definition.2.question`; string, required)
        - maxLength: `1000` · minLength: `1`
      - `relevance_criteria` (`post_PirResolve.definition.2.relevance_criteria`; array of object, required)
        - `band` (`post_PirResolve.definition.2.relevance_criteria.band`; string, required)
          - one of `"highly"`, `"somewhat"`, `"not"`
        - `id` (`post_PirResolve.definition.2.relevance_criteria.id`; string, required)
          - pattern: `^[a-z0-9][a-z0-9-]{0,63}$`
        - `text` (`post_PirResolve.definition.2.relevance_criteria.text`; string, required)
          - maxLength: `300` · minLength: `1`
      - `title` (`post_PirResolve.definition.2.title`; string, required)
        - maxLength: `200` · minLength: `1`

## Example request

```json
{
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
  }
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence resolve \
    --definition-mode <definition-mode> \
    --definition-schema-version <definition-schema-version>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/resolve \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"definition":{"mode":"managed","schema_version":1,"topic_id":"<topic_id>"}}'
```

## Responses

### 200

The resolved PIR and what it was based on

### 400

Invalid definition, or an unknown topic


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/methods/resolve/index.md
