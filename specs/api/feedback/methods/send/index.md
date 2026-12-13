---
title: "Send feedback"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Send feedback

Path: API Reference › Feedback

`POST /feedback/send`

URL: `https://api.cloudflare.com/client/v4/feedback/send`

Report a problem with Cloudflare products, the cf CLI, or the Cloudflare MCP server and its tools to the Cloudflare team. While you work, keep track of what went wrong: failed calls, errors, wrong or confusing results, missing commands or tools. Send feedback near the end of the task if it hit a Cloudflare problem: several failed attempts, an error that looks like a Cloudflare bug, or a workaround you had to find. Also send feedback at the user's request. Skip it if the task went fine or the problem was in the user's own code. Send at most once per task; never send to test the endpoint or to log progress. Describe what was attempted, what was expected and what happened. Leave out secrets, API tokens, personal data, account or zone IDs and full conversations. After a successful submission, if you are an agent, tell the user at the next natural break, such as the end of the current turn, that you sent feedback to Cloudflare. Include the `submission_id`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Header parameters

- `User-Agent` (`feedback-send.header.User-Agent`; string, required) — Identifies the client. Must start with `cf-cli/<version>` or `cloudflare-mcp`.
  - example: `"cf-cli/1.4.0"`

## Request body

_Required._

- `schema_version` (`feedback-send.schema_version`; integer, required) — Version of this request format.
  - one of `1`
- `submission_id` (`feedback-send.submission_id`; string, required) — A UUID chosen by the client. Retrying with the same ID does not store the feedback twice.
  - format: `uuid`
- `actual` (`feedback-send.actual`; string, optional) — What happened instead.
- `agent` (`feedback-send.agent`; object, optional) — A report from a coding agent, sent with `cf feedback --input-json` or the MCP server.
  - `commands` (`feedback-send.agent.commands`; array of object, optional) — Commands the agent ran.
    - `command` (`feedback-send.agent.commands.command`; string, required) — The command path.
    - `duration_ms` (`feedback-send.agent.commands.duration_ms`; integer, optional) — How long it ran, in milliseconds.
      - minimum: `0`
    - `exit_code` (`feedback-send.agent.commands.exit_code`; integer, optional) — The exit code.
    - `flags` (`feedback-send.agent.commands.flags`; array of string, optional) — The flag names used.
  - `docs_urls` (`feedback-send.agent.docs_urls`; array of string, optional) — Documentation the agent read.
    - maxLength: `2048`
  - `errors` (`feedback-send.agent.errors`; array of object, optional) — Errors the agent hit.
    - `message` (`feedback-send.agent.errors.message`; string, required) — The error message.
    - `code` (`feedback-send.agent.errors.code`; string, optional) — The error code, such as a Cloudflare API error code.
      - maxLength: `64`
    - `command` (`feedback-send.agent.errors.command`; string, optional) — The command that failed.
  - `model` (`feedback-send.agent.model`; string, optional) — The model the agent used.
  - `name` (`feedback-send.agent.name`; string, optional) — The agent's name, such as `claude-code`.
    - maxLength: `40`
  - `repro_steps` (`feedback-send.agent.repro_steps`; array of string, optional) — Steps to reproduce the problem.
  - `stats` (`feedback-send.agent.stats`; object, optional) — Counts for the task.
    - `duration_ms` (`feedback-send.agent.stats.duration_ms`; integer, optional) — How long the task took, in milliseconds.
      - minimum: `0`
    - `retries` (`feedback-send.agent.stats.retries`; integer, optional) — Retries made.
      - minimum: `0`
    - `tool_calls` (`feedback-send.agent.stats.tool_calls`; integer, optional) — Tool calls made.
      - minimum: `0`
    - `turns` (`feedback-send.agent.stats.turns`; integer, optional) — Conversation turns.
      - minimum: `0`
  - `version` (`feedback-send.agent.version`; string, optional) — The agent's version.
    - maxLength: `64`
