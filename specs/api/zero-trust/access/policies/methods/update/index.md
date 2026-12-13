---
title: "Update an Access reusable policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an Access reusable policy

Path: API Reference › Zero Trust › Access › Policies

`PUT /accounts/{account_id}/access/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/policies/{policy_id}`

Updates a Access reusable policy.

Accepted token permissions (at least one required): `Access: Policies Write`, `Zero Trust Write`, `Access: Apps and Policies Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-policies-update-an-access-reusable-policy.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`access-policies-update-an-access-reusable-policy.path.policy_id`; string, required) — The UUID of the policy
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `decision` (`access-policies-update-an-access-reusable-policy.decision`; string, required) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
  - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
- `include` (`access-policies-update-an-access-reusable-policy.include`; access\_include-2 (array), required) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
  - default: `[]`
  - one of the following:
    - `access_access_group_rule`
      - `group` (`access_access_group_rule.group`; object, required)
        - `id` (`access_access_group_rule.group.id`; string, required) — The ID of a previously created Access group.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_any_valid_service_token_rule`
      - `any_valid_service_token` (`access_any_valid_service_token_rule.any_valid_service_token`; object, required) — An empty object which matches on all service tokens.
        - example: `{}`
    - `access_auth_context_rule`
      - `auth_context` (`access_auth_context_rule.auth_context`; object, required)
        - `ac_id` (`access_auth_context_rule.auth_context.ac_id`; string, required) — The ACID of an Authentication context.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `id` (`access_auth_context_rule.auth_context.id`; string, required) — The ID of an Authentication context.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `identity_provider_id` (`access_auth_context_rule.auth_context.identity_provider_id`; string, required) — The ID of your Azure identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_authentication_method_rule`
      - `auth_method` (`access_authentication_method_rule.auth_method`; object, required)
        - `auth_method` (`access_authentication_method_rule.auth_method.auth_method`; string, required) — The type of authentication method https://datatracker.ietf.org/doc/html/rfc8176#section-2.
          - example: `"mfa"`
    - `access_azure_group_rule`
      - `azureAD` (`access_azure_group_rule.azureAD`; object, required)
        - `id` (`access_azure_group_rule.azureAD.id`; string, required) — The ID of an Azure group.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `identity_provider_id` (`access_azure_group_rule.azureAD.identity_provider_id`; string, required) — The ID of your Azure identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_certificate_rule`
      - `certificate` (`access_certificate_rule.certificate`; object, required)
        - example: `{}`
    - `access_common_name_rule`
      - `common_name` (`access_common_name_rule.common_name`; object, required)
        - `common_name` (`access_common_name_rule.common_name.common_name`; string, required) — The common name to match.
          - example: `"james@example.com"`
    - `access_country_rule`
      - `geo` (`access_country_rule.geo`; object, required)
        - `country_code` (`access_country_rule.geo.country_code`; string, required) — The country code that should be matched.
          - example: `"US"`
    - `access_device_posture_rule`
      - `device_posture` (`access_device_posture_rule.device_posture`; object, required)
        - `integration_uid` (`access_device_posture_rule.device_posture.integration_uid`; string, required) — The ID of a device posture integration.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `account_id` (`access_device_posture_rule.device_posture.account_id`; string, optional) — The ID of the account that owns the device posture integration.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `access_domain_rule`
      - `email_domain` (`access_domain_rule.email_domain`; object, required)
        - `domain` (`access_domain_rule.email_domain.domain`; string, required) — The email domain to match.
          - example: `"example.com"`
    - `access_email_list_rule`
      - `email_list` (`access_email_list_rule.email_list`; object, required)
        - `id` (`access_email_list_rule.email_list.id`; string, required) — The ID of a previously created email list.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_email_rule`
      - `email` (`access_email_rule.email`; object, required)
        - `email` (`access_email_rule.email.email`; string, required) — The email of the user.
          - format: `email` · example: `"test@example.com"`
    - `access_everyone_rule`
      - `everyone` (`access_everyone_rule.everyone`; object, required) — An empty object which matches on all users.
        - example: `{}`
    - `access_external_evaluation_rule`
      - `external_evaluation` (`access_external_evaluation_rule.external_evaluation`; object, required)
        - `evaluate_url` (`access_external_evaluation_rule.external_evaluation.evaluate_url`; string, required) — The API endpoint containing your business logic.
          - example: `"https://eval.example.com"`
        - `keys_url` (`access_external_evaluation_rule.external_evaluation.keys_url`; string, required) — The API endpoint containing the key that Access uses to verify that the response came from your API.
          - example: `"https://eval.example.com/keys"`
    - `access_github_organization_rule`
      - `github-organization` (`access_github_organization_rule.github-organization`; object, required)
        - `identity_provider_id` (`access_github_organization_rule.github-organization.identity_provider_id`; string, required) — The ID of your Github identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `name` (`access_github_organization_rule.github-organization.name`; string, required) — The name of the organization.
          - example: `"cloudflare"`
        - `team` (`access_github_organization_rule.github-organization.team`; string, optional) — The name of the team
          - example: `"api-team"`
    - `access_gsuite_group_rule`
      - `gsuite` (`access_gsuite_group_rule.gsuite`; object, required)
        - `email` (`access_gsuite_group_rule.gsuite.email`; string, required) — The email of the Google Workspace group.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_gsuite_group_rule.gsuite.identity_provider_id`; string, required) — The ID of your Google Workspace identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_login_method_rule`
      - `login_method` (`access_login_method_rule.login_method`; object, required)
        - `id` (`access_login_method_rule.login_method.id`; string, required) — The ID of an identity provider.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_ip_list_rule`
      - `ip_list` (`access_ip_list_rule.ip_list`; object, required)
        - `id` (`access_ip_list_rule.ip_list.id`; string, required) — The ID of a previously created IP list.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_ip_rule`
      - `ip` (`access_ip_rule.ip`; object, required)
        - `ip` (`access_ip_rule.ip.ip`; string, required) — An IPv4 or IPv6 CIDR block.
          - example: `"2400:cb00:21:10a::/64"`
    - `access_okta_group_rule`
      - `okta` (`access_okta_group_rule.okta`; object, required)
        - `identity_provider_id` (`access_okta_group_rule.okta.identity_provider_id`; string, required) — The ID of your Okta identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `name` (`access_okta_group_rule.okta.name`; string, required) — The name of the Okta group.
          - example: `"devs"`
    - `access_saml_group_rule`
      - `saml` (`access_saml_group_rule.saml`; object, required)
        - `attribute_name` (`access_saml_group_rule.saml.attribute_name`; string, required) — The name of the SAML attribute.
          - example: `"group"`
        - `attribute_value` (`access_saml_group_rule.saml.attribute_value`; string, required) — The SAML attribute value to look for.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_saml_group_rule.saml.identity_provider_id`; string, required) — The ID of your SAML identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_oidc_claim_rule`
      - `oidc` (`access_oidc_claim_rule.oidc`; object, required)
        - `claim_name` (`access_oidc_claim_rule.oidc.claim_name`; string, required) — The name of the OIDC claim.
          - example: `"group"`
        - `claim_value` (`access_oidc_claim_rule.oidc.claim_value`; string, required) — The OIDC claim value to look for.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_oidc_claim_rule.oidc.identity_provider_id`; string, required) — The ID of your OIDC identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_service_token_rule`
      - `service_token` (`access_service_token_rule.service_token`; object, required)
        - `token_id` (`access_service_token_rule.service_token.token_id`; string, required) — The ID of a Service Token.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_service_token_tag_rule`
      - `service_token_tag` (`access_service_token_tag_rule.service_token_tag`; object, required)
        - `key` (`access_service_token_tag_rule.service_token_tag.key`; string, required) — The tag key to match. Keys are case-sensitive and may contain Unicode letters and digits, underscores, periods, and hyphens.
          - maxLength: `256` · minLength: `1` · example: `"environment"`
        - `value` (`access_service_token_tag_rule.service_token_tag.value`; string, required) — The tag value to match. Values are case-sensitive, preserve whitespace, and must not contain NUL characters.
          - maxLength: `256` · minLength: `1` · example: `"production"`
    - `access_linked_app_token_rule`
      - `linked_app_token` (`access_linked_app_token_rule.linked_app_token`; object, required)
        - `app_uid` (`access_linked_app_token_rule.linked_app_token.app_uid`; string, required) — The ID of an Access OIDC SaaS application
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_user_risk_score_rule`
      - `user_risk_score` (`access_user_risk_score_rule.user_risk_score`; object, required)
        - `user_risk_score` (`access_user_risk_score_rule.user_risk_score.user_risk_score`; array of string, required) — A list of risk score levels to match. Values can be low, medium, high, or unscored.
          - one of `"low"`, `"medium"`, `"high"`, `"unscored"` · example: `["low","medium"]`
    - `access_cloudflare_account_member_rule`
      - `cloudflare_account_member` (`access_cloudflare_account_member_rule.cloudflare_account_member`; object, required)
        - `account_id` (`access_cloudflare_account_member_rule.cloudflare_account_member.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `name` (`access-policies-update-an-access-reusable-policy.name`; string, required) — The name of the Access policy.
  - example: `"Allow devs"`
