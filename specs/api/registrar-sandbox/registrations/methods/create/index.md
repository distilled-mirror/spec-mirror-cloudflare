---
title: "Create Registration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Registration

Path: API Reference › Registrar Sandbox › Registrations

`POST /accounts/{account_id}/registrar-sandbox/registrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations`

Starts a domain registration workflow.

### Prerequisites
- The account must not already be at the maximum supported domain limit.
    A single account may own up to 500 domains in total across registrations
    created through either the dashboard or this API.
- The domain must be on a supported extension for programmatic registration.
- Use `POST /domain-check` immediately before calling this endpoint to confirm
    real-time availability and pricing.

### Defaults
- `years`: defaults to the extension's minimum registration period (1 year for
    most extensions, but varies — for example, `.ai` (if supported) requires a minimum of 2 years).
- `auto_renew`: defaults to `false`. Setting it to `true` is an explicit
    opt-in authorizing Cloudflare to charge the account's default payment
    method up to 30 days before domain expiry to renew the registration.
    Renewal pricing may change over time based on registry pricing.
- `privacy_mode`: defaults to `redaction`.

### Premium domains
Premium domain registration is not currently supported by this API.
If `POST /domain-check` returns `tier: premium`, do not call this
endpoint for that domain.

### Response behavior
By default, the server holds the connection for a bounded, server-defined
amount of time while the registration completes. Most registrations finish
within this window and return `201 Created` with a completed workflow status.

If the registration is still processing after this synchronous wait window,
the server returns `202 Accepted`. Poll the URL in `links.self` to track progress.

To skip the wait and receive an immediate `202`, send `Prefer: respond-async`.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-create.path.account_id`; string, required) — Cloudflare account ID. Required for all Registrar API operations.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `Prefer` (`sandbox-registrar-domain-registration-create.header.Prefer`; string, optional) — Set to `respond-async` to receive an immediate `202 Accepted` without waiting for the operation to complete (RFC 7240). The header may be combined with other preferences using standard comma-separated syntax.

## Request body

_Required._

- `domain_name` (`sandbox-registrar-domain-registration-create.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
  - example: `"example.com"`
- `acknowledgements` (`sandbox-registrar-domain-registration-create.acknowledgements`; object, optional) — Provides user acknowledgements for a specific extension or premium registration flow. The extension registration schema from the extension discovery endpoint identifies the required keys.
  - example: `{"fees":{"currency":"USD","registration_fee":10,"renewal_fee":10}}`
- `auto_renew` (`sandbox-registrar-domain-registration-create.auto_renew`; boolean, optional) — Enable or disable automatic renewal. Defaults to `false` if omitted. Setting this field to `true` is an explicit opt-in authorizing Cloudflare to charge the account's default payment method up to 30 days before domain expiry to renew the domain automatically. Renewal pricing may change over time based on registry pricing.
  - default: `false` · example: `false`
- `contact_extensions` (`sandbox-registrar-domain-registration-create.contact_extensions`; object, optional) — Provides registry-specific contact extension values for the registrant. `GET /accounts/{account_id}/registrar/extensions/{extension}` identifies the required keys and allowed values for each extension in the `registration_schema.properties.contact_extensions` object. Examples include `.us` nexus fields, `.uk` registrant type fields, and `.ca` legal type fields. Omit this object when the extension's registration schema excludes `contact_extensions`.
  - example: `{"application_purpose":"P3","nexus_category":"C11"}`
