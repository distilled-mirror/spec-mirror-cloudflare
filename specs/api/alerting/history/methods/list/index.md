---
title: "List History"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List History

Path: API Reference › Alerting › History

`GET /accounts/{account_id}/alerting/v3/history`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/history`

Gets a list of history records for notifications sent to an account. The records are displayed for last `x` number of days based on the zone plan (free = 30, pro = 30, biz = 30, ent = 90).

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Zero Trust: PII Read`, `Notifications Write`, `Notifications Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-history-list-history.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `per_page` (`notification-history-list-history.query.per_page`; number, optional) — Number of items per page.
  - maximum: `1000` · minimum: `5` · default: `25`
- `before` (`notification-history-list-history.query.before`; string, optional) — Limit the returned results to history records older than the specified date. This must be a timestamp that conforms to RFC3339.
  - format: `date-time` · example: `"2022-05-20T20:29:58.679897Z"`
- `page` (`notification-history-list-history.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `since` (`notification-history-list-history.query.since`; string, optional) — Limit the returned results to history records newer than the specified date. This must be a timestamp that conforms to RFC3339.
  - format: `date-time` · example: `"2022-05-19T20:29:58.679897Z"`

## Code samples

### cf CLI

```cf
cf alerting history list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const history of client.alerting.history.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(history.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.alerting.history.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/alerting"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Alerting.History.List(context.TODO(), alerting.HistoryListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List History response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
    {
      "alert_body": {
        "data": {
          "custom_csr_id": "",
          "expires_on": null,
          "hosts": [],
          "id": "11111111111",
          "issuer": "",
          "method": "txt",
          "serial_number": "",
          "settings": null,
          "signature": "",
          "status": "",
          "type": "",
          "uploaded_on": null,
          "validation_errors": [],
          "validation_records": [
            {
              "cname": "",
              "cname_target": "",
              "emails": [],
              "http_body": "",
              "http_url": "",
              "txt_name": "_acme-challenge.example.com",
              "txt_value": "11111111111"
            }
          ]
        },
        "metadata": {
          "account": null,
          "event": {
            "created_at": null,
            "id": "",
            "type": "ssl.certificate.validation.failed"
          },
          "zone": {
            "id": "11111111111"
          }
        }
      },
      "alert_type": "universal_ssl_event_type",
      "description": "Universal Certificate validation status, issuance, renewal, and expiration notices.",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "mechanism": "test@example.com",
      "mechanism_type": "email",
      "name": "SSL Notification Event Policy",
      "policy_id": "35040955-3102-4710-938c-0f4eaf736e25",
      "sent": "2021-10-08T17:52:17.571336Z"
    }
  ]
}
```

