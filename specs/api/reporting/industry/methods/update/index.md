---
title: "Update an account industry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an account industry

Path: API Reference › Reporting › Industry

`PATCH /accounts/{account_id}/reporting/industry`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/reporting/industry`

Updates the industry classification for an account.

Accepted token permissions (at least one required): `#reports:edit`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`reporting-industry-update.path.account_id`; string, required) — Cloudflare public account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `industry` (`reporting-industry-update.industry`; any of, required) — The industry of the account
  - example: `"internet"`
  - any of the following:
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

## Example request

```json
{
  "industry": "internet"
}
```

## Code samples

### cf CLI

```cf
cf reporting industry update \
    --industry <industry>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/reporting/industry \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"industry":"internet"}'
```

## Responses

### 200

Account industry set successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "industry": "internet",
    "unlock_time": "2026-01-01T00:00:00Z",
    "valid_from": "2024-01-01T00:00:00Z",
    "version": 1
  },
  "success": true
}
```

- `result` (`reporting-industry-update.response.200.result`; object, required, nullable)
  - `industry` (`reporting-industry-update.response.200.result.industry`; any of, required) — Industry string value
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
  - `unlock_time` (`reporting-industry-update.response.200.result.unlock_time`; string, required, nullable) — Time when the industry can be updated again
    - example: `"2026-01-01T00:00:00Z"`
  - `valid_from` (`reporting-industry-update.response.200.result.valid_from`; string, required, nullable) — Start date for this industry association
    - example: `"2024-01-01T00:00:00Z"`
  - `version` (`reporting-industry-update.response.200.result.version`; integer, required) — Version number for this association
    - minimum: `0` · example: `1`
- `success` (`reporting-industry-update.response.200.success`; boolean, required)
  - one of `true`
- `errors` (`reporting-industry-update.response.200.errors`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-industry-update.response.200.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.200.errors.message`; string, required)
    - example: `"Authentication error"`
- `messages` (`reporting-industry-update.response.200.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-industry-update.response.200.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.200.messages.message`; string, required)
    - example: `"This is an example message"`

### 400

Invalid request body or industry already set to this value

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

- `errors` (`reporting-industry-update.response.400.errors`; array of object, required)
  - `code` (`reporting-industry-update.response.400.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.400.errors.message`; string, required)
    - example: `"Authentication error"`
- `result` (`reporting-industry-update.response.400.result`; object, required, nullable)
- `success` (`reporting-industry-update.response.400.success`; boolean, required)
  - one of `false`
- `messages` (`reporting-industry-update.response.400.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-industry-update.response.400.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.400.messages.message`; string, required)
    - example: `"This is an example message"`

### 423

Industry is locked and cannot be updated until unlock_time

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

- `errors` (`reporting-industry-update.response.423.errors`; array of object, required)
  - `code` (`reporting-industry-update.response.423.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.423.errors.message`; string, required)
    - example: `"Authentication error"`
- `result` (`reporting-industry-update.response.423.result`; object, required, nullable)
- `success` (`reporting-industry-update.response.423.success`; boolean, required)
  - one of `false`
- `messages` (`reporting-industry-update.response.423.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-industry-update.response.423.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.423.messages.message`; string, required)
    - example: `"This is an example message"`

### 500

Internal server error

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

- `errors` (`reporting-industry-update.response.500.errors`; array of object, required)
  - `code` (`reporting-industry-update.response.500.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.500.errors.message`; string, required)
    - example: `"Authentication error"`
- `result` (`reporting-industry-update.response.500.result`; object, required, nullable)
- `success` (`reporting-industry-update.response.500.success`; boolean, required)
  - one of `false`
- `messages` (`reporting-industry-update.response.500.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-industry-update.response.500.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-industry-update.response.500.messages.message`; string, required)
    - example: `"This is an example message"`


Source: https://docs.cf-api-docs.workers.dev/api/reporting/industry/methods/update/index.md
