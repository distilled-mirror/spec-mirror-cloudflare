---
title: "Update a rego metadata document"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a rego metadata document

Path: API Reference › Zero Trust › CWS › Rego Metadata

`PUT /accounts/{account_id}/cws/rego-metadata/{rego_metadata_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/rego-metadata/{rego_metadata_id}`

Replaces the metadata document's name, import path, and JSON data.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-update-rego-metadata.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `rego_metadata_id` (`cws-update-rego-metadata.path.rego_metadata_id`; string, required) — ID of the rego metadata document to update
  - format: `uuid`

## Request body

_Required._

- `data` (`cws-update-rego-metadata.data`; any of, required) — Arbitrary non-null JSON payload with at most 100 nesting levels. Nested null values are supported. PostgreSQL-normalized JSON must not exceed 65536 bytes; exponent-form numbers count at expanded decimal size.
  - any of the following:
    - `map<unknown>`
    - `array<unknown>`
      - any of the following:
        - `map<unknown>`
        - `array<unknown>`
          - any of the following:
            - `map<unknown>`
            - `array<unknown>`
            - `string`
            - `number`
            - `boolean`
        - `string`
        - `number`
        - `boolean`
    - `string`
    - `number`
    - `boolean`
- `import_path` (`cws-update-rego-metadata.import_path`; string, required) — Unique Rego import path in the form metadata.<segment>, with one alphanumeric or underscore segment. Reference it as data.<import_path>.
  - maxLength: `255` · minLength: `1` · pattern: `^metadata\.[A-Za-z0-9_]+$`
- `name` (`cws-update-rego-metadata.name`; string, required) — Name of the rego metadata document (unique per account)
  - maxLength: `100` · minLength: `1`

## Example request

