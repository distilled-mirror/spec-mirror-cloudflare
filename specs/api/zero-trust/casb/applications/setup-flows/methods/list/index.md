---
title: "Get application setup flows"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get application setup flows

Path: API Reference › Zero Trust › CASB › Applications › Setup Flows

`GET /accounts/{account_id}/one/applications/{application_id}/setup-flows`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/applications/{application_id}/setup-flows`

Returns all available setup flows for the application, one per auth method.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_application_setup_flows_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `application_id` (`get_application_setup_flows_v2.path.application_id`; string, required) — Application/vendor identifier.
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"`

## Query parameters

- `auth_method` (`get_application_setup_flows_v2.query.auth_method`; string, optional) — Filter by auth method id. Get available ids from GET /v2/applications.
- `environment` (`get_application_setup_flows_v2.query.environment`; string, optional) — Environment to request (standard, fedramp). The result follows the account's FedRAMP entitlement: FedRAMP-enabled accounts always receive FedRAMP applications and other accounts receive standard applications. Any other non-empty value returns 400.
  - one of `"fedramp"`, `"standard"`
- `page` (`get_application_setup_flows_v2.query.page`; integer, optional) — A page number within the paginated result set.
- `page_size` (`get_application_setup_flows_v2.query.page_size`; integer, optional) — Number of results to return per page.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/applications/$APPLICATION_ID/setup-flows \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of setup flows.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "auth_config": {
        "authorization_url": "https://login.microsoftonline.com/common/adminconsent",
        "client_id": "abc123-def456",
        "feature_overrides": [
          {
            "authorization_url": "https://login.microsoftonline.com/common/adminconsent?client_id=ghi789-jkl012",
            "client_id": "ghi789-jkl012",
            "feature": "auto_remediation"
          }
        ],
        "requires_pkce": false,
        "scopes": [
          "https://graph.microsoft.com/.default"
        ],
        "url_placeholders": []
      },
      "default": true,
      "description": "Connect to Microsoft using OAuth 2.0 Admin Consent.",
      "id": "microsoft_internal_oauth2",
      "name": "Microsoft (OAuth 2.0 Admin Consent)",
      "steps": [
        {
          "component_id": "common/name_integration",
          "is_used_in_create": true,
          "is_used_in_update": true,
          "is_used_in_use_case_update": false,
          "parameters": null,
          "type": "component"
        },
        {
          "description": "Click the button to be redirected to the vendor and grant access.",
          "dynamic_content": null,
          "is_used_in_create": true,
          "is_used_in_update": false,
          "is_used_in_use_case_update": false,
          "title": "Authorize Application",
          "type": "oauth_redirect"
        }
      ],
      "supported_environments": [
        "standard",
        "fedramp"
      ]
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

- `errors` (`get_application_setup_flows_v2.response.200.errors`; array of object, required) — List of errors.
  - default: `[]`
- `messages` (`get_application_setup_flows_v2.response.200.messages`; array of string, required) — List of messages.
  - default: `[]`
