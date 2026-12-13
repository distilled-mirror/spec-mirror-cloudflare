---
title: "Modify an application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Modify an application

Path: API Reference › Containers › Applications

`PATCH /accounts/{account_id}/containers/applications/{application_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/applications/{application_id}`

Modifies a single application by id. Durable Object-managed application settings are
published to runtime metadata without creating deployments or rollouts. Top-level
`observability` for these applications supports only `logs.enabled`.
The supported fields depend on the existing
application's scheduling policy. For scheduler-backed applications, changes that
replace instance deployment configuration, including the image, require a rollout.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`modifyApplication.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `application_id` (`modifyApplication.path.application_id`; string, required) — An Application ID represents an identifier of an application.

## Request body

_Required._

- `configuration` (`modifyApplication.configuration`; object, optional) — Application configuration fields you can change without creating a rollout.
  - `authorized_keys` (`modifyApplication.configuration.authorized_keys`; array of object, optional)
    - `public_key` (`modifyApplication.configuration.authorized_keys.public_key`; string, required) — An SSH public key.
    - `name` (`modifyApplication.configuration.authorized_keys.name`; string, optional) — Optional human readable name for this key.
  - `wrangler_ssh` (`modifyApplication.configuration.wrangler_ssh`; object, optional) — Configuration properties for connecting with SSH to a container using Wrangler.
    - `enabled` (`modifyApplication.configuration.wrangler_ssh.enabled`; boolean, optional)
      - default: `true`
    - `port` (`modifyApplication.configuration.wrangler_ssh.port`; integer, optional)
      - maximum: `65535` · minimum: `1` · default: `22`
- `constraints` (`modifyApplication.constraints`; object, optional)
  - `jurisdiction` (`modifyApplication.constraints.jurisdiction`; string, optional) — Restricts placement to datacenters in the selected jurisdiction. Choose "eu", "fedramp", or "us". When combined with regions, EU supports EEUR and WEUR while FedRAMP and US support ENAM and WNAM.
  - `regions` (`modifyApplication.constraints.regions`; array of string, optional)
- `max_instances` (`modifyApplication.max_instances`; integer, optional) — Maximum number of instances that an autoscaling application can run.
  - minimum: `0`
- `observability` (`modifyApplication.observability`; object, optional) — Top-level application observability settings. Scheduler-backed applications hot-reload these settings across existing instances. An existing Durable Object-managed application accepts only `logs.enabled` and publishes these settings to runtime metadata without creating deployments or rollouts.
  - `logs` (`modifyApplication.observability.logs`; object, optional) — Observability logging settings.
    - `enabled` (`modifyApplication.observability.logs.enabled`; boolean, optional)
      - default: `false`
- `rollout_active_grace_period` (`modifyApplication.rollout_active_grace_period`; integer, optional) — Grace period for active instances to stay alive before becoming eligible for shutdown signal due to a rollout, in seconds. Defaults to 0.
  - maximum: `604800` · minimum: `0` · default: `0`

## Example request

```json
{
  "configuration": {
    "authorized_keys": [
      {
        "name": "string",
        "public_key": "string"
      }
    ],
    "wrangler_ssh": {
      "enabled": true,
      "port": 22
    }
  },
  "constraints": {
    "jurisdiction": "string",
    "regions": [
      "WNAM"
    ]
  },
  "max_instances": 0,
  "observability": {
    "logs": {
      "enabled": false
    }
  },
  "rollout_active_grace_period": 0
}
```

## Code samples

### cf CLI

```cf
cf containers applications edit <application-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/applications/$APPLICATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.containers.applications.edit('application_id', {
  account_id: 'account-123',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.containers.applications.edit(
    application_id="application_id",
    account_id="account-123",
)
print(response)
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
  response, err := client.Containers.Applications.Edit(
    context.TODO(),
    "application_id",
    containers.ApplicationEditParams{
      AccountID: cloudflare.F("account-123"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Modify application response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "string",
    "active_rollout_id": "string",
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
    "constraints": {
      "jurisdiction": "string",
      "regions": [
        "WNAM"
      ]
    },
    "created_at": "2021-04-01T12:32:41.488Z",
    "durable_objects": {
      "namespace_id": "14758f1afd44c09b7992073ccf00b43d"
    },
    "health": {
      "errors": [
        {
          "event": {
            "details": {},
            "id": "string",
            "message": "string",
            "name": "SchedulerPlaced",
            "statusChange": {},
            "time": "2021-04-01T12:32:41.488Z",
            "type": "Info"
          },
          "instance_id": "string"
        }
      ],
      "instances": {
        "active": 0,
        "assigned": 0
      },
      "summary": "healthy"
    },
    "id": "string",
    "instances": 0,
    "max_instances": 0,
    "name": "string",
    "observability": {
      "logs": {
        "enabled": false
      }
    },
    "rollout_active_grace_period": 0,
    "scheduling_policy": "default",
    "updated_at": "2021-04-01T12:32:41.488Z",
    "version": 0
  }
}
```

- `errors` (`modifyApplication.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`modifyApplication.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`modifyApplication.response.200.errors.message`; string, required)
  - `documentation_url` (`modifyApplication.response.200.errors.documentation_url`; string, optional)
  - `source` (`modifyApplication.response.200.errors.source`; object, optional)
    - `pointer` (`modifyApplication.response.200.errors.source.pointer`; string, optional)
- `messages` (`modifyApplication.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`modifyApplication.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`modifyApplication.response.200.messages.message`; string, required)
  - `documentation_url` (`modifyApplication.response.200.messages.documentation_url`; string, optional)
  - `source` (`modifyApplication.response.200.messages.source`; object, optional)
    - `pointer` (`modifyApplication.response.200.messages.source.pointer`; string, optional)
- `success` (`modifyApplication.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`modifyApplication.response.200.result`; cc\_ContainersApplicationResponse, required) — The public Containers API returns an application.
  - every option has:
    - `account_id` (`<option>.account_id`; string, required) — A unique identifier for the user's account.
    - `created_at` (`<option>.created_at`; string, required) — UTC timestamp string in ISO 8601 format.
      - example: `"2021-04-01T12:32:41.488Z"`
    - `id` (`<option>.id`; string, required) — An Application ID represents an identifier of an application.
    - `name` (`<option>.name`; string, required) — The application name.
    - `updated_at` (`<option>.updated_at`; string, required) — UTC timestamp string in ISO 8601 format.
      - example: `"2021-04-01T12:32:41.488Z"`
    - `active_rollout_id` (`<option>.active_rollout_id`; string, optional) — An identifier for a specific rollout within an application.
  - one of the following, each adding:
    - `cc_ScheduledApplication`
      - `configuration` (`cc_ScheduledApplication.configuration`; object, required) — User-specified container configuration.
        - `image` (`cc_ScheduledApplication.configuration.image`; string, required) — Image url.
        - `authorized_keys` (`cc_ScheduledApplication.configuration.authorized_keys`; array of object, optional)
          - `public_key` (`cc_ScheduledApplication.configuration.authorized_keys.public_key`; string, required) — An SSH public key.
          - `name` (`cc_ScheduledApplication.configuration.authorized_keys.name`; string, optional) — Optional human readable name for this key.
        - `command` (`cc_ScheduledApplication.configuration.command`; array of string, optional) — The command that runs when the container starts, passed to the entrypoint. You can override this at run-time. If you override only the command, it gets passed to the default entrypoint specified in the image.
          - example: `["myapp","--default-option"]`
        - `entrypoint` (`cc_ScheduledApplication.configuration.entrypoint`; array of string, optional) — The entry point for the container, specifying the executable to run when the container starts. You can override this at run-time. If you do, the default command from the image is ignored. Specify both entrypoint and command at run-time to completely replace the image defaults.
          - example: `["/bin/bash"]`
        - `environment_variables` (`cc_ScheduledApplication.configuration.environment_variables`; array of object, optional) — Container environment variables.
          - `name` (`cc_ScheduledApplication.configuration.environment_variables.name`; string, required) — An environment variable name.
          - `value` (`cc_ScheduledApplication.configuration.environment_variables.value`; string, required) — An environment variable value.
        - `instance_type` (`cc_ScheduledApplication.configuration.instance_type`; cc\_InstanceType, optional) — The instance type configures vCPU, memory, and disk. - "lite": 1/16 vCPU, 256 MiB memory, 2 GB disk - "basic": 1/4 vCPU, 1 GiB memory, 4 GB disk - "standard-1": 1/2 vCPU, 4 GiB memory, 8 GB disk - "standard-2": 1 vCPU, 6 GiB memory, 12 GB disk - "standard-3": 2 vCPU, 8 GiB memory, 16 GB disk - "standard-4": 4 vCPU, 12 GiB memory, 20 GB disk
          - default: `"lite"` · example: `"lite"`
          - any of the following:
            - `string`: one of `"lite"`, `"basic"`, `"standard-1"`, `"standard-2"`, `"standard-3"`, `"standard-4"`
        - `observability` (`cc_ScheduledApplication.configuration.observability`; object, optional) — Settings for deployment observability such as logging.
          - `logs` (`cc_ScheduledApplication.configuration.observability.logs`; object, optional) — Observability logging settings.
            - `enabled` (`cc_ScheduledApplication.configuration.observability.logs.enabled`; boolean, optional)
              - default: `false`
      - `instances` (`cc_ScheduledApplication.instances`; integer, required) — Number of deployments to create.
      - `scheduling_policy` (`cc_ScheduledApplication.scheduling_policy`; string, required) — Selects a scheduler-backed application. Use `default` when the Containers scheduler should maintain the requested number of instances and manage deployment configuration, placement, scaling, versions, and rollouts.
        - one of `"default"`
      - `version` (`cc_ScheduledApplication.version`; integer, required)
      - `constraints` (`cc_ScheduledApplication.constraints`; object, optional)
        - `jurisdiction` (`cc_ScheduledApplication.constraints.jurisdiction`; string, optional) — Restricts placement to datacenters in the selected jurisdiction. Choose "eu", "fedramp", or "us". When combined with regions, EU supports EEUR and WEUR while FedRAMP and US support ENAM and WNAM.
        - `regions` (`cc_ScheduledApplication.constraints.regions`; array of string, optional)
      - `durable_objects` (`cc_ScheduledApplication.durable_objects`; cc\_ApplicationDurableObjectsConfiguration, optional) — Durable object configuration stored on and returned from a Cloudchamber application.
        - one of the following: `cc_DurableObjectsConfigurationNamespaceId`
      - `health` (`cc_ScheduledApplication.health`; object, optional)
        - `errors` (`cc_ScheduledApplication.health.errors`; array of object, required)
          - `event` (`cc_ScheduledApplication.health.errors.event`; object, required) — An event within a Placement.
            - `details` (`cc_ScheduledApplication.health.errors.event.details`; object, required)
            - `id` (`cc_ScheduledApplication.health.errors.event.id`; string, required)
            - `message` (`cc_ScheduledApplication.health.errors.event.message`; string, required)
            - `name` (`cc_ScheduledApplication.health.errors.event.name`; string, required) — Name of the event that describes the kind event that happened. - SchedulerPlaced: It's the first event that creates a container placement. It happens when the Containers runtime was able to retrieve deployment resources and start verifying everything is correct. - NetworkingIPAssigned: It's sent when the Containers runtime maps the IP to the container. - VMStarted: It's sent when the Containers runtime starts the VM. The container might remain unhealthy at this point. - ImagePulled: It's sent when the Containers runtime pulls the image successfully. - ImagePullError: It's sent when the Containers runtime is having issues pulling the image. The message and details have more information on what happened for debugging. - VMFailedToStart: It's sent when the Containers runtime was unable to boot the VM. - VMStopping: It's sent when the scheduler is stopping the VM. - VMStopped: It's sent when the VM finally exits. - VMFailed: It's sent when the scheduling of the VM failed in the current location. - RuntimeStartFailed: It's sent when the runtime hits an internal error. - SSHStarted: It's sent when the container gains network connectivity and opens the SSH port. Containers only send this event when SSH keys exist. - CheckUpdate: Sent when the status of a health or readiness check changes. This may also affect the health status of the placement. - DurableObjectConnected: Sent when a durable object instance connects and gains control of the deployment. This event is only sent for durable object deployments. It is sent after VMStarted. - ContainerStarted: It's sent when the container starts running.
              - one of `"SchedulerPlaced"`, `"NetworkingIPAssigned"`, `"VMStarted"`, `"ImagePulled"`, `"ImagePullError"`, `"VMFailedToStart"`, `"NetworkingIPAssignmentFailed"`, `"VMRunning"`, `"VMStopping"`, `"VMStopped"`, `"VMFailed"`, `"RuntimeStartFailed"`, `"SSHStarted"`, `"ServiceHealthUpdates"`, `"CheckUpdate"`, `"DurableObjectConnected"`, `"ContainerStarted"`
            - `statusChange` (`cc_ScheduledApplication.health.errors.event.statusChange`; object, required)
            - `time` (`cc_ScheduledApplication.health.errors.event.time`; string, required) — UTC timestamp string in ISO 8601 format.
              - example: `"2021-04-01T12:32:41.488Z"`
            - `type` (`cc_ScheduledApplication.health.errors.event.type`; string, required)
              - one of `"Info"`, `"Error"`, `"Warn"`, `"UserError"`, `"SystemError"`
          - `instance_id` (`cc_ScheduledApplication.health.errors.instance_id`; string, required) — An instance ID represents an identifier of an instance configuration that maintains an underlying placement.
        - `instances` (`cc_ScheduledApplication.health.instances`; object, required) — Shows a count of application instance states.
          - `active` (`cc_ScheduledApplication.health.instances.active`; integer, required) — Number of instances whose runtime reports the container as running (container_status = "running"). This is a subset of the placements that remain up: an instance that is already bound to a Durable Object and serving traffic is counted under "assigned" until its container_status catches up to "running", so container_status can briefly lag Durable Object attachment under churn. To estimate running, Durable-Object-bound instances, sum "active" + "assigned" rather than reading "active" alone.
          - `assigned` (`cc_ScheduledApplication.health.instances.assigned`; integer, required) — Number of instances bound to a Durable Object with a running placement whose container_status remains behind "running". These count as live, serving instances; "active" + "assigned" approximates the running, Durable-Object-bound count.
        - `summary` (`cc_ScheduledApplication.health.summary`; string, optional) — High-level health assessment. Only populated for "new_instances" strategy. Based on a sample of target-version instances rather than a full count. - "pending": Zero target-version instances exist yet. - "healthy": Every sampled target-version instance reports running or active. - "degraded": Some sampled instances remain starting or scheduling. - "unhealthy": One or more sampled instances have failed.
          - one of `"healthy"`, `"degraded"`, `"unhealthy"`, `"pending"`
      - `max_instances` (`cc_ScheduledApplication.max_instances`; integer, optional) — Maximum number of instances the application allows. This is relevant for applications that auto-scale.
      - `observability` (`cc_ScheduledApplication.observability`; object, optional) — Top-level observability settings for the application. This field is mutually exclusive with configuration.observability.
        - `logs` (`cc_ScheduledApplication.observability.logs`; object, optional) — Observability logging settings.
          - `enabled` (`cc_ScheduledApplication.observability.logs.enabled`; boolean, optional)
            - default: `false`
      - `rollout_active_grace_period` (`cc_ScheduledApplication.rollout_active_grace_period`; integer, optional) — Grace period for active instances to stay alive before becoming eligible for shutdown signal due to a rollout, in seconds. Defaults to 0.
        - maximum: `604800` · minimum: `0` · default: `0`
    - `cc_DurableObjectApplication`
      - `durable_objects` (`cc_DurableObjectApplication.durable_objects`; object, required) — Durable object configuration using a namespace ID.
        - `namespace_id` (`cc_DurableObjectApplication.durable_objects.namespace_id`; string, required) — The namespace ID of the durable object namespace to use for this application.
          - example: `"14758f1afd44c09b7992073ccf00b43d"`
      - `scheduling_policy` (`cc_DurableObjectApplication.scheduling_policy`; string, required) — Selects a Durable Object-managed application. Each Durable Object creates and manages the lifecycle of its container instance. Configure application-wide observability settings here. Deployment configuration, scaling, placement constraints, versions, and rollouts do not apply.
        - one of `"durable_object"`
      - `configuration` (`cc_DurableObjectApplication.configuration`; object, optional) — Application-wide settings for a Durable Object-managed application.
        - `authorized_keys` (`cc_DurableObjectApplication.configuration.authorized_keys`; array of object, optional)
          - `public_key` (`cc_DurableObjectApplication.configuration.authorized_keys.public_key`; string, required) — An SSH public key.
          - `name` (`cc_DurableObjectApplication.configuration.authorized_keys.name`; string, optional) — Optional human readable name for this key.
        - `command` (`cc_DurableObjectApplication.configuration.command`; array of string, optional) — The command that runs when the container starts, passed to the entrypoint. You can override this at run-time. If you override only the command, it gets passed to the default entrypoint specified in the image.
          - example: `["myapp","--default-option"]`
        - `disk` (`cc_DurableObjectApplication.configuration.disk`; object, optional) — Default disk allocation. Cannot be combined with instance_type.
          - `size_mb` (`cc_DurableObjectApplication.configuration.disk.size_mb`; integer, required)
            - minimum: `2000`
        - `entrypoint` (`cc_DurableObjectApplication.configuration.entrypoint`; array of string, optional) — The entry point for the container, specifying the executable to run when the container starts. You can override this at run-time. If you do, the default command from the image is ignored. Specify both entrypoint and command at run-time to completely replace the image defaults.
          - example: `["/bin/bash"]`
        - `environment_variables` (`cc_DurableObjectApplication.configuration.environment_variables`; array of object, optional) — Container environment variables. Start options override matching application variable names.
          - `name` (`cc_DurableObjectApplication.configuration.environment_variables.name`; string, required) — An environment variable name.
          - `value` (`cc_DurableObjectApplication.configuration.environment_variables.value`; string, required) — An environment variable value.
        - `image` (`cc_DurableObjectApplication.configuration.image`; string, optional) — Default image for a container started without an explicit image or guest snapshot.
        - `instance_type` (`cc_DurableObjectApplication.configuration.instance_type`; any of, optional) — Default resource allocation for a container started without an explicit instance.
          - default: `"lite"` · example: `"lite"`
          - any of the following:
            - `string`: one of `"lite"`, `"basic"`, `"standard-1"`, `"standard-2"`, `"standard-3"`, `"standard-4"`
        - `memory_mib` (`cc_DurableObjectApplication.configuration.memory_mib`; integer, optional) — Default memory allocation, in MiB. Cannot be combined with instance_type.
          - minimum: `256`
        - `vcpu` (`cc_DurableObjectApplication.configuration.vcpu`; number, optional) — Default vCPU allocation. Cannot be combined with instance_type.
          - format: `float` · minimum: `0.0625`
        - `wrangler_ssh` (`cc_DurableObjectApplication.configuration.wrangler_ssh`; object, optional) — Configuration properties for connecting with SSH to a container using Wrangler.
          - `enabled` (`cc_DurableObjectApplication.configuration.wrangler_ssh.enabled`; boolean, optional)
            - default: `true`
          - `port` (`cc_DurableObjectApplication.configuration.wrangler_ssh.port`; integer, optional)
            - maximum: `65535` · minimum: `1` · default: `22`
      - `constraints` (`cc_DurableObjectApplication.constraints`; object, optional) — The jurisdiction of a Durable Object-managed application's primary control-plane object. Set this when creating the application; it cannot be changed afterwards. Other placement constraints are not supported by this scheduling policy.
        - `jurisdiction` (`cc_DurableObjectApplication.constraints.jurisdiction`; string, required)
          - one of `"eu"`, `"fedramp"`, `"us"`
      - `health` (`cc_DurableObjectApplication.health`; object, optional) — Aggregate current activity for the latest observed placement of each instance. Runtime snapshots feed periodic background sweeps. Counts refresh after each complete sweep. Instance listings retain their separate three-month history for failure discovery.
        - `instances` (`cc_DurableObjectApplication.health.instances`; object, required) — Counts of observed non-terminal instances.
          - `active` (`cc_DurableObjectApplication.health.instances.active`; integer, required) — Number of instances whose runtime reports running or stopping.
            - minimum: `0`
          - `starting` (`cc_DurableObjectApplication.health.instances.starting`; integer, required) — Number of instances whose runtime reports starting.
            - minimum: `0`
        - `summary` (`cc_DurableObjectApplication.health.summary`; string, optional) — Present as pending until the first activity sweep completes; omitted afterward.
          - one of `"pending"`
      - `observability` (`cc_DurableObjectApplication.observability`; object, optional) — Application-wide logging settings for a Durable Object-managed application. The application publishes these settings to its runtime metadata. Updating them does not create a deployment or rollout.
        - `logs` (`cc_DurableObjectApplication.observability.logs`; object, optional) — Application-wide logging settings.
          - `enabled` (`cc_DurableObjectApplication.observability.logs.enabled`; boolean, optional)
            - default: `false`
      - `version` (`cc_DurableObjectApplication.version`; integer, optional) — The latest application configuration version.

### 400

Could not modify the application because of input/limits reasons, more details in the error code.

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

- `errors` (`modifyApplication.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`modifyApplication.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`modifyApplication.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`modifyApplication.response.400.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`modifyApplication.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`modifyApplication.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`modifyApplication.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`modifyApplication.response.401.success`; boolean, required) — Whether the API call was successful.

### 403

The account is deactivated.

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

- `errors` (`modifyApplication.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`modifyApplication.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`modifyApplication.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`modifyApplication.response.403.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`modifyApplication.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`modifyApplication.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`modifyApplication.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`modifyApplication.response.404.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`modifyApplication.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`modifyApplication.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`modifyApplication.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`modifyApplication.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/applications/methods/edit/index.md
