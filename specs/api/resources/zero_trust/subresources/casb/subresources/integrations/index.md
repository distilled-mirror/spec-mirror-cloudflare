---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Integrations
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Zero Trust](https://developers.cloudflare.com/api/resources/zero_trust)

[Casb](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Integrations

##### [List integrations](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb/subresources/integrations/methods/list)

GET/accounts/{account\_id}/one/integrations

##### [Get integration details](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb/subresources/integrations/methods/get)

GET/accounts/{account\_id}/one/integrations/{id}

##### [Create integration](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb/subresources/integrations/methods/create)

POST/accounts/{account\_id}/one/integrations

##### [Update integration](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb/subresources/integrations/methods/update)

PATCH/accounts/{account\_id}/one/integrations/{id}

##### [Delete integration](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb/subresources/integrations/methods/delete)

DELETE/accounts/{account\_id}/one/integrations/{id}

##### [Pause integration](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb/subresources/integrations/methods/pause)

POST/accounts/{account\_id}/one/integrations/{id}/pause

##### [Resume integration](https://developers.cloudflare.com/api/resources/zero_trust/subresources/casb/subresources/integrations/methods/resume)

POST/accounts/{account\_id}/one/integrations/{id}/resume

##### ModelsExpand Collapse

<details>

<summary>

IntegrationListResponse object { id, application, auth\_method, 7 more }

Serializer for v2 integration list responses.

</summary>

id: string

Integration ID.

formatuuid

<a href="#">Link to this property</a>

application: map\[string]

<a href="#">Link to this property</a>

<details>

<summary>

auth\_method: object { id, display\_name }

The integration’s authentication method.

</summary>

id: string

<a href="#">Link to this property</a>

display\_name: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

config: object { gitlab }

Vendor-specific integration configuration.

</summary>

<details>

<summary>

gitlab: optional object { groups, projects }

GitLab-specific configuration. Present only for GitLab integrations.

</summary>

<details>

<summary>

groups: array of object { id, display\_name, path, uri }

Selected top-level GitLab groups.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

projects: array of object { id, display\_name, path, uri }

Selected GitLab projects.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

created: string

When the integration was created.

formatdate-time

<a href="#">Link to this property</a>

is\_paused: boolean

Whether the user paused the integration.

<a href="#">Link to this property</a>

name: string

Name of the integration.

<a href="#">Link to this property</a>

status: string

Integration status.

<a href="#">Link to this property</a>

updated: string

When the integration was last updated.

formatdate-time

<a href="#">Link to this property</a>

use\_cases: array of string

Use cases enabled for the integration.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.casb.integrations%20%3E%20(model)%20integration_list_response%20%3E%20(schema)>)

<details>

<summary>

IntegrationGetResponse object { id, application, auth\_method, 12 more }

The requested item.

</summary>

id: string

Integration ID.

formatuuid

<a href="#">Link to this property</a>

application: map\[string]

<a href="#">Link to this property</a>

auth\_method: map\[string]

The integration’s authentication method.

<a href="#">Link to this property</a>

<details>

<summary>

authorization\_link: object { components, link }

Authorization link for the integration.

</summary>

components: map\[unknown]

<a href="#">Link to this property</a>

link: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

config: object { gitlab }

Vendor-specific integration configuration.

</summary>

<details>

<summary>

gitlab: optional object { groups, projects }

GitLab-specific configuration. Present only for GitLab integrations.

</summary>

<details>

<summary>

groups: array of object { id, display\_name, path, uri }

Selected top-level GitLab groups.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

projects: array of object { id, display\_name, path, uri }

Selected GitLab projects.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

created: string

When the integration was created.

formatdate-time

<a href="#">Link to this property</a>

credentials\_expiry: string

Credentials expiry time.

formatdate-time

<a href="#">Link to this property</a>

dlp\_profiles: array of string

DLP Profiles enabled for the integration.

<a href="#">Link to this property</a>

health\_details: array of map\[unknown]

Health details with remediation hints.

<a href="#">Link to this property</a>

is\_paused: boolean

Whether the user paused the integration.

<a href="#">Link to this property</a>

last\_hydrated: string

Last time the integration was hydrated.

formatdate-time

<a href="#">Link to this property</a>

name: string

Name of the integration.

<a href="#">Link to this property</a>

status: string

Integration status.

<a href="#">Link to this property</a>

updated: string

When the integration was last updated.

formatdate-time

<a href="#">Link to this property</a>

use\_cases: array of map\[unknown]

Use cases enabled for the integration.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.casb.integrations%20%3E%20(model)%20integration_get_response%20%3E%20(schema)>)

