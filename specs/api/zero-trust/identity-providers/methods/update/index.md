---
title: "Update an Access identity provider"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an Access identity provider

Path: API Reference › Zero Trust › Identity Providers

`PUT /{account_or_zone}/{account_or_zone_id}/access/identity_providers/{identity_provider_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/identity_providers/{identity_provider_id}`

Updates a configured identity provider.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-identity-providers-update-an-access-identity-provider.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `identity_provider_id` (`access-identity-providers-update-an-access-identity-provider.path.identity_provider_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-identity-providers-update-an-access-identity-provider.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Every option has:

- `name` (`<option>.name`; string, required) — The name of the identity provider, shown to users on the login page.
  - example: `"Widget Corps IDP"`
- `id` (`<option>.id`; string, optional) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `read_only` (`<option>.read_only`; boolean, optional) — Indicates that the identity provider is immutable and cannot be updated or deleted via the API.
  - example: `true`
- `saml_certificate_set` (`<option>.saml_certificate_set`; object, optional) — The SAML encryption certificate set details, including current and previous certificates. Only present for SAML identity providers with a certificate set assigned.
  - `created_at` (`<option>.saml_certificate_set.created_at`; string, required) — Timestamp when the certificate set was created
    - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
  - `uid` (`<option>.saml_certificate_set.uid`; string, required) — Unique identifier for the certificate set
    - format: `uuid` · example: `"c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"`
  - `updated_at` (`<option>.saml_certificate_set.updated_at`; string, required) — Timestamp when the certificate set was last updated (e.g., during rotation)
    - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
  - `current_certificate` (`<option>.saml_certificate_set.current_certificate`; object, optional) — The currently active certificate used for encrypting SAML assertions
    - `is_current` (`<option>.saml_certificate_set.current_certificate.is_current`; boolean, required) — Indicates whether this is the currently active certificate
      - example: `true`
    - `not_after` (`<option>.saml_certificate_set.current_certificate.not_after`; string, required) — Certificate expiration date. Certificates are automatically rotated 30 days before expiration.
      - format: `date-time` · example: `"2027-05-07T19:11:00Z"`
    - `public_certificate` (`<option>.saml_certificate_set.current_certificate.public_certificate`; string, required) — PEM-encoded X.509 certificate containing the public key. Configure this certificate in your external SAML Identity Provider to enable encryption.
      - example: `"-----BEGIN CERTIFICATE-----\nMIIEpzCCA4+gAwIBAgIUTh2VSDDJ0oB/gabio6j1L9QwWoUwDQYJKoZIhvcNAQEL\n...\n-----END CERTIFICATE-----\n"`
    - `uid` (`<option>.saml_certificate_set.current_certificate.uid`; string, required) — Unique identifier for the certificate
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `previous_certificate` (`<option>.saml_certificate_set.previous_certificate`; object, optional, nullable) — The previous certificate, maintained during rotation to ensure continuity. Null if no rotation has occurred. Mirrors the structure of `saml_certificate`.
- `saml_certificate_set_id` (`<option>.saml_certificate_set_id`; string, optional) — The UID of the SAML encryption certificate set assigned to this Identity Provider. Only present for SAML identity providers with encryption configured. Create a certificate set via POST to `/identity_providers/{id}/saml_certificate`.
  - format: `uuid` · example: `"c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"`
- `scim_config` (`<option>.scim_config`; object, optional) — The configuration settings for enabling a System for Cross-Domain Identity Management (SCIM) with the identity provider.
  - `enabled` (`<option>.scim_config.enabled`; boolean, optional) — A flag to enable or disable SCIM for the identity provider.
    - default: `false`
  - `identity_update_behavior` (`<option>.scim_config.identity_update_behavior`; string, optional) — Indicates how a SCIM event updates a user identity used for policy evaluation. Use "automatic" to automatically update a user's identity and augment it with fields from the SCIM user resource. Use "reauth" to force re-authentication on group membership updates, user identity update will only occur after successful re-authentication. With "reauth" identities will not contain fields from the SCIM user resource. With "no_action" identities will not be changed by SCIM updates in any way and users will not be prompted to reauthenticate.
    - one of `"automatic"`, `"reauth"`, `"no_action"` · default: `"no_action"`
  - `scim_base_url` (`<option>.scim_config.scim_base_url`; string, optional) — The base URL of Cloudflare's SCIM V2.0 API endpoint.
  - `seat_deprovision` (`<option>.scim_config.seat_deprovision`; boolean, optional) — A flag to remove a user's seat in Zero Trust when they have been deprovisioned in the Identity Provider. This cannot be enabled unless user_deprovision is also enabled.
    - default: `false`
  - `secret` (`<option>.scim_config.secret`; string, optional) — A read-only token generated when the SCIM integration is enabled for the first time. It is redacted on subsequent requests. If you lose this you will need to refresh it at /access/identity_providers/:idpID/refresh_scim_secret.
  - `user_deprovision` (`<option>.scim_config.user_deprovision`; boolean, optional) — A flag to enable revoking a user's session in Access and Gateway when they have been deprovisioned in the Identity Provider.
    - default: `false`

Any of the following, each adding:

- `access_azureAD`
  - `config` (`access_azureAD.config`; object, required)
    - `client_id` (`access_azureAD.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_azureAD.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `scopes` (`access_azureAD.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
      - example: `["openid","email"]`
    - `claims` (`access_azureAD.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_azureAD.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
    - `conditional_access_enabled` (`access_azureAD.config.conditional_access_enabled`; boolean, optional) — Should Cloudflare try to load authentication contexts from your account
    - `directory_id` (`access_azureAD.config.directory_id`; string, optional) — Your Azure directory uuid
      - example: `"<your azure directory uuid>"`
    - `prompt` (`access_azureAD.config.prompt`; string, optional) — Indicates the type of user interaction that is required. prompt=login forces the user to enter their credentials on that request, negating single-sign on. prompt=none is the opposite. It ensures that the user isn't presented with any interactive prompt. If the request can't be completed silently by using single-sign on, the Microsoft identity platform returns an interaction_required error. prompt=select_account interrupts single sign-on providing account selection experience listing all the accounts either in session or any remembered account or an option to choose to use a different account altogether.
      - one of `"login"`, `"select_account"`, `"none"`
    - `support_groups` (`access_azureAD.config.support_groups`; boolean, optional) — Should Cloudflare try to load groups from your account
  - `type` (`access_azureAD.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_centrify`
  - `config` (`access_centrify.config`; object, required)
    - `client_id` (`access_centrify.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_centrify.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `scopes` (`access_centrify.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
      - example: `["openid","email"]`
    - `claims` (`access_centrify.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_centrify.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
    - `centrify_account` (`access_centrify.config.centrify_account`; string, optional) — Your centrify account url
      - example: `"https://abc123.my.centrify.com/"`
    - `centrify_app_id` (`access_centrify.config.centrify_app_id`; string, optional) — Your centrify app id
      - example: `"exampleapp"`
  - `type` (`access_centrify.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_facebook`
  - `config` (`access_facebook.config`; object, required)
    - `client_id` (`access_facebook.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_facebook.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
  - `type` (`access_facebook.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_github`
  - `config` (`access_github.config`; object, required)
    - `client_id` (`access_github.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_github.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
  - `type` (`access_github.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_google`
  - `config` (`access_google.config`; object, required)
    - `client_id` (`access_google.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_google.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `claims` (`access_google.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_google.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
  - `type` (`access_google.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_google-apps`
  - `config` (`access_google-apps.config`; object, required)
    - `client_id` (`access_google-apps.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_google-apps.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `claims` (`access_google-apps.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_google-apps.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
    - `apps_domain` (`access_google-apps.config.apps_domain`; string, optional) — Your companies TLD
      - example: `"mycompany.com"`
    - `prompt` (`access_google-apps.config.prompt`; string, optional) — Configures the prompt behavior for Google authentication.
      - one of `"none"`, `"consent"`, `"select_account"` · example: `"select_account"`
    - `use_login_hint` (`access_google-apps.config.use_login_hint`; boolean, optional) — Whether to use a previously authenticated Access email as a Google login hint when exactly one email matches the Workspace domain.
      - example: `true`
  - `type` (`access_google-apps.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_linkedin`
  - `config` (`access_linkedin.config`; object, required)
    - `client_id` (`access_linkedin.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_linkedin.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
  - `type` (`access_linkedin.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_oidc`
  - `config` (`access_oidc.config`; object, required)
    - `client_id` (`access_oidc.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_oidc.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `claims` (`access_oidc.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_oidc.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
    - `auth_url` (`access_oidc.config.auth_url`; string, optional) — The authorization_endpoint URL of your IdP
      - example: `"https://accounts.google.com/o/oauth2/auth"`
    - `certs_url` (`access_oidc.config.certs_url`; string, optional) — The jwks_uri endpoint of your IdP to allow the IdP keys to sign the tokens
      - example: `"https://www.googleapis.com/oauth2/v3/certs"`
    - `pkce_enabled` (`access_oidc.config.pkce_enabled`; boolean, optional) — Enable Proof Key for Code Exchange (PKCE)
    - `public_client` (`access_oidc.config.public_client`; boolean, optional) — Use PKCE without client authentication. Set pkce_enabled to true and omit client_secret.
      - default: `false`
    - `scopes` (`access_oidc.config.scopes`; array of string, optional) — OAuth scopes. If omitted or empty, defaults to openid, email, and profile. If the list includes openid, it is stored exactly as sent, so email and profile may be removed. If the list does not include openid, openid, email, and profile are added. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
      - example: `["openid","email","profile"]`
    - `token_url` (`access_oidc.config.token_url`; string, optional) — The token_endpoint URL of your IdP. For confidential clients, updates that change its origin (scheme, host, or port) require client_secret in the request. Path-only changes do not require client_secret.
      - example: `"https://accounts.google.com/o/oauth2/token"`
  - `type` (`access_oidc.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_duo`
  - `config` (`access_duo.config`; object, required)
    - `client_id` (`access_duo.config.client_id`; string, optional) — The client ID from the Duo Generic OIDC Relying Party metadata.
      - example: `"DIABC123678901234567"`
    - `client_secret` (`access_duo.config.client_secret`; string, optional) — The client secret from the Duo Generic OIDC Relying Party metadata.
      - example: `"<your client secret>"`
    - `issuer_url` (`access_duo.config.issuer_url`; string, optional) — The issuer URL from the Duo Generic OIDC Relying Party metadata.
      - format: `uri` · example: `"https://sso-abc1def2.sso.duosecurity.com/oidc/DIABC123678901234567"`
  - `type` (`access_duo.type`; string, required)
    - one of `"duo"`
- `access_okta`
  - `config` (`access_okta.config`; object, required)
    - `client_id` (`access_okta.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_okta.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `scopes` (`access_okta.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
      - example: `["openid","email"]`
    - `claims` (`access_okta.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_okta.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
    - `authorization_server_id` (`access_okta.config.authorization_server_id`; string, optional) — Your okta authorization server id
      - example: `"aus9o8wzkhckw9TLa0h7z"`
    - `okta_account` (`access_okta.config.okta_account`; string, optional) — Your okta account url
      - example: `"https://dev-abc123.oktapreview.com"`
  - `type` (`access_okta.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_onelogin`
  - `config` (`access_onelogin.config`; object, required)
    - `client_id` (`access_onelogin.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_onelogin.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `scopes` (`access_onelogin.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
      - example: `["openid","email"]`
    - `claims` (`access_onelogin.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_onelogin.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
    - `onelogin_account` (`access_onelogin.config.onelogin_account`; string, optional) — Your OneLogin account url
      - example: `"https://mycompany.onelogin.com"`
  - `type` (`access_onelogin.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_pingone`
  - `config` (`access_pingone.config`; object, required)
    - `client_id` (`access_pingone.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_pingone.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
    - `scopes` (`access_pingone.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
      - example: `["openid","email"]`
    - `claims` (`access_pingone.config.claims`; array of string, optional) — Custom claims
      - example: `["email_verified","preferred_username","custom_claim_name"]`
    - `email_claim_name` (`access_pingone.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
      - example: `"custom_claim_name"`
    - `ping_env_id` (`access_pingone.config.ping_env_id`; string, optional) — Your PingOne environment identifier
      - example: `"342b5660-0c32-4936-a5a4-ce21fae57b0a"`
  - `type` (`access_pingone.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_saml`
  - `config` (`access_saml.config`; object, required)
    - `attributes` (`access_saml.config.attributes`; array of string, optional) — A list of SAML attribute names that will be added to your signed JWT token and can be used in SAML policy rules.
      - example: `["group","department_code","divison"]`
    - `email_attribute_name` (`access_saml.config.email_attribute_name`; string, optional) — The attribute name for email in the SAML response.
      - example: `"Email"`
    - `enable_encryption` (`access_saml.config.enable_encryption`; boolean, optional) — Enable SAML assertion encryption. When enabled, the Identity Provider will encrypt SAML assertions using the certificate from the assigned certificate set. To enable encryption: 1. Create a certificate set via POST to `/identity_providers/{id}/saml_certificate` 2. Set this field to `true` and include `saml_certificate_set_id` in the PUT request 3. Configure the public certificate in your external Identity Provider Note: Requires `saml_certificate_set_id` to be set when `true`.
      - default: `false`
    - `force_authn` (`access_saml.config.force_authn`; boolean, optional) — Asks the IdP to reauthenticate the user for each SAML authentication request.
      - default: `false`
    - `header_attributes` (`access_saml.config.header_attributes`; array of object, optional) — Add a list of attribute names that will be returned in the response header from the Access callback.
      - `attribute_name` (`access_saml.config.header_attributes.attribute_name`; string, optional) — attribute name from the IDP
      - `header_name` (`access_saml.config.header_attributes.header_name`; string, optional) — header that will be added on the request to the origin
    - `idp_public_certs` (`access_saml.config.idp_public_certs`; array of string, optional) — X509 certificate to verify the signature in the SAML authentication response. Mutually exclusive with `metadata_url`.
    - `issuer_url` (`access_saml.config.issuer_url`; string, optional) — IdP Entity ID or Issuer URL
      - example: `"https://whoami.com"`
    - `max_sso_url_length` (`access_saml.config.max_sso_url_length`; integer, optional) — The maximum URL length the IdP accepts for the SSO redirect URL. When the constructed SSO URL would exceed this length, the RelayState is stored server-side and a short nonce is passed to the IdP instead. Set this if your IdP enforces a URL length limit.
      - maximum: `100000` · minimum: `512` · example: `8192`
    - `metadata_url` (`access_saml.config.metadata_url`; string, optional) — HTTPS URL of the IdP's SAML metadata document from which Access reads the signing certificates used to verify SAML authentication responses. Mutually exclusive with `idp_public_certs`.
      - format: `uri` · example: `"https://idp.example.com/FederationMetadata/2007-06/FederationMetadata.xml"`
    - `sign_request` (`access_saml.config.sign_request`; boolean, optional) — Sign the SAML authentication request with Access credentials. To verify the signature, use the public key from the Access certs endpoints.
      - default: `false`
    - `sso_target_url` (`access_saml.config.sso_target_url`; string, optional) — URL to send the SAML authentication requests to
      - example: `"https://edgeaccess.org/idp/saml/login"`
  - `type` (`access_saml.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_yandex`
  - `config` (`access_yandex.config`; object, required)
    - `client_id` (`access_yandex.config.client_id`; string, optional) — Your OAuth Client ID
      - example: `"<your client id>"`
    - `client_secret` (`access_yandex.config.client_secret`; string, optional) — Your OAuth Client Secret
      - example: `"<your client secret>"`
  - `type` (`access_yandex.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
    - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
- `access_onetimepin`
  - `config` (`access_onetimepin.config`; object, required)
    - `redirect_url` (`access_onetimepin.config.redirect_url`; string, optional)
  - `type` (`access_onetimepin.type`; string, required)
    - one of `"onetimepin"`
- `access_cloudflare`
  - `config` (`access_cloudflare.config`; object, required)
    - `redirect_url` (`access_cloudflare.config.redirect_url`; string, optional)
    - `restrict_to_account_members` (`access_cloudflare.config.restrict_to_account_members`; boolean, optional) — When enabled, only users who are members of your Cloudflare account can authenticate through this identity provider. When disabled, any user with a Cloudflare account can authenticate, subject to your Access policies.
      - default: `false`
  - `type` (`access_cloudflare.type`; string, required)
    - one of `"cloudflare"`
- `access_passkeys`
  - `config` (`access_passkeys.config`; object, required)
    - `login_page_auto_prompt` (`access_passkeys.config.login_page_auto_prompt`; boolean, optional) — When enabled, the Access login page automatically prompts the user to authenticate with a passkey.
      - default: `false`
    - `redirect_url` (`access_passkeys.config.redirect_url`; string, optional)
  - `type` (`access_passkeys.type`; string, required)
    - one of `"passkeys"`

## Example request

```json
{
  "config": {
    "client_id": "<your client id>",
    "client_secret": "<your client secret>",
    "scopes": [
      "openid",
      "email"
    ],
    "claims": [
      "email_verified",
      "preferred_username",
      "custom_claim_name"
    ],
    "email_claim_name": "custom_claim_name",
    "conditional_access_enabled": true,
    "directory_id": "<your azure directory uuid>",
    "prompt": "login",
    "support_groups": true
  },
  "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
  "name": "Widget Corps IDP",
  "saml_certificate_set_id": "c409ef44-e72c-41c8-8c0b-278c8a6f4fd8",
  "scim_config": {
    "enabled": false,
    "identity_update_behavior": "automatic",
    "seat_deprovision": false,
    "user_deprovision": false
  },
  "type": "onetimepin"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers update <identity-provider-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/identity_providers/$IDENTITY_PROVIDER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{},"name":"Widget Corps IDP","type":"onetimepin"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const identityProvider = await client.zeroTrust.identityProviders.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    config: {},
    name: 'Widget Corps IDP',
    type: 'onetimepin',
    account_id: 'account_id',
  },
);

console.log(identityProvider);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
identity_provider = client.zero_trust.identity_providers.update(
    identity_provider_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    config={},
    name="Widget Corps IDP",
    type="onetimepin",
    account_id="account_id",
)
print(identity_provider)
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
  identityProvider, err := client.ZeroTrust.IdentityProviders.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.IdentityProviderUpdateParams{
      IdentityProvider: zero_trust.AzureADParam{
        Config: cloudflare.F(zero_trust.AzureADConfigParam{

        }),
        Name: cloudflare.F("Widget Corps IDP"),
        Type: cloudflare.F(zero_trust.IdentityProviderTypeOnetimepin),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", identityProvider)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_identity_provider" "example_zero_trust_access_identity_provider" {
  config = {
    claims = ["email_verified", "preferred_username", "custom_claim_name"]
    client_id = "<your client id>"
    client_secret = "<your client secret>"
    conditional_access_enabled = true
    directory_id = "<your azure directory uuid>"
    email_claim_name = "custom_claim_name"
    prompt = "login"
    support_groups = true
  }
  name = "Widget Corps IDP"
  type = "onetimepin"
  zone_id = "zone_id"
  saml_certificate_set_id = "c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"
  scim_config = {
    enabled = true
    identity_update_behavior = "automatic"
    seat_deprovision = true
    user_deprovision = true
  }
}

# Import an existing cloudflare_zero_trust_access_identity_provider:
# terraform import cloudflare_zero_trust_access_identity_provider.example '<{accounts|zones}/{account_id|zone_id}>/<identity_provider_id>'
```

## Responses

### 200

Update an Access identity provider response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "config": {
      "client_id": "<your client id>",
      "client_secret": "<your client secret>",
      "scopes": [
        "openid",
        "email"
      ],
      "claims": [
        "email_verified",
        "preferred_username",
        "custom_claim_name"
      ],
      "email_claim_name": "custom_claim_name",
      "conditional_access_enabled": true,
      "directory_id": "<your azure directory uuid>",
      "prompt": "login",
      "support_groups": true
    },
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "name": "Widget Corps IDP",
    "read_only": true,
    "saml_certificate_set": {
      "created_at": "2026-05-07T19:16:19.821162Z",
      "current_certificate": {
        "is_current": true,
        "not_after": "2027-05-07T19:11:00Z",
        "public_certificate": "-----BEGIN CERTIFICATE-----\nMIIEpzCCA4+gAwIBAgIUTh2VSDDJ0oB/gabio6j1L9QwWoUwDQYJKoZIhvcNAQEL\n...\n-----END CERTIFICATE-----\n",
        "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      },
      "previous_certificate": {},
      "uid": "c409ef44-e72c-41c8-8c0b-278c8a6f4fd8",
      "updated_at": "2026-05-07T19:16:19.821162Z"
    },
    "saml_certificate_set_id": "c409ef44-e72c-41c8-8c0b-278c8a6f4fd8",
    "scim_config": {
      "enabled": false,
      "identity_update_behavior": "automatic",
      "scim_base_url": "string",
      "seat_deprovision": false,
      "secret": "string",
      "user_deprovision": false
    },
    "type": "onetimepin"
  }
}
```

- `errors` (`access-identity-providers-update-an-access-identity-provider.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-update-an-access-identity-provider.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-update-an-access-identity-provider.response.200.errors.message`; string, required)
  - `documentation_url` (`access-identity-providers-update-an-access-identity-provider.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-identity-providers-update-an-access-identity-provider.response.200.errors.source`; object, optional)
    - `pointer` (`access-identity-providers-update-an-access-identity-provider.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-identity-providers-update-an-access-identity-provider.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-update-an-access-identity-provider.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-update-an-access-identity-provider.response.200.messages.message`; string, required)
  - `documentation_url` (`access-identity-providers-update-an-access-identity-provider.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-identity-providers-update-an-access-identity-provider.response.200.messages.source`; object, optional)
    - `pointer` (`access-identity-providers-update-an-access-identity-provider.response.200.messages.source.pointer`; string, optional)
- `success` (`access-identity-providers-update-an-access-identity-provider.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-identity-providers-update-an-access-identity-provider.response.200.result`; access\_identity-providers, optional)
  - every option has:
    - `name` (`<option>.name`; string, required) — The name of the identity provider, shown to users on the login page.
      - example: `"Widget Corps IDP"`
    - `id` (`<option>.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `read_only` (`<option>.read_only`; boolean, optional) — Indicates that the identity provider is immutable and cannot be updated or deleted via the API.
      - example: `true`
    - `saml_certificate_set` (`<option>.saml_certificate_set`; object, optional) — The SAML encryption certificate set details, including current and previous certificates. Only present for SAML identity providers with a certificate set assigned.
      - `created_at` (`<option>.saml_certificate_set.created_at`; string, required) — Timestamp when the certificate set was created
        - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
      - `uid` (`<option>.saml_certificate_set.uid`; string, required) — Unique identifier for the certificate set
        - format: `uuid` · example: `"c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"`
      - `updated_at` (`<option>.saml_certificate_set.updated_at`; string, required) — Timestamp when the certificate set was last updated (e.g., during rotation)
        - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
      - `current_certificate` (`<option>.saml_certificate_set.current_certificate`; object, optional) — The currently active certificate used for encrypting SAML assertions
        - `is_current` (`<option>.saml_certificate_set.current_certificate.is_current`; boolean, required) — Indicates whether this is the currently active certificate
          - example: `true`
        - `not_after` (`<option>.saml_certificate_set.current_certificate.not_after`; string, required) — Certificate expiration date. Certificates are automatically rotated 30 days before expiration.
          - format: `date-time` · example: `"2027-05-07T19:11:00Z"`
        - `public_certificate` (`<option>.saml_certificate_set.current_certificate.public_certificate`; string, required) — PEM-encoded X.509 certificate containing the public key. Configure this certificate in your external SAML Identity Provider to enable encryption.
          - example: `"-----BEGIN CERTIFICATE-----\nMIIEpzCCA4+gAwIBAgIUTh2VSDDJ0oB/gabio6j1L9QwWoUwDQYJKoZIhvcNAQEL\n...\n-----END CERTIFICATE-----\n"`
        - `uid` (`<option>.saml_certificate_set.current_certificate.uid`; string, required) — Unique identifier for the certificate
          - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `previous_certificate` (`<option>.saml_certificate_set.previous_certificate`; object, optional, nullable) — The previous certificate, maintained during rotation to ensure continuity. Null if no rotation has occurred. Mirrors the structure of `saml_certificate`.
    - `saml_certificate_set_id` (`<option>.saml_certificate_set_id`; string, optional) — The UID of the SAML encryption certificate set assigned to this Identity Provider. Only present for SAML identity providers with encryption configured. Create a certificate set via POST to `/identity_providers/{id}/saml_certificate`.
      - format: `uuid` · example: `"c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"`
    - `scim_config` (`<option>.scim_config`; object, optional) — The configuration settings for enabling a System for Cross-Domain Identity Management (SCIM) with the identity provider.
      - `enabled` (`<option>.scim_config.enabled`; boolean, optional) — A flag to enable or disable SCIM for the identity provider.
        - default: `false`
      - `identity_update_behavior` (`<option>.scim_config.identity_update_behavior`; string, optional) — Indicates how a SCIM event updates a user identity used for policy evaluation. Use "automatic" to automatically update a user's identity and augment it with fields from the SCIM user resource. Use "reauth" to force re-authentication on group membership updates, user identity update will only occur after successful re-authentication. With "reauth" identities will not contain fields from the SCIM user resource. With "no_action" identities will not be changed by SCIM updates in any way and users will not be prompted to reauthenticate.
        - one of `"automatic"`, `"reauth"`, `"no_action"` · default: `"no_action"`
      - `scim_base_url` (`<option>.scim_config.scim_base_url`; string, optional) — The base URL of Cloudflare's SCIM V2.0 API endpoint.
      - `seat_deprovision` (`<option>.scim_config.seat_deprovision`; boolean, optional) — A flag to remove a user's seat in Zero Trust when they have been deprovisioned in the Identity Provider. This cannot be enabled unless user_deprovision is also enabled.
        - default: `false`
      - `secret` (`<option>.scim_config.secret`; string, optional) — A read-only token generated when the SCIM integration is enabled for the first time. It is redacted on subsequent requests. If you lose this you will need to refresh it at /access/identity_providers/:idpID/refresh_scim_secret.
      - `user_deprovision` (`<option>.scim_config.user_deprovision`; boolean, optional) — A flag to enable revoking a user's session in Access and Gateway when they have been deprovisioned in the Identity Provider.
        - default: `false`
  - any of the following, each adding:
    - `access_azureAD`
      - `config` (`access_azureAD.config`; object, required)
        - `client_id` (`access_azureAD.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_azureAD.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `scopes` (`access_azureAD.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
          - example: `["openid","email"]`
        - `claims` (`access_azureAD.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_azureAD.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
        - `conditional_access_enabled` (`access_azureAD.config.conditional_access_enabled`; boolean, optional) — Should Cloudflare try to load authentication contexts from your account
        - `directory_id` (`access_azureAD.config.directory_id`; string, optional) — Your Azure directory uuid
          - example: `"<your azure directory uuid>"`
        - `prompt` (`access_azureAD.config.prompt`; string, optional) — Indicates the type of user interaction that is required. prompt=login forces the user to enter their credentials on that request, negating single-sign on. prompt=none is the opposite. It ensures that the user isn't presented with any interactive prompt. If the request can't be completed silently by using single-sign on, the Microsoft identity platform returns an interaction_required error. prompt=select_account interrupts single sign-on providing account selection experience listing all the accounts either in session or any remembered account or an option to choose to use a different account altogether.
          - one of `"login"`, `"select_account"`, `"none"`
        - `support_groups` (`access_azureAD.config.support_groups`; boolean, optional) — Should Cloudflare try to load groups from your account
      - `type` (`access_azureAD.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_centrify`
      - `config` (`access_centrify.config`; object, required)
        - `client_id` (`access_centrify.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_centrify.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `scopes` (`access_centrify.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
          - example: `["openid","email"]`
        - `claims` (`access_centrify.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_centrify.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
        - `centrify_account` (`access_centrify.config.centrify_account`; string, optional) — Your centrify account url
          - example: `"https://abc123.my.centrify.com/"`
        - `centrify_app_id` (`access_centrify.config.centrify_app_id`; string, optional) — Your centrify app id
          - example: `"exampleapp"`
      - `type` (`access_centrify.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_facebook`
      - `config` (`access_facebook.config`; object, required)
        - `client_id` (`access_facebook.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_facebook.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
      - `type` (`access_facebook.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_github`
      - `config` (`access_github.config`; object, required)
        - `client_id` (`access_github.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_github.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
      - `type` (`access_github.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_google`
      - `config` (`access_google.config`; object, required)
        - `client_id` (`access_google.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_google.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `claims` (`access_google.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_google.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
      - `type` (`access_google.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_google-apps`
      - `config` (`access_google-apps.config`; object, required)
        - `client_id` (`access_google-apps.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_google-apps.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `claims` (`access_google-apps.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_google-apps.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
        - `apps_domain` (`access_google-apps.config.apps_domain`; string, optional) — Your companies TLD
          - example: `"mycompany.com"`
        - `prompt` (`access_google-apps.config.prompt`; string, optional) — Configures the prompt behavior for Google authentication.
          - one of `"none"`, `"consent"`, `"select_account"` · example: `"select_account"`
        - `use_login_hint` (`access_google-apps.config.use_login_hint`; boolean, optional) — Whether to use a previously authenticated Access email as a Google login hint when exactly one email matches the Workspace domain.
          - example: `true`
      - `type` (`access_google-apps.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_linkedin`
      - `config` (`access_linkedin.config`; object, required)
        - `client_id` (`access_linkedin.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_linkedin.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
      - `type` (`access_linkedin.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_oidc`
      - `config` (`access_oidc.config`; object, required)
        - `client_id` (`access_oidc.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_oidc.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `claims` (`access_oidc.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_oidc.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
        - `auth_url` (`access_oidc.config.auth_url`; string, optional) — The authorization_endpoint URL of your IdP
          - example: `"https://accounts.google.com/o/oauth2/auth"`
        - `certs_url` (`access_oidc.config.certs_url`; string, optional) — The jwks_uri endpoint of your IdP to allow the IdP keys to sign the tokens
          - example: `"https://www.googleapis.com/oauth2/v3/certs"`
        - `pkce_enabled` (`access_oidc.config.pkce_enabled`; boolean, optional) — Enable Proof Key for Code Exchange (PKCE)
        - `public_client` (`access_oidc.config.public_client`; boolean, optional) — Use PKCE without client authentication. Set pkce_enabled to true and omit client_secret.
          - default: `false`
        - `scopes` (`access_oidc.config.scopes`; array of string, optional) — OAuth scopes. If omitted or empty, defaults to openid, email, and profile. If the list includes openid, it is stored exactly as sent, so email and profile may be removed. If the list does not include openid, openid, email, and profile are added. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
          - example: `["openid","email","profile"]`
        - `token_url` (`access_oidc.config.token_url`; string, optional) — The token_endpoint URL of your IdP. For confidential clients, updates that change its origin (scheme, host, or port) require client_secret in the request. Path-only changes do not require client_secret.
          - example: `"https://accounts.google.com/o/oauth2/token"`
      - `type` (`access_oidc.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_duo`
      - `config` (`access_duo.config`; object, required)
        - `client_id` (`access_duo.config.client_id`; string, optional) — The client ID from the Duo Generic OIDC Relying Party metadata.
          - example: `"DIABC123678901234567"`
        - `client_secret` (`access_duo.config.client_secret`; string, optional) — The client secret from the Duo Generic OIDC Relying Party metadata.
          - example: `"<your client secret>"`
        - `issuer_url` (`access_duo.config.issuer_url`; string, optional) — The issuer URL from the Duo Generic OIDC Relying Party metadata.
          - format: `uri` · example: `"https://sso-abc1def2.sso.duosecurity.com/oidc/DIABC123678901234567"`
      - `type` (`access_duo.type`; string, required)
        - one of `"duo"`
    - `access_okta`
      - `config` (`access_okta.config`; object, required)
        - `client_id` (`access_okta.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_okta.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `scopes` (`access_okta.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
          - example: `["openid","email"]`
        - `claims` (`access_okta.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_okta.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
        - `authorization_server_id` (`access_okta.config.authorization_server_id`; string, optional) — Your okta authorization server id
          - example: `"aus9o8wzkhckw9TLa0h7z"`
        - `okta_account` (`access_okta.config.okta_account`; string, optional) — Your okta account url
          - example: `"https://dev-abc123.oktapreview.com"`
      - `type` (`access_okta.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_onelogin`
      - `config` (`access_onelogin.config`; object, required)
        - `client_id` (`access_onelogin.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_onelogin.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `scopes` (`access_onelogin.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
          - example: `["openid","email"]`
        - `claims` (`access_onelogin.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_onelogin.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
        - `onelogin_account` (`access_onelogin.config.onelogin_account`; string, optional) — Your OneLogin account url
          - example: `"https://mycompany.onelogin.com"`
      - `type` (`access_onelogin.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_pingone`
      - `config` (`access_pingone.config`; object, required)
        - `client_id` (`access_pingone.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_pingone.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
        - `scopes` (`access_pingone.config.scopes`; array of string, optional) — OAuth scopes to request. If omitted or empty, Cloudflare requests the default scopes for this identity provider. If set, the list must include openid and is used exactly as sent, so email and profile may be removed. Removing email requires the identity provider to still return an email claim in the id_token, or email_claim_name to be set.
          - example: `["openid","email"]`
        - `claims` (`access_pingone.config.claims`; array of string, optional) — Custom claims
          - example: `["email_verified","preferred_username","custom_claim_name"]`
        - `email_claim_name` (`access_pingone.config.email_claim_name`; string, optional) — The claim name for email in the id_token response.
          - example: `"custom_claim_name"`
        - `ping_env_id` (`access_pingone.config.ping_env_id`; string, optional) — Your PingOne environment identifier
          - example: `"342b5660-0c32-4936-a5a4-ce21fae57b0a"`
      - `type` (`access_pingone.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_saml`
      - `config` (`access_saml.config`; object, required)
        - `attributes` (`access_saml.config.attributes`; array of string, optional) — A list of SAML attribute names that will be added to your signed JWT token and can be used in SAML policy rules.
          - example: `["group","department_code","divison"]`
        - `email_attribute_name` (`access_saml.config.email_attribute_name`; string, optional) — The attribute name for email in the SAML response.
          - example: `"Email"`
        - `enable_encryption` (`access_saml.config.enable_encryption`; boolean, optional) — Enable SAML assertion encryption. When enabled, the Identity Provider will encrypt SAML assertions using the certificate from the assigned certificate set. To enable encryption: 1. Create a certificate set via POST to `/identity_providers/{id}/saml_certificate` 2. Set this field to `true` and include `saml_certificate_set_id` in the PUT request 3. Configure the public certificate in your external Identity Provider Note: Requires `saml_certificate_set_id` to be set when `true`.
          - default: `false`
        - `force_authn` (`access_saml.config.force_authn`; boolean, optional) — Asks the IdP to reauthenticate the user for each SAML authentication request.
          - default: `false`
        - `header_attributes` (`access_saml.config.header_attributes`; array of object, optional) — Add a list of attribute names that will be returned in the response header from the Access callback.
          - `attribute_name` (`access_saml.config.header_attributes.attribute_name`; string, optional) — attribute name from the IDP
          - `header_name` (`access_saml.config.header_attributes.header_name`; string, optional) — header that will be added on the request to the origin
        - `idp_public_certs` (`access_saml.config.idp_public_certs`; array of string, optional) — X509 certificate to verify the signature in the SAML authentication response. Mutually exclusive with `metadata_url`.
        - `issuer_url` (`access_saml.config.issuer_url`; string, optional) — IdP Entity ID or Issuer URL
          - example: `"https://whoami.com"`
        - `max_sso_url_length` (`access_saml.config.max_sso_url_length`; integer, optional) — The maximum URL length the IdP accepts for the SSO redirect URL. When the constructed SSO URL would exceed this length, the RelayState is stored server-side and a short nonce is passed to the IdP instead. Set this if your IdP enforces a URL length limit.
          - maximum: `100000` · minimum: `512` · example: `8192`
        - `metadata_url` (`access_saml.config.metadata_url`; string, optional) — HTTPS URL of the IdP's SAML metadata document from which Access reads the signing certificates used to verify SAML authentication responses. Mutually exclusive with `idp_public_certs`.
          - format: `uri` · example: `"https://idp.example.com/FederationMetadata/2007-06/FederationMetadata.xml"`
        - `sign_request` (`access_saml.config.sign_request`; boolean, optional) — Sign the SAML authentication request with Access credentials. To verify the signature, use the public key from the Access certs endpoints.
          - default: `false`
        - `sso_target_url` (`access_saml.config.sso_target_url`; string, optional) — URL to send the SAML authentication requests to
          - example: `"https://edgeaccess.org/idp/saml/login"`
      - `type` (`access_saml.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_yandex`
      - `config` (`access_yandex.config`; object, required)
        - `client_id` (`access_yandex.config.client_id`; string, optional) — Your OAuth Client ID
          - example: `"<your client id>"`
        - `client_secret` (`access_yandex.config.client_secret`; string, optional) — Your OAuth Client Secret
          - example: `"<your client secret>"`
      - `type` (`access_yandex.type`; string, required) — The type of identity provider. To determine the value for a specific provider, refer to our [developer documentation](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).
        - one of `"onetimepin"`, `"azureAD"`, `"saml"`, `"centrify"`, `"facebook"`, `"github"`, `"google-apps"`, `"google"`, `"linkedin"`, `"oidc"`, `"duo"`, `"okta"`, `"onelogin"`, `"pingone"`, `"yandex"`, `"cloudflare"`, `"passkeys"` · example: `"onetimepin"`
    - `access_onetimepin`
      - `config` (`access_onetimepin.config`; object, required)
        - `redirect_url` (`access_onetimepin.config.redirect_url`; string, optional)
      - `type` (`access_onetimepin.type`; string, required)
        - one of `"onetimepin"`
    - `access_cloudflare`
      - `config` (`access_cloudflare.config`; object, required)
        - `redirect_url` (`access_cloudflare.config.redirect_url`; string, optional)
        - `restrict_to_account_members` (`access_cloudflare.config.restrict_to_account_members`; boolean, optional) — When enabled, only users who are members of your Cloudflare account can authenticate through this identity provider. When disabled, any user with a Cloudflare account can authenticate, subject to your Access policies.
          - default: `false`
      - `type` (`access_cloudflare.type`; string, required)
        - one of `"cloudflare"`
    - `access_passkeys`
      - `config` (`access_passkeys.config`; object, required)
        - `login_page_auto_prompt` (`access_passkeys.config.login_page_auto_prompt`; boolean, optional) — When enabled, the Access login page automatically prompts the user to authenticate with a passkey.
          - default: `false`
        - `redirect_url` (`access_passkeys.config.redirect_url`; string, optional)
      - `type` (`access_passkeys.type`; string, required)
        - one of `"passkeys"`

### 4XX

Update an Access identity provider response failure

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

- `errors` (`access-identity-providers-update-an-access-identity-provider.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-identity-providers-update-an-access-identity-provider.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-identity-providers-update-an-access-identity-provider.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-identity-providers-update-an-access-identity-provider.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/methods/update/index.md
