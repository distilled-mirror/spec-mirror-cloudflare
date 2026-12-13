---
title: "List Pages deployments"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Pages deployments

Path: API Reference › Pages › Deployments

`GET /accounts/{account_id}/pages/projects/{project_name}/deployments`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pages/projects/{project_name}/deployments`

List the production or preview deployments for a Cloudflare Pages project.

Accepted token permissions (at least one required): `Pages Metadata Read`, `Pages Read`, `Pages Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `project_name` (`pages-deployment-get-deployments.path.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
  - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
- `account_id` (`pages-deployment-get-deployments.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `env` (`pages-deployment-get-deployments.query.env`; string, optional) — Deployment environment to return. Valid values are `production` and `preview`.
  - one of `"production"`, `"preview"` · example: `"preview"`
- `page` (`pages-deployment-get-deployments.query.page`; integer, optional) — Page number of results to return.
  - example: `1`
- `per_page` (`pages-deployment-get-deployments.query.per_page`; integer, optional) — Number of results to return per page.
  - example: `10`

## Code samples

### cf CLI

```cf
cf pages deployments list \
    --project-name <project-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pages/projects/$PROJECT_NAME/deployments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const deployment of client.pages.projects.deployments.list('this-is-my-project-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(deployment.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.pages.projects.deployments.list(
    project_name="this-is-my-project-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Pages.Projects.Deployments.List(
    context.TODO(),
    "this-is-my-project-01",
    pages.ProjectDeploymentListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get deployments response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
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
    }
  ]
}
```

- `errors` (`pages-deployment-get-deployments.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-deployment-get-deployments.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-deployment-get-deployments.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-deployment-get-deployments.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-deployment-get-deployments.response.200.errors.source`; object, optional)
    - `pointer` (`pages-deployment-get-deployments.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-deployment-get-deployments.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-deployment-get-deployments.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-deployment-get-deployments.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-deployment-get-deployments.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-deployment-get-deployments.response.200.messages.source`; object, optional)
    - `pointer` (`pages-deployment-get-deployments.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-deployment-get-deployments.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-deployment-get-deployments.response.200.result`; array of object, required)
  - `aliases` (`pages-deployment-get-deployments.response.200.result.aliases`; array of string, required, nullable) — A list of alias URLs pointing to this deployment.
    - example: `["https://branchname.projectname.pages.dev"]`
  - `build_config` (`pages-deployment-get-deployments.response.200.result.build_config`; object, required) — Configs for the project build process.
    - `web_analytics_tag` (`pages-deployment-get-deployments.response.200.result.build_config.web_analytics_tag`; string, required, nullable) — The classifying tag for analytics.
      - example: `"cee1c73f6e4743d0b5e6bb1a0bcaabcc"`
    - `web_analytics_token` (`pages-deployment-get-deployments.response.200.result.build_config.web_analytics_token`; string, required, nullable) — The auth token for analytics.
      - example: `"021e1057c18547eca7b79f2516f06o7x"`
    - `build_caching` (`pages-deployment-get-deployments.response.200.result.build_config.build_caching`; boolean, optional, nullable) — Enable build caching for the project.
      - example: `true`
    - `build_command` (`pages-deployment-get-deployments.response.200.result.build_config.build_command`; string, optional, nullable) — Command used to build project.
      - example: `"npm run build"`
    - `destination_dir` (`pages-deployment-get-deployments.response.200.result.build_config.destination_dir`; string, optional, nullable) — Assets output directory of the build.
      - example: `"build"`
    - `root_dir` (`pages-deployment-get-deployments.response.200.result.build_config.root_dir`; string, optional, nullable) — Directory to run the command.
      - example: `"/"`
  - `created_on` (`pages-deployment-get-deployments.response.200.result.created_on`; string, required) — When the deployment was created.
    - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
  - `deployment_trigger` (`pages-deployment-get-deployments.response.200.result.deployment_trigger`; object, required) — Info about what caused the deployment.
    - `metadata` (`pages-deployment-get-deployments.response.200.result.deployment_trigger.metadata`; object, required) — Additional info about the trigger.
      - `branch` (`pages-deployment-get-deployments.response.200.result.deployment_trigger.metadata.branch`; string, required) — Where the trigger happened.
        - example: `"main"`
      - `commit_dirty` (`pages-deployment-get-deployments.response.200.result.deployment_trigger.metadata.commit_dirty`; boolean, required) — Whether the deployment trigger commit was dirty.
        - example: `false`
      - `commit_hash` (`pages-deployment-get-deployments.response.200.result.deployment_trigger.metadata.commit_hash`; string, required) — Hash of the deployment trigger commit.
        - example: `"ad9ccd918a81025731e10e40267e11273a263421"`
      - `commit_message` (`pages-deployment-get-deployments.response.200.result.deployment_trigger.metadata.commit_message`; string, required) — Message of the deployment trigger commit.
        - example: `"Update index.html"`
    - `type` (`pages-deployment-get-deployments.response.200.result.deployment_trigger.type`; string, required) — What caused the deployment.
      - one of `"github:push"`, `"ad_hoc"`, `"deploy_hook"` · example: `"ad_hoc"`
  - `env_vars` (`pages-deployment-get-deployments.response.200.result.env_vars`; map of one of, required, nullable) — Environment variables used for builds and Pages Functions.
  - `environment` (`pages-deployment-get-deployments.response.200.result.environment`; string, required) — Type of deploy.
    - one of `"preview"`, `"production"` · example: `"preview"`
  - `id` (`pages-deployment-get-deployments.response.200.result.id`; string, required) — Id of the deployment.
    - example: `"f64788e9-fccd-4d4a-a28a-cb84f88f6"`
  - `is_skipped` (`pages-deployment-get-deployments.response.200.result.is_skipped`; boolean, required) — Whether the deployment was skipped.
    - example: `true`
  - `latest_stage` (`pages-deployment-get-deployments.response.200.result.latest_stage`; object, required) — The status of the deployment.
    - `ended_on` (`pages-deployment-get-deployments.response.200.result.latest_stage.ended_on`; string, required, nullable) — When the stage ended.
      - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
    - `name` (`pages-deployment-get-deployments.response.200.result.latest_stage.name`; string, required) — The current build stage.
      - one of `"queued"`, `"initialize"`, `"clone_repo"`, `"build"`, `"deploy"` · example: `"deploy"`
    - `started_on` (`pages-deployment-get-deployments.response.200.result.latest_stage.started_on`; string, required, nullable) — When the stage started.
      - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
    - `status` (`pages-deployment-get-deployments.response.200.result.latest_stage.status`; string, required) — State of the current stage.
      - one of `"success"`, `"idle"`, `"active"`, `"failure"`, `"canceled"`, `"skipped"` · example: `"success"`
  - `modified_on` (`pages-deployment-get-deployments.response.200.result.modified_on`; string, required) — When the deployment was last modified.
    - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
  - `project_id` (`pages-deployment-get-deployments.response.200.result.project_id`; string, required) — Id of the project.
    - example: `"7b162ea7-7367-4d67-bcde-1160995d5"`
  - `project_name` (`pages-deployment-get-deployments.response.200.result.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
    - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
  - `short_id` (`pages-deployment-get-deployments.response.200.result.short_id`; string, required) — Short Id (8 character) of the deployment.
    - example: `"f64788e9"`
  - `source` (`pages-deployment-get-deployments.response.200.result.source`; object, required) — Configs for the project source control.
    - `config` (`pages-deployment-get-deployments.response.200.result.source.config`; object, required)
      - `deployments_enabled` (`pages-deployment-get-deployments.response.200.result.source.config.deployments_enabled`; boolean, required, deprecated) — Whether to enable automatic deployments when pushing to the source repository. When disabled, no deployments (production or preview) will be triggered automatically.
      - `owner` (`pages-deployment-get-deployments.response.200.result.source.config.owner`; string, required) — The owner of the repository.
        - example: `"my-org"`
      - `owner_id` (`pages-deployment-get-deployments.response.200.result.source.config.owner_id`; string, required) — The owner ID of the repository.
        - example: `"12345678"`
      - `path_excludes` (`pages-deployment-get-deployments.response.200.result.source.config.path_excludes`; array of string, required) — A list of paths that should be excluded from triggering a preview deployment. Wildcard syntax (`*`) is supported.
      - `path_includes` (`pages-deployment-get-deployments.response.200.result.source.config.path_includes`; array of string, required) — A list of paths that should be watched to trigger a preview deployment. Wildcard syntax (`*`) is supported.
      - `pr_comments_enabled` (`pages-deployment-get-deployments.response.200.result.source.config.pr_comments_enabled`; boolean, required) — Whether to enable PR comments.
      - `preview_branch_excludes` (`pages-deployment-get-deployments.response.200.result.source.config.preview_branch_excludes`; array of string, required) — A list of branches that should not trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
      - `preview_branch_includes` (`pages-deployment-get-deployments.response.200.result.source.config.preview_branch_includes`; array of string, required) — A list of branches that should trigger a preview deployment. Wildcard syntax (`*`) is supported. Must be used with `preview_deployment_setting` set to `custom`.
      - `preview_deployment_setting` (`pages-deployment-get-deployments.response.200.result.source.config.preview_deployment_setting`; string, required) — Controls whether commits to preview branches trigger a preview deployment.
        - one of `"all"`, `"none"`, `"custom"`
      - `production_branch` (`pages-deployment-get-deployments.response.200.result.source.config.production_branch`; string, required) — The production branch of the repository.
        - example: `"main"`
      - `production_deployments_enabled` (`pages-deployment-get-deployments.response.200.result.source.config.production_deployments_enabled`; boolean, required) — Whether to trigger a production deployment on commits to the production branch.
      - `repo_id` (`pages-deployment-get-deployments.response.200.result.source.config.repo_id`; string, required) — The ID of the repository.
        - example: `"12345678"`
      - `repo_name` (`pages-deployment-get-deployments.response.200.result.source.config.repo_name`; string, required) — The name of the repository.
        - example: `"my-repo"`
    - `type` (`pages-deployment-get-deployments.response.200.result.source.type`; string, required) — The source control management provider.
      - one of `"github"`, `"gitlab"` · example: `"github"`
  - `stages` (`pages-deployment-get-deployments.response.200.result.stages`; array of object, required) — List of past stages.
    - example: `[{"ended_on":"2021-06-03T15:39:03.134378Z","name":"queued","started_on":"2021-06-03T15:38:15.608194Z","status":"active"},{"ended_on":null,"name":"initialize","started_on":null,"status":"idle"},{"ended_on":null,"name":"clone_repo","started_on":null,"status":"idle"},{"ended_on":null,"name":"build","started_on":null,"status":"idle"},{"ended_on":null,"name":"deploy","started_on":null,"status":"idle"}]`
    - `ended_on` (`pages-deployment-get-deployments.response.200.result.stages.ended_on`; string, required, nullable) — When the stage ended.
      - format: `date-time` · example: `"2021-03-09T00:58:59.045655"`
    - `name` (`pages-deployment-get-deployments.response.200.result.stages.name`; string, required) — The current build stage.
      - one of `"queued"`, `"initialize"`, `"clone_repo"`, `"build"`, `"deploy"` · example: `"deploy"`
    - `started_on` (`pages-deployment-get-deployments.response.200.result.stages.started_on`; string, required, nullable) — When the stage started.
      - format: `date-time` · example: `"2021-03-09T00:55:03.923456Z"`
    - `status` (`pages-deployment-get-deployments.response.200.result.stages.status`; string, required) — State of the current stage.
      - one of `"success"`, `"idle"`, `"active"`, `"failure"`, `"canceled"`, `"skipped"` · example: `"success"`
  - `url` (`pages-deployment-get-deployments.response.200.result.url`; string, required) — The live URL to view this deployment.
    - example: `"https://f64788e9.ninjakittens.pages.dev"`
  - `skip_reason` (`pages-deployment-get-deployments.response.200.result.skip_reason`; string, optional, nullable) — Why the deployment was skipped.
    - one of `"commit_message"`, `"preview_deployments_disabled"`, `"production_deployments_disabled"`, `"path_config"`, `"branch_config"`, `"pages_to_workers_conversion"`, `"superseded_queued_build"` · example: `"commit_message"`
  - `uses_functions` (`pages-deployment-get-deployments.response.200.result.uses_functions`; boolean, optional, nullable) — Whether the deployment uses functions.
- `result_info` (`pages-deployment-get-deployments.response.200.result_info`; object, optional)
  - `count` (`pages-deployment-get-deployments.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`pages-deployment-get-deployments.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`pages-deployment-get-deployments.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`pages-deployment-get-deployments.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`pages-deployment-get-deployments.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Get deployments response failure.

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

- `errors` (`pages-deployment-get-deployments.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-deployment-get-deployments.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-deployment-get-deployments.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-deployment-get-deployments.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/deployments/methods/list/index.md
