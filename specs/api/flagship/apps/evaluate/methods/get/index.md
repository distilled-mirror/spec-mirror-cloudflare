---
title: "Evaluate flag from query context"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Evaluate flag from query context

Path: API Reference › Flagship › Apps › Evaluate

`GET /accounts/{account_id}/flagship/apps/{app_id}/evaluate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/evaluate`

Evaluates a flag against the provided context. Pass context attributes as query parameters; values are coerced to numbers or booleans where unambiguous. For low-latency in-Worker evaluation, prefer the Flagship binding over this endpoint.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`, `Flagship Evaluate`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_evaluate_flag.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_evaluate_flag.path.app_id`; string, required) — Flagship app ID returned when the app was created.

## Query parameters

- `flagKey` (`flagship_evaluate_flag.query.flagKey`; string, required) — The flag key to evaluate.
- `targetingKey` (`flagship_evaluate_flag.query.targetingKey`; string, optional) — Context targeting key (per OpenFeature spec); used for percentage rollout bucketing.

## Code samples

### cf CLI

```cf
cf flagship apps evaluate get <app-id> \
    --flag-key <flag-key>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/evaluate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "flagKey=$FLAGKEY"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const evaluate = await client.flagship.apps.evaluate.get('app_id', {
  account_id: 'account_id',
  flagKey: 'flagKey',
});

console.log(evaluate.flagKey);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
evaluate = client.flagship.apps.evaluate.get(
    app_id="app_id",
    account_id="account_id",
    flag_key="flagKey",
)
print(evaluate.flag_key)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/flagship"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  evaluate, err := client.Flagship.Apps.Evaluate.Get(
    context.TODO(),
    "app_id",
    flagship.AppEvaluateGetParams{
      AccountID: cloudflare.F("account_id"),
      FlagKey: cloudflare.F("flagKey"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", evaluate.FlagKey)
}

```

## Responses

### 200

Flag evaluation result.

#### Example

```json
{
  "flagKey": "string",
  "metadata": {
    "property1": true,
    "property2": true
  },
  "reason": "STATIC",
  "value": "string",
  "variant": "string"
}
```

- `flagKey` (`flagship_evaluate_flag.response.200.flagKey`; string, required) — Key of the evaluated flag.
- `reason` (`flagship_evaluate_flag.response.200.reason`; string, required) — Reason the evaluator selected this variation.
  - one of `"STATIC"`, `"TARGETING_MATCH"`, `"DEFAULT"`, `"DISABLED"`, `"SPLIT"`
- `variant` (`flagship_evaluate_flag.response.200.variant`; string, required) — Name of the variation that supplied the resolved value.
- `metadata` (`flagship_evaluate_flag.response.200.metadata`; map of any of, optional) — Key-value metadata associated with the flag. Returned only when the flag has metadata.
- `value` (`flagship_evaluate_flag.response.200.value`; flagship\_JsonValue, optional)
  - one of the following:
    - `string`
    - `number`
    - `boolean`
    - `map<unknown>`
    - `array<unknown>`
      - one of the following:
        - `string`
        - `number`
        - `boolean`
        - `map<unknown>`
        - `array<unknown>`

### 400

Missing or invalid flagKey.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag.response.400.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.400.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag.response.400.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.400.messages.message`; string, required)
- `result` (`flagship_evaluate_flag.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag.response.400.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag.response.400.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`

### 401

Unauthorized.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_evaluate_flag.response.401.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.401.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag.response.401.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.401.messages.message`; string, required)
- `result` (`flagship_evaluate_flag.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag.response.401.success`; boolean, required)

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_evaluate_flag.response.403.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.403.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag.response.403.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.403.messages.message`; string, required)
- `result` (`flagship_evaluate_flag.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag.response.403.success`; boolean, required)

### 404

Flag or app not found.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag.response.404.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.404.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag.response.404.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.404.messages.message`; string, required)
- `result` (`flagship_evaluate_flag.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag.response.404.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag.response.404.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`

### 500

Evaluation error.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag.response.500.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.500.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag.response.500.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.500.messages.message`; string, required)
- `result` (`flagship_evaluate_flag.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag.response.500.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag.response.500.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`

### 503

Flag store temporarily unavailable.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag.response.503.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.503.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag.response.503.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag.response.503.messages.message`; string, required)
- `result` (`flagship_evaluate_flag.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag.response.503.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag.response.503.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/evaluate/methods/get/index.md
