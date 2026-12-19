---
title: "Get a Zero Wire briefing"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a Zero Wire briefing

Path: API Reference › Radar › Zero Wire › Briefings

`GET /radar/zero_wire/briefings/{slug}`

URL: `https://api.cloudflare.com/client/v4/radar/zero_wire/briefings/{slug}`

Retrieves a published Zero Wire briefing: its risk, recommended steps, Cloudflare product coverage, dated updates and sources.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `slug` (`radar-get-zero-wire-briefing.path.slug`; string, required) — The briefing's slug.
  - maxLength: `200` · pattern: `^[a-z0-9]+(?:-[a-z0-9]+)*$` · example: `"exampleserver-remote-administration-rce"`

## Code samples

### cf CLI

```cf
cf radar zero-wire briefings get <slug>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/zero_wire/briefings/$SLUG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "briefing": {
      "affectedDeployments": "string",
      "blogPost": {
        "label": "Vendor advisory",
        "url": "https://example.com/advisory"
      },
      "cves": [
        "CVE-2026-1234"
      ],
      "dateModified": "2026-12-01",
      "datePublished": "2026-12-01",
      "details": "string",
      "lastReviewed": "2026-12-01",
      "mainAction": "PATCH",
      "mitigationAvailable": true,
      "productCoverage": {
        "callToAction": {
          "description": "string",
          "links": [
            {
              "label": "Vendor advisory",
              "url": "https://example.com/advisory"
            }
          ]
        },
        "mitigations": {
          "waf": {
            "rules": [
              {
                "cves": [],
                "plans": []
              }
            ]
          }
        },
        "text": "string"
      },
      "recommendedAction": {
        "assessmentPrompt": "string",
        "description": "string",
        "steps": [
          {
            "links": [
              {}
            ],
            "text": "string"
          }
        ]
      },
      "risk": "string",
      "serviceStatus": "string",
      "slug": "exampleserver-remote-administration-rce",
      "sources": [
        {
          "description": "string",
          "links": [
            {
              "label": "Vendor advisory",
              "url": "https://example.com/advisory"
            }
          ],
          "title": "string"
        }
      ],
      "summary": "string",
      "tags": [
        "RCE",
        "ExampleServer"
      ],
      "title": "ExampleServer remote administration RCE",
      "updates": [
        {
          "date": "2026-12-01",
          "links": [
            {
              "text": "string",
              "url": "string"
            }
          ],
          "text": "string"
        }
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-zero-wire-briefing.response.200.result`; object, required)
  - `briefing` (`radar-get-zero-wire-briefing.response.200.result.briefing`; object, required) — The briefing.
    - `cves` (`radar-get-zero-wire-briefing.response.200.result.briefing.cves`; array of string, required) — The CVEs the briefing covers.
      - example: `["CVE-2026-1234"]`
    - `dateModified` (`radar-get-zero-wire-briefing.response.200.result.briefing.dateModified`; string, required) — The latest update, or `lastReviewed` for a briefing without updates. Briefings are sorted by it, newest first.
      - format: `date` · example: `"2026-12-01"`
    - `datePublished` (`radar-get-zero-wire-briefing.response.200.result.briefing.datePublished`; string, required) — The first update, or `lastReviewed` for a briefing without updates.
      - format: `date` · example: `"2026-12-01"`
    - `lastReviewed` (`radar-get-zero-wire-briefing.response.200.result.briefing.lastReviewed`; string, required) — When the evidence was last reviewed.
      - format: `date` · example: `"2026-12-01"`
    - `mitigationAvailable` (`radar-get-zero-wire-briefing.response.200.result.briefing.mitigationAvailable`; boolean, required) — Whether a Cloudflare product mitigates the threat.
    - `recommendedAction` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction`; object, required)
      - `description` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction.description`; string, required) — The recommended action. Plain text; paragraphs are separated by a blank line.
      - `steps` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction.steps`; array of object, required) — The procedure, in order.
        - `links` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction.steps.links`; array of object, required) — Sources for the step.
          - `label` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction.steps.links.label`; string, required) — What the link opens.
            - example: `"Vendor advisory"`
          - `url` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction.steps.links.url`; string, required) — The URL.
            - example: `"https://example.com/advisory"`
        - `text` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction.steps.text`; string, required) — One step. Plain text; paragraphs are separated by a blank line.
      - `assessmentPrompt` (`radar-get-zero-wire-briefing.response.200.result.briefing.recommendedAction.assessmentPrompt`; string, optional) — A read-only assessment task for an AI agent. Plain text; paragraphs are separated by a blank line.
    - `risk` (`radar-get-zero-wire-briefing.response.200.result.briefing.risk`; string, required) — Why to act. Plain text; paragraphs are separated by a blank line.
    - `slug` (`radar-get-zero-wire-briefing.response.200.result.briefing.slug`; string, required) — The briefing's ID, which never changes once published.
      - example: `"exampleserver-remote-administration-rce"`
    - `sources` (`radar-get-zero-wire-briefing.response.200.result.briefing.sources`; array of object, required) — Advisories, CVE records and research behind the briefing.
      - `links` (`radar-get-zero-wire-briefing.response.200.result.briefing.sources.links`; array of object, required)
        - `label` (`radar-get-zero-wire-briefing.response.200.result.briefing.sources.links.label`; string, required) — What the link opens.
          - example: `"Vendor advisory"`
        - `url` (`radar-get-zero-wire-briefing.response.200.result.briefing.sources.links.url`; string, required) — The URL.
          - example: `"https://example.com/advisory"`
      - `title` (`radar-get-zero-wire-briefing.response.200.result.briefing.sources.title`; string, required)
      - `description` (`radar-get-zero-wire-briefing.response.200.result.briefing.sources.description`; string, optional) — What the source shows. Plain text; paragraphs are separated by a blank line.
    - `summary` (`radar-get-zero-wire-briefing.response.200.result.briefing.summary`; string, required) — The issue and its direct consequence. Plain text; paragraphs are separated by a blank line.
    - `tags` (`radar-get-zero-wire-briefing.response.200.result.briefing.tags`; array of string, required) — Topic tags; the CVEs are in `cves`.
      - example: `["RCE","ExampleServer"]`
    - `title` (`radar-get-zero-wire-briefing.response.200.result.briefing.title`; string, required) — Names the affected product and the issue.
      - example: `"ExampleServer remote administration RCE"`
    - `updates` (`radar-get-zero-wire-briefing.response.200.result.briefing.updates`; array of object, required) — Meaningful changes, newest first.
      - `date` (`radar-get-zero-wire-briefing.response.200.result.briefing.updates.date`; string, required) — When the change happened.
        - format: `date` · example: `"2026-12-01"`
      - `links` (`radar-get-zero-wire-briefing.response.200.result.briefing.updates.links`; array of object, required) — In text order.
        - `text` (`radar-get-zero-wire-briefing.response.200.result.briefing.updates.links.text`; string, required) — The exact phrase of the update's `text` the link is on.
        - `url` (`radar-get-zero-wire-briefing.response.200.result.briefing.updates.links.url`; string, required)
      - `text` (`radar-get-zero-wire-briefing.response.200.result.briefing.updates.text`; string, required) — What changed. Plain text; paragraphs are separated by a blank line.
    - `affectedDeployments` (`radar-get-zero-wire-briefing.response.200.result.briefing.affectedDeployments`; string, optional) — The deployments the issue affects. Plain text; paragraphs are separated by a blank line.
    - `blogPost` (`radar-get-zero-wire-briefing.response.200.result.briefing.blogPost`; object, optional) — A related Cloudflare blog post.
      - `label` (`radar-get-zero-wire-briefing.response.200.result.briefing.blogPost.label`; string, required) — What the link opens.
        - example: `"Vendor advisory"`
      - `url` (`radar-get-zero-wire-briefing.response.200.result.briefing.blogPost.url`; string, required) — The URL.
        - example: `"https://example.com/advisory"`
    - `details` (`radar-get-zero-wire-briefing.response.200.result.briefing.details`; string, optional) — The mechanism and affected scope. Plain text; paragraphs are separated by a blank line.
    - `mainAction` (`radar-get-zero-wire-briefing.response.200.result.briefing.mainAction`; string, optional) — The reader's main action. Left out when the briefing sets none, or one this API doesn't know yet.
      - one of `"PATCH"`, `"ASSESS"`, `"UPDATE"`, `"REVIEW"`
    - `productCoverage` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage`; object, optional) — Left out when the briefing lists no coverage.
      - `mitigations` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.mitigations`; object, required) — Mitigations keyed by product; a product without any is left out.
        - `waf` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.mitigations.waf`; object, optional)
          - `rules` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.mitigations.waf.rules`; array of object, required)
            - `cves` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.mitigations.waf.rules.cves`; array of string, required) — The CVEs the rule covers.
            - `name` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.mitigations.waf.rules.name`; string, required) — As named in the dashboard.
            - `plans` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.mitigations.waf.rules.plans`; array of string, required) — The plans whose ruleset includes the rule. Empty when unknown.
              - one of `"FREE"`, `"PAID"`
            - `defaultAction` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.mitigations.waf.rules.defaultAction`; string, optional) — The rule's default action, when known.
              - one of `"BLOCK"`, `"LOG"`
      - `callToAction` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.callToAction`; object, optional)
        - `links` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.callToAction.links`; array of object, required) — A link per action, such as a dashboard page.
          - `label` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.callToAction.links.label`; string, required) — What the link opens.
            - example: `"Vendor advisory"`
          - `url` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.callToAction.links.url`; string, required) — The URL.
            - example: `"https://example.com/advisory"`
        - `description` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.callToAction.description`; string, optional) — What to check. Plain text; paragraphs are separated by a blank line.
      - `text` (`radar-get-zero-wire-briefing.response.200.result.briefing.productCoverage.text`; string, optional) — How Cloudflare products cover the threat. Plain text; paragraphs are separated by a blank line.
    - `serviceStatus` (`radar-get-zero-wire-briefing.response.200.result.briefing.serviceStatus`; string, optional) — Cloudflare's approved statement on its own services. Plain text; paragraphs are separated by a blank line.
- `success` (`radar-get-zero-wire-briefing.response.200.success`; boolean, required)
  - example: `true`

### 404

No published briefing has this slug.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`radar-get-zero-wire-briefing.response.404.errors`; array of object, required)
  - `code` (`radar-get-zero-wire-briefing.response.404.errors.code`; integer, required)
  - `message` (`radar-get-zero-wire-briefing.response.404.errors.message`; string, required)
- `success` (`radar-get-zero-wire-briefing.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/zero-wire/briefings/methods/get/index.md
