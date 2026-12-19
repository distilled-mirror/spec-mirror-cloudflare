---
title: "Get traffic anomaly by UUID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get traffic anomaly by UUID

Path: API Reference › Radar › Traffic Anomalies

`GET /radar/traffic_anomalies/{uuid}`

URL: `https://api.cloudflare.com/client/v4/radar/traffic_anomalies/{uuid}`

Retrieves a single Internet traffic anomaly by UUID.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `uuid` (`radar-get-traffic-anomaly-by-uuid.path.uuid`; string, required) — Traffic anomaly UUID.
  - pattern: `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$` · example: `"b1bcd2c3-4cf0-4dad-b90f-719388bf6460"`

## Query parameters

- `format` (`radar-get-traffic-anomaly-by-uuid.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar traffic-anomalies get <uuid>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/traffic_anomalies/$UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Internet traffic anomaly.

#### Example

```json
{
  "result": {
    "trafficAnomaly": {
      "asnDetails": {
        "asn": "189",
        "location": {
          "code": "US",
          "name": "United States"
        },
        "name": "LUMEN-LEGACY-L3-PARTITION"
      },
      "endDate": "2019-08-24T14:15:22Z",
      "locationDetails": {
        "code": "US",
        "name": "United States"
      },
      "originDetails": {
        "name": "us-east-1 Amazon Web Services",
        "origin": "amazon-us-east-1"
      },
      "outageId": "1234",
      "startDate": "2023-08-02T23:15:00Z",
      "status": "UNVERIFIED",
      "type": "LOCATION",
      "uuid": "55a57f33-8bc0-4984-b4df-fdaff72df39d",
      "visibleInDataSources": [
        "string"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-traffic-anomaly-by-uuid.response.200.result`; object, required)
  - `trafficAnomaly` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly`; object, required)
    - `asnDetails` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.asnDetails`; object, required, nullable)
      - `asn` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.asnDetails.asn`; string, required)
        - example: `"189"`
      - `location` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.asnDetails.location`; object, required, nullable)
        - `code` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.asnDetails.location.code`; string, required)
          - example: `"US"`
        - `name` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.asnDetails.location.name`; string, required)
          - example: `"United States"`
      - `name` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.asnDetails.name`; string, required, nullable)
        - example: `"LUMEN-LEGACY-L3-PARTITION"`
    - `endDate` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.endDate`; string, required, nullable)
      - format: `date-time`
    - `locationDetails` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.locationDetails`; object, required, nullable)
      - `code` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.locationDetails.code`; string, required)
        - example: `"US"`
      - `name` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.locationDetails.name`; string, required)
        - example: `"United States"`
    - `originDetails` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.originDetails`; object, required, nullable)
      - `name` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.originDetails.name`; string, required, nullable)
        - example: `"us-east-1 Amazon Web Services"`
      - `origin` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.originDetails.origin`; string, required)
        - example: `"amazon-us-east-1"`
    - `outageId` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.outageId`; string, required, nullable) — ID of the published outage this anomaly was confirmed as, if any.
      - example: `"1234"`
    - `startDate` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.startDate`; string, required)
      - format: `date-time` · example: `"2023-08-02T23:15:00Z"`
    - `status` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.status`; string, required) — Verification status: UNVERIFIED (automatically detected, not yet validated by Radar), TP (verified by Radar) or VERIFIED (verified by Radar and a third-party source).
      - example: `"UNVERIFIED"`
    - `type` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.type`; string, required)
      - example: `"LOCATION"`
    - `uuid` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.uuid`; string, required)
      - example: `"55a57f33-8bc0-4984-b4df-fdaff72df39d"`
    - `visibleInDataSources` (`radar-get-traffic-anomaly-by-uuid.response.200.result.trafficAnomaly.visibleInDataSources`; array of string, required, nullable)
- `success` (`radar-get-traffic-anomaly-by-uuid.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-traffic-anomaly-by-uuid.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/traffic-anomalies/methods/get/index.md
