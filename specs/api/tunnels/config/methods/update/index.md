---
title: "Update Tunnel configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Tunnel configuration

Path: API Reference › Tunnels › Config

`PUT /accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations`

Replaces the configuration for a remotely managed Cloudflare Tunnel, including its ingress rules and origin request settings.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-configuration-put-configuration.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `tunnel_id` (`cloudflare-tunnel-configuration-put-configuration.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `config` (`cloudflare-tunnel-configuration-put-configuration.config`; object, optional) — The tunnel configuration and ingress rules.
  - `ingress` (`cloudflare-tunnel-configuration-put-configuration.config.ingress`; array of object, optional) — List of public hostname definitions. At least one ingress rule needs to be defined for the tunnel.
    - `hostname` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.hostname`; string, required) — Public hostname for this service.
      - example: `"tunnel.example.com"`
    - `service` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.service`; string, required) — Protocol and address of destination server. Supported protocols: http://, https://, unix://, tcp://, ssh://, rdp://, unix+tls://, smb://. Alternatively can return a HTTP status code http_status:[code] e.g. 'http_status:404'.
      - example: `"https://localhost:8001"`
    - `originRequest` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest`; object, optional) — Configuration parameters for the public hostname specific connection settings between cloudflared and origin server.
      - `access` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.access`; object, optional) — For all L7 requests to this hostname, cloudflared will validate each request's Cf-Access-Jwt-Assertion request header.
        - `audTag` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.access.audTag`; array of string, required) — Access applications that are allowed to reach this hostname for this Tunnel. Audience tags can be identified in the dashboard or via the List Access policies API.
        - `teamName` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.access.teamName`; string, required)
          - example: `"zero-trust-organization-name"`
        - `required` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.access.required`; boolean, optional) — Deny traffic that has not fulfilled Access authorization.
          - example: `false`
      - `caPool` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.caPool`; string, optional) — Path to the certificate authority (CA) for the certificate of your origin. This option should be used only if your certificate is not signed by Cloudflare.
      - `connectTimeout` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.connectTimeout`; integer, optional) — Timeout for establishing a new TCP connection to your origin server. This excludes the time taken to establish TLS, which is controlled by tlsTimeout.
        - example: `10`
      - `disableChunkedEncoding` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.disableChunkedEncoding`; boolean, optional) — Disables chunked transfer encoding. Useful if you are running a WSGI server.
      - `http2Origin` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.http2Origin`; boolean, optional) — Attempt to connect to origin using HTTP2. Origin must be configured as https.
      - `httpHostHeader` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.httpHostHeader`; string, optional) — Sets the HTTP Host header on requests sent to the local service.
      - `keepAliveConnections` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.keepAliveConnections`; integer, optional) — Maximum number of idle keepalive connections between Tunnel and your origin. This does not restrict the total number of concurrent connections.
        - example: `100`
      - `keepAliveTimeout` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.keepAliveTimeout`; integer, optional) — Timeout after which an idle keepalive connection can be discarded.
        - example: `90`
      - `matchSNItoHost` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.matchSNItoHost`; boolean, optional) — Auto configure the Hostname on the origin server certificate.
        - example: `false`
      - `noHappyEyeballs` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.noHappyEyeballs`; boolean, optional) — Disable the “happy eyeballs” algorithm for IPv4/IPv6 fallback if your local network has misconfigured one of the protocols.
        - example: `false`
      - `noTLSVerify` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.noTLSVerify`; boolean, optional) — Disables TLS verification of the certificate presented by your origin. Will allow any certificate from the origin to be accepted.
        - example: `false`
      - `originServerName` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.originServerName`; string, optional) — Hostname that cloudflared should expect from your origin server certificate.
      - `proxyType` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.proxyType`; string, optional) — cloudflared starts a proxy server to translate HTTP traffic into TCP when proxying, for example, SSH or RDP. This configures what type of proxy will be started. Valid options are: "" for the regular proxy and "socks" for a SOCKS5 proxy.
      - `tcpKeepAlive` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.tcpKeepAlive`; integer, optional) — The timeout after which a TCP keepalive packet is sent on a connection between Tunnel and the origin server.
        - example: `30`
      - `tlsTimeout` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.originRequest.tlsTimeout`; integer, optional) — Timeout for completing a TLS handshake to your origin server, if you have chosen to connect Tunnel to an HTTPS server.
        - example: `10`
    - `path` (`cloudflare-tunnel-configuration-put-configuration.config.ingress.path`; string, optional) — Requests with this path route to this public hostname.
      - example: `"subpath"`
  - `originRequest` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest`; object, optional) — Configuration parameters for the public hostname specific connection settings between cloudflared and origin server.
    - `access` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.access`; object, optional) — For all L7 requests to this hostname, cloudflared will validate each request's Cf-Access-Jwt-Assertion request header.
      - `audTag` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.access.audTag`; array of string, required) — Access applications that are allowed to reach this hostname for this Tunnel. Audience tags can be identified in the dashboard or via the List Access policies API.
      - `teamName` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.access.teamName`; string, required)
        - example: `"zero-trust-organization-name"`
      - `required` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.access.required`; boolean, optional) — Deny traffic that has not fulfilled Access authorization.
        - example: `false`
    - `caPool` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.caPool`; string, optional) — Path to the certificate authority (CA) for the certificate of your origin. This option should be used only if your certificate is not signed by Cloudflare.
    - `connectTimeout` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.connectTimeout`; integer, optional) — Timeout for establishing a new TCP connection to your origin server. This excludes the time taken to establish TLS, which is controlled by tlsTimeout.
      - example: `10`
    - `disableChunkedEncoding` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.disableChunkedEncoding`; boolean, optional) — Disables chunked transfer encoding. Useful if you are running a WSGI server.
    - `http2Origin` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.http2Origin`; boolean, optional) — Attempt to connect to origin using HTTP2. Origin must be configured as https.
    - `httpHostHeader` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.httpHostHeader`; string, optional) — Sets the HTTP Host header on requests sent to the local service.
    - `keepAliveConnections` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.keepAliveConnections`; integer, optional) — Maximum number of idle keepalive connections between Tunnel and your origin. This does not restrict the total number of concurrent connections.
      - example: `100`
    - `keepAliveTimeout` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.keepAliveTimeout`; integer, optional) — Timeout after which an idle keepalive connection can be discarded.
      - example: `90`
    - `matchSNItoHost` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.matchSNItoHost`; boolean, optional) — Auto configure the Hostname on the origin server certificate.
      - example: `false`
    - `noHappyEyeballs` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.noHappyEyeballs`; boolean, optional) — Disable the “happy eyeballs” algorithm for IPv4/IPv6 fallback if your local network has misconfigured one of the protocols.
      - example: `false`
    - `noTLSVerify` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.noTLSVerify`; boolean, optional) — Disables TLS verification of the certificate presented by your origin. Will allow any certificate from the origin to be accepted.
      - example: `false`
    - `originServerName` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.originServerName`; string, optional) — Hostname that cloudflared should expect from your origin server certificate.
    - `proxyType` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.proxyType`; string, optional) — cloudflared starts a proxy server to translate HTTP traffic into TCP when proxying, for example, SSH or RDP. This configures what type of proxy will be started. Valid options are: "" for the regular proxy and "socks" for a SOCKS5 proxy.
    - `tcpKeepAlive` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.tcpKeepAlive`; integer, optional) — The timeout after which a TCP keepalive packet is sent on a connection between Tunnel and the origin server.
      - example: `30`
    - `tlsTimeout` (`cloudflare-tunnel-configuration-put-configuration.config.originRequest.tlsTimeout`; integer, optional) — Timeout for completing a TLS handshake to your origin server, if you have chosen to connect Tunnel to an HTTPS server.
      - example: `10`

