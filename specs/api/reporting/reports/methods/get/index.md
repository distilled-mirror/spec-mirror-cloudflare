---
title: "Get a generated report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a generated report

Path: API Reference › Reporting › Reports

`GET /accounts/{account_id}/reporting/reports/{report_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/reporting/reports/{report_id}`

Gets a generated report by identifier.

Accepted token permissions (at least one required): `#reports:read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`reporting-reports-get.path.account_id`; string, required) — Cloudflare public account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_id` (`reporting-reports-get.path.report_id`; string, required) — Unique report identifier
  - format: `uuid` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

## Code samples

### cf CLI

```cf
cf reporting reports get <report-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/reporting/reports/$REPORT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Report retrieved successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "generated_on": "2024-01-15T09:05:23Z",
    "generation_id": "c3d4e5f6-g7h8-9012-cdef-345678901234",
    "policy_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "policy_version": 1,
    "reason": "invalid_entitlements",
    "report": {
      "type": "application_security_report_v1",
      "value": {
        "input": {
          "time_range": {
            "end_time": "2024-01-08T00:00:00Z",
            "start_time": "2024-01-01T00:00:00Z"
          }
        },
        "output": {
          "account_id": "f1234567890abcdef1234567890abcdef",
          "account_name": "Cloudflare Example",
          "industry": "internet",
          "industry_percentile": 75.5,
          "time_range": {
            "end_time": "2024-01-08T00:00:00Z",
            "start_time": "2024-01-01T00:00:00Z"
          },
          "top_countries_by_mitigated_requests": [
            {
              "count": 8934,
              "country_alpha2": "US"
            }
          ],
          "top_countries_by_served_requests": [
            {
              "count": 8934,
              "country_alpha2": "US"
            }
          ],
          "top_hostnames_by_mitigated_requests": [
            {
              "count": 15420,
              "hostname": "api.example.com"
            }
          ],
          "top_rules_by_mitigated_requests": [
            {
              "count": 234,
              "description": "Block known malicious IPs",
              "kind": "custom",
              "rule_id": "6183d67b5b5b4a07b87e7c7a",
              "ruleset_id": "efb7b8c949ac4650a09736fc",
              "source": "waf"
            }
          ],
          "total_requests": {
            "count": 1250000,
            "percent_change": 15.3
          },
          "total_requests_mitigated": {
            "count": 1250000,
            "percent_change": 15.3
          },
          "total_requests_served": {
            "count": 1250000,
            "percent_change": 15.3
          },
          "total_zones": 25,
          "total_zones_analyzed": 23
        }
      }
    },
    "report_id": "b2c3d4e5-f6g7-8901-bcde-f23456789012",
    "report_settings": {
      "type": "application_security_report_v1",
      "value": {
        "time_range": {
          "end_time": "2024-01-08T00:00:00Z",
          "start_time": "2024-01-01T00:00:00Z"
        }
      }
    },
    "report_status": "scheduled",
    "scheduled_for": "2024-01-15T09:00:00Z",
    "scheduled_on": "2024-01-15T08:30:00Z"
  },
  "success": true
}
```

