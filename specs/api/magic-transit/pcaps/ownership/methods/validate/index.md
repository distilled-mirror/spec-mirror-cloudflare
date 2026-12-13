---
title: "Validate buckets for full packet captures"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate buckets for full packet captures

Path: API Reference › Magic Transit › PCAPs › Ownership

`POST /accounts/{account_id}/pcaps/ownership/validate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pcaps/ownership/validate`

Validates buckets added to the packet captures API.

Accepted token permissions (at least one required): `Magic Firewall Packet Captures - Write PCAPs API`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `destination_conf` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.destination_conf`; string, required) — The full URI for the bucket. This field only applies to `full` packet captures.
  - example: `"s3://pcaps-bucket?region=us-east-1"`
- `ownership_challenge` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.ownership_challenge`; string, required) — The ownership challenge filename stored in the bucket.
  - example: `"ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt"`

## Example request

```json
{
  "destination_conf": "s3://pcaps-bucket?region=us-east-1",
  "ownership_challenge": "ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit pcaps ownership validate \
    --destination-conf <destination-conf> \
    --ownership-challenge <ownership-challenge>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pcaps/ownership/validate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"destination_conf":"s3://pcaps-bucket?region=us-east-1","ownership_challenge":"ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ownership = await client.magicTransit.pcaps.ownership.validate({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  destination_conf: 's3://pcaps-bucket?region=us-east-1',
  ownership_challenge: 'ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt',
});

console.log(ownership.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ownership = client.magic_transit.pcaps.ownership.validate(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    destination_conf="s3://pcaps-bucket?region=us-east-1",
    ownership_challenge="ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt",
)
print(ownership.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  ownership, err := client.MagicTransit.PCAPs.Ownership.Validate(context.TODO(), magic_transit.PCAPOwnershipValidateParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    DestinationConf: cloudflare.F("s3://pcaps-bucket?region=us-east-1"),
    OwnershipChallenge: cloudflare.F("ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ownership.ID)
}

```

## Responses

### 200

Validate buckets for full packet captures response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "destination_conf": "s3://pcaps-bucket?region=us-east-1",
    "filename": "ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt",
    "id": "9883874ecac311ec8475433579a6bf5f",
    "status": "success",
    "submitted": "2020-01-01T08:00:00Z",
    "validated": "2020-01-01T08:00:00Z"
  },
  "success": true
}
```

- `errors` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.errors.message`; string, required)
- `messages` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.messages.message`; string, required)
- `result` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.result`; object, required)
  - `destination_conf` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.result.destination_conf`; string, required) — The full URI for the bucket. This field only applies to `full` packet captures.
    - example: `"s3://pcaps-bucket?region=us-east-1"`
  - `filename` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.result.filename`; string, required) — The ownership challenge filename stored in the bucket.
    - example: `"ownership-challenge-9883874ecac311ec8475433579a6bf5f.txt"`
  - `id` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.result.id`; string, required) — The bucket ID associated with the packet captures API.
    - maxLength: `32` · minLength: `32` · example: `"9883874ecac311ec8475433579a6bf5f"`
  - `status` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.result.status`; string, required) — The status of the ownership challenge. Can be pending, success or failed.
    - one of `"pending"`, `"success"`, `"failed"` · example: `"success"`
  - `submitted` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.result.submitted`; string, required) — The RFC 3339 timestamp when the bucket was added to packet captures API.
    - example: `"2020-01-01T08:00:00Z"`
  - `validated` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.result.validated`; string, optional) — The RFC 3339 timestamp when the bucket was validated.
    - example: `"2020-01-01T08:00:00Z"`
- `success` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Validate buckets for full packet captures response failure (client error).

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

- `errors` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.4XX.messages`; array of object, optional)
  - example: `[]`

### 5XX

Validate buckets for full packet captures response failure (server error).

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

- `errors` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`magic-pcap-collection-validate-buckets-for-full-packet-captures.response.5XX.messages`; array of object, optional)
  - example: `[]`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/pcaps/ownership/methods/validate/index.md