## Example request

```json
{
  "config": {
    "ingress": [
      {
        "hostname": "tunnel.example.com",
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
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf tunnels config update <tunnel-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel/$TUNNEL_ID/configurations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const configuration = await client.zeroTrust.tunnels.cloudflared.configurations.update(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(configuration.account_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
configuration = client.zero_trust.tunnels.cloudflared.configurations.update(
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(configuration.account_id)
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
  configuration, err := client.ZeroTrust.Tunnels.Cloudflared.Configurations.Update(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.TunnelCloudflaredConfigurationUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration.AccountID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_tunnel_cloudflared_config" "example_zero_trust_tunnel_cloudflared_config" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  config = {
    ingress = [{
      hostname = "tunnel.example.com"
      service = "https://localhost:8001"
      origin_request = {
        access = {
          aud_tag = ["string"]
          team_name = "zero-trust-organization-name"
          required = false
        }
        ca_pool = "caPool"
        connect_timeout = 10
        disable_chunked_encoding = true
        http2_origin = true
        http_host_header = "httpHostHeader"
        keep_alive_connections = 100
        keep_alive_timeout = 90
        match_sn_ito_host = false
        no_happy_eyeballs = false
        no_tls_verify = false
        origin_server_name = "originServerName"
        proxy_type = "proxyType"
        tcp_keep_alive = 30
        tls_timeout = 10
      }
      path = "subpath"
    }]
    origin_request = {
      access = {
        aud_tag = ["string"]
        team_name = "zero-trust-organization-name"
        required = false
      }
      ca_pool = "caPool"
      connect_timeout = 10
      disable_chunked_encoding = true
      http2_origin = true
      http_host_header = "httpHostHeader"
      keep_alive_connections = 100
      keep_alive_timeout = 90
      match_sn_ito_host = false
      no_happy_eyeballs = false
      no_tls_verify = false
      origin_server_name = "originServerName"
      proxy_type = "proxyType"
      tcp_keep_alive = 30
      tls_timeout = 10
    }
  }
}

# Import an existing cloudflare_zero_trust_tunnel_cloudflared_config:
# terraform import cloudflare_zero_trust_tunnel_cloudflared_config.example '<account_id>/<tunnel_id>'
```

