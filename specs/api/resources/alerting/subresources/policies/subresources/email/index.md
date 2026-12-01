---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Email
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Alerting](https://developers.cloudflare.com/api/resources/alerting)

[Policies](https://developers.cloudflare.com/api/resources/alerting/subresources/policies)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Email

##### [Show email unsubscribe details](https://developers.cloudflare.com/api/resources/alerting/subresources/policies/subresources/email/methods/details)

GET/accounts/{account\_id}/alerting/v3/policies/{policy\_id}/email/unsubscribe

##### [Unsubscribe email from a Notification policy](https://developers.cloudflare.com/api/resources/alerting/subresources/policies/subresources/email/methods/unsubscribe)

POST/accounts/{account\_id}/alerting/v3/policies/{policy\_id}/email/unsubscribe

##### ModelsExpand Collapse

<details>

<summary>

EmailDetailsResponse object { id, token, account\_id, 2 more }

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

[Link to this property](#)%20alerting.policies.email%20%3E%20(model)%20email_details_response%20%3E%20(schema)>)

<details>

<summary>

EmailUnsubscribeResponse object { id, account\_id, email }

Response body for the POST unsubscribe endpoint. name and token are not returned.

</summary>

id: optional string

The unique identifier of a notification policy

maxLength32

<a href="#">Link to this property</a>

account\_id: optional string

The account id

maxLength32

<a href="#">Link to this property</a>

email: optional string

formatemail

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20alerting.policies.email%20%3E%20(model)%20email_unsubscribe_response%20%3E%20(schema)>)