```json
{
  "data": {
    "property1": {
      "property1": {
        "property1": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        },
        "property2": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        }
      },
      "property2": {
        "property1": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        },
        "property2": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        }
      }
    },
    "property2": {
      "property1": {
        "property1": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        },
        "property2": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        }
      },
      "property2": {
        "property1": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        },
        "property2": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        }
      }
    }
  },
  "import_path": "string",
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust cws rego-metadata update <rego-metadata-id> \
    --import-path <import-path> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/rego-metadata/$REGO_METADATA_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"data":{},"import_path":"<import_path>","name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const regoMetadata = await client.zeroTrust.cws.regoMetadata.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    data: {},
    import_path: 'x',
    name: 'x',
  },
);

console.log(regoMetadata.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rego_metadata = client.zero_trust.cws.rego_metadata.update(
    rego_metadata_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    data={},
    import_path="x",
    name="x",
)
print(rego_metadata.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  regoMetadata, err := client.ZeroTrust.CWS.RegoMetadata.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CWSRegoMetadataUpdateParams{
      AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
      Data: cloudflare.F[any](map[string]interface{}{
      }),
      ImportPath: cloudflare.F("x"),
      Name: cloudflare.F("x"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", regoMetadata.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_cws_rego_metadata" "example_zero_trust_cws_rego_metadata" {
  account_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  data = {

  }
  import_path = "x"
  name = "x"
}

# Import an existing cloudflare_zero_trust_cws_rego_metadata:
# terraform import cloudflare_zero_trust_cws_rego_metadata.example '<account_id>/<rego_metadata_id>'
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "data": {
      "property1": {
        "property1": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        },
        "property2": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        }
      },
      "property2": {
        "property1": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        },
        "property2": {
          "property1": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          },
          "property2": {
            "property1": {
              "property1": {},
              "property2": {}
            },
            "property2": {
              "property1": {},
              "property2": {}
            }
          }
        }
      }
    },
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "import_path": "string",
    "name": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`cws-update-rego-metadata.response.200.errors`; array of object, required, nullable)
  - `code` (`cws-update-rego-metadata.response.200.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-rego-metadata.response.200.errors.message`; string, required)
  - `details` (`cws-update-rego-metadata.response.200.errors.details`; object, optional)
    - `references` (`cws-update-rego-metadata.response.200.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-rego-metadata.response.200.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-rego-metadata.response.200.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-rego-metadata.response.200.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-rego-metadata.response.200.errors.source`; object, optional)
    - `pointer` (`cws-update-rego-metadata.response.200.errors.source.pointer`; string, required)
- `messages` (`cws-update-rego-metadata.response.200.messages`; array of object, required, nullable)
  - `code` (`cws-update-rego-metadata.response.200.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-rego-metadata.response.200.messages.message`; string, required)
  - `details` (`cws-update-rego-metadata.response.200.messages.details`; object, optional)
    - `references` (`cws-update-rego-metadata.response.200.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-rego-metadata.response.200.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-rego-metadata.response.200.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-rego-metadata.response.200.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-rego-metadata.response.200.messages.source`; object, optional)
    - `pointer` (`cws-update-rego-metadata.response.200.messages.source.pointer`; string, required)
- `result` (`cws-update-rego-metadata.response.200.result`; object, required)
  - `created_at` (`cws-update-rego-metadata.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `data` (`cws-update-rego-metadata.response.200.result.data`; any of, required) — Arbitrary non-null JSON document with at most 100 nesting levels. Nested null values are supported. PostgreSQL-normalized JSON must not exceed 65536 bytes; exponent-form numbers count at expanded decimal size.
    - any of the following:
      - `map<unknown>`
      - `array<unknown>`
        - any of the following:
          - `map<unknown>`
          - `array<unknown>`
            - any of the following:
              - `map<unknown>`
              - `array<unknown>`
              - `string`
              - `number`
              - `boolean`
          - `string`
          - `number`
          - `boolean`
      - `string`
      - `number`
      - `boolean`
  - `id` (`cws-update-rego-metadata.response.200.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `import_path` (`cws-update-rego-metadata.response.200.result.import_path`; string, required) — Unique Rego import path in the form metadata.<segment>, with one alphanumeric or underscore segment. Reference it as data.<import_path>.
    - maxLength: `255` · minLength: `1` · pattern: `^metadata\.[A-Za-z0-9_]+$`
  - `name` (`cws-update-rego-metadata.response.200.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `updated_at` (`cws-update-rego-metadata.response.200.result.updated_at`; string, required)
    - format: `date-time`
- `success` (`cws-update-rego-metadata.response.200.success`; boolean, required)

### 4XX

Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`cws-update-rego-metadata.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-update-rego-metadata.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-rego-metadata.response.4XX.errors.message`; string, required)
  - `details` (`cws-update-rego-metadata.response.4XX.errors.details`; object, optional)
    - `references` (`cws-update-rego-metadata.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-rego-metadata.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-rego-metadata.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-rego-metadata.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-rego-metadata.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-update-rego-metadata.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-update-rego-metadata.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-update-rego-metadata.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-rego-metadata.response.4XX.messages.message`; string, required)
  - `details` (`cws-update-rego-metadata.response.4XX.messages.details`; object, optional)
    - `references` (`cws-update-rego-metadata.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-rego-metadata.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-rego-metadata.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-rego-metadata.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-rego-metadata.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-update-rego-metadata.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-update-rego-metadata.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-update-rego-metadata.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "details": {
        "references": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string",
            "resource_type": "deployment"
          }
        ]
      },
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`cws-update-rego-metadata.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-update-rego-metadata.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-rego-metadata.response.5XX.errors.message`; string, required)
  - `details` (`cws-update-rego-metadata.response.5XX.errors.details`; object, optional)
    - `references` (`cws-update-rego-metadata.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-rego-metadata.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-rego-metadata.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-update-rego-metadata.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-rego-metadata.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-update-rego-metadata.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-update-rego-metadata.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-update-rego-metadata.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-update-rego-metadata.response.5XX.messages.message`; string, required)
  - `details` (`cws-update-rego-metadata.response.5XX.messages.details`; object, optional)
    - `references` (`cws-update-rego-metadata.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-update-rego-metadata.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-update-rego-metadata.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-update-rego-metadata.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-update-rego-metadata.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-update-rego-metadata.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-update-rego-metadata.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-update-rego-metadata.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/rego-metadata/methods/update/index.md
