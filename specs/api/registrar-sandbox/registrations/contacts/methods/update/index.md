---
title: "Update Registration Contacts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Registration Contacts

Path: API Reference › Registrar Sandbox › Registrations › Contacts

`PATCH /accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/contacts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/contacts`

Updates existing contacts for a domain registered with Cloudflare under
this account.

### Request modes

Choose one format for the `contacts` object:

- **All contacts:** Put a partial contact directly under `contacts` to
  apply the same changes to every role that has a stored contact.
- **Per role:** Put partial contacts under the keys for the roles you want
  to update: `registrant`, `administrator`, `technical`, or `billing`. Use
  `GET /accounts/{account_id}/registrar/registrations/{domain_name}/contacts`
  to see which roles exist. Adding and removing roles is not supported.

You can send a full contact or just the fields you want to change, such as
`phone` or `email`. Omitted fields keep their current values. Send `null`
to clear `fax` or `postal_info.organization` where the registry allows it.
Within `contacts`, empty objects, blank strings, and unknown fields are
rejected.

The server ignores unchanged fields. If the request would make no changes,
the server returns `422 Unprocessable Entity`.

### Synchronous and asynchronous responses

By default, the server waits a limited time for the update to finish. If
it succeeds during that window, the server returns `200 OK`. Otherwise, an
accepted update returns `202 Accepted`. Check `result.state` before polling
the URL in `result.links.self`.

Send `Prefer: respond-async` to skip the wait and receive `202 Accepted`
immediately.

### Change of Registrant approval

