---
title: "Update IPFS Universal Path Gateway Content List"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update IPFS Universal Path Gateway Content List

Path: API Reference › Web3 › Hostnames › IPFS Universal Paths › Content Lists

`PUT /zones/{zone_id}/web3/hostnames/{identifier}/ipfs_universal_path/content_list`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/web3/hostnames/{identifier}/ipfs_universal_path/content_list`

Updates the IPFS Universal Path Gateway content list for a Web3 hostname.

Accepted token permissions (at least one required): `Web3 Hostnames Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.path.identifier`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.path.zone_id`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `action` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.action`; string, required) — Behavior of the content list.
  - one of `"block"` · example: `"block"`
- `entries` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.entries`; array of object, required) — Provides content list entries.
  - `content` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.entries.content`; string, optional) — Specify the CID or content path of content to block.
    - maxLength: `500` · example: `"QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB"`
  - `description` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.entries.description`; string, optional) — Specify an optional description of the content list entry.
    - maxLength: `500` · example: `"this is my content list entry"`
  - `type` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.entries.type`; string, optional) — Specify the type of content list entry to block.
    - one of `"cid"`, `"content_path"` · example: `"cid"`

## Example request

```json
{
  "action": "block",
  "entries": [
    {
      "content": "QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB",
      "description": "this is my content list entry",
      "type": "cid"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf web3 hostnames ipfs-universal-paths content-lists update <identifier> \
    --action <action> \
    --entries <entries>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/web3/hostnames/$IDENTIFIER/ipfs_universal_path/content_list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"block","entries":[{}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const contentList = await client.web3.hostnames.ipfsUniversalPaths.contentLists.update(
  '023e105f4ecef8ad9ca31a8372d0c353',
  {
    zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
    action: 'block',
    entries: [{}],
  },
);

console.log(contentList.action);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
content_list = client.web3.hostnames.ipfs_universal_paths.content_lists.update(
    identifier="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    action="block",
    entries=[{}],
)
print(content_list.action)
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
  contentList, err := client.Web3.Hostnames.IPFSUniversalPaths.ContentLists.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    web3.HostnameIPFSUniversalPathContentListUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Action: cloudflare.F(web3.HostnameIPFSUniversalPathContentListUpdateParamsActionBlock),
      Entries: cloudflare.F([]web3.HostnameIPFSUniversalPathContentListUpdateParamsEntry{web3.HostnameIPFSUniversalPathContentListUpdateParamsEntry{

      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", contentList.Action)
}

```

## Responses

### 200

Update IPFS Universal Path Gateway Content List response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "action": "block"
  },
  "success": true,
  "result_info": {}
}
```

- `errors` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.errors.message`; string, required)
- `messages` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.messages.message`; string, required)
- `result` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.result`; object, required)
  - `action` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.result.action`; string, optional) — Behavior of the content list.
    - one of `"block"` · example: `"block"`
- `success` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.200.result_info`; any of, optional) — Provides the API response.
  - any of the following: `object`, `string`

### 4XX

Update IPFS Universal Path Gateway Content List error response (4XX).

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

- `errors` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.4XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Update IPFS Universal Path Gateway Content List response failure.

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

- `errors` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-update-ipfs-universal-path-gateway-content-list.response.5XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web3/hostnames/ipfs-universal-paths/content-lists/methods/update/index.md
