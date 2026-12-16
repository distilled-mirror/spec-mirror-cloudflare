---
title: "Export"
description: "Download a SQLite-backed Durable Object's database as a single SQLite file. By default, export the latest state in cold storage, which can lag recent writes. Pass --bookmark or --timestamp for an earlier state. Exporting does not wake the object. The output includes the bookmark of the exported state. Name the object as your code does: the Worker, the class, and the name passed to getByName(). Use --id for objects created with newUniqueId()."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Export

```sh
cf durable-objects export --worker <worker> --class <class> (--name <name> [--jurisdiction <j>] | --id <id>) [--bookmark <bookmark> | --timestamp <time>] [--output <file>]
cf durable-objects export --namespace-id <namespace-id> (--name <name> [--jurisdiction <j>] | --id <id>) [--bookmark <bookmark> | --timestamp <time>] [--output <file>]
```

Download a SQLite-backed Durable Object's database as a single SQLite file. By default, export the latest state in cold storage, which can lag recent writes. Pass --bookmark or --timestamp for an earlier state. Exporting does not wake the object. The output includes the bookmark of the exported state. Name the object as your code does: the Worker, the class, and the name passed to getByName(). Use --id for objects created with newUniqueId().

## Options

- `--worker` (string, optional) — The Worker that defines the Durable Object class. Required without --namespace-id.
- `--class` (string, optional) — The Durable Object class. Required without --namespace-id.
- `--name` (string, optional) — The name the object was created with. Required without --id.
- `--id` (string, optional) — The object's 64-character hex ID, instead of its name.
- `--jurisdiction` (string, optional) — The jurisdiction of an object selected by name: eu, fedramp, us or none (default).
- `--namespace-id` (string, optional) — The namespace ID, instead of the Worker and class, when they are ambiguous.
- `--bookmark` (string, optional) — Export the database at a bookmark from ctx.storage.getCurrentBookmark() or ctx.storage.getBookmarkForTime().
- `--timestamp` (string, optional) — Export the database at a Unix timestamp in seconds or an RFC 3339 time, such as 2026-12-07T08:00:00Z.
- `--output` (string, optional) — File to write. Defaults to <name or id>.sqlite in the current directory.
- `--dry-run` (boolean, optional) — Validate and show what would happen without executing
  - default: `false`