<details>

<summary>

IntegrationCreateResponse object { id, application, auth\_method, 12 more }

The requested item.

</summary>

id: string

Integration ID.

formatuuid

<a href="#">Link to this property</a>

application: map\[string]

<a href="#">Link to this property</a>

auth\_method: map\[string]

The integration’s authentication method.

<a href="#">Link to this property</a>

<details>

<summary>

authorization\_link: object { components, link }

Authorization link for the integration.

</summary>

components: map\[unknown]

<a href="#">Link to this property</a>

link: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

config: object { gitlab }

Vendor-specific integration configuration.

</summary>

<details>

<summary>

gitlab: optional object { groups, projects }

GitLab-specific configuration. Present only for GitLab integrations.

</summary>

<details>

<summary>

groups: array of object { id, display\_name, path, uri }

Selected top-level GitLab groups.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

projects: array of object { id, display\_name, path, uri }

Selected GitLab projects.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

created: string

When the integration was created.

formatdate-time

<a href="#">Link to this property</a>

credentials\_expiry: string

Credentials expiry time.

formatdate-time

<a href="#">Link to this property</a>

dlp\_profiles: array of string

DLP Profiles enabled for the integration.

<a href="#">Link to this property</a>

health\_details: array of map\[unknown]

Health details with remediation hints.

<a href="#">Link to this property</a>

is\_paused: boolean

Whether the user paused the integration.

<a href="#">Link to this property</a>

last\_hydrated: string

Last time the integration was hydrated.

formatdate-time

<a href="#">Link to this property</a>

name: string

Name of the integration.

<a href="#">Link to this property</a>

status: string

Integration status.

<a href="#">Link to this property</a>

updated: string

When the integration was last updated.

formatdate-time

<a href="#">Link to this property</a>

use\_cases: array of map\[unknown]

Use cases enabled for the integration.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.casb.integrations%20%3E%20(model)%20integration_create_response%20%3E%20(schema)>)

<details>

<summary>

IntegrationUpdateResponse object { id, application, auth\_method, 12 more }

The requested item.

</summary>

id: string

Integration ID.

formatuuid

<a href="#">Link to this property</a>

application: map\[string]

<a href="#">Link to this property</a>

auth\_method: map\[string]

The integration’s authentication method.

<a href="#">Link to this property</a>

<details>

<summary>

authorization\_link: object { components, link }

Authorization link for the integration.

</summary>

components: map\[unknown]

<a href="#">Link to this property</a>

link: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

config: object { gitlab }

Vendor-specific integration configuration.

</summary>

<details>

<summary>

gitlab: optional object { groups, projects }

GitLab-specific configuration. Present only for GitLab integrations.

</summary>

<details>

<summary>

groups: array of object { id, display\_name, path, uri }

Selected top-level GitLab groups.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

projects: array of object { id, display\_name, path, uri }

Selected GitLab projects.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

created: string

When the integration was created.

formatdate-time

<a href="#">Link to this property</a>

credentials\_expiry: string

Credentials expiry time.

formatdate-time

<a href="#">Link to this property</a>

dlp\_profiles: array of string

DLP Profiles enabled for the integration.

<a href="#">Link to this property</a>

health\_details: array of map\[unknown]

Health details with remediation hints.

<a href="#">Link to this property</a>

is\_paused: boolean

Whether the user paused the integration.

<a href="#">Link to this property</a>

last\_hydrated: string

Last time the integration was hydrated.

formatdate-time

<a href="#">Link to this property</a>

name: string

Name of the integration.

<a href="#">Link to this property</a>

status: string

Integration status.

<a href="#">Link to this property</a>

updated: string

When the integration was last updated.

formatdate-time

<a href="#">Link to this property</a>

use\_cases: array of map\[unknown]

Use cases enabled for the integration.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.casb.integrations%20%3E%20(model)%20integration_update_response%20%3E%20(schema)>)

