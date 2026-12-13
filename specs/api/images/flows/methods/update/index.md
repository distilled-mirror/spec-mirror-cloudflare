---
title: "Update transformation flows"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update transformation flows

Path: API Reference › Images › Flows

`PUT /zones/{zone_id}/images/v1/flows`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/images/v1/flows`

Replace the entire transformation flows configuration for a zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`put_FlowsUpdate.path.zone_id`; string, required) — Zone identifier.

## Request body

- `flows` (`put_FlowsUpdate.flows`; array\<one of\>, required)
  - every option has:
    - `enabled` (`<option>.enabled`; boolean, required)
  - one of the following, each adding:
    - `object` (`put_FlowsUpdate.flows.1`)
      - `provider` (`put_FlowsUpdate.flows.1.provider`; string, required)
        - one of `"fastly"`
      - `type` (`put_FlowsUpdate.flows.1.type`; string, required)
        - one of `"provider"`
      - `version` (`put_FlowsUpdate.flows.1.version`; number, required)
    - `object` (`put_FlowsUpdate.flows.2`)
      - `name` (`put_FlowsUpdate.flows.2.name`; string, required)
      - `transformations` (`put_FlowsUpdate.flows.2.transformations`; array of object, required)
        - `key` (`put_FlowsUpdate.flows.2.transformations.key`; string, required)
        - `value` (`put_FlowsUpdate.flows.2.transformations.value`; string, required)
      - `trigger` (`put_FlowsUpdate.flows.2.trigger`; one of, required)
        - one of the following:
          - `object`
            - `triggers` (`put_FlowsUpdate.flows.2.trigger.1.triggers`; array of object, required)
            - `type` (`put_FlowsUpdate.flows.2.trigger.1.type`; string, required)
              - one of `"and"`
          - `object`
            - `triggers` (`put_FlowsUpdate.flows.2.trigger.2.triggers`; array of object, required)
            - `type` (`put_FlowsUpdate.flows.2.trigger.2.type`; string, required)
              - one of `"or"`
          - `object`
            - `paths` (`put_FlowsUpdate.flows.2.trigger.3.paths`; array of string, required)
            - `type` (`put_FlowsUpdate.flows.2.trigger.3.type`; string, required)
              - one of `"path"`
          - `object`
            - `extensions` (`put_FlowsUpdate.flows.2.trigger.4.extensions`; array of string, required)
            - `type` (`put_FlowsUpdate.flows.2.trigger.4.type`; string, required)
              - one of `"extension"`
          - `object`
            - `params` (`put_FlowsUpdate.flows.2.trigger.5.params`; array of object, required)
              - `key` (`put_FlowsUpdate.flows.2.trigger.5.params.key`; string, required)
              - `value` (`put_FlowsUpdate.flows.2.trigger.5.params.value`; string, required)
            - `type` (`put_FlowsUpdate.flows.2.trigger.5.type`; string, required)
              - one of `"query-param"`
      - `type` (`put_FlowsUpdate.flows.2.type`; string, required)
        - one of `"custom"`
- `version` (`put_FlowsUpdate.version`; number, required)
  - one of `2`
- `etag` (`put_FlowsUpdate.etag`; string, optional)

## Example request

```json
{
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
}
```

## Code samples

### cf CLI

```cf
cf images flows update \
    --flows <flows> \
    --config-version <config-version>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/images/v1/flows \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"flows":[{"enabled":true,"provider":"fastly","type":"provider","version":0}],"version":2}'
```

## Responses

### 200

Update flows config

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

- `result` (`put_FlowsUpdate.response.200.result`; object, required)
  - `flows` (`put_FlowsUpdate.response.200.result.flows`; array\<one of\>, required)
    - every option has:
      - `enabled` (`<option>.enabled`; boolean, required)
    - one of the following, each adding:
      - `object` (`put_FlowsUpdate.response.200.result.flows.1`)
        - `provider` (`put_FlowsUpdate.response.200.result.flows.1.provider`; string, required)
          - one of `"fastly"`
        - `type` (`put_FlowsUpdate.response.200.result.flows.1.type`; string, required)
          - one of `"provider"`
        - `version` (`put_FlowsUpdate.response.200.result.flows.1.version`; number, required)
      - `object` (`put_FlowsUpdate.response.200.result.flows.2`)
        - `name` (`put_FlowsUpdate.response.200.result.flows.2.name`; string, required)
        - `transformations` (`put_FlowsUpdate.response.200.result.flows.2.transformations`; array of object, required)
          - `key` (`put_FlowsUpdate.response.200.result.flows.2.transformations.key`; string, required)
          - `value` (`put_FlowsUpdate.response.200.result.flows.2.transformations.value`; string, required)
        - `trigger` (`put_FlowsUpdate.response.200.result.flows.2.trigger`; one of, required)
          - one of the following:
            - `object`
              - `triggers` (`put_FlowsUpdate.response.200.result.flows.2.trigger.1.triggers`; array of object, required)
              - `type` (`put_FlowsUpdate.response.200.result.flows.2.trigger.1.type`; string, required)
                - one of `"and"`
            - `object`
              - `triggers` (`put_FlowsUpdate.response.200.result.flows.2.trigger.2.triggers`; array of object, required)
              - `type` (`put_FlowsUpdate.response.200.result.flows.2.trigger.2.type`; string, required)
                - one of `"or"`
            - `object`
              - `paths` (`put_FlowsUpdate.response.200.result.flows.2.trigger.3.paths`; array of string, required)
              - `type` (`put_FlowsUpdate.response.200.result.flows.2.trigger.3.type`; string, required)
                - one of `"path"`
            - `object`
              - `extensions` (`put_FlowsUpdate.response.200.result.flows.2.trigger.4.extensions`; array of string, required)
              - `type` (`put_FlowsUpdate.response.200.result.flows.2.trigger.4.type`; string, required)
                - one of `"extension"`
            - `object`
              - `params` (`put_FlowsUpdate.response.200.result.flows.2.trigger.5.params`; array of object, required)
                - `key` (`put_FlowsUpdate.response.200.result.flows.2.trigger.5.params.key`; string, required)
                - `value` (`put_FlowsUpdate.response.200.result.flows.2.trigger.5.params.value`; string, required)
              - `type` (`put_FlowsUpdate.response.200.result.flows.2.trigger.5.type`; string, required)
                - one of `"query-param"`
        - `type` (`put_FlowsUpdate.response.200.result.flows.2.type`; string, required)
          - one of `"custom"`
  - `version` (`put_FlowsUpdate.response.200.result.version`; number, required)
    - one of `2`
  - `etag` (`put_FlowsUpdate.response.200.result.etag`; string, optional)
- `success` (`put_FlowsUpdate.response.200.success`; boolean, required)

### 4XX

Update flows config failure

#### Example

```json
{
  "error": {},
  "success": true
}
```

- `error` (`put_FlowsUpdate.response.4XX.error`; object, required)
- `success` (`put_FlowsUpdate.response.4XX.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/images/flows/methods/update/index.md
