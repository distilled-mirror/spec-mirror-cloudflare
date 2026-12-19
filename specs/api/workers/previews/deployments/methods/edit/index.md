---
title: "Patch Latest Preview Deployment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Latest Preview Deployment

Path: API Reference › Workers › Previews › Deployments

`PATCH /accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}/deployments/latest`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}/deployments/latest`

Only `/deployments/latest` is supported. Creates a new preview deployment by applying a JSON Merge Patch (RFC 7396) to the latest deployment. Patching a specific deployment ID is not supported. Omitted fields are inherited from the latest deployment. Preview base config is used for the first deployment.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers.previews.deployments.patchLatest.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`workers.previews.deployments.patchLatest.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.
- `preview_id` (`workers.previews.deployments.patchLatest.path.preview_id`; string, required) — Identifier for the Preview, which can be ID, slug, or URL-encoded name.

## Request body (application/json)

JSON Merge Patch to apply to the latest preview deployment. An empty object creates a new deployment with no changes.

- `annotations` (`workers.previews.deployments.patchLatest.annotations`; object, optional) — Metadata about the deployment.
  - `workers/commit_sha` (`workers.previews.deployments.patchLatest.annotations.workers/commit_sha`; string, optional) — Full commit SHA associated with the deployment, detected from the CI environment. Maximum 64 bytes.
    - maxLength: `64` · example: `"8b6aeb38455e2f92e170deb46313b90166ccc1e5"`
  - `workers/message` (`workers.previews.deployments.patchLatest.annotations.workers/message`; string, optional) — Human-readable message about the deployment. Truncated to 1000 bytes if longer.
    - maxLength: `1000` · example: `"Fixed bug."`
  - `workers/pull_request_number` (`workers.previews.deployments.patchLatest.annotations.workers/pull_request_number`; string, optional) — Number of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 20 bytes.
    - maxLength: `20` · example: `"14966"`
  - `workers/pull_request_title` (`workers.previews.deployments.patchLatest.annotations.workers/pull_request_title`; string, optional) — Title of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 512 bytes.
    - maxLength: `512` · example: `"Add a cool new feature"`
  - `workers/pull_request_url` (`workers.previews.deployments.patchLatest.annotations.workers/pull_request_url`; string, optional) — URL of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 512 bytes.
    - maxLength: `512` · example: `"https://github.com/cloudflare/workers-sdk/pull/14966"`
  - `workers/repository_url` (`workers.previews.deployments.patchLatest.annotations.workers/repository_url`; string, optional) — URL of the source repository the deployment was built from, detected from the CI environment. Maximum 512 bytes.
    - maxLength: `512` · example: `"https://github.com/cloudflare/workers-sdk"`
  - `workers/tag` (`workers.previews.deployments.patchLatest.annotations.workers/tag`; string, optional) — User-provided identifier for the deployment. Maximum 100 bytes.
    - maxLength: `100` · example: `"v1.0.1"`
