---
title: "Retrieves security.txt"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves security.txt

Path: API Reference › Security TXT

`GET /zones/{zone_id}/security-center/securitytxt`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/security-center/securitytxt`

Retrieves the current security.txt file configuration for a zone, used for security vulnerability reporting.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`get-security-txt.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf security-txt get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/security-center/securitytxt \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const securityTXT = await client.securityTXT.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(securityTXT.contact);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
security_txt = client.security_txt.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(security_txt.contact)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/security_txt"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  securityTXT, err := client.SecurityTXT.Get(context.TODO(), security_txt.SecurityTXTGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", securityTXT.Contact)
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
  "success": true,
  "result": {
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
}
```

- `errors` (`get-security-txt.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-txt.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-txt.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-txt.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-txt.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-txt.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-txt.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-txt.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-txt.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-txt.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-txt.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-txt.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-txt.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-txt.response.200.result`; object, optional) — Configuration of the zone security.txt file
  - `contact` (`get-security-txt.response.200.result.contact`; array of string, required) — Methods that researchers should use for reporting vulnerabilities. Can be a URI for an email address, phone number, or URL.
    - format: `uri` · example: `["mailto:security@example.com","tel:+1-201-555-0123","https://example.com/security-contact.html"]`
  - `expires` (`get-security-txt.response.200.result.expires`; string, required) — RFC3339-formatted date and time string indicating the time that, after which, the contents of the security.txt file should be considered stale. It is recommended that this value is less than a year into the future.
    - format: `date-time` · example: `"2027-12-31T23:59:59Z"`
  - `acknowledgments` (`get-security-txt.response.200.result.acknowledgments`; array of string, optional) — Link(s) to a page where security researchers are recognised for their reports.
    - format: `uri` · example: `["https://example.com/hall-of-fame.html"]`
  - `canonical` (`get-security-txt.response.200.result.canonical`; array of string, optional) — Canonical URI where the security.txt file is located.
    - format: `uri` · example: `["https://www.example.com/.well-known/security.txt"]`
  - `enabled` (`get-security-txt.response.200.result.enabled`; boolean, optional) — Whether or not to serve the security.txt file in this zone. If false, security.txt requests will pass through to the origin server.
    - default: `false` · example: `true`
  - `encryption` (`get-security-txt.response.200.result.encryption`; array of string, optional) — URI(s) pointing to a location where an encryption key that researchers should use for encrypted communications can be retrieved. The key itself must not appear in this field.
    - format: `uri` · example: `["https://example.com/pgp-key.txt","dns:5d2d37ab76d47d36._openpgpkey.example.com?type=OPENPGPKEY","openpgp4fpr:5f2de5521c63a801ab59ccb603d49de44b29100f"]`
  - `hiring` (`get-security-txt.response.200.result.hiring`; array of string, optional) — Link(s) to any security-related job positions.
    - format: `uri` · example: `["https://example.com/jobs.html"]`
  - `policy` (`get-security-txt.response.200.result.policy`; array of string, optional) — Link(s) to where a vulnerability disclosure policy is located.
    - format: `uri` · example: `["https://example.com/disclosure-policy.html"]`
  - `preferred_languages` (`get-security-txt.response.200.result.preferred_languages`; string, optional) — Comma-separated list of natural languages that are preferred when submitting security reports. Language codes should be as defined in RFC5646.
    - default: `""` · example: `"en, es, fr"`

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

- `errors` (`get-security-txt.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-txt.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-txt.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-txt.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-txt/methods/get/index.md
