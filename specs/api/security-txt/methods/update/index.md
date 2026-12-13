---
title: "Updates security.txt"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Updates security.txt

Path: API Reference › Security TXT

`PUT /zones/{zone_id}/security-center/securitytxt`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/security-center/securitytxt`

Updates the security.txt file configuration for a zone, which provides security researchers with vulnerability reporting information.

Accepted token permissions (at least one required): `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`update-security-txt.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `contact` (`update-security-txt.contact`; array of string, required) — Methods that researchers should use for reporting vulnerabilities. Can be a URI for an email address, phone number, or URL.
  - format: `uri` · example: `["mailto:security@example.com","tel:+1-201-555-0123","https://example.com/security-contact.html"]`
- `expires` (`update-security-txt.expires`; string, required) — RFC3339-formatted date and time string indicating the time that, after which, the contents of the security.txt file should be considered stale. It is recommended that this value is less than a year into the future.
  - format: `date-time` · example: `"2027-12-31T23:59:59Z"`
- `acknowledgments` (`update-security-txt.acknowledgments`; array of string, optional) — Link(s) to a page where security researchers are recognised for their reports.
  - format: `uri` · example: `["https://example.com/hall-of-fame.html"]`
- `canonical` (`update-security-txt.canonical`; array of string, optional) — Canonical URI where the security.txt file is located.
  - format: `uri` · example: `["https://www.example.com/.well-known/security.txt"]`
- `enabled` (`update-security-txt.enabled`; boolean, optional) — Whether or not to serve the security.txt file in this zone. If false, security.txt requests will pass through to the origin server.
  - default: `false` · example: `true`
- `encryption` (`update-security-txt.encryption`; array of string, optional) — URI(s) pointing to a location where an encryption key that researchers should use for encrypted communications can be retrieved. The key itself must not appear in this field.
  - format: `uri` · example: `["https://example.com/pgp-key.txt","dns:5d2d37ab76d47d36._openpgpkey.example.com?type=OPENPGPKEY","openpgp4fpr:5f2de5521c63a801ab59ccb603d49de44b29100f"]`
- `hiring` (`update-security-txt.hiring`; array of string, optional) — Link(s) to any security-related job positions.
  - format: `uri` · example: `["https://example.com/jobs.html"]`
- `policy` (`update-security-txt.policy`; array of string, optional) — Link(s) to where a vulnerability disclosure policy is located.
  - format: `uri` · example: `["https://example.com/disclosure-policy.html"]`
- `preferred_languages` (`update-security-txt.preferred_languages`; string, optional) — Comma-separated list of natural languages that are preferred when submitting security reports. Language codes should be as defined in RFC5646.
  - default: `""` · example: `"en, es, fr"`

## Example request

```json
{
  "acknowledgments": [
    "https://example.com/hall-of-fame.html"
  ],
  "canonical": [
    "https://www.example.com/.well-known/security.txt"
  ],
  "contact": [
    "mailto:security@example.com",
    "tel:+1-201-555-0123",
    "https://example.com/security-contact.html"
  ],
  "enabled": true,
  "encryption": [
    "https://example.com/pgp-key.txt",
    "dns:5d2d37ab76d47d36._openpgpkey.example.com?type=OPENPGPKEY",
    "openpgp4fpr:5f2de5521c63a801ab59ccb603d49de44b29100f"
  ],
  "expires": "2027-12-31T23:59:59Z",
  "hiring": [
    "https://example.com/jobs.html"
  ],
  "policy": [
    "https://example.com/disclosure-policy.html"
  ],
  "preferred_languages": "en, es, fr"
}
```

## Code samples

### cf CLI

```cf
cf security-txt update \
    --contact <contact> \
    --expires <expires>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/security-center/securitytxt \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"contact":["mailto:security@example.com","tel:+1-201-555-0123","https://example.com/security-contact.html"],"expires":"2027-12-31T23:59:59Z"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const securityTXT = await client.securityTXT.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  contact: [
    'mailto:security@example.com',
    'tel:+1-201-555-0123',
    'https://example.com/security-contact.html',
  ],
  expires: '2027-12-31T23:59:59Z',
});

console.log(securityTXT.errors);
```

### Python

```python
import os
from datetime import datetime
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
security_txt = client.security_txt.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    contact=["mailto:security@example.com", "tel:+1-201-555-0123", "https://example.com/security-contact.html"],
    expires=datetime.fromisoformat("2027-12-31T23:59:59"),
)
print(security_txt.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"
  "time"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/security_txt"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  securityTXT, err := client.SecurityTXT.Update(context.TODO(), security_txt.SecurityTXTUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Contact: cloudflare.F([]string{"mailto:security@example.com", "tel:+1-201-555-0123", "https://example.com/security-contact.html"}),
    Expires: cloudflare.F(time.Now()),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", securityTXT.Errors)
}

```

## Responses

### 200

The request was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`update-security-txt.response.200.errors`; array of object, required)
  - example: `[]`
- `messages` (`update-security-txt.response.200.messages`; array of object, required)
  - example: `[]`
- `success` (`update-security-txt.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

A client error occurred.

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

- `errors` (`update-security-txt.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`update-security-txt.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`update-security-txt.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`update-security-txt.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-txt/methods/update/index.md
