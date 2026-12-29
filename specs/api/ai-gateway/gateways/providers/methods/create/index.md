---
title: "Add a provider key"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add a provider key

Path: API Reference › AI Gateway › Gateways › Providers

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/provider_configs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/provider_configs`

Adds an upstream AI provider API key to an AI Gateway, with an optional rate limit. The key must already be a secret in the Secrets Store configured on the gateway. For aws-bedrock, pass `aws_role` instead to have AI Gateway assume an IAM role in your AWS account.

Accepted token permissions (at least one required): `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-create-providers.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-create-providers.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Request body

Every option has:

- `alias` (`<option>.alias`; string, required)
- `default_config` (`<option>.default_config`; boolean, required)
- `rate_limit` (`<option>.rate_limit`; number, optional)
- `rate_limit_period` (`<option>.rate_limit_period`; number, optional)
  - default: `60`

Any of the following, each adding:

- `IAM role` (`aig-config-create-providers.1`)
  - `aws_role` (`aig-config-create-providers.1.aws_role`; object, required) — An IAM role in your AWS account for AI Gateway to assume, in place of a key.
    - `role_arn` (`aig-config-create-providers.1.aws_role.role_arn`; string, required) — ARN of the IAM role in your AWS account that AI Gateway assumes for requests. The role's trust policy must allow AI Gateway as the returned OIDC fields describe.
      - pattern: `^arn:aws:iam::\d{12}:role\/[\w+=,.@/-]{1,512}$` · example: `"arn:aws:iam::111122223333:role/ai-gateway-bedrock"`
    - `sts_region` (`aig-config-create-providers.1.aws_role.sts_region`; string, required) — AWS region whose STS endpoint AI Gateway calls to assume the role. STS must be active for this region in your account. It does not set the Bedrock region.
      - pattern: `^[a-z]{2}(?:-[a-z]+)+-\d{1,2}$` · example: `"us-east-1"`
    - `identity_tracking` (`aig-config-create-providers.1.aws_role.identity_tracking`; boolean, optional) — Whether AI Gateway tells AWS who made each request. When on, AI Gateway assumes the role a second time with the request's identity as source identity and session tags, so CloudTrail and cost reports show each user. This needs the trust policy to let the role assume itself. When off, every request uses the session named in `role_session_name`. Defaults to on.
      - example: `true`
    - `source_identity` (`aig-config-create-providers.1.aws_role.source_identity`; string, optional) — The source identity and session name that AI Gateway sends AWS when the Cloudflare Access principal is a user: the user's ID (`uuid`) or email address (`email`). When the principal is a service token, AI Gateway sends its common name (the Client ID) instead. A value longer than 64 characters is cut to 64. A user value with characters that AWS does not accept is replaced by the user's ID. Defaults to `uuid`.
      - one of `"uuid"`, `"email"` · example: `"uuid"`
  - `provider_slug` (`aig-config-create-providers.1.provider_slug`; string, required)
    - one of `"aws-bedrock"`
- `Stored key` (`aig-config-create-providers.2`)
  - `provider_slug` (`aig-config-create-providers.2.provider_slug`; string, required) — The provider the key is for, such as `openai`. On a gateway whose `secret_name_format` is `internal_id`, a custom provider's keys are stored under its `id`, not `custom-<slug>`.
  - `secret` (`aig-config-create-providers.2.secret`; string, optional) — Provider API key, to check against the secret in the gateway's Secrets Store. This request does not store the key: create the secret first, under the name the response's `secret_name` gives. The request fails if the secret's value differs. Omit it to check only that the secret exists.
  - `secret_id` (`aig-config-create-providers.2.secret_id`; string, optional) — ID of the key's secret in Secrets Store, or empty if the config was created without one. The gateway finds the key by `secret_name`, not by this ID.

## Example request

```json
{
  "alias": "string",
  "aws_role": {
    "identity_tracking": true,
    "role_arn": "arn:aws:iam::111122223333:role/ai-gateway-bedrock",
    "source_identity": "uuid",
    "sts_region": "us-east-1"
  },
  "default_config": true,
  "provider_slug": "aws-bedrock",
  "rate_limit": 0,
  "rate_limit_period": 60
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway gateways providers create <gateway-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/provider_configs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"alias":"<alias>","aws_role":{"role_arn":"arn:aws:iam::111122223333:role/ai-gateway-bedrock","sts_region":"us-east-1"},"default_config":true,"provider_slug":"aws-bedrock"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const providerConfig = await client.aiGateway.providerConfigs.create('my-gateway', {
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
  alias: 'alias',
  default_config: true,
  provider_slug: 'provider_slug',
});

console.log(providerConfig.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
provider_config = client.ai_gateway.provider_configs.create(
    gateway_id="my-gateway",
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
    alias="alias",
    default_config=True,
    provider_slug="provider_slug",
)
print(provider_config.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  providerConfig, err := client.AIGateway.ProviderConfigs.New(
    context.TODO(),
    "my-gateway",
    ai_gateway.ProviderConfigNewParams{
      AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
      Alias: cloudflare.F("alias"),
      DefaultConfig: cloudflare.F(true),
      ProviderSlug: cloudflare.F("provider_slug"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", providerConfig.ID)
}

```

## Responses

### 200

Returns the created Object

#### Example

