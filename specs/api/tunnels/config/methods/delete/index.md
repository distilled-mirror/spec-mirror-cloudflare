---
title: "Reset Tunnel configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Reset Tunnel configuration

Path: API Reference › Tunnels › Config

`DELETE /accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations`

Resets a remotely managed Cloudflare Tunnel to an empty configuration, removing ingress rules and origin request settings. The tunnel remains remotely managed, and private network routes continue to determine WARP routing. Publishes a new configuration version when the configuration changes. Repeated requests succeed without creating additional versions. If the tunnel or configuration is absent, returns a null result. Locally managed tunnels cannot be reset with this endpoint.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-configuration-delete-configuration.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `tunnel_id` (`cloudflare-tunnel-configuration-delete-configuration.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf tunnels config delete <tunnel-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel/$TUNNEL_ID/configurations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const configuration = await client.zeroTrust.tunnels.cloudflared.configurations.delete(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(configuration);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
configuration = client.zero_trust.tunnels.cloudflared.configurations.delete(
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(configuration)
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
  configuration, err := client.ZeroTrust.Tunnels.Cloudflared.Configurations.Delete(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.TunnelCloudflaredConfigurationDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration)
}

```

## Responses

### 200

Reset configuration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "config": {
      "ingress": [
        {
          "hostname": "tunnel.example.com",
          "originRequest": {
            "access": {
              "audTag": [
                null
              ],
              "required": false,
              "teamName": "zero-trust-organization-name"
            },
            "caPool": "string",
            "connectTimeout": 10,
            "disableChunkedEncoding": true,
            "http2Origin": true,
            "httpHostHeader": "string",
            "keepAliveConnections": 100,
            "keepAliveTimeout": 90,
            "matchSNItoHost": false,
            "noHappyEyeballs": false,
            "noTLSVerify": false,
            "originServerName": "string",
            "proxyType": "string",
            "tcpKeepAlive": 30,
            "tlsTimeout": 10
          },
          "path": "subpath",
          "service": "https://localhost:8001"
        }
      ],
      "originRequest": {
        "access": {
          "audTag": [
            "string"
          ],
          "required": false,
          "teamName": "zero-trust-organization-name"
        },
        "caPool": "string",
        "connectTimeout": 10,
        "disableChunkedEncoding": true,
        "http2Origin": true,
        "httpHostHeader": "string",
        "keepAliveConnections": 100,
        "keepAliveTimeout": 90,
        "matchSNItoHost": false,
        "noHappyEyeballs": false,
        "noTLSVerify": false,
        "originServerName": "string",
        "proxyType": "string",
        "tcpKeepAlive": 30,
        "tlsTimeout": 10
      },
      "warp-routing": {
        "enabled": true
      }
    },
    "created_at": "2014-01-01T05:20:00.12345Z",
    "source": "cloudflare",
    "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "version": 0
  }
}
```

- `errors` (`cloudflare-tunnel-configuration-delete-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-configuration-delete-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-configuration-delete-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudflare-tunnel-configuration-delete-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudflare-tunnel-configuration-delete-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`cloudflare-tunnel-configuration-delete-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudflare-tunnel-configuration-delete-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-configuration-delete-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-configuration-delete-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudflare-tunnel-configuration-delete-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudflare-tunnel-configuration-delete-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`cloudflare-tunnel-configuration-delete-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudflare-tunnel-configuration-delete-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudflare-tunnel-configuration-delete-configuration.response.200.result`; one of, optional)
  - one of the following:
    - `tunnel_configuration`
      - `account_id` (`tunnel_configuration.account_id`; string, optional) — Identifier.
        - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `config` (`tunnel_configuration.config`; object, optional) — The tunnel configuration and ingress rules.
        - `ingress` (`tunnel_configuration.config.ingress`; array of object, optional) — List of public hostname definitions. At least one ingress rule needs to be defined for the tunnel.
          - `hostname` (`tunnel_configuration.config.ingress.hostname`; string, required) — Public hostname for this service.
            - example: `"tunnel.example.com"`
          - `service` (`tunnel_configuration.config.ingress.service`; string, required) — Protocol and address of destination server. Supported protocols: http://, https://, unix://, tcp://, ssh://, rdp://, unix+tls://, smb://. Alternatively can return a HTTP status code http_status:[code] e.g. 'http_status:404'.
            - example: `"https://localhost:8001"`
          - `originRequest` (`tunnel_configuration.config.ingress.originRequest`; object, optional) — Configuration parameters for the public hostname specific connection settings between cloudflared and origin server.
            - `access` (`tunnel_configuration.config.ingress.originRequest.access`; object, optional) — For all L7 requests to this hostname, cloudflared will validate each request's Cf-Access-Jwt-Assertion request header.
              - `audTag` (`tunnel_configuration.config.ingress.originRequest.access.audTag`; array of string, required) — Access applications that are allowed to reach this hostname for this Tunnel. Audience tags can be identified in the dashboard or via the List Access policies API.
              - `teamName` (`tunnel_configuration.config.ingress.originRequest.access.teamName`; string, required)
                - example: `"zero-trust-organization-name"`
              - `required` (`tunnel_configuration.config.ingress.originRequest.access.required`; boolean, optional) — Deny traffic that has not fulfilled Access authorization.
                - example: `false`
            - `caPool` (`tunnel_configuration.config.ingress.originRequest.caPool`; string, optional) — Path to the certificate authority (CA) for the certificate of your origin. This option should be used only if your certificate is not signed by Cloudflare.
            - `connectTimeout` (`tunnel_configuration.config.ingress.originRequest.connectTimeout`; integer, optional) — Timeout for establishing a new TCP connection to your origin server. This excludes the time taken to establish TLS, which is controlled by tlsTimeout.
              - example: `10`
            - `disableChunkedEncoding` (`tunnel_configuration.config.ingress.originRequest.disableChunkedEncoding`; boolean, optional) — Disables chunked transfer encoding. Useful if you are running a WSGI server.
            - `http2Origin` (`tunnel_configuration.config.ingress.originRequest.http2Origin`; boolean, optional) — Attempt to connect to origin using HTTP2. Origin must be configured as https.
            - `httpHostHeader` (`tunnel_configuration.config.ingress.originRequest.httpHostHeader`; string, optional) — Sets the HTTP Host header on requests sent to the local service.
            - `keepAliveConnections` (`tunnel_configuration.config.ingress.originRequest.keepAliveConnections`; integer, optional) — Maximum number of idle keepalive connections between Tunnel and your origin. This does not restrict the total number of concurrent connections.
              - example: `100`
            - `keepAliveTimeout` (`tunnel_configuration.config.ingress.originRequest.keepAliveTimeout`; integer, optional) — Timeout after which an idle keepalive connection can be discarded.
              - example: `90`
            - `matchSNItoHost` (`tunnel_configuration.config.ingress.originRequest.matchSNItoHost`; boolean, optional) — Auto configure the Hostname on the origin server certificate.
              - example: `false`
            - `noHappyEyeballs` (`tunnel_configuration.config.ingress.originRequest.noHappyEyeballs`; boolean, optional) — Disable the “happy eyeballs” algorithm for IPv4/IPv6 fallback if your local network has misconfigured one of the protocols.
              - example: `false`
            - `noTLSVerify` (`tunnel_configuration.config.ingress.originRequest.noTLSVerify`; boolean, optional) — Disables TLS verification of the certificate presented by your origin. Will allow any certificate from the origin to be accepted.
              - example: `false`
            - `originServerName` (`tunnel_configuration.config.ingress.originRequest.originServerName`; string, optional) — Hostname that cloudflared should expect from your origin server certificate.
            - `proxyType` (`tunnel_configuration.config.ingress.originRequest.proxyType`; string, optional) — cloudflared starts a proxy server to translate HTTP traffic into TCP when proxying, for example, SSH or RDP. This configures what type of proxy will be started. Valid options are: "" for the regular proxy and "socks" for a SOCKS5 proxy.
            - `tcpKeepAlive` (`tunnel_configuration.config.ingress.originRequest.tcpKeepAlive`; integer, optional) — The timeout after which a TCP keepalive packet is sent on a connection between Tunnel and the origin server.
              - example: `30`
            - `tlsTimeout` (`tunnel_configuration.config.ingress.originRequest.tlsTimeout`; integer, optional) — Timeout for completing a TLS handshake to your origin server, if you have chosen to connect Tunnel to an HTTPS server.
              - example: `10`
          - `path` (`tunnel_configuration.config.ingress.path`; string, optional) — Requests with this path route to this public hostname.
            - example: `"subpath"`
        - `originRequest` (`tunnel_configuration.config.originRequest`; object, optional) — Configuration parameters for the public hostname specific connection settings between cloudflared and origin server.
          - `access` (`tunnel_configuration.config.originRequest.access`; object, optional) — For all L7 requests to this hostname, cloudflared will validate each request's Cf-Access-Jwt-Assertion request header.
            - `audTag` (`tunnel_configuration.config.originRequest.access.audTag`; array of string, required) — Access applications that are allowed to reach this hostname for this Tunnel. Audience tags can be identified in the dashboard or via the List Access policies API.
            - `teamName` (`tunnel_configuration.config.originRequest.access.teamName`; string, required)
              - example: `"zero-trust-organization-name"`
            - `required` (`tunnel_configuration.config.originRequest.access.required`; boolean, optional) — Deny traffic that has not fulfilled Access authorization.
              - example: `false`
          - `caPool` (`tunnel_configuration.config.originRequest.caPool`; string, optional) — Path to the certificate authority (CA) for the certificate of your origin. This option should be used only if your certificate is not signed by Cloudflare.
          - `connectTimeout` (`tunnel_configuration.config.originRequest.connectTimeout`; integer, optional) — Timeout for establishing a new TCP connection to your origin server. This excludes the time taken to establish TLS, which is controlled by tlsTimeout.
            - example: `10`
          - `disableChunkedEncoding` (`tunnel_configuration.config.originRequest.disableChunkedEncoding`; boolean, optional) — Disables chunked transfer encoding. Useful if you are running a WSGI server.
          - `http2Origin` (`tunnel_configuration.config.originRequest.http2Origin`; boolean, optional) — Attempt to connect to origin using HTTP2. Origin must be configured as https.
          - `httpHostHeader` (`tunnel_configuration.config.originRequest.httpHostHeader`; string, optional) — Sets the HTTP Host header on requests sent to the local service.
          - `keepAliveConnections` (`tunnel_configuration.config.originRequest.keepAliveConnections`; integer, optional) — Maximum number of idle keepalive connections between Tunnel and your origin. This does not restrict the total number of concurrent connections.
            - example: `100`
          - `keepAliveTimeout` (`tunnel_configuration.config.originRequest.keepAliveTimeout`; integer, optional) — Timeout after which an idle keepalive connection can be discarded.
            - example: `90`
          - `matchSNItoHost` (`tunnel_configuration.config.originRequest.matchSNItoHost`; boolean, optional) — Auto configure the Hostname on the origin server certificate.
            - example: `false`
          - `noHappyEyeballs` (`tunnel_configuration.config.originRequest.noHappyEyeballs`; boolean, optional) — Disable the “happy eyeballs” algorithm for IPv4/IPv6 fallback if your local network has misconfigured one of the protocols.
            - example: `false`
          - `noTLSVerify` (`tunnel_configuration.config.originRequest.noTLSVerify`; boolean, optional) — Disables TLS verification of the certificate presented by your origin. Will allow any certificate from the origin to be accepted.
            - example: `false`
          - `originServerName` (`tunnel_configuration.config.originRequest.originServerName`; string, optional) — Hostname that cloudflared should expect from your origin server certificate.
          - `proxyType` (`tunnel_configuration.config.originRequest.proxyType`; string, optional) — cloudflared starts a proxy server to translate HTTP traffic into TCP when proxying, for example, SSH or RDP. This configures what type of proxy will be started. Valid options are: "" for the regular proxy and "socks" for a SOCKS5 proxy.
          - `tcpKeepAlive` (`tunnel_configuration.config.originRequest.tcpKeepAlive`; integer, optional) — The timeout after which a TCP keepalive packet is sent on a connection between Tunnel and the origin server.
            - example: `30`
          - `tlsTimeout` (`tunnel_configuration.config.originRequest.tlsTimeout`; integer, optional) — Timeout for completing a TLS handshake to your origin server, if you have chosen to connect Tunnel to an HTTPS server.
            - example: `10`
        - `warp-routing` (`tunnel_configuration.config.warp-routing`; object, optional, deprecated) — Enable private network access from WARP users to private network routes. This is enabled if the tunnel has an assigned route.
          - `enabled` (`tunnel_configuration.config.warp-routing.enabled`; boolean, optional)
      - `created_at` (`tunnel_configuration.created_at`; string, optional)
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `source` (`tunnel_configuration.source`; string, optional) — Indicates if this is a locally or remotely configured tunnel. If `local`, manage the tunnel using a YAML file on the origin machine. If `cloudflare`, manage the tunnel's configuration on the Zero Trust dashboard.
        - one of `"local"`, `"cloudflare"` · example: `"cloudflare"`
      - `tunnel_id` (`tunnel_configuration.tunnel_id`; string, optional) — UUID of the tunnel.
        - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
      - `version` (`tunnel_configuration.version`; integer, optional) — The version of the Tunnel Configuration.
    - `object`: one of `null`

### 4XX

Reset configuration response failure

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

- `errors` (`cloudflare-tunnel-configuration-delete-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-configuration-delete-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-configuration-delete-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-configuration-delete-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/config/methods/delete/index.md
