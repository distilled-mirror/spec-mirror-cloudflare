---
title: "Create a new rollout for an application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new rollout for an application

Path: API Reference › Containers › Applications › Rollouts

`POST /accounts/{account_id}/containers/applications/{application_id}/rollouts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/applications/{application_id}/rollouts`

Creates a rollout to update the application's configuration across instances
with minimal downtime. Rollouts apply only to scheduler-backed applications
with `scheduling_policy: "default"`. Versions and rollouts do not apply to
applications with `scheduling_policy: "durable_object"`.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createApplicationRollout.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `application_id` (`createApplicationRollout.path.application_id`; string, required) — An Application ID represents an identifier of an application.

## Request body

_Required._

- `description` (`createApplicationRollout.description`; string, required) — Description of the rollout process.
- `strategy` (`createApplicationRollout.strategy`; string, required) — Strategy used for the rollout. - "rolling": Step-based rollout with health gates. Actively replaces instances to reach each step's target percentage. - "new_instances": Percentage control over version distribution. Version sync actively replaces instances to match the configured percentage. The "full_auto" kind advances through fixed percentage targets after target-version health is observed.
  - one of `"rolling"`, `"new_instances"`
- `target_configuration` (`createApplicationRollout.target_configuration`; object, required) — User-specified container configuration changes.
  - `authorized_keys` (`createApplicationRollout.target_configuration.authorized_keys`; array of object, optional)
    - `public_key` (`createApplicationRollout.target_configuration.authorized_keys.public_key`; string, required) — An SSH public key.
    - `name` (`createApplicationRollout.target_configuration.authorized_keys.name`; string, optional) — Optional human readable name for this key.
  - `command` (`createApplicationRollout.target_configuration.command`; array of string, optional) — The command that runs when the container starts, passed to the entrypoint. You can override this at run-time. If you override only the command, it gets passed to the default entrypoint specified in the image.
    - example: `["myapp","--default-option"]`
  - `entrypoint` (`createApplicationRollout.target_configuration.entrypoint`; array of string, optional) — The entry point for the container, specifying the executable to run when the container starts. You can override this at run-time. If you do, the default command from the image is ignored. Specify both entrypoint and command at run-time to completely replace the image defaults.
    - example: `["/bin/bash"]`
  - `environment_variables` (`createApplicationRollout.target_configuration.environment_variables`; array of object, optional) — Container environment variables.
    - `name` (`createApplicationRollout.target_configuration.environment_variables.name`; string, required) — An environment variable name.
    - `value` (`createApplicationRollout.target_configuration.environment_variables.value`; string, required) — An environment variable value.
  - `image` (`createApplicationRollout.target_configuration.image`; string, optional) — Image url.
  - `instance_type` (`createApplicationRollout.target_configuration.instance_type`; cc\_InstanceType, optional) — The instance type configures vCPU, memory, and disk. - "lite": 1/16 vCPU, 256 MiB memory, 2 GB disk - "basic": 1/4 vCPU, 1 GiB memory, 4 GB disk - "standard-1": 1/2 vCPU, 4 GiB memory, 8 GB disk - "standard-2": 1 vCPU, 6 GiB memory, 12 GB disk - "standard-3": 2 vCPU, 8 GiB memory, 16 GB disk - "standard-4": 4 vCPU, 12 GiB memory, 20 GB disk
    - default: `"lite"` · example: `"lite"`
    - any of the following:
      - `string`: one of `"lite"`, `"basic"`, `"standard-1"`, `"standard-2"`, `"standard-3"`, `"standard-4"`
  - `observability` (`createApplicationRollout.target_configuration.observability`; object, optional) — Settings for deployment observability such as logging.
    - `logs` (`createApplicationRollout.target_configuration.observability.logs`; object, optional) — Observability logging settings.
      - `enabled` (`createApplicationRollout.target_configuration.observability.logs.enabled`; boolean, optional)
        - default: `false`
- `kind` (`createApplicationRollout.kind`; string, optional) — Kind of the rollout process. Defaults to "full_auto". - "full_auto": For rolling rollouts, starts progressing steps upon rollout creation. For new_instances rollouts, advances percentage targets automatically after target-version health is observed. - "full_manual": Requires manually progressing each step in the rollout using the UpdateRollout's action parameter.
  - one of `"full_auto"`, `"full_manual"` · default: `"full_auto"`
