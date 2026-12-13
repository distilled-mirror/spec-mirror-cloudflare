---
title: "Request Trace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Request Trace

Path: API Reference › Request Tracers › Traces

`POST /accounts/{account_id}/request-tracer/trace`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/request-tracer/trace`

Traces a simulated HTTP request through Cloudflare's edge to analyze how rules, settings, and configurations would process the request. Useful for debugging firewall rules, page rules, and other request transformations without sending actual traffic. Supports custom headers, cookies, body content, and geolocation context.

Accepted token permissions (at least one required): `Allow Request Tracer Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-request-tracer-request-trace.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `method` (`account-request-tracer-request-trace.method`; string, required) — HTTP Method of tracing request
  - example: `"PUT"`
- `url` (`account-request-tracer-request-trace.url`; string, required) — URL to which perform tracing request
  - example: `"https://some.zone/some_path"`
- `body` (`account-request-tracer-request-trace.body`; object, optional)
  - `base64` (`account-request-tracer-request-trace.body.base64`; string, optional) — Base64 encoded request body
    - example: `"c29tZV9yZXF1ZXN0X2JvZHk="`
  - `json` (`account-request-tracer-request-trace.body.json`; object, optional) — Arbitrary json as request body
  - `plain_text` (`account-request-tracer-request-trace.body.plain_text`; string, optional) — Request body as plain text
- `context` (`account-request-tracer-request-trace.context`; object, optional) — Additional request parameters
  - `bot_score` (`account-request-tracer-request-trace.context.bot_score`; integer, optional) — Bot score used for evaluating tracing request processing
  - `geoloc` (`account-request-tracer-request-trace.context.geoloc`; object, optional) — Geodata for tracing request
    - `city` (`account-request-tracer-request-trace.context.geoloc.city`; string, optional)
      - example: `"London"`
    - `continent` (`account-request-tracer-request-trace.context.geoloc.continent`; string, optional)
    - `is_eu_country` (`account-request-tracer-request-trace.context.geoloc.is_eu_country`; boolean, optional)
    - `iso_code` (`account-request-tracer-request-trace.context.geoloc.iso_code`; string, optional)
    - `latitude` (`account-request-tracer-request-trace.context.geoloc.latitude`; number, optional)
    - `longitude` (`account-request-tracer-request-trace.context.geoloc.longitude`; number, optional)
    - `postal_code` (`account-request-tracer-request-trace.context.geoloc.postal_code`; string, optional)
    - `region_code` (`account-request-tracer-request-trace.context.geoloc.region_code`; string, optional)
    - `subdivision_2_iso_code` (`account-request-tracer-request-trace.context.geoloc.subdivision_2_iso_code`; string, optional)
    - `timezone` (`account-request-tracer-request-trace.context.geoloc.timezone`; string, optional)
  - `skip_challenge` (`account-request-tracer-request-trace.context.skip_challenge`; boolean, optional) — Whether to skip any challenges for tracing request (e.g.: captcha)
    - example: `true`
  - `threat_score` (`account-request-tracer-request-trace.context.threat_score`; integer, optional) — Threat score used for evaluating tracing request processing
- `cookies` (`account-request-tracer-request-trace.cookies`; map of string, optional) — Cookies added to tracing request
  - example: `{"cookie_name_1":"cookie_value_1","cookie_name_2":"cookie_value_2"}`
- `headers` (`account-request-tracer-request-trace.headers`; map of string, optional) — Headers added to tracing request
  - example: `{"header_name_1":"header_value_1","header_name_2":"header_value_2"}`
- `protocol` (`account-request-tracer-request-trace.protocol`; string, optional) — HTTP Protocol of tracing request
  - example: `"HTTP/1.1"`
- `skip_response` (`account-request-tracer-request-trace.skip_response`; boolean, optional) — Skip sending the request to the Origin server after all rules evaluation

## Example request

```json
{
  "body": {
    "base64": "c29tZV9yZXF1ZXN0X2JvZHk="
  },
  "context": {
    "geoloc": {
      "city": "London"
    },
    "skip_challenge": true
  },
  "cookies": {
    "cookie_name_1": "cookie_value_1",
    "cookie_name_2": "cookie_value_2"
  },
  "headers": {
    "header_name_1": "header_value_1",
    "header_name_2": "header_value_2"
  },
  "method": "PUT",
  "protocol": "HTTP/1.1",
  "url": "https://some.zone/some_path"
}
```

