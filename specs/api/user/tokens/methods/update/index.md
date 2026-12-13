---
title: "Update Token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Token

Path: API Reference › User › Tokens

`PUT /user/tokens/{token_id}`

URL: `https://api.cloudflare.com/client/v4/user/tokens/{token_id}`

Update an existing token.

Accepted token permissions (at least one required): `API Tokens Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `token_id` (`user-api-tokens-update-token.path.token_id`; string, required) — Token identifier tag.
  - maxLength: `32` · example: `"ed17574386854bf78a67040be0a770b0"`

## Request body

_Required._

- `name` (`user-api-tokens-update-token.name`; string, required) — Token name.
  - maxLength: `120` · example: `"readonly token"`
- `policies` (`user-api-tokens-update-token.policies`; array of object, required) — List of access policies assigned to the token.
  - `effect` (`user-api-tokens-update-token.policies.effect`; string, required) — Allow or deny operations against the resources.
    - one of `"allow"`, `"deny"` · example: `"allow"`
  - `permission_groups` (`user-api-tokens-update-token.policies.permission_groups`; array of object, required) — A set of permission groups that are specified to the policy.
    - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}]`
    - `id` (`user-api-tokens-update-token.policies.permission_groups.id`; string, required) — Identifier of the permission group.
      - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
    - `meta` (`user-api-tokens-update-token.policies.permission_groups.meta`; object, optional) — Attributes associated to the permission group.
      - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
      - `category` (`user-api-tokens-update-token.policies.permission_groups.meta.category`; string, optional) — A category used to group permission groups.
      - `deprecated` (`user-api-tokens-update-token.policies.permission_groups.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
      - `description` (`user-api-tokens-update-token.policies.permission_groups.meta.description`; string, optional) — Additional information about the permission group.
      - `editable` (`user-api-tokens-update-token.policies.permission_groups.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
      - `eol_at` (`user-api-tokens-update-token.policies.permission_groups.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
        - format: `date-time`
      - `label` (`user-api-tokens-update-token.policies.permission_groups.meta.label`; string, optional) — A label identifying the permission group.
      - `scopes` (`user-api-tokens-update-token.policies.permission_groups.meta.scopes`; string, optional) — The scope associated with the permission group.
      - `visibility` (`user-api-tokens-update-token.policies.permission_groups.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
  - `resources` (`user-api-tokens-update-token.policies.resources`; iam\_resources, required) — A list of resource names that the policy applies to.
    - example: `{"com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43":"*"}`
    - one of the following: `iam_resources_type_object_string`, `iam_resources_type_object_nested`
- `condition` (`user-api-tokens-update-token.condition`; object, optional)
  - `request_ip` (`user-api-tokens-update-token.condition.request_ip`; object, optional) — Client IP restrictions.
    - example: `{"in":["123.123.123.0/24","2606:4700::/32"],"not_in":["123.123.123.100/24","2606:4700:4700::/48"]}`
    - `in` (`user-api-tokens-update-token.condition.request_ip.in`; array of string, optional) — List of IPv4/IPv6 CIDR addresses.
      - example: `["199.27.128.0/21","2400:cb00::/32"]`
    - `not_in` (`user-api-tokens-update-token.condition.request_ip.not_in`; array of string, optional) — List of IPv4/IPv6 CIDR addresses.
      - example: `["199.27.128.0/21","2400:cb00::/32"]`
- `expires_on` (`user-api-tokens-update-token.expires_on`; string, optional) — The expiration time on or after which the JWT MUST NOT be accepted for processing.
  - format: `date-time` · example: `"2020-01-01T00:00:00Z"`
- `not_before` (`user-api-tokens-update-token.not_before`; string, optional) — The time before which the token MUST NOT be accepted for processing.
  - format: `date-time` · example: `"2018-07-01T05:20:00Z"`
- `status` (`user-api-tokens-update-token.status`; string, optional) — Status of the token.
  - one of `"active"`, `"disabled"`, `"expired"` · example: `"active"`

## Example request

```json
{
  "condition": {
    "request_ip": {
      "in": [
        "123.123.123.0/24",
        "2606:4700::/32"
      ],
      "not_in": [
        "123.123.123.100/24",
        "2606:4700:4700::/48"
      ]
    }
  },
  "expires_on": "2020-01-01T00:00:00Z",
  "name": "readonly token",
  "not_before": "2018-07-01T05:20:00Z",
  "policies": [
    {
      "effect": "allow",
      "permission_groups": [
        {
          "id": "c8fed203ed3043cba015a93ad1616f1f",
          "meta": {
            "label": "load_balancer_admin",
            "scopes": "com.cloudflare.api.account"
          },
          "name": "Zone Read"
        },
        {
          "id": "82e64a83756745bbbb1c9c2701bf816b",
          "meta": {
            "label": "fbm_user",
            "scopes": "com.cloudflare.api.account"
          },
          "name": "Magic Network Monitoring"
        }
      ],
      "resources": {
        "com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43": "*"
      }
    }
  ],
  "status": "active"
}
```

## Code samples

### cf CLI

```cf
cf user tokens update <token-id> \
    --name <name> \
    --policies <policies>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/user/tokens/$TOKEN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"readonly token","policies":[{"effect":"allow","id":"f267e341f3dd4697bd3b9f71dd96247f","permission_groups":[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}],"resources":{"com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43":"*"}}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const token = await client.user.tokens.update('ed17574386854bf78a67040be0a770b0', {
  name: 'readonly token',
  policies: [
    {
      effect: 'allow',
      permission_groups: [
        { id: 'c8fed203ed3043cba015a93ad1616f1f' },
        { id: '82e64a83756745bbbb1c9c2701bf816b' },
      ],
      resources: { 'com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43': '*' },
    },
  ],
});

console.log(token.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token = client.user.tokens.update(
    token_id="ed17574386854bf78a67040be0a770b0",
    name="readonly token",
    policies=[{
        "effect": "allow",
        "permission_groups": [{
            "id": "c8fed203ed3043cba015a93ad1616f1f"
        }, {
            "id": "82e64a83756745bbbb1c9c2701bf816b"
        }],
        "resources": {
            "com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43": "*"
        },
    }],
)
print(token.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/shared"
  "github.com/cloudflare/cloudflare-go/user"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  token, err := client.User.Tokens.Update(
    context.TODO(),
    "ed17574386854bf78a67040be0a770b0",
    user.TokenUpdateParams{
      Token: shared.TokenParam{
        Name: cloudflare.F("readonly token"),
        Policies: cloudflare.F([]shared.TokenPolicyParam{shared.TokenPolicyParam{
          Effect: cloudflare.F(shared.TokenPolicyEffectAllow),
          PermissionGroups: cloudflare.F([]shared.TokenPolicyPermissionGroupParam{shared.TokenPolicyPermissionGroupParam{
            ID: cloudflare.F("c8fed203ed3043cba015a93ad1616f1f"),
          }, shared.TokenPolicyPermissionGroupParam{
            ID: cloudflare.F("82e64a83756745bbbb1c9c2701bf816b"),
          }}),
          Resources: cloudflare.F[shared.TokenPolicyResourcesUnionParam](shared.TokenPolicyResourcesIAMResourcesTypeObjectStringParam(map[string]string{
          "com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43": "*",
          })),
        }}),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token.ID)
}

```

### Terraform

```terraform
resource "cloudflare_api_token" "example_api_token" {
  name = "readonly token"
  policies = [{
    effect = "allow"
    permission_groups = [{
      id = "c8fed203ed3043cba015a93ad1616f1f"
    }, {
      id = "82e64a83756745bbbb1c9c2701bf816b"
    }]
    resources = jsonencode({
      "com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43" = "*"
    })
  }]
  condition = {
    request_ip = {
      in = ["123.123.123.0/24", "2606:4700::/32"]
      not_in = ["123.123.123.100/24", "2606:4700:4700::/48"]
    }
  }
  expires_on = "2020-01-01T00:00:00Z"
  not_before = "2018-07-01T05:20:00Z"
}

# Import an existing cloudflare_api_token:
# terraform import cloudflare_api_token.example '<token_id>'
```

## Responses

### 200

Update Token response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "condition": {
      "request_ip": {
        "in": [
          "123.123.123.0/24",
          "2606:4700::/32"
        ],
        "not_in": [
          "123.123.123.100/24",
          "2606:4700:4700::/48"
        ]
      }
    },
    "creator_email_at_creation": "user@example.com",
    "expires_on": "2020-01-01T00:00:00Z",
    "id": "ed17574386854bf78a67040be0a770b0",
    "issued_on": "2018-07-01T05:20:00Z",
    "last_used_on": "2020-01-02T12:34:00Z",
    "modified_on": "2018-07-02T05:20:00Z",
    "name": "readonly token",
    "not_before": "2018-07-01T05:20:00Z",
    "policies": [
      {
        "effect": "allow",
        "id": "f267e341f3dd4697bd3b9f71dd96247f",
        "permission_groups": [
          {
            "id": "c8fed203ed3043cba015a93ad1616f1f",
            "meta": {
              "label": "load_balancer_admin",
              "scopes": "com.cloudflare.api.account"
            },
            "name": "Zone Read"
          },
          {
            "id": "82e64a83756745bbbb1c9c2701bf816b",
            "meta": {
              "label": "fbm_user",
              "scopes": "com.cloudflare.api.account"
            },
            "name": "Magic Network Monitoring"
          }
        ],
        "resources": {
          "com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43": "*"
        }
      }
    ],
    "provisioner_id": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    "provisioner_type": "com.cloudflare.api.oauthtoken",
    "status": "active",
    "token_prefix": "cfat",
    "token_suffix": "a1b2"
  }
}
```

- `errors` (`user-api-tokens-update-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-api-tokens-update-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-api-tokens-update-token.response.200.errors.message`; string, required)
  - `documentation_url` (`user-api-tokens-update-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`user-api-tokens-update-token.response.200.errors.source`; object, optional)
    - `pointer` (`user-api-tokens-update-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`user-api-tokens-update-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-api-tokens-update-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-api-tokens-update-token.response.200.messages.message`; string, required)
  - `documentation_url` (`user-api-tokens-update-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`user-api-tokens-update-token.response.200.messages.source`; object, optional)
    - `pointer` (`user-api-tokens-update-token.response.200.messages.source.pointer`; string, optional)
