---
title: "Update device"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update device

Path: API Reference › Zero Trust › Devices

`PATCH /accounts/{account_id}/devices/physical-devices/{device_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/physical-devices/{device_id}`

Updates properties of a WARP device.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `device_id` (`patch-device.path.device_id`; string, required)
- `account_id` (`patch-device.path.account_id`; string, required)

## Request body

_Required._

- `tags` (`patch-device.tags`; map of string, optional) — Replaces all tags assigned to the physical device. An empty object removes all tags.
  - example: `{"environment":"production","fleet":"warehouse"}`

## Example request

```json
{
  "tags": {
    "environment": "production",
    "fleet": "warehouse"
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices update <device-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/physical-devices/$DEVICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"tags":{"environment":"production","fleet":"warehouse"}}'
```

## Responses

### 200

Returns the updated Device.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "active_registrations": 1,
    "client_version": "1.0.0",
    "created_at": "2025-02-14T13:17:00Z",
    "deleted_at": "2025-02-14T13:17:00Z",
    "device_type": "linux",
    "hardware_id": "string",
    "id": "fc9ab6ab-3b94-4319-9941-459462b3d73e",
    "last_seen_at": "2025-02-14T13:17:00Z",
    "last_seen_registration": {
      "policy": {
        "default": true,
        "deleted": true,
        "id": "11ffb86f-3f0c-4306-b4a2-e62f872b166a",
        "name": "string",
        "updated_at": "2025-02-14T13:17:00Z"
      }
    },
    "last_seen_user": {
      "email": "user@example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "name": "John Appleseed"
    },
    "mac_address": "f5:01:73:cf:12:23",
    "manufacturer": "ACME",
    "model": "Mark VII",
    "multiuser": true,
    "name": "My Device",
    "os_version": "string",
    "os_version_extra": "string",
    "public_ip": "1.1.1.1",
    "serial_number": "ABS765ASD8A",
    "tags": {
      "environment": "production",
      "fleet": "warehouse"
    },
    "updated_at": "2025-02-14T13:17:00Z"
  },
  "success": true
}
```

- `errors` (`patch-device.response.200.errors`; array of object, required)
  - `code` (`patch-device.response.200.errors.code`; integer, required)
  - `message` (`patch-device.response.200.errors.message`; string, required)
- `messages` (`patch-device.response.200.messages`; array of object, required)
  - `code` (`patch-device.response.200.messages.code`; integer, required)
  - `message` (`patch-device.response.200.messages.message`; string, required)
- `result` (`patch-device.response.200.result`; object, required) — A WARP Device.
  - `active_registrations` (`patch-device.response.200.result.active_registrations`; integer, required) — The number of active registrations for the device. Active registrations are those which haven't been revoked or deleted.
    - example: `1`
  - `created_at` (`patch-device.response.200.result.created_at`; string, required) — The RFC3339 timestamp when the device was created.
    - example: `"2025-02-14T13:17:00Z"`
  - `id` (`patch-device.response.200.result.id`; string, required) — The unique ID of the device.
    - example: `"fc9ab6ab-3b94-4319-9941-459462b3d73e"`
  - `last_seen_at` (`patch-device.response.200.result.last_seen_at`; string, required, nullable) — The RFC3339 timestamp when the device was last seen.
    - example: `"2025-02-14T13:17:00Z"`
  - `name` (`patch-device.response.200.result.name`; string, required) — The name of the device.
    - example: `"My Device"`
  - `tags` (`patch-device.response.200.result.tags`; map of string, required) — Tags assigned to the device. An empty object if the device has no tags.
    - example: `{"environment":"production","fleet":"warehouse"}`
  - `updated_at` (`patch-device.response.200.result.updated_at`; string, required) — The RFC3339 timestamp when the device was last updated.
    - example: `"2025-02-14T13:17:00Z"`
  - `client_version` (`patch-device.response.200.result.client_version`; string, optional, nullable) — Version of the WARP client.
    - example: `"1.0.0"`
  - `deleted_at` (`patch-device.response.200.result.deleted_at`; string, optional, nullable) — The RFC3339 timestamp when the device was deleted.
    - example: `"2025-02-14T13:17:00Z"`
  - `device_type` (`patch-device.response.200.result.device_type`; string, optional, nullable) — The device operating system.
    - example: `"linux"`
  - `hardware_id` (`patch-device.response.200.result.hardware_id`; string, optional, nullable) — A string that uniquely identifies the hardware or virtual machine (VM).
  - `last_seen_registration` (`patch-device.response.200.result.last_seen_registration`; object, optional, nullable) — The last seen registration for the device.
    - `policy` (`patch-device.response.200.result.last_seen_registration.policy`; object, optional, nullable) — A summary of the device profile evaluated for the registration.
      - `default` (`patch-device.response.200.result.last_seen_registration.policy.default`; boolean, required) — Whether the device settings profile is the default profile for the account.
      - `deleted` (`patch-device.response.200.result.last_seen_registration.policy.deleted`; boolean, required) — Whether the device settings profile was deleted.
      - `id` (`patch-device.response.200.result.last_seen_registration.policy.id`; string, required) — The ID of the device settings profile.
        - example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
      - `name` (`patch-device.response.200.result.last_seen_registration.policy.name`; string, required) — The name of the device settings profile.
      - `updated_at` (`patch-device.response.200.result.last_seen_registration.policy.updated_at`; string, required) — The RFC3339 timestamp of when the device settings profile last changed for the registration.
        - example: `"2025-02-14T13:17:00Z"`
  - `last_seen_user` (`patch-device.response.200.result.last_seen_user`; object, optional, nullable) — The last user to use the WARP device.
    - `email` (`patch-device.response.200.result.last_seen_user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`patch-device.response.200.result.last_seen_user.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`patch-device.response.200.result.last_seen_user.name`; string, optional) — The enrolled device user's name.
      - example: `"John Appleseed"`
  - `mac_address` (`patch-device.response.200.result.mac_address`; string, optional, nullable) — The device MAC address.
    - example: `"f5:01:73:cf:12:23"`
  - `manufacturer` (`patch-device.response.200.result.manufacturer`; string, optional, nullable) — The device manufacturer.
    - example: `"ACME"`
  - `model` (`patch-device.response.200.result.model`; string, optional, nullable) — The model name of the device.
    - example: `"Mark VII"`
  - `multiuser` (`patch-device.response.200.result.multiuser`; boolean, optional) — True if this device is in [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/).
    - example: `true`
  - `os_version` (`patch-device.response.200.result.os_version`; string, optional, nullable) — The device operating system version number.
  - `os_version_extra` (`patch-device.response.200.result.os_version_extra`; string, optional, nullable) — Additional operating system version details. For Windows, the UBR (Update Build Revision). For Mac or iOS, the Product Version Extra. For Linux, the distribution name and version.
  - `public_ip` (`patch-device.response.200.result.public_ip`; string, optional, nullable, deprecated) — **Deprecated**: IP information is provided by DEX - see https://developers.cloudflare.com/api/resources/zero_trust/subresources/dex/subresources/fleet_status/subresources/devices/methods/list/
    - example: `"1.1.1.1"`
  - `serial_number` (`patch-device.response.200.result.serial_number`; string, optional, nullable) — The device serial number.
    - example: `"ABS765ASD8A"`
- `success` (`patch-device.response.200.success`; boolean, required) — Whether the API call was successful.

### 409

The device tags were modified concurrently. Retry the request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`patch-device.response.409.errors`; array of object, required)
  - `code` (`patch-device.response.409.errors.code`; integer, required)
  - `message` (`patch-device.response.409.errors.message`; string, required)
- `messages` (`patch-device.response.409.messages`; array of object, required)
  - `code` (`patch-device.response.409.messages.code`; integer, required)
  - `message` (`patch-device.response.409.messages.message`; string, required)
- `result` (`patch-device.response.409.result`; object, required, nullable)
- `success` (`patch-device.response.409.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`patch-device.response.4XX.errors`; array of object, required)
  - `code` (`patch-device.response.4XX.errors.code`; integer, required)
  - `message` (`patch-device.response.4XX.errors.message`; string, required)
- `messages` (`patch-device.response.4XX.messages`; array of object, required)
  - `code` (`patch-device.response.4XX.messages.code`; integer, required)
  - `message` (`patch-device.response.4XX.messages.message`; string, required)
- `result` (`patch-device.response.4XX.result`; object, required, nullable)
- `success` (`patch-device.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/methods/update/index.md
