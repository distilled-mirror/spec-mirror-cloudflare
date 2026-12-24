---
title: "Get Registration Contacts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Registration Contacts

Path: API Reference › Registrar Sandbox › Registrations › Contacts

`GET /accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/contacts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/contacts`

Returns the stored contacts for a domain registered with Cloudflare under
this account.

Roles without a stored contact are omitted. For example, if the domain has
no technical contact, `result.contacts` omits the `technical` key.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-contacts-get.path.account_id`; string, required) — Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`sandbox-registrar-domain-registration-contacts-get.path.domain_name`; string, required) — Fully qualified name of the registered domain.
  - example: `"example.com"`

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations contacts get <domain-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations/$DOMAIN_NAME/contacts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Stored registration contacts.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "contacts": {
      "registrant": {
        "email": "ada@example.com",
        "phone": "+1.5125550100",
        "postal_info": {
          "address": {
            "city": "Austin",
            "country_code": "US",
            "postal_code": "78701",
            "state": "TX",
            "street": "123 Main St"
          },
          "name": "Ada Lovelace"
        }
      }
    }
  },
  "success": true
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-get.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-get.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-get.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-contacts-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-get.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-get.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-get.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-contacts-get.response.200.result`; object, required)
  - `contacts` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts`; object, required) — Contacts keyed by role. Roles without a stored contact are omitted.
    - `registrant` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant`; object, required) — Contact data for the domain registration. This information is submitted to the domain registry and, depending on extension and privacy settings, may appear in public WHOIS records.
      - `email` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
        - format: `email` · example: `"ada@example.com"`
      - `phone` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
        - example: `"+1.5555555555"`
      - `postal_info` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
        - `address` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.address`; object, required) — Physical mailing address for the contact.
          - `city` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.address.city`; string, required) — City or locality name.
            - example: `"Austin"`
          - `country_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
            - example: `"US"`
          - `postal_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
            - example: `"78701"`
          - `state` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
            - example: `"TX"`
          - `street` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.address.street`; string, required) — Street address including building/suite number.
            - example: `"123 Main St"`
        - `name` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
          - example: `"Ada Lovelace"`
        - `organization` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
          - example: `"Example Inc"`
      - `fax` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.registrant.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
        - example: `"+1.5555555555"`
    - `administrator` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator`; object, optional) — Contact data for the domain registration. This information is submitted to the domain registry and, depending on extension and privacy settings, may appear in public WHOIS records.
      - `email` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
        - format: `email` · example: `"ada@example.com"`
      - `phone` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
        - example: `"+1.5555555555"`
      - `postal_info` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
        - `address` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.address`; object, required) — Physical mailing address for the contact.
          - `city` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.address.city`; string, required) — City or locality name.
            - example: `"Austin"`
          - `country_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
            - example: `"US"`
          - `postal_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
            - example: `"78701"`
          - `state` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
            - example: `"TX"`
          - `street` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.address.street`; string, required) — Street address including building/suite number.
            - example: `"123 Main St"`
        - `name` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
          - example: `"Ada Lovelace"`
        - `organization` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
          - example: `"Example Inc"`
      - `fax` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.administrator.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
        - example: `"+1.5555555555"`
    - `billing` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing`; object, optional) — Contact data for the domain registration. This information is submitted to the domain registry and, depending on extension and privacy settings, may appear in public WHOIS records.
      - `email` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
        - format: `email` · example: `"ada@example.com"`
      - `phone` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
        - example: `"+1.5555555555"`
      - `postal_info` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
        - `address` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.address`; object, required) — Physical mailing address for the contact.
          - `city` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.address.city`; string, required) — City or locality name.
            - example: `"Austin"`
          - `country_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
            - example: `"US"`
          - `postal_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
            - example: `"78701"`
          - `state` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
            - example: `"TX"`
          - `street` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.address.street`; string, required) — Street address including building/suite number.
            - example: `"123 Main St"`
        - `name` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
          - example: `"Ada Lovelace"`
        - `organization` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
          - example: `"Example Inc"`
      - `fax` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.billing.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
        - example: `"+1.5555555555"`
    - `technical` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical`; object, optional) — Contact data for the domain registration. This information is submitted to the domain registry and, depending on extension and privacy settings, may appear in public WHOIS records.
      - `email` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.email`; string, required) — Email address for the contact. Used for domain-related communications, such as ownership verification and renewal notices for the registrant.
        - format: `email` · example: `"ada@example.com"`
      - `phone` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.phone`; string, required) — Phone number in E.164 format: `+{country_code}.{number}` without spaces or dashes. Examples: `+1.5555555555` (US), `+44.2071234567` (UK), `+81.312345678` (Japan).
        - example: `"+1.5555555555"`
      - `postal_info` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info`; object, required) — Postal/mailing information for the contact. The `name` field is the complete contact name in one string. Some registries require a complete personal name, including a family or last name where applicable, but this API does not accept separate first-name and last-name fields for registration contacts.
        - `address` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.address`; object, required) — Physical mailing address for the contact.
          - `city` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.address.city`; string, required) — City or locality name.
            - example: `"Austin"`
          - `country_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.address.country_code`; string, required) — Two-letter country code per ISO 3166-1 alpha-2 (e.g., `US`, `GB`, `CA`, `DE`).
            - example: `"US"`
          - `postal_code` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.address.postal_code`; string, required) — Postal or ZIP code.
            - example: `"78701"`
          - `state` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.address.state`; string, required) — State, province, or region. Use the standard abbreviation where applicable (e.g., `TX` for Texas, `ON` for Ontario).
            - example: `"TX"`
          - `street` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.address.street`; string, required) — Street address including building/suite number.
            - example: `"123 Main St"`
        - `name` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.name`; string, required) — Full legal name of the contact, including all required name components for an individual or authorized representative. Some registries require a complete personal name that includes a family or last name where applicable. Provide the complete name in this single field, for example `Ada Lovelace`; do not send separate first-name or last-name fields.
          - example: `"Ada Lovelace"`
        - `organization` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.postal_info.organization`; string, optional) — Organization or company name. Optional for individual registrants.
          - example: `"Example Inc"`
      - `fax` (`sandbox-registrar-domain-registration-contacts-get.response.200.result.contacts.technical.fax`; string, optional) — Fax number in E.164 format (e.g., `+1.5555555555`). Optional. Most registrations do not require a fax number.
        - example: `"+1.5555555555"`
- `success` (`sandbox-registrar-domain-registration-contacts-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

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

- `errors` (`sandbox-registrar-domain-registration-contacts-get.response.404.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-get.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-get.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-get.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 422

Invalid domain name.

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

- `errors` (`sandbox-registrar-domain-registration-contacts-get.response.422.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-get.response.422.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-get.response.422.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-get.response.422.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/contacts/methods/get/index.md
