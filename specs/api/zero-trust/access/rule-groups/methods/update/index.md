---
title: "Update an Access group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an Access group

Path: API Reference › Zero Trust › Access › Rule Groups

`PUT /{account_or_zone}/{account_or_zone_id}/access/groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/groups/{group_id}`

Updates a configured Access group.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-groups-update-an-access-group.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `group_id` (`access-groups-update-an-access-group.path.group_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-groups-update-an-access-group.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `include` (`access-groups-update-an-access-group.include`; access\_include (array), required) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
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
- `name` (`access-groups-update-an-access-group.name`; string, required) — The name of the Access group.
  - example: `"Allow devs"`
- `exclude` (`access-groups-update-an-access-group.exclude`; access\_exclude (array), optional) — Rules evaluated with a NOT logical operator. To match a policy, a user cannot meet any of the Exclude rules.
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
- `is_default` (`access-groups-update-an-access-group.is_default`; boolean, optional) — Whether this is the default group
- `require` (`access-groups-update-an-access-group.require`; access\_require (array), optional) — Rules evaluated with an AND logical operator. To match a policy, a user must meet all of the Require rules.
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

## Example request

```json
{
  "exclude": [
    {
      "group": {
        "id": "aa0a4aab-672b-4bdb-bc33-a59f1130a11f"
      }
    }
  ],
  "include": [
    {
      "group": {
        "id": "aa0a4aab-672b-4bdb-bc33-a59f1130a11f"
      }
    }
  ],
  "is_default": true,
  "name": "Allow devs",
  "require": [
    {
      "group": {
        "id": "aa0a4aab-672b-4bdb-bc33-a59f1130a11f"
      }
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access rule-groups update <group-id> \
    --include <include> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"include":[{"group":{"id":"aa0a4aab-672b-4bdb-bc33-a59f1130a11f"}}],"name":"Allow devs"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const group = await client.zeroTrust.access.groups.update('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  include: [{ certificate: {} }],
  name: 'Allow devs',
  account_id: 'account_id',
});

console.log(group.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
group = client.zero_trust.access.groups.update(
    group_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    include=[{
        "certificate": {}
    }],
    name="Allow devs",
    account_id="account_id",
)
print(group.id)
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
  group, err := client.ZeroTrust.Access.Groups.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessGroupUpdateParams{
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
  fmt.Printf("%+v\n", group.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_group" "example_zero_trust_access_group" {
  include = [{
    certificate = {

    }
  }]
  name = "Allow devs"
  zone_id = "zone_id"
  exclude = [{
    certificate = {

    }
  }]
  is_default = true
  require = [{
    certificate = {

    }
  }]
}

# Import an existing cloudflare_zero_trust_access_group:
# terraform import cloudflare_zero_trust_access_group.example '<{accounts|zones}/{account_id|zone_id}>/<group_id>'
```

## Responses

### 200

Update an Access group response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "exclude": [
      {
        "group": {
          "id": "aa0a4aab-672b-4bdb-bc33-a59f1130a11f"
        }
      }
    ],
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "include": [
      {
        "group": {
          "id": "aa0a4aab-672b-4bdb-bc33-a59f1130a11f"
        }
      }
    ],
    "is_default": [
      {
        "group": {
          "id": "aa0a4aab-672b-4bdb-bc33-a59f1130a11f"
        }
      }
    ],
    "name": "Allow devs",
    "require": [
      {
        "group": {
          "id": "aa0a4aab-672b-4bdb-bc33-a59f1130a11f"
        }
      }
    ],
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`access-groups-update-an-access-group.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-groups-update-an-access-group.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-groups-update-an-access-group.response.200.errors.message`; string, required)
  - `documentation_url` (`access-groups-update-an-access-group.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-groups-update-an-access-group.response.200.errors.source`; object, optional)
    - `pointer` (`access-groups-update-an-access-group.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-groups-update-an-access-group.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-groups-update-an-access-group.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-groups-update-an-access-group.response.200.messages.message`; string, required)
  - `documentation_url` (`access-groups-update-an-access-group.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-groups-update-an-access-group.response.200.messages.source`; object, optional)
    - `pointer` (`access-groups-update-an-access-group.response.200.messages.source.pointer`; string, optional)
- `success` (`access-groups-update-an-access-group.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-groups-update-an-access-group.response.200.result`; object, optional)
  - `created_at` (`access-groups-update-an-access-group.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `exclude` (`access-groups-update-an-access-group.response.200.result.exclude`; access\_exclude (array), optional) — Rules evaluated with a NOT logical operator. To match a policy, a user cannot meet any of the Exclude rules.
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
  - `id` (`access-groups-update-an-access-group.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `include` (`access-groups-update-an-access-group.response.200.result.include`; access\_include (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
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
  - `is_default` (`access-groups-update-an-access-group.response.200.result.is_default`; access\_require (array), optional) — Rules evaluated with an AND logical operator. To match a policy, a user must meet all of the Require rules.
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
  - `name` (`access-groups-update-an-access-group.response.200.result.name`; string, optional) — The name of the Access group.
    - example: `"Allow devs"`
  - `require` (`access-groups-update-an-access-group.response.200.result.require`; access\_require (array), optional) — Rules evaluated with an AND logical operator. To match a policy, a user must meet all of the Require rules.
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
  - `updated_at` (`access-groups-update-an-access-group.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Update an Access group response failure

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

- `errors` (`access-groups-update-an-access-group.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-groups-update-an-access-group.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-groups-update-an-access-group.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-groups-update-an-access-group.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/rule-groups/methods/update/index.md