- `contacts` (`sandbox-registrar-domain-registration-create.contacts`; object, optional) — Provides contact data for the registration request. The per-extension schema from `GET /accounts/{account_id}/registrar/extensions/{extension}` defines the accepted contact roles. Every currently supported extension requires only `contacts.registrant` from API callers. Callers may provide additional roles such as `technical`, `administrator`, and `billing` when the extension schema includes them. When a registry requires an omitted role, Cloudflare may derive that contact from `contacts.registrant`. When the request omits either the entire `contacts` object or `contacts.registrant`, the system uses the account's default address book entry as the registrant contact. The account owner must configure this default at `https://dash.cloudflare.com/{account_id}/domains/registrations`, where they can create or update the address book entry and accept the required agreement. Dashboard settings currently provide the only way to manage address book entries. Without either a default address book entry or a registrant contact, the registration request fails validation.
  - `administrator` (`sandbox-registrar-domain-registration-create.contacts.administrator`; object, optional) — Optional administrator contact. Accepted only when the extension schema includes this role. When the registry requires an omitted contact, Cloudflare may derive it from `contacts.registrant`.
    - `email` (`sandbox-registrar-domain-registration-create.contacts.administrator.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`sandbox-registrar-domain-registration-create.contacts.administrator.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`sandbox-registrar-domain-registration-create.contacts.administrator.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`sandbox-registrar-domain-registration-create.contacts.administrator.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
  - `billing` (`sandbox-registrar-domain-registration-create.contacts.billing`; object, optional) — Optional billing contact. Accepted only when the extension schema includes this role. When the registry requires an omitted contact, Cloudflare may derive it from `contacts.registrant`.
    - `email` (`sandbox-registrar-domain-registration-create.contacts.billing.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`sandbox-registrar-domain-registration-create.contacts.billing.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`sandbox-registrar-domain-registration-create.contacts.billing.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`sandbox-registrar-domain-registration-create.contacts.billing.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
  - `registrant` (`sandbox-registrar-domain-registration-create.contacts.registrant`; object, optional) — Optional registrant contact. If omitted, the account's default address book entry is used instead.
    - `email` (`sandbox-registrar-domain-registration-create.contacts.registrant.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`sandbox-registrar-domain-registration-create.contacts.registrant.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`sandbox-registrar-domain-registration-create.contacts.registrant.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`sandbox-registrar-domain-registration-create.contacts.registrant.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
  - `technical` (`sandbox-registrar-domain-registration-create.contacts.technical`; object, optional) — Optional technical contact. Accepted only when the extension schema includes this role. When the registry requires an omitted contact, Cloudflare may derive it from `contacts.registrant`.
    - `email` (`sandbox-registrar-domain-registration-create.contacts.technical.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
      - format: `email` · example: `"ada@example.com"`
    - `phone` (`sandbox-registrar-domain-registration-create.contacts.technical.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
      - example: `"+1.5555555555"`
    - `postal_info` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
      - `address` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.address`; object, required) — Physical mailing address for the contact.
        - `city` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.address.city`; string, required) — City or locality name.
          - example: `"Austin"`
        - `country_code` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
          - example: `"US"`
        - `postal_code` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
          - example: `"78701"`
        - `state` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
          - example: `"TX"`
        - `street` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.address.street`; string, required) — Street address including building/suite number.
          - example: `"123 Main St"`
      - `name` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
        - example: `"Ada Lovelace"`
      - `organization` (`sandbox-registrar-domain-registration-create.contacts.technical.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
        - example: `"Example Inc"`
    - `fax` (`sandbox-registrar-domain-registration-create.contacts.technical.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
      - example: `"+1.5555555555"`
- `privacy_mode` (`sandbox-registrar-domain-registration-create.privacy_mode`; string, optional) — Sets the WHOIS privacy mode for the registration. Defaults to `redaction`. - `off`: Disables WHOIS privacy. - `redaction`: Requests WHOIS redaction where the extension supports it. Some extensions exclude privacy and redaction.
  - one of `"off"`, `"redaction"` · default: `"redaction"` · example: `"redaction"`
- `years` (`sandbox-registrar-domain-registration-create.years`; integer, optional) — Sets the registration term from 1 to 10 years. When omitted, this field defaults to the registry's minimum registration period for the extension. Most extensions require 1 year, while some require longer minimum terms (e.g., `.ai` requires 2 years). Each registry may also enforce its own maximum registration term. A request above that maximum fails. When uncertain, omit this field to use the default.
  - maximum: `10` · minimum: `1` · example: `1`

## Example requests

### Register a .ca domain with legal type

CA registrations require a registrant legal type.
Provide the required value in `contact_extensions` as described
by the live .ca registration schema.

```json
{
  "auto_renew": false,
  "contact_extensions": {
    "ca_legal_type": "CCT"
  },
  "contacts": {
    "registrant": {
      "email": "ada@example.ca",
      "phone": "+1.6135550100",
      "postal_info": {
        "address": {
          "city": "Ottawa",
          "country_code": "CA",
          "postal_code": "K1A 0B1",
          "state": "ON",
          "street": "123 Queen St"
        },
        "name": "Ada Lovelace",
        "organization": "Example Canada Inc"
      }
    }
  },
  "domain_name": "my-brand-example.ca",
  "years": 1
}
```

### Register with explicit role contacts

Some extension schemas accept additional standard contact roles such as `technical`, `administrator`, and `billing`. When these roles are provided explicitly, Cloudflare preserves the supplied role-specific contact data instead of deriving it from `contacts.registrant`.

```json
{
  "auto_renew": false,
  "contacts": {
    "administrator": {
      "email": "katherine@example.io",
      "phone": "+1.5555550102",
      "postal_info": {
        "address": {
          "city": "San Francisco",
          "country_code": "US",
          "postal_code": "94103",
          "state": "CA",
          "street": "789 Mission St"
        },
        "name": "Katherine Johnson",
        "organization": "Example Admin Inc"
      }
    },
    "billing": {
      "email": "dorothy@example.io",
      "phone": "+1.5555550103",
      "postal_info": {
        "address": {
          "city": "San Francisco",
          "country_code": "US",
          "postal_code": "94105",
          "state": "CA",
          "street": "101 Howard St"
        },
        "name": "Dorothy Vaughan",
        "organization": "Example Billing Inc"
      }
    },
    "registrant": {
      "email": "ada@example.io",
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
    },
    "technical": {
      "email": "grace@example.io",
      "phone": "+1.5555550101",
      "postal_info": {
        "address": {
          "city": "San Francisco",
          "country_code": "US",
          "postal_code": "94105",
          "state": "CA",
          "street": "456 Market St"
        },
        "name": "Grace Hopper",
        "organization": "Example Technical Inc"
      }
    }
  },
  "domain_name": "my-brand-example.io",
  "years": 1
}
```

### Minimal registration — just a domain name

The simplest registration request uses the following defaults.
- `years` defaults to the extension's minimum registration period (typically 1 year).
- `auto_renew` defaults to `false`.
- `privacy_mode` defaults to `redaction`.
- Registrant contact falls back to the account's default address book entry.

```json
{
  "domain_name": "my-new-startup.com"
}
```

### Register for multiple years

Register a domain for 3 years.

```json
{
  "domain_name": "longterm-project.dev",
  "years": 3
}
```

### Register a .uk domain with registrant type

.uk registrations can require registrant type information. For
organization registrants, include the company number when the
live registration schema requires it.

```json
{
  "auto_renew": false,
  "contact_extensions": {
    "company_number": "12345678",
    "registrant_type": "LTD"
  },
  "contacts": {
    "registrant": {
      "email": "ada@example.co.uk",
      "phone": "+44.2071234567",
      "postal_info": {
        "address": {
          "city": "London",
          "country_code": "GB",
          "postal_code": "SW1A 1AA",
          "state": "London",
          "street": "1 Example Street"
        },
        "name": "Ada Lovelace",
        "organization": "Example UK Ltd"
      }
    }
  },
  "domain_name": "my-brand-example.uk",
  "years": 1
}
```

### Register a .us domain with contact extensions

Some extensions require registry-specific contact extension
values in addition to the standard registrant contact. The
extension discovery endpoint is authoritative for the required
keys and allowed values.

```json
{
  "auto_renew": false,
  "contact_extensions": {
    "application_purpose": "P3",
    "nexus_category": "C11"
  },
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
  "domain_name": "my-brand-example.us",
  "years": 1
}
```

### Register with explicit registrant contact

Provide registrant contact data inline if the account does not have
a default address book entry, or to override it for this registration.
`postal_info.name` is the complete contact name in one field.
Some registries require a complete personal name, including a
family or last name where applicable, but this API does not
accept separate first-name and last-name fields.

```json
{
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
  "domain_name": "example.com",
  "years": 1
}
```

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations create \
    --domain-name <domain-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auto_renew":false,"contact_extensions":{"ca_legal_type":"CCT"},"contacts":{"registrant":{"email":"ada@example.ca","phone":"+1.6135550100","postal_info":{"address":{"city":"Ottawa","country_code":"CA","postal_code":"K1A 0B1","state":"ON","street":"123 Queen St"},"name":"Ada Lovelace","organization":"Example Canada Inc"}}},"domain_name":"my-brand-example.ca","years":1}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const registration = await client.registrarSandbox.registrations.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  domain_name: 'my-brand-example.io',
  contacts: {
    administrator: {
      email: 'katherine@example.io',
      phone: '+1.5555550102',
      postal_info: {
        address: {
          city: 'San Francisco',
          country_code: 'US',
          postal_code: '94103',
          state: 'CA',
          street: '789 Mission St',
        },
        name: 'Katherine Johnson',
        organization: 'Example Admin Inc',
      },
    },
    billing: {
      email: 'dorothy@example.io',
      phone: '+1.5555550103',
      postal_info: {
        address: {
          city: 'San Francisco',
          country_code: 'US',
          postal_code: '94105',
          state: 'CA',
          street: '101 Howard St',
        },
        name: 'Dorothy Vaughan',
        organization: 'Example Billing Inc',
      },
    },
    registrant: {
      email: 'ada@example.io',
      phone: '+1.5555555555',
      postal_info: {
        address: {
          city: 'Austin',
          country_code: 'US',
          postal_code: '78701',
          state: 'TX',
          street: '123 Main St',
        },
        name: 'Ada Lovelace',
        organization: 'Example Inc',
      },
    },
    technical: {
      email: 'grace@example.io',
      phone: '+1.5555550101',
      postal_info: {
        address: {
          city: 'San Francisco',
          country_code: 'US',
          postal_code: '94105',
          state: 'CA',
          street: '456 Market St',
        },
        name: 'Grace Hopper',
        organization: 'Example Technical Inc',
      },
    },
  },
  years: 1,
});

console.log(registration.completed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
registration = client.registrar_sandbox.registrations.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    domain_name="my-brand-example.io",
    auto_renew=False,
    contacts={
        "administrator": {
            "email": "katherine@example.io",
            "phone": "+1.5555550102",
            "postal_info": {
                "address": {
                    "city": "San Francisco",
                    "country_code": "US",
                    "postal_code": "94103",
                    "state": "CA",
                    "street": "789 Mission St",
                },
                "name": "Katherine Johnson",
                "organization": "Example Admin Inc",
            },
        },
        "billing": {
            "email": "dorothy@example.io",
            "phone": "+1.5555550103",
            "postal_info": {
                "address": {
                    "city": "San Francisco",
                    "country_code": "US",
                    "postal_code": "94105",
                    "state": "CA",
                    "street": "101 Howard St",
                },
                "name": "Dorothy Vaughan",
                "organization": "Example Billing Inc",
            },
        },
        "registrant": {
            "email": "ada@example.io",
            "phone": "+1.5555555555",
            "postal_info": {
                "address": {
                    "city": "Austin",
                    "country_code": "US",
                    "postal_code": "78701",
                    "state": "TX",
                    "street": "123 Main St",
                },
                "name": "Ada Lovelace",
                "organization": "Example Inc",
            },
        },
        "technical": {
            "email": "grace@example.io",
            "phone": "+1.5555550101",
            "postal_info": {
                "address": {
                    "city": "San Francisco",
                    "country_code": "US",
                    "postal_code": "94105",
                    "state": "CA",
                    "street": "456 Market St",
                },
                "name": "Grace Hopper",
                "organization": "Example Technical Inc",
            },
        },
    },
    years=1,
)
print(registration.completed)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar_sandbox"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  registration, err := client.RegistrarSandbox.Registrations.New(context.TODO(), registrar_sandbox.RegistrationNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    DomainName: cloudflare.F("my-brand-example.io"),
    Contacts: cloudflare.F(registrar_sandbox.RegistrationNewParamsContacts{
      Administrator: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsAdministrator{
        Email: cloudflare.F("katherine@example.io"),
        Phone: cloudflare.F("+1.5555550102"),
        PostalInfo: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsAdministratorPostalInfo{
          Address: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsAdministratorPostalInfoAddress{
            City: cloudflare.F("San Francisco"),
            CountryCode: cloudflare.F("US"),
            PostalCode: cloudflare.F("94103"),
            State: cloudflare.F("CA"),
            Street: cloudflare.F("789 Mission St"),
          }),
          Name: cloudflare.F("Katherine Johnson"),
          Organization: cloudflare.F("Example Admin Inc"),
        }),
      }),
      Billing: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsBilling{
        Email: cloudflare.F("dorothy@example.io"),
        Phone: cloudflare.F("+1.5555550103"),
        PostalInfo: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsBillingPostalInfo{
          Address: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsBillingPostalInfoAddress{
            City: cloudflare.F("San Francisco"),
            CountryCode: cloudflare.F("US"),
            PostalCode: cloudflare.F("94105"),
            State: cloudflare.F("CA"),
            Street: cloudflare.F("101 Howard St"),
          }),
          Name: cloudflare.F("Dorothy Vaughan"),
          Organization: cloudflare.F("Example Billing Inc"),
        }),
      }),
      Registrant: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsRegistrant{
        Email: cloudflare.F("ada@example.io"),
        Phone: cloudflare.F("+1.5555555555"),
        PostalInfo: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsRegistrantPostalInfo{
          Address: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsRegistrantPostalInfoAddress{
            City: cloudflare.F("Austin"),
            CountryCode: cloudflare.F("US"),
            PostalCode: cloudflare.F("78701"),
            State: cloudflare.F("TX"),
            Street: cloudflare.F("123 Main St"),
          }),
          Name: cloudflare.F("Ada Lovelace"),
          Organization: cloudflare.F("Example Inc"),
        }),
      }),
      Technical: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsTechnical{
        Email: cloudflare.F("grace@example.io"),
        Phone: cloudflare.F("+1.5555550101"),
        PostalInfo: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsTechnicalPostalInfo{
          Address: cloudflare.F(registrar_sandbox.RegistrationNewParamsContactsTechnicalPostalInfoAddress{
            City: cloudflare.F("San Francisco"),
            CountryCode: cloudflare.F("US"),
            PostalCode: cloudflare.F("94105"),
            State: cloudflare.F("CA"),
            Street: cloudflare.F("456 Market St"),
          }),
          Name: cloudflare.F("Grace Hopper"),
          Organization: cloudflare.F("Example Technical Inc"),
        }),
      }),
    }),
    Years: cloudflare.F(int64(1)),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", registration.Completed)
}

```

## Responses

### 201

Registration completed successfully within the synchronous wait window.
The workflow status will have `state: succeeded` and `completed: true`.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": true,
    "context": {
      "domain_name": "example.com",
      "registration": {
        "auto_renew": true,
        "created_at": "2025-10-27T10:00:00Z",
        "domain_name": "example.com",
        "expires_at": "2026-10-27T10:00:00Z",
        "locked": true,
        "privacy_mode": "redaction",
        "status": "active"
      }
    },
    "created_at": "2025-10-27T10:00:00Z",
    "links": {
      "resource": "/accounts/abc/registrar/registrations/example.com",
      "self": "/accounts/abc/registrar/registrations/example.com/registration-status"
    },
    "state": "succeeded",
    "updated_at": "2025-10-27T10:00:03Z"
  },
  "success": true
}
```

Headers:

- `Preference-Applied` (`sandbox-registrar-domain-registration-create.response.201.header.Preference-Applied`; string, optional) — Echoed when the server honored a `Prefer` header.

Body:

- `errors` (`sandbox-registrar-domain-registration-create.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-create.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-create.response.201.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-create.response.201.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-create.response.201.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-create.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-create.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-create.response.201.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-create.response.201.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-create.response.201.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-create.response.201.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-create.response.201.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `created_at` (`sandbox-registrar-domain-registration-create.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-create.response.201.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-create.response.201.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-create.response.201.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-create.response.201.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-create.response.201.result.updated_at`; string, required)
    - format: `date-time`
  - `context` (`sandbox-registrar-domain-registration-create.response.201.result.context`; object, optional) — Provides workflow-specific data. For domain-centric workflows, `context.domain_name` identifies the workflow subject.
  - `error` (`sandbox-registrar-domain-registration-create.response.201.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-create.response.201.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-create.response.201.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-create.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 202

Registration is still processing. This occurs when the operation did
not complete within the synchronous wait window, or when `Prefer: respond-async`
was sent. Poll the URL in `links.self` to track progress.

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
      "self": "/accounts/abc/registrar/registrations/example.com/registration-status"
    },
    "state": "in_progress",
    "updated_at": "2025-10-27T10:00:10Z"
  },
  "success": true
}
```

Headers:

- `Location` (`sandbox-registrar-domain-registration-create.response.202.header.Location`; string, optional) — URL of the workflow status resource (same as `links.self`).
- `Preference-Applied` (`sandbox-registrar-domain-registration-create.response.202.header.Preference-Applied`; string, optional) — Set to `respond-async` when the server honored the preference.

Body:

- `errors` (`sandbox-registrar-domain-registration-create.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-create.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-create.response.202.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-create.response.202.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-create.response.202.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-create.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-create.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-create.response.202.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-create.response.202.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-create.response.202.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-create.response.202.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-create.response.202.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `created_at` (`sandbox-registrar-domain-registration-create.response.202.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-create.response.202.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-create.response.202.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-create.response.202.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-create.response.202.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-create.response.202.result.updated_at`; string, required)
    - format: `date-time`
  - `context` (`sandbox-registrar-domain-registration-create.response.202.result.context`; object, optional) — Provides workflow-specific data. For domain-centric workflows, `context.domain_name` identifies the workflow subject.
  - `error` (`sandbox-registrar-domain-registration-create.response.202.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-create.response.202.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-create.response.202.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-create.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create registration failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Domain limit reached: you cannot register more than 500 domains.",
      "source": {
        "pointer": "/domain_name"
      }
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-create.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/methods/create/index.md