## Responses

### 200

Put configuration response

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

- `errors` (`cloudflare-tunnel-configuration-put-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-configuration-put-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-configuration-put-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudflare-tunnel-configuration-put-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudflare-tunnel-configuration-put-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`cloudflare-tunnel-configuration-put-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudflare-tunnel-configuration-put-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-configuration-put-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-configuration-put-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudflare-tunnel-configuration-put-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudflare-tunnel-configuration-put-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`cloudflare-tunnel-configuration-put-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudflare-tunnel-configuration-put-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudflare-tunnel-configuration-put-configuration.response.200.result`; object, optional) — Cloudflare Tunnel configuration
  - `account_id` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.account_id`; string, optional) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `config` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config`; object, optional) — The tunnel configuration and ingress rules.
    - `ingress` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress`; array of object, optional) — List of public hostname definitions. At least one ingress rule needs to be defined for the tunnel.
      - `hostname` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.hostname`; string, required) — Public hostname for this service.
        - example: `"tunnel.example.com"`
      - `service` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.service`; string, required) — Protocol and address of destination server. Supported protocols: http://, https://, unix://, tcp://, ssh://, rdp://, unix+tls://, smb://. Alternatively can return a HTTP status code http_status:[code] e.g. 'http_status:404'.
        - example: `"https://localhost:8001"`
      - `originRequest` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest`; object, optional) — Configuration parameters for the public hostname specific connection settings between cloudflared and origin server.
        - `access` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.access`; object, optional) — For all L7 requests to this hostname, cloudflared will validate each request's Cf-Access-Jwt-Assertion request header.
          - `audTag` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.access.audTag`; array of string, required) — Access applications that are allowed to reach this hostname for this Tunnel. Audience tags can be identified in the dashboard or via the List Access policies API.
          - `teamName` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.access.teamName`; string, required)
            - example: `"zero-trust-organization-name"`
          - `required` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.access.required`; boolean, optional) — Deny traffic that has not fulfilled Access authorization.
            - example: `false`
        - `caPool` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.caPool`; string, optional) — Path to the certificate authority (CA) for the certificate of your origin. This option should be used only if your certificate is not signed by Cloudflare.
        - `connectTimeout` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.connectTimeout`; integer, optional) — Timeout for establishing a new TCP connection to your origin server. This excludes the time taken to establish TLS, which is controlled by tlsTimeout.
          - example: `10`
        - `disableChunkedEncoding` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.disableChunkedEncoding`; boolean, optional) — Disables chunked transfer encoding. Useful if you are running a WSGI server.
        - `http2Origin` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.http2Origin`; boolean, optional) — Attempt to connect to origin using HTTP2. Origin must be configured as https.
        - `httpHostHeader` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.httpHostHeader`; string, optional) — Sets the HTTP Host header on requests sent to the local service.
        - `keepAliveConnections` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.keepAliveConnections`; integer, optional) — Maximum number of idle keepalive connections between Tunnel and your origin. This does not restrict the total number of concurrent connections.
          - example: `100`
        - `keepAliveTimeout` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.keepAliveTimeout`; integer, optional) — Timeout after which an idle keepalive connection can be discarded.
          - example: `90`
        - `matchSNItoHost` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.matchSNItoHost`; boolean, optional) — Auto configure the Hostname on the origin server certificate.
          - example: `false`
        - `noHappyEyeballs` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.noHappyEyeballs`; boolean, optional) — Disable the “happy eyeballs” algorithm for IPv4/IPv6 fallback if your local network has misconfigured one of the protocols.
          - example: `false`
        - `noTLSVerify` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.noTLSVerify`; boolean, optional) — Disables TLS verification of the certificate presented by your origin. Will allow any certificate from the origin to be accepted.
          - example: `false`
        - `originServerName` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.originServerName`; string, optional) — Hostname that cloudflared should expect from your origin server certificate.
        - `proxyType` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.proxyType`; string, optional) — cloudflared starts a proxy server to translate HTTP traffic into TCP when proxying, for example, SSH or RDP. This configures what type of proxy will be started. Valid options are: "" for the regular proxy and "socks" for a SOCKS5 proxy.
        - `tcpKeepAlive` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.tcpKeepAlive`; integer, optional) — The timeout after which a TCP keepalive packet is sent on a connection between Tunnel and the origin server.
          - example: `30`
        - `tlsTimeout` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.originRequest.tlsTimeout`; integer, optional) — Timeout for completing a TLS handshake to your origin server, if you have chosen to connect Tunnel to an HTTPS server.
          - example: `10`
      - `path` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.ingress.path`; string, optional) — Requests with this path route to this public hostname.
        - example: `"subpath"`
    - `originRequest` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest`; object, optional) — Configuration parameters for the public hostname specific connection settings between cloudflared and origin server.
      - `access` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.access`; object, optional) — For all L7 requests to this hostname, cloudflared will validate each request's Cf-Access-Jwt-Assertion request header.
        - `audTag` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.access.audTag`; array of string, required) — Access applications that are allowed to reach this hostname for this Tunnel. Audience tags can be identified in the dashboard or via the List Access policies API.
        - `teamName` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.access.teamName`; string, required)
          - example: `"zero-trust-organization-name"`
        - `required` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.access.required`; boolean, optional) — Deny traffic that has not fulfilled Access authorization.
          - example: `false`
      - `caPool` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.caPool`; string, optional) — Path to the certificate authority (CA) for the certificate of your origin. This option should be used only if your certificate is not signed by Cloudflare.
      - `connectTimeout` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.connectTimeout`; integer, optional) — Timeout for establishing a new TCP connection to your origin server. This excludes the time taken to establish TLS, which is controlled by tlsTimeout.
        - example: `10`
      - `disableChunkedEncoding` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.disableChunkedEncoding`; boolean, optional) — Disables chunked transfer encoding. Useful if you are running a WSGI server.
      - `http2Origin` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.http2Origin`; boolean, optional) — Attempt to connect to origin using HTTP2. Origin must be configured as https.
      - `httpHostHeader` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.httpHostHeader`; string, optional) — Sets the HTTP Host header on requests sent to the local service.
      - `keepAliveConnections` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.keepAliveConnections`; integer, optional) — Maximum number of idle keepalive connections between Tunnel and your origin. This does not restrict the total number of concurrent connections.
        - example: `100`
      - `keepAliveTimeout` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.keepAliveTimeout`; integer, optional) — Timeout after which an idle keepalive connection can be discarded.
        - example: `90`
      - `matchSNItoHost` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.matchSNItoHost`; boolean, optional) — Auto configure the Hostname on the origin server certificate.
        - example: `false`
      - `noHappyEyeballs` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.noHappyEyeballs`; boolean, optional) — Disable the “happy eyeballs” algorithm for IPv4/IPv6 fallback if your local network has misconfigured one of the protocols.
        - example: `false`
      - `noTLSVerify` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.noTLSVerify`; boolean, optional) — Disables TLS verification of the certificate presented by your origin. Will allow any certificate from the origin to be accepted.
        - example: `false`
      - `originServerName` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.originServerName`; string, optional) — Hostname that cloudflared should expect from your origin server certificate.
      - `proxyType` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.proxyType`; string, optional) — cloudflared starts a proxy server to translate HTTP traffic into TCP when proxying, for example, SSH or RDP. This configures what type of proxy will be started. Valid options are: "" for the regular proxy and "socks" for a SOCKS5 proxy.
      - `tcpKeepAlive` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.tcpKeepAlive`; integer, optional) — The timeout after which a TCP keepalive packet is sent on a connection between Tunnel and the origin server.
        - example: `30`
      - `tlsTimeout` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.originRequest.tlsTimeout`; integer, optional) — Timeout for completing a TLS handshake to your origin server, if you have chosen to connect Tunnel to an HTTPS server.
        - example: `10`
    - `warp-routing` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.warp-routing`; object, optional, deprecated) — Enable private network access from WARP users to private network routes. This is enabled if the tunnel has an assigned route.
      - `enabled` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.config.warp-routing.enabled`; boolean, optional)
  - `created_at` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `source` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.source`; string, optional) — Indicates if this is a locally or remotely configured tunnel. If `local`, manage the tunnel using a YAML file on the origin machine. If `cloudflare`, manage the tunnel's configuration on the Zero Trust dashboard.
    - one of `"local"`, `"cloudflare"` · example: `"cloudflare"`
  - `tunnel_id` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.tunnel_id`; string, optional) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `version` (`cloudflare-tunnel-configuration-put-configuration.response.200.result.version`; integer, optional) — The version of the Tunnel Configuration.

### 4XX

Put configuration response failure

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

- `errors` (`cloudflare-tunnel-configuration-put-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-configuration-put-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-configuration-put-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-configuration-put-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/config/methods/update/index.md