- `errors` (`notification-history-list-history.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-history-list-history.response.200.errors.message`; string, required)
  - `code` (`notification-history-list-history.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-history-list-history.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-history-list-history.response.200.messages.message`; string, required)
  - `code` (`notification-history-list-history.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-history-list-history.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`notification-history-list-history.response.200.result_info`; object, optional)
  - example: `{"count":1,"page":1,"per_page":20}`
- `result` (`notification-history-list-history.response.200.result`; array of object, optional)
  - example: `[{"alert_body":{"data":{"custom_csr_id":"","expires_on":null,"hosts":[],"id":"11111111111","issuer":"","method":"txt","serial_number":"","settings":null,"signature":"","status":"","type":"","uploaded_on":null,"validation_errors":[],"validation_records":[{"cname":"","cname_target":"","emails":[],"http_body":"","http_url":"","txt_name":"_acme-challenge.example.com","txt_value":"11111111111"}]},"metadata":{"account":null,"event":{"created_at":null,"id":"","type":"ssl.certificate.validation.failed"},"zone":{"id":"11111111111"}}},"alert_type":"universal_ssl_event_type","description":"Universal Certificate validation status, issuance, renewal, and expiration notices.","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","mechanism":"test@example.com","mechanism_type":"email","name":"SSL Notification Event Policy","policy_id":"35040955-3102-4710-938c-0f4eaf736e25","sent":"2021-10-08T17:52:17.571336Z"}]`
  - `alert_body` (`notification-history-list-history.response.200.result.alert_body`; string, optional) — Message body included in the notification sent.
    - example: `"SSL certificate has expired"`
  - `alert_type` (`notification-history-list-history.response.200.result.alert_type`; string, optional) — Type of notification that has been dispatched.
    - example: `"universal_ssl_event_type"`
  - `description` (`notification-history-list-history.response.200.result.description`; string, optional) — Description of the notification policy (if present).
    - example: `"Universal Certificate validation status, issuance, renewal, and expiration notices"`
  - `id` (`notification-history-list-history.response.200.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
  - `mechanism` (`notification-history-list-history.response.200.result.mechanism`; string, optional) — The mechanism to which the notification has been dispatched.
    - example: `"test@example.com"`
  - `mechanism_type` (`notification-history-list-history.response.200.result.mechanism_type`; string, optional) — The type of mechanism to which the notification has been dispatched. This can be email/pagerduty/webhook based on the mechanism configured.
    - one of `"email"`, `"pagerduty"`, `"webhook"` · example: `"email"`
  - `name` (`notification-history-list-history.response.200.result.name`; string, optional) — Name of the policy.
    - example: `"SSL Notification Event Policy"`
  - `policy_id` (`notification-history-list-history.response.200.result.policy_id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `sent` (`notification-history-list-history.response.200.result.sent`; string, optional) — Timestamp of when the notification was dispatched in ISO 8601 format.
    - format: `date-time` · example: `"2021-10-08T17:52:17.571336Z"`

### 4XX

List History response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
    {
      "alert_body": {
        "data": {
          "custom_csr_id": "",
          "expires_on": null,
          "hosts": [],
          "id": "11111111111",
          "issuer": "",
          "method": "txt",
          "serial_number": "",
          "settings": null,
          "signature": "",
          "status": "",
          "type": "",
          "uploaded_on": null,
          "validation_errors": [],
          "validation_records": [
            {
              "cname": "",
              "cname_target": "",
              "emails": [],
              "http_body": "",
              "http_url": "",
              "txt_name": "_acme-challenge.example.com",
              "txt_value": "11111111111"
            }
          ]
        },
        "metadata": {
          "account": null,
          "event": {
            "created_at": null,
            "id": "",
            "type": "ssl.certificate.validation.failed"
          },
          "zone": {
            "id": "11111111111"
          }
        }
      },
      "alert_type": "universal_ssl_event_type",
      "description": "Universal Certificate validation status, issuance, renewal, and expiration notices.",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "mechanism": "test@example.com",
      "mechanism_type": "email",
      "name": "SSL Notification Event Policy",
      "policy_id": "35040955-3102-4710-938c-0f4eaf736e25",
      "sent": "2021-10-08T17:52:17.571336Z"
    }
  ]
}
```

- `errors` (`notification-history-list-history.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-history-list-history.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-history-list-history.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result_info` (`notification-history-list-history.response.4XX.result_info`; object, optional)
  - example: `{"count":1,"page":1,"per_page":20}`
- `result` (`notification-history-list-history.response.4XX.result`; array of object, optional)
  - example: `[{"alert_body":{"data":{"custom_csr_id":"","expires_on":null,"hosts":[],"id":"11111111111","issuer":"","method":"txt","serial_number":"","settings":null,"signature":"","status":"","type":"","uploaded_on":null,"validation_errors":[],"validation_records":[{"cname":"","cname_target":"","emails":[],"http_body":"","http_url":"","txt_name":"_acme-challenge.example.com","txt_value":"11111111111"}]},"metadata":{"account":null,"event":{"created_at":null,"id":"","type":"ssl.certificate.validation.failed"},"zone":{"id":"11111111111"}}},"alert_type":"universal_ssl_event_type","description":"Universal Certificate validation status, issuance, renewal, and expiration notices.","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","mechanism":"test@example.com","mechanism_type":"email","name":"SSL Notification Event Policy","policy_id":"35040955-3102-4710-938c-0f4eaf736e25","sent":"2021-10-08T17:52:17.571336Z"}]`
  - `alert_body` (`notification-history-list-history.response.4XX.result.alert_body`; string, optional) — Message body included in the notification sent.
    - example: `"SSL certificate has expired"`
  - `alert_type` (`notification-history-list-history.response.4XX.result.alert_type`; string, optional) — Type of notification that has been dispatched.
    - example: `"universal_ssl_event_type"`
  - `description` (`notification-history-list-history.response.4XX.result.description`; string, optional) — Description of the notification policy (if present).
    - example: `"Universal Certificate validation status, issuance, renewal, and expiration notices"`
  - `id` (`notification-history-list-history.response.4XX.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
  - `mechanism` (`notification-history-list-history.response.4XX.result.mechanism`; string, optional) — The mechanism to which the notification has been dispatched.
    - example: `"test@example.com"`
  - `mechanism_type` (`notification-history-list-history.response.4XX.result.mechanism_type`; string, optional) — The type of mechanism to which the notification has been dispatched. This can be email/pagerduty/webhook based on the mechanism configured.
    - one of `"email"`, `"pagerduty"`, `"webhook"` · example: `"email"`
  - `name` (`notification-history-list-history.response.4XX.result.name`; string, optional) — Name of the policy.
    - example: `"SSL Notification Event Policy"`
  - `policy_id` (`notification-history-list-history.response.4XX.result.policy_id`; string, optional) — The unique identifier of a notification policy
    - maxLength: `32` · example: `"0da2b59ef118439d8097bdfb215203c9"`
  - `sent` (`notification-history-list-history.response.4XX.result.sent`; string, optional) — Timestamp of when the notification was dispatched in ISO 8601 format.
    - format: `date-time` · example: `"2021-10-08T17:52:17.571336Z"`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/history/methods/list/index.md
