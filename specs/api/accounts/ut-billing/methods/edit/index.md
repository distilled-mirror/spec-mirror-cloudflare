---
title: "Change Unique Transformations billing setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change Unique Transformations billing setting

Path: API Reference › Accounts › Ut Billing

`PATCH /accounts/{account_id}/settings/ut-billing`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/settings/ut-billing`

Updates the Unique Transformations billing configuration for an account.
When enabled, billing data is directed to the Transformations pipeline.
Note: setting the value to "off" is not permitted once enabled.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-settings-change-ut-billing-setting.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`account-settings-change-ut-billing-setting.value`; string, required) — Enables Unique Transformations billing for the account. Note: once enabled, this setting cannot be set back to "off".
  - one of `"on"`

## Example request

```json
{
  "value": "on"
}
```

## Code samples

### cf CLI

```cf
cf accounts ut-billing edit \
    --value <value>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/settings/ut-billing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"on"}'
```

## Responses

### 200

Change Unique Transformations billing setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "ut_billing",
    "value": "on"
  }
}
```

- `errors` (`account-settings-change-ut-billing-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-change-ut-billing-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-change-ut-billing-setting.response.200.errors.message`; string, required)
- `messages` (`account-settings-change-ut-billing-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-change-ut-billing-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-change-ut-billing-setting.response.200.messages.message`; string, required)
- `success` (`account-settings-change-ut-billing-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`account-settings-change-ut-billing-setting.response.200.result`; object, optional) — Controls Unique Transformations billing for the account.
  - `editable` (`account-settings-change-ut-billing-setting.response.200.result.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
    - one of `true`, `false`
  - `id` (`account-settings-change-ut-billing-setting.response.200.result.id`; string, optional) — ID of the account setting.
    - one of `"ut_billing"` · example: `"ut_billing"`
  - `modified_on` (`account-settings-change-ut-billing-setting.response.200.result.modified_on`; string, optional, nullable) — last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`account-settings-change-ut-billing-setting.response.200.result.value`; string, optional) — Enables Unique Transformations billing for the account. Note: once enabled, this setting cannot be set back to "off".
    - one of `"on"`

### 4XX

Change Unique Transformations billing setting response failure.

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
  "result": {},
  "success": false
}
```

- `errors` (`account-settings-change-ut-billing-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-settings-change-ut-billing-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-settings-change-ut-billing-setting.response.4XX.result`; object, required, nullable)
- `success` (`account-settings-change-ut-billing-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/ut-billing/methods/edit/index.md
