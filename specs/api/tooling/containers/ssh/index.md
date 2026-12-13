---
title: "Ssh"
description: "SSH into a container."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Ssh

```sh
cf containers ssh <id> [--stdio] [-- <command...>]
```

SSH into a container.

## Arguments

- `<id>` (string, required) — ID of the container instance
- `<ssh-command>` (string, optional) — Command and arguments to run in the container

## Options

- `--tty` (boolean, optional) — Allocate a pseudo-terminal. By default, one is allocated when stdin and stdout are terminals
- `--stdio` (boolean, optional) — Proxy SSH traffic over stdin/stdout
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
