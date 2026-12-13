---
title: "Create a Cloudflare Pages project"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Cloudflare Pages project

Path: API Reference › Pages

`POST /accounts/{account_id}/pages/projects`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pages/projects`

Create a Cloudflare Pages project for configuring and deploying a site or application.

Accepted token permissions (at least one required): `Pages Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pages-project-create-project.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`pages-project-create-project.name`; string, required) — Name for the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
  - example: `"my-pages-app"`
- `production_branch` (`pages-project-create-project.production_branch`; string, required) — Production branch of the project. Used to identify production deployments.
  - example: `"main"`
- `build_config` (`pages-project-create-project.build_config`; object, optional) — Configs for the project build process.
  - `build_caching` (`pages-project-create-project.build_config.build_caching`; boolean, optional) — Enable build caching for the project.
    - example: `true`
  - `build_command` (`pages-project-create-project.build_config.build_command`; string, optional) — Command used to build project.
    - example: `"npm run build"`
  - `destination_dir` (`pages-project-create-project.build_config.destination_dir`; string, optional) — Output directory of the build.
    - example: `"build"`
  - `root_dir` (`pages-project-create-project.build_config.root_dir`; string, optional) — Directory to run the command.
    - example: `"/"`
  - `web_analytics_tag` (`pages-project-create-project.build_config.web_analytics_tag`; string, optional, nullable) — The classifying tag for analytics.
    - example: `"cee1c73f6e4743d0b5e6bb1a0bcaabcc"`
  - `web_analytics_token` (`pages-project-create-project.build_config.web_analytics_token`; string, optional, nullable) — The auth token for analytics.
    - example: `"021e1057c18547eca7b79f2516f06o7x"`
