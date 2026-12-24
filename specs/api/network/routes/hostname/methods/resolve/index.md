---
title: "Resolve hostname routes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Resolve hostname routes

Path: API Reference › Network › Routes › Hostname

`GET /accounts/{account_id}/zerotrust/routes/hostname/resolve/{hostname}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/routes/hostname/resolve/{hostname}`

Returns matching Tunnel hostname routes in precedence order: exact first, then longest suffix. Does not perform DNS resolution.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare One Networks Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-networks-route-hostname-resolve.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `hostname` (`zero-trust-networks-route-hostname-resolve.path.hostname`; string, required) — The hostname to look up. ASCII letters are lowercased and one trailing dot is removed. Otherwise, the name must already be canonical ASCII/Punycode, without wildcards or percent-encoded hostname characters.
  - maxLength: `255` · example: `"ssh.example.com"`

## Code samples

### cf CLI

```cf
cf network routes hostname resolve <hostname>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/routes/hostname/resolve/$HOSTNAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Resolve hostname routes response, including when no route covers the hostname

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "covering_routes": [
      {
        "comment": "example comment",
        "created_at": "2021-01-25T18:22:34.317854Z",
        "deleted_at": "2009-11-10T23:00:00.000000Z",
        "hostname": "office-1.local",
        "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
        "match_type": "suffix",
        "tun_type": "cfd_tunnel",
        "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
        "tunnel_name": "api-tunnel"
      }
    ],
    "effective_route": {
      "comment": "example comment",
      "created_at": "2021-01-25T18:22:34.317854Z",
      "deleted_at": "2009-11-10T23:00:00.000000Z",
      "hostname": "office-1.local",
      "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "match_type": "suffix",
      "tun_type": "cfd_tunnel",
      "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "tunnel_name": "api-tunnel"
    },
    "hostname": "ssh.example.com",
    "id": "ssh.example.com"
  },
  "success": true
}
```

- `errors` (`zero-trust-networks-route-hostname-resolve.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-route-hostname-resolve.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-route-hostname-resolve.response.200.errors.message`; string, required)
  - `context` (`zero-trust-networks-route-hostname-resolve.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-networks-route-hostname-resolve.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-route-hostname-resolve.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-route-hostname-resolve.response.200.messages.message`; string, required)
  - `context` (`zero-trust-networks-route-hostname-resolve.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-networks-route-hostname-resolve.response.200.result`; object, required)
  - `covering_routes` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes`; array of object, required) — All covering routes in precedence order, with an exact route first and suffix routes from longest to shortest hostname. Empty if no route matches.
    - `comment` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.comment`; string, optional) — An optional description of the hostname route.
      - default: `""` · example: `"example comment"`
    - `created_at` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.created_at`; string, optional) — Timestamp of when the resource was created.
      - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
    - `deleted_at` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
      - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
    - `hostname` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.hostname`; string, optional) — The hostname of the route. Exact routes require a canonical lowercase ASCII/Punycode hostname, without a trailing dot or wildcards. Suffix routes normalize the hostname when it is written.
      - example: `"office-1.local"`
    - `id` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.id`; string, optional) — The hostname route ID.
      - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
    - `match_type` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.match_type`; string, optional) — Whether the route matches only its hostname (`exact`) or also all of its subdomains (`suffix`). Routes created before match types were introduced use `suffix`.
      - one of `"suffix"`, `"exact"` · example: `"suffix"`
    - `tun_type` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.tun_type`; string, optional) — The type of tunnel.
      - one of `"cfd_tunnel"`, `"warp_connector"` · example: `"cfd_tunnel"`
    - `tunnel_id` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.tunnel_id`; string, optional) — UUID of the tunnel.
      - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
    - `tunnel_name` (`zero-trust-networks-route-hostname-resolve.response.200.result.covering_routes.tunnel_name`; string, optional) — The name of the tunnel the route points to. Returned only by the list and resolve operations.
      - example: `"api-tunnel"`
  - `effective_route` (`zero-trust-networks-route-hostname-resolve.response.200.result.effective_route`; any of, required) — The first covering route, or `null` if no configured route covers the hostname.
    - any of the following:
      - `tunnel_hostname_route`
        - `comment` (`tunnel_hostname_route.comment`; string, optional) — An optional description of the hostname route.
          - default: `""` · example: `"example comment"`
        - `created_at` (`tunnel_hostname_route.created_at`; string, optional) — Timestamp of when the resource was created.
          - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
        - `deleted_at` (`tunnel_hostname_route.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
          - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
        - `hostname` (`tunnel_hostname_route.hostname`; string, optional) — The hostname of the route. Exact routes require a canonical lowercase ASCII/Punycode hostname, without a trailing dot or wildcards. Suffix routes normalize the hostname when it is written.
          - example: `"office-1.local"`
        - `id` (`tunnel_hostname_route.id`; string, optional) — The hostname route ID.
          - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
        - `match_type` (`tunnel_hostname_route.match_type`; string, optional) — Whether the route matches only its hostname (`exact`) or also all of its subdomains (`suffix`). Routes created before match types were introduced use `suffix`.
          - one of `"suffix"`, `"exact"` · example: `"suffix"`
        - `tun_type` (`tunnel_hostname_route.tun_type`; string, optional) — The type of tunnel.
          - one of `"cfd_tunnel"`, `"warp_connector"` · example: `"cfd_tunnel"`
        - `tunnel_id` (`tunnel_hostname_route.tunnel_id`; string, optional) — UUID of the tunnel.
          - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
        - `tunnel_name` (`tunnel_hostname_route.tunnel_name`; string, optional) — The name of the tunnel the route points to. Returned only by the list and resolve operations.
          - example: `"api-tunnel"`
      - `object`: one of `null`
  - `hostname` (`zero-trust-networks-route-hostname-resolve.response.200.result.hostname`; string, required) — The normalized lookup hostname.
    - example: `"ssh.example.com"`
  - `id` (`zero-trust-networks-route-hostname-resolve.response.200.result.id`; string, required) — An account-scoped identifier equal to the normalized lookup hostname, even when no route matches. This is not a hostname route UUID.
    - example: `"ssh.example.com"`
- `success` (`zero-trust-networks-route-hostname-resolve.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Resolve hostname routes failure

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

- `errors` (`zero-trust-networks-route-hostname-resolve.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-networks-route-hostname-resolve.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-networks-route-hostname-resolve.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-networks-route-hostname-resolve.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/network/routes/hostname/methods/resolve/index.md
