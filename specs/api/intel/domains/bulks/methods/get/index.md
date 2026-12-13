---
title: "Get Multiple Domain Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Multiple Domain Details

Path: API Reference › Intel › Domains › Bulks

`GET /accounts/{account_id}/intel/domain/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/domain/bulk`

Returns security details and statistics about multiple domains in a
single request.

**Behavior change — domain ranking is becoming opt-in.** This endpoint
previously included domain ranking data in every response and accepted
a `skip_ranking=true` query parameter to opt out. That parameter is
being deprecated and ranking will no longer be returned by default.
Callers that want ranking data must pass `include_ranking=true`. The
`skip_ranking` parameter will be silently ignored once the change ships.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`domain-intelligence-get-multiple-domain-details.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `domain` (`domain-intelligence-get-multiple-domain-details.query.domain`; array of string, optional) — Accepts multiple values like `?domain=cloudflare.com&domain=example.com`.
- `include_ranking` (`domain-intelligence-get-multiple-domain-details.query.include_ranking`; boolean, optional) — Whether to include domain ranking data in the response. Defaults to `false` — ranking lookups are expensive at bulk scale and most callers do not need them. Set to `true` to opt in. This parameter replaces the deprecated `skip_ranking` (see below).
  - default: `false`
- `skip_dns` (`domain-intelligence-get-multiple-domain-details.query.skip_dns`; boolean, optional) — Skip the DNS resolution-history lookup for faster responses. Defaults to `false`. Set to `true` if you only need categorization data; no DNS resolution history is returned for any domain. Matches the `skip_dns` parameter on `/intel/domain`.
  - default: `false`
- `skip_ranking` (`domain-intelligence-get-multiple-domain-details.query.skip_ranking`; boolean, optional, deprecated) — **Deprecated.** Previously controlled whether the ranking lookup was skipped (defaulted to `false`, meaning ranking ran). The endpoint's default behavior is being flipped — ranking is now opt-in via `include_ranking=true` — and this parameter will be silently ignored. Remove it from your callers and use `include_ranking` instead.

## Code samples

### cf CLI

```cf
cf intel domains bulks get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/domain/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bulks = await client.intel.domains.bulks.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(bulks);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bulks = client.intel.domains.bulks.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(bulks)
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
  bulks, err := client.Intel.Domains.Bulks.Get(context.TODO(), intel.DomainBulkGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bulks)
}

```

## Responses

### 200

Get Multiple Domain Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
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
      "risk_score": 0,
      "risk_types": []
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`domain-intelligence-get-multiple-domain-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`domain-intelligence-get-multiple-domain-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`domain-intelligence-get-multiple-domain-details.response.200.errors.message`; string, required)
- `messages` (`domain-intelligence-get-multiple-domain-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`domain-intelligence-get-multiple-domain-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`domain-intelligence-get-multiple-domain-details.response.200.messages.message`; string, required)
- `result` (`domain-intelligence-get-multiple-domain-details.response.200.result`; array of object, required)
  - `additional_information` (`domain-intelligence-get-multiple-domain-details.response.200.result.additional_information`; object, optional) — Additional information related to the host name.
    - `suspected_malware_family` (`domain-intelligence-get-multiple-domain-details.response.200.result.additional_information.suspected_malware_family`; string, optional) — Suspected DGA malware family.
      - example: `""`
  - `application` (`domain-intelligence-get-multiple-domain-details.response.200.result.application`; object, optional) — Application that the hostname belongs to.
    - `id` (`domain-intelligence-get-multiple-domain-details.response.200.result.application.id`; integer, optional)
    - `name` (`domain-intelligence-get-multiple-domain-details.response.200.result.application.name`; string, optional)
      - example: `"CLOUDFLARE"`
  - `content_categories` (`domain-intelligence-get-multiple-domain-details.response.200.result.content_categories`; array of object, optional)
    - example: `[{"id":155,"name":"Technology","super_category_id":26}]`
    - `id` (`domain-intelligence-get-multiple-domain-details.response.200.result.content_categories.id`; integer, optional)
    - `name` (`domain-intelligence-get-multiple-domain-details.response.200.result.content_categories.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-multiple-domain-details.response.200.result.content_categories.super_category_id`; integer, optional)
  - `domain` (`domain-intelligence-get-multiple-domain-details.response.200.result.domain`; string, optional)
    - example: `"cloudflare.com"`
  - `inherited_content_categories` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_content_categories`; array of object, optional)
    - example: `[]`
    - `id` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_content_categories.id`; integer, optional)
    - `name` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_content_categories.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_content_categories.super_category_id`; integer, optional)
  - `inherited_from` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_from`; string, optional) — Domain from which `inherited_content_categories` and `inherited_risk_types` are inherited, if applicable.
  - `inherited_risk_types` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_risk_types`; array of object, optional)
    - example: `[]`
    - `id` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_risk_types.id`; integer, optional)
    - `name` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_risk_types.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-multiple-domain-details.response.200.result.inherited_risk_types.super_category_id`; integer, optional)
  - `popularity_rank` (`domain-intelligence-get-multiple-domain-details.response.200.result.popularity_rank`; integer, optional) — Global Cloudflare 100k ranking for the last 30 days, if available for the hostname. The top ranked domain is 1, the lowest ranked domain is 100,000.
  - `risk_score` (`domain-intelligence-get-multiple-domain-details.response.200.result.risk_score`; number, optional) — Hostname risk score, which is a value between 0 (lowest risk) to 1 (highest risk).
  - `risk_types` (`domain-intelligence-get-multiple-domain-details.response.200.result.risk_types`; array of object, optional)
    - example: `[]`
    - `id` (`domain-intelligence-get-multiple-domain-details.response.200.result.risk_types.id`; integer, optional)
    - `name` (`domain-intelligence-get-multiple-domain-details.response.200.result.risk_types.name`; string, optional)
    - `super_category_id` (`domain-intelligence-get-multiple-domain-details.response.200.result.risk_types.super_category_id`; integer, optional)
- `success` (`domain-intelligence-get-multiple-domain-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`domain-intelligence-get-multiple-domain-details.response.200.result_info`; object, optional)
  - `count` (`domain-intelligence-get-multiple-domain-details.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`domain-intelligence-get-multiple-domain-details.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`domain-intelligence-get-multiple-domain-details.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`domain-intelligence-get-multiple-domain-details.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Get Multiple Domain Details response failure.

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`domain-intelligence-get-multiple-domain-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`domain-intelligence-get-multiple-domain-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`domain-intelligence-get-multiple-domain-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`domain-intelligence-get-multiple-domain-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result_info` (`domain-intelligence-get-multiple-domain-details.response.4XX.result_info`; object, optional)
  - `count` (`domain-intelligence-get-multiple-domain-details.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`domain-intelligence-get-multiple-domain-details.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`domain-intelligence-get-multiple-domain-details.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`domain-intelligence-get-multiple-domain-details.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/intel/domains/bulks/methods/get/index.md
