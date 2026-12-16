---
title: "List an account or zone entry point ruleset's versions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List an account or zone entry point ruleset's versions

Path: API Reference › Rulesets › Entrypoint › Versions

`GET /{account_or_zone}/{account_or_zone_id}/rulesets/phases/{ruleset_phase}/entrypoint/versions`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/rulesets/phases/{ruleset_phase}/entrypoint/versions`

Fetches the versions of an account or zone entry point ruleset.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`listAccountEntrypointRulesetVersions.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `ruleset_phase` (`listAccountEntrypointRulesetVersions.path.ruleset_phase`; string, required) — The phase of the ruleset.
  - one of `"ddos_l4"`, `"ddos_l7"`, `"http_config_settings"`, `"http_custom_errors"`, `"http_log_custom_fields"`, `"http_ratelimit"`, `"http_request_cache_settings"`, `"http_request_dynamic_redirect"`, `"http_request_firewall_custom"`, `"http_request_firewall_managed"`, `"http_request_late_transform"`, `"http_request_origin"`, `"http_request_redirect"`, `"http_request_sanitize"`, `"http_request_sbfm"`, `"http_request_transform"`, `"http_response_cache_settings"`, `"http_response_compression"`, `"http_response_firewall_custom"`, `"http_response_firewall_managed"`, `"http_response_headers_transform"`, `"magic_transit"`, `"magic_transit_ids_managed"`, `"magic_transit_managed"`, `"magic_transit_ratelimit"` · example: `"http_request_firewall_custom"`
- `account_or_zone_id` (`listAccountEntrypointRulesetVersions.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[0-9a-f]{32}$` · example: `"abf9b32d38c5f572afde3336ec0ce302"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/rulesets/phases/$RULESET_PHASE/entrypoint/versions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const versions = await client.rulesets.phases.versions.list('http_request_firewall_custom', {
  account_id: 'account_id',
});

console.log(versions);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
versions = client.rulesets.phases.versions.list(
    ruleset_phase="http_request_firewall_custom",
    account_id="account_id",
)
print(versions)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rulesets"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  versions, err := client.Rulesets.Phases.Versions.List(
    context.TODO(),
    rulesets.PhaseHTTPRequestFirewallCustom,
    rulesets.PhaseVersionListParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", versions)
}

```

## Responses

### 200

A rulesets response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": [
    {
      "description": "A description for my ruleset.",
      "id": "string",
      "last_updated": "2000-01-01T00:00:00.000000Z",
      "name": "string",
      "version": "string",
      "kind": "root",
      "phase": "http_request_firewall_custom"
    }
  ],
  "success": true,
  "result_info": {
    "cursors": {
      "after": "string"
    }
  }
}
```

- `errors` (`listAccountEntrypointRulesetVersions.response.200.errors`; array of object, required)
  - one of `[]`
  - `message` (`listAccountEntrypointRulesetVersions.response.200.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listAccountEntrypointRulesetVersions.response.200.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listAccountEntrypointRulesetVersions.response.200.errors.source`; object, optional) — The source of this message.
    - `pointer` (`listAccountEntrypointRulesetVersions.response.200.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`listAccountEntrypointRulesetVersions.response.200.messages`; array of object, required) — A list of warning messages.
  - `message` (`listAccountEntrypointRulesetVersions.response.200.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listAccountEntrypointRulesetVersions.response.200.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listAccountEntrypointRulesetVersions.response.200.messages.source`; object, optional) — The source of this message.
    - `pointer` (`listAccountEntrypointRulesetVersions.response.200.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`listAccountEntrypointRulesetVersions.response.200.result`; array of unknown, required) — A list of rulesets. The returned information will not include the rules in each ruleset.
  - `id` (`listAccountEntrypointRulesetVersions.response.200.result.id`; string, required) — The unique ID of the ruleset.
    - pattern: `^[0-9a-f]{32}$` · example: `"2f2feab2026849078ba485f918791bdc"`
  - `last_updated` (`listAccountEntrypointRulesetVersions.response.200.result.last_updated`; string, required) — The timestamp of when the ruleset was last modified.
    - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
  - `name` (`listAccountEntrypointRulesetVersions.response.200.result.name`; string, required)
  - `version` (`listAccountEntrypointRulesetVersions.response.200.result.version`; string, required) — The version of the ruleset.
    - pattern: `^[0-9]+$` · example: `"1"`
  - `kind` (`listAccountEntrypointRulesetVersions.response.200.result.kind`; string, required) — The kind of the ruleset.
    - one of `"managed"`, `"custom"`, `"root"`, `"zone"` · example: `"root"`
  - `phase` (`listAccountEntrypointRulesetVersions.response.200.result.phase`; string, required) — The phase of the ruleset.
    - one of `"ddos_l4"`, `"ddos_l7"`, `"http_config_settings"`, `"http_custom_errors"`, `"http_log_custom_fields"`, `"http_ratelimit"`, `"http_request_cache_settings"`, `"http_request_dynamic_redirect"`, `"http_request_firewall_custom"`, `"http_request_firewall_managed"`, `"http_request_late_transform"`, `"http_request_origin"`, `"http_request_redirect"`, `"http_request_sanitize"`, `"http_request_sbfm"`, `"http_request_transform"`, `"http_response_cache_settings"`, `"http_response_compression"`, `"http_response_firewall_custom"`, `"http_response_firewall_managed"`, `"http_response_headers_transform"`, `"magic_transit"`, `"magic_transit_ids_managed"`, `"magic_transit_managed"`, `"magic_transit_ratelimit"` · example: `"http_request_firewall_custom"`
  - `description` (`listAccountEntrypointRulesetVersions.response.200.result.description`; string, optional) — An informative description of the ruleset.
    - default: `""` · example: `"A description for my ruleset."`
- `success` (`listAccountEntrypointRulesetVersions.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`listAccountEntrypointRulesetVersions.response.200.result_info`; object, optional) — Information to navigate the results.
  - `cursors` (`listAccountEntrypointRulesetVersions.response.200.result_info.cursors`; object, optional) — The set of cursors.
    - `after` (`listAccountEntrypointRulesetVersions.response.200.result_info.cursors.after`; string, required) — The cursor to use for the next page.
      - minLength: `1` · example: `"dGhpc2lzYW5leGFtcGxlCg"`

### 4XX

A failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`listAccountEntrypointRulesetVersions.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`listAccountEntrypointRulesetVersions.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listAccountEntrypointRulesetVersions.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listAccountEntrypointRulesetVersions.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`listAccountEntrypointRulesetVersions.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`listAccountEntrypointRulesetVersions.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`listAccountEntrypointRulesetVersions.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listAccountEntrypointRulesetVersions.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listAccountEntrypointRulesetVersions.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`listAccountEntrypointRulesetVersions.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`listAccountEntrypointRulesetVersions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`listAccountEntrypointRulesetVersions.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/rulesets/entrypoint/versions/methods/list/index.md