A material change to the registrant may require
[Change of Registrant approval](https://developers.cloudflare.com/registrar/account-options/domain-contact-updates/).
When the state is `action_required` and `context.cor_status` is `pending`,
a Change of Registrant request is sent to each email address in
`context.confirmation_sent_to`. Each recipient must
approve by `context.cor_expires_at`. No contact changes from this request
are applied until all required approvals are received, including changes
to other roles.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-contacts-update.path.account_id`; string, required) — Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`sandbox-registrar-domain-registration-contacts-update.path.domain_name`; string, required) — Fully qualified name of the registered domain.
  - example: `"example.com"`

## Header parameters

- `Prefer` (`sandbox-registrar-domain-registration-contacts-update.header.Prefer`; string, optional) — Set to `respond-async` to receive an immediate `202 Accepted` without waiting for the operation to complete (RFC 7240). Combine multiple preferences in the same header using standard comma-separated syntax.
  - example: `"respond-async"`

## Request body

_Required._

- `contacts` (`sandbox-registrar-domain-registration-contacts-update.contacts`; one of, required) — One partial contact for all existing roles, or a map of partial contacts keyed by role.
  - one of the following:
    - `registrar-sandbox_registration_contact_patch`
      - `email` (`registrar-sandbox_registration_contact_patch.email`; string, optional) — Email address for the contact.
        - pattern: `\S`
      - `fax` (`registrar-sandbox_registration_contact_patch.fax`; string, optional, nullable) — Fax number in international format (`+{country_code}.{number}`). Send `null` to clear it.
        - pattern: `\S`
      - `phone` (`registrar-sandbox_registration_contact_patch.phone`; string, optional) — Phone number in international format (`+{country_code}.{number}`).
        - pattern: `\S`
      - `postal_info` (`registrar-sandbox_registration_contact_patch.postal_info`; object, optional)
        - `address` (`registrar-sandbox_registration_contact_patch.postal_info.address`; object, optional)
          - `city` (`registrar-sandbox_registration_contact_patch.postal_info.address.city`; string, optional) — City or locality name.
            - pattern: `\S`
          - `country_code` (`registrar-sandbox_registration_contact_patch.postal_info.address.country_code`; string, optional) — Two-letter country code per ISO 3166-1 alpha-2.
            - pattern: `\S`
          - `postal_code` (`registrar-sandbox_registration_contact_patch.postal_info.address.postal_code`; string, optional) — Postal or ZIP code.
            - pattern: `\S`
          - `state` (`registrar-sandbox_registration_contact_patch.postal_info.address.state`; string, optional) — State, province, or region.
            - pattern: `\S`
          - `street` (`registrar-sandbox_registration_contact_patch.postal_info.address.street`; string, optional) — Complete street address, including any building or suite number.
            - pattern: `\S`
        - `name` (`registrar-sandbox_registration_contact_patch.postal_info.name`; string, optional) — Full contact name as a single string.
          - pattern: `\S`
        - `organization` (`registrar-sandbox_registration_contact_patch.postal_info.organization`; string, optional, nullable) — Organization or company name. Send `null` to clear it where the registry allows.
          - pattern: `\S`
    - `registrar-sandbox_registration_contacts_by_role_patch`
      - `administrator` (`registrar-sandbox_registration_contacts_by_role_patch.administrator`; object, optional)
        - `email` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.email`; string, optional) — Email address for the contact.
          - pattern: `\S`
        - `fax` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.fax`; string, optional, nullable) — Fax number in international format (`+{country_code}.{number}`). Send `null` to clear it.
          - pattern: `\S`
        - `phone` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.phone`; string, optional) — Phone number in international format (`+{country_code}.{number}`).
          - pattern: `\S`
        - `postal_info` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info`; object, optional)
          - `address` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.address`; object, optional)
            - `city` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.address.city`; string, optional) — City or locality name.
              - pattern: `\S`
            - `country_code` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.address.country_code`; string, optional) — Two-letter country code per ISO 3166-1 alpha-2.
              - pattern: `\S`
            - `postal_code` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.address.postal_code`; string, optional) — Postal or ZIP code.
              - pattern: `\S`
            - `state` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.address.state`; string, optional) — State, province, or region.
              - pattern: `\S`
            - `street` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.address.street`; string, optional) — Complete street address, including any building or suite number.
              - pattern: `\S`
          - `name` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.name`; string, optional) — Full contact name as a single string.
            - pattern: `\S`
          - `organization` (`registrar-sandbox_registration_contacts_by_role_patch.administrator.postal_info.organization`; string, optional, nullable) — Organization or company name. Send `null` to clear it where the registry allows.
            - pattern: `\S`
      - `billing` (`registrar-sandbox_registration_contacts_by_role_patch.billing`; object, optional)
        - `email` (`registrar-sandbox_registration_contacts_by_role_patch.billing.email`; string, optional) — Email address for the contact.
          - pattern: `\S`
        - `fax` (`registrar-sandbox_registration_contacts_by_role_patch.billing.fax`; string, optional, nullable) — Fax number in international format (`+{country_code}.{number}`). Send `null` to clear it.
          - pattern: `\S`
        - `phone` (`registrar-sandbox_registration_contacts_by_role_patch.billing.phone`; string, optional) — Phone number in international format (`+{country_code}.{number}`).
          - pattern: `\S`
        - `postal_info` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info`; object, optional)
          - `address` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.address`; object, optional)
            - `city` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.address.city`; string, optional) — City or locality name.
              - pattern: `\S`
            - `country_code` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.address.country_code`; string, optional) — Two-letter country code per ISO 3166-1 alpha-2.
              - pattern: `\S`
            - `postal_code` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.address.postal_code`; string, optional) — Postal or ZIP code.
              - pattern: `\S`
            - `state` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.address.state`; string, optional) — State, province, or region.
              - pattern: `\S`
            - `street` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.address.street`; string, optional) — Complete street address, including any building or suite number.
              - pattern: `\S`
          - `name` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.name`; string, optional) — Full contact name as a single string.
            - pattern: `\S`
          - `organization` (`registrar-sandbox_registration_contacts_by_role_patch.billing.postal_info.organization`; string, optional, nullable) — Organization or company name. Send `null` to clear it where the registry allows.
            - pattern: `\S`
      - `registrant` (`registrar-sandbox_registration_contacts_by_role_patch.registrant`; object, optional)
        - `email` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.email`; string, optional) — Email address for the contact.
          - pattern: `\S`
        - `fax` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.fax`; string, optional, nullable) — Fax number in international format (`+{country_code}.{number}`). Send `null` to clear it.
          - pattern: `\S`
        - `phone` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.phone`; string, optional) — Phone number in international format (`+{country_code}.{number}`).
          - pattern: `\S`
        - `postal_info` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info`; object, optional)
          - `address` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.address`; object, optional)
            - `city` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.address.city`; string, optional) — City or locality name.
              - pattern: `\S`
            - `country_code` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.address.country_code`; string, optional) — Two-letter country code per ISO 3166-1 alpha-2.
              - pattern: `\S`
            - `postal_code` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.address.postal_code`; string, optional) — Postal or ZIP code.
              - pattern: `\S`
            - `state` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.address.state`; string, optional) — State, province, or region.
              - pattern: `\S`
            - `street` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.address.street`; string, optional) — Complete street address, including any building or suite number.
              - pattern: `\S`
          - `name` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.name`; string, optional) — Full contact name as a single string.
            - pattern: `\S`
          - `organization` (`registrar-sandbox_registration_contacts_by_role_patch.registrant.postal_info.organization`; string, optional, nullable) — Organization or company name. Send `null` to clear it where the registry allows.
            - pattern: `\S`
      - `technical` (`registrar-sandbox_registration_contacts_by_role_patch.technical`; object, optional)
        - `email` (`registrar-sandbox_registration_contacts_by_role_patch.technical.email`; string, optional) — Email address for the contact.
          - pattern: `\S`
        - `fax` (`registrar-sandbox_registration_contacts_by_role_patch.technical.fax`; string, optional, nullable) — Fax number in international format (`+{country_code}.{number}`). Send `null` to clear it.
          - pattern: `\S`
        - `phone` (`registrar-sandbox_registration_contacts_by_role_patch.technical.phone`; string, optional) — Phone number in international format (`+{country_code}.{number}`).
          - pattern: `\S`
        - `postal_info` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info`; object, optional)
          - `address` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.address`; object, optional)
            - `city` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.address.city`; string, optional) — City or locality name.
              - pattern: `\S`
            - `country_code` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.address.country_code`; string, optional) — Two-letter country code per ISO 3166-1 alpha-2.
              - pattern: `\S`
            - `postal_code` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.address.postal_code`; string, optional) — Postal or ZIP code.
              - pattern: `\S`
            - `state` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.address.state`; string, optional) — State, province, or region.
              - pattern: `\S`
            - `street` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.address.street`; string, optional) — Complete street address, including any building or suite number.
              - pattern: `\S`
          - `name` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.name`; string, optional) — Full contact name as a single string.
            - pattern: `\S`
          - `organization` (`registrar-sandbox_registration_contacts_by_role_patch.technical.postal_info.organization`; string, optional, nullable) — Organization or company name. Send `null` to clear it where the registry allows.
            - pattern: `\S`

## Example requests

### Update the street address for all existing contacts

```json
{
  "contacts": {
    "postal_info": {
      "address": {
        "street": "456 Oak St"
      }
    }
  }
}
```

### Change the registrant email and clear the technical contact's fax

```json
{
  "contacts": {
    "registrant": {
      "email": "new@example.com"
    },
    "technical": {
      "fax": null
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations contacts update <domain-name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations/$DOMAIN_NAME/contacts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"contacts":{"postal_info":{"address":{"street":"456 Oak St"}}}}'
```

## Responses

### 200

The update completed successfully during the synchronous wait.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": true,
    "context": {
      "cor_required": false,
      "domain_name": "example.com"
    },
    "created_at": "2026-11-02T10:00:00Z",
    "error": null,
    "links": {
      "resource": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts",
      "self": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts/update-status"
    },
    "state": "succeeded",
    "updated_at": "2026-11-02T10:00:02Z"
  },
  "success": true
}
```

Headers:

- `Preference-Applied` (`sandbox-registrar-domain-registration-contacts-update.response.200.header.Preference-Applied`; string, optional) — The applied `Prefer` value, when supplied (`respond-async` or `wait=N` with the effective wait time).

Body:

- `errors` (`sandbox-registrar-domain-registration-contacts-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-update.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-update.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-update.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-contacts-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-update.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-update.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-update.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-contacts-update.response.200.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `context` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.context`; object, required)
    - `cor_required` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.context.cor_required`; boolean, required) — Whether this update requires Change of Registrant approval.
    - `domain_name` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.context.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
      - example: `"example.com"`
    - `confirmation_sent_to` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.context.confirmation_sent_to`; array of string, optional) — Email addresses that received a confirmation request. Present while approval is pending.
      - format: `email`
    - `cor_expires_at` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.context.cor_expires_at`; string, optional) — Deadline for all required approvals. Present while approval is pending.
      - format: `date-time`
    - `cor_status` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.context.cor_status`; string, optional) — Approval status, when available. `pending` means at least one recipient must still approve. `verified` means all required recipients approved; check `result.state` for the update outcome.
      - one of `"pending"`, `"verified"`, `"failed"`, `"cancelled"`
  - `created_at` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `error` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-contacts-update.response.200.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-contacts-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 202

