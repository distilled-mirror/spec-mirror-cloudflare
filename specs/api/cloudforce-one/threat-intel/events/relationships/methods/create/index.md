---
title: "Create event relationships"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create event relationships

Path: API Reference › Cloudforce One › Threat Intel › Events › Relationships

`POST /accounts/{account_id}/cloudforce-one/events/relationships/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/relationships/create`

Creates directed relationships of type `relationshipType` from a parent event to one or more child events in the same dataset.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_CreateEventRelationship.path.account_id`; string, required) — Account ID.

## Request body

- `childIds` (`post_CreateEventRelationship.childIds`; array of string, required) — Array of UUIDs for child events. Single child = 1:1 relationship, multiple = 1:many relationships
  - format: `uuid`
- `datasetId` (`post_CreateEventRelationship.datasetId`; string, required) — Dataset identifier where the events are stored
- `parentId` (`post_CreateEventRelationship.parentId`; string, required) — UUID of the parent event that will be the source of the relationship
  - format: `uuid`
- `relationshipType` (`post_CreateEventRelationship.relationshipType`; string, required) — Type of relationship to create between parent and child events
  - one of `"related_to"`, `"caused_by"`, `"attributed_to"`

## Example request

```json
{
  "childIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "datasetId": "string",
  "parentId": "70850378-7d3c-4f45-91b7-942d4dfbbd43",
  "relationshipType": "related_to"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events relationships create \
    --child-ids <child-ids> \
    --dataset-id <dataset-id> \
    --parent-id <parent-id> \
    --relationship-type <relationship-type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/relationships/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"childIds":["<value>"],"datasetId":"<datasetId>","parentId":"<parentId>","relationshipType":"related_to"}'
```

## Responses

### 200

Relationship created successfully

#### Example

```json
{
  "childIds": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "errors": [
    {
      "childId": "da54978f-5a21-4efd-948e-3959f61b037a",
      "error": "string",
      "errorType": "string"
    }
  ],
  "message": "string",
  "relationships": [
    {
      "childDatasetId": "string",
      "childId": "da54978f-5a21-4efd-948e-3959f61b037a",
      "parentDatasetId": "string",
      "parentId": "70850378-7d3c-4f45-91b7-942d4dfbbd43",
      "relationshipType": "related_to"
    }
  ],
  "relationshipsCreated": 0,
  "success": true
}
```

- `message` (`post_CreateEventRelationship.response.200.message`; string, required) — Human-readable message describing the operation result
- `relationships` (`post_CreateEventRelationship.response.200.relationships`; array of object, required) — Array of successfully created relationship objects
  - `childDatasetId` (`post_CreateEventRelationship.response.200.relationships.childDatasetId`; string, required) — Dataset ID where the child event resides
  - `childId` (`post_CreateEventRelationship.response.200.relationships.childId`; string, required) — UUID of the child event in the relationship
    - format: `uuid`
  - `parentDatasetId` (`post_CreateEventRelationship.response.200.relationships.parentDatasetId`; string, required) — Dataset ID where the parent event resides
  - `parentId` (`post_CreateEventRelationship.response.200.relationships.parentId`; string, required) — UUID of the parent event in the relationship
    - format: `uuid`
  - `relationshipType` (`post_CreateEventRelationship.response.200.relationships.relationshipType`; string, required) — Type of relationship between the events
    - one of `"related_to"`, `"caused_by"`, `"attributed_to"`
- `success` (`post_CreateEventRelationship.response.200.success`; boolean, required) — Whether the relationship creation operation completed successfully
- `childIds` (`post_CreateEventRelationship.response.200.childIds`; array of string, optional) — Array of child event UUIDs that were processed
  - format: `uuid`
- `errors` (`post_CreateEventRelationship.response.200.errors`; array of object, optional) — Array of errors for relationships that failed to be created (only present if some relationships failed)
  - `childId` (`post_CreateEventRelationship.response.200.errors.childId`; string, required) — UUID of the child event that failed to create a relationship
    - format: `uuid`
  - `error` (`post_CreateEventRelationship.response.200.errors.error`; string, required) — Error message describing why the relationship creation failed
  - `errorType` (`post_CreateEventRelationship.response.200.errors.errorType`; string, optional) — Type/category of the error that occurred
- `relationshipsCreated` (`post_CreateEventRelationship.response.200.relationshipsCreated`; number, optional) — Number of relationships that were successfully created

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`post_CreateEventRelationship.response.400.errors`; array of object, required)
  - `message` (`post_CreateEventRelationship.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_CreateEventRelationship.response.400.result`; object, required)
- `success` (`post_CreateEventRelationship.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/relationships/methods/create/index.md
