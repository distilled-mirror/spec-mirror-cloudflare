---
title: "Update posture rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update posture rule

Path: API Reference › Zero Trust › Devices › Posture › Rules

`PUT /accounts/{account_id}/devices/posture/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/posture/{rule_id}`

Updates a device posture rule.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`device-posture-rules-update-device-posture-rule.path.rule_id`; string, required) — API UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`device-posture-rules-update-device-posture-rule.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `name` (`device-posture-rules-update-device-posture-rule.name`; string, required) — The name of the device posture rule.
  - example: `"Admin Serial Numbers"`
- `type` (`device-posture-rules-update-device-posture-rule.type`; string, required) — The type of device posture rule.
  - one of `"file"`, `"application"`, `"tanium"`, `"gateway"`, `"warp"`, `"disk_encryption"`, `"serial_number"`, `"sentinelone"`, `"carbonblack"`, `"firewall"`, `"os_version"`, `"domain_joined"`, `"client_certificate"`, `"client_certificate_v2"`, `"antivirus"`, `"unique_client_id"`, `"kolide"`, `"tanium_s2s"`, `"crowdstrike_s2s"`, `"intune"`, `"workspace_one"`, `"sentinelone_s2s"`, `"custom_s2s"` · example: `"file"`
- `description` (`device-posture-rules-update-device-posture-rule.description`; string, optional) — The description of the device posture rule.
  - example: `"The rule for admin serial numbers"`
- `expiration` (`device-posture-rules-update-device-posture-rule.expiration`; string, optional) — Sets the expiration time for a posture check result. If empty, the result remains valid until it is overwritten by new data from the WARP client.
  - example: `"1h"`
- `input` (`device-posture-rules-update-device-posture-rule.input`; teams-devices\_input, optional) — The value to be checked against.
  - example: `{"operating_system":"linux","path":"/bin/cat","thumbprint":"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"}`
  - one of the following:
    - `teams-devices_file_input_request`
      - `operating_system` (`teams-devices_file_input_request.operating_system`; string, required) — Operating system.
        - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
      - `path` (`teams-devices_file_input_request.path`; string, required) — File path.
        - example: `"/bin/cat"`
      - `exists` (`teams-devices_file_input_request.exists`; boolean, optional) — Whether or not file exists.
        - example: `true`
      - `sha256` (`teams-devices_file_input_request.sha256`; string, optional) — SHA-256.
        - example: `"https://api.us-2.crowdstrike.com"`
      - `thumbprint` (`teams-devices_file_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
        - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
    - `teams-devices_unique_client_id_input_request`
      - `id` (`teams-devices_unique_client_id_input_request.id`; string, required) — List ID.
        - example: `"da3de859-8f6e-47ea-a2b5-b2433858471f"`
      - `operating_system` (`teams-devices_unique_client_id_input_request.operating_system`; string, required) — Operating System.
        - one of `"android"`, `"ios"`, `"chromeos"` · example: `"android"`
    - `teams-devices_domain_joined_input_request`
      - `operating_system` (`teams-devices_domain_joined_input_request.operating_system`; string, required) — Operating System.
        - one of `"windows"` · example: `"windows"`
      - `domain` (`teams-devices_domain_joined_input_request.domain`; string, optional) — Domain.
        - example: `"example.com"`
    - `teams-devices_os_version_input_request`
      - `operating_system` (`teams-devices_os_version_input_request.operating_system`; string, required) — Operating System.
        - one of `"windows"` · example: `"windows"`
      - `operator` (`teams-devices_os_version_input_request.operator`; string, required) — Operator.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `"13.3.0"`
      - `version` (`teams-devices_os_version_input_request.version`; string, required) — Version of OS.
        - example: `"13.3.0"`
      - `os_distro_name` (`teams-devices_os_version_input_request.os_distro_name`; string, optional) — Operating System Distribution Name (linux only).
        - example: `"ubuntu"`
      - `os_distro_revision` (`teams-devices_os_version_input_request.os_distro_revision`; string, optional) — Version of OS Distribution (linux only).
        - example: `"11.3.1"`
      - `os_version_extra` (`teams-devices_os_version_input_request.os_version_extra`; string, optional) — Additional operating system version details. For Windows, the UBR (Update Build Revision). For Mac or iOS, the Product Version Extra. For Linux, the distribution name and version.
        - example: `"(a) or 6889 or Ubuntu 24.04"`
    - `teams-devices_firewall_input_request`
      - `enabled` (`teams-devices_firewall_input_request.enabled`; boolean, required) — Enabled.
        - example: `true`
      - `operating_system` (`teams-devices_firewall_input_request.operating_system`; string, required) — Operating System.
        - one of `"windows"`, `"mac"` · example: `"windows"`
    - `teams-devices_sentinelone_input_request`
      - `operating_system` (`teams-devices_sentinelone_input_request.operating_system`; string, required) — Operating system.
        - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
      - `path` (`teams-devices_sentinelone_input_request.path`; string, required) — File path.
        - example: `"/bin/cat"`
      - `sha256` (`teams-devices_sentinelone_input_request.sha256`; string, optional) — SHA-256.
        - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
      - `thumbprint` (`teams-devices_sentinelone_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
        - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
    - `teams-devices_carbonblack_input_request`
      - `operating_system` (`teams-devices_carbonblack_input_request.operating_system`; string, required) — Operating system.
        - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
      - `path` (`teams-devices_carbonblack_input_request.path`; string, required) — File path.
        - example: `"/bin/cat"`
      - `sha256` (`teams-devices_carbonblack_input_request.sha256`; string, optional) — SHA-256.
        - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
      - `thumbprint` (`teams-devices_carbonblack_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
        - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
    - `teams-devices_access_serial_number_list_input_request`
      - `id` (`teams-devices_access_serial_number_list_input_request.id`; string, required) — UUID of Access List.
        - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `teams-devices_disk_encryption_input_request`
      - `checkDisks` (`teams-devices_disk_encryption_input_request.checkDisks`; array of string, optional) — List of volume names to be checked for encryption.
        - example: `["C","D","G"]`
      - `requireAll` (`teams-devices_disk_encryption_input_request.requireAll`; boolean, optional) — Whether to check all disks for encryption.
        - example: `true`
    - `teams-devices_application_input_request`
      - `operating_system` (`teams-devices_application_input_request.operating_system`; string, required) — Operating system.
        - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
      - `path` (`teams-devices_application_input_request.path`; string, required) — Path for the application.
        - example: `"/bin/cat"`
      - `sha256` (`teams-devices_application_input_request.sha256`; string, optional) — SHA-256.
        - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
      - `thumbprint` (`teams-devices_application_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
        - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
    - `teams-devices_client_certificate_input_request`
      - `certificate_id` (`teams-devices_client_certificate_input_request.certificate_id`; string, required) — UUID of Cloudflare managed certificate.
        - maxLength: `36` · example: `"b14ddcc4-bcd2-4df4-bd4f-eb27d5a50c30"`
      - `cn` (`teams-devices_client_certificate_input_request.cn`; string, required) — Common Name that is protected by the certificate.
        - example: `"example.com"`
    - `teams-devices_client_certificate_v2_input_request`
      - `certificate_id` (`teams-devices_client_certificate_v2_input_request.certificate_id`; string, required) — UUID of Cloudflare managed certificate.
        - maxLength: `36` · example: `"b14ddcc4-bcd2-4df4-bd4f-eb27d5a50c30"`
      - `check_private_key` (`teams-devices_client_certificate_v2_input_request.check_private_key`; boolean, required) — Confirm the certificate was not imported from another device. We recommend keeping this enabled unless the certificate was deployed without a private key.
        - example: `true`
      - `operating_system` (`teams-devices_client_certificate_v2_input_request.operating_system`; string, required) — Operating System.
        - one of `"windows"`, `"mac"`, `"linux"` · example: `"windows"`
      - `cn` (`teams-devices_client_certificate_v2_input_request.cn`; string, optional) — Certificate Common Name. This may include one or more variables in the ${ } notation. Only ${serial_number} and ${hostname} are valid variables.
        - example: `"${hostname}.com.${serial_number}"`
      - `extended_key_usage` (`teams-devices_client_certificate_v2_input_request.extended_key_usage`; array of string, optional) — List of values indicating purposes for which the certificate public key can be used.
        - one of `"clientAuth"`, `"emailProtection"` · example: `["clientAuth","emailProtection"]`
      - `locations` (`teams-devices_client_certificate_v2_input_request.locations`; object, optional)
        - `paths` (`teams-devices_client_certificate_v2_input_request.locations.paths`; array of string, optional) — List of paths to check for client certificate on linux.
          - example: `["/path1","/path2"]`
        - `trust_stores` (`teams-devices_client_certificate_v2_input_request.locations.trust_stores`; array of string, optional) — List of trust stores to check for client certificate.
          - one of `"system"`, `"user"` · example: `["system","user"]`
      - `subject_alternative_names` (`teams-devices_client_certificate_v2_input_request.subject_alternative_names`; array of string, optional) — List of certificate Subject Alternative Names.
        - example: `["example.com","sample.com"]`
    - `teams-devices_antivirus_input_request`
      - `system_extensions` (`teams-devices_antivirus_input_request.system_extensions`; array of object, optional) — System extensions that count as antivirus software. The check passes if any listed system extension is activated and enabled. macOS only, and required when the rule matches the `mac` platform.
        - example: `[{"bundle_id":"com.sentinelone.network-monitoring","team_id":"4AYE5J54KN"}]`
        - `bundle_id` (`teams-devices_antivirus_input_request.system_extensions.bundle_id`; string, required) — The bundle identifier of the system extension.
          - maxLength: `255` · minLength: `1` · example: `"com.sentinelone.network-monitoring"`
        - `team_id` (`teams-devices_antivirus_input_request.system_extensions.team_id`; string, required) — The Apple Developer Team ID that signed the system extension.
          - pattern: `^[A-Z0-9]{10}$` · example: `"4AYE5J54KN"`
      - `update_window_days` (`teams-devices_antivirus_input_request.update_window_days`; number, optional) — Number of days that the antivirus should be updated within. Windows only.
        - example: `7`
    - `teams-devices_workspace_one_input_request`
      - `compliance_status` (`teams-devices_workspace_one_input_request.compliance_status`; string, required) — Compliance Status.
        - one of `"compliant"`, `"noncompliant"`, `"unknown"` · example: `"compliant"`
      - `connection_id` (`teams-devices_workspace_one_input_request.connection_id`; string, required) — Posture Integration ID.
        - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
    - `teams-devices_crowdstrike_input_request`
      - `connection_id` (`teams-devices_crowdstrike_input_request.connection_id`; string, required) — Posture Integration ID.
        - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
      - `last_seen` (`teams-devices_crowdstrike_input_request.last_seen`; string, optional) — For more details on last seen, please refer to the Crowdstrike documentation.
        - example: `"15d3h20m4s"`
      - `operator` (`teams-devices_crowdstrike_input_request.operator`; string, optional) — Operator.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
      - `os` (`teams-devices_crowdstrike_input_request.os`; string, optional) — Os Version.
        - example: `"13.3.0"`
      - `overall` (`teams-devices_crowdstrike_input_request.overall`; string, optional) — Overall.
        - example: `90`
      - `sensor_config` (`teams-devices_crowdstrike_input_request.sensor_config`; string, optional) — SensorConfig.
        - example: `90`
      - `state` (`teams-devices_crowdstrike_input_request.state`; string, optional) — For more details on state, please refer to the Crowdstrike documentation.
        - one of `"online"`, `"offline"`, `"unknown"` · example: `"online"`
      - `version` (`teams-devices_crowdstrike_input_request.version`; string, optional) — Version.
        - example: `"13.3.0"`
      - `versionOperator` (`teams-devices_crowdstrike_input_request.versionOperator`; string, optional) — Version Operator.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
    - `teams-devices_intune_input_request`
      - `compliance_status` (`teams-devices_intune_input_request.compliance_status`; string, required) — Compliance Status.
        - one of `"compliant"`, `"noncompliant"`, `"unknown"`, `"notapplicable"`, `"ingraceperiod"`, `"error"`, `"conflict"`, `"configmanager"` · example: `"compliant"`
      - `connection_id` (`teams-devices_intune_input_request.connection_id`; string, required) — Posture Integration ID.
        - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
    - `teams-devices_kolide_input_request`
      - `connection_id` (`teams-devices_kolide_input_request.connection_id`; string, required) — Posture Integration ID.
        - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
      - `auth_state` (`teams-devices_kolide_input_request.auth_state`; array of string, optional) — The set of Kolide device authentication states that pass the posture check. Device must match one of the specified states.
        - one of `"Good"`, `"Notified"`, `"Will Block"`, `"Blocked"` · example: `["Good","Notified"]`
      - `countOperator` (`teams-devices_kolide_input_request.countOperator`; string, optional) — Count Operator.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
      - `issue_count` (`teams-devices_kolide_input_request.issue_count`; string, optional) — The Number of Issues.
        - example: `"1"`
    - `teams-devices_tanium_input_request`
      - `connection_id` (`teams-devices_tanium_input_request.connection_id`; string, required) — Posture Integration ID.
        - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
      - `eid_last_seen` (`teams-devices_tanium_input_request.eid_last_seen`; string, optional) — For more details on eid last seen, refer to the Tanium documentation.
        - example: `"2023-07-20T23:16:32Z"`
      - `operator` (`teams-devices_tanium_input_request.operator`; string, optional) — Operator to evaluate risk_level or eid_last_seen.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
      - `risk_level` (`teams-devices_tanium_input_request.risk_level`; string, optional) — For more details on risk level, refer to the Tanium documentation.
        - one of `"low"`, `"medium"`, `"high"`, `"critical"` · example: `"low"`
      - `scoreOperator` (`teams-devices_tanium_input_request.scoreOperator`; string, optional) — Score Operator.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
      - `total_score` (`teams-devices_tanium_input_request.total_score`; number, optional) — For more details on total score, refer to the Tanium documentation.
        - example: `1`
    - `teams-devices_sentinelone_s2s_input_request`
      - `connection_id` (`teams-devices_sentinelone_s2s_input_request.connection_id`; string, required) — Posture Integration ID.
        - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
      - `active_threats` (`teams-devices_sentinelone_s2s_input_request.active_threats`; number, optional) — The Number of active threats.
        - example: `1`
      - `infected` (`teams-devices_sentinelone_s2s_input_request.infected`; boolean, optional) — Whether device is infected.
        - example: `true`
      - `is_active` (`teams-devices_sentinelone_s2s_input_request.is_active`; boolean, optional) — Whether device is active.
        - example: `true`
      - `network_status` (`teams-devices_sentinelone_s2s_input_request.network_status`; string, optional) — Network status of device.
        - one of `"connected"`, `"disconnected"`, `"disconnecting"`, `"connecting"` · example: `"connected"`
      - `operational_state` (`teams-devices_sentinelone_s2s_input_request.operational_state`; string, optional) — Agent operational state.
        - one of `"na"`, `"partially_disabled"`, `"auto_fully_disabled"`, `"fully_disabled"`, `"auto_partially_disabled"`, `"disabled_error"`, `"db_corruption"`
      - `operator` (`teams-devices_sentinelone_s2s_input_request.operator`; string, optional) — Operator.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
    - `teams-devices_custom_s2s_input_request`
      - `connection_id` (`teams-devices_custom_s2s_input_request.connection_id`; string, required) — Posture Integration ID.
        - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
      - `operator` (`teams-devices_custom_s2s_input_request.operator`; string, required) — Operator.
        - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
      - `score` (`teams-devices_custom_s2s_input_request.score`; number, required) — A value between 0-100 assigned to devices set by the 3rd party posture provider.
        - example: `100`
- `match` (`device-posture-rules-update-device-posture-rule.match`; array of object, optional) — The conditions that the client must match to run the rule.
  - `platform` (`device-posture-rules-update-device-posture-rule.match.platform`; string, optional)
    - one of `"windows"`, `"mac"`, `"linux"`, `"android"`, `"ios"`, `"chromeos"` · example: `"windows"`
- `schedule` (`device-posture-rules-update-device-posture-rule.schedule`; string, optional) — Polling frequency for the WARP client posture check. Default: `5m` (poll every five minutes). Minimum: `1m`.
  - example: `"1h"`

## Example request

```json
{
  "description": "The rule for admin serial numbers",
  "expiration": "1h",
  "input": {
    "operating_system": "linux",
    "path": "/bin/cat",
    "thumbprint": "0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"
  },
  "match": [
    {
      "platform": "windows"
    }
  ],
  "name": "Admin Serial Numbers",
  "schedule": "1h",
  "type": "file"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices posture rules update <rule-id> \
    --name <name> \
    --type <type>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/posture/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Admin Serial Numbers","type":"file"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const devicePostureRule = await client.zeroTrust.devices.posture.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '699d98642c564d2e855e9661899b7252',
    name: 'Admin Serial Numbers',
    type: 'file',
  },
);

console.log(devicePostureRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
device_posture_rule = client.zero_trust.devices.posture.update(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
    name="Admin Serial Numbers",
    type="file",
)
print(device_posture_rule.id)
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
  devicePostureRule, err := client.ZeroTrust.Devices.Posture.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DevicePostureUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Name: cloudflare.F("Admin Serial Numbers"),
      Type: cloudflare.F(zero_trust.DevicePostureUpdateParamsTypeFile),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", devicePostureRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_posture_rule" "example_zero_trust_device_posture_rule" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "Admin Serial Numbers"
  type = "file"
  description = "The rule for admin serial numbers"
  expiration = "1h"
  input = {
    operating_system = "linux"
    path = "/bin/cat"
    exists = true
    sha256 = "https://api.us-2.crowdstrike.com"
    thumbprint = "0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"
  }
  match = [{
    platform = "windows"
  }]
  schedule = "1h"
}

# Import an existing cloudflare_zero_trust_device_posture_rule:
# terraform import cloudflare_zero_trust_device_posture_rule.example '<account_id>/<rule_id>'
```

## Responses

### 200

Update a device posture rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "description": "The rule for admin serial numbers",
    "enabled": true,
    "expiration": "1h",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "input": {
      "operating_system": "linux",
      "path": "/bin/cat",
      "thumbprint": "0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"
    },
    "match": [
      {
        "platform": "windows"
      }
    ],
    "name": "Admin Serial Numbers",
    "schedule": "1h",
    "type": "file"
  },
  "success": true
}
```

- `errors` (`device-posture-rules-update-device-posture-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-rules-update-device-posture-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-rules-update-device-posture-rule.response.200.errors.message`; string, required)
- `messages` (`device-posture-rules-update-device-posture-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-rules-update-device-posture-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-rules-update-device-posture-rule.response.200.messages.message`; string, required)
- `result` (`device-posture-rules-update-device-posture-rule.response.200.result`; object, required)
  - `description` (`device-posture-rules-update-device-posture-rule.response.200.result.description`; string, optional) — The description of the device posture rule.
    - example: `"The rule for admin serial numbers"`
  - `enabled` (`device-posture-rules-update-device-posture-rule.response.200.result.enabled`; boolean, optional) — Whether the rule is enabled. This is a computed, read-only value. It is false for deprecated Kolide posture rules that still use the issue_count input, and true otherwise.
    - example: `true`
  - `expiration` (`device-posture-rules-update-device-posture-rule.response.200.result.expiration`; string, optional) — Sets the expiration time for a posture check result. If empty, the result remains valid until it is overwritten by new data from the WARP client.
    - example: `"1h"`
  - `id` (`device-posture-rules-update-device-posture-rule.response.200.result.id`; string, optional) — API UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `input` (`device-posture-rules-update-device-posture-rule.response.200.result.input`; teams-devices\_input, optional) — The value to be checked against.
    - example: `{"operating_system":"linux","path":"/bin/cat","thumbprint":"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"}`
    - one of the following:
      - `teams-devices_file_input_request`
        - `operating_system` (`teams-devices_file_input_request.operating_system`; string, required) — Operating system.
          - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
        - `path` (`teams-devices_file_input_request.path`; string, required) — File path.
          - example: `"/bin/cat"`
        - `exists` (`teams-devices_file_input_request.exists`; boolean, optional) — Whether or not file exists.
          - example: `true`
        - `sha256` (`teams-devices_file_input_request.sha256`; string, optional) — SHA-256.
          - example: `"https://api.us-2.crowdstrike.com"`
        - `thumbprint` (`teams-devices_file_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
          - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
      - `teams-devices_unique_client_id_input_request`
        - `id` (`teams-devices_unique_client_id_input_request.id`; string, required) — List ID.
          - example: `"da3de859-8f6e-47ea-a2b5-b2433858471f"`
        - `operating_system` (`teams-devices_unique_client_id_input_request.operating_system`; string, required) — Operating System.
          - one of `"android"`, `"ios"`, `"chromeos"` · example: `"android"`
      - `teams-devices_domain_joined_input_request`
        - `operating_system` (`teams-devices_domain_joined_input_request.operating_system`; string, required) — Operating System.
          - one of `"windows"` · example: `"windows"`
        - `domain` (`teams-devices_domain_joined_input_request.domain`; string, optional) — Domain.
          - example: `"example.com"`
      - `teams-devices_os_version_input_request`
        - `operating_system` (`teams-devices_os_version_input_request.operating_system`; string, required) — Operating System.
          - one of `"windows"` · example: `"windows"`
        - `operator` (`teams-devices_os_version_input_request.operator`; string, required) — Operator.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `"13.3.0"`
        - `version` (`teams-devices_os_version_input_request.version`; string, required) — Version of OS.
          - example: `"13.3.0"`
        - `os_distro_name` (`teams-devices_os_version_input_request.os_distro_name`; string, optional) — Operating System Distribution Name (linux only).
          - example: `"ubuntu"`
        - `os_distro_revision` (`teams-devices_os_version_input_request.os_distro_revision`; string, optional) — Version of OS Distribution (linux only).
          - example: `"11.3.1"`
        - `os_version_extra` (`teams-devices_os_version_input_request.os_version_extra`; string, optional) — Additional operating system version details. For Windows, the UBR (Update Build Revision). For Mac or iOS, the Product Version Extra. For Linux, the distribution name and version.
          - example: `"(a) or 6889 or Ubuntu 24.04"`
      - `teams-devices_firewall_input_request`
        - `enabled` (`teams-devices_firewall_input_request.enabled`; boolean, required) — Enabled.
          - example: `true`
        - `operating_system` (`teams-devices_firewall_input_request.operating_system`; string, required) — Operating System.
          - one of `"windows"`, `"mac"` · example: `"windows"`
      - `teams-devices_sentinelone_input_request`
        - `operating_system` (`teams-devices_sentinelone_input_request.operating_system`; string, required) — Operating system.
          - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
        - `path` (`teams-devices_sentinelone_input_request.path`; string, required) — File path.
          - example: `"/bin/cat"`
        - `sha256` (`teams-devices_sentinelone_input_request.sha256`; string, optional) — SHA-256.
          - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
        - `thumbprint` (`teams-devices_sentinelone_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
          - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
      - `teams-devices_carbonblack_input_request`
        - `operating_system` (`teams-devices_carbonblack_input_request.operating_system`; string, required) — Operating system.
          - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
        - `path` (`teams-devices_carbonblack_input_request.path`; string, required) — File path.
          - example: `"/bin/cat"`
        - `sha256` (`teams-devices_carbonblack_input_request.sha256`; string, optional) — SHA-256.
          - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
        - `thumbprint` (`teams-devices_carbonblack_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
          - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
      - `teams-devices_access_serial_number_list_input_request`
        - `id` (`teams-devices_access_serial_number_list_input_request.id`; string, required) — UUID of Access List.
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `teams-devices_disk_encryption_input_request`
        - `checkDisks` (`teams-devices_disk_encryption_input_request.checkDisks`; array of string, optional) — List of volume names to be checked for encryption.
          - example: `["C","D","G"]`
        - `requireAll` (`teams-devices_disk_encryption_input_request.requireAll`; boolean, optional) — Whether to check all disks for encryption.
          - example: `true`
      - `teams-devices_application_input_request`
        - `operating_system` (`teams-devices_application_input_request.operating_system`; string, required) — Operating system.
          - one of `"windows"`, `"linux"`, `"mac"` · example: `"mac"`
        - `path` (`teams-devices_application_input_request.path`; string, required) — Path for the application.
          - example: `"/bin/cat"`
        - `sha256` (`teams-devices_application_input_request.sha256`; string, optional) — SHA-256.
          - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
        - `thumbprint` (`teams-devices_application_input_request.thumbprint`; string, optional) — Signing certificate thumbprint.
          - example: `"0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"`
      - `teams-devices_client_certificate_input_request`
        - `certificate_id` (`teams-devices_client_certificate_input_request.certificate_id`; string, required) — UUID of Cloudflare managed certificate.
          - maxLength: `36` · example: `"b14ddcc4-bcd2-4df4-bd4f-eb27d5a50c30"`
        - `cn` (`teams-devices_client_certificate_input_request.cn`; string, required) — Common Name that is protected by the certificate.
          - example: `"example.com"`
      - `teams-devices_client_certificate_v2_input_request`
        - `certificate_id` (`teams-devices_client_certificate_v2_input_request.certificate_id`; string, required) — UUID of Cloudflare managed certificate.
          - maxLength: `36` · example: `"b14ddcc4-bcd2-4df4-bd4f-eb27d5a50c30"`
        - `check_private_key` (`teams-devices_client_certificate_v2_input_request.check_private_key`; boolean, required) — Confirm the certificate was not imported from another device. We recommend keeping this enabled unless the certificate was deployed without a private key.
          - example: `true`
        - `operating_system` (`teams-devices_client_certificate_v2_input_request.operating_system`; string, required) — Operating System.
          - one of `"windows"`, `"mac"`, `"linux"` · example: `"windows"`
        - `cn` (`teams-devices_client_certificate_v2_input_request.cn`; string, optional) — Certificate Common Name. This may include one or more variables in the ${ } notation. Only ${serial_number} and ${hostname} are valid variables.
          - example: `"${hostname}.com.${serial_number}"`
        - `extended_key_usage` (`teams-devices_client_certificate_v2_input_request.extended_key_usage`; array of string, optional) — List of values indicating purposes for which the certificate public key can be used.
          - one of `"clientAuth"`, `"emailProtection"` · example: `["clientAuth","emailProtection"]`
        - `locations` (`teams-devices_client_certificate_v2_input_request.locations`; object, optional)
          - `paths` (`teams-devices_client_certificate_v2_input_request.locations.paths`; array of string, optional) — List of paths to check for client certificate on linux.
            - example: `["/path1","/path2"]`
          - `trust_stores` (`teams-devices_client_certificate_v2_input_request.locations.trust_stores`; array of string, optional) — List of trust stores to check for client certificate.
            - one of `"system"`, `"user"` · example: `["system","user"]`
        - `subject_alternative_names` (`teams-devices_client_certificate_v2_input_request.subject_alternative_names`; array of string, optional) — List of certificate Subject Alternative Names.
          - example: `["example.com","sample.com"]`
      - `teams-devices_antivirus_input_request`
        - `system_extensions` (`teams-devices_antivirus_input_request.system_extensions`; array of object, optional) — System extensions that count as antivirus software. The check passes if any listed system extension is activated and enabled. macOS only, and required when the rule matches the `mac` platform.
          - example: `[{"bundle_id":"com.sentinelone.network-monitoring","team_id":"4AYE5J54KN"}]`
          - `bundle_id` (`teams-devices_antivirus_input_request.system_extensions.bundle_id`; string, required) — The bundle identifier of the system extension.
            - maxLength: `255` · minLength: `1` · example: `"com.sentinelone.network-monitoring"`
          - `team_id` (`teams-devices_antivirus_input_request.system_extensions.team_id`; string, required) — The Apple Developer Team ID that signed the system extension.
            - pattern: `^[A-Z0-9]{10}$` · example: `"4AYE5J54KN"`
        - `update_window_days` (`teams-devices_antivirus_input_request.update_window_days`; number, optional) — Number of days that the antivirus should be updated within. Windows only.
          - example: `7`
      - `teams-devices_workspace_one_input_request`
        - `compliance_status` (`teams-devices_workspace_one_input_request.compliance_status`; string, required) — Compliance Status.
          - one of `"compliant"`, `"noncompliant"`, `"unknown"` · example: `"compliant"`
        - `connection_id` (`teams-devices_workspace_one_input_request.connection_id`; string, required) — Posture Integration ID.
          - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
      - `teams-devices_crowdstrike_input_request`
        - `connection_id` (`teams-devices_crowdstrike_input_request.connection_id`; string, required) — Posture Integration ID.
          - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
        - `last_seen` (`teams-devices_crowdstrike_input_request.last_seen`; string, optional) — For more details on last seen, please refer to the Crowdstrike documentation.
          - example: `"15d3h20m4s"`
        - `operator` (`teams-devices_crowdstrike_input_request.operator`; string, optional) — Operator.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
        - `os` (`teams-devices_crowdstrike_input_request.os`; string, optional) — Os Version.
          - example: `"13.3.0"`
        - `overall` (`teams-devices_crowdstrike_input_request.overall`; string, optional) — Overall.
          - example: `90`
        - `sensor_config` (`teams-devices_crowdstrike_input_request.sensor_config`; string, optional) — SensorConfig.
          - example: `90`
        - `state` (`teams-devices_crowdstrike_input_request.state`; string, optional) — For more details on state, please refer to the Crowdstrike documentation.
          - one of `"online"`, `"offline"`, `"unknown"` · example: `"online"`
        - `version` (`teams-devices_crowdstrike_input_request.version`; string, optional) — Version.
          - example: `"13.3.0"`
        - `versionOperator` (`teams-devices_crowdstrike_input_request.versionOperator`; string, optional) — Version Operator.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
      - `teams-devices_intune_input_request`
        - `compliance_status` (`teams-devices_intune_input_request.compliance_status`; string, required) — Compliance Status.
          - one of `"compliant"`, `"noncompliant"`, `"unknown"`, `"notapplicable"`, `"ingraceperiod"`, `"error"`, `"conflict"`, `"configmanager"` · example: `"compliant"`
        - `connection_id` (`teams-devices_intune_input_request.connection_id`; string, required) — Posture Integration ID.
          - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
      - `teams-devices_kolide_input_request`
        - `connection_id` (`teams-devices_kolide_input_request.connection_id`; string, required) — Posture Integration ID.
          - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
        - `auth_state` (`teams-devices_kolide_input_request.auth_state`; array of string, optional) — The set of Kolide device authentication states that pass the posture check. Device must match one of the specified states.
          - one of `"Good"`, `"Notified"`, `"Will Block"`, `"Blocked"` · example: `["Good","Notified"]`
        - `countOperator` (`teams-devices_kolide_input_request.countOperator`; string, optional) — Count Operator.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
        - `issue_count` (`teams-devices_kolide_input_request.issue_count`; string, optional) — The Number of Issues.
          - example: `"1"`
      - `teams-devices_tanium_input_request`
        - `connection_id` (`teams-devices_tanium_input_request.connection_id`; string, required) — Posture Integration ID.
          - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
        - `eid_last_seen` (`teams-devices_tanium_input_request.eid_last_seen`; string, optional) — For more details on eid last seen, refer to the Tanium documentation.
          - example: `"2023-07-20T23:16:32Z"`
        - `operator` (`teams-devices_tanium_input_request.operator`; string, optional) — Operator to evaluate risk_level or eid_last_seen.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
        - `risk_level` (`teams-devices_tanium_input_request.risk_level`; string, optional) — For more details on risk level, refer to the Tanium documentation.
          - one of `"low"`, `"medium"`, `"high"`, `"critical"` · example: `"low"`
        - `scoreOperator` (`teams-devices_tanium_input_request.scoreOperator`; string, optional) — Score Operator.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
        - `total_score` (`teams-devices_tanium_input_request.total_score`; number, optional) — For more details on total score, refer to the Tanium documentation.
          - example: `1`
      - `teams-devices_sentinelone_s2s_input_request`
        - `connection_id` (`teams-devices_sentinelone_s2s_input_request.connection_id`; string, required) — Posture Integration ID.
          - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
        - `active_threats` (`teams-devices_sentinelone_s2s_input_request.active_threats`; number, optional) — The Number of active threats.
          - example: `1`
        - `infected` (`teams-devices_sentinelone_s2s_input_request.infected`; boolean, optional) — Whether device is infected.
          - example: `true`
        - `is_active` (`teams-devices_sentinelone_s2s_input_request.is_active`; boolean, optional) — Whether device is active.
          - example: `true`
        - `network_status` (`teams-devices_sentinelone_s2s_input_request.network_status`; string, optional) — Network status of device.
          - one of `"connected"`, `"disconnected"`, `"disconnecting"`, `"connecting"` · example: `"connected"`
        - `operational_state` (`teams-devices_sentinelone_s2s_input_request.operational_state`; string, optional) — Agent operational state.
          - one of `"na"`, `"partially_disabled"`, `"auto_fully_disabled"`, `"fully_disabled"`, `"auto_partially_disabled"`, `"disabled_error"`, `"db_corruption"`
        - `operator` (`teams-devices_sentinelone_s2s_input_request.operator`; string, optional) — Operator.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
      - `teams-devices_custom_s2s_input_request`
        - `connection_id` (`teams-devices_custom_s2s_input_request.connection_id`; string, required) — Posture Integration ID.
          - example: `"bc7cbfbb-600a-42e4-8a23-45b5e85f804f"`
        - `operator` (`teams-devices_custom_s2s_input_request.operator`; string, required) — Operator.
          - one of `"<"`, `"<="`, `">"`, `">="`, `"=="` · example: `">"`
        - `score` (`teams-devices_custom_s2s_input_request.score`; number, required) — A value between 0-100 assigned to devices set by the 3rd party posture provider.
          - example: `100`
  - `match` (`device-posture-rules-update-device-posture-rule.response.200.result.match`; array of object, optional) — The conditions that the client must match to run the rule.
    - `platform` (`device-posture-rules-update-device-posture-rule.response.200.result.match.platform`; string, optional)
      - one of `"windows"`, `"mac"`, `"linux"`, `"android"`, `"ios"`, `"chromeos"` · example: `"windows"`
  - `name` (`device-posture-rules-update-device-posture-rule.response.200.result.name`; string, optional) — The name of the device posture rule.
    - example: `"Admin Serial Numbers"`
  - `schedule` (`device-posture-rules-update-device-posture-rule.response.200.result.schedule`; string, optional) — Polling frequency for the WARP client posture check. Default: `5m` (poll every five minutes). Minimum: `1m`.
    - example: `"1h"`
  - `type` (`device-posture-rules-update-device-posture-rule.response.200.result.type`; string, optional) — The type of device posture rule.
    - one of `"file"`, `"application"`, `"tanium"`, `"gateway"`, `"warp"`, `"disk_encryption"`, `"serial_number"`, `"sentinelone"`, `"carbonblack"`, `"firewall"`, `"os_version"`, `"domain_joined"`, `"client_certificate"`, `"client_certificate_v2"`, `"antivirus"`, `"unique_client_id"`, `"kolide"`, `"tanium_s2s"`, `"crowdstrike_s2s"`, `"intune"`, `"workspace_one"`, `"sentinelone_s2s"`, `"custom_s2s"` · example: `"file"`
- `success` (`device-posture-rules-update-device-posture-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update a device posture rule response failure.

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

- `errors` (`device-posture-rules-update-device-posture-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-posture-rules-update-device-posture-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-posture-rules-update-device-posture-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-posture-rules-update-device-posture-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/rules/methods/update/index.md
