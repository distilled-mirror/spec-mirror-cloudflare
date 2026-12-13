---
title: "Query graph neighborhood from R2 Data Catalog"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query graph neighborhood from R2 Data Catalog

Path: API Reference › Cloudforce One › Stakeout › Graphs

`GET /accounts/{account_id}/cloudforce-one/events/graph`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/graph`

Expands the single-level relationship neighborhood of one or more seed nodes (event, indicator, or tag) from R2 Data Catalog. Seeds use compact id format (type:uuid), e.g. "event:550e8400-...". Multi-seed requests merge and deduplicate results server-side. Hydrates neighbor entities with summary data from Durable Objects. Supports filtering by relationship type and dataset scope.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventGraph.path.account_id`; string, required) — Account ID.

## Query parameters

- `seeds` (`get_EventGraph.query.seeds`; array of string, optional) — Comma-separated compact seed ids (type:uuid). Example: seeds=event:550e8400-...,indicator:661fa920-... Provide 1–50 entries; omitting seeds returns 400.
- `direction` (`get_EventGraph.query.direction`; string, optional) — Edge direction relative to each seed: out (seed→neighbors), in (neighbors→seed), both (default).
- `hydration` (`get_EventGraph.query.hydration`; string, optional) — Hydration strategy for neighbor nodes when expand=nodes is set. r2_join (default): use R2 JOIN query + DO fallback. do_only: use plain R2 query + hydrate all neighbors via Durable Objects.
- `limit` (`get_EventGraph.query.limit`; number, optional) — Max neighbors per seed (default: 100, max: 1000). Values above 1000 return 400.
- `max_nodes` (`get_EventGraph.query.max_nodes`; number, optional) — Total accumulated node cap across all seeds (default: 500, max: 1000). Values above 1000 return 400.
- `relationshipTypes` (`get_EventGraph.query.relationshipTypes`; array of string, optional) — Comma-separated relationship types to filter by. Allowed: tagged_with, appears_in, related_to, caused_by, attributed_to.
- `datasetIds` (`get_EventGraph.query.datasetIds`; array of string, optional) — Comma-separated dataset UUIDs to restrict neighbor scope, or one standalone scope value: 'operational' for readable intelligence datasets (isAnalytics=false), 'analytics' for readable analytics datasets (isAnalytics=true), or 'all'/'*' for every readable dataset including analytics datasets (the graph reads analytics relationships from R2). Intersected with access grants.
- `cursor` (`get_EventGraph.query.cursor`; string, optional) — Opaque pagination token. Only valid when seeds has exactly 1 entry; 400 otherwise.
- `expand` (`get_EventGraph.query.expand`; array of string, optional) — Comma-separated list of response sections to expand (hydrate). Allowed: `nodes`. Omitting `expand` returns identifier-only nodes.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/graph \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const graphs = await client.cloudforceOne.threatEvents.graph.list({ account_id: 'account_id' });

console.log(graphs.edges);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
graphs = client.cloudforce_one.threat_events.graph.list(
    account_id="account_id",
)
print(graphs.edges)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  graphs, err := client.CloudforceOne.ThreatEvents.Graph.List(context.TODO(), cloudforce_one.ThreatEventGraphListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", graphs.Edges)
}

```

## Responses

### 200

Returns merged graph neighborhood from R2 Data Catalog

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "edges": [
      {
        "id": "event:550e8400-e29b-41d4-a716-446655440000→indicator:661fa920-bbf3-4e71-9c55-2a3d8e7f1b04:appears_in",
        "relationshipType": "appears_in",
        "source": "event:550e8400-e29b-41d4-a716-446655440000",
        "sourceId": "550e8400-e29b-41d4-a716-446655440000",
        "sourceType": "event",
        "target": "indicator:661fa920-bbf3-4e71-9c55-2a3d8e7f1b04",
        "targetId": "661fa920-bbf3-4e71-9c55-2a3d8e7f1b04",
        "targetType": "indicator"
      }
    ],
    "node": null,
    "nodes": [
      {
        "attacker": "APT28",
        "category": "intrusion",
        "datasetId": "a1b2c3d4-0001-4000-8000-000000000001",
        "date": "2026-06-01T00:00:00Z",
        "event": "Attacker registered domain evil.example.com",
        "id": "event:550e8400-e29b-41d4-a716-446655440000",
        "role": "focal",
        "type": "event",
        "uuid": "550e8400-e29b-41d4-a716-446655440000"
      },
      {
        "datasetId": "a1b2c3d4-0001-4000-8000-000000000001",
        "id": "indicator:661fa920-bbf3-4e71-9c55-2a3d8e7f1b04",
        "indicatorType": "domain",
        "role": "focal",
        "type": "indicator",
        "uuid": "661fa920-bbf3-4e71-9c55-2a3d8e7f1b04",
        "value": "evil.example.com"
      },
      {
        "categoryId": "threat-actor",
        "id": "tag:772af1c8-dc4a-4a29-b3e6-4f8c9d2a6e71",
        "type": "tag",
        "uuid": "772af1c8-dc4a-4a29-b3e6-4f8c9d2a6e71",
        "value": "APT28"
      }
    ]
  },
  "result_info": {
    "count": 3,
    "cursor": null,
    "depth_reached": 1,
    "edge_count": 1,
    "has_more": false,
    "query_time_ms": 890,
    "seeds": [
      "event:550e8400-e29b-41d4-a716-446655440000",
      "indicator:661fa920-bbf3-4e71-9c55-2a3d8e7f1b04"
    ],
    "total_count": 3,
    "truncated": false
  },
  "success": true
}
```

