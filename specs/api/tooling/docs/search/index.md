---
title: "Search"
description: "Search live Cloudflare documentation, guides, tutorials, and examples. Returns up to five ranked JSON results with title, description, and url. No Cloudflare login is required. Fetch a result's URL with Accept: text/markdown to read the full page as Markdown."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search

```sh
cf docs search <query>
```

Search live Cloudflare documentation, guides, tutorials, and examples. Returns up to five ranked JSON results with title, description, and url. No Cloudflare login is required. Fetch a result's URL with Accept: text/markdown to read the full page as Markdown.

## Arguments

- `<query>` (string, required) — Search terms or a question about Cloudflare

## Options

- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