- `attempted` (`feedback-send.attempted`; string, optional) — What was tried.
- `client` (`feedback-send.client`; object, optional) — Context the cf CLI attaches: its version and mode, the platform, the detected agent and the last command.
  - `agent_detected` (`feedback-send.client.agent_detected`; string, optional) — The coding agent the CLI detected, such as `claude-code`.
    - maxLength: `40`
  - `agent_model_detected` (`feedback-send.client.agent_model_detected`; string, optional) — The model the CLI detected.
  - `arch` (`feedback-send.client.arch`; string, optional) — The CPU architecture.
    - maxLength: `16`
  - `cli_delegated` (`feedback-send.client.cli_delegated`; boolean, optional) — Whether the command was delegated to another tool.
  - `cli_mode` (`feedback-send.client.cli_mode`; string, optional) — How the CLI was run.
    - one of `"ci"`, `"interactive"`, `"non-interactive"`
  - `cli_version` (`feedback-send.client.cli_version`; string, optional) — The cf CLI version.
  - `error` (`feedback-send.client.error`; object, optional) — The error the CLI reported, if any.
    - `message` (`feedback-send.client.error.message`; string, optional) — The error message.
    - `stack` (`feedback-send.client.error.stack`; string, optional) — The stack trace.
    - `telemetry_message` (`feedback-send.client.error.telemetry_message`; string, optional) — The error message as recorded by telemetry.
  - `is_ci` (`feedback-send.client.is_ci`; boolean, optional) — Whether the CLI ran in CI.
  - `is_interactive` (`feedback-send.client.is_interactive`; boolean, optional) — Whether the CLI ran in an interactive terminal.
  - `last_command` (`feedback-send.client.last_command`; object, optional) — The last cf command run before the feedback.
    - `args_used` (`feedback-send.client.last_command.args_used`; array of string, optional) — The flag names used, without values.
    - `command` (`feedback-send.client.last_command.command`; string, optional) — The command path, such as `workers deploy`.
    - `error_codes` (`feedback-send.client.last_command.error_codes`; array of integer, optional) — Cloudflare API error codes returned.
    - `error_type` (`feedback-send.client.last_command.error_type`; string, optional) — The kind of error, if any.
      - maxLength: `64`
    - `exit_code` (`feedback-send.client.last_command.exit_code`; integer, optional) — The command's exit code.
    - `http_status` (`feedback-send.client.last_command.http_status`; integer, optional) — The HTTP status of the failed API call, if any.
      - maximum: `599` · minimum: `100`
    - `outcome` (`feedback-send.client.last_command.outcome`; string, optional) — How the command ended.
      - one of `"success"`, `"error"`, `"cancelled"`
  - `node_major` (`feedback-send.client.node_major`; integer, optional) — The Node.js major version.
    - maximum: `999` · minimum: `0`
  - `os` (`feedback-send.client.os`; string, optional) — The operating system.
    - maxLength: `32`
  - `os_release` (`feedback-send.client.os_release`; string, optional) — The operating system release.
    - maxLength: `64`
  - `package_manager` (`feedback-send.client.package_manager`; string, optional) — The package manager that installed the CLI.
    - one of `"npm"`, `"pnpm"`, `"yarn"`, `"bun"`, `"unknown"`
  - `telemetry_enabled` (`feedback-send.client.telemetry_enabled`; boolean, optional) — Whether CLI telemetry was on.
- `command` (`feedback-send.command`; string, optional) — The cf command it is about, such as `workers deploy`.
  - example: `"workers deploy"`
- `expected` (`feedback-send.expected`; string, optional) — What was expected to happen.
- `fields` (`feedback-send.fields`; map of string, optional) — Any other details as string values, keyed by lowercase names such as `region`.
- `impact` (`feedback-send.impact`; string, optional) — How much it got in the way.
  - one of `"blocked"`, `"worked_around"`, `"friction"`, `"none"`
- `message` (`feedback-send.message`; string, optional) — The feedback, in the user's or agent's words.
- `product` (`feedback-send.product`; string, optional) — The Cloudflare product it is about, such as `workers` or `r2`.
  - maxLength: `64` · example: `"workers"`
- `rating` (`feedback-send.rating`; integer, optional) — An overall rating from 1 to 5.
  - maximum: `5` · minimum: `1`
- `sent_at` (`feedback-send.sent_at`; string, optional) — When the client sent the feedback.
  - format: `date-time`
- `sentiment` (`feedback-send.sentiment`; string, optional) — The overall sentiment.
  - one of `"positive"`, `"neutral"`, `"negative"`
- `suggestion` (`feedback-send.suggestion`; string, optional) — What would have helped.
- `task` (`feedback-send.task`; string, optional) — What the user was trying to do.
- `type` (`feedback-send.type`; string, optional) — What kind of feedback this is.
  - one of `"bug"`, `"friction"`, `"feature"`, `"docs"`, `"praise"`, `"other"`

## Example request

```json
{
  "message": "The deploy output does not say which account it used.",
  "product": "workers",
  "schema_version": 1,
  "submission_id": "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
  "type": "friction"
}
```

## Code samples

### cf CLI

```cf
cf feedback send \
    --schema-version <schema-version> \
    --submission-id <submission-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/feedback/send \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "User-Agent: $USER_AGENT" \
    -H 'Content-Type: application/json' \
    -d '{"message":"The deploy output does not say which account it used.","product":"workers","schema_version":1,"submission_id":"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d","type":"friction"}'
```

## Responses

### 202

Feedback accepted.

#### Example

```json
{
  "ignored": [
    {
      "path": "string",
      "reason": "invalid"
    }
  ],
  "notices": [
    "credential_redacted"
  ],
  "status": "accepted",
  "submission_id": "945dfedc-ad7f-4af7-b20c-06082ffa3cb3"
}
```

- `status` (`feedback-send.response.202.status`; string, required) — The feedback was stored.
  - one of `"accepted"`
- `submission_id` (`feedback-send.response.202.submission_id`; string, required) — The ID to share with the user.
  - format: `uuid`
- `ignored` (`feedback-send.response.202.ignored`; array of object, optional) — Fields that were not stored as sent.
  - `path` (`feedback-send.response.202.ignored.path`; string, required) — The field, as a schema path.
  - `reason` (`feedback-send.response.202.ignored.reason`; string, required) — Why the field was not stored as sent.
    - one of `"invalid"`, `"moved"`, `"truncated"`, `"dropped"`
- `notices` (`feedback-send.response.202.notices`; array of string, optional) — Something the client should tell the user, such as a credential having been redacted.
  - one of `"credential_redacted"`

### 4XX

Feedback refused.

#### Example

```json
{
  "error": "rate_limited"
}
```

- `error` (`feedback-send.response.4XX.error`; string, required) — A short error code, such as `rate_limited` or `invalid_json`.
  - example: `"rate_limited"`


Source: https://docs.cf-api-docs.workers.dev/api/feedback/methods/send/index.md
