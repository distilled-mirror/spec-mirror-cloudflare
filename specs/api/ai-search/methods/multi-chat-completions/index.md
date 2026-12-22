---
title: "Multi-Instance Chat Completions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Multi-Instance Chat Completions

Path: API Reference › AI Search

`POST /accounts/{account_id}/ai-search/namespaces/{name}/chat/completions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{name}/chat/completions`

Performs a chat completion request against multiple AI Search instances in parallel, merging retrieved content as context for generating a response.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-namespace-multi-instance-chat-completion.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `name` (`ai-search-namespace-multi-instance-chat-completion.path.name`; string, required) — Namespace name.
  - example: `"my-namespace"`

## Request body

- `ai_search_options` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options`; object, required)
  - `instance_ids` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.instance_ids`; array of string, required)
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$`
  - `cache` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.cache`; object, optional)
    - `cache_threshold` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.cache.cache_threshold`; string, optional)
      - one of `"super_strict_match"`, `"close_enough"`, `"flexible_friend"`, `"anything_goes"`
    - `enabled` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.cache.enabled`; boolean, optional)
  - `custom_metadata` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.custom_metadata`; map of any of, optional) — Metadata added to AI Gateway logs for requests this operation triggers. Accepts up to 2 string, number, or boolean entries. Reserved keys: 'ai-search', 'task', 'origin', and any key beginning with 'cf.'.
    - example: `{"test":true,"user_id":"user-123"}`
  - `query_rewrite` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.query_rewrite`; object, optional)
    - `enabled` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.query_rewrite.enabled`; boolean, optional)
    - `model` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.query_rewrite.model`; string, optional) — A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.
    - `rewrite_prompt` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.query_rewrite.rewrite_prompt`; string, optional)
  - `reranking` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.reranking`; object, optional)
    - `enabled` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.reranking.enabled`; boolean, optional)
    - `match_threshold` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.reranking.match_threshold`; number, optional) — Minimum reranker relevance score a chunk must reach to be returned. When omitted, falls back to the instance-level score_threshold, then to 0.4.
      - maximum: `1` · minimum: `0`
    - `model` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.reranking.model`; string, optional)
  - `retrieval` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval`; object, optional)
    - `boost_by` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.boost_by`; array of object, optional) — Metadata fields to boost search results by. Overrides the instance-level boost_by config. Direction defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields. Fields must match 'timestamp' or a defined custom_metadata field.
      - example: `[{"direction":"desc","field":"timestamp"}]`
      - `field` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.boost_by.field`; string, required) — Metadata field name to boost by. Use 'timestamp' for document freshness, or any custom_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not_exists); text/boolean fields only support exists/not_exists.
        - maxLength: `64` · minLength: `1` · example: `"timestamp"`
      - `direction` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.boost_by.direction`; string, optional) — Boost direction. 'desc' = higher values rank higher (e.g. newer timestamps). 'asc' = lower values rank higher. 'exists' = boost chunks that have the field. 'not_exists' = boost chunks that lack the field. Optional — defaults to 'asc' for numeric/datetime fields, 'exists' for text/boolean fields.
        - one of `"asc"`, `"desc"`, `"exists"`, `"not_exists"`
    - `context_expansion` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.context_expansion`; integer, optional)
      - maximum: `3` · minimum: `0` · default: `0`
    - `filters` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.filters`; object, optional)
    - `fusion_method` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.fusion_method`; string, optional)
      - one of `"max"`, `"rrf"`
    - `keyword_match_mode` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.keyword_match_mode`; string, optional) — Controls which documents become candidates for BM25 scoring. 'and' restricts candidates to documents containing all query terms; 'or' includes any document containing at least one term and ranks results according to BM25 relevance. When omitted, falls back to the instance-level retrieval_options.keyword_match_mode, then to 'and'.
      - one of `"and"`, `"or"`
    - `match_threshold` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.match_threshold`; number, optional) — Minimum score a chunk must reach to be returned. When omitted, each instance's chunks are filtered by that instance's score_threshold, capped at the lower of the first instance's score_threshold and 0.4.
      - maximum: `1` · minimum: `0`
    - `max_num_results` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.max_num_results`; integer, optional) — Maximum number of merged results to return. When omitted, defaults to the first instance's max_num_results, then 10.
      - maximum: `50` · minimum: `1`
    - `retrieval_type` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.retrieval_type`; string, optional)
      - one of `"vector"`, `"keyword"`, `"hybrid"`
    - `return_on_failure` (`ai-search-namespace-multi-instance-chat-completion.ai_search_options.retrieval.return_on_failure`; boolean, optional)
      - default: `true`
