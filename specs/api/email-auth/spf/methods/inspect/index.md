---
title: "Inspect SPF Record"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Inspect SPF Record

Path: API Reference › Email Auth › SPF

`GET /zones/{zone_id}/email/auth/spf/inspect`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/auth/spf/inspect`

Inspects a specific SPF TXT record and returns a parsed tree structure
in the spflimit-worker format.

The record ID must be provided via the `id` query parameter.

Returns a recursive tree showing:
- Parsed components with their qualifiers and types
- Nested includes recursively resolved within components
- Per-component and total lookup counts
- Detailed error information with context

Accepted token permissions (at least one required): `Email Security DMARC Reports Write`, `Email Security DMARC Reports Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`inspect_spf.path.zone_id`; string, required) — Zone identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `id` (`inspect_spf.query.id`; string, required) — DNS record ID (rec_tag) to inspect
  - pattern: `^[a-zA-Z0-9-]{1,64}$` · example: `"e5bb46707a802688812d5d1c9f7977d4"`

## Code samples

### cf CLI

```cf
cf email-auth spf inspect \
    --id <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/auth/spf/inspect \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "id=$ID"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const inspect = await client.emailAuth.spf.inspect.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  id: 'id',
});

console.log(inspect.components);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
inspect = client.email_auth.spf.inspect.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    id="id",
)
print(inspect.components)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_auth"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  inspect, err := client.EmailAuth.SPF.Inspect.Get(context.TODO(), email_auth.SPFInspectGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    ID: cloudflare.F("id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", inspect.Components)
}

```

## Responses

### 200

