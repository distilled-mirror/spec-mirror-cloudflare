---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Profiles
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Zero Trust](https://developers.cloudflare.com/api/resources/zero_trust)

[Gateway](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Profiles

##### [List Zero Trust Gateway profiles](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/profiles/methods/list)

GET/accounts/{account\_id}/gateway/profiles

##### [Create a Zero Trust Gateway profile](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/profiles/methods/create)

POST/accounts/{account\_id}/gateway/profiles

##### [Get a Zero Trust Gateway profile](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/profiles/methods/get)

GET/accounts/{account\_id}/gateway/profiles/{profile\_id}

##### [Update a Zero Trust Gateway profile](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/profiles/methods/update)

PUT/accounts/{account\_id}/gateway/profiles/{profile\_id}

##### [Delete a Zero Trust Gateway profile](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/profiles/methods/delete)

DELETE/accounts/{account\_id}/gateway/profiles/{profile\_id}

##### [List Zero Trust Gateway profile references](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/profiles/methods/references)

GET/accounts/{account\_id}/gateway/profiles/{profile\_id}/references

##### ModelsExpand Collapse

<details>

<summary>

ProfileListResponse object { id, compatible\_filters, created\_at, 6 more }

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

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(model)%20profile_list_response%20%3E%20(schema)>)

<details>

<summary>

ProfileCreateResponse object { id, compatible\_filters, created\_at, 6 more }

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

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(model)%20profile_create_response%20%3E%20(schema)>)

<details>

<summary>

ProfileGetResponse object { id, compatible\_filters, created\_at, 6 more }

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

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(model)%20profile_get_response%20%3E%20(schema)>)

<details>

<summary>

ProfileUpdateResponse object { id, compatible\_filters, created\_at, 6 more }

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

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(model)%20profile_update_response%20%3E%20(schema)>)

ProfileDeleteResponse = unknown

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(model)%20profile_delete_response%20%3E%20(schema)>)

<details>

<summary>

ProfileReferencesResponse object { referencing\_rules, total\_referencing\_count }

</summary>

<details>

<summary>

referencing\_rules: array of object { id, name }

The rules that reference the profile and that the caller can read. Rules the caller cannot read are omitted.

</summary>

id: string

Identify the resource with a UUID.

maxLength36

<a href="#">Link to this property</a>

name: string

The name of the referencing rule.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

total\_referencing\_count: number

The total number of rules that reference the profile, including rules the caller cannot read.

minimum0

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.gateway.profiles%20%3E%20(model)%20profile_references_response%20%3E%20(schema)>)