- `messages` (`ai-search-namespace-multi-instance-chat-completion.messages`; array of object, required)
  - `content` (`ai-search-namespace-multi-instance-chat-completion.messages.content`; any of, required)
    - any of the following:
      - `string`
      - `array<one of>`
        - one of the following:
          - `object`
            - `text` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.1.text`; string, required)
              - minLength: `1`
            - `type` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.1.type`; string, required)
              - one of `"text"`
          - `object`
            - `image_url` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.2.image_url`; object, required)
              - `url` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.2.image_url.url`; string, required)
                - maxLength: `20971520` · minLength: `1`
            - `type` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.2.type`; string, required)
              - one of `"image_url"`
          - `object`
            - `file` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.3.file`; object, required)
              - `filename` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.3.file.filename`; string, required)
                - maxLength: `255` · minLength: `1`
              - `file_data` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.3.file.file_data`; string, optional)
                - maxLength: `13981144` · minLength: `1`
              - `file_id` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.3.file.file_id`; string, optional)
            - `type` (`ai-search-namespace-multi-instance-chat-completion.messages.content.2.3.type`; string, required)
              - one of `"file"`
      - `string`: one of `null`
  - `role` (`ai-search-namespace-multi-instance-chat-completion.messages.role`; string, required)
    - one of `"system"`, `"developer"`, `"user"`, `"assistant"`, `"tool"`
- `model` (`ai-search-namespace-multi-instance-chat-completion.model`; string, optional) — A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.
- `stream` (`ai-search-namespace-multi-instance-chat-completion.stream`; boolean, optional)

## Example request

```json
{
  "ai_search_options": {
    "cache": {
      "cache_threshold": "super_strict_match",
      "enabled": true
    },
    "custom_metadata": {
      "test": true,
      "user_id": "user-123"
    },
    "instance_ids": [
      "my-ai-search"
    ],
    "query_rewrite": {
      "enabled": true,
      "model": "string",
      "rewrite_prompt": "string"
    },
    "reranking": {
      "enabled": true,
      "match_threshold": 1,
      "model": "string"
    },
    "retrieval": {
      "boost_by": [
        {
          "direction": "desc",
          "field": "timestamp"
        }
      ],
      "context_expansion": 0,
      "filters": {},
      "fusion_method": "max",
      "keyword_match_mode": "and",
      "match_threshold": 1,
      "max_num_results": 1,
      "retrieval_type": "vector",
      "return_on_failure": true
    }
  },
  "messages": [
    {
      "content": "string",
      "role": "system"
    }
  ],
  "model": "string",
  "stream": true
}
```

## Code samples

### cf CLI

```cf
cf ai-search multi-chat-completions \
    --namespace <namespace> \
    --ai-search-options-instance-ids <ai-search-options-instance-ids> \
    --messages <messages>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAME/chat/completions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ai_search_options":{"instance_ids":["my-ai-search"]},"messages":[{"content":"<value>","role":"system"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.chatCompletions('my-namespace', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  ai_search_options: { instance_ids: ['my-ai-search'] },
  messages: [{ content: 'string', role: 'system' }],
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.aisearch.namespaces.chat_completions(
    name="my-namespace",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    aisearch_options={
        "instance_ids": ["my-ai-search"]
    },
    messages=[{
        "content": "string",
        "role": "system",
    }],
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AISearch.Namespaces.ChatCompletions(
    context.TODO(),
    "my-namespace",
    ai_search.NamespaceChatCompletionsParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
      AISearchOptions: cloudflare.F(ai_search.NamespaceChatCompletionsParamsAISearchOptions{
        InstanceIDs: cloudflare.F([]string{"my-ai-search"}),
      }),
      Messages: cloudflare.F([]ai_search.NamespaceChatCompletionsParamsMessage{ai_search.NamespaceChatCompletionsParamsMessage{
        Content: cloudflare.F[ai_search.NamespaceChatCompletionsParamsMessagesContentUnion](shared.UnionString("string")),
        Role: cloudflare.F(ai_search.NamespaceChatCompletionsParamsMessagesRoleSystem),
      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Returns the chat completion result with merged chunks from all instances.

#### Example

```json
{
  "choices": [
    {
      "index": 0,
      "message": {
        "content": "string",
        "role": "system"
      }
    }
  ],
  "chunks": [
    {
      "id": "string",
      "instance_id": "string",
      "item": {
        "key": "string",
        "metadata": {},
        "timestamp": 0
      },
      "media_end_ms": 0,
      "media_start_ms": 0,
      "score": 1,
      "scoring_details": {
        "fusion_method": "rrf",
        "keyword_rank": 0,
        "keyword_score": 0,
        "reranking_score": 1,
        "vector_rank": 0,
        "vector_score": 1
      },
      "source_media_type": "audio",
      "text": "string",
      "type": "string"
    }
  ],
  "errors": [
    {
      "instance_id": "string",
      "message": "string"
    }
  ],
  "id": "string",
  "model": "string",
  "object": "string"
}
```

- `choices` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices`; array of object, required)
  - `message` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message`; object, required)
    - `content` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content`; any of, required)
      - any of the following:
        - `string`
        - `array<one of>`
          - one of the following:
            - `object`
              - `text` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.1.text`; string, required)
                - minLength: `1`
              - `type` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.1.type`; string, required)
                - one of `"text"`
            - `object`
              - `image_url` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.2.image_url`; object, required)
                - `url` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.2.image_url.url`; string, required)
                  - maxLength: `20971520` · minLength: `1`
              - `type` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.2.type`; string, required)
                - one of `"image_url"`
            - `object`
              - `file` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.3.file`; object, required)
                - `filename` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.3.file.filename`; string, required)
                  - maxLength: `255` · minLength: `1`
                - `file_data` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.3.file.file_data`; string, optional)
                  - maxLength: `13981144` · minLength: `1`
                - `file_id` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.3.file.file_id`; string, optional)
              - `type` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.content.2.3.type`; string, required)
                - one of `"file"`
        - `string`: one of `null`
    - `role` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.message.role`; string, required)
      - one of `"system"`, `"developer"`, `"user"`, `"assistant"`, `"tool"`
  - `index` (`ai-search-namespace-multi-instance-chat-completion.response.200.choices.index`; integer, optional)
