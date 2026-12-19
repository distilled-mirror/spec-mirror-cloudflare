---
title: "List certificate logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List certificate logs

Path: API Reference › Radar › CT › Logs

`GET /radar/ct/logs`

URL: `https://api.cloudflare.com/client/v4/radar/ct/logs`

Retrieves a list of certificate logs.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-certificate-logs.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-certificate-logs.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `format` (`radar-get-certificate-logs.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar ct logs list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ct/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const logs = await client.radar.ct.logs.list();

console.log(logs.certificateLogs);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
logs = client.radar.ct.logs.list()
print(logs.certificate_logs)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  logs, err := client.Radar.CT.Logs.List(context.TODO(), radar.CTLogListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", logs.CertificateLogs)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "certificateLogs": [
      {
        "api": "RFC6962",
        "description": "Google 'Argon2024' log",
        "endExclusive": "2025-01-01T00:00:00Z",
        "operator": "Google",
        "slug": "argon2024",
        "startInclusive": "2024-01-01T00:00:00Z",
        "state": "USABLE",
        "stateTimestamp": "2025-02-01T08:53:20Z",
        "url": "https://ct.googleapis.com/logs/us1/argon2024/"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-certificate-logs.response.200.result`; object, required)
  - `certificateLogs` (`radar-get-certificate-logs.response.200.result.certificateLogs`; array of object, required)
    - `api` (`radar-get-certificate-logs.response.200.result.certificateLogs.api`; string, required) — The API standard that the certificate log follows.
      - one of `"RFC6962"`, `"STATIC"`
    - `description` (`radar-get-certificate-logs.response.200.result.certificateLogs.description`; string, required) — A brief description of the certificate log.
      - example: `"Google 'Argon2024' log"`
    - `endExclusive` (`radar-get-certificate-logs.response.200.result.certificateLogs.endExclusive`; string, required) — The end date and time for when the log will stop accepting certificates.
      - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
    - `operator` (`radar-get-certificate-logs.response.200.result.certificateLogs.operator`; string, required) — The organization responsible for operating the certificate log.
      - example: `"Google"`
    - `slug` (`radar-get-certificate-logs.response.200.result.certificateLogs.slug`; string, required) — A URL-friendly, kebab-case identifier for the certificate log.
      - example: `"argon2024"`
    - `startInclusive` (`radar-get-certificate-logs.response.200.result.certificateLogs.startInclusive`; string, required) — The start date and time for when the log starts accepting certificates.
      - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
    - `state` (`radar-get-certificate-logs.response.200.result.certificateLogs.state`; string, required) — The current state of the certificate log. More details about log states can be found here: https://googlechrome.github.io/CertificateTransparency/log_states.html
      - one of `"USABLE"`, `"PENDING"`, `"QUALIFIED"`, `"READ_ONLY"`, `"RETIRED"`, `"REJECTED"`
    - `stateTimestamp` (`radar-get-certificate-logs.response.200.result.certificateLogs.stateTimestamp`; string, required) — Timestamp of when the log state was last updated.
      - format: `date-time` · example: `"2025-02-01T08:53:20Z"`
    - `url` (`radar-get-certificate-logs.response.200.result.certificateLogs.url`; string, required) — The URL for the certificate log.
      - example: `"https://ct.googleapis.com/logs/us1/argon2024/"`
- `success` (`radar-get-certificate-logs.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-certificate-logs.response.400.errors`; array of object, required)
  - `message` (`radar-get-certificate-logs.response.400.errors.message`; string, required)
- `result` (`radar-get-certificate-logs.response.400.result`; object, required)
- `success` (`radar-get-certificate-logs.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ct/logs/methods/list/index.md
