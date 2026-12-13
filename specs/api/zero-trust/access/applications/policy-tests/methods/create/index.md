---
title: "Start Access policy test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Start Access policy test

Path: API Reference › Zero Trust › Access › Applications › Policy Tests

`POST /accounts/{account_id}/access/policy-tests`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/policy-tests`

Starts an Access policy test.

Accepted token permissions (at least one required): `Access: Policy Test Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-policy-tests.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `policies` (`access-policy-tests.policies`; array\<one of\>, optional)
  - one of the following:
    - `access_policy_req`
      - `decision` (`access_policy_req.decision`; string, required) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
        - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
      - `include` (`access_policy_req.include`; access\_include-2 (array), required) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
        - default: `[]`
        - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
      - `name` (`access_policy_req.name`; string, required) — The name of the Access policy.
        - example: `"Allow devs"`
      - `exclude` (`access_policy_req.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
        - default: `[]`
        - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
      - `policy_resolution_account_id` (`access_policy_req.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
      - `require` (`access_policy_req.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
        - default: `[]`
        - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
      - `approval_groups` (`access_policy_req.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
        - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
        - `approvals_needed` (`access_policy_req.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
          - minimum: `0` · example: `1`
        - `email_addresses` (`access_policy_req.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
          - example: `["test@cloudflare.com","test2@cloudflare.com"]`
        - `email_list_uuid` (`access_policy_req.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
      - `approval_required` (`access_policy_req.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
        - example: `true`
      - `connection_rules` (`access_policy_req.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
        - `rdp` (`access_policy_req.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
          - `allowed_clipboard_local_to_remote_formats` (`access_policy_req.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
            - one of `"text"`, `"file"` · example: `["text","file"]`
          - `allowed_clipboard_remote_to_local_formats` (`access_policy_req.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
            - one of `"text"`, `"file"` · example: `["text","file"]`
      - `isolation_required` (`access_policy_req.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
        - example: `false`
      - `mfa_config` (`access_policy_req.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
        - `allowed_authenticators` (`access_policy_req.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
          - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
        - `mfa_disabled` (`access_policy_req.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access_policy_req.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
          - example: `"24h"`
      - `purpose_justification_prompt` (`access_policy_req.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
        - example: `"Please enter a justification for entering this protected domain."`
      - `purpose_justification_required` (`access_policy_req.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
        - example: `true`
      - `session_duration` (`access_policy_req.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - example: `"24h"`
    - `string` — The UUID of the reusable policy you wish to test

## Example request

```json
{
  "policies": [
    {
      "approval_groups": [
        {
          "approvals_needed": 1,
          "email_addresses": [
            "test1@cloudflare.com",
            "test2@cloudflare.com"
          ]
        },
        {
          "approvals_needed": 3,
          "email_list_uuid": "597147a1-976b-4ef2-9af0-81d5d007fc34"
        }
      ],
      "approval_required": true,
      "connection_rules": {
        "rdp": {
          "allowed_clipboard_local_to_remote_formats": [
            "text",
            "file"
          ],
          "allowed_clipboard_remote_to_local_formats": [
            "text",
            "file"
          ]
        }
      },
      "isolation_required": false,
      "mfa_config": {
        "allowed_authenticators": [
          "totp",
          "biometrics",
          "security_key"
        ],
        "mfa_disabled": false,
        "session_duration": "24h"
      },
      "purpose_justification_prompt": "Please enter a justification for entering this protected domain.",
      "purpose_justification_required": true,
      "session_duration": "24h",
      "decision": "allow",
      "exclude": [],
      "include": [],
      "name": "Allow devs",
      "policy_resolution_account_id": "string",
      "require": []
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access applications policy-tests create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/policy-tests \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policyTest = await client.zeroTrust.access.applications.policyTests.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(policyTest.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy_test = client.zero_trust.access.applications.policy_tests.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(policy_test.id)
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
  policyTest, err := client.ZeroTrust.Access.Applications.PolicyTests.New(context.TODO(), zero_trust.AccessApplicationPolicyTestNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policyTest.ID)
}

```

## Responses

### 200

Start Access policy test response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6",
    "status": "success"
  }
}
```

- `errors` (`access-policy-tests.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policy-tests.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policy-tests.response.200.errors.message`; string, required)
  - `documentation_url` (`access-policy-tests.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-policy-tests.response.200.errors.source`; object, optional)
    - `pointer` (`access-policy-tests.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-policy-tests.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policy-tests.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policy-tests.response.200.messages.message`; string, required)
  - `documentation_url` (`access-policy-tests.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-policy-tests.response.200.messages.source`; object, optional)
    - `pointer` (`access-policy-tests.response.200.messages.source.pointer`; string, optional)
- `success` (`access-policy-tests.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policy-tests.response.200.result`; object, optional)
  - `id` (`access-policy-tests.response.200.result.id`; string, optional) — The UUID of the policy test.
    - maxLength: `64` · example: `"f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6"`
  - `status` (`access-policy-tests.response.200.result.status`; string, optional) — The status of the policy test request.
    - one of `"success"` · example: `"success"`

### 400

Start Access policy test response failure.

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

- `errors` (`access-policy-tests.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policy-tests.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policy-tests.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policy-tests.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/policy-tests/methods/create/index.md
