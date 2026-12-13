---
title: "Invalidate Cached Content"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Invalidate Cached Content

Path: API Reference › Cache

`POST /zones/{zone_id}/invalidate_cache`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/invalidate_cache`

Marks cached content as stale in every Cloudflare data center and cache tier, including Cache Reserve. The content stays in cache. The next request for it makes Cloudflare revalidate it with your origin, using the `ETag` and `Last-Modified` values it was cached with:

- If your origin answers `304 Not Modified`, Cloudflare serves the cached copy without downloading it again, and `CF-Cache-Status` is `REVALIDATED`.
- If your origin sends a full response, Cloudflare serves and caches the new content, and `CF-Cache-Status` is `EXPIRED`.

With Tiered Cache, each tier revalidates with the tier above it, so a visitor can see `EXPIRED` even when your origin answered `304`.

Until content is revalidated, your `stale-while-revalidate` and `stale-if-error` directives still apply, counted from the time you invalidated it. For example, if your origin fails during revalidation, Cloudflare can keep serving the stale copy for the `stale-if-error` window.

### Invalidate or purge?

- **Invalidate** when content may not have changed, for example after a deploy. Unchanged content costs your origin a `304` instead of a full response. That saving needs an origin that sends `ETag` or `Last-Modified` and answers conditional requests. Otherwise, every revalidation downloads the full response.
- **Purge**, with `POST /zones/{zone_id}/purge_cache`, when content must not be served again, for example content you removed for legal or security reasons.

Invalidating takes the same request bodies as purging, needs the same permission, and counts against the same rate limits. After a broad invalidation, such as `purge_everything`, expect more conditional requests to your origin while visitors request the invalidated content again.

### Choose what to invalidate

Send one of these fields in the request body:

- `files`: specific URLs. If your cache key includes request headers, send each URL with the header values it was cached with.
- `tags`: all content whose `Cache-Tag` response header contains one of the tags.
- `hosts`: all content cached for the hostnames.
- `prefixes`: all content whose URL starts with one of the prefixes.
- `purge_everything`: all cached content in the zone.

### Check the result

A `200` response with `success: true` means Cloudflare accepted the request. To check, request an invalidated URL and confirm that the `CF-Cache-Status` response header is `REVALIDATED` or `EXPIRED`.

### Availability and limits

Rate limits and the number of items you can send in one request depend on your plan. See [Purge cache: availability and limits](https://developers.cloudflare.com/cache/how-to/purge-cache/#availability-and-limits).

Accepted token permissions (at least one required): `Cache Purge`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-invalidate.path.zone_id`; string, required) — The zone ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Any of the following:

- `cache-purge_FlexPurgeByTags`
  - `tags` (`cache-purge_FlexPurgeByTags.tags`; array of string, optional) — Cache tags. Targets all content whose `Cache-Tag` response header contains at least one of these tags. See [Purge cache by cache-tags](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-by-tags/).
    - example: `["product-1234","homepage"]`
- `cache-purge_FlexPurgeByHostnames`
  - `hosts` (`cache-purge_FlexPurgeByHostnames.hosts`; array of string, optional) — Hostnames, such as `www.example.com`. Targets all content cached for these hostnames. See [Purge cache by hostname](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-by-hostname/).
    - example: `["www.example.com","images.example.com"]`