- `chunks` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks`; array of object, required)
  - `id` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.id`; string, required)
  - `instance_id` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.instance_id`; string, required)
  - `score` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.score`; number, required)
    - maximum: `1` · minimum: `0`
  - `text` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.text`; string, required)
  - `type` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.type`; string, required)
  - `item` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.item`; object, optional)
    - `key` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.item.key`; string, required)
    - `metadata` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.item.metadata`; object, optional)
    - `timestamp` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.item.timestamp`; number, optional)
  - `media_end_ms` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.media_end_ms`; integer, optional) — Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the matched chunk covers. Describes the matched chunk before any context expansion, not the expanded `text`.
    - minimum: `0`
  - `media_start_ms` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.media_start_ms`; integer, optional) — Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the matched chunk begins in. Describes the matched chunk before any context expansion, not the expanded `text`.
    - minimum: `0`
  - `scoring_details` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.scoring_details`; object, optional)
    - `fusion_method` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.scoring_details.fusion_method`; string, optional)
      - one of `"rrf"`, `"max"`
    - `keyword_rank` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.scoring_details.keyword_rank`; number, optional)
    - `keyword_score` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.scoring_details.keyword_score`; number, optional)
      - minimum: `0`
    - `reranking_score` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.scoring_details.reranking_score`; number, optional)
      - maximum: `1` · minimum: `0`
    - `vector_rank` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.scoring_details.vector_rank`; number, optional)
    - `vector_score` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.scoring_details.vector_score`; number, optional)
      - maximum: `1` · minimum: `0`
  - `source_media_type` (`ai-search-namespace-multi-instance-chat-completion.response.200.chunks.source_media_type`; string, optional) — Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.
    - one of `"audio"`, `"video"`
- `errors` (`ai-search-namespace-multi-instance-chat-completion.response.200.errors`; array of object, optional)
  - `instance_id` (`ai-search-namespace-multi-instance-chat-completion.response.200.errors.instance_id`; string, required)
  - `message` (`ai-search-namespace-multi-instance-chat-completion.response.200.errors.message`; string, required)
- `id` (`ai-search-namespace-multi-instance-chat-completion.response.200.id`; string, optional)
- `model` (`ai-search-namespace-multi-instance-chat-completion.response.200.model`; string, optional)
- `object` (`ai-search-namespace-multi-instance-chat-completion.response.200.object`; string, optional)

### 400

Metadata filter unknown field.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-multi-instance-chat-completion.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-multi-instance-chat-completion.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-multi-instance-chat-completion.response.400.errors.message`; string, required)
- `success` (`ai-search-namespace-multi-instance-chat-completion.response.400.success`; boolean, required)
  - one of `false`