## Code samples

### cf CLI

```cf
cf request-tracers traces create \
    --method <method> \
    --url <url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/request-tracer/trace \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"body":{"base64":"c29tZV9yZXF1ZXN0X2JvZHk="},"context":{"geoloc":{"city":"London"},"skip_challenge":true},"cookies":{"cookie_name_1":"cookie_value_1","cookie_name_2":"cookie_value_2"},"headers":{"header_name_1":"header_value_1","header_name_2":"header_value_2"},"method":"PUT","protocol":"HTTP/1.1","url":"https://some.zone/some_path"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const trace = await client.requestTracers.traces.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  method: 'PUT',
  url: 'https://some.zone/some_path',
  body: { base64: 'c29tZV9yZXF1ZXN0X2JvZHk=' },
  context: {
    geoloc: { city: 'London' },
    skip_challenge: true,
  },
  cookies: { cookie_name_1: 'cookie_value_1', cookie_name_2: 'cookie_value_2' },
  headers: { header_name_1: 'header_value_1', header_name_2: 'header_value_2' },
  protocol: 'HTTP/1.1',
});

console.log(trace.status_code);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
trace = client.request_tracers.traces.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    method="PUT",
    url="https://some.zone/some_path",
    body={
        "base64": "c29tZV9yZXF1ZXN0X2JvZHk="
    },
    context={
        "geoloc": {
            "city": "London"
        },
        "skip_challenge": True,
    },
    cookies={
        "cookie_name_1": "cookie_value_1",
        "cookie_name_2": "cookie_value_2",
    },
    headers={
        "header_name_1": "header_value_1",
        "header_name_2": "header_value_2",
    },
    protocol="HTTP/1.1",
)
print(trace.status_code)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/request_tracers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  trace, err := client.RequestTracers.Traces.New(context.TODO(), request_tracers.TraceNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Method: cloudflare.F("PUT"),
    URL: cloudflare.F("https://some.zone/some_path"),
    Body: cloudflare.F(request_tracers.TraceNewParamsBody{
      Base64: cloudflare.F("c29tZV9yZXF1ZXN0X2JvZHk="),
    }),
    Context: cloudflare.F(request_tracers.TraceNewParamsContext{
      Geoloc: cloudflare.F(request_tracers.TraceNewParamsContextGeoloc{
        City: cloudflare.F("London"),
      }),
      SkipChallenge: cloudflare.F(true),
    }),
    Cookies: cloudflare.F(map[string]string{
    "cookie_name_1": "cookie_value_1",
    "cookie_name_2": "cookie_value_2",
    }),
    Headers: cloudflare.F(map[string]string{
    "header_name_1": "header_value_1",
    "header_name_2": "header_value_2",
    }),
    Protocol: cloudflare.F("HTTP/1.1"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", trace.StatusCode)
}

```

## Responses

### 200

