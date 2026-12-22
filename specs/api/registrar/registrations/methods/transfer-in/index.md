---
title: "Initiate Transfer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Initiate Transfer

Path: API Reference › Registrar › Registrations

`POST /accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in`

Starts a domain transfer-in workflow. This is typically a billable
operation — successful transfers charge the account's default payment
method, except for extensions with zero transfer pricing (e.g. UK
extensions). All successful domain transfers are non-refundable.

### How transfers work
Domain transfers move a domain from another registrar to Cloudflare.
Transfers typically take 1-10 days due to ICANN-mandated approval windows.

### Prerequisites
- The domain must already have a zone in the Cloudflare account (added
  through the dashboard or zone API).
- The zone must have DNSSec disabled.
- For billable transfers (i.e. extensions with non-zero transfer pricing), the
  account must have a billing profile with a valid default payment method.
  Set this up at `https://dash.cloudflare.com/{account_id}/billing/payment-info`.
- The domain must be unlocked at the current registrar.
- An authorization/EPP code from the current registrar is required,
  except for UK extensions — see Auth code below.

### Auth code
An authorization code (also called EPP code, transfer key, or auth-info code)
is required for most extensions, with the exception of UK extensions. Obtain
this from your current registrar's control panel.

The auth code in the request body must be base64-encoded per RFC 4648 §4 (standard
alphabet, no line breaks).

### Response behavior
Successful transfer initiation returns `202 Accepted`. Validation or
initiation failures return the documented `4XX` responses. Poll
`GET /accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in-status` to track progress.

### Premium domains
Premium domain transfers are not currently supported by this API. Please use
the [dashboard](https://dash.cloudflare.com/) for now.

### Billing
The account's default payment method is charged upon successful transfer
completion, unless the extension has zero transfer pricing (e.g. UK
extensions). The transfer adds time to the domain's existing expiration
date (typically 1 year).

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`registrar-domain-transfer-in-create.path.account_id`; string, required) — Cloudflare account ID. Required for all Registrar API operations.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`registrar-domain-transfer-in-create.path.domain_name`; string, required) — Domain name to transfer.
  - example: `"example.com"`

## Header parameters

- `Prefer` (`registrar-domain-transfer-in-create.header.Prefer`; string, optional) — Set to `respond-async` to indicate a preference for asynchronous processing (RFC 7240).

## Request body

_Required._

- `auth_code` (`registrar-domain-transfer-in-create.auth_code`; string, optional) — The EPP/authorization code from your current registrar, base64-encoded per RFC 4648 §4. Obtain this from your current registrar's control panel. Required for all extensions, except for UK.
  - format: `byte` · example: `"bml4b3M+Pj5hcmNoLWxpbnV4"`
- `auto_renew` (`registrar-domain-transfer-in-create.auto_renew`; boolean, optional) — Enable or disable automatic renewal after transfer. Defaults to `false` if omitted.
  - default: `false` · example: `false`
- `contact_extensions` (`registrar-domain-transfer-in-create.contact_extensions`; object, optional) — Registry-specific contact extension values for the registrant. `GET /accounts/{account_id}/registrar/extensions/{extension}` documents the required keys and allowed values for each extension in the `transfer_schema.properties.contact_extensions` object. Examples include `.us` nexus fields, `.uk` registrant type fields, and `.ca` legal type fields. Include this object only when the extension's transfer schema defines `contact_extensions`.
  - example: `{"application_purpose":"P3","nexus_category":"C11"}`
