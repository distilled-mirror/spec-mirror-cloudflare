---
title: "Get WHOIS Record"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get WHOIS Record

Path: API Reference › Intel › WHOIS

`GET /accounts/{account_id}/intel/whois`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/whois`

Retrieves WHOIS registration data for a domain, including registrant and nameserver information.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`whois-record-get-whois-record.path.account_id`; string, required) — Use to uniquely identify or reference the resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `domain` (`whois-record-get-whois-record.query.domain`; string, optional)

## Code samples

### cf CLI

```cf
cf intel whois get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/whois \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const whois = await client.intel.whois.get({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(whois.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
whois = client.intel.whois.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(whois.id)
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
  whois, err := client.Intel.Whois.Get(context.TODO(), intel.WhoisGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", whois.ID)
}

```

## Responses

### 200

Get WHOIS Record response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "administrative_city": "string",
    "administrative_country": "string",
    "administrative_email": "string",
    "administrative_fax": "string",
    "administrative_fax_ext": "string",
    "administrative_id": "string",
    "administrative_name": "string",
    "administrative_org": "string",
    "administrative_phone": "string",
    "administrative_phone_ext": "string",
    "administrative_postal_code": "string",
    "administrative_province": "string",
    "administrative_referral_url": "string",
    "administrative_street": "string",
    "billing_city": "string",
    "billing_country": "string",
    "billing_email": "string",
    "billing_fax": "string",
    "billing_fax_ext": "string",
    "billing_id": "string",
    "billing_name": "string",
    "billing_org": "string",
    "billing_phone": "string",
    "billing_phone_ext": "string",
    "billing_postal_code": "string",
    "billing_province": "string",
    "billing_referral_url": "string",
    "billing_street": "string",
    "created_date": "2009-02-17T22:07:54.000Z",
    "created_date_raw": "2009-02-17T22:07:54Z",
    "dnssec": true,
    "domain": "cloudflare.com",
    "expiration_date": "2033-02-17T22:07:54.000Z",
    "expiration_date_raw": "2033-02-17T22:07:54Z",
    "extension": "com",
    "found": true,
    "id": "1542998887_DOMAIN_COM-VRSN",
    "nameservers": [
      "ns3.cloudflare.com",
      "ns4.cloudflare.com",
      "ns5.cloudflare.com",
      "ns6.cloudflare.com",
      "ns7.cloudflare.com"
    ],
    "punycode": "cloudflare.com",
    "registrant": "string",
    "registrant_city": "string",
    "registrant_country": "string",
    "registrant_email": "string",
    "registrant_fax": "string",
    "registrant_fax_ext": "string",
    "registrant_id": "string",
    "registrant_name": "string",
    "registrant_org": "string",
    "registrant_phone": "string",
    "registrant_phone_ext": "string",
    "registrant_postal_code": "string",
    "registrant_province": "string",
    "registrant_referral_url": "string",
    "registrant_street": "string",
    "registrar": "Cloudflare, Inc.",
    "registrar_city": "string",
    "registrar_country": "string",
    "registrar_email": "string",
    "registrar_fax": "string",
    "registrar_fax_ext": "string",
    "registrar_id": "string",
    "registrar_name": "string",
    "registrar_org": "string",
    "registrar_phone": "string",
    "registrar_phone_ext": "string",
    "registrar_postal_code": "string",
    "registrar_province": "string",
    "registrar_referral_url": "string",
    "registrar_street": "string",
    "status": [
      "clientdeleteprohibited",
      "clienttransferprohibited",
      "clientupdateprohibited",
      "serverdeleteprohibited",
      "servertransferprohibited",
      "serverupdateprohibited"
    ],
    "technical_city": "string",
    "technical_country": "string",
    "technical_email": "string",
    "technical_fax": "string",
    "technical_fax_ext": "string",
    "technical_id": "string",
    "technical_name": "string",
    "technical_org": "string",
    "technical_phone": "string",
    "technical_phone_ext": "string",
    "technical_postal_code": "string",
    "technical_province": "string",
    "technical_referral_url": "string",
    "technical_street": "string",
    "updated_date": "2024-01-09T16:45:28.000Z",
    "updated_date_raw": "2024-01-09T16:45:28Z",
    "whois_server": "whois.cloudflare.com"
  }
}
```

- `errors` (`whois-record-get-whois-record.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`whois-record-get-whois-record.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`whois-record-get-whois-record.response.200.errors.message`; string, required)
  - `documentation_url` (`whois-record-get-whois-record.response.200.errors.documentation_url`; string, optional)
  - `source` (`whois-record-get-whois-record.response.200.errors.source`; object, optional)
    - `pointer` (`whois-record-get-whois-record.response.200.errors.source.pointer`; string, optional)
- `messages` (`whois-record-get-whois-record.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`whois-record-get-whois-record.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`whois-record-get-whois-record.response.200.messages.message`; string, required)
  - `documentation_url` (`whois-record-get-whois-record.response.200.messages.documentation_url`; string, optional)
  - `source` (`whois-record-get-whois-record.response.200.messages.source`; object, optional)
    - `pointer` (`whois-record-get-whois-record.response.200.messages.source.pointer`; string, optional)
- `success` (`whois-record-get-whois-record.response.200.success`; boolean, required) — Returns a boolean for the success/failure of the API call.
  - one of `true` · example: `true`
- `result` (`whois-record-get-whois-record.response.200.result`; object, optional)
  - `dnssec` (`whois-record-get-whois-record.response.200.result.dnssec`; boolean, required)
    - example: `true`
  - `domain` (`whois-record-get-whois-record.response.200.result.domain`; string, required)
    - example: `"cloudflare.com"`
  - `extension` (`whois-record-get-whois-record.response.200.result.extension`; string, required)
    - example: `"com"`
  - `found` (`whois-record-get-whois-record.response.200.result.found`; boolean, required)
    - example: `true`
  - `nameservers` (`whois-record-get-whois-record.response.200.result.nameservers`; array of string, required)
    - example: `["ns3.cloudflare.com","ns4.cloudflare.com","ns5.cloudflare.com","ns6.cloudflare.com","ns7.cloudflare.com"]`
  - `punycode` (`whois-record-get-whois-record.response.200.result.punycode`; string, required)
    - example: `"cloudflare.com"`
  - `registrant` (`whois-record-get-whois-record.response.200.result.registrant`; string, required)
  - `registrar` (`whois-record-get-whois-record.response.200.result.registrar`; string, required)
    - example: `"Cloudflare, Inc."`
  - `administrative_city` (`whois-record-get-whois-record.response.200.result.administrative_city`; string, optional)
  - `administrative_country` (`whois-record-get-whois-record.response.200.result.administrative_country`; string, optional)
  - `administrative_email` (`whois-record-get-whois-record.response.200.result.administrative_email`; string, optional)
  - `administrative_fax` (`whois-record-get-whois-record.response.200.result.administrative_fax`; string, optional)
  - `administrative_fax_ext` (`whois-record-get-whois-record.response.200.result.administrative_fax_ext`; string, optional)
  - `administrative_id` (`whois-record-get-whois-record.response.200.result.administrative_id`; string, optional)
  - `administrative_name` (`whois-record-get-whois-record.response.200.result.administrative_name`; string, optional)
  - `administrative_org` (`whois-record-get-whois-record.response.200.result.administrative_org`; string, optional)
  - `administrative_phone` (`whois-record-get-whois-record.response.200.result.administrative_phone`; string, optional)
  - `administrative_phone_ext` (`whois-record-get-whois-record.response.200.result.administrative_phone_ext`; string, optional)
  - `administrative_postal_code` (`whois-record-get-whois-record.response.200.result.administrative_postal_code`; string, optional)
  - `administrative_province` (`whois-record-get-whois-record.response.200.result.administrative_province`; string, optional)
  - `administrative_referral_url` (`whois-record-get-whois-record.response.200.result.administrative_referral_url`; string, optional)
  - `administrative_street` (`whois-record-get-whois-record.response.200.result.administrative_street`; string, optional)
  - `billing_city` (`whois-record-get-whois-record.response.200.result.billing_city`; string, optional)
  - `billing_country` (`whois-record-get-whois-record.response.200.result.billing_country`; string, optional)
  - `billing_email` (`whois-record-get-whois-record.response.200.result.billing_email`; string, optional)
  - `billing_fax` (`whois-record-get-whois-record.response.200.result.billing_fax`; string, optional)
  - `billing_fax_ext` (`whois-record-get-whois-record.response.200.result.billing_fax_ext`; string, optional)
  - `billing_id` (`whois-record-get-whois-record.response.200.result.billing_id`; string, optional)
  - `billing_name` (`whois-record-get-whois-record.response.200.result.billing_name`; string, optional)
  - `billing_org` (`whois-record-get-whois-record.response.200.result.billing_org`; string, optional)
  - `billing_phone` (`whois-record-get-whois-record.response.200.result.billing_phone`; string, optional)
  - `billing_phone_ext` (`whois-record-get-whois-record.response.200.result.billing_phone_ext`; string, optional)
  - `billing_postal_code` (`whois-record-get-whois-record.response.200.result.billing_postal_code`; string, optional)
  - `billing_province` (`whois-record-get-whois-record.response.200.result.billing_province`; string, optional)
  - `billing_referral_url` (`whois-record-get-whois-record.response.200.result.billing_referral_url`; string, optional)
  - `billing_street` (`whois-record-get-whois-record.response.200.result.billing_street`; string, optional)
  - `created_date` (`whois-record-get-whois-record.response.200.result.created_date`; string, optional)
    - format: `date-time` · example: `"2009-02-17T22:07:54.000Z"`
  - `created_date_raw` (`whois-record-get-whois-record.response.200.result.created_date_raw`; string, optional)
    - example: `"2009-02-17T22:07:54Z"`
  - `expiration_date` (`whois-record-get-whois-record.response.200.result.expiration_date`; string, optional)
    - format: `date-time` · example: `"2033-02-17T22:07:54.000Z"`
  - `expiration_date_raw` (`whois-record-get-whois-record.response.200.result.expiration_date_raw`; string, optional)
    - example: `"2033-02-17T22:07:54Z"`
  - `id` (`whois-record-get-whois-record.response.200.result.id`; string, optional)
    - example: `"1542998887_DOMAIN_COM-VRSN"`
  - `registrant_city` (`whois-record-get-whois-record.response.200.result.registrant_city`; string, optional)
  - `registrant_country` (`whois-record-get-whois-record.response.200.result.registrant_country`; string, optional)
  - `registrant_email` (`whois-record-get-whois-record.response.200.result.registrant_email`; string, optional)
  - `registrant_fax` (`whois-record-get-whois-record.response.200.result.registrant_fax`; string, optional)
  - `registrant_fax_ext` (`whois-record-get-whois-record.response.200.result.registrant_fax_ext`; string, optional)
  - `registrant_id` (`whois-record-get-whois-record.response.200.result.registrant_id`; string, optional)
  - `registrant_name` (`whois-record-get-whois-record.response.200.result.registrant_name`; string, optional)
  - `registrant_org` (`whois-record-get-whois-record.response.200.result.registrant_org`; string, optional)
  - `registrant_phone` (`whois-record-get-whois-record.response.200.result.registrant_phone`; string, optional)
  - `registrant_phone_ext` (`whois-record-get-whois-record.response.200.result.registrant_phone_ext`; string, optional)
  - `registrant_postal_code` (`whois-record-get-whois-record.response.200.result.registrant_postal_code`; string, optional)
  - `registrant_province` (`whois-record-get-whois-record.response.200.result.registrant_province`; string, optional)
  - `registrant_referral_url` (`whois-record-get-whois-record.response.200.result.registrant_referral_url`; string, optional)
  - `registrant_street` (`whois-record-get-whois-record.response.200.result.registrant_street`; string, optional)
  - `registrar_city` (`whois-record-get-whois-record.response.200.result.registrar_city`; string, optional)
  - `registrar_country` (`whois-record-get-whois-record.response.200.result.registrar_country`; string, optional)
  - `registrar_email` (`whois-record-get-whois-record.response.200.result.registrar_email`; string, optional)
  - `registrar_fax` (`whois-record-get-whois-record.response.200.result.registrar_fax`; string, optional)
  - `registrar_fax_ext` (`whois-record-get-whois-record.response.200.result.registrar_fax_ext`; string, optional)
  - `registrar_id` (`whois-record-get-whois-record.response.200.result.registrar_id`; string, optional)
  - `registrar_name` (`whois-record-get-whois-record.response.200.result.registrar_name`; string, optional)
  - `registrar_org` (`whois-record-get-whois-record.response.200.result.registrar_org`; string, optional)
  - `registrar_phone` (`whois-record-get-whois-record.response.200.result.registrar_phone`; string, optional)
  - `registrar_phone_ext` (`whois-record-get-whois-record.response.200.result.registrar_phone_ext`; string, optional)
  - `registrar_postal_code` (`whois-record-get-whois-record.response.200.result.registrar_postal_code`; string, optional)
  - `registrar_province` (`whois-record-get-whois-record.response.200.result.registrar_province`; string, optional)
  - `registrar_referral_url` (`whois-record-get-whois-record.response.200.result.registrar_referral_url`; string, optional)
  - `registrar_street` (`whois-record-get-whois-record.response.200.result.registrar_street`; string, optional)
  - `status` (`whois-record-get-whois-record.response.200.result.status`; array of string, optional)
    - example: `["clientdeleteprohibited","clienttransferprohibited","clientupdateprohibited","serverdeleteprohibited","servertransferprohibited","serverupdateprohibited"]`
  - `technical_city` (`whois-record-get-whois-record.response.200.result.technical_city`; string, optional)
  - `technical_country` (`whois-record-get-whois-record.response.200.result.technical_country`; string, optional)
  - `technical_email` (`whois-record-get-whois-record.response.200.result.technical_email`; string, optional)
  - `technical_fax` (`whois-record-get-whois-record.response.200.result.technical_fax`; string, optional)
  - `technical_fax_ext` (`whois-record-get-whois-record.response.200.result.technical_fax_ext`; string, optional)
  - `technical_id` (`whois-record-get-whois-record.response.200.result.technical_id`; string, optional)
  - `technical_name` (`whois-record-get-whois-record.response.200.result.technical_name`; string, optional)
  - `technical_org` (`whois-record-get-whois-record.response.200.result.technical_org`; string, optional)
  - `technical_phone` (`whois-record-get-whois-record.response.200.result.technical_phone`; string, optional)
  - `technical_phone_ext` (`whois-record-get-whois-record.response.200.result.technical_phone_ext`; string, optional)
  - `technical_postal_code` (`whois-record-get-whois-record.response.200.result.technical_postal_code`; string, optional)
  - `technical_province` (`whois-record-get-whois-record.response.200.result.technical_province`; string, optional)
  - `technical_referral_url` (`whois-record-get-whois-record.response.200.result.technical_referral_url`; string, optional)
  - `technical_street` (`whois-record-get-whois-record.response.200.result.technical_street`; string, optional)
  - `updated_date` (`whois-record-get-whois-record.response.200.result.updated_date`; string, optional)
    - format: `date-time` · example: `"2024-01-09T16:45:28.000Z"`
  - `updated_date_raw` (`whois-record-get-whois-record.response.200.result.updated_date_raw`; string, optional)
    - example: `"2024-01-09T16:45:28Z"`
  - `whois_server` (`whois-record-get-whois-record.response.200.result.whois_server`; string, optional)
    - example: `"whois.cloudflare.com"`

### 4XX

Get WHOIS Record response failure.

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

- `errors` (`whois-record-get-whois-record.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`whois-record-get-whois-record.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`whois-record-get-whois-record.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`whois-record-get-whois-record.response.4XX.success`; boolean, required) — Returns a boolean for the success/failure of the API call.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/whois/methods/get/index.md