Request Trace response

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "status_code": 0,
    "trace": [
      {
        "action": "execute",
        "action_parameters": {
          "id": "4814384a9e5d4991b9815dcfc25d2f1f"
        },
        "description": "some rule",
        "expression": "ip.src ne 1.1.1.1",
        "kind": "zone",
        "matched": true,
        "name": "some ruleset name",
        "step_name": "rule_id01",
        "trace": [
          {}
        ],
        "type": "rule"
      }
    ]
  }
}
```

- `errors` (`account-request-tracer-request-trace.response.200.errors`; array of object, required)
  - `code` (`account-request-tracer-request-trace.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-request-tracer-request-trace.response.200.errors.message`; string, required)
- `messages` (`account-request-tracer-request-trace.response.200.messages`; array of object, required)
  - `code` (`account-request-tracer-request-trace.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-request-tracer-request-trace.response.200.messages.message`; string, required)
- `success` (`account-request-tracer-request-trace.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-request-tracer-request-trace.response.200.result`; object, optional) — Trace result with an origin status code
  - `status_code` (`account-request-tracer-request-trace.response.200.result.status_code`; integer, optional) — HTTP Status code of zone response
  - `trace` (`account-request-tracer-request-trace.response.200.result.trace`; array of object, optional)
    - `action` (`account-request-tracer-request-trace.response.200.result.trace.action`; string, optional) — If step type is rule, then action performed by this rule
      - pattern: `^[a-z_]+$` · example: `"execute"`
    - `action_parameters` (`account-request-tracer-request-trace.response.200.result.trace.action_parameters`; object, optional) — If step type is rule, then action parameters of this rule as JSON
      - example: `{"id":"4814384a9e5d4991b9815dcfc25d2f1f"}`
    - `description` (`account-request-tracer-request-trace.response.200.result.trace.description`; string, optional) — If step type is rule or ruleset, the description of this entity
      - example: `"some rule"`
    - `expression` (`account-request-tracer-request-trace.response.200.result.trace.expression`; string, optional) — If step type is rule, then expression used to match for this rule
      - example: `"ip.src ne 1.1.1.1"`
    - `kind` (`account-request-tracer-request-trace.response.200.result.trace.kind`; string, optional) — If step type is ruleset, then kind of this ruleset
      - example: `"zone"`
    - `matched` (`account-request-tracer-request-trace.response.200.result.trace.matched`; boolean, optional) — Whether tracing step affected tracing request/response
      - example: `true`
    - `name` (`account-request-tracer-request-trace.response.200.result.trace.name`; string, optional) — If step type is ruleset, then name of this ruleset
      - example: `"some ruleset name"`
    - `step_name` (`account-request-tracer-request-trace.response.200.result.trace.step_name`; string, optional) — Tracing step identifying name
      - example: `"rule_id01"`
    - `trace` (`account-request-tracer-request-trace.response.200.result.trace.trace`; array of object, optional)
      - `action` (`account-request-tracer-request-trace.response.200.result.trace.trace.action`; string, optional) — If step type is rule, then action performed by this rule
        - pattern: `^[a-z_]+$` · example: `"execute"`
      - `action_parameters` (`account-request-tracer-request-trace.response.200.result.trace.trace.action_parameters`; object, optional) — If step type is rule, then action parameters of this rule as JSON
        - example: `{"id":"4814384a9e5d4991b9815dcfc25d2f1f"}`
      - `description` (`account-request-tracer-request-trace.response.200.result.trace.trace.description`; string, optional) — If step type is rule or ruleset, the description of this entity
        - example: `"some rule"`
      - `expression` (`account-request-tracer-request-trace.response.200.result.trace.trace.expression`; string, optional) — If step type is rule, then expression used to match for this rule
        - example: `"ip.src ne 1.1.1.1"`
      - `kind` (`account-request-tracer-request-trace.response.200.result.trace.trace.kind`; string, optional) — If step type is ruleset, then kind of this ruleset
        - example: `"zone"`
      - `matched` (`account-request-tracer-request-trace.response.200.result.trace.trace.matched`; boolean, optional) — Whether tracing step affected tracing request/response
        - example: `true`
      - `name` (`account-request-tracer-request-trace.response.200.result.trace.trace.name`; string, optional) — If step type is ruleset, then name of this ruleset
        - example: `"some ruleset name"`
      - `step_name` (`account-request-tracer-request-trace.response.200.result.trace.trace.step_name`; string, optional) — Tracing step identifying name
        - example: `"rule_id01"`
      - `trace` (`account-request-tracer-request-trace.response.200.result.trace.trace.trace`; request-tracer\_trace (array), optional)
      - `type` (`account-request-tracer-request-trace.response.200.result.trace.trace.type`; string, optional) — Tracing step type
        - example: `"rule"`
    - `type` (`account-request-tracer-request-trace.response.200.result.trace.type`; string, optional) — Tracing step type
      - example: `"rule"`

### 4XX

Request Trace response failure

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

- `errors` (`account-request-tracer-request-trace.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-request-tracer-request-trace.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-request-tracer-request-trace.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-request-tracer-request-trace.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/request-tracers/traces/methods/create/index.md
