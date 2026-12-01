---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Test a Notification policy
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Alerting](https://developers.cloudflare.com/api/resources/alerting)

[Policies](https://developers.cloudflare.com/api/resources/alerting/subresources/policies)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Test a Notification policy

POST/accounts/{account\_id}/alerting/v3/policies/{policy\_id}/test

Send a test notification for a policy to verify delivery mechanisms are working as expected.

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

`Observability Write` `Notifications Write` `Account Settings Write`

##### P ath ParametersExpand Collapse

account\_id: string

The account id

maxLength32

[Link to this property](#)%20alerting.policies%20%3E%20(method)%20test%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

policy\_id: string

The unique identifier of a notification policy

maxLength32

[Link to this property](#)%20alerting.policies%20%3E%20(method)%20test%20%3E%20(params)%20default%20%3E%20(param)%20policy_id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

<details>

<summary>

severity: optional 0 or 1 or 2 or 2 more

Severity level for the test alert. Defaults to INFO (1) if omitted.

</summary>

One of the following:

0

<a href="#">Link to this property</a>

1

<a href="#">Link to this property</a>

2

<a href="#">Link to this property</a>

3

<a href="#">Link to this property</a>

4

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20alerting.policies%20%3E%20(method)%20test%20%3E%20(params)%200%20%3E%20(param)%20severity%20%3E%20(schema)>)

source: optional string

Source identifier for the test alert.

[Link to this property](#)%20alerting.policies%20%3E%20(method)%20test%20%3E%20(params)%200%20%3E%20(param)%20source%20%3E%20(schema)>)

state\_correlation\_id: optional string

Correlation ID for stateful test alerts. Required when state\_event is set.

[Link to this property](#)%20alerting.policies%20%3E%20(method)%20test%20%3E%20(params)%200%20%3E%20(param)%20state_correlation_id%20%3E%20(schema)>)

<details>

<summary>

state\_event: optional 0 or 1 or 2

State event type for stateful test alerts. Use with state\_correlation\_id.

</summary>

One of the following:

0

<a href="#">Link to this property</a>

1

<a href="#">Link to this property</a>

2

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20alerting.policies%20%3E%20(method)%20test%20%3E%20(params)%200%20%3E%20(param)%20state_event%20%3E%20(schema)>)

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

[Link to this property](#)%20alerting.policies%20%3E%20(model)%20policy_test_response%20%3E%20(schema)%20%3E%20(property)%20errors>)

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

[Link to this property](#)%20alerting.policies%20%3E%20(model)%20policy_test_response%20%3E%20(schema)%20%3E%20(property)%20messages>)

success: true

Whether the API call was successful

[Link to this property](#)%20alerting.policies%20%3E%20(model)%20policy_test_response%20%3E%20(schema)%20%3E%20(property)%20success>)

### Test a Notification policy

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/policies/$POLICY_ID/test \
    -X POST \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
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
  "success": true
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
  "success": true
}
```