---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Show email unsubscribe details
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Alerting](https://developers.cloudflare.com/api/resources/alerting)

[Policies](https://developers.cloudflare.com/api/resources/alerting/subresources/policies)

[Email](https://developers.cloudflare.com/api/resources/alerting/subresources/policies/subresources/email)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Show email unsubscribe details

GET/accounts/{account\_id}/alerting/v3/policies/{policy\_id}/email/unsubscribe

Shows details for unsubscribing an email address from a notification policy.

##### Security

##### Accepted Permissions (at least one required)

`Observability Write` `Observability Read` `Zero Trust: PII Read` `Notifications Write` `Notifications Read` `Account Settings Write` `Account Settings Read`

##### P ath ParametersExpand Collapse

account\_id: string

The account id

maxLength32

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

policy\_id: string

The unique identifier of a notification policy

maxLength32

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(params)%20default%20%3E%20(param)%20policy_id%20%3E%20(schema)>)

##### Q uery ParametersExpand Collapse

token: string

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(params)%20default%20%3E%20(param)%20token%20%3E%20(schema)>)

email: string

formatemail

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(params)%20default%20%3E%20(param)%20email%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

errors: array of object { message, code }

</summary>

message: string

<a href="#">Link to this property</a>

code: optional number

minimum1000

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

<details>

<summary>

messages: array of object { message, code }

</summary>

message: string

<a href="#">Link to this property</a>

code: optional number

minimum1000

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

success: true

Whether the API call was successful

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

<details>

<summary>

result: optional object { id, token, account\_id, 2 more }

Response body for the GET show-unsubscribe-details endpoint. All fields are populated.

</summary>

id: optional string

The unique identifier of a notification policy

maxLength32

<a href="#">Link to this property</a>

token: optional string

<a href="#">Link to this property</a>

account\_id: optional string

The account id

maxLength32

<a href="#">Link to this property</a>

email: optional string

formatemail

<a href="#">Link to this property</a>

name: optional string

Name of the policy.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20alerting.policies.email%20%3E%20(method)%20details%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

### Show email unsubscribe details

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/policies/$POLICY_ID/email/unsubscribe \
    -H "X-Auth-Email: $CLOUDFLARE_EMAIL" \
    -H "X-Auth-Key: $CLOUDFLARE_API_KEY"
```

200 example

```
{
  "errors": [
    {
      "message": "message",
      "code": 1000
    }
  ],
  "messages": [
    {
      "message": "message",
      "code": 1000
    }
  ],
  "success": true,
  "result": {
    "id": "0da2b59ef118439d8097bdfb215203c9",
    "token": "token",
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "email": "dev@stainless.com",
    "name": "SSL Notification Event Policy"
  }
}
```

##### Returns Examples

200 example

```
{
  "errors": [
    {
      "message": "message",
      "code": 1000
    }
  ],
  "messages": [
    {
      "message": "message",
      "code": 1000
    }
  ],
  "success": true,
  "result": {
    "id": "0da2b59ef118439d8097bdfb215203c9",
    "token": "token",
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "email": "dev@stainless.com",
    "name": "SSL Notification Event Policy"
  }
}
```