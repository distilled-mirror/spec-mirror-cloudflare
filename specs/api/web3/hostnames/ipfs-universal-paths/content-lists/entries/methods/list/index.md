---
title: "List IPFS Universal Path Gateway Content List Entries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List IPFS Universal Path Gateway Content List Entries

Path: API Reference › Web3 › Hostnames › IPFS Universal Paths › Content Lists › Entries

`GET /zones/{zone_id}/web3/hostnames/{identifier}/ipfs_universal_path/content_list/entries`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/web3/hostnames/{identifier}/ipfs_universal_path/content_list/entries`

Lists entries in an IPFS Universal Path Gateway content list.

Accepted token permissions (at least one required): `Web3 Hostnames Write`, `Web3 Hostnames Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.path.identifier`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.path.zone_id`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf web3 hostnames ipfs-universal-paths content-lists entries list \
    --identifier <identifier>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/web3/hostnames/$IDENTIFIER/ipfs_universal_path/content_list/entries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const entries = await client.web3.hostnames.ipfsUniversalPaths.contentLists.entries.list(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(entries.entries);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
entries = client.web3.hostnames.ipfs_universal_paths.content_lists.entries.list(
    identifier="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(entries.entries)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/web3"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  entries, err := client.Web3.Hostnames.IPFSUniversalPaths.ContentLists.Entries.List(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    web3.HostnameIPFSUniversalPathContentListEntryListParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", entries.Entries)
}

```

## Responses

### 200

List IPFS Universal Path Gateway Content List Entries response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "entries": [
      {
        "content": "QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB",
        "created_on": "2014-01-01T05:20:00.12345Z",
        "description": "this is my content list entry",
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "modified_on": "2014-01-01T05:20:00.12345Z",
        "type": "cid"
      }
    ]
  },
  "success": true
}
```

- `errors` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.errors.message`; string, required)
- `messages` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.messages.message`; string, required)
- `result` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result`; object, required)
  - `entries` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result.entries`; array of object, optional) — Provides content list entries.
    - `content` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result.entries.content`; string, optional) — Specify the CID or content path of content to block.
      - maxLength: `500` · example: `"QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB"`
    - `created_on` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result.entries.created_on`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `description` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result.entries.description`; string, optional) — Specify an optional description of the content list entry.
      - maxLength: `500` · example: `"this is my content list entry"`
    - `id` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result.entries.id`; string, optional) — Specify the identifier of the hostname.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `modified_on` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result.entries.modified_on`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `type` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.result.entries.type`; string, optional) — Specify the type of content list entry to block.
      - one of `"cid"`, `"content_path"` · example: `"cid"`
- `success` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.200.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

List IPFS Universal Path Gateway Content List Entries error response (4XX).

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

- `errors` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.4XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

List IPFS Universal Path Gateway Content List Entries response failure.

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

- `errors` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-list-ipfs-universal-path-gateway-content-list-entries.response.5XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web3/hostnames/ipfs-universal-paths/content-lists/entries/methods/list/index.md
