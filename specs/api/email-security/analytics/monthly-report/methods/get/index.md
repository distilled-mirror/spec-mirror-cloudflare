---
title: "Get monthly report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get monthly report

Path: API Reference › Email Security › Analytics › Monthly Report

`GET /accounts/{account_id}/email-security/analytics/monthly_report`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/analytics/monthly_report`

Returns an aggregated monthly email security report including detections, dispositions, and policy activity for the trailing 12 months.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_monthly_report.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf email-security analytics monthly-report get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/analytics/monthly_report \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Monthly report for the trailing 12 months.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "by_month": {
      "property1": [
        {
          "disposition": "string",
          "total": 0
        }
      ],
      "property2": [
        {
          "disposition": "string",
          "total": 0
        }
      ]
    }
  }
}
```

- `errors` (`email_security_get_monthly_report.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_monthly_report.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_monthly_report.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_monthly_report.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_monthly_report.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_monthly_report.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_monthly_report.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_monthly_report.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_monthly_report.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_monthly_report.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_monthly_report.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_monthly_report.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_monthly_report.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_monthly_report.response.200.result`; object, optional)
  - `by_month` (`email_security_get_monthly_report.response.200.result.by_month`; map of array\<object\>, optional) — A map of month (YYYY-MM) to the disposition counts recorded for that month.

### 4XX

Client error.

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

- `errors` (`email_security_get_monthly_report.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_monthly_report.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_monthly_report.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_monthly_report.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/analytics/monthly-report/methods/get/index.md
