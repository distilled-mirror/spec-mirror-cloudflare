---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Bind mTLS Certificate
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Hyperdrive](https://developers.cloudflare.com/api/resources/hyperdrive)

[MTLS](https://developers.cloudflare.com/api/resources/hyperdrive/subresources/mtls)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Bind mTLS Certificate

POST/accounts/{account\_id}/hyperdrive/mtls/bind

Enables or disables an uploaded mTLS client or CA certificate for use by Hyperdrive. Enabling a certificate starts deploying it to the Cloudflare network so Hyperdrive configurations can reference it. A certificate cannot be disabled while a Hyperdrive configuration still references it; remove it from those configurations first. Requires Account SSL and Certificates Read in addition to Hyperdrive Write.

##### Security

<details>

<summary>API Token</summary>



The preferred authorization scheme for interacting with the Cloudflare API. <a href="https://developers.cloudflare.com/fundamentals/api/get-started/create-token/">Create a token</a>.

**Example:**<code>Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY</code>

</details>

<details>

<summary>API Email + API Key</summary>



The previous authorization scheme for interacting with the Cloudflare API, used in conjunction with a Global API key.

**Example:**<code>X-Auth-Email: user@example.com</code>

The previous authorization scheme for interacting with the Cloudflare API. When possible, use API tokens instead of Global API keys.

**Example:**<code>X-Auth-Key: 144c9defac04969c7bfad8efaa8ea194</code>

</details>

##### Accepted Permissions (at least one required)

`Account: SSL and Certificates Read` `Account: SSL and Certificates Write`

##### P ath ParametersExpand Collapse

account\_id: string

Define configurations using a unique string identifier.

maxLength32

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(method)%20bind%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

enabled: boolean

Set to true to enable the certificate for Hyperdrive, or false to disable it.

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(method)%20bind%20%3E%20(params)%200%20%3E%20(param)%20enabled%20%3E%20(schema)>)

mtls\_certificate\_id: string

Specifies the ID of the uploaded mTLS client or CA certificate.

formatuuid

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(method)%20bind%20%3E%20(params)%200%20%3E%20(param)%20mtls_certificate_id%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

errors: array of <a href="https://developers.cloudflare.com/api/resources/$shared#(resource)%20%24shared%20%3E%20(model)%20response_info%20%3E%20(schema)">ResponseInfo</a> { code, message, documentation\_url, source }

</summary>

code: number

minimum1000

<a href="#">Link to this property</a>

message: string

<a href="#">Link to this property</a>

documentation\_url: optional string

<a href="#">Link to this property</a>

<details>

<summary>

source: optional object { pointer }

</summary>

pointer: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(method)%20bind%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

<details>

<summary>

messages: array of <a href="https://developers.cloudflare.com/api/resources/$shared#(resource)%20%24shared%20%3E%20(model)%20response_info%20%3E%20(schema)">ResponseInfo</a> { code, message, documentation\_url, source }

</summary>

code: number

minimum1000

<a href="#">Link to this property</a>

message: string

<a href="#">Link to this property</a>

documentation\_url: optional string

<a href="#">Link to this property</a>

<details>

<summary>

source: optional object { pointer }

</summary>

pointer: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(method)%20bind%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

<details>

<summary>

result: object { id, binding\_status, mtls\_certificate\_id }

</summary>

id: string

Defines the ID of the certificate.

<a href="#">Link to this property</a>

<details>

<summary>

binding\_status: "active" or "inactive" or "pending\_deployment" or 2 more

Defines the deployment status of the certificate for Hyperdrive.

</summary>

One of the following:

"active"

<a href="#">Link to this property</a>

"inactive"

<a href="#">Link to this property</a>

"pending\_deployment"

<a href="#">Link to this property</a>

"pending\_deletion"

<a href="#">Link to this property</a>

"deleted"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

mtls\_certificate\_id: string

Defines the ID of the certificate.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(method)%20bind%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

Return the status of the API call success.

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(method)%20bind%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Bind mTLS Certificate

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/hyperdrive/mtls/bind \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -d '{
          "enabled": true,
          "mtls_certificate_id": "00000000-0000-0000-0000-000000000000"
        }'
```

200 example

```
{
  "errors": [
    {
      "code": 1000,
      "message": "message",
      "documentation_url": "documentation_url",
      "source": {
        "pointer": "pointer"
      }
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "message",
      "documentation_url": "documentation_url",
      "source": {
        "pointer": "pointer"
      }
    }
  ],
  "result": {
    "id": "00000000-0000-0000-0000-000000000000",
    "binding_status": "pending_deployment",
    "mtls_certificate_id": "00000000-0000-0000-0000-000000000000"
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "errors": [
    {
      "code": 1000,
      "message": "message",
      "documentation_url": "documentation_url",
      "source": {
        "pointer": "pointer"
      }
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "message",
      "documentation_url": "documentation_url",
      "source": {
        "pointer": "pointer"
      }
    }
  ],
  "result": {
    "id": "00000000-0000-0000-0000-000000000000",
    "binding_status": "pending_deployment",
    "mtls_certificate_id": "00000000-0000-0000-0000-000000000000"
  },
  "success": true
}
```