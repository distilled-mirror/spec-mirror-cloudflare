---
title: "Update a WAF package"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a WAF package

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages

`PATCH /zones/{zone_id}/firewall/waf/packages/{package_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages/{package_id}`

Updates a WAF package. You can update the sensitivity and the action of an anomaly detection WAF package.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `package_id` (`waf-packages-update-a-waf-package.path.package_id`; string, required) — Defines a package identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`waf-packages-update-a-waf-package.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `action_mode` (`waf-packages-update-a-waf-package.action_mode`; string, optional) — The default action performed by the rules in the WAF package.
  - one of `"simulate"`, `"block"`, `"challenge"` · default: `"challenge"`
- `sensitivity` (`waf-packages-update-a-waf-package.sensitivity`; string, optional) — The sensitivity of the WAF package.
  - one of `"high"`, `"medium"`, `"low"`, `"off"` · default: `"high"`

## Example request

```json
{
  "action_mode": "simulate",
  "sensitivity": "high"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages/$PACKAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Update a WAF package response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "description": "Covers OWASP Top 10 vulnerabilities and more.",
    "detection_mode": "anomaly",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "name": "OWASP ModSecurity Core Rule Set",
    "status": "active",
    "zone_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "action_mode": "simulate",
    "sensitivity": "high"
  },
  "success": true
}
```

- `errors` (`waf-packages-update-a-waf-package.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-packages-update-a-waf-package.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-packages-update-a-waf-package.response.200.errors.message`; string, required)
- `messages` (`waf-packages-update-a-waf-package.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-packages-update-a-waf-package.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-packages-update-a-waf-package.response.200.messages.message`; string, required)
- `result` (`waf-packages-update-a-waf-package.response.200.result`; object, required)
  - `description` (`waf-packages-update-a-waf-package.response.200.result.description`; string, required) — A summary of the purpose/function of the WAF package.
    - example: `"Covers OWASP Top 10 vulnerabilities and more."`
  - `detection_mode` (`waf-packages-update-a-waf-package.response.200.result.detection_mode`; string, required) — When a WAF package uses anomaly detection, each rule is given a score when triggered. If the total score of all triggered rules exceeds the sensitivity defined on the WAF package, the action defined on the package will be taken.
    - example: `"anomaly"`
  - `id` (`waf-packages-update-a-waf-package.response.200.result.id`; string, required) — Defines an identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`waf-packages-update-a-waf-package.response.200.result.name`; string, required) — The name of the WAF package.
    - example: `"OWASP ModSecurity Core Rule Set"`
  - `zone_id` (`waf-packages-update-a-waf-package.response.200.result.zone_id`; string, required) — Defines an identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `action_mode` (`waf-packages-update-a-waf-package.response.200.result.action_mode`; string, required) — The default action performed by the rules in the WAF package.
    - one of `"simulate"`, `"block"`, `"challenge"` · default: `"challenge"`
  - `sensitivity` (`waf-packages-update-a-waf-package.response.200.result.sensitivity`; string, required) — The sensitivity of the WAF package.
    - one of `"high"`, `"medium"`, `"low"`, `"off"` · default: `"high"`
  - `status` (`waf-packages-update-a-waf-package.response.200.result.status`; string, optional) — When set to `active`, indicates that the WAF package will be applied to the zone.
    - one of `"active"` · default: `"active"`
- `success` (`waf-packages-update-a-waf-package.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update a WAF package response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`waf-packages-update-a-waf-package.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-packages-update-a-waf-package.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-packages-update-a-waf-package.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-packages-update-a-waf-package.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/methods/edit/index.md
