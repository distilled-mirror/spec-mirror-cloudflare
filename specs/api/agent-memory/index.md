---
title: "Agent Memory"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Agent Memory

Path: API Reference

Agent Memory API

## Operations

- [List namespaces](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/list-namespaces/) — `GET /accounts/{account_id}/agent-memory/namespaces`
- [Create a namespace](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/create-namespace/) — `POST /accounts/{account_id}/agent-memory/namespaces`
- [Get a namespace](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/get-namespace/) — `GET /accounts/{account_id}/agent-memory/namespaces/{namespace_name}`
- [Delete a namespace](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/delete-namespace/) — `DELETE /accounts/{account_id}/agent-memory/namespaces/{namespace_name}`
- [List profiles](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/list-profiles/) — `GET /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles`
- [Delete a profile](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/delete-profile/) — `DELETE /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}`
- [Ingest messages](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/ingest/) — `POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/ingest`
- [List memories](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/list-memories/) — `GET /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/memories`
- [Get a memory](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/get-memory/) — `GET /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/memories/{memory_id}`
- [Delete a memory](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/delete-memory/) — `DELETE /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/memories/{memory_id}`
- [Recall memories](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/recall/) — `POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/recall`
- [Remember a memory](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/remember/) — `POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/remember`
- [Delete a session](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/delete-session/) — `DELETE /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/sessions/{session_id}`
- [Get a profile summary](https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/summary/) — `POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/summary`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/index.md