- `percentage` (`createApplicationRollout.percentage`; integer, optional) — Initial target version percentage (0-100). Version sync actively replaces instances to match. Required when strategy is "new_instances" and kind is "full_manual". When strategy is "new_instances" and kind is "full_auto", omitted percentage starts at 10% or the smallest percentage that targets at least one instance. Unused for "rolling".
  - maximum: `100` · minimum: `0`
- `step_percentage` (`createApplicationRollout.step_percentage`; integer, optional) — Percentage of rollout to increase in each step when "steps" is absent. Applicable values: 5, 10, 20, 25, 50, 100. These create rollouts with 20, 10, 5, 4, 2, 1 steps respectively. Only valid for "rolling" strategy.
  - one of `5`, `10`, `20`, `25`, `50`, `100`
- `steps` (`createApplicationRollout.steps`; array of object, optional) — Steps defining the rollout process, used when "step_percentage" is absent. Specify only one of "step_percentage" or "steps" when creating a rollout. "steps" allow granular control over each step. Only valid for "rolling" strategy.
  - `description` (`createApplicationRollout.steps.description`; string, required) — Description of the rollout step.
  - `step_size` (`createApplicationRollout.steps.step_size`; object, required)
    - `percentage` (`createApplicationRollout.steps.step_size.percentage`; integer, required) — Percentage of instances affected in this step. Min 10% and Max 100%.

## Example request

```json
{
  "description": "string",
  "kind": "full_auto",
  "percentage": 100,
  "step_percentage": 5,
  "steps": [
    {
      "description": "string",
      "step_size": {
        "percentage": 0
      }
    }
  ],
  "strategy": "rolling",
  "target_configuration": {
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
  }
}
```

## Code samples

### cf CLI

```cf
cf containers applications rollouts create <application-id> \
    --description <description> \
    --strategy <strategy>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/applications/$APPLICATION_ID/rollouts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"<description>","strategy":"rolling","target_configuration":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rollout = await client.containers.applications.rollouts.create('application_id', {
  account_id: 'account-123',
  description: 'description',
  strategy: 'rolling',
  target_configuration: {},
});

console.log(rollout.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rollout = client.containers.applications.rollouts.create(
    application_id="application_id",
    account_id="account-123",
    description="description",
    strategy="rolling",
    target_configuration={},
)
print(rollout.id)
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
  rollout, err := client.Containers.Applications.Rollouts.New(
    context.TODO(),
    "application_id",
    containers.ApplicationRolloutNewParams{
      AccountID: cloudflare.F("account-123"),
      Description: cloudflare.F("description"),
      Strategy: cloudflare.F(containers.ApplicationRolloutNewParamsStrategyRolling),
      TargetConfiguration: cloudflare.F(containers.ApplicationRolloutNewParamsTargetConfiguration{

      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rollout.ID)
}

```

## Responses

### 201

Application rollout created successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2021-04-01T12:32:41.488Z",
    "current_configuration": {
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
    "current_version": 0,
    "description": "string",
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
    "kind": "full_auto",
    "last_updated_at": "2021-04-01T12:32:41.488Z",
    "percentage": 0,
    "progress": {
      "current_step": 0,
      "total_instances": 0,
      "total_steps": 0,
      "updated_instances": 0,
      "version_distribution": {
        "current_version_instances": 0,
        "current_version_percentage": 0,
        "target_version_instances": 0,
        "target_version_percentage": 0
      }
    },
    "started_at": "2019-08-24T14:15:22Z",
    "status": "pending",
    "steps": [
      {
        "completed_at": "2021-04-01T12:32:41.488Z",
        "description": "string",
        "id": 0,
        "reason": "string",
        "started_at": "2021-04-01T12:32:41.488Z",
        "status": "pending",
        "step_size": {
          "percentage": 0
        }
      }
    ],
    "strategy": "rolling",
    "target_configuration": {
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
    "target_version": 0,
    "version_distribution": {
      "current_version_percentage": 0,
      "target_version_percentage": 0
    }
  }
}
```

- `errors` (`createApplicationRollout.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`createApplicationRollout.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createApplicationRollout.response.201.errors.message`; string, required)
  - `documentation_url` (`createApplicationRollout.response.201.errors.documentation_url`; string, optional)
  - `source` (`createApplicationRollout.response.201.errors.source`; object, optional)
    - `pointer` (`createApplicationRollout.response.201.errors.source.pointer`; string, optional)