The workflow was accepted but did not return a synchronous success.
It may be queued, still processing or awaiting approval.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": false,
    "context": {
      "confirmation_sent_to": [
        "new@example.com",
        "ada@example.com"
      ],
      "cor_expires_at": "2026-11-09T10:00:03Z",
      "cor_required": true,
      "cor_status": "pending",
      "domain_name": "example.com"
    },
    "created_at": "2026-11-02T10:00:00Z",
    "error": null,
    "links": {
      "resource": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts",
      "self": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts/update-status"
    },
    "state": "action_required",
    "updated_at": "2026-11-02T10:00:03Z"
  },
  "success": true
}
```

Headers:

- `Location` (`sandbox-registrar-domain-registration-contacts-update.response.202.header.Location`; string, optional) — Path to the contact update status resource (same as `result.links.self`).
- `Preference-Applied` (`sandbox-registrar-domain-registration-contacts-update.response.202.header.Preference-Applied`; string, optional) — The applied `Prefer` value, when supplied (`respond-async` or `wait=N` with the effective wait time).

Body:

- `errors` (`sandbox-registrar-domain-registration-contacts-update.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-update.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-update.response.202.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-update.response.202.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-update.response.202.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-contacts-update.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-update.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-update.response.202.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-update.response.202.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-update.response.202.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-contacts-update.response.202.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `context` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.context`; object, required)
    - `cor_required` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.context.cor_required`; boolean, required) — Whether this update requires Change of Registrant approval.
    - `domain_name` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.context.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
      - example: `"example.com"`
    - `confirmation_sent_to` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.context.confirmation_sent_to`; array of string, optional) — Email addresses that received a confirmation request. Present while approval is pending.
      - format: `email`
    - `cor_expires_at` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.context.cor_expires_at`; string, optional) — Deadline for all required approvals. Present while approval is pending.
      - format: `date-time`
    - `cor_status` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.context.cor_status`; string, optional) — Approval status, when available. `pending` means at least one recipient must still approve. `verified` means all required recipients approved; check `result.state` for the update outcome.
      - one of `"pending"`, `"verified"`, `"failed"`, `"cancelled"`
  - `created_at` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.updated_at`; string, required)
    - format: `date-time`
  - `error` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-contacts-update.response.202.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-contacts-update.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 400

The `contacts` property is missing or does not match either request mode's schema.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "`/contacts` must include at least one contact field or contact role",
      "source": {
        "pointer": "/contacts"
      }
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-update.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-update.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-update.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-update.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 404

The domain was not found in the account's Cloudflare registrations.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Domain not found"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-update.response.404.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-update.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-update.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-update.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 409

A contact update workflow is already active. Use `GET /accounts/{account_id}/registrar/registrations/{domain_name}/contacts/update-status` to check its progress.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-update.response.409.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-update.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-update.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-update.response.409.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 422

The domain name is invalid or a pre-check failed. For example, the
domain is secure or frozen, the extension is frozen for registrations,
a Change of Registrant is already pending, a requested role has no
contact, the proposed contact data is invalid, or the request would
make no changes.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Invalid domain name"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-update.response.422.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-update.response.422.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-update.response.422.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-update.response.422.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/contacts/methods/update/index.md
