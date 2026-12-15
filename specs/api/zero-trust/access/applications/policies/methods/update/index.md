---
title: "Update an Access application policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an Access application policy

> **Deprecated.**

Path: API Reference › Zero Trust › Access › Applications › Policies

`PUT /{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/policies/{policy_id}`

Updates an Access policy specific to an application. To update a reusable policy, use the /account or zones/{account or zone_id}/policies/{uid} endpoint.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-policies-update-an-access-policy.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `app_id` (`access-policies-update-an-access-policy.path.app_id`; string, required) — The application ID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `policy_id` (`access-policies-update-an-access-policy.path.policy_id`; string, required) — The policy ID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-policies-update-an-access-policy.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Every option has:

- `decision` (`<option>.decision`; string, required) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
  - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
- `include` (`<option>.include`; access\_include-2 (array), required) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
  - default: `[]`
  - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
- `name` (`<option>.name`; string, required) — The name of the Access policy.
  - example: `"Allow devs"`
- `exclude` (`<option>.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
  - default: `[]`
  - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
- `policy_resolution_account_id` (`<option>.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
- `require` (`<option>.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
  - default: `[]`
  - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`

Any of the following, each adding:

- `access_app_policy_request`
  - `precedence` (`access_app_policy_request.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
  - `approval_groups` (`access_app_policy_request.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
    - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
    - `approvals_needed` (`access_app_policy_request.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
      - minimum: `0` · example: `1`
    - `email_addresses` (`access_app_policy_request.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
      - example: `["test@cloudflare.com","test2@cloudflare.com"]`
    - `email_list_uuid` (`access_app_policy_request.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
  - `approval_required` (`access_app_policy_request.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
    - example: `true`
  - `connection_rules` (`access_app_policy_request.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
    - `rdp` (`access_app_policy_request.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
      - `allowed_clipboard_local_to_remote_formats` (`access_app_policy_request.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
        - one of `"text"`, `"file"` · example: `["text","file"]`
      - `allowed_clipboard_remote_to_local_formats` (`access_app_policy_request.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
        - one of `"text"`, `"file"` · example: `["text","file"]`
  - `isolation_required` (`access_app_policy_request.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
    - example: `false`
  - `mfa_config` (`access_app_policy_request.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
    - `allowed_authenticators` (`access_app_policy_request.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
      - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
    - `mfa_disabled` (`access_app_policy_request.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
      - example: `false`
    - `session_duration` (`access_app_policy_request.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
      - example: `"24h"`
  - `purpose_justification_prompt` (`access_app_policy_request.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
    - example: `"Please enter a justification for entering this protected domain."`
  - `purpose_justification_required` (`access_app_policy_request.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
    - example: `true`
  - `session_duration` (`access_app_policy_request.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
    - example: `"24h"`
- `access_infra_policy_req`
  - `connection_rules` (`access_infra_policy_req.connection_rules`; object, optional) — The rules that define how users may connect to the targets secured by your application.
    - `ssh` (`access_infra_policy_req.connection_rules.ssh`; object, optional) — The SSH-specific rules that define how users may connect to the targets secured by your application.
      - `usernames` (`access_infra_policy_req.connection_rules.ssh.usernames`; array of string, required) — Contains the Unix usernames that may be used when connecting over SSH.
        - example: `["root","ubuntu"]`
      - `allow_email_alias` (`access_infra_policy_req.connection_rules.ssh.allow_email_alias`; boolean, optional) — Enables using Identity Provider email alias as SSH username.
      - `capabilities` (`access_infra_policy_req.connection_rules.ssh.capabilities`; object, optional, nullable) — Sets the SSH actions the policy allows. Omit this field to allow shell, exec and SFTP. Actions you leave out of the object default to false. Set at least one to true. An update that omits this field resets the policy to shell, exec and SFTP.
        - example: `{"exec":true,"local_port_forwarding":false,"sftp":false,"shell":true}`
        - `exec` (`access_infra_policy_req.connection_rules.ssh.capabilities.exec`; boolean, optional) — Allows remote command execution, including rsync and legacy scp.
        - `local_port_forwarding` (`access_infra_policy_req.connection_rules.ssh.capabilities.local_port_forwarding`; boolean, optional) — Allows local and dynamic port forwarding (`ssh -L` and `ssh -D`). The target opens the forwarded connections, subject to its sshd settings.
        - `sftp` (`access_infra_policy_req.connection_rules.ssh.capabilities.sftp`; boolean, optional) — Allows SFTP. On OpenSSH 9.0 and later, scp uses SFTP unless you pass `-O`.
        - `shell` (`access_infra_policy_req.connection_rules.ssh.capabilities.shell`; boolean, optional) — Allows an interactive shell.
  - `mfa_config` (`access_infra_policy_req.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings for infrastructure applications.
    - `allowed_authenticators` (`access_infra_policy_req.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with. For infrastructure applications, supported values are `piv_key` and `ssh_fido2_key`.
      - one of `"piv_key"`, `"ssh_fido2_key"` · example: `["piv_key","ssh_fido2_key"]`
    - `mfa_disabled` (`access_infra_policy_req.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
      - example: `false`
    - `session_duration` (`access_infra_policy_req.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples: `5m` or `24h`.
      - example: `"24h"`

## Example requests

### Update a policy requiring a FIDO2 key

```json
{
  "decision": "allow",
  "include": [
    {
      "everyone": {}
    }
  ],
  "mfa_config": {
    "allowed_authenticators": [
      "ssh_fido2_key"
    ]
  },
  "name": "Allow SSH users with a FIDO2 key"
}
```

### Update a policy allowing a PIV key or FIDO2 key

```json
{
  "decision": "allow",
  "include": [
    {
      "everyone": {}
    }
  ],
  "mfa_config": {
    "allowed_authenticators": [
      "piv_key",
      "ssh_fido2_key"
    ]
  },
  "name": "Allow SSH users with a PIV key or FIDO2 key"
}
```

### Update a policy requiring a PIV key

```json
{
  "decision": "allow",
  "include": [
    {
      "everyone": {}
    }
  ],
  "mfa_config": {
    "allowed_authenticators": [
      "piv_key"
    ]
  },
  "name": "Allow SSH users with a PIV key"
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/$APP_ID/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"decision":"allow","include":[{"everyone":{}}],"mfa_config":{"allowed_authenticators":["ssh_fido2_key"]},"name":"Allow SSH users with a FIDO2 key"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.zeroTrust.access.applications.policies.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    app_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
    account_id: 'account_id',
    mfa_config: { allowed_authenticators: ['ssh_fido2_key'] },
  },
);

console.log(policy);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.zero_trust.access.applications.policies.update(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    app_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="account_id",
    mfa_config={
        "allowed_authenticators": ["ssh_fido2_key"]
    },
)
print(policy)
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
  policy, err := client.ZeroTrust.Access.Applications.Policies.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessApplicationPolicyUpdateParams{
      Body: zero_trust.AccessApplicationPolicyUpdateParamsBodyAccessAppPolicyRequest{

      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy)
}

```

## Responses

### 200

Update an Access application policy response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
    "created_at": "2014-01-01T05:20:00.12345Z",
    "decision": "allow",
    "exclude": [],
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "include": [],
    "name": "Allow devs",
    "policy_resolution_account_id": "string",
    "require": [],
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "precedence": 0
  }
}
```

- `errors` (`access-policies-update-an-access-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-update-an-access-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-update-an-access-policy.response.200.errors.message`; string, required)
  - `documentation_url` (`access-policies-update-an-access-policy.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-policies-update-an-access-policy.response.200.errors.source`; object, optional)
    - `pointer` (`access-policies-update-an-access-policy.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-policies-update-an-access-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-update-an-access-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-update-an-access-policy.response.200.messages.message`; string, required)
  - `documentation_url` (`access-policies-update-an-access-policy.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-policies-update-an-access-policy.response.200.messages.source`; object, optional)
    - `pointer` (`access-policies-update-an-access-policy.response.200.messages.source.pointer`; string, optional)
- `success` (`access-policies-update-an-access-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policies-update-an-access-policy.response.200.result`; access\_app\_policy\_result, optional)
  - every option has:
    - `created_at` (`<option>.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `decision` (`<option>.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
      - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
    - `exclude` (`<option>.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
      - default: `[]`
      - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
    - `id` (`<option>.id`; string, optional) — The UUID of the policy
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `include` (`<option>.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
      - default: `[]`
      - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
    - `name` (`<option>.name`; string, optional) — The name of the Access policy.
      - example: `"Allow devs"`
    - `policy_resolution_account_id` (`<option>.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
    - `require` (`<option>.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
      - default: `[]`
      - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
    - `updated_at` (`<option>.updated_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - any of the following, each adding:
    - `access_app_policy_response`
      - `approval_groups` (`access_app_policy_response.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
        - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
        - `approvals_needed` (`access_app_policy_response.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
          - minimum: `0` · example: `1`
        - `email_addresses` (`access_app_policy_response.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
          - example: `["test@cloudflare.com","test2@cloudflare.com"]`
        - `email_list_uuid` (`access_app_policy_response.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
      - `approval_required` (`access_app_policy_response.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
        - example: `true`
      - `connection_rules` (`access_app_policy_response.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
        - `rdp` (`access_app_policy_response.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
          - `allowed_clipboard_local_to_remote_formats` (`access_app_policy_response.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
            - one of `"text"`, `"file"` · example: `["text","file"]`
          - `allowed_clipboard_remote_to_local_formats` (`access_app_policy_response.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
            - one of `"text"`, `"file"` · example: `["text","file"]`
      - `isolation_required` (`access_app_policy_response.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
        - example: `false`
      - `mfa_config` (`access_app_policy_response.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
        - `allowed_authenticators` (`access_app_policy_response.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
          - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
        - `mfa_disabled` (`access_app_policy_response.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access_app_policy_response.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
          - example: `"24h"`
      - `purpose_justification_prompt` (`access_app_policy_response.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
        - example: `"Please enter a justification for entering this protected domain."`
      - `purpose_justification_required` (`access_app_policy_response.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
        - example: `true`
      - `session_duration` (`access_app_policy_response.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - example: `"24h"`
      - `account_id` (`access_app_policy_response.account_id`; string, optional) — Identifier.
        - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `precedence` (`access_app_policy_response.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `access_infra_policy_resp`
      - `connection_rules` (`access_infra_policy_resp.connection_rules`; object, optional) — The rules that define how users may connect to the targets secured by your application.
        - `ssh` (`access_infra_policy_resp.connection_rules.ssh`; object, optional) — The SSH-specific rules that define how users may connect to the targets secured by your application.
          - `usernames` (`access_infra_policy_resp.connection_rules.ssh.usernames`; array of string, required) — Contains the Unix usernames that may be used when connecting over SSH.
            - example: `["root","ubuntu"]`
          - `allow_email_alias` (`access_infra_policy_resp.connection_rules.ssh.allow_email_alias`; boolean, optional) — Enables using Identity Provider email alias as SSH username.
          - `capabilities` (`access_infra_policy_resp.connection_rules.ssh.capabilities`; object, optional, nullable) — Sets the SSH actions the policy allows. Omit this field to allow shell, exec and SFTP. Actions you leave out of the object default to false. Set at least one to true. An update that omits this field resets the policy to shell, exec and SFTP.
            - example: `{"exec":true,"local_port_forwarding":false,"sftp":false,"shell":true}`
            - `exec` (`access_infra_policy_resp.connection_rules.ssh.capabilities.exec`; boolean, optional) — Allows remote command execution, including rsync and legacy scp.
            - `local_port_forwarding` (`access_infra_policy_resp.connection_rules.ssh.capabilities.local_port_forwarding`; boolean, optional) — Allows local and dynamic port forwarding (`ssh -L` and `ssh -D`). The target opens the forwarded connections, subject to its sshd settings.
            - `sftp` (`access_infra_policy_resp.connection_rules.ssh.capabilities.sftp`; boolean, optional) — Allows SFTP. On OpenSSH 9.0 and later, scp uses SFTP unless you pass `-O`.
            - `shell` (`access_infra_policy_resp.connection_rules.ssh.capabilities.shell`; boolean, optional) — Allows an interactive shell.
      - `mfa_config` (`access_infra_policy_resp.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings for infrastructure applications.
        - `allowed_authenticators` (`access_infra_policy_resp.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with. For infrastructure applications, supported values are `piv_key` and `ssh_fido2_key`.
          - one of `"piv_key"`, `"ssh_fido2_key"` · example: `["piv_key","ssh_fido2_key"]`
        - `mfa_disabled` (`access_infra_policy_resp.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access_infra_policy_resp.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples: `5m` or `24h`.
          - example: `"24h"`

### 4XX

Update an Access application policy response failure.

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

- `errors` (`access-policies-update-an-access-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policies-update-an-access-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policies-update-an-access-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policies-update-an-access-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/policies/methods/update/index.md