- `errors` (`get_EventGraph.response.200.errors`; array of object, required)
- `messages` (`get_EventGraph.response.200.messages`; array of object, required)
- `result` (`get_EventGraph.response.200.result`; object, required)
  - `edges` (`get_EventGraph.response.200.result.edges`; array of object, required)
    - `id` (`get_EventGraph.response.200.result.edges.id`; string, required) — Deterministic composite edge id (source→target:relationshipType)
    - `relationshipType` (`get_EventGraph.response.200.result.edges.relationshipType`; string, required)
    - `source` (`get_EventGraph.response.200.result.edges.source`; string, required) — Compact id of the source node (type:uuid)
    - `sourceId` (`get_EventGraph.response.200.result.edges.sourceId`; string, required)
    - `sourceType` (`get_EventGraph.response.200.result.edges.sourceType`; string, required)
    - `target` (`get_EventGraph.response.200.result.edges.target`; string, required) — Compact id of the target node (type:uuid)
    - `targetId` (`get_EventGraph.response.200.result.edges.targetId`; string, required)
    - `targetType` (`get_EventGraph.response.200.result.edges.targetType`; string, required)
  - `node` (`get_EventGraph.response.200.result.node`; object, required, nullable) — Focal node object (legacy single-seed). Null when unavailable.
  - `nodes` (`get_EventGraph.response.200.result.nodes`; array of object, required)
- `success` (`get_EventGraph.response.200.success`; boolean, required)
- `result_info` (`get_EventGraph.response.200.result_info`; object, optional)
  - `count` (`get_EventGraph.response.200.result_info.count`; number, required) — Number of nodes in result.nodes (seeds + neighbors)
  - `edge_count` (`get_EventGraph.response.200.result_info.edge_count`; number, required) — Number of edges in result.edges
  - `query_time_ms` (`get_EventGraph.response.200.result_info.query_time_ms`; number, required) — Total query time in milliseconds
  - `total_count` (`get_EventGraph.response.200.result_info.total_count`; number, required) — Total count of nodes (same as count for this endpoint)
  - `cursor` (`get_EventGraph.response.200.result_info.cursor`; string, optional, nullable) — Opaque pagination cursor for the next page; null when exhausted or for multi-seed requests (single-seed only)
  - `depth_reached` (`get_EventGraph.response.200.result_info.depth_reached`; number, optional) — Traversal depth reached (always 1 for single-level)
  - `has_more` (`get_EventGraph.response.200.result_info.has_more`; boolean, optional) — True when a cursor is available for the next page (single-seed only)
  - `seeds` (`get_EventGraph.response.200.result_info.seeds`; array of string, optional) — Composite ids of the seed node(s) (type:uuid). Always an array, even for one seed.
  - `truncated` (`get_EventGraph.response.200.result_info.truncated`; boolean, optional) — True when results were capped (per-seed limit or max_nodes)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_EventGraph.response.400.errors`; array of object, required)
  - `message` (`get_EventGraph.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventGraph.response.400.result`; object, required)
- `success` (`get_EventGraph.response.400.success`; boolean, required)

### 404

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_EventGraph.response.404.errors`; array of object, required)
  - `message` (`get_EventGraph.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventGraph.response.404.result`; object, required)
- `success` (`get_EventGraph.response.404.success`; boolean, required)

### 500

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_EventGraph.response.500.errors`; array of object, required)
  - `message` (`get_EventGraph.response.500.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventGraph.response.500.result`; object, required)
- `success` (`get_EventGraph.response.500.success`; boolean, required)

### 503

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_EventGraph.response.503.errors`; array of object, required)
  - `message` (`get_EventGraph.response.503.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventGraph.response.503.result`; object, required)
- `success` (`get_EventGraph.response.503.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/graphs/methods/get/index.md
