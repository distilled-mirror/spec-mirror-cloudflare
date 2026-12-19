---
title: "Get certificate log details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get certificate log details

Path: API Reference › Radar › CT › Logs

`GET /radar/ct/logs/{log_slug}`

URL: `https://api.cloudflare.com/client/v4/radar/ct/logs/{log_slug}`

Retrieves the requested certificate log information.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `log_slug` (`radar-get-certificate-log-details.path.log_slug`; string, required) — Certificate log slug.
  - maxLength: `100` · example: `"argon2024"`

## Query parameters

- `format` (`radar-get-certificate-log-details.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar ct logs get <log-slug>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ct/logs/$LOG_SLUG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const log = await client.radar.ct.logs.get('argon2024');

console.log(log.certificateLog);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
log = client.radar.ct.logs.get(
    log_slug="argon2024",
)
print(log.certificate_log)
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
  log, err := client.Radar.CT.Logs.Get(
    context.TODO(),
    "argon2024",
    radar.CTLogGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", log.CertificateLog)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "certificateLog": {
      "api": "RFC6962",
      "avgThroughput": 0,
      "description": "Google 'Argon2024' log",
      "endExclusive": "2025-01-01T00:00:00Z",
      "lastUpdate": "2025-01-01T00:00:00Z",
      "operator": "Google",
      "performance": {
        "endpoints": [
          {
            "endpoint": "add-chain (new)",
            "responseTime": 0,
            "uptime": 0
          }
        ],
        "responseTime": 0,
        "uptime": 0
      },
      "related": [
        {
          "description": "Google 'Argon2024' log",
          "endExclusive": "2025-01-01T00:00:00Z",
          "slug": "argon2024",
          "startInclusive": "2024-01-01T00:00:00Z",
          "state": "USABLE"
        }
      ],
      "slug": "argon2024",
      "startInclusive": "2024-01-01T00:00:00Z",
      "state": "USABLE",
      "stateTimestamp": "2025-02-01T08:53:20Z",
      "submittableCertCount": "10",
      "submittedCertCount": "10",
      "url": "https://ct.googleapis.com/logs/us1/argon2024/"
    }
  },
  "success": true
}
```

- `result` (`radar-get-certificate-log-details.response.200.result`; object, required)
  - `certificateLog` (`radar-get-certificate-log-details.response.200.result.certificateLog`; object, required)
    - `api` (`radar-get-certificate-log-details.response.200.result.certificateLog.api`; string, required) — The API standard that the certificate log follows.
      - one of `"RFC6962"`, `"STATIC"`
    - `avgThroughput` (`radar-get-certificate-log-details.response.200.result.certificateLog.avgThroughput`; number, required) — The average throughput of the CT log, measured in certificates per hour (certs/hour).
    - `description` (`radar-get-certificate-log-details.response.200.result.certificateLog.description`; string, required) — A brief description of the certificate log.
      - example: `"Google 'Argon2024' log"`
    - `endExclusive` (`radar-get-certificate-log-details.response.200.result.certificateLog.endExclusive`; string, required) — The end date and time for when the log will stop accepting certificates.
      - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
    - `lastUpdate` (`radar-get-certificate-log-details.response.200.result.certificateLog.lastUpdate`; string, required) — Timestamp of the most recent update to the CT log.
      - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
    - `operator` (`radar-get-certificate-log-details.response.200.result.certificateLog.operator`; string, required) — The organization responsible for operating the certificate log.
      - example: `"Google"`
    - `performance` (`radar-get-certificate-log-details.response.200.result.certificateLog.performance`; object, required, nullable) — Log performance metrics, including averages and per-endpoint details.
      - `endpoints` (`radar-get-certificate-log-details.response.200.result.certificateLog.performance.endpoints`; array of object, required)
        - `endpoint` (`radar-get-certificate-log-details.response.200.result.certificateLog.performance.endpoints.endpoint`; string, required) — The certificate log endpoint names used in performance metrics.
          - one of `"add-chain (new)"`, `"add-chain (old)"`, `"add-pre-chain (new)"`, `"add-pre-chain (old)"`, `"get-entries"`, `"get-roots"`, `"get-sth"`
        - `responseTime` (`radar-get-certificate-log-details.response.200.result.certificateLog.performance.endpoints.responseTime`; number, required)
        - `uptime` (`radar-get-certificate-log-details.response.200.result.certificateLog.performance.endpoints.uptime`; number, required)
      - `responseTime` (`radar-get-certificate-log-details.response.200.result.certificateLog.performance.responseTime`; number, required)
      - `uptime` (`radar-get-certificate-log-details.response.200.result.certificateLog.performance.uptime`; number, required)
    - `related` (`radar-get-certificate-log-details.response.200.result.certificateLog.related`; array of object, required) — Logs from the same operator.
      - `description` (`radar-get-certificate-log-details.response.200.result.certificateLog.related.description`; string, required) — A brief description of the certificate log.
        - example: `"Google 'Argon2024' log"`
      - `endExclusive` (`radar-get-certificate-log-details.response.200.result.certificateLog.related.endExclusive`; string, required) — The end date and time for when the log will stop accepting certificates.
        - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
      - `slug` (`radar-get-certificate-log-details.response.200.result.certificateLog.related.slug`; string, required) — A URL-friendly, kebab-case identifier for the certificate log.
        - example: `"argon2024"`
      - `startInclusive` (`radar-get-certificate-log-details.response.200.result.certificateLog.related.startInclusive`; string, required) — The start date and time for when the log starts accepting certificates.
        - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
      - `state` (`radar-get-certificate-log-details.response.200.result.certificateLog.related.state`; string, required) — The current state of the certificate log. More details about log states can be found here: https://googlechrome.github.io/CertificateTransparency/log_states.html
        - one of `"USABLE"`, `"PENDING"`, `"QUALIFIED"`, `"READ_ONLY"`, `"RETIRED"`, `"REJECTED"`
    - `slug` (`radar-get-certificate-log-details.response.200.result.certificateLog.slug`; string, required) — A URL-friendly, kebab-case identifier for the certificate log.
      - example: `"argon2024"`
    - `startInclusive` (`radar-get-certificate-log-details.response.200.result.certificateLog.startInclusive`; string, required) — The start date and time for when the log starts accepting certificates.
      - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
    - `state` (`radar-get-certificate-log-details.response.200.result.certificateLog.state`; string, required) — The current state of the certificate log. More details about log states can be found here: https://googlechrome.github.io/CertificateTransparency/log_states.html
      - one of `"USABLE"`, `"PENDING"`, `"QUALIFIED"`, `"READ_ONLY"`, `"RETIRED"`, `"REJECTED"`
    - `stateTimestamp` (`radar-get-certificate-log-details.response.200.result.certificateLog.stateTimestamp`; string, required) — Timestamp of when the log state was last updated.
      - format: `date-time` · example: `"2025-02-01T08:53:20Z"`
    - `submittableCertCount` (`radar-get-certificate-log-details.response.200.result.certificateLog.submittableCertCount`; string, required, nullable) — Number of certificates that are eligible for inclusion to this log but have not been included yet. Based on certificates signed by trusted root CAs within the log's accepted date range.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `submittedCertCount` (`radar-get-certificate-log-details.response.200.result.certificateLog.submittedCertCount`; string, required, nullable) — Number of certificates already included in this CT log.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `url` (`radar-get-certificate-log-details.response.200.result.certificateLog.url`; string, required) — The URL for the certificate log.
      - example: `"https://ct.googleapis.com/logs/us1/argon2024/"`
- `success` (`radar-get-certificate-log-details.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-certificate-log-details.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ct/logs/methods/get/index.md
