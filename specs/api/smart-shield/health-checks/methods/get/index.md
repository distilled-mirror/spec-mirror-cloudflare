---
title: "Health Check Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Health Check Details

Path: API Reference › Smart Shield › Health Checks

`GET /zones/{zone_id}/smart_shield/healthchecks/{healthcheck_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/smart_shield/healthchecks/{healthcheck_id}`

Fetch a single configured health check.

Accepted token permissions (at least one required): `Health Checks Write`, `Health Checks Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `healthcheck_id` (`smart-shield-health-check-details.path.healthcheck_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`smart-shield-health-check-details.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf smart-shield health-checks get <healthcheck-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/smart_shield/healthchecks/$HEALTHCHECK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Health Check Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "address": "www.example.com",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "name": "server-1"
  },
  "success": true
}
```

- `errors` (`smart-shield-health-check-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-health-check-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-health-check-details.response.200.errors.message`; string, required)
- `messages` (`smart-shield-health-check-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-health-check-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-health-check-details.response.200.messages.message`; string, required)
- `result` (`smart-shield-health-check-details.response.200.result`; object, required)
  - `address` (`smart-shield-health-check-details.response.200.result.address`; string, optional) — The hostname or IP address of the origin server to run health checks on.
    - example: `"www.example.com"`
  - `check_regions` (`smart-shield-health-check-details.response.200.result.check_regions`; array of string, optional, nullable) — A list of regions from which to run health checks. Null means Cloudflare will pick a default region.
    - one of `"WNAM"`, `"ENAM"`, `"WEU"`, `"EEU"`, `"NSAM"`, `"SSAM"`, `"OC"`, `"ME"`, `"NAF"`, `"SAF"`, `"IN"`, `"SEAS"`, `"NEAS"`, `"ALL_REGIONS"` · example: `["WEU","ENAM"]`
  - `consecutive_fails` (`smart-shield-health-check-details.response.200.result.consecutive_fails`; integer, optional) — The number of consecutive fails required from a health check before changing the health to unhealthy.
    - default: `1`
  - `consecutive_successes` (`smart-shield-health-check-details.response.200.result.consecutive_successes`; integer, optional) — The number of consecutive successes required from a health check before changing the health to healthy.
    - default: `1`
  - `created_on` (`smart-shield-health-check-details.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`smart-shield-health-check-details.response.200.result.description`; string, optional) — A human-readable description of the health check.
    - example: `"Health check for www.example.com"`
  - `failure_reason` (`smart-shield-health-check-details.response.200.result.failure_reason`; string, optional) — The current failure reason if status is unhealthy.
    - example: `""`
  - `http_config` (`smart-shield-health-check-details.response.200.result.http_config`; object, optional, nullable) — Parameters specific to an HTTP or HTTPS health check.
    - `allow_insecure` (`smart-shield-health-check-details.response.200.result.http_config.allow_insecure`; boolean, optional) — Do not validate the certificate when the health check uses HTTPS.
      - default: `false`
    - `expected_body` (`smart-shield-health-check-details.response.200.result.http_config.expected_body`; string, optional) — A case-insensitive sub-string to look for in the response body. If this string is not found, the origin will be marked as unhealthy.
      - example: `"success"`
    - `expected_codes` (`smart-shield-health-check-details.response.200.result.http_config.expected_codes`; array of string, optional, nullable) — The expected HTTP response codes (e.g. "200") or code ranges (e.g. "2xx" for all codes starting with 2) of the health check.
      - default: `["200"]` · example: `["2xx","302"]`
    - `follow_redirects` (`smart-shield-health-check-details.response.200.result.http_config.follow_redirects`; boolean, optional) — Follow redirects if the origin returns a 3xx status code.
      - default: `false`
    - `header` (`smart-shield-health-check-details.response.200.result.http_config.header`; map of array\<string\>, optional, nullable) — The HTTP request headers to send in the health check. It is recommended you set a Host header by default. The User-Agent header cannot be overridden.
      - example: `{"Host":["example.com"],"X-App-ID":["abc123"]}`
    - `method` (`smart-shield-health-check-details.response.200.result.http_config.method`; string, optional) — The HTTP method to use for the health check.
      - one of `"GET"`, `"HEAD"` · default: `"GET"`
    - `path` (`smart-shield-health-check-details.response.200.result.http_config.path`; string, optional) — The endpoint path to health check against.
      - default: `"/"` · example: `"/health"`
    - `port` (`smart-shield-health-check-details.response.200.result.http_config.port`; integer, optional) — Port number to connect to for the health check. Defaults to 80 if type is HTTP or 443 if type is HTTPS.
      - default: `80`
  - `id` (`smart-shield-health-check-details.response.200.result.id`; string, optional) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `interval` (`smart-shield-health-check-details.response.200.result.interval`; integer, optional) — The interval between each health check. Shorter intervals may give quicker notifications if the origin status changes, but will increase load on the origin as we check from multiple locations.
    - default: `60`
  - `modified_on` (`smart-shield-health-check-details.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`smart-shield-health-check-details.response.200.result.name`; string, optional) — A short name to identify the health check. Only alphanumeric characters, hyphens and underscores are allowed.
    - example: `"server-1"`
  - `retries` (`smart-shield-health-check-details.response.200.result.retries`; integer, optional) — The number of retries to attempt in case of a timeout before marking the origin as unhealthy. Retries are attempted immediately.
    - default: `2`
  - `status` (`smart-shield-health-check-details.response.200.result.status`; string, optional) — The current status of the origin server according to the health check.
    - one of `"unknown"`, `"healthy"`, `"unhealthy"`, `"suspended"` · example: `"healthy"`
  - `suspended` (`smart-shield-health-check-details.response.200.result.suspended`; boolean, optional) — If suspended, no health checks are sent to the origin.
    - default: `false`
  - `tcp_config` (`smart-shield-health-check-details.response.200.result.tcp_config`; object, optional, nullable) — Parameters specific to TCP health check.
    - `method` (`smart-shield-health-check-details.response.200.result.tcp_config.method`; string, optional) — The TCP connection method to use for the health check.
      - one of `"connection_established"` · default: `"connection_established"`
    - `port` (`smart-shield-health-check-details.response.200.result.tcp_config.port`; integer, optional) — Port number to connect to for the health check. Defaults to 80.
      - default: `80`
  - `timeout` (`smart-shield-health-check-details.response.200.result.timeout`; integer, optional) — The timeout (in seconds) before marking the health check as failed.
    - default: `5`
  - `type` (`smart-shield-health-check-details.response.200.result.type`; string, optional) — The protocol to use for the health check. Currently supported protocols are 'HTTP', 'HTTPS' and 'TCP'.
    - default: `"HTTP"` · example: `"HTTPS"`
- `success` (`smart-shield-health-check-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Health Check Details response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "An error occurred."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`smart-shield-health-check-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`smart-shield-health-check-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`smart-shield-health-check-details.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`smart-shield-health-check-details.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/smart-shield/health-checks/methods/get/index.md