- `cache-purge_FlexPurgeByPrefixes`
  - `prefixes` (`cache-purge_FlexPurgeByPrefixes.prefixes`; array of string, optional) — URL prefixes, each a hostname followed by a path, such as `www.example.com/blog/`. Targets all content whose URL starts with one of these prefixes. Do not include a scheme, query string, or fragment. See [Purge cache by prefix](https://developers.cloudflare.com/cache/how-to/purge-cache/purge_by_prefix/).
    - example: `["www.example.com/blog/","images.example.com/avatars/"]`
- `cache-purge_Everything`
  - `purge_everything` (`cache-purge_Everything.purge_everything`; boolean, optional) — Set to `true` to target all cached content in the zone, or in the environment for the environment endpoints. Must be the only field in the request. See [Purge everything](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-everything/).
    - example: `true`
- `cache-purge_SingleFile`
  - `files` (`cache-purge_SingleFile.files`; array of string, optional) — Full URLs, such as `https://www.example.com/css/styles.css`. Targets the content cached for each URL. If your cache key includes request headers, send objects with `url` and `headers` instead. See [Purge by single-file](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-by-single-file/).
    - example: `["https://www.example.com/css/styles.css","https://www.example.com/js/index.js"]`
- `cache-purge_SingleFileWithUrlAndHeaders`
  - `files` (`cache-purge_SingleFileWithUrlAndHeaders.files`; array of object, optional) — URLs with the request headers your cache key uses. Use this form when your cache key includes request headers, or the visitor's device type, country, or language: send the header values each URL was cached with, such as `CF-Device-Type`, `CF-IPCountry`, or `Accept-Language`. When you send the `Origin` header, include the scheme and hostname. Include the port unless it is the default for the scheme: 80 for `http`, 443 for `https`. See [Purge by single-file](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-by-single-file/).
    - example: `[{"headers":{"Accept-Language":"zh-CN","CF-Device-Type":"desktop","CF-IPCountry":"US"},"url":"https://www.example.com/cat_picture.jpg"},{"headers":{"Accept-Language":"en-US","CF-Device-Type":"mobile","CF-IPCountry":"DE"},"url":"https://www.example.com/dog_picture.jpg"}]`
    - `headers` (`cache-purge_SingleFileWithUrlAndHeaders.files.headers`; map of string, optional) — Request headers and the values the content was cached with.
      - example: `{"CF-Device-Type":"desktop","CF-IPCountry":"US"}`
    - `url` (`cache-purge_SingleFileWithUrlAndHeaders.files.url`; string, optional) — Full URL of the content.
      - example: `"https://www.example.com/cat_picture.jpg"`

## Example requests

### Content with these Cache-Tag values

```json
{
  "tags": [
    "product-1234",
    "homepage"
  ]
}
```

### All cached content

```json
{
  "purge_everything": true
}
```

### Content cached for these hostnames

```json
{
  "hosts": [
    "www.example.com",
    "images.example.com"
  ]
}
```

### Content under these URL prefixes

```json
{
  "prefixes": [
    "www.example.com/blog/",
    "images.example.com/avatars/"
  ]
}
```

### Specific URLs

```json
{
  "files": [
    "https://www.example.com/css/styles.css",
    "https://www.example.com/js/index.js"
  ]
}
```

### URLs cached with request headers in the cache key

```json
{
  "files": [
    {
      "headers": {
        "Accept-Language": "zh-CN",
        "CF-Device-Type": "desktop",
        "CF-IPCountry": "US"
      },
      "url": "https://www.example.com/cat_picture.jpg"
    },
    {
      "headers": {
        "Accept-Language": "en-US",
        "CF-Device-Type": "mobile",
        "CF-IPCountry": "DE"
      },
      "url": "https://www.example.com/dog_picture.jpg"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf cache invalidate
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/invalidate_cache \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"tags":["product-1234","homepage"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cache.invalidate({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  tags: ['product-1234', 'homepage'],
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cache.invalidate(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    tags=["product-1234", "homepage"],
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cache"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Cache.Invalidate(context.TODO(), cache.CacheInvalidateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: cache.CacheInvalidateParamsBodyCachePurgeFlexPurgeByTags{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Cloudflare accepted the request. If Cloudflare could not accept some of the items, `success` is `false` and `errors` lists them, followed by error `1016`.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  },
  "success": true
}
```

- `errors` (`zone-invalidate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-invalidate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-invalidate.response.200.errors.message`; string, required)
- `messages` (`zone-invalidate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-invalidate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-invalidate.response.200.messages.message`; string, required)
- `success` (`zone-invalidate.response.200.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `true`
- `result` (`zone-invalidate.response.200.result`; object, optional, nullable)
  - `id` (`zone-invalidate.response.200.result.id`; string, required)
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Cloudflare rejected the request. `errors` explains why.

#### Example

```json
{
  "errors": [
    {
      "code": 1092,
      "message": "Request cannot contain \"purge_everything\" and any of \"files\", \"tags\", \"hosts\" or \"prefixes\""
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`zone-invalidate.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-invalidate.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-invalidate.response.4XX.result`; object, required, nullable)
- `success` (`zone-invalidate.response.4XX.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/methods/invalidate/index.md
