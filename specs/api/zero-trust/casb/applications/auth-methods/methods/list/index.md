---
title: "Get auth methods"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get auth methods

Path: API Reference › Zero Trust › CASB › Applications › Auth Methods

`GET /accounts/{account_id}/one/applications/{application_id}/auth-methods`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/applications/{application_id}/auth-methods`

Returns available auth methods for the specified vendor, including credential schema, instructions, and example payloads. Use this to understand what credentials are required before calling POST /v2/integrations.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_application_auth_methods_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `application_id` (`get_application_auth_methods_v2.path.application_id`; string, required) — Application/vendor identifier.
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"`

## Query parameters

- `environment` (`get_application_auth_methods_v2.query.environment`; string, optional) — Environment to request (standard, fedramp). The result follows the account's FedRAMP entitlement: FedRAMP-enabled accounts always receive FedRAMP applications and other accounts receive standard applications. Any other non-empty value returns 400.
  - one of `"fedramp"`, `"standard"`
- `page` (`get_application_auth_methods_v2.query.page`; integer, optional) — A page number within the paginated result set.
- `page_size` (`get_application_auth_methods_v2.query.page_size`; integer, optional) — Number of results to return per page.

## Code samples

### cf CLI

```cf
cf zero-trust casb applications auth-methods list \
    --application-id <application-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/applications/$APPLICATION_ID/auth-methods \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const authMethodListResponse of client.zeroTrust.casb.applications.authMethods.list(
  'ANTHROPIC',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(authMethodListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.applications.auth_methods.list(
    application_id="ANTHROPIC",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Casb.Applications.AuthMethods.List(
    context.TODO(),
    zero_trust.CasbApplicationAuthMethodListParamsApplicationIDAnthropic,
    zero_trust.CasbApplicationAuthMethodListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Auth methods available for this application.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "display_name": "API Key",
      "human_interaction_required": false,
      "id": "api_key",
      "instructions": {
        "markdown": "## Getting your API Key\n\n1. Log in to your admin console\n2. Navigate to Settings > API\n3. Generate a new API key"
      },
      "payload_example": {
        "api_key": "sk-xxxxxxxxxxxxxxxxxxxx"
      },
      "payload_schema": {
        "properties": {
          "api_key": {
            "description": "Your API key",
            "type": "string"
          }
        },
        "required": [
          "api_key"
        ],
        "type": "object"
      },
      "redirect_url": null
    }
  ],
  "result_info": {
    "count": 1,
    "next": null,
    "page": 1,
    "per_page": 10,
    "previous": null,
    "total_count": 1
  },
  "success": true
}
```

- `errors` (`get_application_auth_methods_v2.response.200.errors`; array of object, required) — List of errors.
  - default: `[]`
- `messages` (`get_application_auth_methods_v2.response.200.messages`; array of string, required) — List of messages.
  - default: `[]`
- `result` (`get_application_auth_methods_v2.response.200.result`; array of object, required) — List of items.
  - `display_name` (`get_application_auth_methods_v2.response.200.result.display_name`; string, required) — Human-readable auth method name.
  - `human_interaction_required` (`get_application_auth_methods_v2.response.200.result.human_interaction_required`; boolean, required) — Whether setup requires human interaction or integration can be created purely using API (e.g., For OAuth can not be created without user interaction).
  - `id` (`get_application_auth_methods_v2.response.200.result.id`; string, required) — Auth method identifier.
  - `instructions` (`get_application_auth_methods_v2.response.200.result.instructions`; object, required) — Step-by-step instructions for obtaining credentials.
    - `markdown` (`get_application_auth_methods_v2.response.200.result.instructions.markdown`; string, required) — Detailed instructions in markdown format.
  - `payload_example` (`get_application_auth_methods_v2.response.200.result.payload_example`; object, required, nullable) — Example credentials payload with placeholder values.
  - `payload_schema` (`get_application_auth_methods_v2.response.200.result.payload_schema`; object, required, nullable) — JSON Schema for the credentials object in POST /v2/integrations request.
  - `redirect_url` (`get_application_auth_methods_v2.response.200.result.redirect_url`; string, required, nullable) — OAuth redirect URL for vendors requiring human interaction.
- `result_info` (`get_application_auth_methods_v2.response.200.result_info`; object, required) — Pagination metadata.
  - `count` (`get_application_auth_methods_v2.response.200.result_info.count`; integer, optional) — Number of items in current page.
  - `next` (`get_application_auth_methods_v2.response.200.result_info.next`; string, optional, nullable) — URL for next page.
    - format: `uri`
  - `page` (`get_application_auth_methods_v2.response.200.result_info.page`; integer, optional) — Current page number.
  - `per_page` (`get_application_auth_methods_v2.response.200.result_info.per_page`; integer, optional) — Number of items per page.
  - `previous` (`get_application_auth_methods_v2.response.200.result_info.previous`; string, optional, nullable) — URL for previous page.
    - format: `uri`
  - `total_count` (`get_application_auth_methods_v2.response.200.result_info.total_count`; integer, optional) — Total number of items.
- `success` (`get_application_auth_methods_v2.response.200.success`; boolean, required) — Whether the request succeeded.

### 400

Invalid environment.

### 404

Application not found.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/applications/auth-methods/methods/list/index.md
