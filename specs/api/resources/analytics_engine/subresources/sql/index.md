---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Sql
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Analytics Engine](https://developers.cloudflare.com/api/resources/analytics_engine)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Sql

##### [Execute an Analytics Engine SQL query via request body](https://developers.cloudflare.com/api/resources/analytics_engine/subresources/sql/methods/query)

POST/accounts/{account\_id}/analytics\_engine/sql

##### ModelsExpand Collapse

<details>

<summary>

SqlQueryResponse object { data, meta, rows }

Response structure when FORMAT JSON is specified in the query. Contains the query result rows, column metadata, and a row count.

</summary>

data: array of map\[unknown]

Array of result rows. Each row is an object with keys corresponding to the selected columns.

<a href="#">Link to this property</a>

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

<a href="#">Link to this property</a>

rows: number

Total number of rows in the result set.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20analytics_engine.sql%20%3E%20(model)%20sql_query_response%20%3E%20(schema)>)