- `messages` (`createApplicationRollout.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`createApplicationRollout.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createApplicationRollout.response.201.messages.message`; string, required)
  - `documentation_url` (`createApplicationRollout.response.201.messages.documentation_url`; string, optional)
  - `source` (`createApplicationRollout.response.201.messages.source`; object, optional)
    - `pointer` (`createApplicationRollout.response.201.messages.source.pointer`; string, optional)
- `success` (`createApplicationRollout.response.201.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`createApplicationRollout.response.201.result`; object, required) — Represents the status and metadata of a rollout process for an application. For "rolling" strategy: includes steps and progress with instance counts. For "new_instances" strategy: the response omits steps and progress. Use percentage, version_distribution, and health.summary for status.
  - `created_at` (`createApplicationRollout.response.201.result.created_at`; string, required) — UTC timestamp string in ISO 8601 format.
    - example: `"2021-04-01T12:32:41.488Z"`
  - `current_configuration` (`createApplicationRollout.response.201.result.current_configuration`; object, required) — User-specified container configuration changes.
    - `authorized_keys` (`createApplicationRollout.response.201.result.current_configuration.authorized_keys`; array of object, optional)
      - `public_key` (`createApplicationRollout.response.201.result.current_configuration.authorized_keys.public_key`; string, required) — An SSH public key.
      - `name` (`createApplicationRollout.response.201.result.current_configuration.authorized_keys.name`; string, optional) — Optional human readable name for this key.
    - `command` (`createApplicationRollout.response.201.result.current_configuration.command`; array of string, optional) — The command that runs when the container starts, passed to the entrypoint. You can override this at run-time. If you override only the command, it gets passed to the default entrypoint specified in the image.
      - example: `["myapp","--default-option"]`
    - `entrypoint` (`createApplicationRollout.response.201.result.current_configuration.entrypoint`; array of string, optional) — The entry point for the container, specifying the executable to run when the container starts. You can override this at run-time. If you do, the default command from the image is ignored. Specify both entrypoint and command at run-time to completely replace the image defaults.
      - example: `["/bin/bash"]`
    - `environment_variables` (`createApplicationRollout.response.201.result.current_configuration.environment_variables`; array of object, optional) — Container environment variables.
      - `name` (`createApplicationRollout.response.201.result.current_configuration.environment_variables.name`; string, required) — An environment variable name.
      - `value` (`createApplicationRollout.response.201.result.current_configuration.environment_variables.value`; string, required) — An environment variable value.
    - `image` (`createApplicationRollout.response.201.result.current_configuration.image`; string, optional) — Image url.
    - `instance_type` (`createApplicationRollout.response.201.result.current_configuration.instance_type`; cc\_InstanceType, optional) — The instance type configures vCPU, memory, and disk. - "lite": 1/16 vCPU, 256 MiB memory, 2 GB disk - "basic": 1/4 vCPU, 1 GiB memory, 4 GB disk - "standard-1": 1/2 vCPU, 4 GiB memory, 8 GB disk - "standard-2": 1 vCPU, 6 GiB memory, 12 GB disk - "standard-3": 2 vCPU, 8 GiB memory, 16 GB disk - "standard-4": 4 vCPU, 12 GiB memory, 20 GB disk
      - default: `"lite"` · example: `"lite"`
      - any of the following:
        - `string`: one of `"lite"`, `"basic"`, `"standard-1"`, `"standard-2"`, `"standard-3"`, `"standard-4"`
    - `observability` (`createApplicationRollout.response.201.result.current_configuration.observability`; object, optional) — Settings for deployment observability such as logging.
      - `logs` (`createApplicationRollout.response.201.result.current_configuration.observability.logs`; object, optional) — Observability logging settings.
        - `enabled` (`createApplicationRollout.response.201.result.current_configuration.observability.logs.enabled`; boolean, optional)
          - default: `false`
  - `current_version` (`createApplicationRollout.response.201.result.current_version`; integer, required) — Current application version before the rollout.
  - `description` (`createApplicationRollout.response.201.result.description`; string, required)
  - `health` (`createApplicationRollout.response.201.result.health`; object, required)
    - `errors` (`createApplicationRollout.response.201.result.health.errors`; array of object, required)
      - `event` (`createApplicationRollout.response.201.result.health.errors.event`; object, required) — An event within a Placement.
        - `details` (`createApplicationRollout.response.201.result.health.errors.event.details`; object, required)
        - `id` (`createApplicationRollout.response.201.result.health.errors.event.id`; string, required)
        - `message` (`createApplicationRollout.response.201.result.health.errors.event.message`; string, required)
        - `name` (`createApplicationRollout.response.201.result.health.errors.event.name`; string, required) — Name of the event that describes the kind event that happened. - SchedulerPlaced: It's the first event that creates a container placement. It happens when the Containers runtime was able to retrieve deployment resources and start verifying everything is correct. - NetworkingIPAssigned: It's sent when the Containers runtime maps the IP to the container. - VMStarted: It's sent when the Containers runtime starts the VM. The container might remain unhealthy at this point. - ImagePulled: It's sent when the Containers runtime pulls the image successfully. - ImagePullError: It's sent when the Containers runtime is having issues pulling the image. The message and details have more information on what happened for debugging. - VMFailedToStart: It's sent when the Containers runtime was unable to boot the VM. - VMStopping: It's sent when the scheduler is stopping the VM. - VMStopped: It's sent when the VM finally exits. - VMFailed: It's sent when the scheduling of the VM failed in the current location. - RuntimeStartFailed: It's sent when the runtime hits an internal error. - SSHStarted: It's sent when the container gains network connectivity and opens the SSH port. Containers only send this event when SSH keys exist. - CheckUpdate: Sent when the status of a health or readiness check changes. This may also affect the health status of the placement. - DurableObjectConnected: Sent when a durable object instance connects and gains control of the deployment. This event is only sent for durable object deployments. It is sent after VMStarted. - ContainerStarted: It's sent when the container starts running.
          - one of `"SchedulerPlaced"`, `"NetworkingIPAssigned"`, `"VMStarted"`, `"ImagePulled"`, `"ImagePullError"`, `"VMFailedToStart"`, `"NetworkingIPAssignmentFailed"`, `"VMRunning"`, `"VMStopping"`, `"VMStopped"`, `"VMFailed"`, `"RuntimeStartFailed"`, `"SSHStarted"`, `"ServiceHealthUpdates"`, `"CheckUpdate"`, `"DurableObjectConnected"`, `"ContainerStarted"`
        - `statusChange` (`createApplicationRollout.response.201.result.health.errors.event.statusChange`; object, required)
        - `time` (`createApplicationRollout.response.201.result.health.errors.event.time`; string, required) — UTC timestamp string in ISO 8601 format.
          - example: `"2021-04-01T12:32:41.488Z"`
        - `type` (`createApplicationRollout.response.201.result.health.errors.event.type`; string, required)
          - one of `"Info"`, `"Error"`, `"Warn"`, `"UserError"`, `"SystemError"`
      - `instance_id` (`createApplicationRollout.response.201.result.health.errors.instance_id`; string, required) — An instance ID represents an identifier of an instance configuration that maintains an underlying placement.
    - `instances` (`createApplicationRollout.response.201.result.health.instances`; object, required) — Shows a count of application instance states.
      - `active` (`createApplicationRollout.response.201.result.health.instances.active`; integer, required) — Number of instances whose runtime reports the container as running (container_status = "running"). This is a subset of the placements that remain up: an instance that is already bound to a Durable Object and serving traffic is counted under "assigned" until its container_status catches up to "running", so container_status can briefly lag Durable Object attachment under churn. To estimate running, Durable-Object-bound instances, sum "active" + "assigned" rather than reading "active" alone.
      - `assigned` (`createApplicationRollout.response.201.result.health.instances.assigned`; integer, required) — Number of instances bound to a Durable Object with a running placement whose container_status remains behind "running". These count as live, serving instances; "active" + "assigned" approximates the running, Durable-Object-bound count.
    - `summary` (`createApplicationRollout.response.201.result.health.summary`; string, optional) — High-level health assessment. Only populated for "new_instances" strategy. Based on a sample of target-version instances rather than a full count. - "pending": Zero target-version instances exist yet. - "healthy": Every sampled target-version instance reports running or active. - "degraded": Some sampled instances remain starting or scheduling. - "unhealthy": One or more sampled instances have failed.
      - one of `"healthy"`, `"degraded"`, `"unhealthy"`, `"pending"`
  - `id` (`createApplicationRollout.response.201.result.id`; string, required) — An identifier for a specific rollout within an application.
  - `kind` (`createApplicationRollout.response.201.result.kind`; string, required) — Kind of the rollout process. - "full_auto": For rolling rollouts, starts progressing steps upon rollout creation. For new_instances rollouts, advances percentage targets automatically after target-version health is observed. - "full_manual": Requires manually progressing each step in the rollout using the UpdateRollout's action paramater. - "durable_objects_auto": Default when the application is a DO application.
    - one of `"full_auto"`, `"full_manual"`, `"durable_objects_auto"`
  - `last_updated_at` (`createApplicationRollout.response.201.result.last_updated_at`; string, required) — Timestamp of the most recent update to status, health, or progress.
    - example: `"2021-04-01T12:32:41.488Z"`
  - `status` (`createApplicationRollout.response.201.result.status`; string, required) — Current status of the rollout.
    - one of `"pending"`, `"progressing"`, `"completed"`, `"reverted"`, `"replaced"`
  - `strategy` (`createApplicationRollout.response.201.result.strategy`; string, required) — The rollout strategy. - "rolling": Step-based rollout with health gates. Actively replaces instances to reach each step's target percentage. Response includes steps and progress. - "new_instances": Percentage control over version distribution. Version sync actively replaces instances to match the configured percentage. "full_auto" ramps through fixed percentage targets after target-version health is observed. Response includes percentage, version_distribution, and health.summary.
    - one of `"rolling"`, `"new_instances"`
  - `target_configuration` (`createApplicationRollout.response.201.result.target_configuration`; object, required) — User-specified container configuration changes.
    - `authorized_keys` (`createApplicationRollout.response.201.result.target_configuration.authorized_keys`; array of object, optional)
      - `public_key` (`createApplicationRollout.response.201.result.target_configuration.authorized_keys.public_key`; string, required) — An SSH public key.
      - `name` (`createApplicationRollout.response.201.result.target_configuration.authorized_keys.name`; string, optional) — Optional human readable name for this key.
    - `command` (`createApplicationRollout.response.201.result.target_configuration.command`; array of string, optional) — The command that runs when the container starts, passed to the entrypoint. You can override this at run-time. If you override only the command, it gets passed to the default entrypoint specified in the image.
      - example: `["myapp","--default-option"]`
    - `entrypoint` (`createApplicationRollout.response.201.result.target_configuration.entrypoint`; array of string, optional) — The entry point for the container, specifying the executable to run when the container starts. You can override this at run-time. If you do, the default command from the image is ignored. Specify both entrypoint and command at run-time to completely replace the image defaults.
      - example: `["/bin/bash"]`
    - `environment_variables` (`createApplicationRollout.response.201.result.target_configuration.environment_variables`; array of object, optional) — Container environment variables.
      - `name` (`createApplicationRollout.response.201.result.target_configuration.environment_variables.name`; string, required) — An environment variable name.
      - `value` (`createApplicationRollout.response.201.result.target_configuration.environment_variables.value`; string, required) — An environment variable value.
    - `image` (`createApplicationRollout.response.201.result.target_configuration.image`; string, optional) — Image url.
    - `instance_type` (`createApplicationRollout.response.201.result.target_configuration.instance_type`; cc\_InstanceType, optional) — The instance type configures vCPU, memory, and disk. - "lite": 1/16 vCPU, 256 MiB memory, 2 GB disk - "basic": 1/4 vCPU, 1 GiB memory, 4 GB disk - "standard-1": 1/2 vCPU, 4 GiB memory, 8 GB disk - "standard-2": 1 vCPU, 6 GiB memory, 12 GB disk - "standard-3": 2 vCPU, 8 GiB memory, 16 GB disk - "standard-4": 4 vCPU, 12 GiB memory, 20 GB disk
      - default: `"lite"` · example: `"lite"`
      - any of the following:
        - `string`: one of `"lite"`, `"basic"`, `"standard-1"`, `"standard-2"`, `"standard-3"`, `"standard-4"`
    - `observability` (`createApplicationRollout.response.201.result.target_configuration.observability`; object, optional) — Settings for deployment observability such as logging.
      - `logs` (`createApplicationRollout.response.201.result.target_configuration.observability.logs`; object, optional) — Observability logging settings.
        - `enabled` (`createApplicationRollout.response.201.result.target_configuration.observability.logs.enabled`; boolean, optional)
          - default: `false`
  - `target_version` (`createApplicationRollout.response.201.result.target_version`; integer, required) — Target application version after the rollout is complete and applied to all current instances.
  - `percentage` (`createApplicationRollout.response.201.result.percentage`; integer, optional) — Current target version percentage (0-100). Only present for "new_instances" strategy.
  - `progress` (`createApplicationRollout.response.201.result.progress`; object, optional) — Progress details of an application rollout.
    - `current_step` (`createApplicationRollout.response.201.result.progress.current_step`; integer, required) — Current step being executed in the rollout process. Initialized to 0.
    - `total_instances` (`createApplicationRollout.response.201.result.progress.total_instances`; integer, required) — Total number of instances the rollout affects.
    - `total_steps` (`createApplicationRollout.response.201.result.progress.total_steps`; integer, required) — Total number of steps in the rollout.
    - `updated_instances` (`createApplicationRollout.response.201.result.progress.updated_instances`; integer, required) — Number of instances updated in the rollout process.
    - `version_distribution` (`createApplicationRollout.response.201.result.progress.version_distribution`; object, optional) — Expected distribution of instances per version, based on the current percentage split. Populated during active rollouts. Values derive from the version percentage weights rather than actual running instance counts.
      - `current_version_instances` (`createApplicationRollout.response.201.result.progress.version_distribution.current_version_instances`; integer, optional) — Expected number of instances remaining on the current (old) version based on the current percentage split. Only populated for "rolling" strategy.
      - `current_version_percentage` (`createApplicationRollout.response.201.result.progress.version_distribution.current_version_percentage`; integer, optional) — The percentage of new instances being scheduled on the current version (100 - target_version_percentage). Only populated for "new_instances" strategy.
      - `target_version_instances` (`createApplicationRollout.response.201.result.progress.version_distribution.target_version_instances`; integer, optional) — Expected number of instances scheduled for the target (new) version based on the current percentage split. Only populated for "rolling" strategy.
      - `target_version_percentage` (`createApplicationRollout.response.201.result.progress.version_distribution.target_version_percentage`; integer, optional) — The active percentage of new instances being scheduled on the target version. For "rolling", this reflects the step_size.percentage of the current active step. For "new_instances", this reflects the user-set percentage.
  - `started_at` (`createApplicationRollout.response.201.result.started_at`; string, optional) — Timestamp when the rollout started.
    - format: `date-time`
  - `steps` (`createApplicationRollout.response.201.result.steps`; array of object, optional)
    - `description` (`createApplicationRollout.response.201.result.steps.description`; string, required) — Description of the rollout step.
    - `id` (`createApplicationRollout.response.201.result.steps.id`; integer, required) — The sequential order of the rollout step, automatically assigned starting from 1, based on the total number of steps in the rollout process.
    - `status` (`createApplicationRollout.response.201.result.steps.status`; string, required) — Status of the rollout step.
      - one of `"pending"`, `"progressing"`, `"reverting"`, `"completed"`, `"reverted"`
    - `step_size` (`createApplicationRollout.response.201.result.steps.step_size`; object, required)
      - `percentage` (`createApplicationRollout.response.201.result.steps.step_size.percentage`; integer, required) — Percentage of instances affected in this step. Min 10% and Max 100%.
    - `completed_at` (`createApplicationRollout.response.201.result.steps.completed_at`; string, optional) — UTC timestamp string in ISO 8601 format.
      - example: `"2021-04-01T12:32:41.488Z"`
    - `reason` (`createApplicationRollout.response.201.result.steps.reason`; string, optional) — Reason for the step's current status.
    - `started_at` (`createApplicationRollout.response.201.result.steps.started_at`; string, optional) — UTC timestamp string in ISO 8601 format.
      - example: `"2021-04-01T12:32:41.488Z"`
  - `version_distribution` (`createApplicationRollout.response.201.result.version_distribution`; object, optional) — Version percentage distribution. Only present for "new_instances" strategy. For "rolling" strategy, see progress.version_distribution instead.
    - `current_version_percentage` (`createApplicationRollout.response.201.result.version_distribution.current_version_percentage`; integer, required) — Percentage of instances on the current (old) version.
    - `target_version_percentage` (`createApplicationRollout.response.201.result.version_distribution.target_version_percentage`; integer, required) — Percentage of instances on the target (new) version.

### 400

Can't update the application rollout because it has bad inputs.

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

- `errors` (`createApplicationRollout.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createApplicationRollout.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`createApplicationRollout.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`createApplicationRollout.response.400.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`createApplicationRollout.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createApplicationRollout.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`createApplicationRollout.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`createApplicationRollout.response.401.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`createApplicationRollout.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createApplicationRollout.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`createApplicationRollout.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`createApplicationRollout.response.403.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`createApplicationRollout.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createApplicationRollout.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`createApplicationRollout.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`createApplicationRollout.response.404.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`createApplicationRollout.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createApplicationRollout.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`createApplicationRollout.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`createApplicationRollout.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/applications/rollouts/methods/create/index.md