- `result` (`get_application_setup_flows_v2.response.200.result`; array of object, required) — List of items.
  - `default` (`get_application_setup_flows_v2.response.200.result.default`; boolean, required) — Whether this is the default auth method.
  - `description` (`get_application_setup_flows_v2.response.200.result.description`; string, required) — Flow description.
  - `id` (`get_application_setup_flows_v2.response.200.result.id`; string, required) — Setup flow identifier.
  - `name` (`get_application_setup_flows_v2.response.200.result.name`; string, required) — Human-readable flow name.
  - `steps` (`get_application_setup_flows_v2.response.200.result.steps`; array of object, required) — Ordered list of setup steps. Each step is flagged `is_used_in_create`/`is_used_in_update`/`is_used_in_use_case_update` for whether it belongs to the one-time create flow, the credential-update (PATCH) flow, the use-case change flow of an existing integration, or a combination. Fields carry only the first two flags.
    - `is_used_in_create` (`get_application_setup_flows_v2.response.200.result.steps.is_used_in_create`; boolean, required) — Whether this step is part of the one-time create flow.
    - `is_used_in_update` (`get_application_setup_flows_v2.response.200.result.steps.is_used_in_update`; boolean, required) — Whether this step is shown when fixing an existing integration's credentials (e.g. a re-authorize/delete-and-recreate instruction, or a step holding a patchable field).
    - `is_used_in_use_case_update` (`get_application_setup_flows_v2.response.200.result.steps.is_used_in_use_case_update`; boolean, required) — Whether this step is shown when the use cases of an existing integration change (e.g. a manual action the user must take outside the product).
    - `type` (`get_application_setup_flows_v2.response.200.result.steps.type`; string, required) — Step type. * `component` - component * `instruction` - instruction * `form_input` - form_input * `oauth_redirect` - oauth_redirect
      - one of `"component"`, `"instruction"`, `"form_input"`, `"oauth_redirect"`
    - `component_id` (`get_application_setup_flows_v2.response.200.result.steps.component_id`; string, optional, nullable) — Component identifier (for component type).
    - `description` (`get_application_setup_flows_v2.response.200.result.steps.description`; string, optional, nullable) — Step description with markdown support.
    - `dynamic_content` (`get_application_setup_flows_v2.response.200.result.steps.dynamic_content`; array of object, optional, nullable) — Dynamic content blocks (for instruction/form_input).
      - `label` (`get_application_setup_flows_v2.response.200.result.steps.dynamic_content.label`; string, required) — Display label.
      - `type` (`get_application_setup_flows_v2.response.200.result.steps.dynamic_content.type`; string, required) — Content type. * `copy_block` - copy_block * `external_link` - external_link
        - one of `"copy_block"`, `"external_link"`
      - `url_template` (`get_application_setup_flows_v2.response.200.result.steps.dynamic_content.url_template`; string, optional, nullable) — URL template with {{ variable }} interpolation (for external_link).
      - `value_from` (`get_application_setup_flows_v2.response.200.result.steps.dynamic_content.value_from`; string, optional, nullable) — Field path to get value from (for copy_block).
    - `form_fields` (`get_application_setup_flows_v2.response.200.result.steps.form_fields`; array of object, optional) — Form fields (for form_input).
      - `is_used_in_create` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.is_used_in_create`; boolean, required) — Whether this field is part of the one-time create flow.
      - `is_used_in_update` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.is_used_in_update`; boolean, required) — Whether this field is safe to PATCH on an existing integration.
      - `label` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.label`; string, required) — Human-readable field label.
      - `name` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.name`; string, required) — Field identifier (maps to credentials key).
      - `placeholder` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.placeholder`; string, required, nullable) — Placeholder text.
      - `required` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.required`; boolean, required) — Whether field is required.
      - `supported_file_types` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.supported_file_types`; array of string, required, nullable) — Allowed file extensions for file_upload type.
      - `type` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.type`; string, required) — Field input type. * `text` - text * `password` - password * `email` - email * `file_upload` - file_upload
        - one of `"text"`, `"password"`, `"email"`, `"file_upload"`
      - `default_value` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.default_value`; string, optional, nullable) — Backend-computed value to pre-fill the field with.
      - `description` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.description`; string, optional, nullable) — Risk or behavior callout for the field (e.g. consequences of an invalid value).
      - `readonly` (`get_application_setup_flows_v2.response.200.result.steps.form_fields.readonly`; boolean, optional) — Whether the field is backend-computed and must be rendered disabled.
    - `is_required` (`get_application_setup_flows_v2.response.200.result.steps.is_required`; boolean, optional) — Whether step is required (for form_input).
    - `parameters` (`get_application_setup_flows_v2.response.200.result.steps.parameters`; map of string, optional, nullable) — Component parameters (for component type).
    - `title` (`get_application_setup_flows_v2.response.200.result.steps.title`; string, optional) — Step title (for instruction/form_input/oauth_redirect).
  - `supported_environments` (`get_application_setup_flows_v2.response.200.result.supported_environments`; array of string, required) — Environments this auth method supports (standard, fedramp).
  - `auth_config` (`get_application_setup_flows_v2.response.200.result.auth_config`; object, optional) — OAuth configuration (present for OAuth-based flows).
    - `authorization_url` (`get_application_setup_flows_v2.response.200.result.auth_config.authorization_url`; string, required, nullable) — Full OAuth authorization URL with query parameters.
    - `client_id` (`get_application_setup_flows_v2.response.200.result.auth_config.client_id`; string, required, nullable) — OAuth client ID.
    - `feature_overrides` (`get_application_setup_flows_v2.response.200.result.auth_config.feature_overrides`; array of object, required) — Per-feature authorization overrides. When a listed feature is selected, authorize with the override's client ID and URL instead of the defaults above.
      - `authorization_url` (`get_application_setup_flows_v2.response.200.result.auth_config.feature_overrides.authorization_url`; string, required, nullable) — Full OAuth authorization URL with query parameters.
      - `client_id` (`get_application_setup_flows_v2.response.200.result.auth_config.feature_overrides.client_id`; string, required, nullable) — OAuth client ID to authorize with.
      - `feature` (`get_application_setup_flows_v2.response.200.result.auth_config.feature_overrides.feature`; string, required) — Feature identifier that triggers this override.
    - `requires_pkce` (`get_application_setup_flows_v2.response.200.result.auth_config.requires_pkce`; boolean, required) — Whether PKCE is required.
    - `scopes` (`get_application_setup_flows_v2.response.200.result.auth_config.scopes`; array of string, required) — OAuth scopes to request.
    - `url_placeholders` (`get_application_setup_flows_v2.response.200.result.auth_config.url_placeholders`; array of string, required) — Placeholders in authorization URL that frontend must fill.
- `result_info` (`get_application_setup_flows_v2.response.200.result_info`; object, required) — Pagination metadata.
  - `count` (`get_application_setup_flows_v2.response.200.result_info.count`; integer, optional) — Number of items in current page.
  - `next` (`get_application_setup_flows_v2.response.200.result_info.next`; string, optional, nullable) — URL for next page.
    - format: `uri`
  - `page` (`get_application_setup_flows_v2.response.200.result_info.page`; integer, optional) — Current page number.
  - `per_page` (`get_application_setup_flows_v2.response.200.result_info.per_page`; integer, optional) — Number of items per page.
  - `previous` (`get_application_setup_flows_v2.response.200.result_info.previous`; string, optional, nullable) — URL for previous page.
    - format: `uri`
  - `total_count` (`get_application_setup_flows_v2.response.200.result_info.total_count`; integer, optional) — Total number of items.
- `success` (`get_application_setup_flows_v2.response.200.success`; boolean, required) — Whether the request succeeded.

### 400

Invalid environment.

### 404

Application not found or no flows available.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/applications/setup-flows/methods/list/index.md
