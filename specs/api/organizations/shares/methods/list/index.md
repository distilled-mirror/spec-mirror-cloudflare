---
title: "List organization shares"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List organization shares

Path: API Reference › Organizations › Shares

`GET /organizations/{organization_id}/shares`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/shares`

Lists all organization shares.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`organization-shares-list.path.organization_id`; string, required) — Organization identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `status` (`organization-shares-list.query.status`; string, optional) — Filter shares by status.
  - one of `"active"`, `"deleting"`, `"deleted"`
- `order` (`organization-shares-list.query.order`; string, optional) — Order shares by values in the given field.
  - one of `"name"`, `"created"` · default: `"created"`
- `direction` (`organization-shares-list.query.direction`; string, optional) — Direction to sort objects.
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `page` (`organization-shares-list.query.page`; integer, optional) — Page number. Defaults to `1` when omitted.
  - minimum: `1` · default: `1` · example: `2`
- `per_page` (`organization-shares-list.query.per_page`; integer, optional) — Number of objects to return per page. Defaults to `20` when omitted.
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf organizations shares list \
    --organization-id <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/shares \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List organization shares response.

#### Example

```json
{
  "errors": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 50
  },
  "result": [
    {
      "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "account_name": "Account A",
      "associated_recipient_count": 10,
      "associating_recipient_count": 1,
      "created": "2023-09-21T18:56:32.624632Z",
      "disassociated_recipient_count": 0,
      "disassociating_recipient_count": 0,
      "id": "3fd85f74b32742f1bff64a85009dda07",
      "kind": "sent",
      "modified": "2023-09-21T18:56:32.624632Z",
      "name": "My Shared WAF Managed Rule",
      "organization_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "resources": [
        {
          "created": "2023-09-21T18:56:32.624632Z",
          "id": "023e105f4ecef8ad9ca31a8372d0c353",
          "meta": {},
          "modified": "2023-09-21T18:56:32.624632Z",
          "resource_account_id": "023e105f4ecef8ad9ca31a8372d0c353",
          "resource_id": "0a679032-bbb2-4b7e-9acc-dd5c5cb27a17",
          "resource_type": "custom-ruleset",
          "resource_version": 0,
          "status": "active"
        }
      ],
      "status": "active",
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "target_type": "account"
    }
  ]
}
```

- `errors` (`organization-shares-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`organization-shares-list.response.200.errors.code`; integer, required)
  - `message` (`organization-shares-list.response.200.errors.message`; string, required)
- `success` (`organization-shares-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result_info` (`organization-shares-list.response.200.result_info`; object, optional)
  - `count` (`organization-shares-list.response.200.result_info.count`; integer, optional) — Number of results on the current page.
    - example: `1`
  - `page` (`organization-shares-list.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`organization-shares-list.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`organization-shares-list.response.200.result_info.total_count`; integer, optional) — Total number of results matching the current filters before pagination.
    - example: `2000`
  - `total_pages` (`organization-shares-list.response.200.result_info.total_pages`; integer, optional) — Total number of pages using the given per page.
    - example: `50`
- `result` (`organization-shares-list.response.200.result`; array of object, optional)
  - `account_id` (`organization-shares-list.response.200.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `account_name` (`organization-shares-list.response.200.result.account_name`; string, required) — The display name of an account.
    - example: `"Account A"`
  - `created` (`organization-shares-list.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`organization-shares-list.response.200.result.id`; string, required) — Share identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`organization-shares-list.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`organization-shares-list.response.200.result.name`; string, required) — The name of the share.
    - example: `"My Shared WAF Managed Rule"`
  - `organization_id` (`organization-shares-list.response.200.result.organization_id`; string, required) — Organization identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `status` (`organization-shares-list.response.200.result.status`; string, required)
    - one of `"active"`, `"deleting"`, `"deleted"`
  - `target_type` (`organization-shares-list.response.200.result.target_type`; string, required)
    - one of `"account"`, `"organization"`
  - `associated_recipient_count` (`organization-shares-list.response.200.result.associated_recipient_count`; integer, optional) — The number of recipients in the 'associated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `10`
  - `associating_recipient_count` (`organization-shares-list.response.200.result.associating_recipient_count`; integer, optional) — The number of recipients in the 'associating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `1`
  - `disassociated_recipient_count` (`organization-shares-list.response.200.result.disassociated_recipient_count`; integer, optional) — The number of recipients in the 'disassociated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `disassociating_recipient_count` (`organization-shares-list.response.200.result.disassociating_recipient_count`; integer, optional) — The number of recipients in the 'disassociating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `kind` (`organization-shares-list.response.200.result.kind`; string, optional)
    - one of `"sent"`, `"received"`
  - `resources` (`organization-shares-list.response.200.result.resources`; array of object, optional) — A list of resources that are part of the share. This field is only included when requested via the 'include_resources' parameter.
    - `created` (`organization-shares-list.response.200.result.resources.created`; string, required) — When the object was created.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `id` (`organization-shares-list.response.200.result.resources.id`; string, required) — Share Resource identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`organization-shares-list.response.200.result.resources.meta`; object, required) — Resource Metadata.
    - `modified` (`organization-shares-list.response.200.result.resources.modified`; string, required) — When the object was last modified.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `resource_account_id` (`organization-shares-list.response.200.result.resources.resource_account_id`; string, required) — Account identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource_id` (`organization-shares-list.response.200.result.resources.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
      - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
    - `resource_type` (`organization-shares-list.response.200.result.resources.resource_type`; string, required) — Resource Type.
      - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
    - `resource_version` (`organization-shares-list.response.200.result.resources.resource_version`; integer, required) — Resource Version.
    - `status` (`organization-shares-list.response.200.result.resources.status`; string, required) — Resource Status.
      - one of `"active"`, `"deleting"`, `"deleted"`
  - `tags` (`organization-shares-list.response.200.result.tags`; map of string, optional) — Tags associated with the share. Included in create and update responses when tags are supplied, and in read responses when the `include_tags_from` parameter is set.

### 4XX

List organization shares response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-shares-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`organization-shares-list.response.4XX.result`; object, required, nullable)
- `success` (`organization-shares-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

List organization shares response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-shares-list.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`organization-shares-list.response.5XX.result`; object, required, nullable)
- `success` (`organization-shares-list.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/organizations/shares/methods/list/index.md
