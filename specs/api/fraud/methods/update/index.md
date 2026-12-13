---
title: "Update Fraud Detection Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Fraud Detection Settings

Path: API Reference › Fraud

`PUT /zones/{zone_id}/fraud_detection/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/fraud_detection/settings`

Update Fraud Detection settings for a zone.

Notes on `username_expressions` behavior:
- If omitted or set to null, expressions are not modified.
- If provided as an empty array `[]`, all expressions will be cleared.

Accepted token permissions (at least one required): `Fraud Detection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`fraud-detection-zone-update-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `authentication_settings` (`fraud-detection-zone-update-settings.authentication_settings`; object, optional) — Configuration for classifying login authentication outcomes based on the origin response. Requires `user_profiles` to be enabled. - Success and failure criteria are independently updatable — sending only `success_criteria` leaves failure codes untouched, and vice versa. - Omit `authentication_settings` entirely to leave both unchanged. - Status codes must not overlap between success and failure criteria.
  - `failure_criteria` (`fraud-detection-zone-update-settings.authentication_settings.failure_criteria`; object, optional) — Criterion for identifying failed login responses.
    - `kind` (`fraud-detection-zone-update-settings.authentication_settings.failure_criteria.kind`; string, required) — The type of criterion. Currently only `status_code` is supported.
      - one of `"status_code"` · example: `"status_code"`
    - `status_codes` (`fraud-detection-zone-update-settings.authentication_settings.failure_criteria.status_codes`; array of integer, optional) — HTTP status codes to match against the origin response. - Maximum of 10 codes per criterion. - Each code must be a valid HTTP status code (100-599). - Codes are deduplicated and sorted on save. - Omit to leave unchanged on update. - Provide an empty array `[]` to clear codes on update.
      - maximum: `599` · minimum: `100` · example: `[200,201]`
  - `success_criteria` (`fraud-detection-zone-update-settings.authentication_settings.success_criteria`; object, optional) — Criterion for identifying successful login responses.
    - `kind` (`fraud-detection-zone-update-settings.authentication_settings.success_criteria.kind`; string, required) — The type of criterion. Currently only `status_code` is supported.
      - one of `"status_code"` · example: `"status_code"`
    - `status_codes` (`fraud-detection-zone-update-settings.authentication_settings.success_criteria.status_codes`; array of integer, optional) — HTTP status codes to match against the origin response. - Maximum of 10 codes per criterion. - Each code must be a valid HTTP status code (100-599). - Codes are deduplicated and sorted on save. - Omit to leave unchanged on update. - Provide an empty array `[]` to clear codes on update.
      - maximum: `599` · minimum: `100` · example: `[200,201]`
- `user_profiles` (`fraud-detection-zone-update-settings.user_profiles`; string, optional) — Whether Fraud User Profiles is enabled for the zone.
  - one of `"enabled"`, `"disabled"` · example: `"disabled"`
- `username_expressions` (`fraud-detection-zone-update-settings.username_expressions`; array of string, optional) — List of expressions to detect usernames in write HTTP requests. - Maximum of 10 expressions. - Omit or set to null to leave unchanged on update. - Provide an empty array `[]` to clear all expressions on update. - Invalid expressions will result in a 10400 Bad Request with details in the `messages` array.
  - example: `["http.request.body.form[\"username\"][0]","lookup_json_string(http.request.body.raw, \"username\")"]`

## Example requests

### Leave user_profiles unchanged, clear expressions only

```json
{
  "username_expressions": []
}
```

### Configure authentication status codes

```json
{
  "authentication_settings": {
    "failure_criteria": {
      "kind": "status_code",
      "status_codes": [
        401,
        403
      ]
    },
    "success_criteria": {
      "kind": "status_code",
      "status_codes": [
        200,
        201
      ]
    }
  }
}
```

### Enable user profiles and set two username extraction expressions

```json
{
  "user_profiles": "enabled",
  "username_expressions": [
    "http.request.body.form[\"username\"][0]",
    "lookup_json_string(http.request.body.raw, \"username\")"
  ]
}
```

### Update only success codes, leave failure codes unchanged

```json
{
  "authentication_settings": {
    "success_criteria": {
      "kind": "status_code",
      "status_codes": [
        200
      ]
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf fraud update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/fraud_detection/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"username_expressions":[]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const fraudSettings = await client.fraud.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  username_expressions: [],
});

console.log(fraudSettings.authentication_settings);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
fraud_settings = client.fraud.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    username_expressions=[],
)
print(fraud_settings.authentication_settings)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/fraud"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  fraudSettings, err := client.Fraud.Update(context.TODO(), fraud.FraudUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    FraudSettings: fraud.FraudSettingsParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", fraudSettings.AuthenticationSettings)
}

```