- `exclude` (`access-policies-update-an-access-reusable-policy.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
  - default: `[]`
  - one of the following:
    - `access_access_group_rule`
      - `group` (`access_access_group_rule.group`; object, required)
        - `id` (`access_access_group_rule.group.id`; string, required) — The ID of a previously created Access group.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_any_valid_service_token_rule`
      - `any_valid_service_token` (`access_any_valid_service_token_rule.any_valid_service_token`; object, required) — An empty object which matches on all service tokens.
        - example: `{}`
    - `access_auth_context_rule`
      - `auth_context` (`access_auth_context_rule.auth_context`; object, required)
        - `ac_id` (`access_auth_context_rule.auth_context.ac_id`; string, required) — The ACID of an Authentication context.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `id` (`access_auth_context_rule.auth_context.id`; string, required) — The ID of an Authentication context.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `identity_provider_id` (`access_auth_context_rule.auth_context.identity_provider_id`; string, required) — The ID of your Azure identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_authentication_method_rule`
      - `auth_method` (`access_authentication_method_rule.auth_method`; object, required)
        - `auth_method` (`access_authentication_method_rule.auth_method.auth_method`; string, required) — The type of authentication method https://datatracker.ietf.org/doc/html/rfc8176#section-2.
          - example: `"mfa"`
    - `access_azure_group_rule`
      - `azureAD` (`access_azure_group_rule.azureAD`; object, required)
        - `id` (`access_azure_group_rule.azureAD.id`; string, required) — The ID of an Azure group.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `identity_provider_id` (`access_azure_group_rule.azureAD.identity_provider_id`; string, required) — The ID of your Azure identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_certificate_rule`
      - `certificate` (`access_certificate_rule.certificate`; object, required)
        - example: `{}`
    - `access_common_name_rule`
      - `common_name` (`access_common_name_rule.common_name`; object, required)
        - `common_name` (`access_common_name_rule.common_name.common_name`; string, required) — The common name to match.
          - example: `"james@example.com"`
    - `access_country_rule`
      - `geo` (`access_country_rule.geo`; object, required)
        - `country_code` (`access_country_rule.geo.country_code`; string, required) — The country code that should be matched.
          - example: `"US"`
    - `access_device_posture_rule`
      - `device_posture` (`access_device_posture_rule.device_posture`; object, required)
        - `integration_uid` (`access_device_posture_rule.device_posture.integration_uid`; string, required) — The ID of a device posture integration.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `account_id` (`access_device_posture_rule.device_posture.account_id`; string, optional) — The ID of the account that owns the device posture integration.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `access_domain_rule`
      - `email_domain` (`access_domain_rule.email_domain`; object, required)
        - `domain` (`access_domain_rule.email_domain.domain`; string, required) — The email domain to match.
          - example: `"example.com"`
    - `access_email_list_rule`
      - `email_list` (`access_email_list_rule.email_list`; object, required)
        - `id` (`access_email_list_rule.email_list.id`; string, required) — The ID of a previously created email list.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_email_rule`
      - `email` (`access_email_rule.email`; object, required)
        - `email` (`access_email_rule.email.email`; string, required) — The email of the user.
          - format: `email` · example: `"test@example.com"`
    - `access_everyone_rule`
      - `everyone` (`access_everyone_rule.everyone`; object, required) — An empty object which matches on all users.
        - example: `{}`
    - `access_external_evaluation_rule`
      - `external_evaluation` (`access_external_evaluation_rule.external_evaluation`; object, required)
        - `evaluate_url` (`access_external_evaluation_rule.external_evaluation.evaluate_url`; string, required) — The API endpoint containing your business logic.
          - example: `"https://eval.example.com"`
        - `keys_url` (`access_external_evaluation_rule.external_evaluation.keys_url`; string, required) — The API endpoint containing the key that Access uses to verify that the response came from your API.
          - example: `"https://eval.example.com/keys"`
    - `access_github_organization_rule`
      - `github-organization` (`access_github_organization_rule.github-organization`; object, required)
        - `identity_provider_id` (`access_github_organization_rule.github-organization.identity_provider_id`; string, required) — The ID of your Github identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `name` (`access_github_organization_rule.github-organization.name`; string, required) — The name of the organization.
          - example: `"cloudflare"`
        - `team` (`access_github_organization_rule.github-organization.team`; string, optional) — The name of the team
          - example: `"api-team"`
    - `access_gsuite_group_rule`
      - `gsuite` (`access_gsuite_group_rule.gsuite`; object, required)
        - `email` (`access_gsuite_group_rule.gsuite.email`; string, required) — The email of the Google Workspace group.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_gsuite_group_rule.gsuite.identity_provider_id`; string, required) — The ID of your Google Workspace identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_login_method_rule`
      - `login_method` (`access_login_method_rule.login_method`; object, required)
        - `id` (`access_login_method_rule.login_method.id`; string, required) — The ID of an identity provider.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_ip_list_rule`
      - `ip_list` (`access_ip_list_rule.ip_list`; object, required)
        - `id` (`access_ip_list_rule.ip_list.id`; string, required) — The ID of a previously created IP list.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_ip_rule`
      - `ip` (`access_ip_rule.ip`; object, required)
        - `ip` (`access_ip_rule.ip.ip`; string, required) — An IPv4 or IPv6 CIDR block.
          - example: `"2400:cb00:21:10a::/64"`
    - `access_okta_group_rule`
      - `okta` (`access_okta_group_rule.okta`; object, required)
        - `identity_provider_id` (`access_okta_group_rule.okta.identity_provider_id`; string, required) — The ID of your Okta identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `name` (`access_okta_group_rule.okta.name`; string, required) — The name of the Okta group.
          - example: `"devs"`
    - `access_saml_group_rule`
      - `saml` (`access_saml_group_rule.saml`; object, required)
        - `attribute_name` (`access_saml_group_rule.saml.attribute_name`; string, required) — The name of the SAML attribute.
          - example: `"group"`
        - `attribute_value` (`access_saml_group_rule.saml.attribute_value`; string, required) — The SAML attribute value to look for.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_saml_group_rule.saml.identity_provider_id`; string, required) — The ID of your SAML identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_oidc_claim_rule`
      - `oidc` (`access_oidc_claim_rule.oidc`; object, required)
        - `claim_name` (`access_oidc_claim_rule.oidc.claim_name`; string, required) — The name of the OIDC claim.
          - example: `"group"`
        - `claim_value` (`access_oidc_claim_rule.oidc.claim_value`; string, required) — The OIDC claim value to look for.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_oidc_claim_rule.oidc.identity_provider_id`; string, required) — The ID of your OIDC identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_service_token_rule`
      - `service_token` (`access_service_token_rule.service_token`; object, required)
        - `token_id` (`access_service_token_rule.service_token.token_id`; string, required) — The ID of a Service Token.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_service_token_tag_rule`
      - `service_token_tag` (`access_service_token_tag_rule.service_token_tag`; object, required)
        - `key` (`access_service_token_tag_rule.service_token_tag.key`; string, required) — The tag key to match. Keys are case-sensitive and may contain Unicode letters and digits, underscores, periods, and hyphens.
          - maxLength: `256` · minLength: `1` · example: `"environment"`
        - `value` (`access_service_token_tag_rule.service_token_tag.value`; string, required) — The tag value to match. Values are case-sensitive, preserve whitespace, and must not contain NUL characters.
          - maxLength: `256` · minLength: `1` · example: `"production"`
    - `access_linked_app_token_rule`
      - `linked_app_token` (`access_linked_app_token_rule.linked_app_token`; object, required)
        - `app_uid` (`access_linked_app_token_rule.linked_app_token.app_uid`; string, required) — The ID of an Access OIDC SaaS application
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_user_risk_score_rule`
      - `user_risk_score` (`access_user_risk_score_rule.user_risk_score`; object, required)
        - `user_risk_score` (`access_user_risk_score_rule.user_risk_score.user_risk_score`; array of string, required) — A list of risk score levels to match. Values can be low, medium, high, or unscored.
          - one of `"low"`, `"medium"`, `"high"`, `"unscored"` · example: `["low","medium"]`
    - `access_cloudflare_account_member_rule`
      - `cloudflare_account_member` (`access_cloudflare_account_member_rule.cloudflare_account_member`; object, required)
        - `account_id` (`access_cloudflare_account_member_rule.cloudflare_account_member.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_resolution_account_id` (`access-policies-update-an-access-reusable-policy.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