- `deployment_configs` (`pages-project-create-project.deployment_configs`; object, optional) — Configs for deployments in a project.
  - `preview` (`pages-project-create-project.deployment_configs.preview`; object, optional) — Configs for preview deploys.
    - `ai_bindings` (`pages-project-create-project.deployment_configs.preview.ai_bindings`; map of object, optional) — Constellation bindings used for Pages Functions.
      - example: `{"AI_BINDING":{"project_id":"some-project-id"}}`
    - `always_use_latest_compatibility_date` (`pages-project-create-project.deployment_configs.preview.always_use_latest_compatibility_date`; boolean, optional) — Whether to always use the latest compatibility date for Pages Functions.
      - default: `false` · example: `false`
    - `analytics_engine_datasets` (`pages-project-create-project.deployment_configs.preview.analytics_engine_datasets`; map of object, optional) — Analytics Engine bindings used for Pages Functions.
      - example: `{"ANALYTICS_ENGINE_BINDING":{"dataset":"api_analytics"}}`
    - `browsers` (`pages-project-create-project.deployment_configs.preview.browsers`; map of object, optional) — Browser bindings used for Pages Functions.
      - example: `{"BROWSER":{}}`
    - `build_image_major_version` (`pages-project-create-project.deployment_configs.preview.build_image_major_version`; integer, optional) — The major version of the build image to use for Pages Functions. Version 1 is retired and its projects are moved to version 3. Once a project's builds have been moved, a request that sets version 1 is rejected.
      - default: `3` · example: `3`
    - `compatibility_date` (`pages-project-create-project.deployment_configs.preview.compatibility_date`; string, optional) — Compatibility date used for Pages Functions.
      - example: `"2025-01-01T00:00:00Z"`
    - `compatibility_flags` (`pages-project-create-project.deployment_configs.preview.compatibility_flags`; array of string, optional) — Compatibility flags used for Pages Functions.
      - example: `["url_standard"]`
    - `d1_databases` (`pages-project-create-project.deployment_configs.preview.d1_databases`; map of object, optional) — D1 databases used for Pages Functions.
      - example: `{"D1_BINDING":{"id":"445e2955-951a-43f8-a35b-a4d0c8138f63"}}`
    - `durable_object_namespaces` (`pages-project-create-project.deployment_configs.preview.durable_object_namespaces`; map of object, optional) — Durable Object namespaces used for Pages Functions.
      - example: `{"DO_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
    - `env_vars` (`pages-project-create-project.deployment_configs.preview.env_vars`; map of one of, optional) — Environment variables used for builds and Pages Functions.
    - `fail_open` (`pages-project-create-project.deployment_configs.preview.fail_open`; boolean, optional) — Whether to fail open when the deployment config cannot be applied.
      - default: `true` · example: `true`
    - `hyperdrive_bindings` (`pages-project-create-project.deployment_configs.preview.hyperdrive_bindings`; map of object, optional) — Hyperdrive bindings used for Pages Functions.
      - example: `{"HYPERDRIVE":{"id":"a76a99bc342644deb02c38d66082262a"}}`
    - `kv_namespaces` (`pages-project-create-project.deployment_configs.preview.kv_namespaces`; map of object, optional) — KV namespaces used for Pages Functions.
      - example: `{"KV_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
    - `limits` (`pages-project-create-project.deployment_configs.preview.limits`; object, optional) — Limits for Pages Functions.
      - example: `{"cpu_ms":100}`
      - `cpu_ms` (`pages-project-create-project.deployment_configs.preview.limits.cpu_ms`; integer, required) — CPU time limit in milliseconds.
        - example: `100`
    - `mtls_certificates` (`pages-project-create-project.deployment_configs.preview.mtls_certificates`; map of object, optional) — mTLS bindings used for Pages Functions.
      - example: `{"MTLS":{"certificate_id":"d7cdd17c-916f-4cb7-aabe-585eb382ec4e"}}`
    - `placement` (`pages-project-create-project.deployment_configs.preview.placement`; object, optional) — Placement setting used for Pages Functions.
      - example: `{"mode":"smart"}`
      - `mode` (`pages-project-create-project.deployment_configs.preview.placement.mode`; string, required) — Placement mode.
        - example: `"smart"`
    - `queue_producers` (`pages-project-create-project.deployment_configs.preview.queue_producers`; map of object, optional) — Queue Producer bindings used for Pages Functions.
      - example: `{"QUEUE_PRODUCER_BINDING":{"name":"some-queue"}}`
    - `r2_buckets` (`pages-project-create-project.deployment_configs.preview.r2_buckets`; map of object, optional) — R2 buckets used for Pages Functions.
      - example: `{"R2_BINDING":{"name":"some-bucket"}}`
    - `services` (`pages-project-create-project.deployment_configs.preview.services`; map of object, optional) — Services used for Pages Functions.
      - example: `{"SERVICE_BINDING":{"entrypoint":"MyHandler","environment":"production","service":"example-worker"}}`
    - `usage_model` (`pages-project-create-project.deployment_configs.preview.usage_model`; string, optional, deprecated) — The usage model for Pages Functions.
      - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`
    - `vectorize_bindings` (`pages-project-create-project.deployment_configs.preview.vectorize_bindings`; map of object, optional) — Vectorize bindings used for Pages Functions.
      - example: `{"VECTORIZE":{"index_name":"my_index"}}`
    - `wrangler_config_hash` (`pages-project-create-project.deployment_configs.preview.wrangler_config_hash`; string, optional) — Hash of the Wrangler configuration used for the deployment.
      - example: `"abc123def456"`
  - `production` (`pages-project-create-project.deployment_configs.production`; object, optional) — Configs for production deploys.
    - `ai_bindings` (`pages-project-create-project.deployment_configs.production.ai_bindings`; map of object, optional) — Constellation bindings used for Pages Functions.
      - example: `{"AI_BINDING":{"project_id":"some-project-id"}}`
    - `always_use_latest_compatibility_date` (`pages-project-create-project.deployment_configs.production.always_use_latest_compatibility_date`; boolean, optional) — Whether to always use the latest compatibility date for Pages Functions.
      - default: `false` · example: `false`
    - `analytics_engine_datasets` (`pages-project-create-project.deployment_configs.production.analytics_engine_datasets`; map of object, optional) — Analytics Engine bindings used for Pages Functions.
      - example: `{"ANALYTICS_ENGINE_BINDING":{"dataset":"api_analytics"}}`
    - `browsers` (`pages-project-create-project.deployment_configs.production.browsers`; map of object, optional) — Browser bindings used for Pages Functions.
      - example: `{"BROWSER":{}}`
    - `build_image_major_version` (`pages-project-create-project.deployment_configs.production.build_image_major_version`; integer, optional) — The major version of the build image to use for Pages Functions. Version 1 is retired and its projects are moved to version 3. Once a project's builds have been moved, a request that sets version 1 is rejected.
      - default: `3` · example: `3`
    - `compatibility_date` (`pages-project-create-project.deployment_configs.production.compatibility_date`; string, optional) — Compatibility date used for Pages Functions.
      - example: `"2025-01-01T00:00:00Z"`
    - `compatibility_flags` (`pages-project-create-project.deployment_configs.production.compatibility_flags`; array of string, optional) — Compatibility flags used for Pages Functions.
      - example: `["url_standard"]`
    - `d1_databases` (`pages-project-create-project.deployment_configs.production.d1_databases`; map of object, optional) — D1 databases used for Pages Functions.
      - example: `{"D1_BINDING":{"id":"445e2955-951a-43f8-a35b-a4d0c8138f63"}}`
    - `durable_object_namespaces` (`pages-project-create-project.deployment_configs.production.durable_object_namespaces`; map of object, optional) — Durable Object namespaces used for Pages Functions.
      - example: `{"DO_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
    - `env_vars` (`pages-project-create-project.deployment_configs.production.env_vars`; map of one of, optional) — Environment variables used for builds and Pages Functions.
    - `fail_open` (`pages-project-create-project.deployment_configs.production.fail_open`; boolean, optional) — Whether to fail open when the deployment config cannot be applied.
      - default: `true` · example: `true`
    - `hyperdrive_bindings` (`pages-project-create-project.deployment_configs.production.hyperdrive_bindings`; map of object, optional) — Hyperdrive bindings used for Pages Functions.
      - example: `{"HYPERDRIVE":{"id":"a76a99bc342644deb02c38d66082262a"}}`
    - `kv_namespaces` (`pages-project-create-project.deployment_configs.production.kv_namespaces`; map of object, optional) — KV namespaces used for Pages Functions.
      - example: `{"KV_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
    - `limits` (`pages-project-create-project.deployment_configs.production.limits`; object, optional) — Limits for Pages Functions.
      - example: `{"cpu_ms":100}`
      - `cpu_ms` (`pages-project-create-project.deployment_configs.production.limits.cpu_ms`; integer, required) — CPU time limit in milliseconds.
        - example: `100`
    - `mtls_certificates` (`pages-project-create-project.deployment_configs.production.mtls_certificates`; map of object, optional) — mTLS bindings used for Pages Functions.
      - example: `{"MTLS":{"certificate_id":"d7cdd17c-916f-4cb7-aabe-585eb382ec4e"}}`
    - `placement` (`pages-project-create-project.deployment_configs.production.placement`; object, optional) — Placement setting used for Pages Functions.
      - example: `{"mode":"smart"}`
      - `mode` (`pages-project-create-project.deployment_configs.production.placement.mode`; string, required) — Placement mode.
        - example: `"smart"`
    - `queue_producers` (`pages-project-create-project.deployment_configs.production.queue_producers`; map of object, optional) — Queue Producer bindings used for Pages Functions.
      - example: `{"QUEUE_PRODUCER_BINDING":{"name":"some-queue"}}`
    - `r2_buckets` (`pages-project-create-project.deployment_configs.production.r2_buckets`; map of object, optional) — R2 buckets used for Pages Functions.
      - example: `{"R2_BINDING":{"name":"some-bucket"}}`
    - `services` (`pages-project-create-project.deployment_configs.production.services`; map of object, optional) — Services used for Pages Functions.
      - example: `{"SERVICE_BINDING":{"entrypoint":"MyHandler","environment":"production","service":"example-worker"}}`
    - `usage_model` (`pages-project-create-project.deployment_configs.production.usage_model`; string, optional, deprecated) — The usage model for Pages Functions.
      - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`
    - `vectorize_bindings` (`pages-project-create-project.deployment_configs.production.vectorize_bindings`; map of object, optional) — Vectorize bindings used for Pages Functions.
      - example: `{"VECTORIZE":{"index_name":"my_index"}}`
    - `wrangler_config_hash` (`pages-project-create-project.deployment_configs.production.wrangler_config_hash`; string, optional) — Hash of the Wrangler configuration used for the deployment.
      - example: `"abc123def456"`
- `source` (`pages-project-create-project.source`; object, optional) — Configs for the project source control.
  - `config` (`pages-project-create-project.source.config`; object, required)
    - `deployments_enabled` (`pages-project-create-project.source.config.deployments_enabled`; boolean, optional, deprecated) — Whether to enable automatic deployments when pushing to the source repository. When disabled, no deployments (production or preview) will be triggered automatically.
    - `owner` (`pages-project-create-project.source.config.owner`; string, optional) — The owner of the repository.
      - example: `"my-org"`
    - `owner_id` (`pages-project-create-project.source.config.owner_id`; string, optional) — The owner ID of the repository.
      - example: `"12345678"`
    - `path_excludes` (`pages-project-create-project.source.config.path_excludes`; array of string, optional) — A list of paths that should be excluded from triggering a preview deployment. Wildcard syntax (`*`) is supported.
    - `path_includes` (`pages-project-create-project.source.config.path_includes`; array of string, optional) — A list of paths that should be watched to trigger a preview deployment. Wildcard syntax (`*`) is supported.
    - `pr_comments_enabled` (`pages-project-create-project.source.config.pr_comments_enabled`; boolean, optional) — Whether to enable PR comments.
    - `preview_branch_excludes` (`pages-project-create-project.source.config.preview_branch_excludes`; array of string, optional) — A list of branches that should not trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
    - `preview_branch_includes` (`pages-project-create-project.source.config.preview_branch_includes`; array of string, optional) — A list of branches that should trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
    - `preview_deployment_setting` (`pages-project-create-project.source.config.preview_deployment_setting`; string, optional) — Controls whether commits to preview branches trigger a preview deployment.
      - one of `"all"`, `"none"`, `"custom"`
    - `production_branch` (`pages-project-create-project.source.config.production_branch`; string, optional) — The production branch of the repository.
      - example: `"main"`
    - `production_deployments_enabled` (`pages-project-create-project.source.config.production_deployments_enabled`; boolean, optional) — Whether to trigger a production deployment on commits to the production branch.
    - `repo_id` (`pages-project-create-project.source.config.repo_id`; string, optional) — The ID of the repository.
      - example: `"12345678"`
    - `repo_name` (`pages-project-create-project.source.config.repo_name`; string, optional) — The name of the repository.
      - example: `"my-repo"`
  - `type` (`pages-project-create-project.source.type`; string, required) — The source control management provider.
    - one of `"github"`, `"gitlab"` · example: `"github"`

## Example request

```json
{
  "build_config": {
    "build_caching": true,
    "build_command": "npm run build",
    "destination_dir": "build",
    "root_dir": "/",
    "web_analytics_tag": "cee1c73f6e4743d0b5e6bb1a0bcaabcc",
    "web_analytics_token": "021e1057c18547eca7b79f2516f06o7x"
  },
  "deployment_configs": {
    "preview": {
      "ai_bindings": {
        "AI_BINDING": {
          "project_id": "some-project-id"
        }
      },
      "always_use_latest_compatibility_date": false,
      "analytics_engine_datasets": {
        "ANALYTICS_ENGINE_BINDING": {
          "dataset": "api_analytics"
        }
      },
      "browsers": {
        "BROWSER": {}
      },
      "build_image_major_version": 3,
      "compatibility_date": "2025-01-01T00:00:00Z",
      "compatibility_flags": [
        "url_standard"
      ],
      "d1_databases": {
        "D1_BINDING": {
          "id": "445e2955-951a-43f8-a35b-a4d0c8138f63"
        }
      },
      "durable_object_namespaces": {
        "DO_BINDING": {
          "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      },
      "env_vars": {
        "property1": {
          "type": "plain_text",
          "value": "hello world"
        },
        "property2": {
          "type": "plain_text",
          "value": "hello world"
        }
      },
      "fail_open": true,
      "hyperdrive_bindings": {
        "HYPERDRIVE": {
          "id": "a76a99bc342644deb02c38d66082262a"
        }
      },
      "kv_namespaces": {
        "KV_BINDING": {
          "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      },
      "limits": {
        "cpu_ms": 100
      },
      "mtls_certificates": {
        "MTLS": {
          "certificate_id": "d7cdd17c-916f-4cb7-aabe-585eb382ec4e"
        }
      },
      "placement": {
        "mode": "smart"
      },
      "queue_producers": {
        "QUEUE_PRODUCER_BINDING": {
          "name": "some-queue"
        }
      },
      "r2_buckets": {
        "R2_BINDING": {
          "name": "some-bucket"
        }
      },
      "services": {
        "SERVICE_BINDING": {
          "entrypoint": "MyHandler",
          "environment": "production",
          "service": "example-worker"
        }
      },
      "usage_model": "standard",
      "vectorize_bindings": {
        "VECTORIZE": {
          "index_name": "my_index"
        }
      },
      "wrangler_config_hash": "abc123def456"
    },
    "production": {
      "ai_bindings": {
        "AI_BINDING": {
          "project_id": "some-project-id"
        }
      },
      "always_use_latest_compatibility_date": false,
      "analytics_engine_datasets": {
        "ANALYTICS_ENGINE_BINDING": {
          "dataset": "api_analytics"
        }
      },
      "browsers": {
        "BROWSER": {}
      },
      "build_image_major_version": 3,
      "compatibility_date": "2025-01-01T00:00:00Z",
      "compatibility_flags": [
        "url_standard"
      ],
      "d1_databases": {
        "D1_BINDING": {
          "id": "445e2955-951a-43f8-a35b-a4d0c8138f63"
        }
      },
      "durable_object_namespaces": {
        "DO_BINDING": {
          "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      },
      "env_vars": {
        "property1": {
          "type": "plain_text",
          "value": "hello world"
        },
        "property2": {
          "type": "plain_text",
          "value": "hello world"
        }
      },
      "fail_open": true,
      "hyperdrive_bindings": {
        "HYPERDRIVE": {
          "id": "a76a99bc342644deb02c38d66082262a"
        }
      },
      "kv_namespaces": {
        "KV_BINDING": {
          "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      },
      "limits": {
        "cpu_ms": 100
      },
      "mtls_certificates": {
        "MTLS": {
          "certificate_id": "d7cdd17c-916f-4cb7-aabe-585eb382ec4e"
        }
      },
      "placement": {
        "mode": "smart"
      },
      "queue_producers": {
        "QUEUE_PRODUCER_BINDING": {
          "name": "some-queue"
        }
      },
      "r2_buckets": {
        "R2_BINDING": {
          "name": "some-bucket"
        }
      },
      "services": {
        "SERVICE_BINDING": {
          "entrypoint": "MyHandler",
          "environment": "production",
          "service": "example-worker"
        }
      },
      "usage_model": "standard",
      "vectorize_bindings": {
        "VECTORIZE": {
          "index_name": "my_index"
        }
      },
      "wrangler_config_hash": "abc123def456"
    }
  },
  "name": "my-pages-app",
  "production_branch": "main",
  "source": {
    "config": {
      "deployments_enabled": true,
      "owner": "my-org",
      "owner_id": "12345678",
      "path_excludes": [
        "string"
      ],
      "path_includes": [
        "string"
      ],
      "pr_comments_enabled": true,
      "preview_branch_excludes": [
        "string"
      ],
      "preview_branch_includes": [
        "string"
      ],
      "preview_deployment_setting": "all",
      "production_branch": "main",
      "production_deployments_enabled": true,
      "repo_id": "12345678",
      "repo_name": "my-repo"
    },
    "type": "github"
  }
}
```

## Code samples

### cf CLI

```cf
cf pages create \
    --name <name> \
    --production-branch <production-branch>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pages/projects \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"my-pages-app","production_branch":"main"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const project = await client.pages.projects.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'my-pages-app',
  production_branch: 'main',
});

console.log(project.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
project = client.pages.projects.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="my-pages-app",
    production_branch="main",
)
print(project.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/pages"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  project, err := client.Pages.Projects.New(context.TODO(), pages.ProjectNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("my-pages-app"),
    ProductionBranch: cloudflare.F("main"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", project.ID)
}

```

### Terraform

```terraform
resource "cloudflare_pages_project" "example_pages_project" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "my-pages-app"
  production_branch = "main"
  build_config = {
    build_caching = true
    build_command = "npm run build"
    destination_dir = "build"
    root_dir = "/"
    web_analytics_tag = "cee1c73f6e4743d0b5e6bb1a0bcaabcc"
    web_analytics_token = "021e1057c18547eca7b79f2516f06o7x"
  }
  deployment_configs = {
    preview = {
      ai_bindings = {
        AI_BINDING = {
          project_id = "some-project-id"
        }
      }
      always_use_latest_compatibility_date = false
      analytics_engine_datasets = {
        ANALYTICS_ENGINE_BINDING = {
          dataset = "api_analytics"
        }
      }
      browsers = {
        BROWSER = {

        }
      }
      build_image_major_version = 3
      compatibility_date = "2025-01-01T00:00:00Z"
      compatibility_flags = ["url_standard"]
      d1_databases = {
        D1_BINDING = {
          id = "445e2955-951a-43f8-a35b-a4d0c8138f63"
        }
      }
      durable_object_namespaces = {
        DO_BINDING = {
          namespace_id = "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      }
      env_vars = {
        foo = {
          type = "plain_text"
          value = "hello world"
        }
      }
      fail_open = true
      hyperdrive_bindings = {
        HYPERDRIVE = {
          id = "a76a99bc342644deb02c38d66082262a"
        }
      }
      kv_namespaces = {
        KV_BINDING = {
          namespace_id = "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      }
      limits = {
        cpu_ms = 100
      }
      mtls_certificates = {
        MTLS = {
          certificate_id = "d7cdd17c-916f-4cb7-aabe-585eb382ec4e"
        }
      }
      placement = {
        mode = "smart"
      }
      queue_producers = {
        QUEUE_PRODUCER_BINDING = {
          name = "some-queue"
        }
      }
      r2_buckets = {
        R2_BINDING = {
          name = "some-bucket"
          jurisdiction = "eu"
        }
      }
      services = {
        SERVICE_BINDING = {
          service = "example-worker"
          entrypoint = "MyHandler"
          environment = "production"
        }
      }
      usage_model = "standard"
      vectorize_bindings = {
        VECTORIZE = {
          index_name = "my_index"
        }
      }
      wrangler_config_hash = "abc123def456"
    }
    production = {
      ai_bindings = {
        AI_BINDING = {
          project_id = "some-project-id"
        }
      }
      always_use_latest_compatibility_date = false
      analytics_engine_datasets = {
        ANALYTICS_ENGINE_BINDING = {
          dataset = "api_analytics"
        }
      }
      browsers = {
        BROWSER = {

        }
      }
      build_image_major_version = 3
      compatibility_date = "2025-01-01T00:00:00Z"
      compatibility_flags = ["url_standard"]
      d1_databases = {
        D1_BINDING = {
          id = "445e2955-951a-43f8-a35b-a4d0c8138f63"
        }
      }
      durable_object_namespaces = {
        DO_BINDING = {
          namespace_id = "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      }
      env_vars = {
        foo = {
          type = "plain_text"
          value = "hello world"
        }
      }
      fail_open = true
      hyperdrive_bindings = {
        HYPERDRIVE = {
          id = "a76a99bc342644deb02c38d66082262a"
        }
      }
      kv_namespaces = {
        KV_BINDING = {
          namespace_id = "5eb63bbbe01eeed093cb22bb8f5acdc3"
        }
      }
      limits = {
        cpu_ms = 100
      }
      mtls_certificates = {
        MTLS = {
          certificate_id = "d7cdd17c-916f-4cb7-aabe-585eb382ec4e"
        }
      }
      placement = {
        mode = "smart"
      }
      queue_producers = {
        QUEUE_PRODUCER_BINDING = {
          name = "some-queue"
        }
      }
      r2_buckets = {
        R2_BINDING = {
          name = "some-bucket"
          jurisdiction = "eu"
        }
      }
      services = {
        SERVICE_BINDING = {
          service = "example-worker"
          entrypoint = "MyHandler"
          environment = "production"
        }
      }
      usage_model = "standard"
      vectorize_bindings = {
        VECTORIZE = {
          index_name = "my_index"
        }
      }
      wrangler_config_hash = "abc123def456"
    }
  }
  source = {
    config = {
      deployments_enabled = true
      owner = "my-org"
      owner_id = "12345678"
      path_excludes = ["string"]
      path_includes = ["string"]
      pr_comments_enabled = true
      preview_branch_excludes = ["string"]
      preview_branch_includes = ["string"]
      preview_deployment_setting = "all"
      production_branch = "main"
      production_deployments_enabled = true
      repo_id = "12345678"
      repo_name = "my-repo"
    }
    type = "github"
  }
}

# Import an existing cloudflare_pages_project:
# terraform import cloudflare_pages_project.example '<account_id>/<project_name>'
```

## Responses

### 200

Create project response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "build_config": {
      "build_caching": true,
      "build_command": "npm run build",
      "destination_dir": "build",
      "root_dir": "/",
      "web_analytics_tag": "cee1c73f6e4743d0b5e6bb1a0bcaabcc",
      "web_analytics_token": "021e1057c18547eca7b79f2516f06o7x"
    },
    "build_image_auto_upgrade": {
      "from_version": 1,
      "to_version": 3
    },
    "canonical_deployment": {
      "aliases": [
        "https://branchname.projectname.pages.dev"
      ],
      "build_config": {
        "build_caching": true,
        "build_command": "npm run build",
        "destination_dir": "build",
        "root_dir": "/",
        "web_analytics_tag": "cee1c73f6e4743d0b5e6bb1a0bcaabcc",
        "web_analytics_token": "021e1057c18547eca7b79f2516f06o7x"
      },
      "created_on": "2021-03-09T00:55:03.923456Z",
      "deployment_trigger": {
        "metadata": {
          "branch": "main",
          "commit_dirty": false,
          "commit_hash": "ad9ccd918a81025731e10e40267e11273a263421",
          "commit_message": "Update index.html"
        },
        "type": "ad_hoc"
      },
      "env_vars": {
        "property1": {
          "type": "plain_text",
          "value": "hello world"
        },
        "property2": {
          "type": "plain_text",
          "value": "hello world"
        }
      },
      "environment": "preview",
      "id": "f64788e9-fccd-4d4a-a28a-cb84f88f6",
      "is_skipped": true,
      "latest_stage": {
        "ended_on": "2021-03-09T00:58:59.045655",
        "name": "deploy",
        "started_on": "2021-03-09T00:55:03.923456Z",
        "status": "success"
      },
      "modified_on": "2021-03-09T00:58:59.045655",
      "project_id": "7b162ea7-7367-4d67-bcde-1160995d5",
      "project_name": "this-is-my-project-01",
      "short_id": "f64788e9",
      "skip_reason": "commit_message",
      "source": {
        "config": {
          "deployments_enabled": true,
          "owner": "my-org",
          "owner_id": "12345678",
          "path_excludes": [
            "string"
          ],
          "path_includes": [
            "string"
          ],
          "pr_comments_enabled": true,
          "preview_branch_excludes": [
            "string"
          ],
          "preview_branch_includes": [
            "string"
          ],
          "preview_deployment_setting": "all",
          "production_branch": "main",
          "production_deployments_enabled": true,
          "repo_id": "12345678",
          "repo_name": "my-repo"
        },
        "type": "github"
      },
      "stages": [
        {
          "ended_on": "2021-06-03T15:39:03.134378Z",
          "name": "queued",
          "started_on": "2021-06-03T15:38:15.608194Z",
          "status": "active"
        },
        {
          "ended_on": null,
          "name": "initialize",
          "started_on": null,
          "status": "idle"
        },
        {
          "ended_on": null,
          "name": "clone_repo",
          "started_on": null,
          "status": "idle"
        },
        {
          "ended_on": null,
          "name": "build",
          "started_on": null,
          "status": "idle"
        },
        {
          "ended_on": null,
          "name": "deploy",
          "started_on": null,
          "status": "idle"
        }
      ],
      "url": "https://f64788e9.ninjakittens.pages.dev",
      "uses_functions": true
    },
    "created_on": "2017-01-01T00:00:00Z",
    "deployment_configs": {
      "preview": {
        "ai_bindings": {
          "AI_BINDING": {
            "project_id": "some-project-id"
          }
        },
        "always_use_latest_compatibility_date": false,
        "analytics_engine_datasets": {
          "ANALYTICS_ENGINE_BINDING": {
            "dataset": "api_analytics"
          }
        },
        "browsers": {
          "BROWSER": {}
        },
        "build_image_major_version": 3,
        "compatibility_date": "2025-01-01T00:00:00Z",
        "compatibility_flags": [
          "url_standard"
        ],
        "d1_databases": {
          "D1_BINDING": {
            "id": "445e2955-951a-43f8-a35b-a4d0c8138f63"
          }
        },
        "durable_object_namespaces": {
          "DO_BINDING": {
            "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
          }
        },
        "env_vars": {
          "property1": {
            "type": "plain_text",
            "value": "hello world"
          },
          "property2": {
            "type": "plain_text",
            "value": "hello world"
          }
        },
        "fail_open": true,
        "hyperdrive_bindings": {
          "HYPERDRIVE": {
            "id": "a76a99bc342644deb02c38d66082262a"
          }
        },
        "kv_namespaces": {
          "KV_BINDING": {
            "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
          }
        },
        "limits": {
          "cpu_ms": 100
        },
        "mtls_certificates": {
          "MTLS": {
            "certificate_id": "d7cdd17c-916f-4cb7-aabe-585eb382ec4e"
          }
        },
        "placement": {
          "mode": "smart"
        },
        "queue_producers": {
          "QUEUE_PRODUCER_BINDING": {
            "name": "some-queue"
          }
        },
        "r2_buckets": {
          "R2_BINDING": {
            "name": "some-bucket"
          }
        },
        "services": {
          "SERVICE_BINDING": {
            "entrypoint": "MyHandler",
            "environment": "production",
            "service": "example-worker"
          }
        },
        "usage_model": "standard",
        "vectorize_bindings": {
          "VECTORIZE": {
            "index_name": "my_index"
          }
        },
        "wrangler_config_hash": "abc123def456"
      },
      "production": {
        "ai_bindings": {
          "AI_BINDING": {
            "project_id": "some-project-id"
          }
        },
        "always_use_latest_compatibility_date": false,
        "analytics_engine_datasets": {
          "ANALYTICS_ENGINE_BINDING": {
            "dataset": "api_analytics"
          }
        },
        "browsers": {
          "BROWSER": {}
        },
        "build_image_major_version": 3,
        "compatibility_date": "2025-01-01T00:00:00Z",
        "compatibility_flags": [
          "url_standard"
        ],
        "d1_databases": {
          "D1_BINDING": {
            "id": "445e2955-951a-43f8-a35b-a4d0c8138f63"
          }
        },
        "durable_object_namespaces": {
          "DO_BINDING": {
            "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
          }
        },
        "env_vars": {
          "property1": {
            "type": "plain_text",
            "value": "hello world"
          },
          "property2": {
            "type": "plain_text",
            "value": "hello world"
          }
        },
        "fail_open": true,
        "hyperdrive_bindings": {
          "HYPERDRIVE": {
            "id": "a76a99bc342644deb02c38d66082262a"
          }
        },
        "kv_namespaces": {
          "KV_BINDING": {
            "namespace_id": "5eb63bbbe01eeed093cb22bb8f5acdc3"
          }
        },
        "limits": {
          "cpu_ms": 100
        },
        "mtls_certificates": {
          "MTLS": {
            "certificate_id": "d7cdd17c-916f-4cb7-aabe-585eb382ec4e"
          }
        },
        "placement": {
          "mode": "smart"
        },
        "queue_producers": {
          "QUEUE_PRODUCER_BINDING": {
            "name": "some-queue"
          }
        },
        "r2_buckets": {
          "R2_BINDING": {
            "name": "some-bucket"
          }
        },
        "services": {
          "SERVICE_BINDING": {
            "entrypoint": "MyHandler",
            "environment": "production",
            "service": "example-worker"
          }
        },
        "usage_model": "standard",
        "vectorize_bindings": {
          "VECTORIZE": {
            "index_name": "my_index"
          }
        },
        "wrangler_config_hash": "abc123def456"
      }
    },
    "domains": [
      "customdomain.com",
      "customdomain.org"
    ],
    "framework": "string",
    "framework_version": "string",
    "id": "7b162ea7-7367-4d67-bcde-1160995d5",
    "latest_deployment": {
      "aliases": [
        "https://branchname.projectname.pages.dev"
      ],
      "build_config": {
        "build_caching": true,
        "build_command": "npm run build",
        "destination_dir": "build",
        "root_dir": "/",
        "web_analytics_tag": "cee1c73f6e4743d0b5e6bb1a0bcaabcc",
        "web_analytics_token": "021e1057c18547eca7b79f2516f06o7x"
      },
      "created_on": "2021-03-09T00:55:03.923456Z",
      "deployment_trigger": {
        "metadata": {
          "branch": "main",
          "commit_dirty": false,
          "commit_hash": "ad9ccd918a81025731e10e40267e11273a263421",
          "commit_message": "Update index.html"
        },
        "type": "ad_hoc"
      },
      "env_vars": {
        "property1": {
          "type": "plain_text",
          "value": "hello world"
        },
        "property2": {
          "type": "plain_text",
          "value": "hello world"
        }
      },
      "environment": "preview",
      "id": "f64788e9-fccd-4d4a-a28a-cb84f88f6",
      "is_skipped": true,
      "latest_stage": {
        "ended_on": "2021-03-09T00:58:59.045655",
        "name": "deploy",
        "started_on": "2021-03-09T00:55:03.923456Z",
        "status": "success"
      },
      "modified_on": "2021-03-09T00:58:59.045655",
      "project_id": "7b162ea7-7367-4d67-bcde-1160995d5",
      "project_name": "this-is-my-project-01",
      "short_id": "f64788e9",
      "skip_reason": "commit_message",
      "source": {
        "config": {
          "deployments_enabled": true,
          "owner": "my-org",
          "owner_id": "12345678",
          "path_excludes": [
            "string"
          ],
          "path_includes": [
            "string"
          ],
          "pr_comments_enabled": true,
          "preview_branch_excludes": [
            "string"
          ],
          "preview_branch_includes": [
            "string"
          ],
          "preview_deployment_setting": "all",
          "production_branch": "main",
          "production_deployments_enabled": true,
          "repo_id": "12345678",
          "repo_name": "my-repo"
        },
        "type": "github"
      },
      "stages": [
        {
          "ended_on": "2021-06-03T15:39:03.134378Z",
          "name": "queued",
          "started_on": "2021-06-03T15:38:15.608194Z",
          "status": "active"
        },
        {
          "ended_on": null,
          "name": "initialize",
          "started_on": null,
          "status": "idle"
        },
        {
          "ended_on": null,
          "name": "clone_repo",
          "started_on": null,
          "status": "idle"
        },
        {
          "ended_on": null,
          "name": "build",
          "started_on": null,
          "status": "idle"
        },
        {
          "ended_on": null,
          "name": "deploy",
          "started_on": null,
          "status": "idle"
        }
      ],
      "url": "https://f64788e9.ninjakittens.pages.dev",
      "uses_functions": true
    },
    "name": "this-is-my-project-01",
    "preview_script_name": "pages-worker--1234567-preview",
    "production_branch": "main",
    "production_script_name": "pages-worker--1234567-production",
    "source": {
      "config": {
        "deployments_enabled": true,
        "owner": "my-org",
        "owner_id": "12345678",
        "path_excludes": [
          "string"
        ],
        "path_includes": [
          "string"
        ],
        "pr_comments_enabled": true,
        "preview_branch_excludes": [
          "string"
        ],
        "preview_branch_includes": [
          "string"
        ],
        "preview_deployment_setting": "all",
        "production_branch": "main",
        "production_deployments_enabled": true,
        "repo_id": "12345678",
        "repo_name": "my-repo"
      },
      "type": "github"
    },
    "subdomain": "helloworld.pages.dev",
    "uses_functions": true
  }
}
```

- `errors` (`pages-project-create-project.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-project-create-project.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-project-create-project.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-project-create-project.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-project-create-project.response.200.errors.source`; object, optional)
    - `pointer` (`pages-project-create-project.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-project-create-project.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-project-create-project.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-project-create-project.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-project-create-project.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-project-create-project.response.200.messages.source`; object, optional)
    - `pointer` (`pages-project-create-project.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-project-create-project.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-project-create-project.response.200.result`; object, required)
  - `canonical_deployment` (`pages-project-create-project.response.200.result.canonical_deployment`; object, required, nullable) — Most recent production deployment of the project.
    - `aliases` (`pages-project-create-project.response.200.result.canonical_deployment.aliases`; array of string, required, nullable) — A list of alias URLs pointing to this deployment.
      - example: `["https://branchname.projectname.pages.dev"]`
    - `build_config` (`pages-project-create-project.response.200.result.canonical_deployment.build_config`; object, required) — Configs for the project build process.
      - `web_analytics_tag` (`pages-project-create-project.response.200.result.canonical_deployment.build_config.web_analytics_tag`; string, required, nullable) — The classifying tag for analytics.
        - example: `"cee1c73f6e4743d0b5e6bb1a0bcaabcc"`
      - `web_analytics_token` (`pages-project-create-project.response.200.result.canonical_deployment.build_config.web_analytics_token`; string, required, nullable) — The auth token for analytics.
        - example: `"021e1057c18547eca7b79f2516f06o7x"`
      - `build_caching` (`pages-project-create-project.response.200.result.canonical_deployment.build_config.build_caching`; boolean, optional, nullable) — Enable build caching for the project.
        - example: `true`
      - `build_command` (`pages-project-create-project.response.200.result.canonical_deployment.build_config.build_command`; string, optional, nullable) — Command used to build project.
        - example: `"npm run build"`
      - `destination_dir` (`pages-project-create-project.response.200.result.canonical_deployment.build_config.destination_dir`; string, optional, nullable) — Assets output directory of the build.
        - example: `"build"`
      - `root_dir` (`pages-project-create-project.response.200.result.canonical_deployment.build_config.root_dir`; string, optional, nullable) — Directory to run the command.
        - example: `"/"`
    - `created_on` (`pages-project-create-project.response.200.result.canonical_deployment.created_on`; string, required) — When the deployment was created.
      - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
    - `deployment_trigger` (`pages-project-create-project.response.200.result.canonical_deployment.deployment_trigger`; object, required) — Info about what caused the deployment.
      - `metadata` (`pages-project-create-project.response.200.result.canonical_deployment.deployment_trigger.metadata`; object, required) — Additional info about the trigger.
        - `branch` (`pages-project-create-project.response.200.result.canonical_deployment.deployment_trigger.metadata.branch`; string, required) — Where the trigger happened.
          - example: `"main"`
        - `commit_dirty` (`pages-project-create-project.response.200.result.canonical_deployment.deployment_trigger.metadata.commit_dirty`; boolean, required) — Whether the deployment trigger commit was dirty.
          - example: `false`
        - `commit_hash` (`pages-project-create-project.response.200.result.canonical_deployment.deployment_trigger.metadata.commit_hash`; string, required) — Hash of the deployment trigger commit.
          - example: `"ad9ccd918a81025731e10e40267e11273a263421"`
        - `commit_message` (`pages-project-create-project.response.200.result.canonical_deployment.deployment_trigger.metadata.commit_message`; string, required) — Message of the deployment trigger commit.
          - example: `"Update index.html"`
      - `type` (`pages-project-create-project.response.200.result.canonical_deployment.deployment_trigger.type`; string, required) — What caused the deployment.
        - one of `"github:push"`, `"ad_hoc"`, `"deploy_hook"` · example: `"ad_hoc"`
    - `env_vars` (`pages-project-create-project.response.200.result.canonical_deployment.env_vars`; map of one of, required, nullable) — Environment variables used for builds and Pages Functions.
    - `environment` (`pages-project-create-project.response.200.result.canonical_deployment.environment`; string, required) — Type of deploy.
      - one of `"preview"`, `"production"` · example: `"preview"`
    - `id` (`pages-project-create-project.response.200.result.canonical_deployment.id`; string, required) — Id of the deployment.
      - example: `"f64788e9-fccd-4d4a-a28a-cb84f88f6"`
    - `is_skipped` (`pages-project-create-project.response.200.result.canonical_deployment.is_skipped`; boolean, required) — Whether the deployment was skipped.
      - example: `true`
    - `latest_stage` (`pages-project-create-project.response.200.result.canonical_deployment.latest_stage`; object, required) — The status of the deployment.
      - `ended_on` (`pages-project-create-project.response.200.result.canonical_deployment.latest_stage.ended_on`; string, required, nullable) — When the stage ended.
        - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
      - `name` (`pages-project-create-project.response.200.result.canonical_deployment.latest_stage.name`; string, required) — The current build stage.
        - one of `"queued"`, `"initialize"`, `"clone_repo"`, `"build"`, `"deploy"` · example: `"deploy"`
      - `started_on` (`pages-project-create-project.response.200.result.canonical_deployment.latest_stage.started_on`; string, required, nullable) — When the stage started.
        - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
      - `status` (`pages-project-create-project.response.200.result.canonical_deployment.latest_stage.status`; string, required) — State of the current stage.
        - one of `"success"`, `"idle"`, `"active"`, `"failure"`, `"canceled"`, `"skipped"` · example: `"success"`
    - `modified_on` (`pages-project-create-project.response.200.result.canonical_deployment.modified_on`; string, required) — When the deployment was last modified.
      - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
    - `project_id` (`pages-project-create-project.response.200.result.canonical_deployment.project_id`; string, required) — Id of the project.
      - example: `"7b162ea7-7367-4d67-bcde-1160995d5"`
    - `project_name` (`pages-project-create-project.response.200.result.canonical_deployment.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
      - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
    - `short_id` (`pages-project-create-project.response.200.result.canonical_deployment.short_id`; string, required) — Short Id (8 character) of the deployment.
      - example: `"f64788e9"`
    - `source` (`pages-project-create-project.response.200.result.canonical_deployment.source`; object, required) — Configs for the project source control.
      - `config` (`pages-project-create-project.response.200.result.canonical_deployment.source.config`; object, required)
        - `deployments_enabled` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.deployments_enabled`; boolean, required, deprecated) — Whether to enable automatic deployments when pushing to the source repository. When disabled, no deployments (production or preview) will be triggered automatically.
        - `owner` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.owner`; string, required) — The owner of the repository.
          - example: `"my-org"`
        - `owner_id` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.owner_id`; string, required) — The owner ID of the repository.
          - example: `"12345678"`
        - `path_excludes` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.path_excludes`; array of string, required) — A list of paths that should be excluded from triggering a preview deployment. Wildcard syntax (`*`) is supported.
        - `path_includes` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.path_includes`; array of string, required) — A list of paths that should be watched to trigger a preview deployment. Wildcard syntax (`*`) is supported.
        - `pr_comments_enabled` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.pr_comments_enabled`; boolean, required) — Whether to enable PR comments.
        - `preview_branch_excludes` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.preview_branch_excludes`; array of string, required) — A list of branches that should not trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
        - `preview_branch_includes` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.preview_branch_includes`; array of string, required) — A list of branches that should trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
        - `preview_deployment_setting` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.preview_deployment_setting`; string, required) — Controls whether commits to preview branches trigger a preview deployment.
          - one of `"all"`, `"none"`, `"custom"`
        - `production_branch` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.production_branch`; string, required) — The production branch of the repository.
          - example: `"main"`
        - `production_deployments_enabled` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.production_deployments_enabled`; boolean, required) — Whether to trigger a production deployment on commits to the production branch.
        - `repo_id` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.repo_id`; string, required) — The ID of the repository.
          - example: `"12345678"`
        - `repo_name` (`pages-project-create-project.response.200.result.canonical_deployment.source.config.repo_name`; string, required) — The name of the repository.
          - example: `"my-repo"`
      - `type` (`pages-project-create-project.response.200.result.canonical_deployment.source.type`; string, required) — The source control management provider.
        - one of `"github"`, `"gitlab"` · example: `"github"`
    - `stages` (`pages-project-create-project.response.200.result.canonical_deployment.stages`; array of object, required) — List of past stages.
      - example: `[{"ended_on":"2021-06-03T15:39:03.134378Z","name":"queued","started_on":"2021-06-03T15:38:15.608194Z","status":"active"},{"ended_on":null,"name":"initialize","started_on":null,"status":"idle"},{"ended_on":null,"name":"clone_repo","started_on":null,"status":"idle"},{"ended_on":null,"name":"build","started_on":null,"status":"idle"},{"ended_on":null,"name":"deploy","started_on":null,"status":"idle"}]`
      - `ended_on` (`pages-project-create-project.response.200.result.canonical_deployment.stages.ended_on`; string, required, nullable) — When the stage ended.
        - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
      - `name` (`pages-project-create-project.response.200.result.canonical_deployment.stages.name`; string, required) — The current build stage.
        - one of `"queued"`, `"initialize"`, `"clone_repo"`, `"build"`, `"deploy"` · example: `"deploy"`
      - `started_on` (`pages-project-create-project.response.200.result.canonical_deployment.stages.started_on`; string, required, nullable) — When the stage started.
        - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
      - `status` (`pages-project-create-project.response.200.result.canonical_deployment.stages.status`; string, required) — State of the current stage.
        - one of `"success"`, `"idle"`, `"active"`, `"failure"`, `"canceled"`, `"skipped"` · example: `"success"`
    - `url` (`pages-project-create-project.response.200.result.canonical_deployment.url`; string, required) — The live URL to view this deployment.
      - example: `"https://f64788e9.ninjakittens.pages.dev"`
    - `skip_reason` (`pages-project-create-project.response.200.result.canonical_deployment.skip_reason`; string, optional, nullable) — Why the deployment was skipped.
      - one of `"commit_message"`, `"preview_deployments_disabled"`, `"production_deployments_disabled"`, `"path_config"`, `"branch_config"`, `"pages_to_workers_conversion"`, `"superseded_queued_build"` · example: `"commit_message"`
    - `uses_functions` (`pages-project-create-project.response.200.result.canonical_deployment.uses_functions`; boolean, optional, nullable) — Whether the deployment uses functions.
  - `created_on` (`pages-project-create-project.response.200.result.created_on`; string, required) — When the project was created.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `deployment_configs` (`pages-project-create-project.response.200.result.deployment_configs`; object, required) — Configs for deployments in a project.
    - `preview` (`pages-project-create-project.response.200.result.deployment_configs.preview`; object, required) — Configs for preview deploys.
      - `always_use_latest_compatibility_date` (`pages-project-create-project.response.200.result.deployment_configs.preview.always_use_latest_compatibility_date`; boolean, required) — Whether to always use the latest compatibility date for Pages Functions.
        - example: `false`
      - `build_image_major_version` (`pages-project-create-project.response.200.result.deployment_configs.preview.build_image_major_version`; integer, required) — The major version of the build image to use for Pages Functions. Version 1 is retired and its projects are moved to version 3. Once a project's builds have been moved, this is the version the builds run on and `build_image_auto_upgrade` is set on the project.
        - example: `3`
      - `compatibility_date` (`pages-project-create-project.response.200.result.deployment_configs.preview.compatibility_date`; string, required) — Compatibility date used for Pages Functions.
        - example: `"2025-01-01T00:00:00Z"`
      - `compatibility_flags` (`pages-project-create-project.response.200.result.deployment_configs.preview.compatibility_flags`; array of string, required) — Compatibility flags used for Pages Functions.
        - example: `["url_standard"]`
      - `env_vars` (`pages-project-create-project.response.200.result.deployment_configs.preview.env_vars`; map of one of, required, nullable) — Environment variables used for builds and Pages Functions.
      - `fail_open` (`pages-project-create-project.response.200.result.deployment_configs.preview.fail_open`; boolean, required) — Whether to fail open when the deployment config cannot be applied.
        - example: `true`
      - `usage_model` (`pages-project-create-project.response.200.result.deployment_configs.preview.usage_model`; string, required, deprecated) — The usage model for Pages Functions.
        - one of `"standard"`, `"bundled"`, `"unbound"` · example: `"standard"`
      - `ai_bindings` (`pages-project-create-project.response.200.result.deployment_configs.preview.ai_bindings`; map of object, optional) — Constellation bindings used for Pages Functions.
        - example: `{"AI_BINDING":{"project_id":"some-project-id"}}`
      - `analytics_engine_datasets` (`pages-project-create-project.response.200.result.deployment_configs.preview.analytics_engine_datasets`; map of object, optional) — Analytics Engine bindings used for Pages Functions.
        - example: `{"ANALYTICS_ENGINE_BINDING":{"dataset":"api_analytics"}}`
      - `browsers` (`pages-project-create-project.response.200.result.deployment_configs.preview.browsers`; map of object, optional) — Browser bindings used for Pages Functions.
        - example: `{"BROWSER":{}}`
      - `d1_databases` (`pages-project-create-project.response.200.result.deployment_configs.preview.d1_databases`; map of object, optional) — D1 databases used for Pages Functions.
        - example: `{"D1_BINDING":{"id":"445e2955-951a-43f8-a35b-a4d0c8138f63"}}`
      - `durable_object_namespaces` (`pages-project-create-project.response.200.result.deployment_configs.preview.durable_object_namespaces`; map of object, optional) — Durable Object namespaces used for Pages Functions.
        - example: `{"DO_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
      - `hyperdrive_bindings` (`pages-project-create-project.response.200.result.deployment_configs.preview.hyperdrive_bindings`; map of object, optional) — Hyperdrive bindings used for Pages Functions.
        - example: `{"HYPERDRIVE":{"id":"a76a99bc342644deb02c38d66082262a"}}`
      - `kv_namespaces` (`pages-project-create-project.response.200.result.deployment_configs.preview.kv_namespaces`; map of object, optional) — KV namespaces used for Pages Functions.
        - example: `{"KV_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
      - `limits` (`pages-project-create-project.response.200.result.deployment_configs.preview.limits`; object, optional) — Limits for Pages Functions.
        - example: `{"cpu_ms":100}`
        - `cpu_ms` (`pages-project-create-project.response.200.result.deployment_configs.preview.limits.cpu_ms`; integer, required) — CPU time limit in milliseconds.
          - example: `100`
      - `mtls_certificates` (`pages-project-create-project.response.200.result.deployment_configs.preview.mtls_certificates`; map of object, optional) — mTLS bindings used for Pages Functions.
        - example: `{"MTLS":{"certificate_id":"d7cdd17c-916f-4cb7-aabe-585eb382ec4e"}}`
      - `placement` (`pages-project-create-project.response.200.result.deployment_configs.preview.placement`; object, optional) — Placement setting used for Pages Functions.
        - example: `{"mode":"smart"}`
        - `mode` (`pages-project-create-project.response.200.result.deployment_configs.preview.placement.mode`; string, required) — Placement mode.
          - example: `"smart"`
      - `queue_producers` (`pages-project-create-project.response.200.result.deployment_configs.preview.queue_producers`; map of object, optional) — Queue Producer bindings used for Pages Functions.
        - example: `{"QUEUE_PRODUCER_BINDING":{"name":"some-queue"}}`
      - `r2_buckets` (`pages-project-create-project.response.200.result.deployment_configs.preview.r2_buckets`; map of object, optional) — R2 buckets used for Pages Functions.
        - example: `{"R2_BINDING":{"name":"some-bucket"}}`
      - `services` (`pages-project-create-project.response.200.result.deployment_configs.preview.services`; map of object, optional) — Services used for Pages Functions.
        - example: `{"SERVICE_BINDING":{"entrypoint":"MyHandler","environment":"production","service":"example-worker"}}`
      - `vectorize_bindings` (`pages-project-create-project.response.200.result.deployment_configs.preview.vectorize_bindings`; map of object, optional) — Vectorize bindings used for Pages Functions.
        - example: `{"VECTORIZE":{"index_name":"my_index"}}`
      - `wrangler_config_hash` (`pages-project-create-project.response.200.result.deployment_configs.preview.wrangler_config_hash`; string, optional) — Hash of the Wrangler configuration used for the deployment.
        - example: `"abc123def456"`
    - `production` (`pages-project-create-project.response.200.result.deployment_configs.production`; object, required) — Configs for production deploys.
      - `always_use_latest_compatibility_date` (`pages-project-create-project.response.200.result.deployment_configs.production.always_use_latest_compatibility_date`; boolean, required) — Whether to always use the latest compatibility date for Pages Functions.
        - example: `false`
      - `build_image_major_version` (`pages-project-create-project.response.200.result.deployment_configs.production.build_image_major_version`; integer, required) — The major version of the build image to use for Pages Functions. Version 1 is retired and its projects are moved to version 3. Once a project's builds have been moved, this is the version the builds run on and `build_image_auto_upgrade` is set on the project.
        - example: `3`
      - `compatibility_date` (`pages-project-create-project.response.200.result.deployment_configs.production.compatibility_date`; string, required) — Compatibility date used for Pages Functions.
        - example: `"2025-01-01T00:00:00Z"`
      - `compatibility_flags` (`pages-project-create-project.response.200.result.deployment_configs.production.compatibility_flags`; array of string, required) — Compatibility flags used for Pages Functions.
        - example: `["url_standard"]`
      - `env_vars` (`pages-project-create-project.response.200.result.deployment_configs.production.env_vars`; map of one of, required, nullable) — Environment variables used for builds and Pages Functions.
      - `fail_open` (`pages-project-create-project.response.200.result.deployment_configs.production.fail_open`; boolean, required) — Whether to fail open when the deployment config cannot be applied.
        - example: `true`
      - `usage_model` (`pages-project-create-project.response.200.result.deployment_configs.production.usage_model`; string, required, deprecated) — The usage model for Pages Functions.
        - one of `"standard"`, `"bundled"`, `"unbound"` · example: `"standard"`
      - `ai_bindings` (`pages-project-create-project.response.200.result.deployment_configs.production.ai_bindings`; map of object, optional) — Constellation bindings used for Pages Functions.
        - example: `{"AI_BINDING":{"project_id":"some-project-id"}}`
      - `analytics_engine_datasets` (`pages-project-create-project.response.200.result.deployment_configs.production.analytics_engine_datasets`; map of object, optional) — Analytics Engine bindings used for Pages Functions.
        - example: `{"ANALYTICS_ENGINE_BINDING":{"dataset":"api_analytics"}}`
      - `browsers` (`pages-project-create-project.response.200.result.deployment_configs.production.browsers`; map of object, optional) — Browser bindings used for Pages Functions.
        - example: `{"BROWSER":{}}`
      - `d1_databases` (`pages-project-create-project.response.200.result.deployment_configs.production.d1_databases`; map of object, optional) — D1 databases used for Pages Functions.
        - example: `{"D1_BINDING":{"id":"445e2955-951a-43f8-a35b-a4d0c8138f63"}}`
      - `durable_object_namespaces` (`pages-project-create-project.response.200.result.deployment_configs.production.durable_object_namespaces`; map of object, optional) — Durable Object namespaces used for Pages Functions.
        - example: `{"DO_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
      - `hyperdrive_bindings` (`pages-project-create-project.response.200.result.deployment_configs.production.hyperdrive_bindings`; map of object, optional) — Hyperdrive bindings used for Pages Functions.
        - example: `{"HYPERDRIVE":{"id":"a76a99bc342644deb02c38d66082262a"}}`
      - `kv_namespaces` (`pages-project-create-project.response.200.result.deployment_configs.production.kv_namespaces`; map of object, optional) — KV namespaces used for Pages Functions.
        - example: `{"KV_BINDING":{"namespace_id":"5eb63bbbe01eeed093cb22bb8f5acdc3"}}`
      - `limits` (`pages-project-create-project.response.200.result.deployment_configs.production.limits`; object, optional) — Limits for Pages Functions.
        - example: `{"cpu_ms":100}`
        - `cpu_ms` (`pages-project-create-project.response.200.result.deployment_configs.production.limits.cpu_ms`; integer, required) — CPU time limit in milliseconds.
          - example: `100`
      - `mtls_certificates` (`pages-project-create-project.response.200.result.deployment_configs.production.mtls_certificates`; map of object, optional) — mTLS bindings used for Pages Functions.
        - example: `{"MTLS":{"certificate_id":"d7cdd17c-916f-4cb7-aabe-585eb382ec4e"}}`
      - `placement` (`pages-project-create-project.response.200.result.deployment_configs.production.placement`; object, optional) — Placement setting used for Pages Functions.
        - example: `{"mode":"smart"}`
        - `mode` (`pages-project-create-project.response.200.result.deployment_configs.production.placement.mode`; string, required) — Placement mode.
          - example: `"smart"`
      - `queue_producers` (`pages-project-create-project.response.200.result.deployment_configs.production.queue_producers`; map of object, optional) — Queue Producer bindings used for Pages Functions.
        - example: `{"QUEUE_PRODUCER_BINDING":{"name":"some-queue"}}`
      - `r2_buckets` (`pages-project-create-project.response.200.result.deployment_configs.production.r2_buckets`; map of object, optional) — R2 buckets used for Pages Functions.
        - example: `{"R2_BINDING":{"name":"some-bucket"}}`
      - `services` (`pages-project-create-project.response.200.result.deployment_configs.production.services`; map of object, optional) — Services used for Pages Functions.
        - example: `{"SERVICE_BINDING":{"entrypoint":"MyHandler","environment":"production","service":"example-worker"}}`
      - `vectorize_bindings` (`pages-project-create-project.response.200.result.deployment_configs.production.vectorize_bindings`; map of object, optional) — Vectorize bindings used for Pages Functions.
        - example: `{"VECTORIZE":{"index_name":"my_index"}}`
      - `wrangler_config_hash` (`pages-project-create-project.response.200.result.deployment_configs.production.wrangler_config_hash`; string, optional) — Hash of the Wrangler configuration used for the deployment.
        - example: `"abc123def456"`
  - `framework` (`pages-project-create-project.response.200.result.framework`; string, required) — Framework the project is using.
  - `framework_version` (`pages-project-create-project.response.200.result.framework_version`; string, required) — Version of the framework the project is using.
  - `id` (`pages-project-create-project.response.200.result.id`; string, required) — ID of the project.
    - example: `"7b162ea7-7367-4d67-bcde-1160995d5"`
  - `latest_deployment` (`pages-project-create-project.response.200.result.latest_deployment`; object, required, nullable) — Most recent deployment of the project.
    - `aliases` (`pages-project-create-project.response.200.result.latest_deployment.aliases`; array of string, required, nullable) — A list of alias URLs pointing to this deployment.
      - example: `["https://branchname.projectname.pages.dev"]`
    - `build_config` (`pages-project-create-project.response.200.result.latest_deployment.build_config`; object, required) — Configs for the project build process.
      - `web_analytics_tag` (`pages-project-create-project.response.200.result.latest_deployment.build_config.web_analytics_tag`; string, required, nullable) — The classifying tag for analytics.
        - example: `"cee1c73f6e4743d0b5e6bb1a0bcaabcc"`
      - `web_analytics_token` (`pages-project-create-project.response.200.result.latest_deployment.build_config.web_analytics_token`; string, required, nullable) — The auth token for analytics.
        - example: `"021e1057c18547eca7b79f2516f06o7x"`
      - `build_caching` (`pages-project-create-project.response.200.result.latest_deployment.build_config.build_caching`; boolean, optional, nullable) — Enable build caching for the project.
        - example: `true`
      - `build_command` (`pages-project-create-project.response.200.result.latest_deployment.build_config.build_command`; string, optional, nullable) — Command used to build project.
        - example: `"npm run build"`
      - `destination_dir` (`pages-project-create-project.response.200.result.latest_deployment.build_config.destination_dir`; string, optional, nullable) — Assets output directory of the build.
        - example: `"build"`
      - `root_dir` (`pages-project-create-project.response.200.result.latest_deployment.build_config.root_dir`; string, optional, nullable) — Directory to run the command.
        - example: `"/"`
    - `created_on` (`pages-project-create-project.response.200.result.latest_deployment.created_on`; string, required) — When the deployment was created.
      - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
    - `deployment_trigger` (`pages-project-create-project.response.200.result.latest_deployment.deployment_trigger`; object, required) — Info about what caused the deployment.
      - `metadata` (`pages-project-create-project.response.200.result.latest_deployment.deployment_trigger.metadata`; object, required) — Additional info about the trigger.
        - `branch` (`pages-project-create-project.response.200.result.latest_deployment.deployment_trigger.metadata.branch`; string, required) — Where the trigger happened.
          - example: `"main"`
        - `commit_dirty` (`pages-project-create-project.response.200.result.latest_deployment.deployment_trigger.metadata.commit_dirty`; boolean, required) — Whether the deployment trigger commit was dirty.
          - example: `false`
        - `commit_hash` (`pages-project-create-project.response.200.result.latest_deployment.deployment_trigger.metadata.commit_hash`; string, required) — Hash of the deployment trigger commit.
          - example: `"ad9ccd918a81025731e10e40267e11273a263421"`
        - `commit_message` (`pages-project-create-project.response.200.result.latest_deployment.deployment_trigger.metadata.commit_message`; string, required) — Message of the deployment trigger commit.
          - example: `"Update index.html"`
      - `type` (`pages-project-create-project.response.200.result.latest_deployment.deployment_trigger.type`; string, required) — What caused the deployment.
        - one of `"github:push"`, `"ad_hoc"`, `"deploy_hook"` · example: `"ad_hoc"`
    - `env_vars` (`pages-project-create-project.response.200.result.latest_deployment.env_vars`; map of one of, required, nullable) — Environment variables used for builds and Pages Functions.
    - `environment` (`pages-project-create-project.response.200.result.latest_deployment.environment`; string, required) — Type of deploy.
      - one of `"preview"`, `"production"` · example: `"preview"`
    - `id` (`pages-project-create-project.response.200.result.latest_deployment.id`; string, required) — Id of the deployment.
      - example: `"f64788e9-fccd-4d4a-a28a-cb84f88f6"`
    - `is_skipped` (`pages-project-create-project.response.200.result.latest_deployment.is_skipped`; boolean, required) — Whether the deployment was skipped.
      - example: `true`
    - `latest_stage` (`pages-project-create-project.response.200.result.latest_deployment.latest_stage`; object, required) — The status of the deployment.
      - `ended_on` (`pages-project-create-project.response.200.result.latest_deployment.latest_stage.ended_on`; string, required, nullable) — When the stage ended.
        - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
      - `name` (`pages-project-create-project.response.200.result.latest_deployment.latest_stage.name`; string, required) — The current build stage.
        - one of `"queued"`, `"initialize"`, `"clone_repo"`, `"build"`, `"deploy"` · example: `"deploy"`
      - `started_on` (`pages-project-create-project.response.200.result.latest_deployment.latest_stage.started_on`; string, required, nullable) — When the stage started.
        - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
      - `status` (`pages-project-create-project.response.200.result.latest_deployment.latest_stage.status`; string, required) — State of the current stage.
        - one of `"success"`, `"idle"`, `"active"`, `"failure"`, `"canceled"`, `"skipped"` · example: `"success"`
    - `modified_on` (`pages-project-create-project.response.200.result.latest_deployment.modified_on`; string, required) — When the deployment was last modified.
      - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
    - `project_id` (`pages-project-create-project.response.200.result.latest_deployment.project_id`; string, required) — Id of the project.
      - example: `"7b162ea7-7367-4d67-bcde-1160995d5"`
    - `project_name` (`pages-project-create-project.response.200.result.latest_deployment.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
      - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
    - `short_id` (`pages-project-create-project.response.200.result.latest_deployment.short_id`; string, required) — Short Id (8 character) of the deployment.
      - example: `"f64788e9"`
    - `source` (`pages-project-create-project.response.200.result.latest_deployment.source`; object, required) — Configs for the project source control.
      - `config` (`pages-project-create-project.response.200.result.latest_deployment.source.config`; object, required)
        - `deployments_enabled` (`pages-project-create-project.response.200.result.latest_deployment.source.config.deployments_enabled`; boolean, required, deprecated) — Whether to enable automatic deployments when pushing to the source repository. When disabled, no deployments (production or preview) will be triggered automatically.
        - `owner` (`pages-project-create-project.response.200.result.latest_deployment.source.config.owner`; string, required) — The owner of the repository.
          - example: `"my-org"`
        - `owner_id` (`pages-project-create-project.response.200.result.latest_deployment.source.config.owner_id`; string, required) — The owner ID of the repository.
          - example: `"12345678"`
        - `path_excludes` (`pages-project-create-project.response.200.result.latest_deployment.source.config.path_excludes`; array of string, required) — A list of paths that should be excluded from triggering a preview deployment. Wildcard syntax (`*`) is supported.
        - `path_includes` (`pages-project-create-project.response.200.result.latest_deployment.source.config.path_includes`; array of string, required) — A list of paths that should be watched to trigger a preview deployment. Wildcard syntax (`*`) is supported.
        - `pr_comments_enabled` (`pages-project-create-project.response.200.result.latest_deployment.source.config.pr_comments_enabled`; boolean, required) — Whether to enable PR comments.
        - `preview_branch_excludes` (`pages-project-create-project.response.200.result.latest_deployment.source.config.preview_branch_excludes`; array of string, required) — A list of branches that should not trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
        - `preview_branch_includes` (`pages-project-create-project.response.200.result.latest_deployment.source.config.preview_branch_includes`; array of string, required) — A list of branches that should trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
        - `preview_deployment_setting` (`pages-project-create-project.response.200.result.latest_deployment.source.config.preview_deployment_setting`; string, required) — Controls whether commits to preview branches trigger a preview deployment.
          - one of `"all"`, `"none"`, `"custom"`
        - `production_branch` (`pages-project-create-project.response.200.result.latest_deployment.source.config.production_branch`; string, required) — The production branch of the repository.
          - example: `"main"`
        - `production_deployments_enabled` (`pages-project-create-project.response.200.result.latest_deployment.source.config.production_deployments_enabled`; boolean, required) — Whether to trigger a production deployment on commits to the production branch.
        - `repo_id` (`pages-project-create-project.response.200.result.latest_deployment.source.config.repo_id`; string, required) — The ID of the repository.
          - example: `"12345678"`
        - `repo_name` (`pages-project-create-project.response.200.result.latest_deployment.source.config.repo_name`; string, required) — The name of the repository.
          - example: `"my-repo"`
      - `type` (`pages-project-create-project.response.200.result.latest_deployment.source.type`; string, required) — The source control management provider.
        - one of `"github"`, `"gitlab"` · example: `"github"`
    - `stages` (`pages-project-create-project.response.200.result.latest_deployment.stages`; array of object, required) — List of past stages.
      - example: `[{"ended_on":"2021-06-03T15:39:03.134378Z","name":"queued","started_on":"2021-06-03T15:38:15.608194Z","status":"active"},{"ended_on":null,"name":"initialize","started_on":null,"status":"idle"},{"ended_on":null,"name":"clone_repo","started_on":null,"status":"idle"},{"ended_on":null,"name":"build","started_on":null,"status":"idle"},{"ended_on":null,"name":"deploy","started_on":null,"status":"idle"}]`
      - `ended_on` (`pages-project-create-project.response.200.result.latest_deployment.stages.ended_on`; string, required, nullable) — When the stage ended.
        - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
      - `name` (`pages-project-create-project.response.200.result.latest_deployment.stages.name`; string, required) — The current build stage.
        - one of `"queued"`, `"initialize"`, `"clone_repo"`, `"build"`, `"deploy"` · example: `"deploy"`
      - `started_on` (`pages-project-create-project.response.200.result.latest_deployment.stages.started_on`; string, required, nullable) — When the stage started.
        - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
      - `status` (`pages-project-create-project.response.200.result.latest_deployment.stages.status`; string, required) — State of the current stage.
        - one of `"success"`, `"idle"`, `"active"`, `"failure"`, `"canceled"`, `"skipped"` · example: `"success"`
    - `url` (`pages-project-create-project.response.200.result.latest_deployment.url`; string, required) — The live URL to view this deployment.
      - example: `"https://f64788e9.ninjakittens.pages.dev"`
    - `skip_reason` (`pages-project-create-project.response.200.result.latest_deployment.skip_reason`; string, optional, nullable) — Why the deployment was skipped.
      - one of `"commit_message"`, `"preview_deployments_disabled"`, `"production_deployments_disabled"`, `"path_config"`, `"branch_config"`, `"pages_to_workers_conversion"`, `"superseded_queued_build"` · example: `"commit_message"`
    - `uses_functions` (`pages-project-create-project.response.200.result.latest_deployment.uses_functions`; boolean, optional, nullable) — Whether the deployment uses functions.
  - `name` (`pages-project-create-project.response.200.result.name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
    - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
  - `preview_script_name` (`pages-project-create-project.response.200.result.preview_script_name`; string, required) — Name of the preview script.
    - example: `"pages-worker--1234567-preview"`
  - `production_branch` (`pages-project-create-project.response.200.result.production_branch`; string, required) — Production branch of the project. Used to identify production deployments.
    - example: `"main"`
  - `production_script_name` (`pages-project-create-project.response.200.result.production_script_name`; string, required) — Name of the production script.
    - example: `"pages-worker--1234567-production"`
  - `uses_functions` (`pages-project-create-project.response.200.result.uses_functions`; boolean, required, nullable) — Whether the project uses functions.
  - `build_config` (`pages-project-create-project.response.200.result.build_config`; object, optional) — Configs for the project build process.
    - `web_analytics_tag` (`pages-project-create-project.response.200.result.build_config.web_analytics_tag`; string, required, nullable) — The classifying tag for analytics.
      - example: `"cee1c73f6e4743d0b5e6bb1a0bcaabcc"`
    - `web_analytics_token` (`pages-project-create-project.response.200.result.build_config.web_analytics_token`; string, required, nullable) — The auth token for analytics.
      - example: `"021e1057c18547eca7b79f2516f06o7x"`
    - `build_caching` (`pages-project-create-project.response.200.result.build_config.build_caching`; boolean, optional, nullable) — Enable build caching for the project.
      - example: `true`
    - `build_command` (`pages-project-create-project.response.200.result.build_config.build_command`; string, optional, nullable) — Command used to build project.
      - example: `"npm run build"`
    - `destination_dir` (`pages-project-create-project.response.200.result.build_config.destination_dir`; string, optional, nullable) — Assets output directory of the build.
      - example: `"build"`
    - `root_dir` (`pages-project-create-project.response.200.result.build_config.root_dir`; string, optional, nullable) — Directory to run the command.
      - example: `"/"`
  - `build_image_auto_upgrade` (`pages-project-create-project.response.200.result.build_image_auto_upgrade`; object, optional) — Present when the project is set to a retired build image major version and its builds have been moved to a newer one. `build_image_major_version` in `deployment_configs` then reports the version the builds run on.
    - `from_version` (`pages-project-create-project.response.200.result.build_image_auto_upgrade.from_version`; integer, required) — The retired build image major version the project is set to.
      - example: `1`
    - `to_version` (`pages-project-create-project.response.200.result.build_image_auto_upgrade.to_version`; integer, required) — The build image major version the project's builds run on.
      - example: `3`
  - `domains` (`pages-project-create-project.response.200.result.domains`; array of string, optional) — A list of associated custom domains for the project.
    - example: `["customdomain.com","customdomain.org"]`
  - `source` (`pages-project-create-project.response.200.result.source`; object, optional) — Configs for the project source control.
    - `config` (`pages-project-create-project.response.200.result.source.config`; object, required)
      - `deployments_enabled` (`pages-project-create-project.response.200.result.source.config.deployments_enabled`; boolean, required, deprecated) — Whether to enable automatic deployments when pushing to the source repository. When disabled, no deployments (production or preview) will be triggered automatically.
      - `owner` (`pages-project-create-project.response.200.result.source.config.owner`; string, required) — The owner of the repository.
        - example: `"my-org"`
      - `owner_id` (`pages-project-create-project.response.200.result.source.config.owner_id`; string, required) — The owner ID of the repository.
        - example: `"12345678"`
      - `path_excludes` (`pages-project-create-project.response.200.result.source.config.path_excludes`; array of string, required) — A list of paths that should be excluded from triggering a preview deployment. Wildcard syntax (`*`) is supported.
      - `path_includes` (`pages-project-create-project.response.200.result.source.config.path_includes`; array of string, required) — A list of paths that should be watched to trigger a preview deployment. Wildcard syntax (`*`) is supported.
      - `pr_comments_enabled` (`pages-project-create-project.response.200.result.source.config.pr_comments_enabled`; boolean, required) — Whether to enable PR comments.
      - `preview_branch_excludes` (`pages-project-create-project.response.200.result.source.config.preview_branch_excludes`; array of string, required) — A list of branches that should not trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
      - `preview_branch_includes` (`pages-project-create-project.response.200.result.source.config.preview_branch_includes`; array of string, required) — A list of branches that should trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
      - `preview_deployment_setting` (`pages-project-create-project.response.200.result.source.config.preview_deployment_setting`; string, required) — Controls whether commits to preview branches trigger a preview deployment.
        - one of `"all"`, `"none"`, `"custom"`
      - `production_branch` (`pages-project-create-project.response.200.result.source.config.production_branch`; string, required) — The production branch of the repository.
        - example: `"main"`
      - `production_deployments_enabled` (`pages-project-create-project.response.200.result.source.config.production_deployments_enabled`; boolean, required) — Whether to trigger a production deployment on commits to the production branch.
      - `repo_id` (`pages-project-create-project.response.200.result.source.config.repo_id`; string, required) — The ID of the repository.
        - example: `"12345678"`
      - `repo_name` (`pages-project-create-project.response.200.result.source.config.repo_name`; string, required) — The name of the repository.
        - example: `"my-repo"`
    - `type` (`pages-project-create-project.response.200.result.source.type`; string, required) — The source control management provider.
      - one of `"github"`, `"gitlab"` · example: `"github"`
  - `subdomain` (`pages-project-create-project.response.200.result.subdomain`; string, optional) — The Cloudflare subdomain associated with the project.
    - example: `"helloworld.pages.dev"`

### 4XX

Create project response failure.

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

- `errors` (`pages-project-create-project.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-project-create-project.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-project-create-project.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-project-create-project.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/methods/create/index.md