- `result` (`reporting-reports-get.response.200.result`; object, required, nullable)
  - `generation_id` (`reporting-reports-get.response.200.result.generation_id`; string, required) — Unique identifier for this generation attempt (for retry/deduplication)
    - format: `uuid` · example: `"c3d4e5f6-g7h8-9012-cdef-345678901234"`
  - `policy_id` (`reporting-reports-get.response.200.result.policy_id`; string, required) — Reference to the policy that generated this report
    - format: `uuid` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
  - `policy_version` (`reporting-reports-get.response.200.result.policy_version`; integer, required) — Version of the policy that was used to generate this report (positive integer starting at 1)
    - minimum: `0` · example: `1`
  - `report` (`reporting-reports-get.response.200.result.report`; one of, required) — The actual report data and findings
    - one of the following:
      - `object`
        - `type` (`reporting-reports-get.response.200.result.report.1.type`; string, required) — Type identifier for Application Security Report V1
          - one of `"application_security_report_v1"`
        - `value` (`reporting-reports-get.response.200.result.report.1.value`; object, required)
          - `input` (`reporting-reports-get.response.200.result.report.1.value.input`; object, required) — Input parameters required to generate an Application Security Report V1
            - `time_range` (`reporting-reports-get.response.200.result.report.1.value.input.time_range`; object, required) — Time range specification for reports and queries. Used to define the period of data to include in analysis.
              - `end_time` (`reporting-reports-get.response.200.result.report.1.value.input.time_range.end_time`; string, required, nullable) — End timestamp for the time range (exclusive). Must be after start_time. Accepts ISO 8601 date strings or Date objects.
                - format: `date-time` · example: `"2024-01-08T00:00:00Z"`
              - `start_time` (`reporting-reports-get.response.200.result.report.1.value.input.time_range.start_time`; string, required, nullable) — Start timestamp for the time range (inclusive). Accepts ISO 8601 date strings or Date objects.
                - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
          - `output` (`reporting-reports-get.response.200.result.report.1.value.output`; object, required)
            - `account_id` (`reporting-reports-get.response.200.result.report.1.value.output.account_id`; string, required) — Cloudflare account ID this report was generated for
              - example: `"f1234567890abcdef1234567890abcdef"`
            - `account_name` (`reporting-reports-get.response.200.result.report.1.value.output.account_name`; string, required) — Human-readable name of the account
              - example: `"Cloudflare Example"`
            - `industry` (`reporting-reports-get.response.200.result.report.1.value.output.industry`; any of, required) — The industry of the account.
              - example: `"internet"`
              - any of the following:
                - `Unknown`: one of `"unknown"` — Industry: Unknown
                - `Unsupported`: one of `"unsupported"` — Industry: Unsupported
                - `Accounting`: one of `"accounting"` — Industry: Accounting
                - `Adult Entertainment`: one of `"adult_entertainment"` — Industry: Adult Entertainment
                - `Agriculture`: one of `"agriculture"` — Industry: Agriculture
                - `Airlines Aviation Aerospace`: one of `"airlines_aviation_aerospace"` — Industry: Airlines, Aviation & Aerospace
                - `Animation Design`: one of `"animation_design"` — Industry: Animation & Design
                - `Apparel Fashion`: one of `"apparel_fashion"` — Industry: Apparel & Fashion
                - `Architecture Planning`: one of `"architecture_planning"` — Industry: Architecture & Planning
                - `Automotive`: one of `"automotive"` — Industry: Automotive
                - `Banking Financial Services`: one of `"banking_financial_services"` — Industry: Banking & Financial Services
                - `Broadcast Media`: one of `"broadcast_media"` — Industry: Broadcast Media
                - `Building Materials Construction`: one of `"building_materials_construction"` — Industry: Building Materials & Construction
                - `Business Services Supplies Equipment`: one of `"business_services_supplies_equipment"` — Industry: Business Services, Supplies & Equipment
                - `Computer Hardware`: one of `"computer_hardware"` — Industry: Computer Hardware
                - `Computer Software`: one of `"computer_software"` — Industry: Computer Software
                - `Construction Civil Engineering`: one of `"construction_civil_engineering"` — Industry: Construction & Civil Engineering
                - `Consumer Electronics`: one of `"consumer_electronics"` — Industry: Consumer Electronics
                - `Consumer Goods`: one of `"consumer_goods"` — Industry: Consumer Goods
                - `Consumer Services`: one of `"consumer_services"` — Industry: Consumer Services
                - `Cosmetics`: one of `"cosmetics"` — Industry: Cosmetics
                - `Cryptocurrency`: one of `"cryptocurrency"` — Industry: Cryptocurrency
                - `Cyber Security`: one of `"cyber_security"` — Industry: Cyber Security
                - `Defense Space`: one of `"defense_space"` — Industry: Defense & Space
                - `E Learning`: one of `"e_learning"` — Industry: E-Learning
                - `Education Academia`: one of `"education_academia"` — Industry: Education & Academia
                - `Education Management`: one of `"education_management"` — Industry: Education Management
                - `Entertainment`: one of `"entertainment"` — Industry: Entertainment
                - `Environmental Services`: one of `"environmental_services"` — Industry: Environmental Services
                - `Events Services`: one of `"events_services"` — Industry: Events Services
                - `Facilities Services`: one of `"facilities_services"` — Industry: Facilities Services
                - `Fine Art Luxury Goods Jewelry`: one of `"fine_art_luxury_goods_jewelry"` — Industry: Fine Art, Luxury Goods & Jewelry
                - `Food Beverage`: one of `"food_beverage"` — Industry: Food & Beverage
                - `Furniture`: one of `"furniture"` — Industry: Furniture
                - `Gambling Casinos`: one of `"gambling_casinos"` — Industry: Gambling & Casinos
                - `Gaming`: one of `"gaming"` — Industry: Gaming
                - `Government`: one of `"government"` — Industry: Government
                - `Health Wellness Fitness`: one of `"health_wellness_fitness"` — Industry: Health, Wellness & Fitness
                - `Holding Companies Conglomerates`: one of `"holding_companies_conglomerates"` — Industry: Holding Companies & Conglomerates
                - `Human Resources Staffing Recruiting`: one of `"human_resources_staffing_recruiting"` — Industry: Human Resources, Staffing & Recruiting
                - `Information Technology Services`: one of `"information_technology_services"` — Industry: Information Technology & Services
                - `Insurance`: one of `"insurance"` — Industry: Insurance
                - `International Public Affairs`: one of `"international_public_affairs"` — Industry: International Public Affairs
                - `International Trade Development`: one of `"international_trade_development"` — Industry: International Trade & Development
                - `Internet`: one of `"internet"` — Industry: Internet
                - `Investment Management`: one of `"investment_management"` — Industry: Investment Management
                - `Law Firms Legal Services`: one of `"law_firms_legal_services"` — Industry: Law Firms & Legal Services
                - `Leisure Travel Tourism`: one of `"leisure_travel_tourism"` — Industry: Leisure, Travel & Tourism
                - `Logistics Supply Chain Import Export`: one of `"logistics_supply_chain_import_export"` — Industry: Logistics, Supply Chain, Import & Export
                - `Management Consulting`: one of `"management_consulting"` — Industry: Management Consulting
                - `Manufacturing Machinery Technology Engineering`: one of `"manufacturing_machinery_technology_engineering"` — Industry: Manufacturing, Machinery, Technology & Engineering
                - `Maritime`: one of `"maritime"` — Industry: Maritime
                - `Market Research`: one of `"market_research"` — Industry: Market Research
                - `Marketing Advertising`: one of `"marketing_advertising"` — Industry: Marketing & Advertising
                - `Media Production Publishing`: one of `"media_production_publishing"` — Industry: Media Production & Publishing
                - `Medical Devices Healthcare Software Services`: one of `"medical_devices_healthcare_software_services"` — Industry: Medical Devices, Healthcare Software & Services
                - `Medical Practices Clinics Hospitals Health Care`: one of `"medical_practices_clinics_hospitals_health_care"` — Industry: Medical Practices, Clinics, Hospitals & Health Care
                - `Military Law Enforcement`: one of `"military_law_enforcement"` — Industry: Military & Law Enforcement
                - `Mining Minerals Metals`: one of `"mining_minerals_metals"` — Industry: Mining, Minerals & Metals
                - `Motion Pictures And Film`: one of `"motion_pictures_and_film"` — Industry: Motion Pictures & Film
                - `Museums Libraries`: one of `"museums_libraries"` — Industry: Museums & Libraries
                - `Music Art`: one of `"music_art"` — Industry: Music & Art
                - `Newspapers`: one of `"newspapers"` — Industry: Newspapers
                - `Nonprofit`: one of `"nonprofit"` — Industry: Nonprofit
                - `Oil Energy Utilities Waste`: one of `"oil_energy_utilities_waste"` — Industry: Oil, Energy, Utilities & Waste
                - `Organizations Local Business`: one of `"organizations_local_business"` — Industry: Organizations & Local Business
                - `Outsourcing Offshoring`: one of `"outsourcing_offshoring"` — Industry: Outsourcing & Offshoring
                - `Pharmaceuticals Biotechnology Alternative Medicine`: one of `"pharmaceuticals_biotechnology_alternative_medicine"` — Industry: Pharmaceuticals, Biotechnology & Alternative Medicine
                - `Photographic Optical Equipment`: one of `"photographic_optical_equipment"` — Industry: Photographic & Optical Equipment
                - `Political Organization`: one of `"political_organization"` — Industry: Political Organization
                - `Print Digital Media`: one of `"print_digital_media"` — Industry: Print & Digital Media
                - `Professional Training Coaching`: one of `"professional_training_coaching"` — Industry: Professional Training & Coaching
                - `Real Estate`: one of `"real_estate"` — Industry: Real Estate
                - `Religious Institutions`: one of `"religious_institutions"` — Industry: Religious Institutions
                - `Renewables Environment`: one of `"renewables_environment"` — Industry: Renewables & Environment
                - `Research Think Tanks`: one of `"research_think_tanks"` — Industry: Research & Think Tanks
                - `Restaurants`: one of `"restaurants"` — Industry: Restaurants
                - `Retail`: one of `"retail"` — Industry: Retail
                - `Security Services Investigations`: one of `"security_services_investigations"` — Industry: Security Services & Investigations
                - `Social Impact And Community Services`: one of `"social_impact_and_community_services"` — Industry: Social Impact & Community Services
                - `Sporting Goods`: one of `"sporting_goods"` — Industry: Sporting Goods
                - `Supermarkets Groceries`: one of `"supermarkets_groceries"` — Industry: Supermarkets & Groceries
                - `Telecommunications Service Providers And Carriers`: one of `"telecommunications_service_providers_and_carriers"` — Industry: Telecommunications Service Providers & Carriers
                - `Transportation Shipping Packaging Delivery`: one of `"transportation_shipping_packaging_delivery"` — Industry: Transportation, Shipping, Packaging & Delivery
                - `Travel Lodging Hospitality`: one of `"travel_lodging_hospitality"` — Industry: Travel, Lodging & Hospitality
                - `Wholesale`: one of `"wholesale"` — Industry: Wholesale
            - `industry_percentile` (`reporting-reports-get.response.200.result.report.1.value.output.industry_percentile`; number, required, nullable) — Percentile ranking of this account's security posture within their industry (0-100). Null when industry is unknown/unsupported or benchmarks are unavailable.
              - example: `75.5`
            - `time_range` (`reporting-reports-get.response.200.result.report.1.value.output.time_range`; object, required) — Time range specification for reports and queries. Used to define the period of data to include in analysis.
              - `end_time` (`reporting-reports-get.response.200.result.report.1.value.output.time_range.end_time`; string, required, nullable) — End timestamp for the time range (exclusive). Must be after start_time. Accepts ISO 8601 date strings or Date objects.
                - format: `date-time` · example: `"2024-01-08T00:00:00Z"`
              - `start_time` (`reporting-reports-get.response.200.result.report.1.value.output.time_range.start_time`; string, required, nullable) — Start timestamp for the time range (inclusive). Accepts ISO 8601 date strings or Date objects.
                - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
            - `top_countries_by_mitigated_requests` (`reporting-reports-get.response.200.result.report.1.value.output.top_countries_by_mitigated_requests`; array of object, required) — Countries that generated the most mitigated (blocked/challenged) requests
              - `count` (`reporting-reports-get.response.200.result.report.1.value.output.top_countries_by_mitigated_requests.count`; integer, required) — Number of requests from this country.
                - minimum: `0` · example: `8934`
              - `country_alpha2` (`reporting-reports-get.response.200.result.report.1.value.output.top_countries_by_mitigated_requests.country_alpha2`; string, required) — The ISO 3166-1 alpha-2 country code.
                - maxLength: `2` · minLength: `2` · example: `"US"`
            - `top_countries_by_served_requests` (`reporting-reports-get.response.200.result.report.1.value.output.top_countries_by_served_requests`; array of object, required) — Countries that generated the most legitimate (served) requests
              - `count` (`reporting-reports-get.response.200.result.report.1.value.output.top_countries_by_served_requests.count`; integer, required) — Number of requests from this country.
                - minimum: `0` · example: `8934`
              - `country_alpha2` (`reporting-reports-get.response.200.result.report.1.value.output.top_countries_by_served_requests.country_alpha2`; string, required) — The ISO 3166-1 alpha-2 country code.
                - maxLength: `2` · minLength: `2` · example: `"US"`
            - `top_hostnames_by_mitigated_requests` (`reporting-reports-get.response.200.result.report.1.value.output.top_hostnames_by_mitigated_requests`; array of object, required) — Hostnames with the highest number of mitigated (blocked/challenged) requests
              - `count` (`reporting-reports-get.response.200.result.report.1.value.output.top_hostnames_by_mitigated_requests.count`; integer, required) — Number of requests for this hostname.
                - minimum: `0` · example: `15420`
              - `hostname` (`reporting-reports-get.response.200.result.report.1.value.output.top_hostnames_by_mitigated_requests.hostname`; string, required) — The hostname that received requests.
                - example: `"api.example.com"`
            - `top_rules_by_mitigated_requests` (`reporting-reports-get.response.200.result.report.1.value.output.top_rules_by_mitigated_requests`; array of object, required) — Firewall rules that blocked or challenged the most requests
              - `count` (`reporting-reports-get.response.200.result.report.1.value.output.top_rules_by_mitigated_requests.count`; integer, required) — Number of requests that triggered this firewall rule
                - minimum: `0` · example: `234`
              - `description` (`reporting-reports-get.response.200.result.report.1.value.output.top_rules_by_mitigated_requests.description`; string, required) — Human readable description of what this rule does
                - example: `"Block known malicious IPs"`
              - `kind` (`reporting-reports-get.response.200.result.report.1.value.output.top_rules_by_mitigated_requests.kind`; any of, required) — The kind of the firewall rule.
                - example: `"custom"`
                - any of the following:
                  - `Unknown`: one of `"unknown"` — The rule kind is unknown.
                  - `Custom`: one of `"custom"` — A custom rule created by the user.
                  - `Managed`: one of `"managed"` — A pre-defined rule managed by the system.
              - `rule_id` (`reporting-reports-get.response.200.result.report.1.value.output.top_rules_by_mitigated_requests.rule_id`; string, required) — Unique identifier of the firewall rule
                - example: `"6183d67b5b5b4a07b87e7c7a"`
              - `ruleset_id` (`reporting-reports-get.response.200.result.report.1.value.output.top_rules_by_mitigated_requests.ruleset_id`; string, required) — Unique identifier of the ruleset containing this rule
                - example: `"efb7b8c949ac4650a09736fc"`
              - `source` (`reporting-reports-get.response.200.result.report.1.value.output.top_rules_by_mitigated_requests.source`; any of, required) — The source that triggered the firewall event.
                - example: `"waf"`
                - any of the following:
                  - `Unknown`: one of `"unknown"` — Firewall Source: Unknown
                  - `Asn`: one of `"asn"` — Firewall Source: ASN
                  - `Country`: one of `"country"` — Firewall Source: Country
                  - `Ip`: one of `"ip"` — Firewall Source: IP
                  - `Ip Range`: one of `"ip_range"` — Firewall Source: IP Range
                  - `Security Level`: one of `"security_level"` — Firewall Source: Security Level
                  - `Zone Lockdown`: one of `"zone_lockdown"` — Firewall Source: Zone Lockdown
                  - `Waf`: one of `"waf"` — Firewall Source: WAF
                  - `Firewall Rules`: one of `"firewall_rules"` — Firewall Source: Firewall Rules
                  - `Ua Block`: one of `"ua_block"` — Firewall Source: UA Block
                  - `Rate Limit`: one of `"rate_limit"` — Firewall Source: Rate Limit
                  - `Bic`: one of `"bic"` — Firewall Source: BIC
                  - `Hot`: one of `"hot"` — Firewall Source: HOT
                  - `L7 Ddos`: one of `"l7_ddos"` — Firewall Source: L7 DDOS
                  - `Validation`: one of `"validation"` — Firewall Source: Validation
                  - `Bot Fight`: one of `"bot_fight"` — Firewall Source: Bot Fight
                  - `Api Shield`: one of `"api_shield"` — Firewall Source: API Shield
                  - `Bot Management`: one of `"bot_management"` — Firewall Source: Bot Management
                  - `Dlp`: one of `"dlp"` — Firewall Source: DLP
                  - `Firewall Managed`: one of `"firewall_managed"` — Firewall Source: Firewall Managed
                  - `Firewall Custom`: one of `"firewall_custom"` — Firewall Source: Firewall Custom
                  - `Api Shield Schema Validation`: one of `"api_shield_schema_validation"` — Firewall Source: API Shield Schema Validation
                  - `Api Shield Token Validation`: one of `"api_shield_token_validation"` — Firewall Source: API Shield Token Validation
                  - `Api Shield Sequence Mitigation`: one of `"api_shield_sequence_mitigation"` — Firewall Source: API Shield Sequence Mitigation
            - `total_requests` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests`; object, required) — Summary statistics for request counts with optional period-over-period comparison
              - `count` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests.count`; integer, required) — Total count of requests.
                - minimum: `0` · example: `1250000`
              - `percent_change` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests.percent_change`; number, optional) — Percentage change from the previous period (positive = increase, negative = decrease).
                - example: `15.3`
            - `total_requests_mitigated` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests_mitigated`; object, required) — Summary statistics for request counts with optional period-over-period comparison
              - `count` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests_mitigated.count`; integer, required) — Total count of requests.
                - minimum: `0` · example: `1250000`
              - `percent_change` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests_mitigated.percent_change`; number, optional) — Percentage change from the previous period (positive = increase, negative = decrease).
                - example: `15.3`
            - `total_requests_served` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests_served`; object, required) — Summary statistics for request counts with optional period-over-period comparison
              - `count` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests_served.count`; integer, required) — Total count of requests.
                - minimum: `0` · example: `1250000`
              - `percent_change` (`reporting-reports-get.response.200.result.report.1.value.output.total_requests_served.percent_change`; number, optional) — Percentage change from the previous period (positive = increase, negative = decrease).
                - example: `15.3`
            - `total_zones` (`reporting-reports-get.response.200.result.report.1.value.output.total_zones`; integer, required) — Total number of zones (domains) in this account
              - minimum: `0` · example: `25`
            - `total_zones_analyzed` (`reporting-reports-get.response.200.result.report.1.value.output.total_zones_analyzed`; integer, required) — Number of zones that were included in this security analysis
              - minimum: `0` · example: `23`
  - `report_id` (`reporting-reports-get.response.200.result.report_id`; string, required) — Unique identifier for this specific report instance
    - format: `uuid` · example: `"b2c3d4e5-f6g7-8901-bcde-f23456789012"`
  - `report_status` (`reporting-reports-get.response.200.result.report_status`; any of, required) — The generation status of the report.
    - example: `"scheduled"`
    - any of the following:
      - `Unspecified`: one of `"unspecified"` — The report status is unspecified.
      - `Scheduled`: one of `"scheduled"` — The report is scheduled for generation.
      - `Generating`: one of `"generating"` — The report is currently being generated.
      - `Finished`: one of `"finished"` — The report has finished generating.
      - `Cancelled`: one of `"cancelled"` — The report was cancelled and will not be generated.
  - `scheduled_for` (`reporting-reports-get.response.200.result.scheduled_for`; string, required, nullable) — When this report should actually run (execution timestamp)
    - format: `date-time` · example: `"2024-01-15T09:00:00Z"`
  - `scheduled_on` (`reporting-reports-get.response.200.result.scheduled_on`; string, required, nullable) — When this report was scheduled (creation timestamp)
    - format: `date-time` · example: `"2024-01-15T08:30:00Z"`
  - `generated_on` (`reporting-reports-get.response.200.result.generated_on`; string, optional, nullable) — When this report was actually completed (only present when report is finished)
    - example: `"2024-01-15T09:05:23Z"`
  - `reason` (`reporting-reports-get.response.200.result.reason`; any of, optional) — Optional reason enum providing additional context about the report status (e.g., cancellation reason, error details)
    - example: `"invalid_entitlements"`
    - any of the following:
      - `Unspecified`: one of `"unspecified"` — No specific reason provided.
      - `Invalid Entitlements`: one of `"invalid_entitlements"` — Report cancelled due to invalid or missing entitlements (e.g., no zones analyzed).
      - `Policy Disabled`: one of `"policy_disabled"` — Report cancelled because the policy was disabled.
  - `report_settings` (`reporting-reports-get.response.200.result.report_settings`; one of, optional) — Configuration settings used to generate this report, including report type and parameters (may be missing for older reports)
    - one of the following:
      - `Application Security Report V1 Settings`
        - `type` (`reporting-reports-get.response.200.result.report_settings.1.type`; string, required)
          - one of `"application_security_report_v1"`
        - `value` (`reporting-reports-get.response.200.result.report_settings.1.value`; object, required)
          - `time_range` (`reporting-reports-get.response.200.result.report_settings.1.value.time_range`; object, required) — Time range that the report covers
            - `end_time` (`reporting-reports-get.response.200.result.report_settings.1.value.time_range.end_time`; string, required, nullable) — End timestamp for the time range (exclusive). Must be after start_time. Accepts ISO 8601 date strings or Date objects.
              - format: `date-time` · example: `"2024-01-08T00:00:00Z"`
            - `start_time` (`reporting-reports-get.response.200.result.report_settings.1.value.time_range.start_time`; string, required, nullable) — Start timestamp for the time range (inclusive). Accepts ISO 8601 date strings or Date objects.
              - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
    - discriminator: `type`
- `success` (`reporting-reports-get.response.200.success`; boolean, required)
  - one of `true`
- `errors` (`reporting-reports-get.response.200.errors`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-reports-get.response.200.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-get.response.200.errors.message`; string, required)
    - example: `"Authentication error"`
- `messages` (`reporting-reports-get.response.200.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-reports-get.response.200.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-get.response.200.messages.message`; string, required)
    - example: `"This is an example message"`

### 404

Report not found

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Authentication error"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`reporting-reports-get.response.404.errors`; array of object, required)
  - `code` (`reporting-reports-get.response.404.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-get.response.404.errors.message`; string, required)
    - example: `"Authentication error"`
- `result` (`reporting-reports-get.response.404.result`; object, required, nullable)
- `success` (`reporting-reports-get.response.404.success`; boolean, required)
  - one of `false`
- `messages` (`reporting-reports-get.response.404.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-reports-get.response.404.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-get.response.404.messages.message`; string, required)
    - example: `"This is an example message"`


Source: https://docs.cf-api-docs.workers.dev/api/reporting/reports/methods/get/index.md