- `contacts` (`registrar-domain-transfer-in-create.contacts`; object, optional) — Provides contact data for the registration request. The per-extension schema from `GET /accounts/{account_id}/registrar/extensions/{extension}` defines the accepted contact roles. Every currently supported extension requires only `contacts.registrant` from API callers. Callers may provide additional roles such as `technical`, `administrator`, and `billing` when the extension schema includes them. When a registry requires an omitted role, Cloudflare may derive that contact from `contacts.registrant`. When the request omits either the entire `contacts` object or `contacts.registrant`, the system uses the account's default address book entry as the registrant contact. The account owner must configure this default at `https://dash.cloudflare.com/{account_id}/domains/registrations`, where they can create or update the address book entry and accept the required agreement. Dashboard settings currently provide the only way to manage address book entries. Without either a default address book entry or a registrant contact, the registration request fails validation.
  - `administrator` (`registrar-domain-transfer-in-create.contacts.administrator`; object, optional) — Optional administrator contact. Accepted only when the extension schema includes this role. When the registry requires an omitted contact, Cloudflare may derive it from `contacts.registrant`.
    - `email` (`registrar-domain-transfer-in-create.contacts.administrator.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`registrar-domain-transfer-in-create.contacts.administrator.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`registrar-domain-transfer-in-create.contacts.administrator.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`registrar-domain-transfer-in-create.contacts.administrator.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
  - `billing` (`registrar-domain-transfer-in-create.contacts.billing`; object, optional) — Optional billing contact. Accepted only when the extension schema includes this role. When the registry requires an omitted contact, Cloudflare may derive it from `contacts.registrant`.
    - `email` (`registrar-domain-transfer-in-create.contacts.billing.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`registrar-domain-transfer-in-create.contacts.billing.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`registrar-domain-transfer-in-create.contacts.billing.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`registrar-domain-transfer-in-create.contacts.billing.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`registrar-domain-transfer-in-create.contacts.billing.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
  - `registrant` (`registrar-domain-transfer-in-create.contacts.registrant`; object, optional) — Optional registrant contact. If omitted, the account's default address book entry is used instead.
    - `email` (`registrar-domain-transfer-in-create.contacts.registrant.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`registrar-domain-transfer-in-create.contacts.registrant.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`registrar-domain-transfer-in-create.contacts.registrant.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`registrar-domain-transfer-in-create.contacts.registrant.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
  - `technical` (`registrar-domain-transfer-in-create.contacts.technical`; object, optional) — Optional technical contact. Accepted only when the extension schema includes this role. When the registry requires an omitted contact, Cloudflare may derive it from `contacts.registrant`.
    - `email` (`registrar-domain-transfer-in-create.contacts.technical.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`registrar-domain-transfer-in-create.contacts.technical.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`registrar-domain-transfer-in-create.contacts.technical.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`registrar-domain-transfer-in-create.contacts.technical.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`registrar-domain-transfer-in-create.contacts.technical.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
- `privacy_mode` (`registrar-domain-transfer-in-create.privacy_mode`; string, optional) — WHOIS privacy mode to apply after transfer completes. Defaults to the extension's default privacy mode (typically `redaction`).
  - one of `"off"`, `"redaction"` · example: `"redaction"`

## Example requests

### Minimal transfer request

Minimal request with just domain name and auth code. Contacts are
gathered from the account's configured default address book entry
(returns 400 if none is configured). All other fields use their
default values.

```json
{
  "auth_code": "bml4b3M+Pj5hcmNoLWxpbnV4"
}
```

### Transfer with explicit options

Transfer specifying all optional fields.

```json
{
  "auth_code": "bml4b3M+Pj5hcmNoLWxpbnV4",
  "auto_renew": true,
  "contacts": {
    "registrant": {
      "email": "ada@example.com",
      "phone": "+1.5555555555",
      "postal_info": {
        "address": {
          "city": "Austin",
          "country_code": "US",
          "postal_code": "78701",
          "state": "TX",
          "street": "123 Main St"
        },
        "name": "Ada Lovelace",
        "organization": "Example Inc"
      }
    }
  },
  "privacy_mode": "redaction"
}
```

## Code samples

### cf CLI

```cf
cf registrar registrations transfer-in <domain-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar/registrations/$DOMAIN_NAME/transfer-in \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auth_code":"bml4b3M+Pj5hcmNoLWxpbnV4"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const workflowStatus = await client.registrar.transferIn.create('example.com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  auth_code: 'bml4b3M+Pj5hcmNoLWxpbnV4',
});

console.log(workflowStatus.completed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
workflow_status = client.registrar.transfer_in.create(
    domain_name="example.com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    auth_code="bml4b3M+Pj5hcmNoLWxpbnV4",
)
print(workflow_status.completed)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  workflowStatus, err := client.Registrar.TransferIn.New(
    context.TODO(),
    "example.com",
    registrar.TransferInNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      AuthCode: cloudflare.F("bml4b3M+Pj5hcmNoLWxpbnV4"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", workflowStatus.Completed)
}

```

## Responses

### 202

Transfer initiated. The workflow is now processing asynchronously.
Poll `GET /accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in-status` to track
progress. Transfers typically take 1–10 days.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": false,
    "context": {
      "domain_name": "example.com"
    },
    "created_at": "2025-10-27T10:00:00Z",
    "links": {
      "resource": "/accounts/abc/registrar/registrations/example.com",
      "self": "/accounts/abc/registrar/registrations/example.com/transfer-in-status"
    },
    "state": "pending",
    "updated_at": "2025-10-27T10:00:01Z"
  },
  "success": true
}
```

Headers:

- `Location` (`registrar-domain-transfer-in-create.response.202.header.Location`; string, optional) — URL of the transfer status resource (same as `links.self`).
- `Preference-Applied` (`registrar-domain-transfer-in-create.response.202.header.Preference-Applied`; string, optional) — Set to `respond-async` when the server honored the preference.

Body:

- `errors` (`registrar-domain-transfer-in-create.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`registrar-domain-transfer-in-create.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-domain-transfer-in-create.response.202.errors.message`; string, required)
  - `source` (`registrar-domain-transfer-in-create.response.202.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-domain-transfer-in-create.response.202.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`registrar-domain-transfer-in-create.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`registrar-domain-transfer-in-create.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-domain-transfer-in-create.response.202.messages.message`; string, required)
  - `source` (`registrar-domain-transfer-in-create.response.202.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-domain-transfer-in-create.response.202.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`registrar-domain-transfer-in-create.response.202.result`; object, required) — Status of an async registration workflow.
  - `completed` (`registrar-domain-transfer-in-create.response.202.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `created_at` (`registrar-domain-transfer-in-create.response.202.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`registrar-domain-transfer-in-create.response.202.result.links`; object, required)
    - `self` (`registrar-domain-transfer-in-create.response.202.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`registrar-domain-transfer-in-create.response.202.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`registrar-domain-transfer-in-create.response.202.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`registrar-domain-transfer-in-create.response.202.result.updated_at`; string, required)
    - format: `date-time`
  - `context` (`registrar-domain-transfer-in-create.response.202.result.context`; object, optional) — Provides workflow-specific data. For domain-centric workflows, `context.domain_name` identifies the workflow subject.
  - `error` (`registrar-domain-transfer-in-create.response.202.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`registrar-domain-transfer-in-create.response.202.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`registrar-domain-transfer-in-create.response.202.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`registrar-domain-transfer-in-create.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Transfer initiation failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "object at root is missing required properties: auth_code",
      "source": {
        "pointer": "/auth_code"
      }
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`registrar-domain-transfer-in-create.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`registrar-domain-transfer-in-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`registrar-domain-transfer-in-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`registrar-domain-transfer-in-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar/registrations/methods/transfer-in/index.md
