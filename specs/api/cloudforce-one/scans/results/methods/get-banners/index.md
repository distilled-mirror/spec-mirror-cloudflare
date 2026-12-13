---
title: "Get the Latest Banner Grab Result"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the Latest Banner Grab Result

Path: API Reference › Cloudforce One › Scans › Results

`GET /accounts/{account_id}/cloudforce-one/banner/{config_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/banner/{config_id}`

Retrieves the latest banner grab results for a Cloudforce One scan configuration, including service banners from open ports.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_GetBanners.path.account_id`; string, required) — Defines the Account ID.
- `config_id` (`get_GetBanners.path.config_id`; string, required) — Defines the Config ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one scans results get-banners <config-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/banner/$CONFIG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns Current Banner Grab Result.

#### Example

```json
{
  "errors": [
    "string"
  ],
  "messages": [
    "string"
  ],
  "result": {
    "1.1.1.1": [
      {
        "number": 8080,
        "proto": "tcp",
        "status": "open"
      }
    ]
  },
  "success": true
}
```

- `errors` (`get_GetBanners.response.200.errors`; array of string, required)
- `messages` (`get_GetBanners.response.200.messages`; array of string, required)
- `result` (`get_GetBanners.response.200.result`; object, required)
  - `1.1.1.1` (`get_GetBanners.response.200.result.1.1.1.1`; array of object, required)
    - `number` (`get_GetBanners.response.200.result.1.1.1.1.number`; number, optional)
      - example: `8080`
    - `proto` (`get_GetBanners.response.200.result.1.1.1.1.proto`; string, optional)
      - example: `"tcp"`
    - `status` (`get_GetBanners.response.200.result.1.1.1.1.status`; string, optional)
      - example: `"open"`
- `success` (`get_GetBanners.response.200.success`; boolean, required)

### 4XX

Get the Latest Banner Grab Result failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10433,
      "message": "request error"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`get_GetBanners.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`get_GetBanners.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`get_GetBanners.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get_GetBanners.response.4XX.messages.message`; string, required)
  - `documentation_url` (`get_GetBanners.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`get_GetBanners.response.4XX.messages.source`; object, optional)
    - `pointer` (`get_GetBanners.response.4XX.messages.source.pointer`; string, optional)
- `success` (`get_GetBanners.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/scans/results/methods/get-banners/index.md