<details>

<summary>

IntegrationPauseResponse object { id, application, auth\_method, 12 more }

The requested item.

</summary>

id: string

Integration ID.

formatuuid

<a href="#">Link to this property</a>

application: map\[string]

<a href="#">Link to this property</a>

auth\_method: map\[string]

The integration’s authentication method.

<a href="#">Link to this property</a>

<details>

<summary>

authorization\_link: object { components, link }

Authorization link for the integration.

</summary>

components: map\[unknown]

<a href="#">Link to this property</a>

link: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

config: object { gitlab }

Vendor-specific integration configuration.

</summary>

<details>

<summary>

gitlab: optional object { groups, projects }

GitLab-specific configuration. Present only for GitLab integrations.

</summary>

<details>

<summary>

groups: array of object { id, display\_name, path, uri }

Selected top-level GitLab groups.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

projects: array of object { id, display\_name, path, uri }

Selected GitLab projects.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

created: string

When the integration was created.

formatdate-time

<a href="#">Link to this property</a>

credentials\_expiry: string

Credentials expiry time.

formatdate-time

<a href="#">Link to this property</a>

dlp\_profiles: array of string

DLP Profiles enabled for the integration.

<a href="#">Link to this property</a>

health\_details: array of map\[unknown]

Health details with remediation hints.

<a href="#">Link to this property</a>

is\_paused: boolean

Whether the user paused the integration.

<a href="#">Link to this property</a>

last\_hydrated: string

Last time the integration was hydrated.

formatdate-time

<a href="#">Link to this property</a>

name: string

Name of the integration.

<a href="#">Link to this property</a>

status: string

Integration status.

<a href="#">Link to this property</a>

updated: string

When the integration was last updated.

formatdate-time

<a href="#">Link to this property</a>

use\_cases: array of map\[unknown]

Use cases enabled for the integration.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.casb.integrations%20%3E%20(model)%20integration_pause_response%20%3E%20(schema)>)

<details>

<summary>

IntegrationResumeResponse object { id, application, auth\_method, 12 more }

The requested item.

</summary>

id: string

Integration ID.

formatuuid

<a href="#">Link to this property</a>

application: map\[string]

<a href="#">Link to this property</a>

auth\_method: map\[string]

The integration’s authentication method.

<a href="#">Link to this property</a>

<details>

<summary>

authorization\_link: object { components, link }

Authorization link for the integration.

</summary>

components: map\[unknown]

<a href="#">Link to this property</a>

link: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

config: object { gitlab }

Vendor-specific integration configuration.

</summary>

<details>

<summary>

gitlab: optional object { groups, projects }

GitLab-specific configuration. Present only for GitLab integrations.

</summary>

<details>

<summary>

groups: array of object { id, display\_name, path, uri }

Selected top-level GitLab groups.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

projects: array of object { id, display\_name, path, uri }

Selected GitLab projects.

</summary>

id: string

GitLab resource ID as a string-encoded positive integer.

<a href="#">Link to this property</a>

display\_name: string

Human-readable GitLab resource name.

<a href="#">Link to this property</a>

path: string

Full GitLab resource path.

<a href="#">Link to this property</a>

uri: string

URI of the GitLab resource page.

formaturi

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

created: string

When the integration was created.

formatdate-time

<a href="#">Link to this property</a>

credentials\_expiry: string

Credentials expiry time.

formatdate-time

<a href="#">Link to this property</a>

dlp\_profiles: array of string

DLP Profiles enabled for the integration.

<a href="#">Link to this property</a>

health\_details: array of map\[unknown]

Health details with remediation hints.

<a href="#">Link to this property</a>

is\_paused: boolean

Whether the user paused the integration.

<a href="#">Link to this property</a>

last\_hydrated: string

Last time the integration was hydrated.

formatdate-time

<a href="#">Link to this property</a>

name: string

Name of the integration.

<a href="#">Link to this property</a>

status: string

Integration status.

<a href="#">Link to this property</a>

updated: string

When the integration was last updated.

formatdate-time

<a href="#">Link to this property</a>

use\_cases: array of map\[unknown]

Use cases enabled for the integration.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20zero_trust.casb.integrations%20%3E%20(model)%20integration_resume_response%20%3E%20(schema)>)