```json
{
  "result": {
    "alias": "string",
    "aws_role": {
      "identity_tracking": true,
      "oidc_audience": "string",
      "oidc_issuer": "string",
      "oidc_subject": "string",
      "role_arn": "arn:aws:iam::111122223333:role/ai-gateway-bedrock",
      "role_session_name": "string",
      "source_identity": "uuid",
      "sts_region": "us-east-1"
    },
    "default_config": true,
    "gateway_id": "my-gateway",
    "id": "string",
    "last_used_at": "2019-08-24",
    "modified_at": "2019-08-24T14:15:22Z",
    "provider_slug": "string",
    "rate_limit": 0,
    "rate_limit_period": 60,
    "secret_id": "string",
    "secret_name": "string",
    "secret_preview": "string"
  },
  "success": true
}
```

- `result` (`aig-config-create-providers.response.200.result`; object, required)
  - `alias` (`aig-config-create-providers.response.200.result.alias`; string, required)
  - `default_config` (`aig-config-create-providers.response.200.result.default_config`; boolean, required)
  - `gateway_id` (`aig-config-create-providers.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `id` (`aig-config-create-providers.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-create-providers.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `provider_slug` (`aig-config-create-providers.response.200.result.provider_slug`; string, required) — The provider the key is for, such as `openai`. On a gateway whose `secret_name_format` is `internal_id`, a custom provider's keys are stored under its `id`, not `custom-<slug>`.
  - `secret_id` (`aig-config-create-providers.response.200.result.secret_id`; string, required) — ID of the key's secret in Secrets Store, or empty if the config was created without one. The gateway finds the key by `secret_name`, not by this ID.
  - `secret_preview` (`aig-config-create-providers.response.200.result.secret_preview`; string, required)
  - `aws_role` (`aig-config-create-providers.response.200.result.aws_role`; object, optional) — The IAM role AI Gateway assumes for aws-bedrock requests, for a config that holds a role instead of a key.
    - `identity_tracking` (`aig-config-create-providers.response.200.result.aws_role.identity_tracking`; boolean, required) — Whether AI Gateway tells AWS who made each request. When on, AI Gateway assumes the role a second time with the request's identity as source identity and session tags, so CloudTrail and cost reports show each user. This needs the trust policy to let the role assume itself. When off, every request uses the session named in `role_session_name`. Defaults to on.
      - example: `true`
    - `oidc_audience` (`aig-config-create-providers.response.200.result.aws_role.oidc_audience`; string, required) — Audience of the IAM OpenID Connect provider. The trust policy requires it as `aud`.
    - `oidc_issuer` (`aig-config-create-providers.response.200.result.aws_role.oidc_issuer`; string, required) — Issuer URL of the IAM OpenID Connect provider to create in your AWS account. The role trusts this provider.
    - `oidc_subject` (`aig-config-create-providers.response.200.result.aws_role.oidc_subject`; string, required) — AI Gateway's identity at the issuer. The trust policy requires it as `sub`.
    - `role_arn` (`aig-config-create-providers.response.200.result.aws_role.role_arn`; string, required) — ARN of the IAM role in your AWS account that AI Gateway assumes for requests. The role's trust policy must allow AI Gateway as the returned OIDC fields describe.
      - pattern: `^arn:aws:iam::\d{12}:role\/[\w+=,.@/-]{1,512}$` · example: `"arn:aws:iam::111122223333:role/ai-gateway-bedrock"`
    - `role_session_name` (`aig-config-create-providers.response.200.result.aws_role.role_session_name`; string, required) — Session name that AI Gateway uses for this account. The trust policy requires it as `sts:RoleSessionName`, so that only requests for this account can assume the role.
    - `source_identity` (`aig-config-create-providers.response.200.result.aws_role.source_identity`; string, required) — The source identity and session name that AI Gateway sends AWS when the Cloudflare Access principal is a user: the user's ID (`uuid`) or email address (`email`). When the principal is a service token, AI Gateway sends its common name (the Client ID) instead. A value longer than 64 characters is cut to 64. A user value with characters that AWS does not accept is replaced by the user's ID. Defaults to `uuid`.
      - one of `"uuid"`, `"email"` · example: `"uuid"`
    - `sts_region` (`aig-config-create-providers.response.200.result.aws_role.sts_region`; string, required) — AWS region whose STS endpoint AI Gateway calls to assume the role. STS must be active for this region in your account. It does not set the Bedrock region.
      - pattern: `^[a-z]{2}(?:-[a-z]+)+-\d{1,2}$` · example: `"us-east-1"`
  - `last_used_at` (`aig-config-create-providers.response.200.result.last_used_at`; string, optional, nullable) — UTC date (YYYY-MM-DD) the gateway last selected this key to authenticate a request to the provider, whether or not the request succeeded. Updated at most once a day. Null if the gateway has not used the key since this field was introduced.
    - format: `date`
  - `rate_limit` (`aig-config-create-providers.response.200.result.rate_limit`; number, optional)
  - `rate_limit_period` (`aig-config-create-providers.response.200.result.rate_limit_period`; number, optional)
    - default: `60`
  - `secret_name` (`aig-config-create-providers.response.200.result.secret_name`; string, optional) — The name of the Secrets Store secret the gateway reads this config's key from, for example `my-gateway_openai_default` on a gateway whose `secret_name_format` is `id`, or `cf-aig-59bbdef5-49fc-4cc1-a2bc-ea6c027dc7b9-openai-default` on `internal_id`. A Google Vertex key also has two parts, named with `_part_1` and `_part_2` added on `id`, or `-part-1` and `-part-2` on `internal_id`. Absent for a config that holds no key.
- `success` (`aig-config-create-providers.response.200.success`; boolean, required)

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-create-providers.response.400.errors`; array of object, required)
  - `code` (`aig-config-create-providers.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-create-providers.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-create-providers.response.400.errors.path`; array of string, required)
- `success` (`aig-config-create-providers.response.400.success`; boolean, required)


Source: https://developers.cloudflare.com/api/ai-gateway/gateways/providers/methods/create/index.md