- `require` (`access-policies-update-an-access-reusable-policy.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
  - default: `[]`
  - one of the following:
    - `access_access_group_rule`
      - `group` (`access_access_group_rule.group`; object, required)
        - `id` (`access_access_group_rule.group.id`; string, required) — The ID of a previously created Access group.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_any_valid_service_token_rule`
      - `any_valid_service_token` (`access_any_valid_service_token_rule.any_valid_service_token`; object, required) — An empty object which matches on all service tokens.
        - example: `{}`
    - `access_auth_context_rule`
      - `auth_context` (`access_auth_context_rule.auth_context`; object, required)
        - `ac_id` (`access_auth_context_rule.auth_context.ac_id`; string, required) — The ACID of an Authentication context.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `id` (`access_auth_context_rule.auth_context.id`; string, required) — The ID of an Authentication context.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `identity_provider_id` (`access_auth_context_rule.auth_context.identity_provider_id`; string, required) — The ID of your Azure identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_authentication_method_rule`
      - `auth_method` (`access_authentication_method_rule.auth_method`; object, required)
        - `auth_method` (`access_authentication_method_rule.auth_method.auth_method`; string, required) — The type of authentication method https://datatracker.ietf.org/doc/html/rfc8176#section-2.
          - example: `"mfa"`
    - `access_azure_group_rule`
      - `azureAD` (`access_azure_group_rule.azureAD`; object, required)
        - `id` (`access_azure_group_rule.azureAD.id`; string, required) — The ID of an Azure group.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `identity_provider_id` (`access_azure_group_rule.azureAD.identity_provider_id`; string, required) — The ID of your Azure identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_certificate_rule`
      - `certificate` (`access_certificate_rule.certificate`; object, required)
        - example: `{}`
    - `access_common_name_rule`
      - `common_name` (`access_common_name_rule.common_name`; object, required)
        - `common_name` (`access_common_name_rule.common_name.common_name`; string, required) — The common name to match.
          - example: `"james@example.com"`
    - `access_country_rule`
      - `geo` (`access_country_rule.geo`; object, required)
        - `country_code` (`access_country_rule.geo.country_code`; string, required) — The country code that should be matched.
          - example: `"US"`
    - `access_device_posture_rule`
      - `device_posture` (`access_device_posture_rule.device_posture`; object, required)
        - `integration_uid` (`access_device_posture_rule.device_posture.integration_uid`; string, required) — The ID of a device posture integration.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
        - `account_id` (`access_device_posture_rule.device_posture.account_id`; string, optional) — The ID of the account that owns the device posture integration.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `access_domain_rule`
      - `email_domain` (`access_domain_rule.email_domain`; object, required)
        - `domain` (`access_domain_rule.email_domain.domain`; string, required) — The email domain to match.
          - example: `"example.com"`
    - `access_email_list_rule`
      - `email_list` (`access_email_list_rule.email_list`; object, required)
        - `id` (`access_email_list_rule.email_list.id`; string, required) — The ID of a previously created email list.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_email_rule`
      - `email` (`access_email_rule.email`; object, required)
        - `email` (`access_email_rule.email.email`; string, required) — The email of the user.
          - format: `email` · example: `"test@example.com"`
    - `access_everyone_rule`
      - `everyone` (`access_everyone_rule.everyone`; object, required) — An empty object which matches on all users.
        - example: `{}`
    - `access_external_evaluation_rule`
      - `external_evaluation` (`access_external_evaluation_rule.external_evaluation`; object, required)
        - `evaluate_url` (`access_external_evaluation_rule.external_evaluation.evaluate_url`; string, required) — The API endpoint containing your business logic.
          - example: `"https://eval.example.com"`
        - `keys_url` (`access_external_evaluation_rule.external_evaluation.keys_url`; string, required) — The API endpoint containing the key that Access uses to verify that the response came from your API.
          - example: `"https://eval.example.com/keys"`
    - `access_github_organization_rule`
      - `github-organization` (`access_github_organization_rule.github-organization`; object, required)
        - `identity_provider_id` (`access_github_organization_rule.github-organization.identity_provider_id`; string, required) — The ID of your Github identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `name` (`access_github_organization_rule.github-organization.name`; string, required) — The name of the organization.
          - example: `"cloudflare"`
        - `team` (`access_github_organization_rule.github-organization.team`; string, optional) — The name of the team
          - example: `"api-team"`
    - `access_gsuite_group_rule`
      - `gsuite` (`access_gsuite_group_rule.gsuite`; object, required)
        - `email` (`access_gsuite_group_rule.gsuite.email`; string, required) — The email of the Google Workspace group.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_gsuite_group_rule.gsuite.identity_provider_id`; string, required) — The ID of your Google Workspace identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_login_method_rule`
      - `login_method` (`access_login_method_rule.login_method`; object, required)
        - `id` (`access_login_method_rule.login_method.id`; string, required) — The ID of an identity provider.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_ip_list_rule`
      - `ip_list` (`access_ip_list_rule.ip_list`; object, required)
        - `id` (`access_ip_list_rule.ip_list.id`; string, required) — The ID of a previously created IP list.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_ip_rule`
      - `ip` (`access_ip_rule.ip`; object, required)
        - `ip` (`access_ip_rule.ip.ip`; string, required) — An IPv4 or IPv6 CIDR block.
          - example: `"2400:cb00:21:10a::/64"`
    - `access_okta_group_rule`
      - `okta` (`access_okta_group_rule.okta`; object, required)
        - `identity_provider_id` (`access_okta_group_rule.okta.identity_provider_id`; string, required) — The ID of your Okta identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
        - `name` (`access_okta_group_rule.okta.name`; string, required) — The name of the Okta group.
          - example: `"devs"`
    - `access_saml_group_rule`
      - `saml` (`access_saml_group_rule.saml`; object, required)
        - `attribute_name` (`access_saml_group_rule.saml.attribute_name`; string, required) — The name of the SAML attribute.
          - example: `"group"`
        - `attribute_value` (`access_saml_group_rule.saml.attribute_value`; string, required) — The SAML attribute value to look for.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_saml_group_rule.saml.identity_provider_id`; string, required) — The ID of your SAML identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_oidc_claim_rule`
      - `oidc` (`access_oidc_claim_rule.oidc`; object, required)
        - `claim_name` (`access_oidc_claim_rule.oidc.claim_name`; string, required) — The name of the OIDC claim.
          - example: `"group"`
        - `claim_value` (`access_oidc_claim_rule.oidc.claim_value`; string, required) — The OIDC claim value to look for.
          - example: `"devs@cloudflare.com"`
        - `identity_provider_id` (`access_oidc_claim_rule.oidc.identity_provider_id`; string, required) — The ID of your OIDC identity provider.
          - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
    - `access_service_token_rule`
      - `service_token` (`access_service_token_rule.service_token`; object, required)
        - `token_id` (`access_service_token_rule.service_token.token_id`; string, required) — The ID of a Service Token.
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_service_token_tag_rule`
      - `service_token_tag` (`access_service_token_tag_rule.service_token_tag`; object, required)
        - `key` (`access_service_token_tag_rule.service_token_tag.key`; string, required) — The tag key to match. Keys are case-sensitive and may contain Unicode letters and digits, underscores, periods, and hyphens.
          - maxLength: `256` · minLength: `1` · example: `"environment"`
        - `value` (`access_service_token_tag_rule.service_token_tag.value`; string, required) — The tag value to match. Values are case-sensitive, preserve whitespace, and must not contain NUL characters.
          - maxLength: `256` · minLength: `1` · example: `"production"`
    - `access_linked_app_token_rule`
      - `linked_app_token` (`access_linked_app_token_rule.linked_app_token`; object, required)
        - `app_uid` (`access_linked_app_token_rule.linked_app_token.app_uid`; string, required) — The ID of an Access OIDC SaaS application
          - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
    - `access_user_risk_score_rule`
      - `user_risk_score` (`access_user_risk_score_rule.user_risk_score`; object, required)
        - `user_risk_score` (`access_user_risk_score_rule.user_risk_score.user_risk_score`; array of string, required) — A list of risk score levels to match. Values can be low, medium, high, or unscored.
          - one of `"low"`, `"medium"`, `"high"`, `"unscored"` · example: `["low","medium"]`
    - `access_cloudflare_account_member_rule`
      - `cloudflare_account_member` (`access_cloudflare_account_member_rule.cloudflare_account_member`; object, required)
        - `account_id` (`access_cloudflare_account_member_rule.cloudflare_account_member.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `approval_groups` (`access-policies-update-an-access-reusable-policy.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
  - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
  - `approvals_needed` (`access-policies-update-an-access-reusable-policy.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
    - minimum: `0` · example: `1`
  - `email_addresses` (`access-policies-update-an-access-reusable-policy.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
    - example: `["test@cloudflare.com","test2@cloudflare.com"]`
  - `email_list_uuid` (`access-policies-update-an-access-reusable-policy.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
- `approval_required` (`access-policies-update-an-access-reusable-policy.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
  - example: `true`
- `connection_rules` (`access-policies-update-an-access-reusable-policy.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
  - `rdp` (`access-policies-update-an-access-reusable-policy.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
    - `allowed_clipboard_local_to_remote_formats` (`access-policies-update-an-access-reusable-policy.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
      - one of `"text"`, `"file"` · example: `["text","file"]`
    - `allowed_clipboard_remote_to_local_formats` (`access-policies-update-an-access-reusable-policy.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
      - one of `"text"`, `"file"` · example: `["text","file"]`
- `isolation_required` (`access-policies-update-an-access-reusable-policy.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
  - example: `false`
- `mfa_config` (`access-policies-update-an-access-reusable-policy.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
  - `allowed_authenticators` (`access-policies-update-an-access-reusable-policy.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
    - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
  - `mfa_disabled` (`access-policies-update-an-access-reusable-policy.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
    - example: `false`
  - `session_duration` (`access-policies-update-an-access-reusable-policy.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
    - example: `"24h"`
- `purpose_justification_prompt` (`access-policies-update-an-access-reusable-policy.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
  - example: `"Please enter a justification for entering this protected domain."`
- `purpose_justification_required` (`access-policies-update-an-access-reusable-policy.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
  - example: `true`
- `session_duration` (`access-policies-update-an-access-reusable-policy.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
  - example: `"24h"`

## Example request

```json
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
```

## Code samples

### cf CLI

```cf
cf zero-trust access policies update <policy-id> \
    --decision <decision> \
    --include <include> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"decision":"allow","include":[{"group":{"id":"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"}}],"name":"Allow devs"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.zeroTrust.access.policies.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    decision: 'allow',
    include: [{ certificate: {} }],
    name: 'Allow devs',
  },
);

console.log(policy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.zero_trust.access.policies.update(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    decision="allow",
    include=[{
        "certificate": {}
    }],
    name="Allow devs",
)
print(policy.id)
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
  policy, err := client.ZeroTrust.Access.Policies.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessPolicyUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Decision: cloudflare.F(zero_trust.DecisionAllow),
      Include: cloudflare.F([]zero_trust.AccessRuleUnionParam{zero_trust.CertificateRuleParam{
        Certificate: cloudflare.F(zero_trust.CertificateRuleCertificateParam{

        }),
      }}),
      Name: cloudflare.F("Allow devs"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_policy" "example_zero_trust_access_policy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  decision = "allow"
  include = [{
    certificate = {

    }
  }]
  name = "Allow devs"
  approval_groups = [{
    approvals_needed = 1
    email_addresses = ["test1@cloudflare.com", "test2@cloudflare.com"]
    email_list_uuid = "email_list_uuid"
  }, {
    approvals_needed = 3
    email_addresses = ["test@cloudflare.com", "test2@cloudflare.com"]
    email_list_uuid = "597147a1-976b-4ef2-9af0-81d5d007fc34"
  }]
  approval_required = true
  connection_rules = {
    rdp = {
      allowed_clipboard_local_to_remote_formats = ["text", "file"]
      allowed_clipboard_remote_to_local_formats = ["text", "file"]
    }
  }
  exclude = [{
    certificate = {

    }
  }]
  isolation_required = false
  mfa_config = {
    allowed_authenticators = ["totp", "biometrics", "security_key"]
    mfa_disabled = false
    session_duration = "24h"
  }
  policy_resolution_account_id = "policy_resolution_account_id"
  purpose_justification_prompt = "Please enter a justification for entering this protected domain."
  purpose_justification_required = true
  require = [{
    certificate = {

    }
  }]
  session_duration = "24h"
}

# Import an existing cloudflare_zero_trust_access_policy:
# terraform import cloudflare_zero_trust_access_policy.example '<account_id>/<policy_id>'
```

## Responses

### 200

Update an Access reusable policy response.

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
    "app_count": 2,
    "reusable": true
  }
}
```

- `errors` (`access-policies-update-an-access-reusable-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-update-an-access-reusable-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-update-an-access-reusable-policy.response.200.errors.message`; string, required)
  - `documentation_url` (`access-policies-update-an-access-reusable-policy.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-policies-update-an-access-reusable-policy.response.200.errors.source`; object, optional)
    - `pointer` (`access-policies-update-an-access-reusable-policy.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-policies-update-an-access-reusable-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-update-an-access-reusable-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-update-an-access-reusable-policy.response.200.messages.message`; string, required)
  - `documentation_url` (`access-policies-update-an-access-reusable-policy.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-policies-update-an-access-reusable-policy.response.200.messages.source`; object, optional)
    - `pointer` (`access-policies-update-an-access-reusable-policy.response.200.messages.source.pointer`; string, optional)
- `success` (`access-policies-update-an-access-reusable-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policies-update-an-access-reusable-policy.response.200.result`; object, optional)
  - `created_at` (`access-policies-update-an-access-reusable-policy.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `decision` (`access-policies-update-an-access-reusable-policy.response.200.result.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
    - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
  - `exclude` (`access-policies-update-an-access-reusable-policy.response.200.result.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
    - default: `[]`
    - one of the following:
      - `access_access_group_rule`
        - `group` (`access_access_group_rule.group`; object, required)
          - `id` (`access_access_group_rule.group.id`; string, required) — The ID of a previously created Access group.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_any_valid_service_token_rule`
        - `any_valid_service_token` (`access_any_valid_service_token_rule.any_valid_service_token`; object, required) — An empty object which matches on all service tokens.
          - example: `{}`
      - `access_auth_context_rule`
        - `auth_context` (`access_auth_context_rule.auth_context`; object, required)
          - `ac_id` (`access_auth_context_rule.auth_context.ac_id`; string, required) — The ACID of an Authentication context.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `id` (`access_auth_context_rule.auth_context.id`; string, required) — The ID of an Authentication context.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `identity_provider_id` (`access_auth_context_rule.auth_context.identity_provider_id`; string, required) — The ID of your Azure identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_authentication_method_rule`
        - `auth_method` (`access_authentication_method_rule.auth_method`; object, required)
          - `auth_method` (`access_authentication_method_rule.auth_method.auth_method`; string, required) — The type of authentication method https://datatracker.ietf.org/doc/html/rfc8176#section-2.
            - example: `"mfa"`
      - `access_azure_group_rule`
        - `azureAD` (`access_azure_group_rule.azureAD`; object, required)
          - `id` (`access_azure_group_rule.azureAD.id`; string, required) — The ID of an Azure group.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `identity_provider_id` (`access_azure_group_rule.azureAD.identity_provider_id`; string, required) — The ID of your Azure identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_certificate_rule`
        - `certificate` (`access_certificate_rule.certificate`; object, required)
          - example: `{}`
      - `access_common_name_rule`
        - `common_name` (`access_common_name_rule.common_name`; object, required)
          - `common_name` (`access_common_name_rule.common_name.common_name`; string, required) — The common name to match.
            - example: `"james@example.com"`
      - `access_country_rule`
        - `geo` (`access_country_rule.geo`; object, required)
          - `country_code` (`access_country_rule.geo.country_code`; string, required) — The country code that should be matched.
            - example: `"US"`
      - `access_device_posture_rule`
        - `device_posture` (`access_device_posture_rule.device_posture`; object, required)
          - `integration_uid` (`access_device_posture_rule.device_posture.integration_uid`; string, required) — The ID of a device posture integration.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `account_id` (`access_device_posture_rule.device_posture.account_id`; string, optional) — The ID of the account that owns the device posture integration.
            - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `access_domain_rule`
        - `email_domain` (`access_domain_rule.email_domain`; object, required)
          - `domain` (`access_domain_rule.email_domain.domain`; string, required) — The email domain to match.
            - example: `"example.com"`
      - `access_email_list_rule`
        - `email_list` (`access_email_list_rule.email_list`; object, required)
          - `id` (`access_email_list_rule.email_list.id`; string, required) — The ID of a previously created email list.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_email_rule`
        - `email` (`access_email_rule.email`; object, required)
          - `email` (`access_email_rule.email.email`; string, required) — The email of the user.
            - format: `email` · example: `"test@example.com"`
      - `access_everyone_rule`
        - `everyone` (`access_everyone_rule.everyone`; object, required) — An empty object which matches on all users.
          - example: `{}`
      - `access_external_evaluation_rule`
        - `external_evaluation` (`access_external_evaluation_rule.external_evaluation`; object, required)
          - `evaluate_url` (`access_external_evaluation_rule.external_evaluation.evaluate_url`; string, required) — The API endpoint containing your business logic.
            - example: `"https://eval.example.com"`
          - `keys_url` (`access_external_evaluation_rule.external_evaluation.keys_url`; string, required) — The API endpoint containing the key that Access uses to verify that the response came from your API.
            - example: `"https://eval.example.com/keys"`
      - `access_github_organization_rule`
        - `github-organization` (`access_github_organization_rule.github-organization`; object, required)
          - `identity_provider_id` (`access_github_organization_rule.github-organization.identity_provider_id`; string, required) — The ID of your Github identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `name` (`access_github_organization_rule.github-organization.name`; string, required) — The name of the organization.
            - example: `"cloudflare"`
          - `team` (`access_github_organization_rule.github-organization.team`; string, optional) — The name of the team
            - example: `"api-team"`
      - `access_gsuite_group_rule`
        - `gsuite` (`access_gsuite_group_rule.gsuite`; object, required)
          - `email` (`access_gsuite_group_rule.gsuite.email`; string, required) — The email of the Google Workspace group.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_gsuite_group_rule.gsuite.identity_provider_id`; string, required) — The ID of your Google Workspace identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_login_method_rule`
        - `login_method` (`access_login_method_rule.login_method`; object, required)
          - `id` (`access_login_method_rule.login_method.id`; string, required) — The ID of an identity provider.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_ip_list_rule`
        - `ip_list` (`access_ip_list_rule.ip_list`; object, required)
          - `id` (`access_ip_list_rule.ip_list.id`; string, required) — The ID of a previously created IP list.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_ip_rule`
        - `ip` (`access_ip_rule.ip`; object, required)
          - `ip` (`access_ip_rule.ip.ip`; string, required) — An IPv4 or IPv6 CIDR block.
            - example: `"2400:cb00:21:10a::/64"`
      - `access_okta_group_rule`
        - `okta` (`access_okta_group_rule.okta`; object, required)
          - `identity_provider_id` (`access_okta_group_rule.okta.identity_provider_id`; string, required) — The ID of your Okta identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `name` (`access_okta_group_rule.okta.name`; string, required) — The name of the Okta group.
            - example: `"devs"`
      - `access_saml_group_rule`
        - `saml` (`access_saml_group_rule.saml`; object, required)
          - `attribute_name` (`access_saml_group_rule.saml.attribute_name`; string, required) — The name of the SAML attribute.
            - example: `"group"`
          - `attribute_value` (`access_saml_group_rule.saml.attribute_value`; string, required) — The SAML attribute value to look for.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_saml_group_rule.saml.identity_provider_id`; string, required) — The ID of your SAML identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_oidc_claim_rule`
        - `oidc` (`access_oidc_claim_rule.oidc`; object, required)
          - `claim_name` (`access_oidc_claim_rule.oidc.claim_name`; string, required) — The name of the OIDC claim.
            - example: `"group"`
          - `claim_value` (`access_oidc_claim_rule.oidc.claim_value`; string, required) — The OIDC claim value to look for.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_oidc_claim_rule.oidc.identity_provider_id`; string, required) — The ID of your OIDC identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_service_token_rule`
        - `service_token` (`access_service_token_rule.service_token`; object, required)
          - `token_id` (`access_service_token_rule.service_token.token_id`; string, required) — The ID of a Service Token.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_service_token_tag_rule`
        - `service_token_tag` (`access_service_token_tag_rule.service_token_tag`; object, required)
          - `key` (`access_service_token_tag_rule.service_token_tag.key`; string, required) — The tag key to match. Keys are case-sensitive and may contain Unicode letters and digits, underscores, periods, and hyphens.
            - maxLength: `256` · minLength: `1` · example: `"environment"`
          - `value` (`access_service_token_tag_rule.service_token_tag.value`; string, required) — The tag value to match. Values are case-sensitive, preserve whitespace, and must not contain NUL characters.
            - maxLength: `256` · minLength: `1` · example: `"production"`
      - `access_linked_app_token_rule`
        - `linked_app_token` (`access_linked_app_token_rule.linked_app_token`; object, required)
          - `app_uid` (`access_linked_app_token_rule.linked_app_token.app_uid`; string, required) — The ID of an Access OIDC SaaS application
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_user_risk_score_rule`
        - `user_risk_score` (`access_user_risk_score_rule.user_risk_score`; object, required)
          - `user_risk_score` (`access_user_risk_score_rule.user_risk_score.user_risk_score`; array of string, required) — A list of risk score levels to match. Values can be low, medium, high, or unscored.
            - one of `"low"`, `"medium"`, `"high"`, `"unscored"` · example: `["low","medium"]`
      - `access_cloudflare_account_member_rule`
        - `cloudflare_account_member` (`access_cloudflare_account_member_rule.cloudflare_account_member`; object, required)
          - `account_id` (`access_cloudflare_account_member_rule.cloudflare_account_member.account_id`; string, optional) — Identifier.
            - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `id` (`access-policies-update-an-access-reusable-policy.response.200.result.id`; string, optional) — The UUID of the policy
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `include` (`access-policies-update-an-access-reusable-policy.response.200.result.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
    - default: `[]`
    - one of the following:
      - `access_access_group_rule`
        - `group` (`access_access_group_rule.group`; object, required)
          - `id` (`access_access_group_rule.group.id`; string, required) — The ID of a previously created Access group.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_any_valid_service_token_rule`
        - `any_valid_service_token` (`access_any_valid_service_token_rule.any_valid_service_token`; object, required) — An empty object which matches on all service tokens.
          - example: `{}`
      - `access_auth_context_rule`
        - `auth_context` (`access_auth_context_rule.auth_context`; object, required)
          - `ac_id` (`access_auth_context_rule.auth_context.ac_id`; string, required) — The ACID of an Authentication context.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `id` (`access_auth_context_rule.auth_context.id`; string, required) — The ID of an Authentication context.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `identity_provider_id` (`access_auth_context_rule.auth_context.identity_provider_id`; string, required) — The ID of your Azure identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_authentication_method_rule`
        - `auth_method` (`access_authentication_method_rule.auth_method`; object, required)
          - `auth_method` (`access_authentication_method_rule.auth_method.auth_method`; string, required) — The type of authentication method https://datatracker.ietf.org/doc/html/rfc8176#section-2.
            - example: `"mfa"`
      - `access_azure_group_rule`
        - `azureAD` (`access_azure_group_rule.azureAD`; object, required)
          - `id` (`access_azure_group_rule.azureAD.id`; string, required) — The ID of an Azure group.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `identity_provider_id` (`access_azure_group_rule.azureAD.identity_provider_id`; string, required) — The ID of your Azure identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_certificate_rule`
        - `certificate` (`access_certificate_rule.certificate`; object, required)
          - example: `{}`
      - `access_common_name_rule`
        - `common_name` (`access_common_name_rule.common_name`; object, required)
          - `common_name` (`access_common_name_rule.common_name.common_name`; string, required) — The common name to match.
            - example: `"james@example.com"`
      - `access_country_rule`
        - `geo` (`access_country_rule.geo`; object, required)
          - `country_code` (`access_country_rule.geo.country_code`; string, required) — The country code that should be matched.
            - example: `"US"`
      - `access_device_posture_rule`
        - `device_posture` (`access_device_posture_rule.device_posture`; object, required)
          - `integration_uid` (`access_device_posture_rule.device_posture.integration_uid`; string, required) — The ID of a device posture integration.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `account_id` (`access_device_posture_rule.device_posture.account_id`; string, optional) — The ID of the account that owns the device posture integration.
            - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `access_domain_rule`
        - `email_domain` (`access_domain_rule.email_domain`; object, required)
          - `domain` (`access_domain_rule.email_domain.domain`; string, required) — The email domain to match.
            - example: `"example.com"`
      - `access_email_list_rule`
        - `email_list` (`access_email_list_rule.email_list`; object, required)
          - `id` (`access_email_list_rule.email_list.id`; string, required) — The ID of a previously created email list.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_email_rule`
        - `email` (`access_email_rule.email`; object, required)
          - `email` (`access_email_rule.email.email`; string, required) — The email of the user.
            - format: `email` · example: `"test@example.com"`
      - `access_everyone_rule`
        - `everyone` (`access_everyone_rule.everyone`; object, required) — An empty object which matches on all users.
          - example: `{}`
      - `access_external_evaluation_rule`
        - `external_evaluation` (`access_external_evaluation_rule.external_evaluation`; object, required)
          - `evaluate_url` (`access_external_evaluation_rule.external_evaluation.evaluate_url`; string, required) — The API endpoint containing your business logic.
            - example: `"https://eval.example.com"`
          - `keys_url` (`access_external_evaluation_rule.external_evaluation.keys_url`; string, required) — The API endpoint containing the key that Access uses to verify that the response came from your API.
            - example: `"https://eval.example.com/keys"`
      - `access_github_organization_rule`
        - `github-organization` (`access_github_organization_rule.github-organization`; object, required)
          - `identity_provider_id` (`access_github_organization_rule.github-organization.identity_provider_id`; string, required) — The ID of your Github identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `name` (`access_github_organization_rule.github-organization.name`; string, required) — The name of the organization.
            - example: `"cloudflare"`
          - `team` (`access_github_organization_rule.github-organization.team`; string, optional) — The name of the team
            - example: `"api-team"`
      - `access_gsuite_group_rule`
        - `gsuite` (`access_gsuite_group_rule.gsuite`; object, required)
          - `email` (`access_gsuite_group_rule.gsuite.email`; string, required) — The email of the Google Workspace group.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_gsuite_group_rule.gsuite.identity_provider_id`; string, required) — The ID of your Google Workspace identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_login_method_rule`
        - `login_method` (`access_login_method_rule.login_method`; object, required)
          - `id` (`access_login_method_rule.login_method.id`; string, required) — The ID of an identity provider.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_ip_list_rule`
        - `ip_list` (`access_ip_list_rule.ip_list`; object, required)
          - `id` (`access_ip_list_rule.ip_list.id`; string, required) — The ID of a previously created IP list.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_ip_rule`
        - `ip` (`access_ip_rule.ip`; object, required)
          - `ip` (`access_ip_rule.ip.ip`; string, required) — An IPv4 or IPv6 CIDR block.
            - example: `"2400:cb00:21:10a::/64"`
      - `access_okta_group_rule`
        - `okta` (`access_okta_group_rule.okta`; object, required)
          - `identity_provider_id` (`access_okta_group_rule.okta.identity_provider_id`; string, required) — The ID of your Okta identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `name` (`access_okta_group_rule.okta.name`; string, required) — The name of the Okta group.
            - example: `"devs"`
      - `access_saml_group_rule`
        - `saml` (`access_saml_group_rule.saml`; object, required)
          - `attribute_name` (`access_saml_group_rule.saml.attribute_name`; string, required) — The name of the SAML attribute.
            - example: `"group"`
          - `attribute_value` (`access_saml_group_rule.saml.attribute_value`; string, required) — The SAML attribute value to look for.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_saml_group_rule.saml.identity_provider_id`; string, required) — The ID of your SAML identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_oidc_claim_rule`
        - `oidc` (`access_oidc_claim_rule.oidc`; object, required)
          - `claim_name` (`access_oidc_claim_rule.oidc.claim_name`; string, required) — The name of the OIDC claim.
            - example: `"group"`
          - `claim_value` (`access_oidc_claim_rule.oidc.claim_value`; string, required) — The OIDC claim value to look for.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_oidc_claim_rule.oidc.identity_provider_id`; string, required) — The ID of your OIDC identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_service_token_rule`
        - `service_token` (`access_service_token_rule.service_token`; object, required)
          - `token_id` (`access_service_token_rule.service_token.token_id`; string, required) — The ID of a Service Token.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_service_token_tag_rule`
        - `service_token_tag` (`access_service_token_tag_rule.service_token_tag`; object, required)
          - `key` (`access_service_token_tag_rule.service_token_tag.key`; string, required) — The tag key to match. Keys are case-sensitive and may contain Unicode letters and digits, underscores, periods, and hyphens.
            - maxLength: `256` · minLength: `1` · example: `"environment"`
          - `value` (`access_service_token_tag_rule.service_token_tag.value`; string, required) — The tag value to match. Values are case-sensitive, preserve whitespace, and must not contain NUL characters.
            - maxLength: `256` · minLength: `1` · example: `"production"`
      - `access_linked_app_token_rule`
        - `linked_app_token` (`access_linked_app_token_rule.linked_app_token`; object, required)
          - `app_uid` (`access_linked_app_token_rule.linked_app_token.app_uid`; string, required) — The ID of an Access OIDC SaaS application
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_user_risk_score_rule`
        - `user_risk_score` (`access_user_risk_score_rule.user_risk_score`; object, required)
          - `user_risk_score` (`access_user_risk_score_rule.user_risk_score.user_risk_score`; array of string, required) — A list of risk score levels to match. Values can be low, medium, high, or unscored.
            - one of `"low"`, `"medium"`, `"high"`, `"unscored"` · example: `["low","medium"]`
      - `access_cloudflare_account_member_rule`
        - `cloudflare_account_member` (`access_cloudflare_account_member_rule.cloudflare_account_member`; object, required)
          - `account_id` (`access_cloudflare_account_member_rule.cloudflare_account_member.account_id`; string, optional) — Identifier.
            - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`access-policies-update-an-access-reusable-policy.response.200.result.name`; string, optional) — The name of the Access policy.
    - example: `"Allow devs"`
  - `policy_resolution_account_id` (`access-policies-update-an-access-reusable-policy.response.200.result.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
  - `require` (`access-policies-update-an-access-reusable-policy.response.200.result.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
    - default: `[]`
    - one of the following:
      - `access_access_group_rule`
        - `group` (`access_access_group_rule.group`; object, required)
          - `id` (`access_access_group_rule.group.id`; string, required) — The ID of a previously created Access group.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_any_valid_service_token_rule`
        - `any_valid_service_token` (`access_any_valid_service_token_rule.any_valid_service_token`; object, required) — An empty object which matches on all service tokens.
          - example: `{}`
      - `access_auth_context_rule`
        - `auth_context` (`access_auth_context_rule.auth_context`; object, required)
          - `ac_id` (`access_auth_context_rule.auth_context.ac_id`; string, required) — The ACID of an Authentication context.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `id` (`access_auth_context_rule.auth_context.id`; string, required) — The ID of an Authentication context.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `identity_provider_id` (`access_auth_context_rule.auth_context.identity_provider_id`; string, required) — The ID of your Azure identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_authentication_method_rule`
        - `auth_method` (`access_authentication_method_rule.auth_method`; object, required)
          - `auth_method` (`access_authentication_method_rule.auth_method.auth_method`; string, required) — The type of authentication method https://datatracker.ietf.org/doc/html/rfc8176#section-2.
            - example: `"mfa"`
      - `access_azure_group_rule`
        - `azureAD` (`access_azure_group_rule.azureAD`; object, required)
          - `id` (`access_azure_group_rule.azureAD.id`; string, required) — The ID of an Azure group.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `identity_provider_id` (`access_azure_group_rule.azureAD.identity_provider_id`; string, required) — The ID of your Azure identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_certificate_rule`
        - `certificate` (`access_certificate_rule.certificate`; object, required)
          - example: `{}`
      - `access_common_name_rule`
        - `common_name` (`access_common_name_rule.common_name`; object, required)
          - `common_name` (`access_common_name_rule.common_name.common_name`; string, required) — The common name to match.
            - example: `"james@example.com"`
      - `access_country_rule`
        - `geo` (`access_country_rule.geo`; object, required)
          - `country_code` (`access_country_rule.geo.country_code`; string, required) — The country code that should be matched.
            - example: `"US"`
      - `access_device_posture_rule`
        - `device_posture` (`access_device_posture_rule.device_posture`; object, required)
          - `integration_uid` (`access_device_posture_rule.device_posture.integration_uid`; string, required) — The ID of a device posture integration.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
          - `account_id` (`access_device_posture_rule.device_posture.account_id`; string, optional) — The ID of the account that owns the device posture integration.
            - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `access_domain_rule`
        - `email_domain` (`access_domain_rule.email_domain`; object, required)
          - `domain` (`access_domain_rule.email_domain.domain`; string, required) — The email domain to match.
            - example: `"example.com"`
      - `access_email_list_rule`
        - `email_list` (`access_email_list_rule.email_list`; object, required)
          - `id` (`access_email_list_rule.email_list.id`; string, required) — The ID of a previously created email list.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_email_rule`
        - `email` (`access_email_rule.email`; object, required)
          - `email` (`access_email_rule.email.email`; string, required) — The email of the user.
            - format: `email` · example: `"test@example.com"`
      - `access_everyone_rule`
        - `everyone` (`access_everyone_rule.everyone`; object, required) — An empty object which matches on all users.
          - example: `{}`
      - `access_external_evaluation_rule`
        - `external_evaluation` (`access_external_evaluation_rule.external_evaluation`; object, required)
          - `evaluate_url` (`access_external_evaluation_rule.external_evaluation.evaluate_url`; string, required) — The API endpoint containing your business logic.
            - example: `"https://eval.example.com"`
          - `keys_url` (`access_external_evaluation_rule.external_evaluation.keys_url`; string, required) — The API endpoint containing the key that Access uses to verify that the response came from your API.
            - example: `"https://eval.example.com/keys"`
      - `access_github_organization_rule`
        - `github-organization` (`access_github_organization_rule.github-organization`; object, required)
          - `identity_provider_id` (`access_github_organization_rule.github-organization.identity_provider_id`; string, required) — The ID of your Github identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `name` (`access_github_organization_rule.github-organization.name`; string, required) — The name of the organization.
            - example: `"cloudflare"`
          - `team` (`access_github_organization_rule.github-organization.team`; string, optional) — The name of the team
            - example: `"api-team"`
      - `access_gsuite_group_rule`
        - `gsuite` (`access_gsuite_group_rule.gsuite`; object, required)
          - `email` (`access_gsuite_group_rule.gsuite.email`; string, required) — The email of the Google Workspace group.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_gsuite_group_rule.gsuite.identity_provider_id`; string, required) — The ID of your Google Workspace identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_login_method_rule`
        - `login_method` (`access_login_method_rule.login_method`; object, required)
          - `id` (`access_login_method_rule.login_method.id`; string, required) — The ID of an identity provider.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_ip_list_rule`
        - `ip_list` (`access_ip_list_rule.ip_list`; object, required)
          - `id` (`access_ip_list_rule.ip_list.id`; string, required) — The ID of a previously created IP list.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_ip_rule`
        - `ip` (`access_ip_rule.ip`; object, required)
          - `ip` (`access_ip_rule.ip.ip`; string, required) — An IPv4 or IPv6 CIDR block.
            - example: `"2400:cb00:21:10a::/64"`
      - `access_okta_group_rule`
        - `okta` (`access_okta_group_rule.okta`; object, required)
          - `identity_provider_id` (`access_okta_group_rule.okta.identity_provider_id`; string, required) — The ID of your Okta identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
          - `name` (`access_okta_group_rule.okta.name`; string, required) — The name of the Okta group.
            - example: `"devs"`
      - `access_saml_group_rule`
        - `saml` (`access_saml_group_rule.saml`; object, required)
          - `attribute_name` (`access_saml_group_rule.saml.attribute_name`; string, required) — The name of the SAML attribute.
            - example: `"group"`
          - `attribute_value` (`access_saml_group_rule.saml.attribute_value`; string, required) — The SAML attribute value to look for.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_saml_group_rule.saml.identity_provider_id`; string, required) — The ID of your SAML identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_oidc_claim_rule`
        - `oidc` (`access_oidc_claim_rule.oidc`; object, required)
          - `claim_name` (`access_oidc_claim_rule.oidc.claim_name`; string, required) — The name of the OIDC claim.
            - example: `"group"`
          - `claim_value` (`access_oidc_claim_rule.oidc.claim_value`; string, required) — The OIDC claim value to look for.
            - example: `"devs@cloudflare.com"`
          - `identity_provider_id` (`access_oidc_claim_rule.oidc.identity_provider_id`; string, required) — The ID of your OIDC identity provider.
            - example: `"ea85612a-29c8-46c2-bacb-669d65136971"`
      - `access_service_token_rule`
        - `service_token` (`access_service_token_rule.service_token`; object, required)
          - `token_id` (`access_service_token_rule.service_token.token_id`; string, required) — The ID of a Service Token.
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_service_token_tag_rule`
        - `service_token_tag` (`access_service_token_tag_rule.service_token_tag`; object, required)
          - `key` (`access_service_token_tag_rule.service_token_tag.key`; string, required) — The tag key to match. Keys are case-sensitive and may contain Unicode letters and digits, underscores, periods, and hyphens.
            - maxLength: `256` · minLength: `1` · example: `"environment"`
          - `value` (`access_service_token_tag_rule.service_token_tag.value`; string, required) — The tag value to match. Values are case-sensitive, preserve whitespace, and must not contain NUL characters.
            - maxLength: `256` · minLength: `1` · example: `"production"`
      - `access_linked_app_token_rule`
        - `linked_app_token` (`access_linked_app_token_rule.linked_app_token`; object, required)
          - `app_uid` (`access_linked_app_token_rule.linked_app_token.app_uid`; string, required) — The ID of an Access OIDC SaaS application
            - example: `"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"`
      - `access_user_risk_score_rule`
        - `user_risk_score` (`access_user_risk_score_rule.user_risk_score`; object, required)
          - `user_risk_score` (`access_user_risk_score_rule.user_risk_score.user_risk_score`; array of string, required) — A list of risk score levels to match. Values can be low, medium, high, or unscored.
            - one of `"low"`, `"medium"`, `"high"`, `"unscored"` · example: `["low","medium"]`
      - `access_cloudflare_account_member_rule`
        - `cloudflare_account_member` (`access_cloudflare_account_member_rule.cloudflare_account_member`; object, required)
          - `account_id` (`access_cloudflare_account_member_rule.cloudflare_account_member.account_id`; string, optional) — Identifier.
            - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `updated_at` (`access-policies-update-an-access-reusable-policy.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `approval_groups` (`access-policies-update-an-access-reusable-policy.response.200.result.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
    - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
    - `approvals_needed` (`access-policies-update-an-access-reusable-policy.response.200.result.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
      - minimum: `0` · example: `1`
    - `email_addresses` (`access-policies-update-an-access-reusable-policy.response.200.result.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
      - example: `["test@cloudflare.com","test2@cloudflare.com"]`
    - `email_list_uuid` (`access-policies-update-an-access-reusable-policy.response.200.result.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
  - `approval_required` (`access-policies-update-an-access-reusable-policy.response.200.result.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
    - example: `true`
  - `connection_rules` (`access-policies-update-an-access-reusable-policy.response.200.result.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
    - `rdp` (`access-policies-update-an-access-reusable-policy.response.200.result.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
      - `allowed_clipboard_local_to_remote_formats` (`access-policies-update-an-access-reusable-policy.response.200.result.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
        - one of `"text"`, `"file"` · example: `["text","file"]`
      - `allowed_clipboard_remote_to_local_formats` (`access-policies-update-an-access-reusable-policy.response.200.result.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
        - one of `"text"`, `"file"` · example: `["text","file"]`
  - `isolation_required` (`access-policies-update-an-access-reusable-policy.response.200.result.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
    - example: `false`
  - `mfa_config` (`access-policies-update-an-access-reusable-policy.response.200.result.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
    - `allowed_authenticators` (`access-policies-update-an-access-reusable-policy.response.200.result.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
      - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
    - `mfa_disabled` (`access-policies-update-an-access-reusable-policy.response.200.result.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
      - example: `false`
    - `session_duration` (`access-policies-update-an-access-reusable-policy.response.200.result.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
      - example: `"24h"`
  - `purpose_justification_prompt` (`access-policies-update-an-access-reusable-policy.response.200.result.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
    - example: `"Please enter a justification for entering this protected domain."`
  - `purpose_justification_required` (`access-policies-update-an-access-reusable-policy.response.200.result.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
    - example: `true`
  - `session_duration` (`access-policies-update-an-access-reusable-policy.response.200.result.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
    - example: `"24h"`
  - `account_id` (`access-policies-update-an-access-reusable-policy.response.200.result.account_id`; string, optional) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `app_count` (`access-policies-update-an-access-reusable-policy.response.200.result.app_count`; integer, optional) — Number of access applications currently using this policy.
    - example: `2`
  - `reusable` (`access-policies-update-an-access-reusable-policy.response.200.result.reusable`; boolean, optional)
    - one of `true`

### 4XX

Update an Access reusable policy response failure.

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

- `errors` (`access-policies-update-an-access-reusable-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policies-update-an-access-reusable-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policies-update-an-access-reusable-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policies-update-an-access-reusable-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/policies/methods/update/index.md