- `success` (`user-api-tokens-update-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user-api-tokens-update-token.response.200.result`; object, optional)
  - `condition` (`user-api-tokens-update-token.response.200.result.condition`; object, optional)
    - `request_ip` (`user-api-tokens-update-token.response.200.result.condition.request_ip`; object, optional) — Client IP restrictions.
      - example: `{"in":["123.123.123.0/24","2606:4700::/32"],"not_in":["123.123.123.100/24","2606:4700:4700::/48"]}`
      - `in` (`user-api-tokens-update-token.response.200.result.condition.request_ip.in`; array of string, optional) — List of IPv4/IPv6 CIDR addresses.
        - example: `["199.27.128.0/21","2400:cb00::/32"]`
      - `not_in` (`user-api-tokens-update-token.response.200.result.condition.request_ip.not_in`; array of string, optional) — List of IPv4/IPv6 CIDR addresses.
        - example: `["199.27.128.0/21","2400:cb00::/32"]`
  - `creator_email_at_creation` (`user-api-tokens-update-token.response.200.result.creator_email_at_creation`; string, optional) — The email address of the user who created the token at the time of creation. Only present for Account Owned API Tokens when a creator email was available.
    - maxLength: `90` · example: `"user@example.com"`
  - `expires_on` (`user-api-tokens-update-token.response.200.result.expires_on`; string, optional) — The expiration time on or after which the JWT MUST NOT be accepted for processing.
    - format: `date-time` · example: `"2020-01-01T00:00:00Z"`
  - `id` (`user-api-tokens-update-token.response.200.result.id`; string, optional) — Token identifier tag.
    - maxLength: `32` · example: `"ed17574386854bf78a67040be0a770b0"`
  - `issued_on` (`user-api-tokens-update-token.response.200.result.issued_on`; string, optional) — The time on which the token was created.
    - format: `date-time` · example: `"2018-07-01T05:20:00Z"`
  - `last_used_on` (`user-api-tokens-update-token.response.200.result.last_used_on`; string, optional) — Last time the token was used.
    - format: `date-time` · example: `"2020-01-02T12:34:00Z"`
  - `modified_on` (`user-api-tokens-update-token.response.200.result.modified_on`; string, optional) — Last time the token was modified.
    - format: `date-time` · example: `"2018-07-02T05:20:00Z"`
  - `name` (`user-api-tokens-update-token.response.200.result.name`; string, optional) — Token name.
    - maxLength: `120` · example: `"readonly token"`
  - `not_before` (`user-api-tokens-update-token.response.200.result.not_before`; string, optional) — The time before which the token MUST NOT be accepted for processing.
    - format: `date-time` · example: `"2018-07-01T05:20:00Z"`
  - `policies` (`user-api-tokens-update-token.response.200.result.policies`; array of object, optional) — List of access policies assigned to the token.
    - `effect` (`user-api-tokens-update-token.response.200.result.policies.effect`; string, required) — Allow or deny operations against the resources.
      - one of `"allow"`, `"deny"` · example: `"allow"`
    - `id` (`user-api-tokens-update-token.response.200.result.policies.id`; string, required) — Policy identifier.
      - example: `"f267e341f3dd4697bd3b9f71dd96247f"`
    - `permission_groups` (`user-api-tokens-update-token.response.200.result.policies.permission_groups`; array of object, required) — A set of permission groups that are specified to the policy.
      - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}]`
      - `id` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.id`; string, required) — Identifier of the permission group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
      - `meta` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta`; object, optional) — Attributes associated to the permission group.
        - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
        - `category` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.category`; string, optional) — A category used to group permission groups.
        - `deprecated` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
        - `description` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.description`; string, optional) — Additional information about the permission group.
        - `editable` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
        - `eol_at` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
          - format: `date-time`
        - `label` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.label`; string, optional) — A label identifying the permission group.
        - `scopes` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.scopes`; string, optional) — The scope associated with the permission group.
        - `visibility` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
      - `name` (`user-api-tokens-update-token.response.200.result.policies.permission_groups.name`; string, optional) — Name of the permission group.
        - example: `"Load Balancer"`
    - `resources` (`user-api-tokens-update-token.response.200.result.policies.resources`; iam\_resources, required) — A list of resource names that the policy applies to.
      - example: `{"com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43":"*"}`
      - one of the following: `iam_resources_type_object_string`, `iam_resources_type_object_nested`
  - `provisioner_id` (`user-api-tokens-update-token.response.200.result.provisioner_id`; string, optional, nullable) — The identifier of the service that provisioned the token. For an OAuth-provisioned token, this is the OAuth client identifier. Present when `provisioner_type` is present and null when the identifier is unavailable.
    - example: `"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4"`
  - `provisioner_type` (`user-api-tokens-update-token.response.200.result.provisioner_type`; string, optional) — The type of service that provisioned the token. Only present for provisioned Account Owned API Tokens.
    - example: `"com.cloudflare.api.oauthtoken"`
  - `status` (`user-api-tokens-update-token.response.200.result.status`; string, optional) — Status of the token.
    - one of `"active"`, `"disabled"`, `"expired"` · example: `"active"`
  - `token_prefix` (`user-api-tokens-update-token.response.200.result.token_prefix`; string, optional) — The prefix of the token value, before the first underscore. Use it with `token_suffix` to identify a token. Only present for tokens created or rolled after this field was added.
    - example: `"cfat"`
  - `token_suffix` (`user-api-tokens-update-token.response.200.result.token_suffix`; string, optional) — The last 4 characters of the token value. Use it with `token_prefix` to identify a token. It is not unique. Only present for tokens created or rolled after this field was added.
    - maxLength: `4` · minLength: `4` · example: `"a1b2"`

### 4XX

Update Token response failure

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

- `errors` (`user-api-tokens-update-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-api-tokens-update-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-api-tokens-update-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-api-tokens-update-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/tokens/methods/update/index.md
