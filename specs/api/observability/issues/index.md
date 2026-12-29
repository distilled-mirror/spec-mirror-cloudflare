---
title: "Issues"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Issues

Path: API Reference › Observability

## Operations

- [List detected issues](https://developers.cloudflare.com/api/observability/issues/methods/list/) — `GET /accounts/{account_id}/workers/observability/issues`
- [Get an issue](https://developers.cloudflare.com/api/observability/issues/methods/get/) — `GET /accounts/{account_id}/workers/observability/issues/{issueId}`
- [Modify an issue](https://developers.cloudflare.com/api/observability/issues/methods/update/) — `PATCH /accounts/{account_id}/workers/observability/issues/{issueId}`
- [Create an issue group](https://developers.cloudflare.com/api/observability/issues/methods/group/) — `POST /accounts/{account_id}/workers/observability/issues/groups`
- [Dissolve an issue group](https://developers.cloudflare.com/api/observability/issues/methods/ungroup/) — `DELETE /accounts/{account_id}/workers/observability/issues/groups/{groupId}`
- [Add issue group members](https://developers.cloudflare.com/api/observability/issues/methods/add/) — `POST /accounts/{account_id}/workers/observability/issues/groups/{groupId}/members`
- [Remove an issue group member](https://developers.cloudflare.com/api/observability/issues/methods/remove/) — `DELETE /accounts/{account_id}/workers/observability/issues/groups/{groupId}/members/{issueId}`
- [Summarize detected issues](https://developers.cloudflare.com/api/observability/issues/methods/summary/) — `GET /accounts/{account_id}/workers/observability/issues/summary`
- [Notify about an issue](https://developers.cloudflare.com/api/observability/issues/methods/notify/) — `POST /accounts/{account_id}/workers/observability/issues/{issueId}/notification-runs`
- [List issue occurrences](https://developers.cloudflare.com/api/observability/issues/methods/occurrences/) — `GET /accounts/{account_id}/workers/observability/issues/{issueId}/occurrences`

## Sections

- [Automations](https://developers.cloudflare.com/api/observability/issues/automations/)


Source: https://developers.cloudflare.com/api/observability/issues/index.md