### 402

Workers ai unified billing required.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-multi-instance-chat-completion.response.402.errors`; array of object, required)
  - `code` (`ai-search-namespace-multi-instance-chat-completion.response.402.errors.code`; number, required)
  - `message` (`ai-search-namespace-multi-instance-chat-completion.response.402.errors.message`; string, required)
- `success` (`ai-search-namespace-multi-instance-chat-completion.response.402.success`; boolean, required)
  - one of `false`

### 404

Not Found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-multi-instance-chat-completion.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-multi-instance-chat-completion.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-multi-instance-chat-completion.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-multi-instance-chat-completion.response.404.success`; boolean, required)
  - one of `false`

### 429

Monthly query quota exceeded; Workers ai capacity temporarily exceeded.

#### Example

```json
{
  "errors": [
    {
      "code": 7069,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-namespace-multi-instance-chat-completion.response.429.header.Retry-After`; string, optional) — Seconds to wait before retrying.
  - example: `"10"`

Body:

- `errors` (`ai-search-namespace-multi-instance-chat-completion.response.429.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-multi-instance-chat-completion.response.429.errors.1`)
      - `code` (`ai-search-namespace-multi-instance-chat-completion.response.429.errors.1.code`; number, required)
        - one of `7069`
    - `object` (`ai-search-namespace-multi-instance-chat-completion.response.429.errors.2`)
      - `code` (`ai-search-namespace-multi-instance-chat-completion.response.429.errors.2.code`; number, required)
        - one of `7119`
- `success` (`ai-search-namespace-multi-instance-chat-completion.response.429.success`; boolean, required)
  - one of `false`

### 502

Ai gateway exception; Workers ai upstream error.

#### Example

```json
{
  "errors": [
    {
      "code": 7033,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-multi-instance-chat-completion.response.502.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-multi-instance-chat-completion.response.502.errors.1`)
      - `code` (`ai-search-namespace-multi-instance-chat-completion.response.502.errors.1.code`; number, required)
        - one of `7033`
    - `object` (`ai-search-namespace-multi-instance-chat-completion.response.502.errors.2`)
      - `code` (`ai-search-namespace-multi-instance-chat-completion.response.502.errors.2.code`; number, required)
        - one of `7120`
- `success` (`ai-search-namespace-multi-instance-chat-completion.response.502.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/methods/multi-chat-completions/index.md
