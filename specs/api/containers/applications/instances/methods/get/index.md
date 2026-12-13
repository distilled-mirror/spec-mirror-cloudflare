---
title: "Get a container instance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a container instance

Path: API Reference › Containers › Applications › Instances

`GET /accounts/{account_id}/containers/applications/{application_id}/instances/{instance_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/applications/{application_id}/instances/{instance_id}`

Returns a container instance belonging to an application.

Accepted token permissions (at least one required): `Workers Containers Write`, `Workers Containers Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getContainerInstance.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `application_id` (`getContainerInstance.path.application_id`; string, required) — An Application ID represents an identifier of an application.
- `instance_id` (`getContainerInstance.path.instance_id`; string, required) — A container instance ID (64-character hex Durable Object actor ID).
  - maxLength: `64` · minLength: `64` · pattern: `^[a-f0-9]{64}$`

## Code samples

### cf CLI

```cf
cf containers applications instances get <instance-id> \
    --application-id <application-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/applications/$APPLICATION_ID/instances/$INSTANCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const instance = await client.containers.applications.instances.get(
  'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  { account_id: 'account-123', application_id: 'application_id' },
);

console.log(instance.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
instance = client.containers.applications.instances.get(
    instance_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    account_id="account-123",
    application_id="application_id",
)
print(instance.id)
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
  instance, err := client.Containers.Applications.Instances.Get(
    context.TODO(),
    "application_id",
    "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    containers.ApplicationInstanceGetParams{
      AccountID: cloudflare.F("account-123"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", instance.ID)
}

```

## Responses

### 200

Container instance details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "application_id": "string",
    "configuration": {
      "disk": 1,
      "memory": 1,
      "vcpu": 0
    },
    "id": "stringstringstringstringstringstringstringstringstringstringstri",
    "image": "string",
    "last_termination": {
      "exit_code": 0,
      "last_signal": {
        "requested_at": "2021-04-01T12:32:41.488Z",
        "signal": 1
      },
      "placement_id": "string",
      "requested_stop_reason": "string",
      "runtime_reason": "string",
      "shutdown_signal": 1,
      "shutdown_trigger": "string",
      "stopped_at": "2021-04-01T12:32:41.488Z"
    },
    "location": {
      "name": "string",
      "region": "WNAM"
    },
    "name": "string",
    "started_at": "2021-04-01T12:32:41.488Z",
    "status": {
      "exit_code": 0,
      "state": "provisioning",
      "updated_at": "2021-04-01T12:32:41.488Z"
    }
  }
}
```

- `errors` (`getContainerInstance.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getContainerInstance.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getContainerInstance.response.200.errors.message`; string, required)
  - `documentation_url` (`getContainerInstance.response.200.errors.documentation_url`; string, optional)
  - `source` (`getContainerInstance.response.200.errors.source`; object, optional)
    - `pointer` (`getContainerInstance.response.200.errors.source.pointer`; string, optional)
- `messages` (`getContainerInstance.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getContainerInstance.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getContainerInstance.response.200.messages.message`; string, required)
  - `documentation_url` (`getContainerInstance.response.200.messages.documentation_url`; string, optional)
  - `source` (`getContainerInstance.response.200.messages.source`; object, optional)
    - `pointer` (`getContainerInstance.response.200.messages.source.pointer`; string, optional)
- `success` (`getContainerInstance.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`getContainerInstance.response.200.result`; object, required) — A container instance belonging to an application.
  - `application_id` (`getContainerInstance.response.200.result.application_id`; string, required) — An Application ID represents an identifier of an application.
  - `id` (`getContainerInstance.response.200.result.id`; string, required) — A container instance ID (64-character hex Durable Object actor ID).
    - maxLength: `64` · minLength: `64` · pattern: `^[a-f0-9]{64}$`
  - `image` (`getContainerInstance.response.200.result.image`; string, required) — The image for the current container placement, or the image currently configured for the application when the instance lacks a placement.
  - `status` (`getContainerInstance.response.200.result.status`; object, required) — The latest known status of a container instance.
    - `state` (`getContainerInstance.response.200.result.status.state`; string, required) — The current lifecycle state of a container instance.
      - one of `"provisioning"`, `"running"`, `"failed"`, `"stopping"`, `"stopped"`, `"unhealthy"`, `"inactive"`, `"unknown"`
    - `updated_at` (`getContainerInstance.response.200.result.status.updated_at`; string, required) — UTC timestamp string in ISO 8601 format.
      - example: `"2021-04-01T12:32:41.488Z"`
    - `exit_code` (`getContainerInstance.response.200.result.status.exit_code`; integer, optional) — The process exit code, when the runtime reports one.
  - `configuration` (`getContainerInstance.response.200.result.configuration`; object, optional) — The resources allocated to the container instance.
    - `disk` (`getContainerInstance.response.200.result.configuration.disk`; integer, required) — Disk allocated to the container instance, in decimal MB.
      - minimum: `1`
    - `memory` (`getContainerInstance.response.200.result.configuration.memory`; integer, required) — Memory allocated to the container instance, in MiB.
      - minimum: `1`
    - `vcpu` (`getContainerInstance.response.200.result.configuration.vcpu`; number, required) — Number of virtual CPUs allocated to the container instance.
      - minimum: `0`
  - `last_termination` (`getContainerInstance.response.200.result.last_termination`; object, optional) — The most recent retained termination of this logical instance, independent of its current state. Shutdown attribution varies by runtime and may be unavailable.
    - `placement_id` (`getContainerInstance.response.200.result.last_termination.placement_id`; string, required)
    - `stopped_at` (`getContainerInstance.response.200.result.last_termination.stopped_at`; string, required) — UTC timestamp string in ISO 8601 format.
      - example: `"2021-04-01T12:32:41.488Z"`
    - `exit_code` (`getContainerInstance.response.200.result.last_termination.exit_code`; integer, optional) — The reported process exit code. Omitted when unknown.
    - `last_signal` (`getContainerInstance.response.200.result.last_termination.last_signal`; object, optional) — The last successful caller signal request. This does not establish that the signal caused termination.
      - `requested_at` (`getContainerInstance.response.200.result.last_termination.last_signal.requested_at`; string, required) — UTC timestamp string in ISO 8601 format.
        - example: `"2021-04-01T12:32:41.488Z"`
      - `signal` (`getContainerInstance.response.200.result.last_termination.last_signal.signal`; integer, required)
        - maximum: `64` · minimum: `1`
    - `requested_stop_reason` (`getContainerInstance.response.200.result.last_termination.requested_stop_reason`; string, optional) — The runtime stop reason requested by the host, before compatibility mapping.
    - `runtime_reason` (`getContainerInstance.response.200.result.last_termination.runtime_reason`; string, optional) — The runtime's reported stop reason, when available.
    - `shutdown_signal` (`getContainerInstance.response.200.result.last_termination.shutdown_signal`; integer, optional) — The signal received by the launcher when shutdown_trigger is launcher_signal.
      - maximum: `64` · minimum: `1`
    - `shutdown_trigger` (`getContainerInstance.response.200.result.last_termination.shutdown_trigger`; string, optional) — The observed request that initiated runtime shutdown, when known.
  - `location` (`getContainerInstance.response.200.result.location`; object, optional) — The location of the instance's current container placement.
    - `name` (`getContainerInstance.response.200.result.location.name`; string, required) — Unique location code used to identify locations on a logical level.
    - `region` (`getContainerInstance.response.200.result.location.region`; string, required) — Represents a group of datacenters. Choose one of "AFR", "APAC", "EEUR", "ENAM", "WNAM", "ME", "OC", "SAM", or "WEUR".
      - example: `"WNAM"`
  - `name` (`getContainerInstance.response.200.result.name`; string, optional) — The customer-provided instance name, when available. Its UTF-8 encoding uses at most 1,024 bytes.
  - `started_at` (`getContainerInstance.response.200.result.started_at`; string, optional) — The time at which the current container placement started, when one exists.
    - example: `"2021-04-01T12:32:41.488Z"`

### 400

Container instance APIs are not enabled for this application or the request was invalid.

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

- `errors` (`getContainerInstance.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getContainerInstance.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`getContainerInstance.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`getContainerInstance.response.400.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`getContainerInstance.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getContainerInstance.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`getContainerInstance.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`getContainerInstance.response.401.success`; boolean, required) — Whether the API call was successful.

### 404

Container instance not found.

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

- `errors` (`getContainerInstance.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getContainerInstance.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`getContainerInstance.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`getContainerInstance.response.404.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`getContainerInstance.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getContainerInstance.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`getContainerInstance.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`getContainerInstance.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/applications/instances/methods/get/index.md
