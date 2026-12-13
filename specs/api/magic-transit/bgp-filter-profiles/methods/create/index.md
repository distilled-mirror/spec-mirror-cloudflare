---
title: "Create BGP Filter Profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create BGP Filter Profile

Path: API Reference › Magic Transit › BGP Filter Profiles

`POST /accounts/{account_id}/magic/bgp/filter_profiles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/bgp/filter_profiles`

Creates a new BGP filter profile for an account.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-bgp-create-filter-profile.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `match_action` (`magic-bgp-create-filter-profile.match_action`; string, required) — Action to take when a route matches one of the targets in this profile
  - one of `"allow"`, `"deny"` · example: `"allow"`
- `name` (`magic-bgp-create-filter-profile.name`; string, required) — Friendly name for the filter profile
  - maxLength: `255` · minLength: `1` · example: `"Allowed On-Prem Imports"`
- `targets` (`magic-bgp-create-filter-profile.targets`; array of string, required) — List of CIDR prefixes. Each entry may carry an optional suffix that specifies which prefix lengths to match relative to the prefix length N: '{X,Y}' matches prefix lengths in the inclusive range [X, Y] where N <= X <= Y <= max (max is 32 for IPv4, 128 for IPv6), '{X}' matches exactly length X (equivalent to {X,X}), '+' is shorthand for {N, max} (the prefix and all more-specific subnets, including at length N itself; valid even when N is the maximum length). Omit the suffix to match the prefix exactly at length N.
- `description` (`magic-bgp-create-filter-profile.description`; string, optional) — Description of the filter profile
  - maxLength: `1024` · default: `""` · example: `"Allowed corporate subnets from on-premises"`

## Example request

```json
{
  "description": "Allowed corporate subnets from on-premises",
  "match_action": "allow",
  "name": "Allowed On-Prem Imports",
  "targets": [
    "10.0.0.0/8{8,32}"
  ]
}
```

## Code samples

### cf CLI

```cf
cf magic-transit bgp-filter-profiles create \
    --match-action <match-action> \
    --name <name> \
    --targets <targets>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/bgp/filter_profiles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"match_action":"allow","name":"Allowed On-Prem Imports","targets":["10.0.0.0/8{8,32}"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bgpFilterProfile = await client.magicTransit.bgpFilterProfiles.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  match_action: 'allow',
  name: 'Allowed On-Prem Imports',
  targets: ['10.0.0.0/8{8,32}'],
});

console.log(bgpFilterProfile.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bgp_filter_profile = client.magic_transit.bgp_filter_profiles.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    match_action="allow",
    name="Allowed On-Prem Imports",
    targets=["10.0.0.0/8{8,32}"],
)
print(bgp_filter_profile.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bgpFilterProfile, err := client.MagicTransit.BGPFilterProfiles.New(context.TODO(), magic_transit.BGPFilterProfileNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    MatchAction: cloudflare.F(magic_transit.BGPFilterProfileNewParamsMatchActionAllow),
    Name: cloudflare.F("Allowed On-Prem Imports"),
    Targets: cloudflare.F([]string{"10.0.0.0/8{8,32}"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bgpFilterProfile.ID)
}

```

### Terraform

```terraform
resource "cloudflare_magic_wan_bgp_filter_profile" "example_magic_wan_bgp_filter_profile" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  match_action = "allow"
  name = "Allowed On-Prem Imports"
  targets = ["10.0.0.0/8{8,32}"]
  description = "Allowed corporate subnets from on-premises"
}

# Import an existing cloudflare_magic_wan_bgp_filter_profile:
# terraform import cloudflare_magic_wan_bgp_filter_profile.example '<account_id>/<profile_id>'
```

## Responses

### 200

Create BGP Filter Profile response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created_on": "2019-08-24T14:15:22Z",
    "description": "Allowed corporate subnets from on-premises",
    "id": "c4a7362d577a6c3019a474fd6f485821",
    "match_action": "allow",
    "modified_on": "2019-08-24T14:15:22Z",
    "name": "Allowed On-Prem Imports",
    "targets": [
      "10.0.0.0/8{8,32}"
    ]
  },
  "success": true
}
```

- `errors` (`magic-bgp-create-filter-profile.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-bgp-create-filter-profile.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-bgp-create-filter-profile.response.200.errors.message`; string, required)
- `messages` (`magic-bgp-create-filter-profile.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-bgp-create-filter-profile.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-bgp-create-filter-profile.response.200.messages.message`; string, required)
- `result` (`magic-bgp-create-filter-profile.response.200.result`; object, required)
  - `description` (`magic-bgp-create-filter-profile.response.200.result.description`; string, required) — Description of the filter profile
    - maxLength: `1024` · default: `""` · example: `"Allowed corporate subnets from on-premises"`
  - `id` (`magic-bgp-create-filter-profile.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"c4a7362d577a6c3019a474fd6f485821"`
  - `match_action` (`magic-bgp-create-filter-profile.response.200.result.match_action`; string, required) — Action to take when a route matches one of the targets in this profile
    - one of `"allow"`, `"deny"` · example: `"allow"`
  - `name` (`magic-bgp-create-filter-profile.response.200.result.name`; string, required) — Friendly name for the filter profile
    - maxLength: `255` · minLength: `1` · example: `"Allowed On-Prem Imports"`
  - `targets` (`magic-bgp-create-filter-profile.response.200.result.targets`; array of string, required) — List of CIDR prefixes. Each entry may carry an optional suffix that specifies which prefix lengths to match relative to the prefix length N: '{X,Y}' matches prefix lengths in the inclusive range [X, Y] where N <= X <= Y <= max (max is 32 for IPv4, 128 for IPv6), '{X}' matches exactly length X (equivalent to {X,X}), '+' is shorthand for {N, max} (the prefix and all more-specific subnets, including at length N itself; valid even when N is the maximum length). Omit the suffix to match the prefix exactly at length N.
  - `created_on` (`magic-bgp-create-filter-profile.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `modified_on` (`magic-bgp-create-filter-profile.response.200.result.modified_on`; string, optional)
    - format: `date-time`
- `success` (`magic-bgp-create-filter-profile.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create BGP Filter Profile response failure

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

- `errors` (`magic-bgp-create-filter-profile.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-bgp-create-filter-profile.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-bgp-create-filter-profile.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-bgp-create-filter-profile.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/bgp-filter-profiles/methods/create/index.md
