---
title: "Edit IPFS Universal Path Gateway Content List Entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit IPFS Universal Path Gateway Content List Entry

Path: API Reference › Web3 › Hostnames › IPFS Universal Paths › Content Lists › Entries

`PUT /zones/{zone_id}/web3/hostnames/{identifier}/ipfs_universal_path/content_list/entries/{content_list_entry_identifier}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/web3/hostnames/{identifier}/ipfs_universal_path/content_list/entries/{content_list_entry_identifier}`

Updates an IPFS Universal Path Gateway content list entry.

Accepted token permissions (at least one required): `Web3 Hostnames Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `content_list_entry_identifier` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.path.content_list_entry_identifier`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `identifier` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.path.identifier`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.path.zone_id`; string, required) — Specify the identifier of the hostname.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `content` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.content`; string, required) — Specify the CID or content path of content to block.
  - maxLength: `500` · example: `"QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB"`
- `type` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.type`; string, required) — Specify the type of content list entry to block.
  - one of `"cid"`, `"content_path"` · example: `"cid"`
- `description` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.description`; string, optional) — Specify an optional description of the content list entry.
  - maxLength: `500` · example: `"this is my content list entry"`

## Example request

```json
{
  "content": "QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB",
  "description": "this is my content list entry",
  "type": "cid"
}
```

## Code samples

### cf CLI

```cf
cf web3 hostnames ipfs-universal-paths content-lists entries update <content-list-entry-identifier> \
    --identifier <identifier> \
    --content <content> \
    --type <type>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/web3/hostnames/$IDENTIFIER/ipfs_universal_path/content_list/entries/$CONTENT_LIST_ENTRY_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content":"QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB","type":"cid"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const entry = await client.web3.hostnames.ipfsUniversalPaths.contentLists.entries.update(
  '023e105f4ecef8ad9ca31a8372d0c353',
  {
    zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
    identifier: '023e105f4ecef8ad9ca31a8372d0c353',
    content: 'QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB',
    type: 'cid',
  },
);

console.log(entry.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
entry = client.web3.hostnames.ipfs_universal_paths.content_lists.entries.update(
    content_list_entry_identifier="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    identifier="023e105f4ecef8ad9ca31a8372d0c353",
    content="QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB",
    type="cid",
)
print(entry.id)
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
  entry, err := client.Web3.Hostnames.IPFSUniversalPaths.ContentLists.Entries.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    "023e105f4ecef8ad9ca31a8372d0c353",
    web3.HostnameIPFSUniversalPathContentListEntryUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Content: cloudflare.F("QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB"),
      Type: cloudflare.F(web3.HostnameIPFSUniversalPathContentListEntryUpdateParamsTypeCid),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", entry.ID)
}

```

## Responses

### 200

Edit IPFS Universal Path Gateway Content List Entry response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "content": "QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB",
    "created_on": "2014-01-01T05:20:00.12345Z",
    "description": "this is my content list entry",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "type": "cid"
  },
  "success": true,
  "result_info": {}
}
```

- `errors` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.errors.message`; string, required)
- `messages` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.messages.message`; string, required)
- `result` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result`; object, required) — Specify a content list entry to block.
  - `content` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result.content`; string, optional) — Specify the CID or content path of content to block.
    - maxLength: `500` · example: `"QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB"`
  - `created_on` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result.description`; string, optional) — Specify an optional description of the content list entry.
    - maxLength: `500` · example: `"this is my content list entry"`
  - `id` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result.id`; string, optional) — Specify the identifier of the hostname.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `type` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result.type`; string, optional) — Specify the type of content list entry to block.
    - one of `"cid"`, `"content_path"` · example: `"cid"`
- `success` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.200.result_info`; any of, optional) — Provides the API response.
  - any of the following: `object`, `string`

### 4XX

Edit IPFS Universal Path Gateway Content List Entry error response (4XX).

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

- `errors` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.4XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Edit IPFS Universal Path Gateway Content List Entry response failure.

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

- `errors` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web3-hostname-edit-ipfs-universal-path-gateway-content-list-entry.response.5XX.success`; boolean, required) — Specifies whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web3/hostnames/ipfs-universal-paths/content-lists/entries/methods/update/index.md
