---
title: "Delete a sending domain restriction"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a sending domain restriction

Path: API Reference › Email Security › Sending Domain Restrictions

`DELETE /accounts/{account_id}/email-security/settings/sending_domain_restrictions/{sending_domain_restriction_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/sending_domain_restrictions/{sending_domain_restriction_id}`

Removes a sending domain restriction. After deletion, TLS will no longer be enforced for emails from this domain.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_delete_sending_domain_restriction.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sending_domain_restriction_id` (`email_security_delete_sending_domain_restriction.path.sending_domain_restriction_id`; string, required) — Sending domain restriction identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security sending-domain-restrictions delete <sending-domain-restriction-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/sending_domain_restrictions/$SENDING_DOMAIN_RESTRICTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sendingDomainRestriction =
  await client.emailSecurity.settings.sendingDomainRestrictions.delete(
    'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
    { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
  );

console.log(sendingDomainRestriction.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sending_domain_restriction = client.email_security.settings.sending_domain_restrictions.delete(
    sending_domain_restriction_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(sending_domain_restriction.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  sendingDomainRestriction, err := client.EmailSecurity.Settings.SendingDomainRestrictions.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingSendingDomainRestrictionDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sendingDomainRestriction.ID)
}

```

## Responses

### 200

Deleted sending domain restriction.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`email_security_delete_sending_domain_restriction.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_sending_domain_restriction.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_sending_domain_restriction.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_delete_sending_domain_restriction.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_delete_sending_domain_restriction.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_delete_sending_domain_restriction.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_delete_sending_domain_restriction.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_sending_domain_restriction.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_sending_domain_restriction.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_delete_sending_domain_restriction.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_delete_sending_domain_restriction.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_delete_sending_domain_restriction.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_delete_sending_domain_restriction.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_delete_sending_domain_restriction.response.200.result`; object, optional)
  - `id` (`email_security_delete_sending_domain_restriction.response.200.result.id`; string, required) — Sending domain restriction identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Client error.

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

- `errors` (`email_security_delete_sending_domain_restriction.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_delete_sending_domain_restriction.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_delete_sending_domain_restriction.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_delete_sending_domain_restriction.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/sending-domain-restrictions/methods/delete/index.md
