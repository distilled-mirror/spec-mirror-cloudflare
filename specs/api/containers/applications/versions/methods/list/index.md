---
title: "List all application versions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all application versions

Path: API Reference › Containers › Applications › Versions

`GET /accounts/{account_id}/containers/applications/{application_id}/versions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/applications/{application_id}/versions`

Returns configuration history for applications with `scheduling_policy: "default"`
and for Durable Object applications with versioning enabled.

Accepted token permissions (at least one required): `Workers Containers Write`, `Workers Containers Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listApplicationVersions.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `application_id` (`listApplicationVersions.path.application_id`; string, required) — An Application ID represents an identifier of an application.

## Code samples

### cf CLI

```cf
cf containers applications versions list \
    --application-id <application-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/applications/$APPLICATION_ID/versions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const versionListResponse of client.containers.applications.versions.list(
  'application_id',
  { account_id: 'account-123' },
)) {
  console.log(versionListResponse.configuration);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.containers.applications.versions.list(
    application_id="application_id",
    account_id="account-123",
)
page = page.result[0]
print(page.configuration)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/containers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Containers.Applications.Versions.List(
    context.TODO(),
    "application_id",
    containers.ApplicationVersionListParams{
      AccountID: cloudflare.F("account-123"),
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

List application versions.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "configuration": {
        "authorized_keys": [
          {
            "name": "string",
            "public_key": "string"
          }
        ],
        "command": [
          "myapp",
          "--default-option"
        ],
        "entrypoint": [
          "/bin/bash"
        ],
        "environment_variables": [
          {
            "name": "string",
            "value": "string"
          }
        ],
        "image": "string",
        "instance_type": "lite",
        "observability": {
          "logs": {
            "enabled": false
          }
        }
      },
      "percentage": 0,
      "version": 0
    }
  ]
}
```

- `errors` (`listApplicationVersions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`listApplicationVersions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`listApplicationVersions.response.200.errors.message`; string, required)
  - `documentation_url` (`listApplicationVersions.response.200.errors.documentation_url`; string, optional)
  - `source` (`listApplicationVersions.response.200.errors.source`; object, optional)
    - `pointer` (`listApplicationVersions.response.200.errors.source.pointer`; string, optional)
- `messages` (`listApplicationVersions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`listApplicationVersions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`listApplicationVersions.response.200.messages.message`; string, required)
  - `documentation_url` (`listApplicationVersions.response.200.messages.documentation_url`; string, optional)
  - `source` (`listApplicationVersions.response.200.messages.source`; object, optional)
    - `pointer` (`listApplicationVersions.response.200.messages.source.pointer`; string, optional)
- `success` (`listApplicationVersions.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`listApplicationVersions.response.200.result`; array of object, required)
  - `configuration` (`listApplicationVersions.response.200.result.configuration`; object, required) — User-specified container configuration changes.
    - `authorized_keys` (`listApplicationVersions.response.200.result.configuration.authorized_keys`; array of object, optional)
      - `public_key` (`listApplicationVersions.response.200.result.configuration.authorized_keys.public_key`; string, required) — An SSH public key.
      - `name` (`listApplicationVersions.response.200.result.configuration.authorized_keys.name`; string, optional) — Optional human readable name for this key.
    - `command` (`listApplicationVersions.response.200.result.configuration.command`; array of string, optional) — The command that runs when the container starts, passed to the entrypoint. You can override this at run-time. If you override only the command, it gets passed to the default entrypoint specified in the image.
      - example: `["myapp","--default-option"]`
    - `entrypoint` (`listApplicationVersions.response.200.result.configuration.entrypoint`; array of string, optional) — The entry point for the container, specifying the executable to run when the container starts. You can override this at run-time. If you do, the default command from the image is ignored. Specify both entrypoint and command at run-time to completely replace the image defaults.
      - example: `["/bin/bash"]`
    - `environment_variables` (`listApplicationVersions.response.200.result.configuration.environment_variables`; array of object, optional) — Container environment variables.
      - `name` (`listApplicationVersions.response.200.result.configuration.environment_variables.name`; string, required) — An environment variable name.
      - `value` (`listApplicationVersions.response.200.result.configuration.environment_variables.value`; string, required) — An environment variable value.
    - `image` (`listApplicationVersions.response.200.result.configuration.image`; string, optional) — Image url.
    - `instance_type` (`listApplicationVersions.response.200.result.configuration.instance_type`; cc\_InstanceType, optional) — The instance type configures vCPU, memory, and disk. - "lite": 1/16 vCPU, 256 MiB memory, 2 GB disk - "basic": 1/4 vCPU, 1 GiB memory, 4 GB disk - "standard-1": 1/2 vCPU, 4 GiB memory, 8 GB disk - "standard-2": 1 vCPU, 6 GiB memory, 12 GB disk - "standard-3": 2 vCPU, 8 GiB memory, 16 GB disk - "standard-4": 4 vCPU, 12 GiB memory, 20 GB disk
      - default: `"lite"` · example: `"lite"`
      - any of the following:
        - `string`: one of `"lite"`, `"basic"`, `"standard-1"`, `"standard-2"`, `"standard-3"`, `"standard-4"`
    - `observability` (`listApplicationVersions.response.200.result.configuration.observability`; object, optional) — Settings for deployment observability such as logging.
      - `logs` (`listApplicationVersions.response.200.result.configuration.observability.logs`; object, optional) — Observability logging settings.
        - `enabled` (`listApplicationVersions.response.200.result.configuration.observability.logs.enabled`; boolean, optional)
          - default: `false`
  - `percentage` (`listApplicationVersions.response.200.result.percentage`; integer, required)
  - `version` (`listApplicationVersions.response.200.result.version`; integer, required)

### 401

Unauthorized.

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
  "success": true
}
```

- `errors` (`listApplicationVersions.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listApplicationVersions.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`listApplicationVersions.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`listApplicationVersions.response.401.success`; boolean, required) — Whether the API call was successful.

### 404

Response body when an Application is not found.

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
  "success": true
}
```

- `errors` (`listApplicationVersions.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listApplicationVersions.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`listApplicationVersions.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`listApplicationVersions.response.404.success`; boolean, required) — Whether the API call was successful.

### 500

An internal error has occurred.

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
  "success": true
}
```

- `errors` (`listApplicationVersions.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listApplicationVersions.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`listApplicationVersions.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`listApplicationVersions.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/applications/versions/methods/list/index.md
