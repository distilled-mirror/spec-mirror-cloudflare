---
title: "Validate a DLP regex pattern"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate a DLP regex pattern

Path: API Reference › Zero Trust › DLP › Patterns

`POST /accounts/{account_id}/dlp/patterns/validate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/patterns/validate`

Validates whether this pattern is a valid regular expression. Rejects it if
the regular expression is too complex or can match an unbounded-length
string. The regex will be rejected if it uses `*` or `+`. Bound the maximum
number of characters that can be matched using a range, e.g. `{1,100}`.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-pattern-validate.path.account_id`; string, required) — Account ID.

## Request body

_Required._

Validation query.

- `regex` (`dlp-pattern-validate.regex`; string, required)
- `max_match_bytes` (`dlp-pattern-validate.max_match_bytes`; integer, optional, nullable) — Maximum number of bytes that the regular expression can match. If this is `null` then there is no limit on the length. Patterns can use `*` and `+`. Otherwise repeats should use a range `{m,n}` to restrict patterns to the length. If this field is missing, then a default length limit is used. Note that the length is specified in bytes. Since regular expressions use UTF-8 the pattern `.` can match up to 4 bytes. Hence `.{1,256}` has a maximum length of 1024 bytes.
  - format: `int32` · minimum: `0`

## Example request

```json
{
  "max_match_bytes": 0,
  "regex": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp patterns validate \
    --regex <regex>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/patterns/validate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"regex":"<regex>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.dlp.patterns.validate({
  account_id: 'account_id',
  regex: 'regex',
});

console.log(response.valid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.dlp.patterns.validate(
    account_id="account_id",
    regex="regex",
)
print(response.valid)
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
  response, err := client.ZeroTrust.DLP.Patterns.Validate(context.TODO(), zero_trust.DLPPatternValidateParams{
    AccountID: cloudflare.F("account_id"),
    Regex: cloudflare.F("regex"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Valid)
}

```

## Responses

### 200

Validation response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "valid": true
  }
}
```

- `errors` (`dlp-pattern-validate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-pattern-validate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-pattern-validate.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-pattern-validate.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-pattern-validate.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-pattern-validate.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-pattern-validate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-pattern-validate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-pattern-validate.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-pattern-validate.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-pattern-validate.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-pattern-validate.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-pattern-validate.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-pattern-validate.response.200.result`; object, optional)
  - `valid` (`dlp-pattern-validate.response.200.result.valid`; boolean, required)

### 4XX

Failed to validate.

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

- `errors` (`dlp-pattern-validate.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-pattern-validate.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-pattern-validate.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-pattern-validate.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/patterns/methods/validate/index.md
