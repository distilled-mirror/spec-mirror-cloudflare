---
title: "List managed PIR topics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List managed PIR topics

Path: API Reference › Cloudforce One › Priority Intelligence › Topics

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/topics`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/topics`

Returns the managed topics a structured PIR can follow, with their family, default question, relevance criteria, suggested actors and event rules. Suggested actors the account cannot see are left out. Topics change centrally; PIRs follow a topic's defaults wherever the customer has not changed them. Also returns `topic_families`, the picker's groups in display order, and `organization_types` for the organization profile form.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirTopicList.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence topics list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/topics \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Managed topics and organization types

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": {
    "organization_types": [
      {
        "description": "string",
        "id": "string",
        "label": "string",
        "sectors": [
          "aerospace"
        ],
        "suggested_protected_targets": [
          "organization"
        ]
      }
    ],
    "topic_families": [
      {
        "id": "string",
        "label": "string"
      }
    ],
    "topics": [
      {
        "actor_types": [
          "nation-state"
        ],
        "coverage_notes": [
          {
            "message": "string",
            "source": "articles"
          }
        ],
        "event_rules": [
          {
            "explanation": "string",
            "id": "string"
          }
        ],
        "family": "string",
        "filter_revision": 0,
        "intent_revision": 0,
        "motivations": [
          "personal-gain"
        ],
        "presentation_revision": 0,
        "profile_context": [
          "technologies"
        ],
        "question_template": "string",
        "recommended_event_source": "operational",
        "recommended_sectors": [
          "aerospace"
        ],
        "relevance_criteria": [
          {
            "band": "highly",
            "default_selected": true,
            "id": "string",
            "text": "string"
          }
        ],
        "suggested_actors": [
          {
            "alias": "string",
            "default_selected": true,
            "id": "string",
            "name": "string"
          }
        ],
        "title": "string",
        "topic_id": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`get_PirTopicList.response.200.errors`; array of object, required)
  - `message` (`get_PirTopicList.response.200.errors.message`; string, required)
- `messages` (`get_PirTopicList.response.200.messages`; array of object, required)
  - `message` (`get_PirTopicList.response.200.messages.message`; string, required)
- `result` (`get_PirTopicList.response.200.result`; object, required)
  - `organization_types` (`get_PirTopicList.response.200.result.organization_types`; array of object, required) — Shortcuts for the organization profile form, each suggesting `sectors` and `suggested_protected_targets` for the customer to confirm. A type is never saved; topics are recommended by the profile's confirmed sectors, matched against each topic's `recommended_sectors`.
    - `description` (`get_PirTopicList.response.200.result.organization_types.description`; string, required)
    - `id` (`get_PirTopicList.response.200.result.organization_types.id`; string, required)
    - `label` (`get_PirTopicList.response.200.result.organization_types.label`; string, required)
    - `sectors` (`get_PirTopicList.response.200.result.organization_types.sectors`; array of string, required)
      - one of `"aerospace"`, `"agriculture"`, `"automotive"`, `"chemical"`, `"commercial"`, `"communications"`, `"construction"`, `"defense"`, `"education"`, `"energy"`, `"entertainment"`, `"financial-services"`, `"government-local"`, `"government-national"`, `"government-public-services"`, `"government-regional"`, `"healthcare"`, `"hospitality-leisure"`, `"infrastructure"`, `"insurance"`, `"manufacturing"`, `"mining"`, `"non-profit"`, `"pharmaceuticals"`, `"professional-services"`, `"retail"`, `"technology"`, `"telecommunications"`, `"transportation"`, `"utilities"`
    - `suggested_protected_targets` (`get_PirTopicList.response.200.result.organization_types.suggested_protected_targets`; array of string, required)
      - one of `"organization"`, `"customers"`, `"employees"`, `"executives"`, `"partners"`, `"events"`, `"products-infrastructure"`
  - `topic_families` (`get_PirTopicList.response.200.result.topic_families`; array of object, required) — Groups for `topics`, in display order. Each topic names one in `family`.
    - `id` (`get_PirTopicList.response.200.result.topic_families.id`; string, required)
    - `label` (`get_PirTopicList.response.200.result.topic_families.label`; string, required) — English heading for the group.
  - `topics` (`get_PirTopicList.response.200.result.topics`; array of object, required)
    - `actor_types` (`get_PirTopicList.response.200.result.topics.actor_types`; array of string, required)
      - one of `"nation-state"`, `"crime-syndicate"`, `"criminal"`, `"activist"`, `"hacker"`, `"insider-disgruntled"`, `"insider-accidental"`, `"spy"`, `"terrorist"`, `"competitor"`, `"sensationalist"`
    - `coverage_notes` (`get_PirTopicList.response.200.result.topics.coverage_notes`; array of object, required)
      - `message` (`get_PirTopicList.response.200.result.topics.coverage_notes.message`; string, required)
      - `source` (`get_PirTopicList.response.200.result.topics.coverage_notes.source`; string, required)
        - one of `"articles"`, `"events"`
    - `event_rules` (`get_PirTopicList.response.200.result.topics.event_rules`; array of object, required)
      - `explanation` (`get_PirTopicList.response.200.result.topics.event_rules.explanation`; string, required)
      - `id` (`get_PirTopicList.response.200.result.topics.event_rules.id`; string, required)
    - `family` (`get_PirTopicList.response.200.result.topics.family`; string, required) — The `topic_families` entry this topic is listed under. New families can be added, so treat an unknown value as ungrouped.
    - `filter_revision` (`get_PirTopicList.response.200.result.topics.filter_revision`; integer, required)
    - `intent_revision` (`get_PirTopicList.response.200.result.topics.intent_revision`; integer, required)
    - `motivations` (`get_PirTopicList.response.200.result.topics.motivations`; array of string, required)
      - one of `"personal-gain"`, `"organizational-gain"`, `"ideology"`, `"dominance"`, `"notoriety"`, `"coercion"`, `"revenge"`
    - `presentation_revision` (`get_PirTopicList.response.200.result.topics.presentation_revision`; integer, required)
    - `profile_context` (`get_PirTopicList.response.200.result.topics.profile_context`; array of string, required) — Inherited facts this topic emphasizes: listed as Highly relevant and available to its event rules. Every PIR inherits every fact.
      - one of `"technologies"`, `"key_suppliers"`
    - `question_template` (`get_PirTopicList.response.200.result.topics.question_template`; string, required) — English question; only `{targets}` and `{regions}` are substituted.
    - `recommended_event_source` (`get_PirTopicList.response.200.result.topics.recommended_event_source`; string, required) — The `definition.event_source` to pre-select when setting up a PIR on this topic, such as `analytics` for a topic built on telemetry. A hint only: a definition without `event_source` is still `operational`.
      - one of `"operational"`, `"analytics"`
    - `recommended_sectors` (`get_PirTopicList.response.200.result.topics.recommended_sectors`; array of string, required)
      - one of `"aerospace"`, `"agriculture"`, `"automotive"`, `"chemical"`, `"commercial"`, `"communications"`, `"construction"`, `"defense"`, `"education"`, `"energy"`, `"entertainment"`, `"financial-services"`, `"government-local"`, `"government-national"`, `"government-public-services"`, `"government-regional"`, `"healthcare"`, `"hospitality-leisure"`, `"infrastructure"`, `"insurance"`, `"manufacturing"`, `"mining"`, `"non-profit"`, `"pharmaceuticals"`, `"professional-services"`, `"retail"`, `"technology"`, `"telecommunications"`, `"transportation"`, `"utilities"`
    - `relevance_criteria` (`get_PirTopicList.response.200.result.topics.relevance_criteria`; array of object, required)
      - `band` (`get_PirTopicList.response.200.result.topics.relevance_criteria.band`; string, required)
        - one of `"highly"`, `"somewhat"`, `"not"`
      - `default_selected` (`get_PirTopicList.response.200.result.topics.relevance_criteria.default_selected`; boolean, required)
      - `id` (`get_PirTopicList.response.200.result.topics.relevance_criteria.id`; string, required)
      - `text` (`get_PirTopicList.response.200.result.topics.relevance_criteria.text`; string, required)
    - `suggested_actors` (`get_PirTopicList.response.200.result.topics.suggested_actors`; array of object, required) — Suggestions the account can see; others are left out.
      - `alias` (`get_PirTopicList.response.200.result.topics.suggested_actors.alias`; string, required, nullable)
      - `default_selected` (`get_PirTopicList.response.200.result.topics.suggested_actors.default_selected`; boolean, required)
      - `id` (`get_PirTopicList.response.200.result.topics.suggested_actors.id`; string, required)
      - `name` (`get_PirTopicList.response.200.result.topics.suggested_actors.name`; string, required)
    - `title` (`get_PirTopicList.response.200.result.topics.title`; string, required)
    - `topic_id` (`get_PirTopicList.response.200.result.topics.topic_id`; string, required)
- `success` (`get_PirTopicList.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/topics/methods/list/index.md