SPF record inspected successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "components": [
      {
        "lookup_count": 0,
        "nested": {
          "components": [],
          "domain": "example.com",
          "errors": [],
          "record": "v=spf1 ip4:203.0.113.1 include:spf.example.com -all",
          "total_lookups": 2
        },
        "result": "pass",
        "type": "IP4",
        "value": "203.0.113.1"
      }
    ],
    "domain": "example.com",
    "errors": [],
    "record": "v=spf1 ip4:203.0.113.1 include:spf.example.com -all",
    "total_lookups": 2
  }
}
```

- `errors` (`inspect_spf.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`inspect_spf.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`inspect_spf.response.200.errors.message`; string, required)
  - `documentation_url` (`inspect_spf.response.200.errors.documentation_url`; string, optional)
  - `source` (`inspect_spf.response.200.errors.source`; object, optional)
    - `pointer` (`inspect_spf.response.200.errors.source.pointer`; string, optional)
- `messages` (`inspect_spf.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`inspect_spf.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`inspect_spf.response.200.messages.message`; string, required)
  - `documentation_url` (`inspect_spf.response.200.messages.documentation_url`; string, optional)
  - `source` (`inspect_spf.response.200.messages.source`; object, optional)
    - `pointer` (`inspect_spf.response.200.messages.source.pointer`; string, optional)
- `success` (`inspect_spf.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`inspect_spf.response.200.result`; object, optional) — Recursive SPF inspection tree
  - `components` (`inspect_spf.response.200.result.components`; array of object, required) — Parsed SPF components (mechanisms)
    - `lookup_count` (`inspect_spf.response.200.result.components.lookup_count`; integer, required) — Number of DNS lookups this component requires (per RFC 7208). - MX, A, EXISTS, INCLUDE, REDIRECT, PTR: 1 - IP4, IP6, ALL: 0
      - example: `0`
    - `result` (`inspect_spf.response.200.result.components.result`; string, required) — SPF mechanism result qualifier
      - one of `"pass"`, `"neutral"`, `"fail"`, `"soft_fail"`, `"none"`, `"temp_error"`, `"perm_error"`
    - `type` (`inspect_spf.response.200.result.components.type`; string, required) — Component type (UPPERCASE)
      - one of `"ALL"`, `"A"`, `"MX"`, `"IP4"`, `"IP6"`, `"EXISTS"`, `"INCLUDE"`, `"PTR"`, `"REDIRECT"` · example: `"IP4"`
    - `value` (`inspect_spf.response.200.result.components.value`; string, required) — Component value with qualifier prefix. For IP4/IP6, stores just the IP address (no "ip4:" or "ip6:" prefix). Examples: "203.0.113.1", "203.0.113.0/24", "2001:db8::1/64", "-all", "~mx:example.com", "include:_spf.example.com"
      - example: `"203.0.113.1"`
    - `nested` (`inspect_spf.response.200.result.components.nested`; object, optional) — Nested SPF tree for INCLUDE or REDIRECT mechanisms. Only present for INCLUDE/REDIRECT components.
      - `components` (`inspect_spf.response.200.result.components.nested.components`; array of email-auth\_SpfComponent, required) — Parsed SPF components (mechanisms)
      - `domain` (`inspect_spf.response.200.result.components.nested.domain`; string, required) — Domain being inspected
        - example: `"example.com"`
      - `record` (`inspect_spf.response.200.result.components.nested.record`; string, required) — Raw SPF record content
        - example: `"v=spf1 ip4:203.0.113.1 include:spf.example.com -all"`
      - `total_lookups` (`inspect_spf.response.200.result.components.nested.total_lookups`; integer, required) — Total number of DNS lookups performed across all includes
        - example: `2`
      - `errors` (`inspect_spf.response.200.result.components.nested.errors`; array of object, optional) — All errors encountered during inspection, collected from the entire tree. This includes errors from nested includes at any depth, providing a quick overview of all issues without needing to traverse the nested structure. Each error includes a `domain` field to identify where it occurred. Empty array if no errors (omitted from JSON when empty).
        - example: `[]`
        - `code` (`inspect_spf.response.200.result.components.nested.errors.code`; string, required) — Error code. Known values: - `lookup_failed` — DNS TXT lookup failed - `spf_not_found` — no SPF record found - `invalid_spf` — record does not start with `v=spf1` - `invalid_domain` — PSL validation failed - `loop_detected` — include/redirect cycle detected - `invalid_mechanism` — unrecognised or malformed mechanism - `resource_limit_exceeded` — internal resource protection limits exceeded (recursion depth or query budget) - `max_lookups` — RFC 7208 10-lookup limit exceeded
          - example: `"max_lookups"`
        - `domain` (`inspect_spf.response.200.result.components.nested.errors.domain`; string, required) — Domain where the error occurred
          - example: `"example.com"`
        - `message` (`inspect_spf.response.200.result.components.nested.errors.message`; string, required) — Human-readable error message
          - example: `"RFC 7208 10-lookup limit exceeded"`
        - `details` (`inspect_spf.response.200.result.components.nested.errors.details`; string, optional) — Additional error-specific details (optional). - For `invalid_domain` errors: the invalid domain string - For `invalid_mechanism` errors: the invalid mechanism text (e.g., "invalidmech123") - For `loop_detected` errors: the domain that caused the loop - For other error types: not present
          - example: `"invalid"`
  - `domain` (`inspect_spf.response.200.result.domain`; string, required) — Domain being inspected
    - example: `"example.com"`
  - `record` (`inspect_spf.response.200.result.record`; string, required) — Raw SPF record content
    - example: `"v=spf1 ip4:203.0.113.1 include:spf.example.com -all"`
  - `total_lookups` (`inspect_spf.response.200.result.total_lookups`; integer, required) — Total number of DNS lookups performed across all includes
    - example: `2`
  - `errors` (`inspect_spf.response.200.result.errors`; array of object, optional) — All errors encountered during inspection, collected from the entire tree. This includes errors from nested includes at any depth, providing a quick overview of all issues without needing to traverse the nested structure. Each error includes a `domain` field to identify where it occurred. Empty array if no errors (omitted from JSON when empty).
    - example: `[]`
    - `code` (`inspect_spf.response.200.result.errors.code`; string, required) — Error code. Known values: - `lookup_failed` — DNS TXT lookup failed - `spf_not_found` — no SPF record found - `invalid_spf` — record does not start with `v=spf1` - `invalid_domain` — PSL validation failed - `loop_detected` — include/redirect cycle detected - `invalid_mechanism` — unrecognised or malformed mechanism - `resource_limit_exceeded` — internal resource protection limits exceeded (recursion depth or query budget) - `max_lookups` — RFC 7208 10-lookup limit exceeded
      - example: `"max_lookups"`
    - `domain` (`inspect_spf.response.200.result.errors.domain`; string, required) — Domain where the error occurred
      - example: `"example.com"`
    - `message` (`inspect_spf.response.200.result.errors.message`; string, required) — Human-readable error message
      - example: `"RFC 7208 10-lookup limit exceeded"`
    - `details` (`inspect_spf.response.200.result.errors.details`; string, optional) — Additional error-specific details (optional). - For `invalid_domain` errors: the invalid domain string - For `invalid_mechanism` errors: the invalid mechanism text (e.g., "invalidmech123") - For `loop_detected` errors: the domain that caused the loop - For other error types: not present
      - example: `"invalid"`

### 4XX

Client Error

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

- `errors` (`inspect_spf.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`inspect_spf.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`inspect_spf.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`inspect_spf.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-auth/spf/methods/inspect/index.md
