---
title: "Download command output file"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download command output file

Path: API Reference › Zero Trust › DEX › Commands › Results

`GET /accounts/{account_id}/dex/commands/{command_id}/downloads/{filename}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/commands/{command_id}/downloads/{filename}`

Downloads artifacts for an executed command. Bulk downloads are not supported

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`get-commands-command-id-downloads-filename.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `command_id` (`get-commands-command-id-downloads-filename.path.command_id`; string, required) — Unique identifier for command.
  - example: `"5758fefe-ae7e-4538-a39b-1fef6abcb909"`
- `filename` (`get-commands-command-id-downloads-filename.path.filename`; string, required) — The name of the file to be downloaded, including the `.zip` extension.

## Code samples

### cf CLI

```cf
cf zero-trust dex commands results get <filename> \
    --command-id <command-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/commands/$COMMAND_ID/downloads/$FILENAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const download = await client.zeroTrust.dex.commands.downloads.get('filename', {
  account_id: '01a7362d577a6c3019a474fd6f485823',
  command_id: '5758fefe-ae7e-4538-a39b-1fef6abcb909',
});

console.log(download);

const content = await download.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
download = client.zero_trust.dex.commands.downloads.get(
    filename="filename",
    account_id="01a7362d577a6c3019a474fd6f485823",
    command_id="5758fefe-ae7e-4538-a39b-1fef6abcb909",
)
print(download)
content = download.read()
print(content)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  download, err := client.ZeroTrust.DEX.Commands.Downloads.Get(
    context.TODO(),
    "5758fefe-ae7e-4538-a39b-1fef6abcb909",
    "filename",
    zero_trust.DEXCommandDownloadGetParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", download)
}

```

## Responses

### 200

Get command artifacts response.

#### Example

```text
string
```

Headers:

- `Accept-Ranges` (`get-commands-command-id-downloads-filename.response.200.header.Accept-Ranges`; string, optional) — Indicates that the file supports byte-range requests.
  - example: `"bytes"`
- `Content-Disposition` (`get-commands-command-id-downloads-filename.response.200.header.Content-Disposition`; string, optional) — Indicates that the file should be treated as an attachment for downloading
  - example: `"attachment; filename*=example.zip"`
- `Content-Encoding` (`get-commands-command-id-downloads-filename.response.200.header.Content-Encoding`; string, optional) — Specifies the encoding of the file content, if any.
  - example: `"gzip"`
- `Content-Length` (`get-commands-command-id-downloads-filename.response.200.header.Content-Length`; integer, optional) — The size of the file in bytes.
- `ETag` (`get-commands-command-id-downloads-filename.response.200.header.ETag`; string, optional) — The entity tag of the file for cache validation.
  - example: `"34f9b5e9c8a6"`
- `Last-Modified` (`get-commands-command-id-downloads-filename.response.200.header.Last-Modified`; string, optional) — The last modification date of the file.
  - format: `date-time` · example: `"Wed, 21 Oct 2023 07:28:00 GMT"`

#### Body (application/zip)

Type: `string`

- format: `binary`

### 4XX

Get downloaded commands failure response.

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

- `errors` (`get-commands-command-id-downloads-filename.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-commands-command-id-downloads-filename.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-commands-command-id-downloads-filename.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-commands-command-id-downloads-filename.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/commands/results/methods/get/index.md
