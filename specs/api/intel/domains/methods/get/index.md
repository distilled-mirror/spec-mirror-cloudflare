---
title: "Get Domain Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Domain Details

Path: API Reference › Intel › Domains

`GET /accounts/{account_id}/intel/domain`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/domain`

Gets security details and statistics about a domain.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`domain-intelligence-get-domain-details.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `domain` (`domain-intelligence-get-domain-details.query.domain`; string, optional)
- `skip_dns` (`domain-intelligence-get-domain-details.query.skip_dns`; boolean, optional) — Skip DNS resolution lookups for faster response.
- `skip_ranking` (`domain-intelligence-get-domain-details.query.skip_ranking`; boolean, optional) — Skip the domain ranking lookup for faster responses. Defaults to `false` (ranking is included). Set to `true` to opt out — primarily used by callers like Cloudflare Radar that need to avoid a circular dependency when building the domain details page. Note: the bulk endpoint (`/intel/domain/bulk`) uses opposite defaults — see `include_ranking` there.
  - default: `false`

## Code samples

### cf CLI

```cf
cf intel domains get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/domain \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domain = await client.intel.domains.get({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(domain.additional_information);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain = client.intel.domains.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(domain.additional_information)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  domain, err := client.Intel.Domains.Get(context.TODO(), intel.DomainGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", domain.AdditionalInformation)
}

```

## Responses

### 200

Get Domain Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "additional_information": {
      "suspected_malware_family": ""
    },
    "application": {
      "id": 0,
      "name": "CLOUDFLARE"
    },
    "content_categories": [
      {
        "id": 155,
        "name": "Technology",
        "super_category_id": 26
      }
    ],
    "domain": "cloudflare.com",
    "inherited_content_categories": [],
    "inherited_from": "string",
    "inherited_risk_types": [],
    "popularity_rank": 0,
    "resolves_to_refs": [
      {
        "id": "ipv4-addr--baa568ec-6efe-5902-be55-0663833db537",
        "value": "192.0.2.0"
      }
    ],
    "risk_score": 0,
    "risk_types": []
  }
}
```

- `errors` (`domain-intelligence-get-domain-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`domain-intelligence-get-domain-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`domain-intelligence-get-domain-details.response.200.errors.message`; string, required)
  - `documentation_url` (`domain-intelligence-get-domain-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`domain-intelligence-get-domain-details.response.200.errors.source`; object, optional)
    - `pointer` (`domain-intelligence-get-domain-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`domain-intelligence-get-domain-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`domain-intelligence-get-domain-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`domain-intelligence-get-domain-details.response.200.messages.message`; string, required)
  - `documentation_url` (`domain-intelligence-get-domain-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`domain-intelligence-get-domain-details.response.200.messages.source`; object, optional)
    - `pointer` (`domain-intelligence-get-domain-details.response.200.messages.source.pointer`; string, optional)
- `success` (`domain-intelligence-get-domain-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`domain-intelligence-get-domain-details.response.200.result`; object, optional)
  - `additional_information` (`domain-intelligence-get-domain-details.response.200.result.additional_information`; object, optional) — Additional information related to the host name.
    - `suspected_malware_family` (`domain-intelligence-get-domain-details.response.200.result.additional_information.suspected_malware_family`; string, optional) — Suspected DGA malware family.
      - example: `""`
  - `application` (`domain-intelligence-get-domain-details.response.200.result.application`; object, optional) — Application that the hostname belongs to.
    - `id` (`domain-intelligence-get-domain-details.response.200.result.application.id`; integer, optional)
    - `name` (`domain-intelligence-get-domain-details.response.200.result.application.name`; string, optional)
      - example: `"CLOUDFLARE"`
  - `content_categories` (`domain-intelligence-get-domain-details.response.200.result.content_categories`; array of object, optional)
    - example: `[{"id":155,"name":"Technology","super_category_id":26}]`
    - `id` (`domain-intelligence-get-domain-details.response.200.result.content_categories.id`; integer, optional)
    - `name` (`domain-intelligence-get-domain-details.response.200.result.content_categories.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-domain-details.response.200.result.content_categories.super_category_id`; integer, optional)
  - `domain` (`domain-intelligence-get-domain-details.response.200.result.domain`; string, optional)
    - example: `"cloudflare.com"`
  - `inherited_content_categories` (`domain-intelligence-get-domain-details.response.200.result.inherited_content_categories`; array of object, optional)
    - example: `[]`
    - `id` (`domain-intelligence-get-domain-details.response.200.result.inherited_content_categories.id`; integer, optional)
    - `name` (`domain-intelligence-get-domain-details.response.200.result.inherited_content_categories.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-domain-details.response.200.result.inherited_content_categories.super_category_id`; integer, optional)
  - `inherited_from` (`domain-intelligence-get-domain-details.response.200.result.inherited_from`; string, optional) — Domain from which `inherited_content_categories` and `inherited_risk_types` are inherited, if applicable.
  - `inherited_risk_types` (`domain-intelligence-get-domain-details.response.200.result.inherited_risk_types`; array of object, optional)
    - example: `[]`
    - `id` (`domain-intelligence-get-domain-details.response.200.result.inherited_risk_types.id`; integer, optional)
    - `name` (`domain-intelligence-get-domain-details.response.200.result.inherited_risk_types.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-domain-details.response.200.result.inherited_risk_types.super_category_id`; integer, optional)
  - `popularity_rank` (`domain-intelligence-get-domain-details.response.200.result.popularity_rank`; integer, optional) — Global Cloudflare 100k ranking for the last 30 days, if available for the hostname. The top ranked domain is 1, the lowest ranked domain is 100,000.
  - `resolves_to_refs` (`domain-intelligence-get-domain-details.response.200.result.resolves_to_refs`; array of object, optional) — Specifies a list of references to one or more IP addresses or domain names that the domain name currently resolves to.
    - `id` (`domain-intelligence-get-domain-details.response.200.result.resolves_to_refs.id`; string, optional) — STIX 2.1 identifier: https://docs.oasis-open.org/cti/stix/v2.1/cs02/stix-v2.1-cs02.html#_64yvzeku5a5c.
      - example: `"ipv4-addr--baa568ec-6efe-5902-be55-0663833db537"`
    - `value` (`domain-intelligence-get-domain-details.response.200.result.resolves_to_refs.value`; string, optional) — IP address or domain name.
      - example: `"192.0.2.0"`
  - `risk_score` (`domain-intelligence-get-domain-details.response.200.result.risk_score`; number, optional) — Hostname risk score, which is a value between 0 (lowest risk) to 1 (highest risk).
  - `risk_types` (`domain-intelligence-get-domain-details.response.200.result.risk_types`; array of object, optional)
    - example: `[]`
    - `id` (`domain-intelligence-get-domain-details.response.200.result.risk_types.id`; integer, optional)
    - `name` (`domain-intelligence-get-domain-details.response.200.result.risk_types.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-domain-details.response.200.result.risk_types.super_category_id`; integer, optional)

### 4XX

Get Domain Details response failure.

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
  "success": false,
  "result": null
}
```

- `errors` (`domain-intelligence-get-domain-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`domain-intelligence-get-domain-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`domain-intelligence-get-domain-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`domain-intelligence-get-domain-details.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/intel/domains/methods/get/index.md