- `assets` (`workers.previews.deployments.patchLatest.assets`; object, optional) — Configuration for assets within a Worker. [`_headers`](https://developers.cloudflare.com/workers/static-assets/headers/#custom-headers) and [`_redirects`](https://developers.cloudflare.com/workers/static-assets/redirects/) files should be included as modules named `_headers` and `_redirects` with content type `text/plain`.
  - `config` (`workers.previews.deployments.patchLatest.assets.config`; object, optional) — Configuration for assets within a Worker.
    - `base_path` (`workers.previews.deployments.patchLatest.assets.config.base_path`; string, optional, nullable) — The public URL path prefix under which assets are served. A null request value resets it to `/`; responses represent the root as `/`. All versions in a gradual deployment must use the same canonical value. To change it, first deploy the version containing the change at 100%.
      - default: `"/"` · example: `"/docs/"`
    - `html_handling` (`workers.previews.deployments.patchLatest.assets.config.html_handling`; string, optional) — Determines the redirects and rewrites of requests for HTML content.
      - one of `"auto-trailing-slash"`, `"force-trailing-slash"`, `"drop-trailing-slash"`, `"none"` · default: `"auto-trailing-slash"` · example: `"auto-trailing-slash"`
    - `not_found_handling` (`workers.previews.deployments.patchLatest.assets.config.not_found_handling`; string, optional) — Determines the response when a request does not match a static asset, and there is no Worker script.
      - one of `"none"`, `"404-page"`, `"single-page-application"` · default: `"none"` · example: `"404-page"`
    - `run_worker_first` (`workers.previews.deployments.patchLatest.assets.config.run_worker_first`; one of, optional)
      - default: `false`
      - one of the following:
        - `array<string>` — Contains a list path rules to control routing to either the Worker or assets. Glob (*) and negative (!) rules are supported. Rules must start with either '/' or '!/'. At least one non-negative rule must be provided, and negative rules have higher precedence than non-negative rules.
        - `boolean` — Enables routing to always invoke the Worker script ahead of all requests. When true, this is equivalent to `["/*"]` in the string array version of this field.
  - `jwt` (`workers.previews.deployments.patchLatest.assets.jwt`; string, optional) — Token provided upon successful upload of all files from a registered manifest.
- `bindings` (`workers.previews.deployments.patchLatest.bindings`; array\<one of\>, optional) — Bindings attached to the deployment, as an array of objects that each name themselves. An upload can send `env` or `bindings`, and a read returns both. Uploads to a Preview whose parent Worker has a previews base config must use `env`.
  - example: `[{"name":"MY_ENV_VAR","text":"my_data","type":"plain_text"}]`
  - one of the following:
    - `workers_binding_kind_ai` (`ai`)
      - `name` (`workers_binding_kind_ai.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_ai.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ai"`
    - `workers_binding_kind_ai_search` (`ai_search`)
      - `instance_name` (`workers_binding_kind_ai_search.instance_name`; string, required) — The user-chosen instance name. Must exist at deploy time. The worker can search, chat, update, and manage items/jobs on this instance.
        - example: `"cloudflare-blog"`
      - `name` (`workers_binding_kind_ai_search.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_ai_search.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ai_search"`
      - `namespace` (`workers_binding_kind_ai_search.namespace`; string, optional) — The namespace the instance belongs to. Defaults to "default" if omitted. Customers who don't use namespaces can simply omit this field.
        - example: `"production"`
    - `workers_binding_kind_ai_search_namespace` (`ai_search_namespace`)
      - `name` (`workers_binding_kind_ai_search_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_ai_search_namespace.namespace`; string, required) — The user-chosen namespace name. Must exist before deploy -- Wrangler handles auto-creation on deploy failure (R2 bucket pattern). The "default" namespace is auto-created by config-api for new accounts. Grants full access (CRUD + search + chat) to all instances within the namespace.
        - example: `"production"`
      - `type` (`workers_binding_kind_ai_search_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ai_search_namespace"`
    - `workers_binding_kind_analytics_engine` (`analytics_engine`)
      - `dataset` (`workers_binding_kind_analytics_engine.dataset`; string, required) — The name of the dataset to bind to.
        - example: `"some_dataset"`
      - `name` (`workers_binding_kind_analytics_engine.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_analytics_engine.type`; string, required) — The kind of resource that the binding provides.
        - one of `"analytics_engine"`
    - `workers_binding_kind_artifacts` (`artifacts`)
      - `name` (`workers_binding_kind_artifacts.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_artifacts.namespace`; string, required) — The Artifacts namespace exposed to the Worker in the Worker's account. Must be 2-63 characters, start with an ASCII alphanumeric character, contain only ASCII alphanumeric characters, dots, underscores, and hyphens, and must not end with a hyphen. The namespace does not need to be created before binding it.
        - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$` · example: `"agent-workspace"`
      - `type` (`workers_binding_kind_artifacts.type`; string, required) — The kind of resource that the binding provides.
        - one of `"artifacts"`
    - `workers_binding_kind_assets` (`assets`)
      - `name` (`workers_binding_kind_assets.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_assets.type`; string, required) — The kind of resource that the binding provides.
        - one of `"assets"`
    - `workers_binding_kind_browser` (`browser`)
      - `name` (`workers_binding_kind_browser.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_browser.type`; string, required) — The kind of resource that the binding provides.
        - one of `"browser"`
    - `workers_binding_kind_d1` (`d1`)
      - `database_id` (`workers_binding_kind_d1.database_id`; string, required) — Identifier of the D1 database to bind to.
        - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
      - `name` (`workers_binding_kind_d1.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_d1.type`; string, required) — The kind of resource that the binding provides.
        - one of `"d1"`
      - `id` (`workers_binding_kind_d1.id`; string, optional, deprecated) — Identifier of the D1 database to bind to.
        - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
    - `workers_binding_kind_data_blob` (`data_blob`)
      - `name` (`workers_binding_kind_data_blob.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `part` (`workers_binding_kind_data_blob.part`; string, required) — The name of the file containing the data content. Only accepted for `service worker syntax` Workers.
        - example: `"my-module.bin"`
      - `type` (`workers_binding_kind_data_blob.type`; string, required, deprecated) — The kind of resource that the binding provides.
        - one of `"data_blob"`
    - `workers_binding_kind_dispatch_namespace` (`dispatch_namespace`)
      - `name` (`workers_binding_kind_dispatch_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_dispatch_namespace.namespace`; string, required) — The name of the dispatch namespace.
        - example: `"my-namespace"`
      - `type` (`workers_binding_kind_dispatch_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"dispatch_namespace"`
      - `outbound` (`workers_binding_kind_dispatch_namespace.outbound`; object, optional) — Outbound worker.
        - `params` (`workers_binding_kind_dispatch_namespace.outbound.params`; array of object, optional) — Pass information from the Dispatch Worker to the Outbound Worker through the parameters.
          - `name` (`workers_binding_kind_dispatch_namespace.outbound.params.name`; string, required) — Name of the parameter.
            - example: `"customer_name"`
        - `worker` (`workers_binding_kind_dispatch_namespace.outbound.worker`; object, optional) — Outbound worker.
          - `entrypoint` (`workers_binding_kind_dispatch_namespace.outbound.worker.entrypoint`; string, optional) — Entrypoint to invoke on the outbound worker.
          - `environment` (`workers_binding_kind_dispatch_namespace.outbound.worker.environment`; string, optional) — Environment of the outbound worker.
          - `service` (`workers_binding_kind_dispatch_namespace.outbound.worker.service`; string, optional) — Name of the outbound worker.
    - `workers_binding_kind_durable_object_namespace` (`durable_object_namespace`)
      - `name` (`workers_binding_kind_durable_object_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_durable_object_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"durable_object_namespace"`
      - `class_name` (`workers_binding_kind_durable_object_namespace.class_name`; string, optional) — The exported class name of the Durable Object.
        - example: `"MyDurableObject"`
      - `dispatch_namespace` (`workers_binding_kind_durable_object_namespace.dispatch_namespace`; string, optional) — The dispatch namespace the Durable Object script belongs to.
        - example: `"my-dispatch-namespace"`
      - `environment` (`workers_binding_kind_durable_object_namespace.environment`; string, optional) — The environment of the script_name to bind to.
        - example: `"production"`
      - `namespace_id` (`workers_binding_kind_durable_object_namespace.namespace_id`; string, optional) — Namespace identifier tag.
        - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
      - `script_name` (`workers_binding_kind_durable_object_namespace.script_name`; string, optional) — The script where the Durable Object is defined, if it is external to this Worker.
        - example: `"my-other-worker"`
    - `workers_binding_kind_federated_credential` (`federated_credential`)
      - one of the following:
        - `workers_binding_kind_federated_credential_aws`
          - `name` (`workers_binding_kind_federated_credential_aws.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `provider` (`workers_binding_kind_federated_credential_aws.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"aws"`
          - `region` (`workers_binding_kind_federated_credential_aws.region`; string, required) — The AWS region of the STS endpoint that the binding exchanges tokens with.
            - example: `"eu-west-1"`
          - `role_arn` (`workers_binding_kind_federated_credential_aws.role_arn`; string, required) — The IAM role to assume, in the `aws` partition.
            - example: `"arn:aws:iam::123456789012:role/orders-worker"`
          - `type` (`workers_binding_kind_federated_credential_aws.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_aws.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"sts.amazonaws.com"`
        - `workers_binding_kind_federated_credential_gcp`
        - `workers_binding_kind_federated_credential_anthropic`
          - `federation_rule_id` (`workers_binding_kind_federated_credential_anthropic.federation_rule_id`; string, required) — The federation rule to exchange tokens under, starting with `fdrl_`.
            - maxLength: `128` · example: `"fdrl_01AbCdEfGh"`
          - `name` (`workers_binding_kind_federated_credential_anthropic.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `organization_id` (`workers_binding_kind_federated_credential_anthropic.organization_id`; string, required) — The Anthropic organization's UUID, in lowercase.
            - example: `"6b1f7c2e-8d3a-4f5b-9c0d-1e2f3a4b5c6d"`
          - `provider` (`workers_binding_kind_federated_credential_anthropic.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"anthropic"`
          - `type` (`workers_binding_kind_federated_credential_anthropic.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_anthropic.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"https://api.anthropic.com"`
          - `service_account_id` (`workers_binding_kind_federated_credential_anthropic.service_account_id`; string, optional) — The service account the rule targets, starting with `svac_`.
            - maxLength: `128` · example: `"svac_01AbCdEfGh"`
          - `workspace_id` (`workers_binding_kind_federated_credential_anthropic.workspace_id`; string, optional) — The workspace to get credentials for, starting with `wrkspc_`. Required when the rule covers several workspaces.
            - maxLength: `128` · example: `"wrkspc_01AbCdEfGh"`
        - `workers_binding_kind_federated_credential_openai`
          - `identity_provider_id` (`workers_binding_kind_federated_credential_openai.identity_provider_id`; string, required) — The OpenAI workload identity provider that trusts the Worker's issuer.
            - maxLength: `128` · minLength: `1` · example: `"idp_abc123"`
          - `name` (`workers_binding_kind_federated_credential_openai.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `provider` (`workers_binding_kind_federated_credential_openai.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"openai"`
          - `service_account_id` (`workers_binding_kind_federated_credential_openai.service_account_id`; string, required) — The OpenAI service account to get credentials for.
            - maxLength: `128` · minLength: `1` · example: `"svcacct_abc123"`
          - `type` (`workers_binding_kind_federated_credential_openai.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_openai.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"https://api.openai.com/v1"`
        - `workers_binding_kind_federated_credential_azure`
          - `client_id` (`workers_binding_kind_federated_credential_azure.client_id`; string, required) — The application (client) ID of the app registration, a GUID.
            - example: `"11111111-1111-1111-1111-111111111111"`
          - `name` (`workers_binding_kind_federated_credential_azure.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `provider` (`workers_binding_kind_federated_credential_azure.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"azure"`
          - `tenant_id` (`workers_binding_kind_federated_credential_azure.tenant_id`; string, required) — The directory (tenant) ID of the Microsoft Entra tenant, a GUID.
            - example: `"00000000-0000-0000-0000-000000000000"`
          - `type` (`workers_binding_kind_federated_credential_azure.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_azure.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"api://AzureADTokenExchange"`
    - `workers_binding_kind_flagship` (`flagship`)
      - `app_id` (`workers_binding_kind_flagship.app_id`; string, required) — ID of the Flagship app to bind to for feature flag evaluation.
        - maxLength: `128` · example: `"app-12345678-1234-1234-1234-123456789012"`
      - `name` (`workers_binding_kind_flagship.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_flagship.type`; string, required) — The kind of resource that the binding provides.
        - one of `"flagship"`
    - `workers_binding_kind_hyperdrive` (`hyperdrive`)
      - `id` (`workers_binding_kind_hyperdrive.id`; string, required) — Identifier of the Hyperdrive connection to bind to.
        - example: `"57b7076f58be42419276f058a8968187"`
      - `name` (`workers_binding_kind_hyperdrive.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_hyperdrive.type`; string, required) — The kind of resource that the binding provides.
        - one of `"hyperdrive"`
    - `workers_binding_kind_images` (`images`)
      - `name` (`workers_binding_kind_images.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_images.type`; string, required) — The kind of resource that the binding provides.
        - one of `"images"`
    - `workers_binding_kind_inherit` (`inherit`)
      - `name` (`workers_binding_kind_inherit.name`; string, required) — The name of the inherited binding.
        - example: `"MY_BINDING"`
      - `type` (`workers_binding_kind_inherit.type`; string, required) — The kind of resource that the binding provides.
        - one of `"inherit"`
      - `old_name` (`workers_binding_kind_inherit.old_name`; string, optional) — The old name of the inherited binding. If set, the binding will be renamed from `old_name` to `name` in the new version. If not set, the binding will keep the same name between versions.
        - example: `"MY_OLD_BINDING"`
      - `version_id` (`workers_binding_kind_inherit.version_id`; string, optional) — Identifier for the version to inherit the binding from. This can be a version ID, or the literal "latest" to inherit from the most recently uploaded version, which may not be the deployed version. Defaults to "latest". Only the Workers API version endpoints under `/accounts/{account_id}/workers/workers/{worker_id}/versions` accept a version ID. Other endpoints, including script upload and script version upload, accept only "latest" and reject a version ID with error 10057.
        - default: `"latest"` · example: `"latest"`
    - `workers_binding_kind_json` (`json`)
      - `json` (`workers_binding_kind_json.json`; object, required) — JSON data to use.
      - `name` (`workers_binding_kind_json.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_json.type`; string, required) — The kind of resource that the binding provides.
        - one of `"json"`
    - `workers_binding_kind_k2` (`k2`)
      - `name` (`workers_binding_kind_k2.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `stream` (`workers_binding_kind_k2.stream`; string, required) — ID of a K2 stream owned by the account deploying the Worker.
        - pattern: `^[a-f0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
      - `type` (`workers_binding_kind_k2.type`; string, required) — The kind of resource that the binding provides.
        - one of `"k2"`
    - `workers_binding_kind_kv_namespace` (`kv_namespace`)
      - `name` (`workers_binding_kind_kv_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace_id` (`workers_binding_kind_kv_namespace.namespace_id`; string, required) — Namespace identifier tag.
        - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
      - `type` (`workers_binding_kind_kv_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"kv_namespace"`
    - `workers_binding_kind_media` (`media`)
      - `name` (`workers_binding_kind_media.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_media.type`; string, required) — The kind of resource that the binding provides.
        - one of `"media"`
    - `workers_binding_kind_messaging` (`messaging`)
      - `name` (`workers_binding_kind_messaging.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_messaging.namespace`; string, required) — The Messaging namespace to bind to.
        - example: `"production"`
      - `type` (`workers_binding_kind_messaging.type`; string, required) — The kind of resource that the binding provides.
        - one of `"messaging"`
    - `workers_binding_kind_mtls_certificate` (`mtls_certificate`)
      - `certificate_id` (`workers_binding_kind_mtls_certificate.certificate_id`; string, required) — Identifier of the certificate to bind to.
        - example: `"efwu2n6s-q69d-2kr9-184j-4913e8h391k6"`
      - `name` (`workers_binding_kind_mtls_certificate.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_mtls_certificate.type`; string, required) — The kind of resource that the binding provides.
        - one of `"mtls_certificate"`
    - `workers_binding_kind_oidc_token` (`oidc_token`)
      - `audience` (`workers_binding_kind_oidc_token.audience`; string, required) — The `aud` claim of every token the binding issues: 1 to 2048 printable ASCII characters, with no whitespace.
        - maxLength: `2048` · minLength: `1` · example: `"https://api.example.com"`
      - `name` (`workers_binding_kind_oidc_token.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_oidc_token.type`; string, required) — The kind of resource that the binding provides.
        - one of `"oidc_token"`
      - `alg` (`workers_binding_kind_oidc_token.alg`; string, optional) — The JWS algorithm that signs the tokens. Without it, tokens are signed with `ES256`. Use `RS256` for verifiers, such as Microsoft Entra ID, that accept only RS256.
        - one of `"ES256"`, `"RS256"`
      - `typ` (`workers_binding_kind_oidc_token.typ`; string, optional) — The JWS `typ` header of the tokens. Without it, tokens carry `JWT`. With `oauth-wag+jwt`, each token is a Workload Authorization Grant for an OAuth authorization server, and `audience` must be that server's issuer identifier: an `https` URL with no query, fragment or userinfo.
        - one of `"JWT"`, `"oauth-wag+jwt"`
    - `workers_binding_kind_pipelines` (`pipelines`)
      - `name` (`workers_binding_kind_pipelines.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `pipeline` (`workers_binding_kind_pipelines.pipeline`; string, required) — Name of the Pipeline to bind to.
        - example: `"my-pipeline"`
      - `type` (`workers_binding_kind_pipelines.type`; string, required) — The kind of resource that the binding provides.
        - one of `"pipelines"`
    - `workers_binding_kind_plain_text` (`plain_text`)
      - `name` (`workers_binding_kind_plain_text.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `text` (`workers_binding_kind_plain_text.text`; string, required) — The text value to use.
        - example: `"Hello, world!"`
      - `type` (`workers_binding_kind_plain_text.type`; string, required) — The kind of resource that the binding provides.
        - one of `"plain_text"`
    - `workers_binding_kind_queue` (`queue`)
      - `name` (`workers_binding_kind_queue.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `queue_name` (`workers_binding_kind_queue.queue_name`; string, required) — Name of the Queue to bind to.
        - example: `"my-queue"`
      - `type` (`workers_binding_kind_queue.type`; string, required) — The kind of resource that the binding provides.
        - one of `"queue"`
    - `workers_binding_kind_r2_bucket` (`r2_bucket`)
      - `bucket_name` (`workers_binding_kind_r2_bucket.bucket_name`; string, required) — R2 bucket to bind to.
        - example: `"my-r2-bucket"`
      - `name` (`workers_binding_kind_r2_bucket.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_r2_bucket.type`; string, required) — The kind of resource that the binding provides.
        - one of `"r2_bucket"`
      - `jurisdiction` (`workers_binding_kind_r2_bucket.jurisdiction`; string, optional) — The [jurisdiction](https://developers.cloudflare.com/r2/reference/data-location/#jurisdictional-restrictions) of the R2 bucket.
        - one of `"eu"`, `"fedramp"`, `"fedramp-high"`, `"us"` · example: `"eu"`
    - `workers_binding_kind_ratelimit` (`ratelimit`)
      - `name` (`workers_binding_kind_ratelimit.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace_id` (`workers_binding_kind_ratelimit.namespace_id`; string, required) — Identifier of the rate limit namespace to bind to.
        - example: `"1234"`
      - `simple` (`workers_binding_kind_ratelimit.simple`; object, required) — The rate limit configuration.
        - `limit` (`workers_binding_kind_ratelimit.simple.limit`; number, required) — The limit (requests per period).
          - example: `100`
        - `period` (`workers_binding_kind_ratelimit.simple.period`; integer, required) — The period in seconds.
          - example: `60`
        - `mitigation_timeout` (`workers_binding_kind_ratelimit.simple.mitigation_timeout`; integer, optional) — Duration in seconds to apply the mitigation action after the rate limit is exceeded. Valid values are 0 (disabled), 10, or multiples of 60 up to 86400. Must be greater than or equal to the period when non-zero.
          - example: `60`
      - `type` (`workers_binding_kind_ratelimit.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ratelimit"`
    - `workers_binding_kind_secret_key` (`secret_key`)
      - `algorithm` (`workers_binding_kind_secret_key.algorithm`; object, required) — Algorithm-specific key parameters. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#algorithm).
      - `format` (`workers_binding_kind_secret_key.format`; string, required) — Data format of the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#format).
        - one of `"raw"`, `"pkcs8"`, `"spki"`, `"jwk"` · example: `"raw"`
      - `name` (`workers_binding_kind_secret_key.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_secret_key.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secret_key"`
      - `usages` (`workers_binding_kind_secret_key.usages`; array of string, required) — Allowed operations with the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#keyUsages).
        - one of `"encrypt"`, `"decrypt"`, `"sign"`, `"verify"`, `"deriveKey"`, `"deriveBits"`, `"wrapKey"`, `"unwrapKey"` · example: `["encrypt","decrypt"]`
      - `key_base64` (`workers_binding_kind_secret_key.key_base64`; string, optional) — Base64-encoded key data. Required if `format` is "raw", "pkcs8", or "spki".
      - `key_jwk` (`workers_binding_kind_secret_key.key_jwk`; object, optional) — Key data in [JSON Web Key](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#json_web_key) format. Required if `format` is "jwk".
    - `workers_binding_kind_secret_text` (`secret_text`)
      - `name` (`workers_binding_kind_secret_text.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `text` (`workers_binding_kind_secret_text.text`; string, required) — The secret value to use.
        - example: `"My secret."`
      - `type` (`workers_binding_kind_secret_text.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secret_text"`
    - `workers_binding_kind_secrets_store_secret` (`secrets_store_secret`)
      - `name` (`workers_binding_kind_secrets_store_secret.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `secret_name` (`workers_binding_kind_secrets_store_secret.secret_name`; string, required) — Name of the secret in the store.
        - example: `"my_secret"`
      - `store_id` (`workers_binding_kind_secrets_store_secret.store_id`; string, required) — ID of the store containing the secret.
        - example: `"8c8b1387108e49be85669169793e7bd2"`
      - `type` (`workers_binding_kind_secrets_store_secret.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secrets_store_secret"`
    - `workers_binding_kind_send_email` (`send_email`)
      - `name` (`workers_binding_kind_send_email.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_send_email.type`; string, required) — The kind of resource that the binding provides.
        - one of `"send_email"`
      - `allowed_destination_addresses` (`workers_binding_kind_send_email.allowed_destination_addresses`; array of string, optional) — List of allowed destination addresses.
        - format: `email` · example: `["user1@example.com","user2@example.com"]`
      - `allowed_sender_addresses` (`workers_binding_kind_send_email.allowed_sender_addresses`; array of string, optional) — List of allowed sender addresses.
        - format: `email` · example: `["user1@example.com","user2@example.com"]`
      - `destination_address` (`workers_binding_kind_send_email.destination_address`; string, optional) — Destination address for the email.
        - format: `email` · example: `"user@example.com"`
    - `workers_binding_kind_service` (`service`)
      - `name` (`workers_binding_kind_service.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `service` (`workers_binding_kind_service.service`; string, required) — Name of Worker to bind to.
        - example: `"my-worker"`
      - `type` (`workers_binding_kind_service.type`; string, required) — The kind of resource that the binding provides.
        - one of `"service"`
      - `entrypoint` (`workers_binding_kind_service.entrypoint`; string, optional) — Entrypoint to invoke on the target Worker.
        - example: `"MyHandler"`
      - `environment` (`workers_binding_kind_service.environment`; string, optional) — Optional environment if the Worker utilizes one.
        - default: `"production"` · example: `"production"`
    - `workers_binding_kind_text_blob` (`text_blob`)
      - `name` (`workers_binding_kind_text_blob.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `part` (`workers_binding_kind_text_blob.part`; string, required) — The name of the file containing the text content. Only accepted for `service worker syntax` Workers.
        - example: `"my-module.txt"`
      - `type` (`workers_binding_kind_text_blob.type`; string, required, deprecated) — The kind of resource that the binding provides.
        - one of `"text_blob"`
    - `workers_binding_kind_vectorize` (`vectorize`)
      - `index_name` (`workers_binding_kind_vectorize.index_name`; string, required) — Name of the Vectorize index to bind to.
        - example: `"my-index-name"`
      - `name` (`workers_binding_kind_vectorize.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_vectorize.type`; string, required) — The kind of resource that the binding provides.
        - one of `"vectorize"`
    - `workers_binding_kind_version_metadata` (`version_metadata`)
      - `name` (`workers_binding_kind_version_metadata.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_version_metadata.type`; string, required) — The kind of resource that the binding provides.
        - one of `"version_metadata"`
    - `workers_binding_kind_vpc_network` (`vpc_network`)
      - `name` (`workers_binding_kind_vpc_network.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_vpc_network.type`; string, required) — The kind of resource that the binding provides.
        - one of `"vpc_network"`
      - `identity` (`workers_binding_kind_vpc_network.identity`; string, optional) — Enables Gateway identity for the binding. Requires network_id to be "cf1:network" and cannot be combined with tunnel_id or an explicit "cf1:vnet:<UUID>" network_id.
        - one of `"runtime-email-alpha"`
      - `network_id` (`workers_binding_kind_vpc_network.network_id`; string, optional) — Identifier of the network to bind to. Use "cf1:network" to select the account's default virtual network at runtime, or "cf1:vnet:<UUID>" to select an explicit virtual network in the Worker's account. Mutually exclusive with tunnel_id.
        - example: `"cf1:network"`
      - `tunnel_id` (`workers_binding_kind_vpc_network.tunnel_id`; string, optional) — UUID of the Cloudflare Tunnel to bind to. Mutually exclusive with network_id.
        - example: `"abcd1234-5678-90ef-ghij-klmnopqrstuv"`
    - `workers_binding_kind_vpc_service` (`vpc_service`)
      - `name` (`workers_binding_kind_vpc_service.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `service_id` (`workers_binding_kind_vpc_service.service_id`; string, required) — Identifier of the VPC service to bind to.
        - example: `"8c8b1387108e49be85669169793e7bd2"`
      - `type` (`workers_binding_kind_vpc_service.type`; string, required) — The kind of resource that the binding provides.
        - one of `"vpc_service"`
    - `workers_binding_kind_wasm_module` (`wasm_module`)
      - `name` (`workers_binding_kind_wasm_module.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `part` (`workers_binding_kind_wasm_module.part`; string, required) — The name of the file containing the WebAssembly module content. Only accepted for `service worker syntax` Workers.
        - example: `"my-module.wasm"`
      - `type` (`workers_binding_kind_wasm_module.type`; string, required, deprecated) — The kind of resource that the binding provides.
        - one of `"wasm_module"`
    - `workers_binding_kind_worker_loader` (`worker_loader`)
      - `name` (`workers_binding_kind_worker_loader.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_worker_loader.type`; string, required) — The kind of resource that the binding provides.
        - one of `"worker_loader"`
    - `workers_binding_kind_workflow` (`workflow`)
      - `name` (`workers_binding_kind_workflow.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_workflow.type`; string, required) — The kind of resource that the binding provides.
        - one of `"workflow"`
      - `workflow_name` (`workers_binding_kind_workflow.workflow_name`; string, required) — Name of the Workflow to bind to.
        - example: `"my-workflow"`
      - `class_name` (`workers_binding_kind_workflow.class_name`; string, optional) — Class name of the Workflow. Should only be provided if the Workflow belongs to this script.
        - example: `"my-workflow"`
      - `script_name` (`workers_binding_kind_workflow.script_name`; string, optional) — Script name that contains the Workflow. If not provided, defaults to this script name.
        - example: `"my-workflow"`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `Option 41`
  - discriminator: `type`
- `cache_options` (`workers.previews.deployments.patchLatest.cache_options`; object, optional) — Global CacheW configuration for the Worker. When caching is on, the platform provisions a `cloudflare.app` zone for the Worker. A `type: worker` entry in the `exports` map can override this value for a single entrypoint.
  - `enabled` (`workers.previews.deployments.patchLatest.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
    - default: `false` · example: `true`
  - `cross_version_cache` (`workers.previews.deployments.patchLatest.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
    - default: `false` · example: `true`
- `compatibility_date` (`workers.previews.deployments.patchLatest.compatibility_date`; string, optional) — Date indicating targeted support in the Workers runtime. Backwards incompatible fixes to the runtime following this date will not affect this Worker.
  - example: `"2021-01-01"`
- `compatibility_flags` (`workers.previews.deployments.patchLatest.compatibility_flags`; array of string, optional) — Flags that enable or disable certain features in the Workers runtime. Used to enable upcoming features or opt in or out of specific changes not included in a `compatibility_date`.
  - default: `[]` · example: `["nodejs_compat"]`
- `containers` (`workers.previews.deployments.patchLatest.containers`; array of object, optional) — List of containers attached to a Worker. Containers can only be attached to Durable Object classes of this Worker script.
  - example: `[{"class_name":"MyDurableObject"}]`
  - `class_name` (`workers.previews.deployments.patchLatest.containers.class_name`; string, required) — Select which Durable Object class should get this container attached.
- `env` (`workers.previews.deployments.patchLatest.env`; map of object, optional) — Bindings attached to the deployment, keyed by binding name. An upload can send `env` or `bindings`, and a read returns both.
  - example: `{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}}`
- `exports` (`workers.previews.deployments.patchLatest.exports`; map of one of, optional) — Declarative exports for the deployment, including Durable Object classes (with their `storage` backend) and named Worker entrypoints. On reads, tombstoned lifecycle entries are omitted, so only live exports (`created` and `expecting-transfer`) are returned. `exports` and `migrations` are mutually exclusive on upload.
  - example: `{"Admin":{"cache":{"enabled":true},"type":"worker"},"Counter":{"storage":"sqlite","type":"durable-object"},"OldCounter":{"renamed_to":"Counter","state":"renamed","type":"durable-object"},"default":{"cache":{"enabled":false},"type":"worker"}}`
- `limits` (`workers.previews.deployments.patchLatest.limits`; object, optional) — Resource limits enforced at runtime.
  - `cpu_ms` (`workers.previews.deployments.patchLatest.limits.cpu_ms`; integer, optional) — CPU time limit in milliseconds.
    - example: `50`
  - `subrequests` (`workers.previews.deployments.patchLatest.limits.subrequests`; integer, optional) — Subrequest limit per request.
    - example: `1000`
- `main_module` (`workers.previews.deployments.patchLatest.main_module`; string, optional) — The name of the module that exports a `fetch` handler. Multipart uploads reference the file part by filename.
  - example: `"index.js"`
- `migrations` (`workers.previews.deployments.patchLatest.migrations`; one of, optional) — Migrations for Durable Objects associated with the deployment. Migrations are applied when the deployment is created.
  - every option has:
    - `new_tag` (`<option>.new_tag`; string, optional) — Tag to set as the latest migration tag.
      - example: `"v2"`
    - `old_tag` (`<option>.old_tag`; string, optional) — Tag used to verify against the latest migration tag for this Worker. If they don't match, the upload is rejected.
      - example: `"v1"`
  - one of the following, each adding:
    - `workers_single_step_migrations`
      - `deleted_classes` (`workers_single_step_migrations.deleted_classes`; array of string, optional) — A list of classes to delete Durable Object namespaces from.
      - `new_classes` (`workers_single_step_migrations.new_classes`; array of string, optional) — A list of classes to create Durable Object namespaces from.
      - `new_sqlite_classes` (`workers_single_step_migrations.new_sqlite_classes`; array of string, optional) — A list of classes to create Durable Object namespaces with SQLite from.
      - `renamed_classes` (`workers_single_step_migrations.renamed_classes`; array of object, optional) — A list of classes with Durable Object namespaces that were renamed.
        - `from` (`workers_single_step_migrations.renamed_classes.from`; string, optional)
        - `to` (`workers_single_step_migrations.renamed_classes.to`; string, optional)
      - `transferred_classes` (`workers_single_step_migrations.transferred_classes`; array of object, optional) — A list of transfers for Durable Object namespaces from a different Worker and class to a class defined in this Worker.
        - `from` (`workers_single_step_migrations.transferred_classes.from`; string, optional)
        - `from_script` (`workers_single_step_migrations.transferred_classes.from_script`; string, optional)
        - `to` (`workers_single_step_migrations.transferred_classes.to`; string, optional)
    - `workers_multiple_step_migrations`
      - `steps` (`workers_multiple_step_migrations.steps`; array of object, optional) — Migrations to apply in order.
        - `deleted_classes` (`workers_multiple_step_migrations.steps.deleted_classes`; array of string, optional) — A list of classes to delete Durable Object namespaces from.
        - `new_classes` (`workers_multiple_step_migrations.steps.new_classes`; array of string, optional) — A list of classes to create Durable Object namespaces from.
        - `new_sqlite_classes` (`workers_multiple_step_migrations.steps.new_sqlite_classes`; array of string, optional) — A list of classes to create Durable Object namespaces with SQLite from.
        - `renamed_classes` (`workers_multiple_step_migrations.steps.renamed_classes`; array of object, optional) — A list of classes with Durable Object namespaces that were renamed.
          - `from` (`workers_multiple_step_migrations.steps.renamed_classes.from`; string, optional)
          - `to` (`workers_multiple_step_migrations.steps.renamed_classes.to`; string, optional)
        - `transferred_classes` (`workers_multiple_step_migrations.steps.transferred_classes`; array of object, optional) — A list of transfers for Durable Object namespaces from a different Worker and class to a class defined in this Worker.
          - `from` (`workers_multiple_step_migrations.steps.transferred_classes.from`; string, optional)
          - `from_script` (`workers_multiple_step_migrations.steps.transferred_classes.from_script`; string, optional)
          - `to` (`workers_multiple_step_migrations.steps.transferred_classes.to`; string, optional)
- `placement` (`workers.previews.deployments.patchLatest.placement`; workers\_placement\_info\_no\_status, optional) — Configuration for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement). Specify mode='smart' for Smart Placement, or one of region/hostname/host.
  - one of the following:
    - `object`
      - `mode` (`workers.previews.deployments.patchLatest.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
        - one of `"smart"`
    - `object`
      - `region` (`workers.previews.deployments.patchLatest.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
        - example: `"aws:us-east-1"`
    - `object`
      - `hostname` (`workers.previews.deployments.patchLatest.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
        - example: `"api.example.com"`
    - `object`
      - `host` (`workers.previews.deployments.patchLatest.placement.4.host`; string, required) — TCP host and port for targeted placement.
        - example: `"db.example.com:5432"`
    - `object`
      - `mode` (`workers.previews.deployments.patchLatest.placement.5.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
      - `region` (`workers.previews.deployments.patchLatest.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
        - example: `"aws:us-east-1"`
    - `object`
      - `hostname` (`workers.previews.deployments.patchLatest.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
        - example: `"api.example.com"`
      - `mode` (`workers.previews.deployments.patchLatest.placement.6.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
    - `object`
      - `host` (`workers.previews.deployments.patchLatest.placement.7.host`; string, required) — TCP host and port for targeted placement.
        - example: `"db.example.com:5432"`
      - `mode` (`workers.previews.deployments.patchLatest.placement.7.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
    - `object`
      - `mode` (`workers.previews.deployments.patchLatest.placement.8.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
      - `target` (`workers.previews.deployments.patchLatest.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
        - one of the following:
          - `object`
            - `region` (`workers.previews.deployments.patchLatest.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
              - example: `"aws:us-east-1"`
          - `object`
            - `hostname` (`workers.previews.deployments.patchLatest.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
              - example: `"api.example.com"`
          - `object`
            - `host` (`workers.previews.deployments.patchLatest.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
              - example: `"db.example.com:5432"`
- `usage_model` (`workers.previews.deployments.patchLatest.usage_model`; string, optional, deprecated) — Usage model for the deployment.
  - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`
- `modules` (`workers.previews.deployments.patchLatest.modules`; array of object, optional) — Code, sourcemaps, and other content used at runtime. Source maps use content type `application/source-map`. Responses include them only when requested with `include=modules,sourcemaps`. Workers stores the source map fields used to remap stack traces, so a returned source map is equivalent to the uploaded file but not byte-identical.
  - `content_base64` (`workers.previews.deployments.patchLatest.modules.content_base64`; string, required) — The base64-encoded module content.
    - format: `byte` · example: `"ZXhwb3J0IGRlZmF1bHQgewogIGFzeW5jIGZldGNoKHJlcXVlc3QsIGVudiwgY3R4KSB7CiAgICByZXR1cm4gbmV3IFJlc3BvbnNlKCdIZWxsbyBXb3JsZCEnKQogIH0KfQ=="`
  - `content_type` (`workers.previews.deployments.patchLatest.modules.content_type`; string, required) — The content type of the module.
    - example: `"application/javascript+module"`
  - `name` (`workers.previews.deployments.patchLatest.modules.name`; string, required) — The name of the module.
    - example: `"index.js"`

## Example request

```json
{
  "annotations": {
    "workers/commit_sha": "8b6aeb38455e2f92e170deb46313b90166ccc1e5",
    "workers/message": "Fixed bug.",
    "workers/pull_request_number": "14966",
    "workers/pull_request_title": "Add a cool new feature",
    "workers/pull_request_url": "https://github.com/cloudflare/workers-sdk/pull/14966",
    "workers/repository_url": "https://github.com/cloudflare/workers-sdk",
    "workers/tag": "v1.0.1"
  },
  "assets": {
    "config": {
      "base_path": "/docs/",
      "html_handling": "auto-trailing-slash",
      "not_found_handling": "404-page",
      "run_worker_first": false
    },
    "jwt": "string"
  },
  "bindings": [
    {
      "name": "MY_ENV_VAR",
      "text": "my_data",
      "type": "plain_text"
    }
  ],
  "cache_options": {
    "cross_version_cache": true,
    "enabled": true
  },
  "compatibility_date": "2021-01-01",
  "compatibility_flags": [
    "nodejs_compat"
  ],
  "containers": [
    {
      "class_name": "MyDurableObject"
    }
  ],
  "env": {
    "MY_ENV_VAR": {
      "text": "my_data",
      "type": "plain_text"
    }
  },
  "exports": {
    "Admin": {
      "cache": {
        "enabled": true
      },
      "type": "worker"
    },
    "Counter": {
      "storage": "sqlite",
      "type": "durable-object"
    },
    "OldCounter": {
      "renamed_to": "Counter",
      "state": "renamed",
      "type": "durable-object"
    },
    "default": {
      "cache": {
        "enabled": false
      },
      "type": "worker"
    }
  },
  "limits": {
    "cpu_ms": 50,
    "subrequests": 1000
  },
  "main_module": "index.js",
  "migrations": {
    "new_tag": "v2",
    "old_tag": "v1",
    "deleted_classes": [
      "string"
    ],
    "new_classes": [
      "string"
    ],
    "new_sqlite_classes": [
      "string"
    ],
    "renamed_classes": [
      {
        "from": "string",
        "to": "string"
      }
    ],
    "transferred_classes": [
      {
        "from": "string",
        "from_script": "string",
        "to": "string"
      }
    ]
  },
  "placement": {
    "mode": "smart"
  },
  "usage_model": "standard",
  "modules": [
    {
      "content_base64": "ZXhwb3J0IGRlZmF1bHQgewogIGFzeW5jIGZldGNoKHJlcXVlc3QsIGVudiwgY3R4KSB7CiAgICByZXR1cm4gbmV3IFJlc3BvbnNlKCdIZWxsbyBXb3JsZCEnKQogIH0KfQ==",
      "content_type": "application/javascript+module",
      "name": "index.js"
    }
  ]
}
```

## Request body (application/merge-patch+json)

- `annotations` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations`; object, optional) — Metadata about the deployment.
  - `workers/commit_sha` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations.workers/commit_sha`; string, optional) — Full commit SHA associated with the deployment, detected from the CI environment. Maximum 64 bytes.
    - maxLength: `64` · example: `"8b6aeb38455e2f92e170deb46313b90166ccc1e5"`
  - `workers/message` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations.workers/message`; string, optional) — Human-readable message about the deployment. Truncated to 1000 bytes if longer.
    - maxLength: `1000` · example: `"Fixed bug."`
  - `workers/pull_request_number` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations.workers/pull_request_number`; string, optional) — Number of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 20 bytes.
    - maxLength: `20` · example: `"14966"`
  - `workers/pull_request_title` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations.workers/pull_request_title`; string, optional) — Title of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 512 bytes.
    - maxLength: `512` · example: `"Add a cool new feature"`
  - `workers/pull_request_url` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations.workers/pull_request_url`; string, optional) — URL of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 512 bytes.
    - maxLength: `512` · example: `"https://github.com/cloudflare/workers-sdk/pull/14966"`
  - `workers/repository_url` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations.workers/repository_url`; string, optional) — URL of the source repository the deployment was built from, detected from the CI environment. Maximum 512 bytes.
    - maxLength: `512` · example: `"https://github.com/cloudflare/workers-sdk"`
  - `workers/tag` (`workers.previews.deployments.patchLatest.application-merge-patch-json.annotations.workers/tag`; string, optional) — User-provided identifier for the deployment. Maximum 100 bytes.
    - maxLength: `100` · example: `"v1.0.1"`
- `assets` (`workers.previews.deployments.patchLatest.application-merge-patch-json.assets`; object, optional) — Configuration for assets within a Worker. [`_headers`](https://developers.cloudflare.com/workers/static-assets/headers/#custom-headers) and [`_redirects`](https://developers.cloudflare.com/workers/static-assets/redirects/) files should be included as modules named `_headers` and `_redirects` with content type `text/plain`.
  - `config` (`workers.previews.deployments.patchLatest.application-merge-patch-json.assets.config`; object, optional) — Configuration for assets within a Worker.
    - `base_path` (`workers.previews.deployments.patchLatest.application-merge-patch-json.assets.config.base_path`; string, optional, nullable) — The public URL path prefix under which assets are served. A null request value resets it to `/`; responses represent the root as `/`. All versions in a gradual deployment must use the same canonical value. To change it, first deploy the version containing the change at 100%.
      - default: `"/"` · example: `"/docs/"`
    - `html_handling` (`workers.previews.deployments.patchLatest.application-merge-patch-json.assets.config.html_handling`; string, optional) — Determines the redirects and rewrites of requests for HTML content.
      - one of `"auto-trailing-slash"`, `"force-trailing-slash"`, `"drop-trailing-slash"`, `"none"` · default: `"auto-trailing-slash"` · example: `"auto-trailing-slash"`
    - `not_found_handling` (`workers.previews.deployments.patchLatest.application-merge-patch-json.assets.config.not_found_handling`; string, optional) — Determines the response when a request does not match a static asset, and there is no Worker script.
      - one of `"none"`, `"404-page"`, `"single-page-application"` · default: `"none"` · example: `"404-page"`
    - `run_worker_first` (`workers.previews.deployments.patchLatest.application-merge-patch-json.assets.config.run_worker_first`; one of, optional)
      - default: `false`
      - one of the following:
        - `array<string>` — Contains a list path rules to control routing to either the Worker or assets. Glob (*) and negative (!) rules are supported. Rules must start with either '/' or '!/'. At least one non-negative rule must be provided, and negative rules have higher precedence than non-negative rules.
        - `boolean` — Enables routing to always invoke the Worker script ahead of all requests. When true, this is equivalent to `["/*"]` in the string array version of this field.
  - `jwt` (`workers.previews.deployments.patchLatest.application-merge-patch-json.assets.jwt`; string, optional) — Token provided upon successful upload of all files from a registered manifest.
- `bindings` (`workers.previews.deployments.patchLatest.application-merge-patch-json.bindings`; array\<one of\>, optional) — Bindings attached to the deployment, as an array of objects that each name themselves. An upload can send `env` or `bindings`, and a read returns both. Uploads to a Preview whose parent Worker has a previews base config must use `env`.
  - example: `[{"name":"MY_ENV_VAR","text":"my_data","type":"plain_text"}]`
  - one of the following:
    - `workers_binding_kind_ai` (`ai`)
      - `name` (`workers_binding_kind_ai.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_ai.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ai"`
    - `workers_binding_kind_ai_search` (`ai_search`)
      - `instance_name` (`workers_binding_kind_ai_search.instance_name`; string, required) — The user-chosen instance name. Must exist at deploy time. The worker can search, chat, update, and manage items/jobs on this instance.
        - example: `"cloudflare-blog"`
      - `name` (`workers_binding_kind_ai_search.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_ai_search.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ai_search"`
      - `namespace` (`workers_binding_kind_ai_search.namespace`; string, optional) — The namespace the instance belongs to. Defaults to "default" if omitted. Customers who don't use namespaces can simply omit this field.
        - example: `"production"`
    - `workers_binding_kind_ai_search_namespace` (`ai_search_namespace`)
      - `name` (`workers_binding_kind_ai_search_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_ai_search_namespace.namespace`; string, required) — The user-chosen namespace name. Must exist before deploy -- Wrangler handles auto-creation on deploy failure (R2 bucket pattern). The "default" namespace is auto-created by config-api for new accounts. Grants full access (CRUD + search + chat) to all instances within the namespace.
        - example: `"production"`
      - `type` (`workers_binding_kind_ai_search_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ai_search_namespace"`
    - `workers_binding_kind_analytics_engine` (`analytics_engine`)
      - `dataset` (`workers_binding_kind_analytics_engine.dataset`; string, required) — The name of the dataset to bind to.
        - example: `"some_dataset"`
      - `name` (`workers_binding_kind_analytics_engine.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_analytics_engine.type`; string, required) — The kind of resource that the binding provides.
        - one of `"analytics_engine"`
    - `workers_binding_kind_artifacts` (`artifacts`)
      - `name` (`workers_binding_kind_artifacts.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_artifacts.namespace`; string, required) — The Artifacts namespace exposed to the Worker in the Worker's account. Must be 2-63 characters, start with an ASCII alphanumeric character, contain only ASCII alphanumeric characters, dots, underscores, and hyphens, and must not end with a hyphen. The namespace does not need to be created before binding it.
        - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$` · example: `"agent-workspace"`
      - `type` (`workers_binding_kind_artifacts.type`; string, required) — The kind of resource that the binding provides.
        - one of `"artifacts"`
    - `workers_binding_kind_assets` (`assets`)
      - `name` (`workers_binding_kind_assets.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_assets.type`; string, required) — The kind of resource that the binding provides.
        - one of `"assets"`
    - `workers_binding_kind_browser` (`browser`)
      - `name` (`workers_binding_kind_browser.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_browser.type`; string, required) — The kind of resource that the binding provides.
        - one of `"browser"`
    - `workers_binding_kind_d1` (`d1`)
      - `database_id` (`workers_binding_kind_d1.database_id`; string, required) — Identifier of the D1 database to bind to.
        - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
      - `name` (`workers_binding_kind_d1.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_d1.type`; string, required) — The kind of resource that the binding provides.
        - one of `"d1"`
      - `id` (`workers_binding_kind_d1.id`; string, optional, deprecated) — Identifier of the D1 database to bind to.
        - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
    - `workers_binding_kind_data_blob` (`data_blob`)
      - `name` (`workers_binding_kind_data_blob.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `part` (`workers_binding_kind_data_blob.part`; string, required) — The name of the file containing the data content. Only accepted for `service worker syntax` Workers.
        - example: `"my-module.bin"`
      - `type` (`workers_binding_kind_data_blob.type`; string, required, deprecated) — The kind of resource that the binding provides.
        - one of `"data_blob"`
    - `workers_binding_kind_dispatch_namespace` (`dispatch_namespace`)
      - `name` (`workers_binding_kind_dispatch_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_dispatch_namespace.namespace`; string, required) — The name of the dispatch namespace.
        - example: `"my-namespace"`
      - `type` (`workers_binding_kind_dispatch_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"dispatch_namespace"`
      - `outbound` (`workers_binding_kind_dispatch_namespace.outbound`; object, optional) — Outbound worker.
        - `params` (`workers_binding_kind_dispatch_namespace.outbound.params`; array of object, optional) — Pass information from the Dispatch Worker to the Outbound Worker through the parameters.
          - `name` (`workers_binding_kind_dispatch_namespace.outbound.params.name`; string, required) — Name of the parameter.
            - example: `"customer_name"`
        - `worker` (`workers_binding_kind_dispatch_namespace.outbound.worker`; object, optional) — Outbound worker.
          - `entrypoint` (`workers_binding_kind_dispatch_namespace.outbound.worker.entrypoint`; string, optional) — Entrypoint to invoke on the outbound worker.
          - `environment` (`workers_binding_kind_dispatch_namespace.outbound.worker.environment`; string, optional) — Environment of the outbound worker.
          - `service` (`workers_binding_kind_dispatch_namespace.outbound.worker.service`; string, optional) — Name of the outbound worker.
    - `workers_binding_kind_durable_object_namespace` (`durable_object_namespace`)
      - `name` (`workers_binding_kind_durable_object_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_durable_object_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"durable_object_namespace"`
      - `class_name` (`workers_binding_kind_durable_object_namespace.class_name`; string, optional) — The exported class name of the Durable Object.
        - example: `"MyDurableObject"`
      - `dispatch_namespace` (`workers_binding_kind_durable_object_namespace.dispatch_namespace`; string, optional) — The dispatch namespace the Durable Object script belongs to.
        - example: `"my-dispatch-namespace"`
      - `environment` (`workers_binding_kind_durable_object_namespace.environment`; string, optional) — The environment of the script_name to bind to.
        - example: `"production"`
      - `namespace_id` (`workers_binding_kind_durable_object_namespace.namespace_id`; string, optional) — Namespace identifier tag.
        - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
      - `script_name` (`workers_binding_kind_durable_object_namespace.script_name`; string, optional) — The script where the Durable Object is defined, if it is external to this Worker.
        - example: `"my-other-worker"`
    - `workers_binding_kind_federated_credential` (`federated_credential`)
      - one of the following:
        - `workers_binding_kind_federated_credential_aws`
          - `name` (`workers_binding_kind_federated_credential_aws.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `provider` (`workers_binding_kind_federated_credential_aws.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"aws"`
          - `region` (`workers_binding_kind_federated_credential_aws.region`; string, required) — The AWS region of the STS endpoint that the binding exchanges tokens with.
            - example: `"eu-west-1"`
          - `role_arn` (`workers_binding_kind_federated_credential_aws.role_arn`; string, required) — The IAM role to assume, in the `aws` partition.
            - example: `"arn:aws:iam::123456789012:role/orders-worker"`
          - `type` (`workers_binding_kind_federated_credential_aws.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_aws.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"sts.amazonaws.com"`
        - `workers_binding_kind_federated_credential_gcp`
        - `workers_binding_kind_federated_credential_anthropic`
          - `federation_rule_id` (`workers_binding_kind_federated_credential_anthropic.federation_rule_id`; string, required) — The federation rule to exchange tokens under, starting with `fdrl_`.
            - maxLength: `128` · example: `"fdrl_01AbCdEfGh"`
          - `name` (`workers_binding_kind_federated_credential_anthropic.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `organization_id` (`workers_binding_kind_federated_credential_anthropic.organization_id`; string, required) — The Anthropic organization's UUID, in lowercase.
            - example: `"6b1f7c2e-8d3a-4f5b-9c0d-1e2f3a4b5c6d"`
          - `provider` (`workers_binding_kind_federated_credential_anthropic.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"anthropic"`
          - `type` (`workers_binding_kind_federated_credential_anthropic.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_anthropic.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"https://api.anthropic.com"`
          - `service_account_id` (`workers_binding_kind_federated_credential_anthropic.service_account_id`; string, optional) — The service account the rule targets, starting with `svac_`.
            - maxLength: `128` · example: `"svac_01AbCdEfGh"`
          - `workspace_id` (`workers_binding_kind_federated_credential_anthropic.workspace_id`; string, optional) — The workspace to get credentials for, starting with `wrkspc_`. Required when the rule covers several workspaces.
            - maxLength: `128` · example: `"wrkspc_01AbCdEfGh"`
        - `workers_binding_kind_federated_credential_openai`
          - `identity_provider_id` (`workers_binding_kind_federated_credential_openai.identity_provider_id`; string, required) — The OpenAI workload identity provider that trusts the Worker's issuer.
            - maxLength: `128` · minLength: `1` · example: `"idp_abc123"`
          - `name` (`workers_binding_kind_federated_credential_openai.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `provider` (`workers_binding_kind_federated_credential_openai.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"openai"`
          - `service_account_id` (`workers_binding_kind_federated_credential_openai.service_account_id`; string, required) — The OpenAI service account to get credentials for.
            - maxLength: `128` · minLength: `1` · example: `"svcacct_abc123"`
          - `type` (`workers_binding_kind_federated_credential_openai.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_openai.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"https://api.openai.com/v1"`
        - `workers_binding_kind_federated_credential_azure`
          - `client_id` (`workers_binding_kind_federated_credential_azure.client_id`; string, required) — The application (client) ID of the app registration, a GUID.
            - example: `"11111111-1111-1111-1111-111111111111"`
          - `name` (`workers_binding_kind_federated_credential_azure.name`; string, required) — A JavaScript variable name for the binding.
            - example: `"myBinding"`
          - `provider` (`workers_binding_kind_federated_credential_azure.provider`; string, required) — The provider the binding exchanges credentials with.
            - one of `"azure"`
          - `tenant_id` (`workers_binding_kind_federated_credential_azure.tenant_id`; string, required) — The directory (tenant) ID of the Microsoft Entra tenant, a GUID.
            - example: `"00000000-0000-0000-0000-000000000000"`
          - `type` (`workers_binding_kind_federated_credential_azure.type`; string, required) — The kind of resource that the binding provides.
            - one of `"federated_credential"`
          - `audience` (`workers_binding_kind_federated_credential_azure.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
            - maxLength: `2048` · minLength: `1` · example: `"api://AzureADTokenExchange"`
    - `workers_binding_kind_flagship` (`flagship`)
      - `app_id` (`workers_binding_kind_flagship.app_id`; string, required) — ID of the Flagship app to bind to for feature flag evaluation.
        - maxLength: `128` · example: `"app-12345678-1234-1234-1234-123456789012"`
      - `name` (`workers_binding_kind_flagship.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_flagship.type`; string, required) — The kind of resource that the binding provides.
        - one of `"flagship"`
    - `workers_binding_kind_hyperdrive` (`hyperdrive`)
      - `id` (`workers_binding_kind_hyperdrive.id`; string, required) — Identifier of the Hyperdrive connection to bind to.
        - example: `"57b7076f58be42419276f058a8968187"`
      - `name` (`workers_binding_kind_hyperdrive.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_hyperdrive.type`; string, required) — The kind of resource that the binding provides.
        - one of `"hyperdrive"`
    - `workers_binding_kind_images` (`images`)
      - `name` (`workers_binding_kind_images.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_images.type`; string, required) — The kind of resource that the binding provides.
        - one of `"images"`
    - `workers_binding_kind_inherit` (`inherit`)
      - `name` (`workers_binding_kind_inherit.name`; string, required) — The name of the inherited binding.
        - example: `"MY_BINDING"`
      - `type` (`workers_binding_kind_inherit.type`; string, required) — The kind of resource that the binding provides.
        - one of `"inherit"`
      - `old_name` (`workers_binding_kind_inherit.old_name`; string, optional) — The old name of the inherited binding. If set, the binding will be renamed from `old_name` to `name` in the new version. If not set, the binding will keep the same name between versions.
        - example: `"MY_OLD_BINDING"`
      - `version_id` (`workers_binding_kind_inherit.version_id`; string, optional) — Identifier for the version to inherit the binding from. This can be a version ID, or the literal "latest" to inherit from the most recently uploaded version, which may not be the deployed version. Defaults to "latest". Only the Workers API version endpoints under `/accounts/{account_id}/workers/workers/{worker_id}/versions` accept a version ID. Other endpoints, including script upload and script version upload, accept only "latest" and reject a version ID with error 10057.
        - default: `"latest"` · example: `"latest"`
    - `workers_binding_kind_json` (`json`)
      - `json` (`workers_binding_kind_json.json`; object, required) — JSON data to use.
      - `name` (`workers_binding_kind_json.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_json.type`; string, required) — The kind of resource that the binding provides.
        - one of `"json"`
    - `workers_binding_kind_k2` (`k2`)
      - `name` (`workers_binding_kind_k2.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `stream` (`workers_binding_kind_k2.stream`; string, required) — ID of a K2 stream owned by the account deploying the Worker.
        - pattern: `^[a-f0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
      - `type` (`workers_binding_kind_k2.type`; string, required) — The kind of resource that the binding provides.
        - one of `"k2"`
    - `workers_binding_kind_kv_namespace` (`kv_namespace`)
      - `name` (`workers_binding_kind_kv_namespace.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace_id` (`workers_binding_kind_kv_namespace.namespace_id`; string, required) — Namespace identifier tag.
        - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
      - `type` (`workers_binding_kind_kv_namespace.type`; string, required) — The kind of resource that the binding provides.
        - one of `"kv_namespace"`
    - `workers_binding_kind_media` (`media`)
      - `name` (`workers_binding_kind_media.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_media.type`; string, required) — The kind of resource that the binding provides.
        - one of `"media"`
    - `workers_binding_kind_messaging` (`messaging`)
      - `name` (`workers_binding_kind_messaging.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace` (`workers_binding_kind_messaging.namespace`; string, required) — The Messaging namespace to bind to.
        - example: `"production"`
      - `type` (`workers_binding_kind_messaging.type`; string, required) — The kind of resource that the binding provides.
        - one of `"messaging"`
    - `workers_binding_kind_mtls_certificate` (`mtls_certificate`)
      - `certificate_id` (`workers_binding_kind_mtls_certificate.certificate_id`; string, required) — Identifier of the certificate to bind to.
        - example: `"efwu2n6s-q69d-2kr9-184j-4913e8h391k6"`
      - `name` (`workers_binding_kind_mtls_certificate.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_mtls_certificate.type`; string, required) — The kind of resource that the binding provides.
        - one of `"mtls_certificate"`
    - `workers_binding_kind_oidc_token` (`oidc_token`)
      - `audience` (`workers_binding_kind_oidc_token.audience`; string, required) — The `aud` claim of every token the binding issues: 1 to 2048 printable ASCII characters, with no whitespace.
        - maxLength: `2048` · minLength: `1` · example: `"https://api.example.com"`
      - `name` (`workers_binding_kind_oidc_token.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_oidc_token.type`; string, required) — The kind of resource that the binding provides.
        - one of `"oidc_token"`
      - `alg` (`workers_binding_kind_oidc_token.alg`; string, optional) — The JWS algorithm that signs the tokens. Without it, tokens are signed with `ES256`. Use `RS256` for verifiers, such as Microsoft Entra ID, that accept only RS256.
        - one of `"ES256"`, `"RS256"`
      - `typ` (`workers_binding_kind_oidc_token.typ`; string, optional) — The JWS `typ` header of the tokens. Without it, tokens carry `JWT`. With `oauth-wag+jwt`, each token is a Workload Authorization Grant for an OAuth authorization server, and `audience` must be that server's issuer identifier: an `https` URL with no query, fragment or userinfo.
        - one of `"JWT"`, `"oauth-wag+jwt"`
    - `workers_binding_kind_pipelines` (`pipelines`)
      - `name` (`workers_binding_kind_pipelines.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `pipeline` (`workers_binding_kind_pipelines.pipeline`; string, required) — Name of the Pipeline to bind to.
        - example: `"my-pipeline"`
      - `type` (`workers_binding_kind_pipelines.type`; string, required) — The kind of resource that the binding provides.
        - one of `"pipelines"`
    - `workers_binding_kind_plain_text` (`plain_text`)
      - `name` (`workers_binding_kind_plain_text.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `text` (`workers_binding_kind_plain_text.text`; string, required) — The text value to use.
        - example: `"Hello, world!"`
      - `type` (`workers_binding_kind_plain_text.type`; string, required) — The kind of resource that the binding provides.
        - one of `"plain_text"`
    - `workers_binding_kind_queue` (`queue`)
      - `name` (`workers_binding_kind_queue.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `queue_name` (`workers_binding_kind_queue.queue_name`; string, required) — Name of the Queue to bind to.
        - example: `"my-queue"`
      - `type` (`workers_binding_kind_queue.type`; string, required) — The kind of resource that the binding provides.
        - one of `"queue"`
    - `workers_binding_kind_r2_bucket` (`r2_bucket`)
      - `bucket_name` (`workers_binding_kind_r2_bucket.bucket_name`; string, required) — R2 bucket to bind to.
        - example: `"my-r2-bucket"`
      - `name` (`workers_binding_kind_r2_bucket.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_r2_bucket.type`; string, required) — The kind of resource that the binding provides.
        - one of `"r2_bucket"`
      - `jurisdiction` (`workers_binding_kind_r2_bucket.jurisdiction`; string, optional) — The [jurisdiction](https://developers.cloudflare.com/r2/reference/data-location/#jurisdictional-restrictions) of the R2 bucket.
        - one of `"eu"`, `"fedramp"`, `"fedramp-high"`, `"us"` · example: `"eu"`
    - `workers_binding_kind_ratelimit` (`ratelimit`)
      - `name` (`workers_binding_kind_ratelimit.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `namespace_id` (`workers_binding_kind_ratelimit.namespace_id`; string, required) — Identifier of the rate limit namespace to bind to.
        - example: `"1234"`
      - `simple` (`workers_binding_kind_ratelimit.simple`; object, required) — The rate limit configuration.
        - `limit` (`workers_binding_kind_ratelimit.simple.limit`; number, required) — The limit (requests per period).
          - example: `100`
        - `period` (`workers_binding_kind_ratelimit.simple.period`; integer, required) — The period in seconds.
          - example: `60`
        - `mitigation_timeout` (`workers_binding_kind_ratelimit.simple.mitigation_timeout`; integer, optional) — Duration in seconds to apply the mitigation action after the rate limit is exceeded. Valid values are 0 (disabled), 10, or multiples of 60 up to 86400. Must be greater than or equal to the period when non-zero.
          - example: `60`
      - `type` (`workers_binding_kind_ratelimit.type`; string, required) — The kind of resource that the binding provides.
        - one of `"ratelimit"`
    - `workers_binding_kind_secret_key` (`secret_key`)
      - `algorithm` (`workers_binding_kind_secret_key.algorithm`; object, required) — Algorithm-specific key parameters. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#algorithm).
      - `format` (`workers_binding_kind_secret_key.format`; string, required) — Data format of the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#format).
        - one of `"raw"`, `"pkcs8"`, `"spki"`, `"jwk"` · example: `"raw"`
      - `name` (`workers_binding_kind_secret_key.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_secret_key.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secret_key"`
      - `usages` (`workers_binding_kind_secret_key.usages`; array of string, required) — Allowed operations with the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#keyUsages).
        - one of `"encrypt"`, `"decrypt"`, `"sign"`, `"verify"`, `"deriveKey"`, `"deriveBits"`, `"wrapKey"`, `"unwrapKey"` · example: `["encrypt","decrypt"]`
      - `key_base64` (`workers_binding_kind_secret_key.key_base64`; string, optional) — Base64-encoded key data. Required if `format` is "raw", "pkcs8", or "spki".
      - `key_jwk` (`workers_binding_kind_secret_key.key_jwk`; object, optional) — Key data in [JSON Web Key](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#json_web_key) format. Required if `format` is "jwk".
    - `workers_binding_kind_secret_text` (`secret_text`)
      - `name` (`workers_binding_kind_secret_text.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `text` (`workers_binding_kind_secret_text.text`; string, required) — The secret value to use.
        - example: `"My secret."`
      - `type` (`workers_binding_kind_secret_text.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secret_text"`
    - `workers_binding_kind_secrets_store_secret` (`secrets_store_secret`)
      - `name` (`workers_binding_kind_secrets_store_secret.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `secret_name` (`workers_binding_kind_secrets_store_secret.secret_name`; string, required) — Name of the secret in the store.
        - example: `"my_secret"`
      - `store_id` (`workers_binding_kind_secrets_store_secret.store_id`; string, required) — ID of the store containing the secret.
        - example: `"8c8b1387108e49be85669169793e7bd2"`
      - `type` (`workers_binding_kind_secrets_store_secret.type`; string, required) — The kind of resource that the binding provides.
        - one of `"secrets_store_secret"`
    - `workers_binding_kind_send_email` (`send_email`)
      - `name` (`workers_binding_kind_send_email.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_send_email.type`; string, required) — The kind of resource that the binding provides.
        - one of `"send_email"`
      - `allowed_destination_addresses` (`workers_binding_kind_send_email.allowed_destination_addresses`; array of string, optional) — List of allowed destination addresses.
        - format: `email` · example: `["user1@example.com","user2@example.com"]`
      - `allowed_sender_addresses` (`workers_binding_kind_send_email.allowed_sender_addresses`; array of string, optional) — List of allowed sender addresses.
        - format: `email` · example: `["user1@example.com","user2@example.com"]`
      - `destination_address` (`workers_binding_kind_send_email.destination_address`; string, optional) — Destination address for the email.
        - format: `email` · example: `"user@example.com"`
    - `workers_binding_kind_service` (`service`)
      - `name` (`workers_binding_kind_service.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `service` (`workers_binding_kind_service.service`; string, required) — Name of Worker to bind to.
        - example: `"my-worker"`
      - `type` (`workers_binding_kind_service.type`; string, required) — The kind of resource that the binding provides.
        - one of `"service"`
      - `entrypoint` (`workers_binding_kind_service.entrypoint`; string, optional) — Entrypoint to invoke on the target Worker.
        - example: `"MyHandler"`
      - `environment` (`workers_binding_kind_service.environment`; string, optional) — Optional environment if the Worker utilizes one.
        - default: `"production"` · example: `"production"`
    - `workers_binding_kind_text_blob` (`text_blob`)
      - `name` (`workers_binding_kind_text_blob.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `part` (`workers_binding_kind_text_blob.part`; string, required) — The name of the file containing the text content. Only accepted for `service worker syntax` Workers.
        - example: `"my-module.txt"`
      - `type` (`workers_binding_kind_text_blob.type`; string, required, deprecated) — The kind of resource that the binding provides.
        - one of `"text_blob"`
    - `workers_binding_kind_vectorize` (`vectorize`)
      - `index_name` (`workers_binding_kind_vectorize.index_name`; string, required) — Name of the Vectorize index to bind to.
        - example: `"my-index-name"`
      - `name` (`workers_binding_kind_vectorize.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_vectorize.type`; string, required) — The kind of resource that the binding provides.
        - one of `"vectorize"`
    - `workers_binding_kind_version_metadata` (`version_metadata`)
      - `name` (`workers_binding_kind_version_metadata.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_version_metadata.type`; string, required) — The kind of resource that the binding provides.
        - one of `"version_metadata"`
    - `workers_binding_kind_vpc_network` (`vpc_network`)
      - `name` (`workers_binding_kind_vpc_network.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_vpc_network.type`; string, required) — The kind of resource that the binding provides.
        - one of `"vpc_network"`
      - `identity` (`workers_binding_kind_vpc_network.identity`; string, optional) — Enables Gateway identity for the binding. Requires network_id to be "cf1:network" and cannot be combined with tunnel_id or an explicit "cf1:vnet:<UUID>" network_id.
        - one of `"runtime-email-alpha"`
      - `network_id` (`workers_binding_kind_vpc_network.network_id`; string, optional) — Identifier of the network to bind to. Use "cf1:network" to select the account's default virtual network at runtime, or "cf1:vnet:<UUID>" to select an explicit virtual network in the Worker's account. Mutually exclusive with tunnel_id.
        - example: `"cf1:network"`
      - `tunnel_id` (`workers_binding_kind_vpc_network.tunnel_id`; string, optional) — UUID of the Cloudflare Tunnel to bind to. Mutually exclusive with network_id.
        - example: `"abcd1234-5678-90ef-ghij-klmnopqrstuv"`
    - `workers_binding_kind_vpc_service` (`vpc_service`)
      - `name` (`workers_binding_kind_vpc_service.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `service_id` (`workers_binding_kind_vpc_service.service_id`; string, required) — Identifier of the VPC service to bind to.
        - example: `"8c8b1387108e49be85669169793e7bd2"`
      - `type` (`workers_binding_kind_vpc_service.type`; string, required) — The kind of resource that the binding provides.
        - one of `"vpc_service"`
    - `workers_binding_kind_wasm_module` (`wasm_module`)
      - `name` (`workers_binding_kind_wasm_module.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `part` (`workers_binding_kind_wasm_module.part`; string, required) — The name of the file containing the WebAssembly module content. Only accepted for `service worker syntax` Workers.
        - example: `"my-module.wasm"`
      - `type` (`workers_binding_kind_wasm_module.type`; string, required, deprecated) — The kind of resource that the binding provides.
        - one of `"wasm_module"`
    - `workers_binding_kind_worker_loader` (`worker_loader`)
      - `name` (`workers_binding_kind_worker_loader.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_worker_loader.type`; string, required) — The kind of resource that the binding provides.
        - one of `"worker_loader"`
    - `workers_binding_kind_workflow` (`workflow`)
      - `name` (`workers_binding_kind_workflow.name`; string, required) — A JavaScript variable name for the binding.
        - example: `"myBinding"`
      - `type` (`workers_binding_kind_workflow.type`; string, required) — The kind of resource that the binding provides.
        - one of `"workflow"`
      - `workflow_name` (`workers_binding_kind_workflow.workflow_name`; string, required) — Name of the Workflow to bind to.
        - example: `"my-workflow"`
      - `class_name` (`workers_binding_kind_workflow.class_name`; string, optional) — Class name of the Workflow. Should only be provided if the Workflow belongs to this script.
        - example: `"my-workflow"`
      - `script_name` (`workers_binding_kind_workflow.script_name`; string, optional) — Script name that contains the Workflow. If not provided, defaults to this script name.
        - example: `"my-workflow"`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `object`
    - `Option 41`
  - discriminator: `type`
- `cache_options` (`workers.previews.deployments.patchLatest.application-merge-patch-json.cache_options`; object, optional) — Global CacheW configuration for the Worker. When caching is on, the platform provisions a `cloudflare.app` zone for the Worker. A `type: worker` entry in the `exports` map can override this value for a single entrypoint.
  - `enabled` (`workers.previews.deployments.patchLatest.application-merge-patch-json.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
    - default: `false` · example: `true`
  - `cross_version_cache` (`workers.previews.deployments.patchLatest.application-merge-patch-json.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
    - default: `false` · example: `true`
- `compatibility_date` (`workers.previews.deployments.patchLatest.application-merge-patch-json.compatibility_date`; string, optional) — Date indicating targeted support in the Workers runtime. Backwards incompatible fixes to the runtime following this date will not affect this Worker.
  - example: `"2021-01-01"`
- `compatibility_flags` (`workers.previews.deployments.patchLatest.application-merge-patch-json.compatibility_flags`; array of string, optional) — Flags that enable or disable certain features in the Workers runtime. Used to enable upcoming features or opt in or out of specific changes not included in a `compatibility_date`.
  - default: `[]` · example: `["nodejs_compat"]`
- `containers` (`workers.previews.deployments.patchLatest.application-merge-patch-json.containers`; array of object, optional) — List of containers attached to a Worker. Containers can only be attached to Durable Object classes of this Worker script.
  - example: `[{"class_name":"MyDurableObject"}]`
  - `class_name` (`workers.previews.deployments.patchLatest.application-merge-patch-json.containers.class_name`; string, required) — Select which Durable Object class should get this container attached.
- `env` (`workers.previews.deployments.patchLatest.application-merge-patch-json.env`; map of object, optional) — Bindings attached to the deployment, keyed by binding name. An upload can send `env` or `bindings`, and a read returns both.
  - example: `{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}}`
- `exports` (`workers.previews.deployments.patchLatest.application-merge-patch-json.exports`; map of one of, optional) — Declarative exports for the deployment, including Durable Object classes (with their `storage` backend) and named Worker entrypoints. On reads, tombstoned lifecycle entries are omitted, so only live exports (`created` and `expecting-transfer`) are returned. `exports` and `migrations` are mutually exclusive on upload.
  - example: `{"Admin":{"cache":{"enabled":true},"type":"worker"},"Counter":{"storage":"sqlite","type":"durable-object"},"OldCounter":{"renamed_to":"Counter","state":"renamed","type":"durable-object"},"default":{"cache":{"enabled":false},"type":"worker"}}`
- `limits` (`workers.previews.deployments.patchLatest.application-merge-patch-json.limits`; object, optional) — Resource limits enforced at runtime.
  - `cpu_ms` (`workers.previews.deployments.patchLatest.application-merge-patch-json.limits.cpu_ms`; integer, optional) — CPU time limit in milliseconds.
    - example: `50`
  - `subrequests` (`workers.previews.deployments.patchLatest.application-merge-patch-json.limits.subrequests`; integer, optional) — Subrequest limit per request.
    - example: `1000`
- `main_module` (`workers.previews.deployments.patchLatest.application-merge-patch-json.main_module`; string, optional) — The name of the module that exports a `fetch` handler. Multipart uploads reference the file part by filename.
  - example: `"index.js"`
- `migrations` (`workers.previews.deployments.patchLatest.application-merge-patch-json.migrations`; one of, optional) — Migrations for Durable Objects associated with the deployment. Migrations are applied when the deployment is created.
  - every option has:
    - `new_tag` (`<option>.new_tag`; string, optional) — Tag to set as the latest migration tag.
      - example: `"v2"`
    - `old_tag` (`<option>.old_tag`; string, optional) — Tag used to verify against the latest migration tag for this Worker. If they don't match, the upload is rejected.
      - example: `"v1"`
  - one of the following, each adding:
    - `workers_single_step_migrations`
      - `deleted_classes` (`workers_single_step_migrations.deleted_classes`; array of string, optional) — A list of classes to delete Durable Object namespaces from.
      - `new_classes` (`workers_single_step_migrations.new_classes`; array of string, optional) — A list of classes to create Durable Object namespaces from.
      - `new_sqlite_classes` (`workers_single_step_migrations.new_sqlite_classes`; array of string, optional) — A list of classes to create Durable Object namespaces with SQLite from.
      - `renamed_classes` (`workers_single_step_migrations.renamed_classes`; array of object, optional) — A list of classes with Durable Object namespaces that were renamed.
        - `from` (`workers_single_step_migrations.renamed_classes.from`; string, optional)
        - `to` (`workers_single_step_migrations.renamed_classes.to`; string, optional)
      - `transferred_classes` (`workers_single_step_migrations.transferred_classes`; array of object, optional) — A list of transfers for Durable Object namespaces from a different Worker and class to a class defined in this Worker.
        - `from` (`workers_single_step_migrations.transferred_classes.from`; string, optional)
        - `from_script` (`workers_single_step_migrations.transferred_classes.from_script`; string, optional)
        - `to` (`workers_single_step_migrations.transferred_classes.to`; string, optional)
    - `workers_multiple_step_migrations`
      - `steps` (`workers_multiple_step_migrations.steps`; array of object, optional) — Migrations to apply in order.
        - `deleted_classes` (`workers_multiple_step_migrations.steps.deleted_classes`; array of string, optional) — A list of classes to delete Durable Object namespaces from.
        - `new_classes` (`workers_multiple_step_migrations.steps.new_classes`; array of string, optional) — A list of classes to create Durable Object namespaces from.
        - `new_sqlite_classes` (`workers_multiple_step_migrations.steps.new_sqlite_classes`; array of string, optional) — A list of classes to create Durable Object namespaces with SQLite from.
        - `renamed_classes` (`workers_multiple_step_migrations.steps.renamed_classes`; array of object, optional) — A list of classes with Durable Object namespaces that were renamed.
          - `from` (`workers_multiple_step_migrations.steps.renamed_classes.from`; string, optional)
          - `to` (`workers_multiple_step_migrations.steps.renamed_classes.to`; string, optional)
        - `transferred_classes` (`workers_multiple_step_migrations.steps.transferred_classes`; array of object, optional) — A list of transfers for Durable Object namespaces from a different Worker and class to a class defined in this Worker.
          - `from` (`workers_multiple_step_migrations.steps.transferred_classes.from`; string, optional)
          - `from_script` (`workers_multiple_step_migrations.steps.transferred_classes.from_script`; string, optional)
          - `to` (`workers_multiple_step_migrations.steps.transferred_classes.to`; string, optional)
- `placement` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement`; workers\_placement\_info\_no\_status, optional) — Configuration for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement). Specify mode='smart' for Smart Placement, or one of region/hostname/host.
  - one of the following:
    - `object`
      - `mode` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
        - one of `"smart"`
    - `object`
      - `region` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
        - example: `"aws:us-east-1"`
    - `object`
      - `hostname` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
        - example: `"api.example.com"`
    - `object`
      - `host` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.4.host`; string, required) — TCP host and port for targeted placement.
        - example: `"db.example.com:5432"`
    - `object`
      - `mode` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.5.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
      - `region` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
        - example: `"aws:us-east-1"`
    - `object`
      - `hostname` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
        - example: `"api.example.com"`
      - `mode` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.6.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
    - `object`
      - `host` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.7.host`; string, required) — TCP host and port for targeted placement.
        - example: `"db.example.com:5432"`
      - `mode` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.7.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
    - `object`
      - `mode` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.8.mode`; string, required) — Targeted placement mode.
        - one of `"targeted"`
      - `target` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
        - one of the following:
          - `object`
            - `region` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
              - example: `"aws:us-east-1"`
          - `object`
            - `hostname` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
              - example: `"api.example.com"`
          - `object`
            - `host` (`workers.previews.deployments.patchLatest.application-merge-patch-json.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
              - example: `"db.example.com:5432"`
- `usage_model` (`workers.previews.deployments.patchLatest.application-merge-patch-json.usage_model`; string, optional, deprecated) — Usage model for the deployment.
  - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`
- `modules` (`workers.previews.deployments.patchLatest.application-merge-patch-json.modules`; array of object, optional) — Code, sourcemaps, and other content used at runtime. Source maps use content type `application/source-map`. Responses include them only when requested with `include=modules,sourcemaps`. Workers stores the source map fields used to remap stack traces, so a returned source map is equivalent to the uploaded file but not byte-identical.
  - `content_base64` (`workers.previews.deployments.patchLatest.application-merge-patch-json.modules.content_base64`; string, required) — The base64-encoded module content.
    - format: `byte` · example: `"ZXhwb3J0IGRlZmF1bHQgewogIGFzeW5jIGZldGNoKHJlcXVlc3QsIGVudiwgY3R4KSB7CiAgICByZXR1cm4gbmV3IFJlc3BvbnNlKCdIZWxsbyBXb3JsZCEnKQogIH0KfQ=="`
  - `content_type` (`workers.previews.deployments.patchLatest.application-merge-patch-json.modules.content_type`; string, required) — The content type of the module.
    - example: `"application/javascript+module"`
  - `name` (`workers.previews.deployments.patchLatest.application-merge-patch-json.modules.name`; string, required) — The name of the module.
    - example: `"index.js"`

### Example

```json
{
  "annotations": {
    "workers/commit_sha": "8b6aeb38455e2f92e170deb46313b90166ccc1e5",
    "workers/message": "Fixed bug.",
    "workers/pull_request_number": "14966",
    "workers/pull_request_title": "Add a cool new feature",
    "workers/pull_request_url": "https://github.com/cloudflare/workers-sdk/pull/14966",
    "workers/repository_url": "https://github.com/cloudflare/workers-sdk",
    "workers/tag": "v1.0.1"
  },
  "assets": {
    "config": {
      "base_path": "/docs/",
      "html_handling": "auto-trailing-slash",
      "not_found_handling": "404-page",
      "run_worker_first": false
    },
    "jwt": "string"
  },
  "bindings": [
    {
      "name": "MY_ENV_VAR",
      "text": "my_data",
      "type": "plain_text"
    }
  ],
  "cache_options": {
    "cross_version_cache": true,
    "enabled": true
  },
  "compatibility_date": "2021-01-01",
  "compatibility_flags": [
    "nodejs_compat"
  ],
  "containers": [
    {
      "class_name": "MyDurableObject"
    }
  ],
  "env": {
    "MY_ENV_VAR": {
      "text": "my_data",
      "type": "plain_text"
    }
  },
  "exports": {
    "Admin": {
      "cache": {
        "enabled": true
      },
      "type": "worker"
    },
    "Counter": {
      "storage": "sqlite",
      "type": "durable-object"
    },
    "OldCounter": {
      "renamed_to": "Counter",
      "state": "renamed",
      "type": "durable-object"
    },
    "default": {
      "cache": {
        "enabled": false
      },
      "type": "worker"
    }
  },
  "limits": {
    "cpu_ms": 50,
    "subrequests": 1000
  },
  "main_module": "index.js",
  "migrations": {
    "new_tag": "v2",
    "old_tag": "v1",
    "deleted_classes": [
      "string"
    ],
    "new_classes": [
      "string"
    ],
    "new_sqlite_classes": [
      "string"
    ],
    "renamed_classes": [
      {
        "from": "string",
        "to": "string"
      }
    ],
    "transferred_classes": [
      {
        "from": "string",
        "from_script": "string",
        "to": "string"
      }
    ]
  },
  "placement": {
    "mode": "smart"
  },
  "usage_model": "standard",
  "modules": [
    {
      "content_base64": "ZXhwb3J0IGRlZmF1bHQgewogIGFzeW5jIGZldGNoKHJlcXVlc3QsIGVudiwgY3R4KSB7CiAgICByZXR1cm4gbmV3IFJlc3BvbnNlKCdIZWxsbyBXb3JsZCEnKQogIH0KfQ==",
      "content_type": "application/javascript+module",
      "name": "index.js"
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/previews/$PREVIEW_ID/deployments/latest \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bindings":[{"name":"MY_ENV_VAR","text":"my_data","type":"plain_text"}],"compatibility_date":"2021-01-01","compatibility_flags":["nodejs_compat"],"containers":[{"class_name":"MyDurableObject"}],"env":{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}},"exports":{"Admin":{"cache":{"enabled":true},"type":"worker"},"Counter":{"storage":"sqlite","type":"durable-object"},"OldCounter":{"renamed_to":"Counter","state":"renamed","type":"durable-object"},"default":{"cache":{"enabled":false},"type":"worker"}},"main_module":"index.js","usage_model":"standard"}'
```

## Responses

### 200

Patch Preview Deployment success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "annotations": {
      "workers/commit_sha": "8b6aeb38455e2f92e170deb46313b90166ccc1e5",
      "workers/message": "Fixed bug.",
      "workers/pull_request_number": "14966",
      "workers/pull_request_title": "Add a cool new feature",
      "workers/pull_request_url": "https://github.com/cloudflare/workers-sdk/pull/14966",
      "workers/repository_url": "https://github.com/cloudflare/workers-sdk",
      "workers/tag": "v1.0.1",
      "workers/triggered_by": "create_preview_deployment_api"
    },
    "assets": {
      "config": {
        "base_path": "/docs/",
        "html_handling": "auto-trailing-slash",
        "not_found_handling": "404-page",
        "run_worker_first": false
      },
      "jwt": "string"
    },
    "bindings": [
      {
        "name": "MY_ENV_VAR",
        "text": "my_data",
        "type": "plain_text"
      }
    ],
    "cache_options": {
      "cross_version_cache": true,
      "enabled": true
    },
    "compatibility_date": "2021-01-01",
    "compatibility_flags": [
      "nodejs_compat"
    ],
    "containers": [
      {
        "class_name": "MyDurableObject"
      }
    ],
    "env": {
      "MY_ENV_VAR": {
        "text": "my_data",
        "type": "plain_text"
      }
    },
    "exports": {
      "Admin": {
        "cache": {
          "enabled": true
        },
        "type": "worker"
      },
      "Counter": {
        "storage": "sqlite",
        "type": "durable-object"
      },
      "OldCounter": {
        "renamed_to": "Counter",
        "state": "renamed",
        "type": "durable-object"
      },
      "default": {
        "cache": {
          "enabled": false
        },
        "type": "worker"
      }
    },
    "limits": {
      "cpu_ms": 50,
      "subrequests": 1000
    },
    "main_module": "index.js",
    "migrations": {},
    "placement": {
      "mode": "smart"
    },
    "usage_model": "standard",
    "modules": [
      {
        "content_base64": "ZXhwb3J0IGRlZmF1bHQgewogIGFzeW5jIGZldGNoKHJlcXVlc3QsIGVudiwgY3R4KSB7CiAgICByZXR1cm4gbmV3IFJlc3BvbnNlKCdIZWxsbyBXb3JsZCEnKQogIH0KfQ==",
        "content_type": "application/javascript+module",
        "name": "index.js"
      }
    ],
    "author_email": "string",
    "author_id": "string",
    "created_on": "2019-08-24T14:15:22Z",
    "exports_reconciliation": {
      "created": [
        "string"
      ],
      "deleted": [
        "string"
      ],
      "info": [
        {
          "class": "string",
          "message": "string",
          "namespace_id": "be493771-41ca-4fe5-8001-a41a148c3359",
          "referencing_scripts": [
            "string"
          ],
          "scenario": "code_class_not_in_exports"
        }
      ],
      "removable_entries": [
        "string"
      ],
      "renamed": [
        {
          "from": "string",
          "to": "string"
        }
      ],
      "transfer_pending": [
        {
          "class": "string",
          "from": "string"
        }
      ],
      "transferred": [
        {
          "class": "string",
          "phase": "committed",
          "to": "string"
        }
      ],
      "updated": [
        "string"
      ],
      "warnings": [
        {
          "class": "string",
          "message": "string",
          "namespace_id": "be493771-41ca-4fe5-8001-a41a148c3359",
          "scenario": "code_class_not_in_exports"
        }
      ]
    },
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "migration_tag": "v1",
    "number": 0,
    "source": "wrangler",
    "startup_time_ms": 10,
    "urls": [
      "https://9387e76d-my-preview.my-subdomain.workers.dev"
    ]
  }
}
```

- `errors` (`workers.previews.deployments.patchLatest.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.deployments.patchLatest.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.deployments.patchLatest.response.200.errors.message`; string, required)
  - `documentation_url` (`workers.previews.deployments.patchLatest.response.200.errors.documentation_url`; string, optional)
  - `source` (`workers.previews.deployments.patchLatest.response.200.errors.source`; object, optional)
    - `pointer` (`workers.previews.deployments.patchLatest.response.200.errors.source.pointer`; string, optional)
- `messages` (`workers.previews.deployments.patchLatest.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.deployments.patchLatest.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.deployments.patchLatest.response.200.messages.message`; string, required)
  - `documentation_url` (`workers.previews.deployments.patchLatest.response.200.messages.documentation_url`; string, optional)
  - `source` (`workers.previews.deployments.patchLatest.response.200.messages.source`; object, optional)
    - `pointer` (`workers.previews.deployments.patchLatest.response.200.messages.source.pointer`; string, optional)
- `success` (`workers.previews.deployments.patchLatest.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers.previews.deployments.patchLatest.response.200.result`; object, required) — Preview deployment configuration with base64-encoded modules.
  - `author_email` (`workers.previews.deployments.patchLatest.response.200.result.author_email`; string, required) — Email of the user who created the deployment. May be empty for deployments created using an API token.
  - `author_id` (`workers.previews.deployments.patchLatest.response.200.result.author_id`; string, required) — Identifier of the user who created the deployment.
  - `created_on` (`workers.previews.deployments.patchLatest.response.200.result.created_on`; string, required) — When the deployment was created.
    - format: `date-time`
  - `id` (`workers.previews.deployments.patchLatest.response.200.result.id`; string, required) — Deployment identifier.
    - format: `uuid`
  - `number` (`workers.previews.deployments.patchLatest.response.200.result.number`; integer, required) — The integer deployment number, starting from one.
  - `urls` (`workers.previews.deployments.patchLatest.response.200.result.urls`; array of string, required) — All routable URLs that always point to this deployment.
    - format: `uri` · example: `["https://9387e76d-my-preview.my-subdomain.workers.dev"]`
  - `annotations` (`workers.previews.deployments.patchLatest.response.200.result.annotations`; object, optional) — Metadata about the deployment.
    - `workers/commit_sha` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/commit_sha`; string, optional) — Full commit SHA associated with the deployment, detected from the CI environment. Maximum 64 bytes.
      - maxLength: `64` · example: `"8b6aeb38455e2f92e170deb46313b90166ccc1e5"`
    - `workers/message` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/message`; string, optional) — Human-readable message about the deployment. Truncated to 1000 bytes if longer.
      - maxLength: `1000` · example: `"Fixed bug."`
    - `workers/pull_request_number` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/pull_request_number`; string, optional) — Number of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 20 bytes.
      - maxLength: `20` · example: `"14966"`
    - `workers/pull_request_title` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/pull_request_title`; string, optional) — Title of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 512 bytes.
      - maxLength: `512` · example: `"Add a cool new feature"`
    - `workers/pull_request_url` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/pull_request_url`; string, optional) — URL of the pull or merge request associated with the deployment, detected from the CI environment. Maximum 512 bytes.
      - maxLength: `512` · example: `"https://github.com/cloudflare/workers-sdk/pull/14966"`
    - `workers/repository_url` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/repository_url`; string, optional) — URL of the source repository the deployment was built from, detected from the CI environment. Maximum 512 bytes.
      - maxLength: `512` · example: `"https://github.com/cloudflare/workers-sdk"`
    - `workers/tag` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/tag`; string, optional) — User-provided identifier for the deployment. Maximum 100 bytes.
      - maxLength: `100` · example: `"v1.0.1"`
    - `workers/triggered_by` (`workers.previews.deployments.patchLatest.response.200.result.annotations.workers/triggered_by`; string, optional) — Operation that triggered the creation of the deployment.
      - example: `"create_preview_deployment_api"`
  - `assets` (`workers.previews.deployments.patchLatest.response.200.result.assets`; object, optional) — Configuration for assets within a Worker. [`_headers`](https://developers.cloudflare.com/workers/static-assets/headers/#custom-headers) and [`_redirects`](https://developers.cloudflare.com/workers/static-assets/redirects/) files should be included as modules named `_headers` and `_redirects` with content type `text/plain`.
    - `config` (`workers.previews.deployments.patchLatest.response.200.result.assets.config`; object, optional) — Configuration for assets within a Worker.
      - `base_path` (`workers.previews.deployments.patchLatest.response.200.result.assets.config.base_path`; string, optional, nullable) — The public URL path prefix under which assets are served. A null request value resets it to `/`; responses represent the root as `/`. All versions in a gradual deployment must use the same canonical value. To change it, first deploy the version containing the change at 100%.
        - default: `"/"` · example: `"/docs/"`
      - `html_handling` (`workers.previews.deployments.patchLatest.response.200.result.assets.config.html_handling`; string, optional) — Determines the redirects and rewrites of requests for HTML content.
        - one of `"auto-trailing-slash"`, `"force-trailing-slash"`, `"drop-trailing-slash"`, `"none"` · default: `"auto-trailing-slash"` · example: `"auto-trailing-slash"`
      - `not_found_handling` (`workers.previews.deployments.patchLatest.response.200.result.assets.config.not_found_handling`; string, optional) — Determines the response when a request does not match a static asset, and there is no Worker script.
        - one of `"none"`, `"404-page"`, `"single-page-application"` · default: `"none"` · example: `"404-page"`
      - `run_worker_first` (`workers.previews.deployments.patchLatest.response.200.result.assets.config.run_worker_first`; one of, optional)
        - default: `false`
        - one of the following:
          - `array<string>` — Contains a list path rules to control routing to either the Worker or assets. Glob (*) and negative (!) rules are supported. Rules must start with either '/' or '!/'. At least one non-negative rule must be provided, and negative rules have higher precedence than non-negative rules.
          - `boolean` — Enables routing to always invoke the Worker script ahead of all requests. When true, this is equivalent to `["/*"]` in the string array version of this field.
    - `jwt` (`workers.previews.deployments.patchLatest.response.200.result.assets.jwt`; string, optional) — Token provided upon successful upload of all files from a registered manifest.
  - `bindings` (`workers.previews.deployments.patchLatest.response.200.result.bindings`; array\<one of\>, optional) — Bindings attached to the deployment, as an array of objects that each name themselves. An upload can send `env` or `bindings`, and a read returns both. Uploads to a Preview whose parent Worker has a previews base config must use `env`.
    - example: `[{"name":"MY_ENV_VAR","text":"my_data","type":"plain_text"}]`
    - one of the following:
      - `workers_binding_kind_ai` (`ai`)
        - `name` (`workers_binding_kind_ai.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_ai.type`; string, required) — The kind of resource that the binding provides.
          - one of `"ai"`
      - `workers_binding_kind_ai_search` (`ai_search`)
        - `instance_name` (`workers_binding_kind_ai_search.instance_name`; string, required) — The user-chosen instance name. Must exist at deploy time. The worker can search, chat, update, and manage items/jobs on this instance.
          - example: `"cloudflare-blog"`
        - `name` (`workers_binding_kind_ai_search.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_ai_search.type`; string, required) — The kind of resource that the binding provides.
          - one of `"ai_search"`
        - `namespace` (`workers_binding_kind_ai_search.namespace`; string, optional) — The namespace the instance belongs to. Defaults to "default" if omitted. Customers who don't use namespaces can simply omit this field.
          - example: `"production"`
      - `workers_binding_kind_ai_search_namespace` (`ai_search_namespace`)
        - `name` (`workers_binding_kind_ai_search_namespace.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `namespace` (`workers_binding_kind_ai_search_namespace.namespace`; string, required) — The user-chosen namespace name. Must exist before deploy -- Wrangler handles auto-creation on deploy failure (R2 bucket pattern). The "default" namespace is auto-created by config-api for new accounts. Grants full access (CRUD + search + chat) to all instances within the namespace.
          - example: `"production"`
        - `type` (`workers_binding_kind_ai_search_namespace.type`; string, required) — The kind of resource that the binding provides.
          - one of `"ai_search_namespace"`
      - `workers_binding_kind_analytics_engine` (`analytics_engine`)
        - `dataset` (`workers_binding_kind_analytics_engine.dataset`; string, required) — The name of the dataset to bind to.
          - example: `"some_dataset"`
        - `name` (`workers_binding_kind_analytics_engine.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_analytics_engine.type`; string, required) — The kind of resource that the binding provides.
          - one of `"analytics_engine"`
      - `workers_binding_kind_artifacts` (`artifacts`)
        - `name` (`workers_binding_kind_artifacts.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `namespace` (`workers_binding_kind_artifacts.namespace`; string, required) — The Artifacts namespace exposed to the Worker in the Worker's account. Must be 2-63 characters, start with an ASCII alphanumeric character, contain only ASCII alphanumeric characters, dots, underscores, and hyphens, and must not end with a hyphen. The namespace does not need to be created before binding it.
          - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$` · example: `"agent-workspace"`
        - `type` (`workers_binding_kind_artifacts.type`; string, required) — The kind of resource that the binding provides.
          - one of `"artifacts"`
      - `workers_binding_kind_assets` (`assets`)
        - `name` (`workers_binding_kind_assets.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_assets.type`; string, required) — The kind of resource that the binding provides.
          - one of `"assets"`
      - `workers_binding_kind_browser` (`browser`)
        - `name` (`workers_binding_kind_browser.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_browser.type`; string, required) — The kind of resource that the binding provides.
          - one of `"browser"`
      - `workers_binding_kind_d1` (`d1`)
        - `database_id` (`workers_binding_kind_d1.database_id`; string, required) — Identifier of the D1 database to bind to.
          - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
        - `name` (`workers_binding_kind_d1.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_d1.type`; string, required) — The kind of resource that the binding provides.
          - one of `"d1"`
        - `id` (`workers_binding_kind_d1.id`; string, optional, deprecated) — Identifier of the D1 database to bind to.
          - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
      - `workers_binding_kind_data_blob` (`data_blob`)
        - `name` (`workers_binding_kind_data_blob.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `part` (`workers_binding_kind_data_blob.part`; string, required) — The name of the file containing the data content. Only accepted for `service worker syntax` Workers.
          - example: `"my-module.bin"`
        - `type` (`workers_binding_kind_data_blob.type`; string, required, deprecated) — The kind of resource that the binding provides.
          - one of `"data_blob"`
      - `workers_binding_kind_dispatch_namespace` (`dispatch_namespace`)
        - `name` (`workers_binding_kind_dispatch_namespace.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `namespace` (`workers_binding_kind_dispatch_namespace.namespace`; string, required) — The name of the dispatch namespace.
          - example: `"my-namespace"`
        - `type` (`workers_binding_kind_dispatch_namespace.type`; string, required) — The kind of resource that the binding provides.
          - one of `"dispatch_namespace"`
        - `outbound` (`workers_binding_kind_dispatch_namespace.outbound`; object, optional) — Outbound worker.
          - `params` (`workers_binding_kind_dispatch_namespace.outbound.params`; array of object, optional) — Pass information from the Dispatch Worker to the Outbound Worker through the parameters.
            - `name` (`workers_binding_kind_dispatch_namespace.outbound.params.name`; string, required) — Name of the parameter.
              - example: `"customer_name"`
          - `worker` (`workers_binding_kind_dispatch_namespace.outbound.worker`; object, optional) — Outbound worker.
            - `entrypoint` (`workers_binding_kind_dispatch_namespace.outbound.worker.entrypoint`; string, optional) — Entrypoint to invoke on the outbound worker.
            - `environment` (`workers_binding_kind_dispatch_namespace.outbound.worker.environment`; string, optional) — Environment of the outbound worker.
            - `service` (`workers_binding_kind_dispatch_namespace.outbound.worker.service`; string, optional) — Name of the outbound worker.
      - `workers_binding_kind_durable_object_namespace` (`durable_object_namespace`)
        - `name` (`workers_binding_kind_durable_object_namespace.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_durable_object_namespace.type`; string, required) — The kind of resource that the binding provides.
          - one of `"durable_object_namespace"`
        - `class_name` (`workers_binding_kind_durable_object_namespace.class_name`; string, optional) — The exported class name of the Durable Object.
          - example: `"MyDurableObject"`
        - `dispatch_namespace` (`workers_binding_kind_durable_object_namespace.dispatch_namespace`; string, optional) — The dispatch namespace the Durable Object script belongs to.
          - example: `"my-dispatch-namespace"`
        - `environment` (`workers_binding_kind_durable_object_namespace.environment`; string, optional) — The environment of the script_name to bind to.
          - example: `"production"`
        - `namespace_id` (`workers_binding_kind_durable_object_namespace.namespace_id`; string, optional) — Namespace identifier tag.
          - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
        - `script_name` (`workers_binding_kind_durable_object_namespace.script_name`; string, optional) — The script where the Durable Object is defined, if it is external to this Worker.
          - example: `"my-other-worker"`
      - `workers_binding_kind_federated_credential` (`federated_credential`)
        - one of the following:
          - `workers_binding_kind_federated_credential_aws`
            - `name` (`workers_binding_kind_federated_credential_aws.name`; string, required) — A JavaScript variable name for the binding.
              - example: `"myBinding"`
            - `provider` (`workers_binding_kind_federated_credential_aws.provider`; string, required) — The provider the binding exchanges credentials with.
              - one of `"aws"`
            - `region` (`workers_binding_kind_federated_credential_aws.region`; string, required) — The AWS region of the STS endpoint that the binding exchanges tokens with.
              - example: `"eu-west-1"`
            - `role_arn` (`workers_binding_kind_federated_credential_aws.role_arn`; string, required) — The IAM role to assume, in the `aws` partition.
              - example: `"arn:aws:iam::123456789012:role/orders-worker"`
            - `type` (`workers_binding_kind_federated_credential_aws.type`; string, required) — The kind of resource that the binding provides.
              - one of `"federated_credential"`
            - `audience` (`workers_binding_kind_federated_credential_aws.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
              - maxLength: `2048` · minLength: `1` · example: `"sts.amazonaws.com"`
          - `workers_binding_kind_federated_credential_gcp`
          - `workers_binding_kind_federated_credential_anthropic`
            - `federation_rule_id` (`workers_binding_kind_federated_credential_anthropic.federation_rule_id`; string, required) — The federation rule to exchange tokens under, starting with `fdrl_`.
              - maxLength: `128` · example: `"fdrl_01AbCdEfGh"`
            - `name` (`workers_binding_kind_federated_credential_anthropic.name`; string, required) — A JavaScript variable name for the binding.
              - example: `"myBinding"`
            - `organization_id` (`workers_binding_kind_federated_credential_anthropic.organization_id`; string, required) — The Anthropic organization's UUID, in lowercase.
              - example: `"6b1f7c2e-8d3a-4f5b-9c0d-1e2f3a4b5c6d"`
            - `provider` (`workers_binding_kind_federated_credential_anthropic.provider`; string, required) — The provider the binding exchanges credentials with.
              - one of `"anthropic"`
            - `type` (`workers_binding_kind_federated_credential_anthropic.type`; string, required) — The kind of resource that the binding provides.
              - one of `"federated_credential"`
            - `audience` (`workers_binding_kind_federated_credential_anthropic.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
              - maxLength: `2048` · minLength: `1` · example: `"https://api.anthropic.com"`
            - `service_account_id` (`workers_binding_kind_federated_credential_anthropic.service_account_id`; string, optional) — The service account the rule targets, starting with `svac_`.
              - maxLength: `128` · example: `"svac_01AbCdEfGh"`
            - `workspace_id` (`workers_binding_kind_federated_credential_anthropic.workspace_id`; string, optional) — The workspace to get credentials for, starting with `wrkspc_`. Required when the rule covers several workspaces.
              - maxLength: `128` · example: `"wrkspc_01AbCdEfGh"`
          - `workers_binding_kind_federated_credential_openai`
            - `identity_provider_id` (`workers_binding_kind_federated_credential_openai.identity_provider_id`; string, required) — The OpenAI workload identity provider that trusts the Worker's issuer.
              - maxLength: `128` · minLength: `1` · example: `"idp_abc123"`
            - `name` (`workers_binding_kind_federated_credential_openai.name`; string, required) — A JavaScript variable name for the binding.
              - example: `"myBinding"`
            - `provider` (`workers_binding_kind_federated_credential_openai.provider`; string, required) — The provider the binding exchanges credentials with.
              - one of `"openai"`
            - `service_account_id` (`workers_binding_kind_federated_credential_openai.service_account_id`; string, required) — The OpenAI service account to get credentials for.
              - maxLength: `128` · minLength: `1` · example: `"svcacct_abc123"`
            - `type` (`workers_binding_kind_federated_credential_openai.type`; string, required) — The kind of resource that the binding provides.
              - one of `"federated_credential"`
            - `audience` (`workers_binding_kind_federated_credential_openai.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
              - maxLength: `2048` · minLength: `1` · example: `"https://api.openai.com/v1"`
          - `workers_binding_kind_federated_credential_azure`
            - `client_id` (`workers_binding_kind_federated_credential_azure.client_id`; string, required) — The application (client) ID of the app registration, a GUID.
              - example: `"11111111-1111-1111-1111-111111111111"`
            - `name` (`workers_binding_kind_federated_credential_azure.name`; string, required) — A JavaScript variable name for the binding.
              - example: `"myBinding"`
            - `provider` (`workers_binding_kind_federated_credential_azure.provider`; string, required) — The provider the binding exchanges credentials with.
              - one of `"azure"`
            - `tenant_id` (`workers_binding_kind_federated_credential_azure.tenant_id`; string, required) — The directory (tenant) ID of the Microsoft Entra tenant, a GUID.
              - example: `"00000000-0000-0000-0000-000000000000"`
            - `type` (`workers_binding_kind_federated_credential_azure.type`; string, required) — The kind of resource that the binding provides.
              - one of `"federated_credential"`
            - `audience` (`workers_binding_kind_federated_credential_azure.audience`; string, optional) — The `aud` claim of the token exchanged at the provider: 1 to 2048 printable ASCII characters, with no whitespace. Without it, the provider's usual audience is used, and reads always return the audience in effect.
              - maxLength: `2048` · minLength: `1` · example: `"api://AzureADTokenExchange"`
      - `workers_binding_kind_flagship` (`flagship`)
        - `app_id` (`workers_binding_kind_flagship.app_id`; string, required) — ID of the Flagship app to bind to for feature flag evaluation.
          - maxLength: `128` · example: `"app-12345678-1234-1234-1234-123456789012"`
        - `name` (`workers_binding_kind_flagship.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_flagship.type`; string, required) — The kind of resource that the binding provides.
          - one of `"flagship"`
      - `workers_binding_kind_hyperdrive` (`hyperdrive`)
        - `id` (`workers_binding_kind_hyperdrive.id`; string, required) — Identifier of the Hyperdrive connection to bind to.
          - example: `"57b7076f58be42419276f058a8968187"`
        - `name` (`workers_binding_kind_hyperdrive.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_hyperdrive.type`; string, required) — The kind of resource that the binding provides.
          - one of `"hyperdrive"`
      - `workers_binding_kind_images` (`images`)
        - `name` (`workers_binding_kind_images.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_images.type`; string, required) — The kind of resource that the binding provides.
          - one of `"images"`
      - `workers_binding_kind_inherit` (`inherit`)
        - `name` (`workers_binding_kind_inherit.name`; string, required) — The name of the inherited binding.
          - example: `"MY_BINDING"`
        - `type` (`workers_binding_kind_inherit.type`; string, required) — The kind of resource that the binding provides.
          - one of `"inherit"`
        - `old_name` (`workers_binding_kind_inherit.old_name`; string, optional) — The old name of the inherited binding. If set, the binding will be renamed from `old_name` to `name` in the new version. If not set, the binding will keep the same name between versions.
          - example: `"MY_OLD_BINDING"`
        - `version_id` (`workers_binding_kind_inherit.version_id`; string, optional) — Identifier for the version to inherit the binding from. This can be a version ID, or the literal "latest" to inherit from the most recently uploaded version, which may not be the deployed version. Defaults to "latest". Only the Workers API version endpoints under `/accounts/{account_id}/workers/workers/{worker_id}/versions` accept a version ID. Other endpoints, including script upload and script version upload, accept only "latest" and reject a version ID with error 10057.
          - default: `"latest"` · example: `"latest"`
      - `workers_binding_kind_json` (`json`)
        - `json` (`workers_binding_kind_json.json`; object, required) — JSON data to use.
        - `name` (`workers_binding_kind_json.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_json.type`; string, required) — The kind of resource that the binding provides.
          - one of `"json"`
      - `workers_binding_kind_k2` (`k2`)
        - `name` (`workers_binding_kind_k2.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `stream` (`workers_binding_kind_k2.stream`; string, required) — ID of a K2 stream owned by the account deploying the Worker.
          - pattern: `^[a-f0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
        - `type` (`workers_binding_kind_k2.type`; string, required) — The kind of resource that the binding provides.
          - one of `"k2"`
      - `workers_binding_kind_kv_namespace` (`kv_namespace`)
        - `name` (`workers_binding_kind_kv_namespace.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `namespace_id` (`workers_binding_kind_kv_namespace.namespace_id`; string, required) — Namespace identifier tag.
          - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
        - `type` (`workers_binding_kind_kv_namespace.type`; string, required) — The kind of resource that the binding provides.
          - one of `"kv_namespace"`
      - `workers_binding_kind_media` (`media`)
        - `name` (`workers_binding_kind_media.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_media.type`; string, required) — The kind of resource that the binding provides.
          - one of `"media"`
      - `workers_binding_kind_messaging` (`messaging`)
        - `name` (`workers_binding_kind_messaging.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `namespace` (`workers_binding_kind_messaging.namespace`; string, required) — The Messaging namespace to bind to.
          - example: `"production"`
        - `type` (`workers_binding_kind_messaging.type`; string, required) — The kind of resource that the binding provides.
          - one of `"messaging"`
      - `workers_binding_kind_mtls_certificate` (`mtls_certificate`)
        - `certificate_id` (`workers_binding_kind_mtls_certificate.certificate_id`; string, required) — Identifier of the certificate to bind to.
          - example: `"efwu2n6s-q69d-2kr9-184j-4913e8h391k6"`
        - `name` (`workers_binding_kind_mtls_certificate.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_mtls_certificate.type`; string, required) — The kind of resource that the binding provides.
          - one of `"mtls_certificate"`
      - `workers_binding_kind_oidc_token` (`oidc_token`)
        - `audience` (`workers_binding_kind_oidc_token.audience`; string, required) — The `aud` claim of every token the binding issues: 1 to 2048 printable ASCII characters, with no whitespace.
          - maxLength: `2048` · minLength: `1` · example: `"https://api.example.com"`
        - `name` (`workers_binding_kind_oidc_token.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_oidc_token.type`; string, required) — The kind of resource that the binding provides.
          - one of `"oidc_token"`
        - `alg` (`workers_binding_kind_oidc_token.alg`; string, optional) — The JWS algorithm that signs the tokens. Without it, tokens are signed with `ES256`. Use `RS256` for verifiers, such as Microsoft Entra ID, that accept only RS256.
          - one of `"ES256"`, `"RS256"`
        - `typ` (`workers_binding_kind_oidc_token.typ`; string, optional) — The JWS `typ` header of the tokens. Without it, tokens carry `JWT`. With `oauth-wag+jwt`, each token is a Workload Authorization Grant for an OAuth authorization server, and `audience` must be that server's issuer identifier: an `https` URL with no query, fragment or userinfo.
          - one of `"JWT"`, `"oauth-wag+jwt"`
      - `workers_binding_kind_pipelines` (`pipelines`)
        - `name` (`workers_binding_kind_pipelines.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `pipeline` (`workers_binding_kind_pipelines.pipeline`; string, required) — Name of the Pipeline to bind to.
          - example: `"my-pipeline"`
        - `type` (`workers_binding_kind_pipelines.type`; string, required) — The kind of resource that the binding provides.
          - one of `"pipelines"`
      - `workers_binding_kind_plain_text` (`plain_text`)
        - `name` (`workers_binding_kind_plain_text.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `text` (`workers_binding_kind_plain_text.text`; string, required) — The text value to use.
          - example: `"Hello, world!"`
        - `type` (`workers_binding_kind_plain_text.type`; string, required) — The kind of resource that the binding provides.
          - one of `"plain_text"`
      - `workers_binding_kind_queue` (`queue`)
        - `name` (`workers_binding_kind_queue.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `queue_name` (`workers_binding_kind_queue.queue_name`; string, required) — Name of the Queue to bind to.
          - example: `"my-queue"`
        - `type` (`workers_binding_kind_queue.type`; string, required) — The kind of resource that the binding provides.
          - one of `"queue"`
      - `workers_binding_kind_r2_bucket` (`r2_bucket`)
        - `bucket_name` (`workers_binding_kind_r2_bucket.bucket_name`; string, required) — R2 bucket to bind to.
          - example: `"my-r2-bucket"`
        - `name` (`workers_binding_kind_r2_bucket.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_r2_bucket.type`; string, required) — The kind of resource that the binding provides.
          - one of `"r2_bucket"`
        - `jurisdiction` (`workers_binding_kind_r2_bucket.jurisdiction`; string, optional) — The [jurisdiction](https://developers.cloudflare.com/r2/reference/data-location/#jurisdictional-restrictions) of the R2 bucket.
          - one of `"eu"`, `"fedramp"`, `"fedramp-high"`, `"us"` · example: `"eu"`
      - `workers_binding_kind_ratelimit` (`ratelimit`)
        - `name` (`workers_binding_kind_ratelimit.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `namespace_id` (`workers_binding_kind_ratelimit.namespace_id`; string, required) — Identifier of the rate limit namespace to bind to.
          - example: `"1234"`
        - `simple` (`workers_binding_kind_ratelimit.simple`; object, required) — The rate limit configuration.
          - `limit` (`workers_binding_kind_ratelimit.simple.limit`; number, required) — The limit (requests per period).
            - example: `100`
          - `period` (`workers_binding_kind_ratelimit.simple.period`; integer, required) — The period in seconds.
            - example: `60`
          - `mitigation_timeout` (`workers_binding_kind_ratelimit.simple.mitigation_timeout`; integer, optional) — Duration in seconds to apply the mitigation action after the rate limit is exceeded. Valid values are 0 (disabled), 10, or multiples of 60 up to 86400. Must be greater than or equal to the period when non-zero.
            - example: `60`
        - `type` (`workers_binding_kind_ratelimit.type`; string, required) — The kind of resource that the binding provides.
          - one of `"ratelimit"`
      - `workers_binding_kind_secret_key` (`secret_key`)
        - `algorithm` (`workers_binding_kind_secret_key.algorithm`; object, required) — Algorithm-specific key parameters. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#algorithm).
        - `format` (`workers_binding_kind_secret_key.format`; string, required) — Data format of the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#format).
          - one of `"raw"`, `"pkcs8"`, `"spki"`, `"jwk"` · example: `"raw"`
        - `name` (`workers_binding_kind_secret_key.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_secret_key.type`; string, required) — The kind of resource that the binding provides.
          - one of `"secret_key"`
        - `usages` (`workers_binding_kind_secret_key.usages`; array of string, required) — Allowed operations with the key. [Learn more](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#keyUsages).
          - one of `"encrypt"`, `"decrypt"`, `"sign"`, `"verify"`, `"deriveKey"`, `"deriveBits"`, `"wrapKey"`, `"unwrapKey"` · example: `["encrypt","decrypt"]`
        - `key_base64` (`workers_binding_kind_secret_key.key_base64`; string, optional) — Base64-encoded key data. Required if `format` is "raw", "pkcs8", or "spki".
        - `key_jwk` (`workers_binding_kind_secret_key.key_jwk`; object, optional) — Key data in [JSON Web Key](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/importKey#json_web_key) format. Required if `format` is "jwk".
      - `workers_binding_kind_secret_text` (`secret_text`)
        - `name` (`workers_binding_kind_secret_text.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `text` (`workers_binding_kind_secret_text.text`; string, required) — The secret value to use.
          - example: `"My secret."`
        - `type` (`workers_binding_kind_secret_text.type`; string, required) — The kind of resource that the binding provides.
          - one of `"secret_text"`
      - `workers_binding_kind_secrets_store_secret` (`secrets_store_secret`)
        - `name` (`workers_binding_kind_secrets_store_secret.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `secret_name` (`workers_binding_kind_secrets_store_secret.secret_name`; string, required) — Name of the secret in the store.
          - example: `"my_secret"`
        - `store_id` (`workers_binding_kind_secrets_store_secret.store_id`; string, required) — ID of the store containing the secret.
          - example: `"8c8b1387108e49be85669169793e7bd2"`
        - `type` (`workers_binding_kind_secrets_store_secret.type`; string, required) — The kind of resource that the binding provides.
          - one of `"secrets_store_secret"`
      - `workers_binding_kind_send_email` (`send_email`)
        - `name` (`workers_binding_kind_send_email.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_send_email.type`; string, required) — The kind of resource that the binding provides.
          - one of `"send_email"`
        - `allowed_destination_addresses` (`workers_binding_kind_send_email.allowed_destination_addresses`; array of string, optional) — List of allowed destination addresses.
          - format: `email` · example: `["user1@example.com","user2@example.com"]`
        - `allowed_sender_addresses` (`workers_binding_kind_send_email.allowed_sender_addresses`; array of string, optional) — List of allowed sender addresses.
          - format: `email` · example: `["user1@example.com","user2@example.com"]`
        - `destination_address` (`workers_binding_kind_send_email.destination_address`; string, optional) — Destination address for the email.
          - format: `email` · example: `"user@example.com"`
      - `workers_binding_kind_service` (`service`)
        - `name` (`workers_binding_kind_service.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `service` (`workers_binding_kind_service.service`; string, required) — Name of Worker to bind to.
          - example: `"my-worker"`
        - `type` (`workers_binding_kind_service.type`; string, required) — The kind of resource that the binding provides.
          - one of `"service"`
        - `entrypoint` (`workers_binding_kind_service.entrypoint`; string, optional) — Entrypoint to invoke on the target Worker.
          - example: `"MyHandler"`
        - `environment` (`workers_binding_kind_service.environment`; string, optional) — Optional environment if the Worker utilizes one.
          - default: `"production"` · example: `"production"`
      - `workers_binding_kind_text_blob` (`text_blob`)
        - `name` (`workers_binding_kind_text_blob.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `part` (`workers_binding_kind_text_blob.part`; string, required) — The name of the file containing the text content. Only accepted for `service worker syntax` Workers.
          - example: `"my-module.txt"`
        - `type` (`workers_binding_kind_text_blob.type`; string, required, deprecated) — The kind of resource that the binding provides.
          - one of `"text_blob"`
      - `workers_binding_kind_vectorize` (`vectorize`)
        - `index_name` (`workers_binding_kind_vectorize.index_name`; string, required) — Name of the Vectorize index to bind to.
          - example: `"my-index-name"`
        - `name` (`workers_binding_kind_vectorize.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_vectorize.type`; string, required) — The kind of resource that the binding provides.
          - one of `"vectorize"`
      - `workers_binding_kind_version_metadata` (`version_metadata`)
        - `name` (`workers_binding_kind_version_metadata.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_version_metadata.type`; string, required) — The kind of resource that the binding provides.
          - one of `"version_metadata"`
      - `workers_binding_kind_vpc_network` (`vpc_network`)
        - `name` (`workers_binding_kind_vpc_network.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_vpc_network.type`; string, required) — The kind of resource that the binding provides.
          - one of `"vpc_network"`
        - `identity` (`workers_binding_kind_vpc_network.identity`; string, optional) — Enables Gateway identity for the binding. Requires network_id to be "cf1:network" and cannot be combined with tunnel_id or an explicit "cf1:vnet:<UUID>" network_id.
          - one of `"runtime-email-alpha"`
        - `network_id` (`workers_binding_kind_vpc_network.network_id`; string, optional) — Identifier of the network to bind to. Use "cf1:network" to select the account's default virtual network at runtime, or "cf1:vnet:<UUID>" to select an explicit virtual network in the Worker's account. Mutually exclusive with tunnel_id.
          - example: `"cf1:network"`
        - `tunnel_id` (`workers_binding_kind_vpc_network.tunnel_id`; string, optional) — UUID of the Cloudflare Tunnel to bind to. Mutually exclusive with network_id.
          - example: `"abcd1234-5678-90ef-ghij-klmnopqrstuv"`
      - `workers_binding_kind_vpc_service` (`vpc_service`)
        - `name` (`workers_binding_kind_vpc_service.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `service_id` (`workers_binding_kind_vpc_service.service_id`; string, required) — Identifier of the VPC service to bind to.
          - example: `"8c8b1387108e49be85669169793e7bd2"`
        - `type` (`workers_binding_kind_vpc_service.type`; string, required) — The kind of resource that the binding provides.
          - one of `"vpc_service"`
      - `workers_binding_kind_wasm_module` (`wasm_module`)
        - `name` (`workers_binding_kind_wasm_module.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `part` (`workers_binding_kind_wasm_module.part`; string, required) — The name of the file containing the WebAssembly module content. Only accepted for `service worker syntax` Workers.
          - example: `"my-module.wasm"`
        - `type` (`workers_binding_kind_wasm_module.type`; string, required, deprecated) — The kind of resource that the binding provides.
          - one of `"wasm_module"`
      - `workers_binding_kind_worker_loader` (`worker_loader`)
        - `name` (`workers_binding_kind_worker_loader.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_worker_loader.type`; string, required) — The kind of resource that the binding provides.
          - one of `"worker_loader"`
      - `workers_binding_kind_workflow` (`workflow`)
        - `name` (`workers_binding_kind_workflow.name`; string, required) — A JavaScript variable name for the binding.
          - example: `"myBinding"`
        - `type` (`workers_binding_kind_workflow.type`; string, required) — The kind of resource that the binding provides.
          - one of `"workflow"`
        - `workflow_name` (`workers_binding_kind_workflow.workflow_name`; string, required) — Name of the Workflow to bind to.
          - example: `"my-workflow"`
        - `class_name` (`workers_binding_kind_workflow.class_name`; string, optional) — Class name of the Workflow. Should only be provided if the Workflow belongs to this script.
          - example: `"my-workflow"`
        - `script_name` (`workers_binding_kind_workflow.script_name`; string, optional) — Script name that contains the Workflow. If not provided, defaults to this script name.
          - example: `"my-workflow"`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `object`
      - `Option 41`
    - discriminator: `type`
  - `cache_options` (`workers.previews.deployments.patchLatest.response.200.result.cache_options`; object, optional) — Global CacheW configuration for the Worker. When caching is on, the platform provisions a `cloudflare.app` zone for the Worker. A `type: worker` entry in the `exports` map can override this value for a single entrypoint.
    - `enabled` (`workers.previews.deployments.patchLatest.response.200.result.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
      - default: `false` · example: `true`
    - `cross_version_cache` (`workers.previews.deployments.patchLatest.response.200.result.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
      - default: `false` · example: `true`
  - `compatibility_date` (`workers.previews.deployments.patchLatest.response.200.result.compatibility_date`; string, optional) — Date indicating targeted support in the Workers runtime. Backwards incompatible fixes to the runtime following this date will not affect this Worker.
    - example: `"2021-01-01"`
  - `compatibility_flags` (`workers.previews.deployments.patchLatest.response.200.result.compatibility_flags`; array of string, optional) — Flags that enable or disable certain features in the Workers runtime. Used to enable upcoming features or opt in or out of specific changes not included in a `compatibility_date`.
    - default: `[]` · example: `["nodejs_compat"]`
  - `containers` (`workers.previews.deployments.patchLatest.response.200.result.containers`; array of object, optional) — List of containers attached to a Worker. Containers can only be attached to Durable Object classes of this Worker script.
    - example: `[{"class_name":"MyDurableObject"}]`
    - `class_name` (`workers.previews.deployments.patchLatest.response.200.result.containers.class_name`; string, required) — Select which Durable Object class should get this container attached.
  - `env` (`workers.previews.deployments.patchLatest.response.200.result.env`; map of object, optional) — Bindings attached to the deployment, keyed by binding name. An upload can send `env` or `bindings`, and a read returns both.
    - example: `{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}}`
  - `exports` (`workers.previews.deployments.patchLatest.response.200.result.exports`; map of one of, optional) — Declarative exports for the deployment, including Durable Object classes (with their `storage` backend) and named Worker entrypoints. On reads, tombstoned lifecycle entries are omitted, so only live exports (`created` and `expecting-transfer`) are returned. `exports` and `migrations` are mutually exclusive on upload.
    - example: `{"Admin":{"cache":{"enabled":true},"type":"worker"},"Counter":{"storage":"sqlite","type":"durable-object"},"OldCounter":{"renamed_to":"Counter","state":"renamed","type":"durable-object"},"default":{"cache":{"enabled":false},"type":"worker"}}`
  - `limits` (`workers.previews.deployments.patchLatest.response.200.result.limits`; object, optional) — Resource limits enforced at runtime.
    - `cpu_ms` (`workers.previews.deployments.patchLatest.response.200.result.limits.cpu_ms`; integer, optional) — CPU time limit in milliseconds.
      - example: `50`
    - `subrequests` (`workers.previews.deployments.patchLatest.response.200.result.limits.subrequests`; integer, optional) — Subrequest limit per request.
      - example: `1000`
  - `main_module` (`workers.previews.deployments.patchLatest.response.200.result.main_module`; string, optional) — The name of the module that exports a `fetch` handler. Multipart uploads reference the file part by filename.
    - example: `"index.js"`
  - `migrations` (`workers.previews.deployments.patchLatest.response.200.result.migrations`; one of, optional) — Migrations for Durable Objects associated with the deployment. Migrations are applied when the deployment is created.
    - every option has:
      - `new_tag` (`<option>.new_tag`; string, optional) — Tag to set as the latest migration tag.
        - example: `"v2"`
      - `old_tag` (`<option>.old_tag`; string, optional) — Tag used to verify against the latest migration tag for this Worker. If they don't match, the upload is rejected.
        - example: `"v1"`
    - one of the following, each adding:
      - `workers_single_step_migrations`
        - `deleted_classes` (`workers_single_step_migrations.deleted_classes`; array of string, optional) — A list of classes to delete Durable Object namespaces from.
        - `new_classes` (`workers_single_step_migrations.new_classes`; array of string, optional) — A list of classes to create Durable Object namespaces from.
        - `new_sqlite_classes` (`workers_single_step_migrations.new_sqlite_classes`; array of string, optional) — A list of classes to create Durable Object namespaces with SQLite from.
        - `renamed_classes` (`workers_single_step_migrations.renamed_classes`; array of object, optional) — A list of classes with Durable Object namespaces that were renamed.
          - `from` (`workers_single_step_migrations.renamed_classes.from`; string, optional)
          - `to` (`workers_single_step_migrations.renamed_classes.to`; string, optional)
        - `transferred_classes` (`workers_single_step_migrations.transferred_classes`; array of object, optional) — A list of transfers for Durable Object namespaces from a different Worker and class to a class defined in this Worker.
          - `from` (`workers_single_step_migrations.transferred_classes.from`; string, optional)
          - `from_script` (`workers_single_step_migrations.transferred_classes.from_script`; string, optional)
          - `to` (`workers_single_step_migrations.transferred_classes.to`; string, optional)
      - `workers_multiple_step_migrations`
        - `steps` (`workers_multiple_step_migrations.steps`; array of object, optional) — Migrations to apply in order.
          - `deleted_classes` (`workers_multiple_step_migrations.steps.deleted_classes`; array of string, optional) — A list of classes to delete Durable Object namespaces from.
          - `new_classes` (`workers_multiple_step_migrations.steps.new_classes`; array of string, optional) — A list of classes to create Durable Object namespaces from.
          - `new_sqlite_classes` (`workers_multiple_step_migrations.steps.new_sqlite_classes`; array of string, optional) — A list of classes to create Durable Object namespaces with SQLite from.
          - `renamed_classes` (`workers_multiple_step_migrations.steps.renamed_classes`; array of object, optional) — A list of classes with Durable Object namespaces that were renamed.
            - `from` (`workers_multiple_step_migrations.steps.renamed_classes.from`; string, optional)
            - `to` (`workers_multiple_step_migrations.steps.renamed_classes.to`; string, optional)
          - `transferred_classes` (`workers_multiple_step_migrations.steps.transferred_classes`; array of object, optional) — A list of transfers for Durable Object namespaces from a different Worker and class to a class defined in this Worker.
            - `from` (`workers_multiple_step_migrations.steps.transferred_classes.from`; string, optional)
            - `from_script` (`workers_multiple_step_migrations.steps.transferred_classes.from_script`; string, optional)
            - `to` (`workers_multiple_step_migrations.steps.transferred_classes.to`; string, optional)
  - `placement` (`workers.previews.deployments.patchLatest.response.200.result.placement`; workers\_placement\_info\_no\_status, optional) — Configuration for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement). Specify mode='smart' for Smart Placement, or one of region/hostname/host.
    - one of the following:
      - `object`
        - `mode` (`workers.previews.deployments.patchLatest.response.200.result.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
          - one of `"smart"`
      - `object`
        - `region` (`workers.previews.deployments.patchLatest.response.200.result.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`workers.previews.deployments.patchLatest.response.200.result.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
      - `object`
        - `host` (`workers.previews.deployments.patchLatest.response.200.result.placement.4.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
      - `object`
        - `mode` (`workers.previews.deployments.patchLatest.response.200.result.placement.5.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `region` (`workers.previews.deployments.patchLatest.response.200.result.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`workers.previews.deployments.patchLatest.response.200.result.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
        - `mode` (`workers.previews.deployments.patchLatest.response.200.result.placement.6.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `host` (`workers.previews.deployments.patchLatest.response.200.result.placement.7.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
        - `mode` (`workers.previews.deployments.patchLatest.response.200.result.placement.7.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `mode` (`workers.previews.deployments.patchLatest.response.200.result.placement.8.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `target` (`workers.previews.deployments.patchLatest.response.200.result.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
          - one of the following:
            - `object`
              - `region` (`workers.previews.deployments.patchLatest.response.200.result.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
                - example: `"aws:us-east-1"`
            - `object`
              - `hostname` (`workers.previews.deployments.patchLatest.response.200.result.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
                - example: `"api.example.com"`
            - `object`
              - `host` (`workers.previews.deployments.patchLatest.response.200.result.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
                - example: `"db.example.com:5432"`
  - `usage_model` (`workers.previews.deployments.patchLatest.response.200.result.usage_model`; string, optional, deprecated) — Usage model for the deployment.
    - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`
  - `modules` (`workers.previews.deployments.patchLatest.response.200.result.modules`; array of object, optional) — Code, sourcemaps, and other content used at runtime. Source maps use content type `application/source-map`. Responses include them only when requested with `include=modules,sourcemaps`. Workers stores the source map fields used to remap stack traces, so a returned source map is equivalent to the uploaded file but not byte-identical.
    - `content_base64` (`workers.previews.deployments.patchLatest.response.200.result.modules.content_base64`; string, required) — The base64-encoded module content.
      - format: `byte` · example: `"ZXhwb3J0IGRlZmF1bHQgewogIGFzeW5jIGZldGNoKHJlcXVlc3QsIGVudiwgY3R4KSB7CiAgICByZXR1cm4gbmV3IFJlc3BvbnNlKCdIZWxsbyBXb3JsZCEnKQogIH0KfQ=="`
    - `content_type` (`workers.previews.deployments.patchLatest.response.200.result.modules.content_type`; string, required) — The content type of the module.
      - example: `"application/javascript+module"`
    - `name` (`workers.previews.deployments.patchLatest.response.200.result.modules.name`; string, required) — The name of the module.
      - example: `"index.js"`
  - `exports_reconciliation` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation`; object, optional) — Summary of the declarative exports reconciliation that ran on this upload. Populated only when the uploaded metadata included an `exports` block. Durable Object entries drive reconciliation; `type: worker` entries do not contribute to this summary.
    - `created` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.created`; array of string, required) — Class names for which a new namespace was provisioned.
    - `deleted` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.deleted`; array of string, required) — Class names whose namespace was deleted by a `deleted` tombstone.
    - `info` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.info`; array of object, required) — Non-blocking info entries (stale tombstones, tombstone applied with class still in code). See `exports_reconciliation_info`.
      - `class` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.info.class`; string, required) — The class name the info entry is about.
      - `message` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.info.message`; string, required) — Human-readable explanation.
      - `scenario` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.info.scenario`; string, required) — Stable, machine-readable tag identifying which reconciliation scenario produced an error, warning, or info entry. Clients may branch on this value instead of parsing `message`.
        - one of `"code_class_not_in_exports"`, `"provisioned_class_missing_from_config"`, `"config_export_not_in_code"`, `"config_references_nonexistent_class"`, `"orphaned_provisioned_namespace"`, `"storage_type_mismatch"`, `"free_tier_requires_sqlite"`, `"invalid_export"`, `"tombstone_delete_class_still_in_code"`, `"tombstone_delete_blocked_by_external_bindings"`, `"tombstone_renamed_to_occupied"`, `"transferred_pending_not_found"`, `"transferred_target_missing"`, `"transferred_target_mismatch"`, `"phase_one_transfer_source_missing"`, `"phase_one_transfer_source_namespace_missing"`, `"phase_one_transfer_target_class_provisioned"`, `"phase_one_transfer_after_commit_mismatch"`, `"phase_one_transfer_duplicate"`, `"phase_one_transfer_target_in_dispatch_namespace"`, `"phase_one_transfer_source_in_dispatch_namespace"`, `"transferred_source_in_dispatch_namespace"`, `"transferred_target_in_dispatch_namespace"`, `"container_undeclared_reference"`, `"container_class_not_durable_object"`, `"container_wiring_inconsistent"`, `"container_multiple_durable_objects"`, `"transfer_container_parity_mismatch"`, `"transfer_container_parity_mismatch_on_commit"`, `"tombstone_class_still_in_code"`, `"stale_tombstone"`, `"transfer_receive_already_applied"`, `"transfer_receive_cleanup_complete"`
      - `namespace_id` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.info.namespace_id`; string, optional) — The provisioned namespace the entry relates to, when applicable.
        - format: `uuid`
      - `referencing_scripts` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.info.referencing_scripts`; array of string, optional) — Other Workers in the account that still bind to the affected class. Advisory: while non-empty the tombstone is not yet safe to remove — redeploy these Workers with bindings re-pointed first.
    - `removable_entries` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.removable_entries`; array of string, required) — Source class names whose tombstone entry is now stale and safe to delete from `exports` (no remaining referencing scripts).
    - `renamed` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.renamed`; array of object, required) — Applied `renamed` tombstones.
      - `from` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.renamed.from`; string, required) — The original (source) class name.
      - `to` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.renamed.to`; string, required) — The new class name (`renamed_to`).
    - `transfer_pending` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.transfer_pending`; array of object, required) — Phase-1 transfer hints recorded on the target side.
      - `class` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.transfer_pending.class`; string, required) — The target-side class name awaiting transfer.
      - `from` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.transfer_pending.from`; string, required) — The source script the namespace will be transferred from.
    - `transferred` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.transferred`; array of object, required) — Committed `transferred` tombstones (phase-2).
      - `class` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.transferred.class`; string, required) — The source class name that was transferred.
      - `phase` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.transferred.phase`; string, required) — The transfer phase. Currently always `committed`.
        - one of `"committed"` · example: `"committed"`
      - `to` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.transferred.to`; string, required) — The destination script that now owns the namespace.
    - `updated` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.updated`; array of string, required) — Class names whose provisioned namespace was mutated in place.
    - `warnings` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.warnings`; array of object, required) — Non-blocking warnings. See `exports_reconciliation_warning`.
      - `class` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.warnings.class`; string, required) — The class name the warning is about.
      - `message` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.warnings.message`; string, required) — Human-readable explanation of the warning.
      - `scenario` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.warnings.scenario`; string, required) — Stable, machine-readable tag identifying which reconciliation scenario produced an error, warning, or info entry. Clients may branch on this value instead of parsing `message`.
        - one of `"code_class_not_in_exports"`, `"provisioned_class_missing_from_config"`, `"config_export_not_in_code"`, `"config_references_nonexistent_class"`, `"orphaned_provisioned_namespace"`, `"storage_type_mismatch"`, `"free_tier_requires_sqlite"`, `"invalid_export"`, `"tombstone_delete_class_still_in_code"`, `"tombstone_delete_blocked_by_external_bindings"`, `"tombstone_renamed_to_occupied"`, `"transferred_pending_not_found"`, `"transferred_target_missing"`, `"transferred_target_mismatch"`, `"phase_one_transfer_source_missing"`, `"phase_one_transfer_source_namespace_missing"`, `"phase_one_transfer_target_class_provisioned"`, `"phase_one_transfer_after_commit_mismatch"`, `"phase_one_transfer_duplicate"`, `"phase_one_transfer_target_in_dispatch_namespace"`, `"phase_one_transfer_source_in_dispatch_namespace"`, `"transferred_source_in_dispatch_namespace"`, `"transferred_target_in_dispatch_namespace"`, `"container_undeclared_reference"`, `"container_class_not_durable_object"`, `"container_wiring_inconsistent"`, `"container_multiple_durable_objects"`, `"transfer_container_parity_mismatch"`, `"transfer_container_parity_mismatch_on_commit"`, `"tombstone_class_still_in_code"`, `"stale_tombstone"`, `"transfer_receive_already_applied"`, `"transfer_receive_cleanup_complete"`
      - `namespace_id` (`workers.previews.deployments.patchLatest.response.200.result.exports_reconciliation.warnings.namespace_id`; string, optional) — The provisioned namespace the warning relates to, when applicable.
        - format: `uuid`
  - `migration_tag` (`workers.previews.deployments.patchLatest.response.200.result.migration_tag`; string, optional) — Durable Object migration tag. Omitted if the Preview does not use Durable Objects.
    - example: `"v1"`
  - `source` (`workers.previews.deployments.patchLatest.response.200.result.source`; string, optional) — The client used to create the deployment.
    - example: `"wrangler"`
  - `startup_time_ms` (`workers.previews.deployments.patchLatest.response.200.result.startup_time_ms`; integer, optional) — Time in milliseconds spent on Worker startup.
    - example: `10`

### 4XX

Patch Preview Deployment failure. When the patch uses the
declarative `exports` field and one or more entries fail
reconciliation, the response is the exports reconciliation
error envelope (error code 100402) with per-class detail in
`errors[].meta.details`.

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

Every option has:

- `result` (`<option>.result`; object, required, nullable)
  - one of `null`

Any of the following, each adding:

- `workers_api-response-common-failure`
  - `errors` (`workers_api-response-common-failure.errors`; array of object, required)
    - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `messages` (`workers_api-response-common-failure.messages`; array of object, required)
    - example: `[]`
  - `success` (`workers_api-response-common-failure.success`; boolean, required) — Whether the API call was successful.
    - one of `false` · example: `false`
- `workers_exports_reconciliation_error_response`
  - `errors` (`workers_exports_reconciliation_error_response.errors`; array of object, required)
    - `code` (`workers_exports_reconciliation_error_response.errors.code`; integer, required)
      - one of `100402` · example: `100402`
    - `message` (`workers_exports_reconciliation_error_response.errors.message`; string, required) — Aggregate, multi-line, human-readable summary of every per-class reconciliation failure.
    - `meta` (`workers_exports_reconciliation_error_response.errors.meta`; object, required)
      - `details` (`workers_exports_reconciliation_error_response.errors.meta.details`; array of object, required) — Structured per-class reconciliation failures, sorted by class name.
        - `class` (`workers_exports_reconciliation_error_response.errors.meta.details.class`; string, required) — The class name the error is about.
        - `message` (`workers_exports_reconciliation_error_response.errors.meta.details.message`; string, required) — Human-readable explanation.
        - `scenario` (`workers_exports_reconciliation_error_response.errors.meta.details.scenario`; string, required) — Stable, machine-readable tag identifying which reconciliation scenario produced an error, warning, or info entry. Clients may branch on this value instead of parsing `message`.
          - one of `"code_class_not_in_exports"`, `"provisioned_class_missing_from_config"`, `"config_export_not_in_code"`, `"config_references_nonexistent_class"`, `"orphaned_provisioned_namespace"`, `"storage_type_mismatch"`, `"free_tier_requires_sqlite"`, `"invalid_export"`, `"tombstone_delete_class_still_in_code"`, `"tombstone_delete_blocked_by_external_bindings"`, `"tombstone_renamed_to_occupied"`, `"transferred_pending_not_found"`, `"transferred_target_missing"`, `"transferred_target_mismatch"`, `"phase_one_transfer_source_missing"`, `"phase_one_transfer_source_namespace_missing"`, `"phase_one_transfer_target_class_provisioned"`, `"phase_one_transfer_after_commit_mismatch"`, `"phase_one_transfer_duplicate"`, `"phase_one_transfer_target_in_dispatch_namespace"`, `"phase_one_transfer_source_in_dispatch_namespace"`, `"transferred_source_in_dispatch_namespace"`, `"transferred_target_in_dispatch_namespace"`, `"container_undeclared_reference"`, `"container_class_not_durable_object"`, `"container_wiring_inconsistent"`, `"container_multiple_durable_objects"`, `"transfer_container_parity_mismatch"`, `"transfer_container_parity_mismatch_on_commit"`, `"tombstone_class_still_in_code"`, `"stale_tombstone"`, `"transfer_receive_already_applied"`, `"transfer_receive_cleanup_complete"`
        - `namespace_id` (`workers_exports_reconciliation_error_response.errors.meta.details.namespace_id`; string, optional) — The provisioned namespace the error relates to, when applicable.
          - format: `uuid`
        - `referencing_scripts` (`workers_exports_reconciliation_error_response.errors.meta.details.referencing_scripts`; array of string, optional) — Other Workers in the account whose bindings block the operation (e.g. a `deleted` tombstone blocked by external bindings).
        - `suggestion` (`workers_exports_reconciliation_error_response.errors.meta.details.suggestion`; string, optional) — An actionable hint for resolving the error, when available.
  - `messages` (`workers_exports_reconciliation_error_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`workers_exports_reconciliation_error_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`workers_exports_reconciliation_error_response.messages.message`; string, required)
    - `documentation_url` (`workers_exports_reconciliation_error_response.messages.documentation_url`; string, optional)
    - `source` (`workers_exports_reconciliation_error_response.messages.source`; object, optional)
      - `pointer` (`workers_exports_reconciliation_error_response.messages.source.pointer`; string, optional)
  - `success` (`workers_exports_reconciliation_error_response.success`; boolean, required)
    - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/previews/deployments/methods/edit/index.md
