---
title: "Create a new rego metadata document"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new rego metadata document

Path: API Reference › Zero Trust › CWS › Rego Metadata

`POST /accounts/{account_id}/cws/rego-metadata`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cws/rego-metadata`

Creates a JSON document that Rego can access through its import path.

Accepted token permissions (at least one required): `Cloud Workload Security Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cws-create-rego-metadata.path.account_id`; string, required) — Cloudflare account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Request body

_Required._

- `data` (`cws-create-rego-metadata.data`; any of, required) — Arbitrary non-null JSON payload with at most 100 nesting levels. Nested null values are supported. PostgreSQL-normalized JSON must not exceed 65536 bytes; exponent-form numbers count at expanded decimal size.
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
- `import_path` (`cws-create-rego-metadata.import_path`; string, required) — Unique Rego import path in the form metadata.<segment>, with one alphanumeric or underscore segment. Reference it as data.<import_path>.
  - maxLength: `255` · minLength: `1` · pattern: `^metadata\.[A-Za-z0-9_]+$`
- `name` (`cws-create-rego-metadata.name`; string, required) — Name of the rego metadata document (unique per account)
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
cf zero-trust cws rego-metadata create \
    --import-path <import-path> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cws/rego-metadata \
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

const regoMetadata = await client.zeroTrust.cws.regoMetadata.create({
  account_id: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
  data: {},
  import_path: 'x',
  name: 'x',
});

console.log(regoMetadata.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rego_metadata = client.zero_trust.cws.rego_metadata.create(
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
  regoMetadata, err := client.ZeroTrust.CWS.RegoMetadata.New(context.TODO(), zero_trust.CWSRegoMetadataNewParams{
    AccountID: cloudflare.F("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"),
    Data: cloudflare.F[any](map[string]interface{}{
    }),
    ImportPath: cloudflare.F("x"),
    Name: cloudflare.F("x"),
  })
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

### 201

Created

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

- `errors` (`cws-create-rego-metadata.response.201.errors`; array of object, required, nullable)
  - `code` (`cws-create-rego-metadata.response.201.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-metadata.response.201.errors.message`; string, required)
  - `details` (`cws-create-rego-metadata.response.201.errors.details`; object, optional)
    - `references` (`cws-create-rego-metadata.response.201.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-metadata.response.201.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-metadata.response.201.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-metadata.response.201.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-metadata.response.201.errors.source`; object, optional)
    - `pointer` (`cws-create-rego-metadata.response.201.errors.source.pointer`; string, required)
- `messages` (`cws-create-rego-metadata.response.201.messages`; array of object, required, nullable)
  - `code` (`cws-create-rego-metadata.response.201.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-metadata.response.201.messages.message`; string, required)
  - `details` (`cws-create-rego-metadata.response.201.messages.details`; object, optional)
    - `references` (`cws-create-rego-metadata.response.201.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-metadata.response.201.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-metadata.response.201.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-metadata.response.201.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-metadata.response.201.messages.source`; object, optional)
    - `pointer` (`cws-create-rego-metadata.response.201.messages.source.pointer`; string, required)
- `result` (`cws-create-rego-metadata.response.201.result`; object, required)
  - `created_at` (`cws-create-rego-metadata.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `data` (`cws-create-rego-metadata.response.201.result.data`; any of, required) — Arbitrary non-null JSON document with at most 100 nesting levels. Nested null values are supported. PostgreSQL-normalized JSON must not exceed 65536 bytes; exponent-form numbers count at expanded decimal size.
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
  - `id` (`cws-create-rego-metadata.response.201.result.id`; string, required) — Server-assigned UUID
    - format: `uuid`
  - `import_path` (`cws-create-rego-metadata.response.201.result.import_path`; string, required) — Unique Rego import path in the form metadata.<segment>, with one alphanumeric or underscore segment. Reference it as data.<import_path>.
    - maxLength: `255` · minLength: `1` · pattern: `^metadata\.[A-Za-z0-9_]+$`
  - `name` (`cws-create-rego-metadata.response.201.result.name`; string, required) — Human-readable name; unique per account
    - maxLength: `100` · minLength: `1`
  - `updated_at` (`cws-create-rego-metadata.response.201.result.updated_at`; string, required)
    - format: `date-time`
- `success` (`cws-create-rego-metadata.response.201.success`; boolean, required)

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

- `errors` (`cws-create-rego-metadata.response.4XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-rego-metadata.response.4XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-metadata.response.4XX.errors.message`; string, required)
  - `details` (`cws-create-rego-metadata.response.4XX.errors.details`; object, optional)
    - `references` (`cws-create-rego-metadata.response.4XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-metadata.response.4XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-metadata.response.4XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-metadata.response.4XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-metadata.response.4XX.errors.source`; object, optional)
    - `pointer` (`cws-create-rego-metadata.response.4XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-rego-metadata.response.4XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-rego-metadata.response.4XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-metadata.response.4XX.messages.message`; string, required)
  - `details` (`cws-create-rego-metadata.response.4XX.messages.details`; object, optional)
    - `references` (`cws-create-rego-metadata.response.4XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-metadata.response.4XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-metadata.response.4XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-metadata.response.4XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-metadata.response.4XX.messages.source`; object, optional)
    - `pointer` (`cws-create-rego-metadata.response.4XX.messages.source.pointer`; string, required)
- `result` (`cws-create-rego-metadata.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-rego-metadata.response.4XX.success`; boolean, required)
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

- `errors` (`cws-create-rego-metadata.response.5XX.errors`; array of object, required, nullable)
  - `code` (`cws-create-rego-metadata.response.5XX.errors.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-metadata.response.5XX.errors.message`; string, required)
  - `details` (`cws-create-rego-metadata.response.5XX.errors.details`; object, optional)
    - `references` (`cws-create-rego-metadata.response.5XX.errors.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-metadata.response.5XX.errors.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-metadata.response.5XX.errors.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-metadata.response.5XX.errors.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-metadata.response.5XX.errors.source`; object, optional)
    - `pointer` (`cws-create-rego-metadata.response.5XX.errors.source.pointer`; string, required)
- `messages` (`cws-create-rego-metadata.response.5XX.messages`; array of object, required, nullable)
  - `code` (`cws-create-rego-metadata.response.5XX.messages.code`; integer, required)
    - format: `int64`
  - `message` (`cws-create-rego-metadata.response.5XX.messages.message`; string, required)
  - `details` (`cws-create-rego-metadata.response.5XX.messages.details`; object, optional)
    - `references` (`cws-create-rego-metadata.response.5XX.messages.details.references`; array of object, optional, nullable)
      - `id` (`cws-create-rego-metadata.response.5XX.messages.details.references.id`; string, required)
        - format: `uuid`
      - `name` (`cws-create-rego-metadata.response.5XX.messages.details.references.name`; string, required)
      - `resource_type` (`cws-create-rego-metadata.response.5XX.messages.details.references.resource_type`; string, required)
        - one of `"deployment"`, `"policy_set"`, `"policy"`, `"rego_module"`
  - `source` (`cws-create-rego-metadata.response.5XX.messages.source`; object, optional)
    - `pointer` (`cws-create-rego-metadata.response.5XX.messages.source.pointer`; string, required)
- `result` (`cws-create-rego-metadata.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cws-create-rego-metadata.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/cws/rego-metadata/methods/create/index.md
