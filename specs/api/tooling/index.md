---
title: "Developer Tooling"
description: "Reference for commands implemented directly by the cf CLI."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Developer Tooling

```sh
cf --help
```

Commands built into `cf` itself, rather than generated from the API. API operations have `cf` commands too, in their code samples.

## Access

Access protected applications and services

- [`cf access curl`](https://docs.cf-api-docs.workers.dev/api/tooling/access/curl/index.md) — Run curl against an Access-protected application with its JWT injected by cloudflared.
- [`cf access login`](https://docs.cf-api-docs.workers.dev/api/tooling/access/login/index.md) — Authenticate with an Access application and store its JWT through cloudflared.
- [`cf access ssh-config`](https://docs.cf-api-docs.workers.dev/api/tooling/access/ssh-config/index.md) — Print an example SSH configuration for an Access application.
- [`cf access ssh-gen`](https://docs.cf-api-docs.workers.dev/api/tooling/access/ssh-gen/index.md) — Generate a short-lived certificate for an Access SSH application.
- [`cf access tcp`](https://docs.cf-api-docs.workers.dev/api/tooling/access/tcp/index.md) — Proxy a TCP connection through Access. The command is also available as ssh, rdp, and smb.
- [`cf access token`](https://docs.cf-api-docs.workers.dev/api/tooling/access/token/index.md) — Print a JWT for authenticating with an Access application.

## Auth

Manage authentication and profiles

- [`cf auth activate`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/activate/index.md) — Bind a named auth profile to a directory
- [`cf auth create`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/create/index.md) — Create or re-authenticate a named auth profile
- [`cf auth deactivate`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/deactivate/index.md) — Remove the auth profile binding from a directory
- [`cf auth delete`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/delete/index.md) — Delete a named auth profile
- [`cf auth list`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/list/index.md) — List all auth profiles
- [`cf auth login`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/login/index.md) — Authenticate with Cloudflare
- [`cf auth logout`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/logout/index.md) — Log out and remove stored credentials
- [`cf auth scopes`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/scopes/index.md) — Show the OAuth scopes granted to the current login, by product
- [`cf auth whoami`](https://docs.cf-api-docs.workers.dev/api/tooling/auth/whoami/index.md) — Show current user and authentication status

## Commands

- [`cf build`](https://docs.cf-api-docs.workers.dev/api/tooling/build/index.md) — Build a project for Cloudflare
- [`cf complete`](https://docs.cf-api-docs.workers.dev/api/tooling/complete/index.md) — Generate and handle shell completions
- [`cf deploy`](https://docs.cf-api-docs.workers.dev/api/tooling/deploy/index.md) — Deploy a Worker, static site, or full-stack application to Cloudflare
- [`cf dev`](https://docs.cf-api-docs.workers.dev/api/tooling/dev/index.md) — Run the project's Cloudflare dev server
- [`cf init`](https://docs.cf-api-docs.workers.dev/api/tooling/init/index.md) — Create a new Cloudflare project or set up an existing one
- [`cf migrate`](https://docs.cf-api-docs.workers.dev/api/tooling/migrate/index.md) — Migrate a Wrangler project to cf
- [`cf schema`](https://docs.cf-api-docs.workers.dev/api/tooling/schema/index.md) — Show API schema details for a command
- [`cf self-update`](https://docs.cf-api-docs.workers.dev/api/tooling/self-update/index.md) — Update the current installation of cf

## Cli

Discover commands and configure the cf CLI

- [`cf cli search`](https://docs.cf-api-docs.workers.dev/api/tooling/cli/search/index.md) — Search all CLI commands by intent
- [`cf cli telemetry disable`](https://docs.cf-api-docs.workers.dev/api/tooling/cli/telemetry/disable/index.md) — Disable cf telemetry collection
- [`cf cli telemetry enable`](https://docs.cf-api-docs.workers.dev/api/tooling/cli/telemetry/enable/index.md) — Enable cf telemetry collection
- [`cf cli telemetry status`](https://docs.cf-api-docs.workers.dev/api/tooling/cli/telemetry/status/index.md) — Check whether cf telemetry collection is enabled

## Docs

Search live Cloudflare documentation

- [`cf docs search`](https://docs.cf-api-docs.workers.dev/api/tooling/docs/search/index.md) — Search live Cloudflare documentation, guides, tutorials, and examples. Returns up to five ranked JSON results with title, description, and url. No Cloudflare login is required. Fetch a result's URL with Accept: text/markdown to read the full page as Markdown.
