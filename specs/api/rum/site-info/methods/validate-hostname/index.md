---
title: "Validate a Web Analytics site hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate a Web Analytics site hostname

Path: API Reference › RUM › Site Info

`GET /accounts/{account_id}/rum/site_info/validate/{hostname}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/site_info/validate/{hostname}`

Validates that the provided hostname is well-formed, does not contain wildcards, and has a valid TLD. Returns an empty result on success.

Accepted token permissions (at least one required): `Account Settings Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-validate-site-hostname.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `hostname` (`web-analytics-validate-site-hostname.path.hostname`; string, required) — The hostname to validate (e.g. example.com). The `pattern` below validates the hostname's structure (label syntax) only. In addition, the hostname must end in a valid public suffix (TLD). For the list of valid suffixes and how it is used, see the Public Suffix List: https://wiki.mozilla.org/Public_Suffix_List/Use_Cases
  - maxLength: `253` · pattern: `^(([a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9\-]*[a-zA-Z0-9]?)\.){1,}([A-Za-z0-9]|[A-Za-z0-9][A-Za-z0-9\-]*[A-Za-z0-9]?){2,}$` · example: `"example.com"`

## Code samples

### cf CLI

```cf
cf rum site-info validate-hostname <hostname>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/site_info/validate/$HOSTNAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Hostname is valid.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`web-analytics-validate-site-hostname.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-validate-site-hostname.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-validate-site-hostname.response.200.errors.message`; string, required)
- `messages` (`web-analytics-validate-site-hostname.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-validate-site-hostname.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-validate-site-hostname.response.200.messages.message`; string, required)
- `success` (`web-analytics-validate-site-hostname.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-validate-site-hostname.response.200.result`; object, optional) — Empty result object.

### 4XX

Failure response.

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

- `errors` (`web-analytics-validate-site-hostname.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-validate-site-hostname.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-validate-site-hostname.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-validate-site-hostname.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/site-info/methods/validate-hostname/index.md
