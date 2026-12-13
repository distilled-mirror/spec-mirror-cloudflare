---
title: "Get transformation flows"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get transformation flows

Path: API Reference › Images › Flows

`GET /zones/{zone_id}/images/v1/flows`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/images/v1/flows`

Get the current transformation flows configuration for a zone.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`get_FlowsGet.path.zone_id`; string, required) — Zone identifier.

## Code samples

### cf CLI

```cf
cf images flows get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/images/v1/flows \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get flows config

#### Example

```json
{
  "result": {
    "etag": "string",
    "flows": [
      {
        "enabled": true,
        "provider": "fastly",
        "type": "provider",
        "version": 0
      }
    ],
    "version": 2
  },
  "success": true
}
```

- `result` (`get_FlowsGet.response.200.result`; object, required)
  - `flows` (`get_FlowsGet.response.200.result.flows`; array\<one of\>, required)
    - every option has:
      - `enabled` (`<option>.enabled`; boolean, required)
    - one of the following, each adding:
      - `object` (`get_FlowsGet.response.200.result.flows.1`)
        - `provider` (`get_FlowsGet.response.200.result.flows.1.provider`; string, required)
          - one of `"fastly"`
        - `type` (`get_FlowsGet.response.200.result.flows.1.type`; string, required)
          - one of `"provider"`
        - `version` (`get_FlowsGet.response.200.result.flows.1.version`; number, required)
      - `object` (`get_FlowsGet.response.200.result.flows.2`)
        - `name` (`get_FlowsGet.response.200.result.flows.2.name`; string, required)
        - `transformations` (`get_FlowsGet.response.200.result.flows.2.transformations`; array of object, required)
          - `key` (`get_FlowsGet.response.200.result.flows.2.transformations.key`; string, required)
          - `value` (`get_FlowsGet.response.200.result.flows.2.transformations.value`; string, required)
        - `trigger` (`get_FlowsGet.response.200.result.flows.2.trigger`; one of, required)
          - one of the following:
            - `object`
              - `triggers` (`get_FlowsGet.response.200.result.flows.2.trigger.1.triggers`; array of object, required)
              - `type` (`get_FlowsGet.response.200.result.flows.2.trigger.1.type`; string, required)
                - one of `"and"`
            - `object`
              - `triggers` (`get_FlowsGet.response.200.result.flows.2.trigger.2.triggers`; array of object, required)
              - `type` (`get_FlowsGet.response.200.result.flows.2.trigger.2.type`; string, required)
                - one of `"or"`
            - `object`
              - `paths` (`get_FlowsGet.response.200.result.flows.2.trigger.3.paths`; array of string, required)
              - `type` (`get_FlowsGet.response.200.result.flows.2.trigger.3.type`; string, required)
                - one of `"path"`
            - `object`
              - `extensions` (`get_FlowsGet.response.200.result.flows.2.trigger.4.extensions`; array of string, required)
              - `type` (`get_FlowsGet.response.200.result.flows.2.trigger.4.type`; string, required)
                - one of `"extension"`
            - `object`
              - `params` (`get_FlowsGet.response.200.result.flows.2.trigger.5.params`; array of object, required)
                - `key` (`get_FlowsGet.response.200.result.flows.2.trigger.5.params.key`; string, required)
                - `value` (`get_FlowsGet.response.200.result.flows.2.trigger.5.params.value`; string, required)
              - `type` (`get_FlowsGet.response.200.result.flows.2.trigger.5.type`; string, required)
                - one of `"query-param"`
        - `type` (`get_FlowsGet.response.200.result.flows.2.type`; string, required)
          - one of `"custom"`
  - `version` (`get_FlowsGet.response.200.result.version`; number, required)
    - one of `2`
  - `etag` (`get_FlowsGet.response.200.result.etag`; string, optional)
- `success` (`get_FlowsGet.response.200.success`; boolean, required)

### 4XX

Get flows config failure

#### Example

```json
{
  "error": {},
  "success": true
}
```

- `error` (`get_FlowsGet.response.4XX.error`; object, required)
- `success` (`get_FlowsGet.response.4XX.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/images/flows/methods/get/index.md
