---
title: "Get Basin Catalog credential status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Basin Catalog credential status

Path: API Reference › Basin Catalog › Credentials

`GET /accounts/{account_id}/basin-catalog/{bucket_name}/credential/status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/credential/status`

Check whether the configured catalog credentials are valid, invalid,
or absent by probing authentication against the catalog.

Accepted token permissions (at least one required): `Workers R2 SQL Read`, `Workers R2 Data Catalog Write`, `Workers R2 Data Catalog Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-get-credential-status.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-get-credential-status.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Code samples

### cf CLI

```cf
cf basin-catalog credentials status <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/credential/status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Credential status retrieved successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "status": "valid"
  },
  "success": true
}
```

- `errors` (`basin-get-credential-status.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-get-credential-status.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-get-credential-status.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-get-credential-status.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-get-credential-status.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-get-credential-status.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-get-credential-status.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-get-credential-status.response.200.result`; object, optional)
  - `status` (`basin-get-credential-status.response.200.result.status`; string, required) — Shows the verified credential status probed against the catalog.
    - one of `"valid"`, `"invalid"`, `"absent"` · example: `"valid"`

### 400

Bad request.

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
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-credential-status.response.400.errors`; array of object, optional)
  - `code` (`basin-get-credential-status.response.400.errors.code`; integer, optional)
  - `message` (`basin-get-credential-status.response.400.errors.message`; string, optional)
- `messages` (`basin-get-credential-status.response.400.messages`; array of object, optional)
- `success` (`basin-get-credential-status.response.400.success`; boolean, optional)
  - one of `false`

### 401

Authentication failed.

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
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-credential-status.response.401.errors`; array of object, optional)
  - `code` (`basin-get-credential-status.response.401.errors.code`; integer, optional)
  - `message` (`basin-get-credential-status.response.401.errors.message`; string, optional)
- `messages` (`basin-get-credential-status.response.401.messages`; array of object, optional)
- `success` (`basin-get-credential-status.response.401.success`; boolean, optional)
  - one of `false`

### 403

Forbidden.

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
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-credential-status.response.403.errors`; array of object, optional)
  - `code` (`basin-get-credential-status.response.403.errors.code`; integer, optional)
  - `message` (`basin-get-credential-status.response.403.errors.message`; string, optional)
- `messages` (`basin-get-credential-status.response.403.messages`; array of object, optional)
- `success` (`basin-get-credential-status.response.403.success`; boolean, optional)
  - one of `false`

### 404

Catalog not found.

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
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-credential-status.response.404.errors`; array of object, optional)
  - `code` (`basin-get-credential-status.response.404.errors.code`; integer, optional)
  - `message` (`basin-get-credential-status.response.404.errors.message`; string, optional)
- `messages` (`basin-get-credential-status.response.404.messages`; array of object, optional)
- `success` (`basin-get-credential-status.response.404.success`; boolean, optional)
  - one of `false`

### 500

Internal server error.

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
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-credential-status.response.500.errors`; array of object, optional)
  - `code` (`basin-get-credential-status.response.500.errors.code`; integer, optional)
  - `message` (`basin-get-credential-status.response.500.errors.message`; string, optional)
- `messages` (`basin-get-credential-status.response.500.messages`; array of object, optional)
- `success` (`basin-get-credential-status.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/credentials/methods/status/index.md
