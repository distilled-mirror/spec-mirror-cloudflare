---
title: "Get folder tree structure"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get folder tree structure

Path: API Reference › Cloudforce One › Rules › Tree

`GET /accounts/{account_id}/cloudforce-one/rules/tree`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/tree`

Get the folder tree structure for rules navigation.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-get-rule-tree.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules tree get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/tree \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Folder tree structure.

#### Example

```json
{
  "tree": [
    {
      "children": [
        {
          "children": [],
          "count": 15,
          "name": "workers",
          "path": "yara/workers"
        }
      ],
      "count": 15,
      "name": "workers",
      "path": "yara/workers"
    }
  ]
}
```

- `tree` (`cloudforce-one-get-rule-tree.response.200.tree`; array of object, required)
  - `children` (`cloudforce-one-get-rule-tree.response.200.tree.children`; array of object, required)
    - `children` (`cloudforce-one-get-rule-tree.response.200.tree.children.children`; array of cloudforce-one\_TreeNode, required)
    - `count` (`cloudforce-one-get-rule-tree.response.200.tree.children.count`; number, required)
      - example: `15`
    - `name` (`cloudforce-one-get-rule-tree.response.200.tree.children.name`; string, required)
      - example: `"workers"`
    - `path` (`cloudforce-one-get-rule-tree.response.200.tree.children.path`; string, required)
      - example: `"yara/workers"`
  - `count` (`cloudforce-one-get-rule-tree.response.200.tree.count`; number, required)
    - example: `15`
  - `name` (`cloudforce-one-get-rule-tree.response.200.tree.name`; string, required)
    - example: `"workers"`
  - `path` (`cloudforce-one-get-rule-tree.response.200.tree.path`; string, required)
    - example: `"yara/workers"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-rule-tree.response.401.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/tree/methods/get/index.md
