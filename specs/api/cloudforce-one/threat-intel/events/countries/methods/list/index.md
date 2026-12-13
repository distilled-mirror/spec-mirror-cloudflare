---
title: "List countries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List countries

Path: API Reference › Cloudforce One › Threat Intel › Events › Countries

`GET /accounts/{account_id}/cloudforce-one/events/countries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/countries`

Lists the countries used in threat intelligence data, such as attacker and target countries.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_CountryRead.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events countries list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/countries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const countries = await client.cloudforceOne.threatEvents.countries.list({
  account_id: 'account_id',
});

console.log(countries);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
countries = client.cloudforce_one.threat_events.countries.list(
    account_id="account_id",
)
print(countries)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  countries, err := client.CloudforceOne.ThreatEvents.Countries.List(context.TODO(), cloudforce_one.ThreatEventCountryListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", countries)
}

```

## Responses

### 200

Returns the long and short country code for every country.

#### Example

```json
[
  {
    "result": [
      {
        "alpha2": "AF",
        "alpha3": "AF",
        "name": "Afghanistan"
      }
    ],
    "success": "true"
  }
]
```

- `result` (`get_CountryRead.response.200.result`; array of object, required)
  - `alpha2` (`get_CountryRead.response.200.result.alpha2`; string, required)
    - example: `"AF"`
  - `alpha3` (`get_CountryRead.response.200.result.alpha3`; string, required)
    - example: `"AF"`
  - `name` (`get_CountryRead.response.200.result.name`; string, required)
    - example: `"Afghanistan"`
- `success` (`get_CountryRead.response.200.success`; string, required)
  - example: `"true"`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_CountryRead.response.400.errors`; array of object, required)
  - `message` (`get_CountryRead.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_CountryRead.response.400.result`; object, required)
- `success` (`get_CountryRead.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/countries/methods/list/index.md
