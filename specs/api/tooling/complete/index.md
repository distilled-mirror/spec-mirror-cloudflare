---
title: "Complete"
description: "Generate and handle shell completions"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Complete

```sh
cf complete [shell]
```

Generate and handle shell completions

## Arguments

- `<shell>` (string, optional) — Shell type to generate completions for
  - allowed: `"bash"`, `"zsh"`, `"fish"`, `"powershell"`

## Options

- `--install` (boolean, optional) — Write the script to cf's config directory for your shell rc to source, instead of printing it
  - default: `false`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
