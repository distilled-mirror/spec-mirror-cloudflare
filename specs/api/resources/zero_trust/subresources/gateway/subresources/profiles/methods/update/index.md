---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Update a Zero Trust Gateway profile
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Zero Trust](https://developers.cloudflare.com/api/resources/zero_trust)

[Gateway](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway)

[Profiles](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/profiles)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Update a Zero Trust Gateway profile

PUT/accounts/{account\_id}/gateway/profiles/{profile\_id}

Replace a profile’s name, description, and expression. Supply both name and expression; omitting description clears it. Names must remain unique within the account, ignoring case.

Expression changes apply to all rules referencing the profile. The API rejects changes that make any referencing rule invalid, and rejects changes to the derived section while rules reference the profile.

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

`Zero Trust Write`

##### P ath ParametersExpand Collapse

account\_id: string

Specify the Cloudflare account identifier.

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

profile\_id: string

Identify the resource with a UUID.

maxLength36

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(params)%20default%20%3E%20(param)%20profile_id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

expression: string

A wirefilter expression of 1 to 4096 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit. All selectors must belong to a single section (traffic, identity, or device posture), and the expression must be compatible with at least one Gateway filter. Profiles cannot reference other profiles using expand().

maxLength4096

minLength1

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20expression%20%3E%20(schema)>)

name: string

Profile name, unique within the account ignoring case. Must be between 1 and 200 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit.

maxLength200

minLength1

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20name%20%3E%20(schema)>)

description: optional string

A description of the profile. Defaults to an empty string when omitted on create or update.

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(params)%200%20%3E%20(param)%20description%20%3E%20(schema)>)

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

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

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

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

success: true

Indicate whether the API call was successful.

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

<details>

<summary>

result: optional object { id, compatible\_filters, created\_at, 6 more }

</summary>

id: string

The server-generated identifier of the profile.

maxLength36

<a href="#">Link to this property</a>

<details>

<summary>

compatible\_filters: array of "http" or "dns" or "dns\_resolver" or 2 more

The filters the profile is compatible with, derived from the expression.

</summary>

One of the following:

"http"

<a href="#">Link to this property</a>

"dns"

<a href="#">Link to this property</a>

"dns\_resolver"

<a href="#">Link to this property</a>

"l4"

<a href="#">Link to this property</a>

"egress"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

created\_at: string

The date and time the profile was created.

formatdate-time

<a href="#">Link to this property</a>

description: string

A description of the profile. Defaults to an empty string when omitted on create or update.

<a href="#">Link to this property</a>

expression: string

A wirefilter expression of 1 to 4096 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit. All selectors must belong to a single section (traffic, identity, or device posture), and the expression must be compatible with at least one Gateway filter. Profiles cannot reference other profiles using expand().

maxLength4096

minLength1

<a href="#">Link to this property</a>

name: string

Profile name, unique within the account ignoring case. Must be between 1 and 200 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit.

maxLength200

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

section: "traffic" or "identity" or "device\_posture"

The section the profile’s expression selects, derived from the expression.

</summary>

One of the following:

"traffic"

<a href="#">Link to this property</a>

"identity"

<a href="#">Link to this property</a>

"device\_posture"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

updated\_at: string

The date and time the profile was last updated.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

referencing\_count: optional object { rules }

A count of all rules that reference the profile, including rules the caller cannot read. Omitted when no rules reference the profile, and on create.

</summary>

rules: number

The number of Secure Web Gateway rules that reference the profile.

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(method)%20update%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

### Update a Zero Trust Gateway profile

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/profiles/$PROFILE_ID \
    -X PUT \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -d '{
          "expression": "http.request.host == \\"example.com\\"",
          "name": "Corporate HTTP profile",
          "description": "Matches corporate HTTP traffic."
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
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "compatible_filters": [
      "http"
    ],
    "created_at": "2014-01-01T05:20:00.12345Z",
    "description": "Matches corporate HTTP traffic.",
    "expression": "http.request.host == \"example.com\"",
    "name": "Corporate HTTP profile",
    "section": "traffic",
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "referencing_count": {
      "rules": 2
    }
  }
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
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "compatible_filters": [
      "http"
    ],
    "created_at": "2014-01-01T05:20:00.12345Z",
    "description": "Matches corporate HTTP traffic.",
    "expression": "http.request.host == \"example.com\"",
    "name": "Corporate HTTP profile",
    "section": "traffic",
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "referencing_count": {
      "rules": 2
    }
  }
}
```