## Responses

### 200

Updated Fraud Detection settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "authentication_settings": {
      "failure_criteria": {
        "kind": "status_code",
        "status_codes": [
          200,
          201
        ]
      },
      "success_criteria": {
        "kind": "status_code",
        "status_codes": [
          200,
          201
        ]
      }
    },
    "user_profiles": "disabled",
    "username_expressions": [
      "http.request.body.form[\"username\"][0]",
      "lookup_json_string(http.request.body.raw, \"username\")"
    ]
  }
}
```

- `errors` (`fraud-detection-zone-update-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`fraud-detection-zone-update-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`fraud-detection-zone-update-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`fraud-detection-zone-update-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`fraud-detection-zone-update-settings.response.200.errors.source`; object, optional)
    - `pointer` (`fraud-detection-zone-update-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`fraud-detection-zone-update-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`fraud-detection-zone-update-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`fraud-detection-zone-update-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`fraud-detection-zone-update-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`fraud-detection-zone-update-settings.response.200.messages.source`; object, optional)
    - `pointer` (`fraud-detection-zone-update-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`fraud-detection-zone-update-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`fraud-detection-zone-update-settings.response.200.result`; object, optional)
  - `authentication_settings` (`fraud-detection-zone-update-settings.response.200.result.authentication_settings`; object, optional) — Configuration for classifying login authentication outcomes based on the origin response. Requires `user_profiles` to be enabled. - Success and failure criteria are independently updatable — sending only `success_criteria` leaves failure codes untouched, and vice versa. - Omit `authentication_settings` entirely to leave both unchanged. - Status codes must not overlap between success and failure criteria.
    - `failure_criteria` (`fraud-detection-zone-update-settings.response.200.result.authentication_settings.failure_criteria`; object, optional) — Criterion for identifying failed login responses.
      - `kind` (`fraud-detection-zone-update-settings.response.200.result.authentication_settings.failure_criteria.kind`; string, required) — The type of criterion. Currently only `status_code` is supported.
        - one of `"status_code"` · example: `"status_code"`
      - `status_codes` (`fraud-detection-zone-update-settings.response.200.result.authentication_settings.failure_criteria.status_codes`; array of integer, optional) — HTTP status codes to match against the origin response. - Maximum of 10 codes per criterion. - Each code must be a valid HTTP status code (100-599). - Codes are deduplicated and sorted on save. - Omit to leave unchanged on update. - Provide an empty array `[]` to clear codes on update.
        - maximum: `599` · minimum: `100` · example: `[200,201]`
    - `success_criteria` (`fraud-detection-zone-update-settings.response.200.result.authentication_settings.success_criteria`; object, optional) — Criterion for identifying successful login responses.
      - `kind` (`fraud-detection-zone-update-settings.response.200.result.authentication_settings.success_criteria.kind`; string, required) — The type of criterion. Currently only `status_code` is supported.
        - one of `"status_code"` · example: `"status_code"`
      - `status_codes` (`fraud-detection-zone-update-settings.response.200.result.authentication_settings.success_criteria.status_codes`; array of integer, optional) — HTTP status codes to match against the origin response. - Maximum of 10 codes per criterion. - Each code must be a valid HTTP status code (100-599). - Codes are deduplicated and sorted on save. - Omit to leave unchanged on update. - Provide an empty array `[]` to clear codes on update.
        - maximum: `599` · minimum: `100` · example: `[200,201]`
  - `user_profiles` (`fraud-detection-zone-update-settings.response.200.result.user_profiles`; string, optional) — Whether Fraud User Profiles is enabled for the zone.
    - one of `"enabled"`, `"disabled"` · example: `"disabled"`
  - `username_expressions` (`fraud-detection-zone-update-settings.response.200.result.username_expressions`; array of string, optional) — List of expressions to detect usernames in write HTTP requests. - Maximum of 10 expressions. - Omit or set to null to leave unchanged on update. - Provide an empty array `[]` to clear all expressions on update. - Invalid expressions will result in a 10400 Bad Request with details in the `messages` array.
    - example: `["http.request.body.form[\"username\"][0]","lookup_json_string(http.request.body.raw, \"username\")"]`

### 4XX

Update Fraud Detection settings failure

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

- `errors` (`fraud-detection-zone-update-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`fraud-detection-zone-update-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`fraud-detection-zone-update-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`fraud-detection-zone-update-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/fraud/methods/update/index.md
