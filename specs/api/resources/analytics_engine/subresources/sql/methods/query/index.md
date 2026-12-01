---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Execute an Analytics Engine SQL query via request body
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Analytics Engine](https://developers.cloudflare.com/api/resources/analytics_engine)

[Sql](https://developers.cloudflare.com/api/resources/analytics_engine/subresources/sql)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Execute an Analytics Engine SQL query via request body

POST/accounts/{account\_id}/analytics\_engine/sql

Executes a SQL query against Workers Analytics Engine data. Pass the SQL query in the request body as plain text. The response uses newline-delimited JSON (NDJSON) by default, or a single JSON object when the query includes a FORMAT JSON clause. Prefer this method for longer queries that may exceed URL length limits.

##### Security

API Token

The preferred authorization scheme for interacting with the Cloudflare API. [Create a token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).

**Example:**`Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY`

##### Accepted Permissions (at least one required)

`Account Analytics Read`

##### P ath ParametersExpand Collapse

account\_id: string

[Link to this property](#)%20analytics_engine.sql%20%3E%20(method)%20query%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

##### Body ParametersExpand Collapse

body: string

Supply a SQL query to run against your Analytics Engine datasets. Use only SELECT statements. The service validates the query against a restricted SQL grammar before execution.

[Link to this property](#)%20analytics_engine.sql%20%3E%20(method)%20query%20%3E%20(params)%200%20%3E%20(param)%20body%20%3E%20(schema)>)

##### ReturnsExpand Collapse

data: array of map\[unknown]

Array of result rows. Each row is an object with keys corresponding to the selected columns.

[Link to this property](#)%20analytics_engine.sql%20%3E%20(model)%20sql_query_response%20%3E%20(schema)%20%3E%20(property)%20data>)

<details>

<summary>

meta: array of object { name, type }

Column metadata describing the name and type of each column in the result set.

</summary>

name: string

Column name.

<a href="#">Link to this property</a>

type: string

Column data type.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20analytics_engine.sql%20%3E%20(model)%20sql_query_response%20%3E%20(schema)%20%3E%20(property)%20meta>)

rows: number

Total number of rows in the result set.

[Link to this property](#)%20analytics_engine.sql%20%3E%20(model)%20sql_query_response%20%3E%20(schema)%20%3E%20(property)%20rows>)

### Execute an Analytics Engine SQL query via request body

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/analytics_engine/sql \
    -H 'Content-Type: text/plain' \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -d "\"SELECT blob1, sum(double1) as total\\nFROM my_dataset\\nWHERE timestamp > NOW() - INTERVAL '7' DAY\\nGROUP BY blob1\\nORDER BY total DESC\\nLIMIT 100\\n\""
```

200 example

400 example

400 example

403 example

422 example

422 example

422 example

422 example

429 example

429 example

429 example

429 example

500 example

503 example

504 example

```
{
  "data": [
    {
      "blob1": "US",
      "count()": 1523
    },
    {
      "blob1": "DE",
      "count()": 847
    }
  ],
  "meta": [
    {
      "name": "blob1",
      "type": "String"
    },
    {
      "name": "count()",
      "type": "UInt64"
    }
  ],
  "rows": 2
}
```

Content type error

Query string error: missing field \`query\`

Authorization error

Input was invalid: syntax error at position 15

Input was invalid: cannot combine the String and UInt64 types with the + operator

Input was invalid: cannot select unknown column: nonexistent

Input was invalid: JOINs are not supported

Resource limit: Your query requires too much memory. Try simplifying the query or narrowing the time range.

Resource limit: Your query timed out. Try simplifying the query or narrowing the time range.

Resource limit: Too many queries queued for this account. Please try again later.

Resource limit: Your query result is too large. Try adding a LIMIT clause or narrowing your query.

Sorry, we were unable to evaluate your query. Please try again later.

Query timed out waiting in queue. The system is under heavy load. Please try again later.

Gateway Timeout

##### Returns Examples

200 example

400 example

400 example

403 example

422 example

422 example

422 example

422 example

429 example

429 example

429 example

429 example

500 example

503 example

504 example

```
{
  "data": [
    {
      "blob1": "US",
      "count()": 1523
    },
    {
      "blob1": "DE",
      "count()": 847
    }
  ],
  "meta": [
    {
      "name": "blob1",
      "type": "String"
    },
    {
      "name": "count()",
      "type": "UInt64"
    }
  ],
  "rows": 2
}
```

Content type error

Query string error: missing field \`query\`

Authorization error

Input was invalid: syntax error at position 15

Input was invalid: cannot combine the String and UInt64 types with the + operator

Input was invalid: cannot select unknown column: nonexistent

Input was invalid: JOINs are not supported

Resource limit: Your query requires too much memory. Try simplifying the query or narrowing the time range.

Resource limit: Your query timed out. Try simplifying the query or narrowing the time range.

Resource limit: Too many queries queued for this account. Please try again later.

Resource limit: Your query result is too large. Try adding a LIMIT clause or narrowing your query.

Sorry, we were unable to evaluate your query. Please try again later.

Query timed out waiting in queue. The system is under heavy load. Please try again later.

Gateway Timeout