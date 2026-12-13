---
title: "Get URL scan"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get URL scan

Path: API Reference › URL Scanner › Scans

`GET /accounts/{account_id}/urlscanner/v2/result/{scan_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/urlscanner/v2/result/{scan_id}`

Get URL scan by uuid

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `URL Scanner Write`, `URL Scanner Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `scan_id` (`urlscanner-get-scan-v2.path.scan_id`; string, required) — Scan UUID.
  - format: `uuid`
- `account_id` (`urlscanner-get-scan-v2.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf url-scanner scans get <scan-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/urlscanner/v2/result/$SCAN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const scan = await client.urlScanner.scans.get('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});

console.log(scan.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
scan = client.url_scanner.scans.get(
    scan_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(scan.data)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/url_scanner"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  scan, err := client.URLScanner.Scans.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    url_scanner.ScanGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", scan.Data)
}

```

## Responses

### 200

Scan has finished. It may or may not have been successful.

#### Example

```json
{
  "data": {
    "console": [
      {
        "message": {
          "level": "string",
          "source": "string",
          "text": "string",
          "url": "string"
        }
      }
    ],
    "cookies": [
      {
        "domain": "string",
        "expires": 0,
        "httpOnly": true,
        "name": "string",
        "path": "string",
        "priority": "string",
        "sameParty": true,
        "secure": true,
        "session": true,
        "size": 0,
        "sourcePort": 0,
        "sourceScheme": "string",
        "value": "string"
      }
    ],
    "globals": [
      {
        "prop": "string",
        "type": "string"
      }
    ],
    "links": [
      {
        "href": "string",
        "text": "string"
      }
    ],
    "performance": [
      {
        "duration": 0,
        "entryType": "string",
        "name": "string",
        "startTime": 0
      }
    ],
    "requests": [
      {
        "request": {
          "documentURL": "string",
          "frameId": "string",
          "hasUserGesture": true,
          "initiator": {
            "host": "string",
            "type": "string",
            "url": "string"
          },
          "loaderId": "string",
          "primaryRequest": true,
          "redirectHasExtraInfo": true,
          "redirectResponse": {
            "charset": "string",
            "headers": {},
            "mimeType": "string",
            "protocol": "string",
            "remoteIPAddress": "string",
            "remotePort": 0,
            "securityHeaders": [
              {}
            ],
            "securityState": "string",
            "status": 0,
            "statusText": "string",
            "url": "string"
          },
          "request": {
            "headers": {},
            "initialPriority": "string",
            "isSameSite": true,
            "method": "string",
            "mixedContentType": "string",
            "referrerPolicy": "string",
            "url": "string"
          },
          "requestId": "string",
          "type": "string",
          "wallTime": 0
        },
        "requests": [
          {
            "documentURL": "string",
            "frameId": "string",
            "hasUserGesture": true,
            "initiator": {
              "type": "string"
            },
            "loaderId": "string",
            "redirectHasExtraInfo": true,
            "request": {
              "headers": {},
              "initialPriority": "string",
              "isSameSite": true,
              "method": "string",
              "mixedContentType": "string",
              "referrerPolicy": "string",
              "url": "string"
            },
            "requestId": "string",
            "type": "string",
            "wallTime": 0
          }
        ],
        "response": {
          "asn": {
            "asn": "string",
            "country": "string",
            "description": "string",
            "ip": "string",
            "name": "string",
            "org": "string"
          },
          "contentAvailable": true,
          "dataLength": 0,
          "encodedDataLength": 0,
          "geoip": {
            "city": "string",
            "country": "string",
            "country_name": "string",
            "geonameId": "string",
            "ll": [
              0
            ],
            "region": "string"
          },
          "hasExtraInfo": true,
          "hash": "string",
          "requestId": "string",
          "response": {
            "charset": "string",
            "headers": {},
            "mimeType": "string",
            "protocol": "string",
            "remoteIPAddress": "string",
            "remotePort": 0,
            "securityDetails": {
              "certificateId": 0,
              "certificateTransparencyCompliance": "string",
              "cipher": "string",
              "encryptedClientHello": true,
              "issuer": "string",
              "keyExchange": "string",
              "keyExchangeGroup": "string",
              "protocol": "string",
              "sanList": [
                null
              ],
              "serverSignatureAlgorithm": 0,
              "subjectName": "string",
              "validFrom": 0,
              "validTo": 0
            },
            "securityHeaders": [
              {}
            ],
            "securityState": "string",
            "status": 0,
            "statusText": "string",
            "url": "string"
          },
          "size": 0,
          "type": "string"
        }
      }
    ]
  },
  "lists": {
    "asns": [
      "string"
    ],
    "certificates": [
      {
        "issuer": "string",
        "subjectName": "string",
        "validFrom": 0,
        "validTo": 0
      }
    ],
    "continents": [
      "string"
    ],
    "countries": [
      "string"
    ],
    "domains": [
      "string"
    ],
    "hashes": [
      "string"
    ],
    "ips": [
      "string"
    ],
    "linkDomains": [
      "string"
    ],
    "servers": [
      "string"
    ],
    "urls": [
      "string"
    ]
  },
  "meta": {
    "processors": {
      "agentReadiness": {
        "checks": {
          "botAccessControl": {
            "contentSignals": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "pass"
            },
            "robotsTxtAiRules": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "pass"
            },
            "webBotAuth": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            }
          },
          "commerce": {
            "acp": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "ap2": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "mpp": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "ucp": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "x402": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            }
          },
          "contentAccessibility": {
            "markdownNegotiation": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "searchForAgents": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            }
          },
          "discoverability": {
            "dnsAid": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "linkHeaders": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "robotsTxt": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "pass"
            },
            "sitemap": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "pass"
            }
          },
          "discovery": {
            "a2aAgentCard": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "agentSkills": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "apiCatalog": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "ard": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "authMd": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "mcpServerCard": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "oauthDiscovery": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "oauthProtectedResource": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "personalAgentProtocol": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "fail"
            },
            "webMcp": {
              "details": {},
              "durationMs": 0,
              "evidence": [
                {}
              ],
              "message": "string",
              "messageRef": {
                "params": {}
              },
              "status": "neutral"
            }
          }
        },
        "commerceSignals": [
          "string"
        ],
        "isCommerce": true,
        "level": 2,
        "levelName": "Bot-Aware",
        "nextLevel": {
          "name": "Agent-Readable",
          "requirements": [
            {
              "check": "markdownNegotiation",
              "description": "Support content negotiation with Accept: text/markdown",
              "prompt": "Add markdown content negotiation support",
              "skillUrl": "https://agentready.cloudflare.com/.well-known/skills/markdown-negotiation",
              "specUrls": [
                null
              ]
            }
          ],
          "target": 3
        }
      },
      "asn": {
        "data": [
          {
            "asn": "string",
            "country": "string",
            "description": "string",
            "ip": "string",
            "name": "string"
          }
        ]
      },
      "dns": {
        "data": [
          {
            "address": "string",
            "dnssec_valid": true,
            "name": "string",
            "type": "string"
          }
        ]
      },
      "domainCategories": {
        "data": [
          {
            "inherited": {},
            "isPrimary": true,
            "name": "string"
          }
        ]
      },
      "geoip": {
        "data": [
          {
            "geoip": {
              "city": "string",
              "country": "string",
              "country_name": "string",
              "ll": [
                null
              ],
              "region": "string"
            },
            "ip": "string"
          }
        ]
      },
      "phishing": {
        "data": [
          "string"
        ]
      },
      "phishing_v2": {
        "data": [
          "string"
        ]
      },
      "radarRank": {
        "data": [
          {
            "bucket": "string",
            "hostname": "string",
            "rank": 0
          }
        ]
      },
      "robotsTxt": {
        "data": [
          {
            "hash": "string",
            "rules": {
              "property1": {
                "allow": [],
                "contentSignal": {},
                "disallow": []
              },
              "property2": {
                "allow": [],
                "contentSignal": {},
                "disallow": []
              }
            },
            "sitemaps": [
              "string"
            ]
          }
        ]
      },
      "urlCategories": {
        "data": [
          {
            "content": [
              {}
            ],
            "inherited": {
              "content": [
                {}
              ],
              "from": "string",
              "risks": [
                {}
              ]
            },
            "name": "string",
            "risks": [
              {}
            ]
          }
        ]
      },
      "wappa": {
        "data": [
          {
            "app": "string",
            "categories": [
              {}
            ],
            "confidence": [
              {}
            ],
            "confidenceTotal": 0,
            "icon": "string",
            "website": "string"
          }
        ]
      }
    }
  },
  "page": {
    "apexDomain": "string",
    "asn": "string",
    "asnname": "string",
    "city": "string",
    "country": "string",
    "domain": "string",
    "ip": "string",
    "mimeType": "string",
    "screenshot": {
      "dhash": "string",
      "mm3Hash": 0,
      "name": "string",
      "phash": "string"
    },
    "server": "string",
    "status": "200",
    "title": "string",
    "tlsAgeDays": 0,
    "tlsIssuer": "string",
    "tlsValidDays": 0,
    "tlsValidFrom": "string",
    "url": "string"
  },
  "scanner": {
    "colo": "string",
    "country": "string"
  },
  "stats": {
    "IPv6Percentage": 0,
    "domainStats": [
      {
        "count": 0,
        "countries": [
          "string"
        ],
        "domain": "string",
        "encodedSize": 0,
        "index": 0,
        "initiators": [
          "string"
        ],
        "ips": [
          "string"
        ],
        "redirects": 0,
        "size": 0
      }
    ],
    "ipStats": [
      {
        "asn": {
          "asn": "string",
          "country": "string",
          "description": "string",
          "ip": "string",
          "name": "string",
          "org": "string"
        },
        "count": 0,
        "countries": [
          "string"
        ],
        "domains": [
          "string"
        ],
        "encodedSize": 0,
        "geoip": {
          "city": "string",
          "country": "string",
          "country_name": "string",
          "ll": [
            0
          ],
          "region": "string"
        },
        "index": 0,
        "ip": "string",
        "ipv6": true,
        "redirects": 0,
        "requests": 0,
        "size": 0
      }
    ],
    "malicious": 0,
    "protocolStats": [
      {
        "count": 0,
        "countries": [
          "string"
        ],
        "encodedSize": 0,
        "ips": [
          "string"
        ],
        "protocol": "string",
        "size": 0
      }
    ],
    "resourceStats": [
      {
        "compression": 0,
        "count": 0,
        "countries": [
          "string"
        ],
        "encodedSize": 0,
        "ips": [
          "string"
        ],
        "percentage": 0,
        "size": 0,
        "type": "string"
      }
    ],
    "securePercentage": 0,
    "secureRequests": 0,
    "serverStats": [
      {
        "count": 0,
        "countries": [
          "string"
        ],
        "encodedSize": 0,
        "ips": [
          "string"
        ],
        "server": "string",
        "size": 0
      }
    ],
    "tlsStats": [
      {
        "count": 0,
        "countries": [
          "string"
        ],
        "encodedSize": 0,
        "ips": [
          "string"
        ],
        "protocols": {
          "TLS 1.3 / AES_128_GCM": 0
        },
        "securityState": "string",
        "size": 0
      }
    ],
    "totalLinks": 0,
    "uniqASNs": 0,
    "uniqCountries": 0
  },
  "task": {
    "apexDomain": "string",
    "domURL": "string",
    "domain": "string",
    "method": "string",
    "options": {
      "customHeaders": {},
      "screenshotsResolutions": [
        "string"
      ]
    },
    "reportURL": "string",
    "screenshotURL": "string",
    "source": "string",
    "success": true,
    "time": "string",
    "url": "string",
    "uuid": "string",
    "visibility": "string"
  },
  "verdicts": {
    "overall": {
      "categories": [
        "string"
      ],
      "hasVerdicts": true,
      "malicious": true,
      "tags": [
        "string"
      ]
    }
  }
}
```

- `data` (`urlscanner-get-scan-v2.response.200.data`; object, required)
  - `console` (`urlscanner-get-scan-v2.response.200.data.console`; array of object, required)
    - `message` (`urlscanner-get-scan-v2.response.200.data.console.message`; object, required)
      - `level` (`urlscanner-get-scan-v2.response.200.data.console.message.level`; string, required)
      - `source` (`urlscanner-get-scan-v2.response.200.data.console.message.source`; string, required)
      - `text` (`urlscanner-get-scan-v2.response.200.data.console.message.text`; string, required)
      - `url` (`urlscanner-get-scan-v2.response.200.data.console.message.url`; string, required)
  - `cookies` (`urlscanner-get-scan-v2.response.200.data.cookies`; array of object, required)
    - `domain` (`urlscanner-get-scan-v2.response.200.data.cookies.domain`; string, required)
    - `expires` (`urlscanner-get-scan-v2.response.200.data.cookies.expires`; number, required)
    - `httpOnly` (`urlscanner-get-scan-v2.response.200.data.cookies.httpOnly`; boolean, required)
    - `name` (`urlscanner-get-scan-v2.response.200.data.cookies.name`; string, required)
    - `path` (`urlscanner-get-scan-v2.response.200.data.cookies.path`; string, required)
    - `priority` (`urlscanner-get-scan-v2.response.200.data.cookies.priority`; string, required)
    - `sameParty` (`urlscanner-get-scan-v2.response.200.data.cookies.sameParty`; boolean, required)
    - `secure` (`urlscanner-get-scan-v2.response.200.data.cookies.secure`; boolean, required)
    - `session` (`urlscanner-get-scan-v2.response.200.data.cookies.session`; boolean, required)
    - `size` (`urlscanner-get-scan-v2.response.200.data.cookies.size`; number, required)
    - `sourcePort` (`urlscanner-get-scan-v2.response.200.data.cookies.sourcePort`; number, required)
    - `sourceScheme` (`urlscanner-get-scan-v2.response.200.data.cookies.sourceScheme`; string, required)
    - `value` (`urlscanner-get-scan-v2.response.200.data.cookies.value`; string, required)
  - `globals` (`urlscanner-get-scan-v2.response.200.data.globals`; array of object, required)
    - `prop` (`urlscanner-get-scan-v2.response.200.data.globals.prop`; string, required)
    - `type` (`urlscanner-get-scan-v2.response.200.data.globals.type`; string, required)
  - `links` (`urlscanner-get-scan-v2.response.200.data.links`; array of object, required)
    - `href` (`urlscanner-get-scan-v2.response.200.data.links.href`; string, required)
    - `text` (`urlscanner-get-scan-v2.response.200.data.links.text`; string, required)
  - `performance` (`urlscanner-get-scan-v2.response.200.data.performance`; array of object, required)
    - `duration` (`urlscanner-get-scan-v2.response.200.data.performance.duration`; number, required)
    - `entryType` (`urlscanner-get-scan-v2.response.200.data.performance.entryType`; string, required)
    - `name` (`urlscanner-get-scan-v2.response.200.data.performance.name`; string, required)
    - `startTime` (`urlscanner-get-scan-v2.response.200.data.performance.startTime`; number, required)
  - `requests` (`urlscanner-get-scan-v2.response.200.data.requests`; array of object, required)
    - `request` (`urlscanner-get-scan-v2.response.200.data.requests.request`; object, required)
      - `documentURL` (`urlscanner-get-scan-v2.response.200.data.requests.request.documentURL`; string, required)
      - `hasUserGesture` (`urlscanner-get-scan-v2.response.200.data.requests.request.hasUserGesture`; boolean, required)
      - `initiator` (`urlscanner-get-scan-v2.response.200.data.requests.request.initiator`; object, required)
        - `host` (`urlscanner-get-scan-v2.response.200.data.requests.request.initiator.host`; string, required)
        - `type` (`urlscanner-get-scan-v2.response.200.data.requests.request.initiator.type`; string, required)
        - `url` (`urlscanner-get-scan-v2.response.200.data.requests.request.initiator.url`; string, required)
      - `redirectHasExtraInfo` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectHasExtraInfo`; boolean, required)
      - `request` (`urlscanner-get-scan-v2.response.200.data.requests.request.request`; object, required)
        - `initialPriority` (`urlscanner-get-scan-v2.response.200.data.requests.request.request.initialPriority`; string, required)
        - `isSameSite` (`urlscanner-get-scan-v2.response.200.data.requests.request.request.isSameSite`; boolean, required)
        - `method` (`urlscanner-get-scan-v2.response.200.data.requests.request.request.method`; string, required)
        - `mixedContentType` (`urlscanner-get-scan-v2.response.200.data.requests.request.request.mixedContentType`; string, required)
        - `referrerPolicy` (`urlscanner-get-scan-v2.response.200.data.requests.request.request.referrerPolicy`; string, required)
        - `url` (`urlscanner-get-scan-v2.response.200.data.requests.request.request.url`; string, required)
        - `headers` (`urlscanner-get-scan-v2.response.200.data.requests.request.request.headers`; object, optional)
      - `requestId` (`urlscanner-get-scan-v2.response.200.data.requests.request.requestId`; string, required)
      - `type` (`urlscanner-get-scan-v2.response.200.data.requests.request.type`; string, required)
      - `wallTime` (`urlscanner-get-scan-v2.response.200.data.requests.request.wallTime`; number, required)
      - `frameId` (`urlscanner-get-scan-v2.response.200.data.requests.request.frameId`; string, optional)
      - `loaderId` (`urlscanner-get-scan-v2.response.200.data.requests.request.loaderId`; string, optional)
      - `primaryRequest` (`urlscanner-get-scan-v2.response.200.data.requests.request.primaryRequest`; boolean, optional)
      - `redirectResponse` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse`; object, optional)
        - `charset` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.charset`; string, required)
        - `mimeType` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.mimeType`; string, required)
        - `protocol` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.protocol`; string, required)
        - `remoteIPAddress` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.remoteIPAddress`; string, required)
        - `remotePort` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.remotePort`; number, required)
        - `securityHeaders` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.securityHeaders`; array of object, required)
          - `name` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.securityHeaders.name`; string, required)
          - `value` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.securityHeaders.value`; string, required)
        - `securityState` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.securityState`; string, required)
        - `status` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.status`; number, required)
        - `statusText` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.statusText`; string, required)
        - `url` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.url`; string, required)
        - `headers` (`urlscanner-get-scan-v2.response.200.data.requests.request.redirectResponse.headers`; object, optional)
    - `response` (`urlscanner-get-scan-v2.response.200.data.requests.response`; object, required)
      - `asn` (`urlscanner-get-scan-v2.response.200.data.requests.response.asn`; object, required)
        - `asn` (`urlscanner-get-scan-v2.response.200.data.requests.response.asn.asn`; string, required)
        - `country` (`urlscanner-get-scan-v2.response.200.data.requests.response.asn.country`; string, required)
        - `description` (`urlscanner-get-scan-v2.response.200.data.requests.response.asn.description`; string, required)
        - `ip` (`urlscanner-get-scan-v2.response.200.data.requests.response.asn.ip`; string, required)
        - `name` (`urlscanner-get-scan-v2.response.200.data.requests.response.asn.name`; string, required)
        - `org` (`urlscanner-get-scan-v2.response.200.data.requests.response.asn.org`; string, required)
      - `dataLength` (`urlscanner-get-scan-v2.response.200.data.requests.response.dataLength`; number, required)
      - `encodedDataLength` (`urlscanner-get-scan-v2.response.200.data.requests.response.encodedDataLength`; number, required)
      - `geoip` (`urlscanner-get-scan-v2.response.200.data.requests.response.geoip`; object, required)
        - `city` (`urlscanner-get-scan-v2.response.200.data.requests.response.geoip.city`; string, required)
        - `country` (`urlscanner-get-scan-v2.response.200.data.requests.response.geoip.country`; string, required)
        - `country_name` (`urlscanner-get-scan-v2.response.200.data.requests.response.geoip.country_name`; string, required)
        - `geonameId` (`urlscanner-get-scan-v2.response.200.data.requests.response.geoip.geonameId`; string, required)
        - `ll` (`urlscanner-get-scan-v2.response.200.data.requests.response.geoip.ll`; array of number, required)
        - `region` (`urlscanner-get-scan-v2.response.200.data.requests.response.geoip.region`; string, required)
      - `hasExtraInfo` (`urlscanner-get-scan-v2.response.200.data.requests.response.hasExtraInfo`; boolean, required)
      - `requestId` (`urlscanner-get-scan-v2.response.200.data.requests.response.requestId`; string, required)
      - `response` (`urlscanner-get-scan-v2.response.200.data.requests.response.response`; object, required)
        - `charset` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.charset`; string, required)
        - `mimeType` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.mimeType`; string, required)
        - `protocol` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.protocol`; string, required)
        - `remoteIPAddress` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.remoteIPAddress`; string, required)
        - `remotePort` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.remotePort`; number, required)
        - `securityDetails` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails`; object, required)
          - `certificateId` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.certificateId`; number, required)
          - `certificateTransparencyCompliance` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.certificateTransparencyCompliance`; string, required)
          - `cipher` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.cipher`; string, required)
          - `encryptedClientHello` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.encryptedClientHello`; boolean, required)
          - `issuer` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.issuer`; string, required)
          - `keyExchange` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.keyExchange`; string, required)
          - `keyExchangeGroup` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.keyExchangeGroup`; string, required)
          - `protocol` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.protocol`; string, required)
          - `sanList` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.sanList`; array of string, required)
          - `serverSignatureAlgorithm` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.serverSignatureAlgorithm`; number, required)
          - `subjectName` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.subjectName`; string, required)
          - `validFrom` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.validFrom`; number, required)
          - `validTo` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityDetails.validTo`; number, required)
        - `securityHeaders` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityHeaders`; array of object, required)
          - `name` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityHeaders.name`; string, required)
          - `value` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityHeaders.value`; string, required)
        - `securityState` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.securityState`; string, required)
        - `status` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.status`; number, required)
        - `statusText` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.statusText`; string, required)
        - `url` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.url`; string, required)
        - `headers` (`urlscanner-get-scan-v2.response.200.data.requests.response.response.headers`; object, optional)
      - `size` (`urlscanner-get-scan-v2.response.200.data.requests.response.size`; number, required)
      - `type` (`urlscanner-get-scan-v2.response.200.data.requests.response.type`; string, required)
      - `contentAvailable` (`urlscanner-get-scan-v2.response.200.data.requests.response.contentAvailable`; boolean, optional)
      - `hash` (`urlscanner-get-scan-v2.response.200.data.requests.response.hash`; string, optional)
    - `requests` (`urlscanner-get-scan-v2.response.200.data.requests.requests`; array of object, optional)
      - `documentURL` (`urlscanner-get-scan-v2.response.200.data.requests.requests.documentURL`; string, required)
      - `frameId` (`urlscanner-get-scan-v2.response.200.data.requests.requests.frameId`; string, required)
      - `hasUserGesture` (`urlscanner-get-scan-v2.response.200.data.requests.requests.hasUserGesture`; boolean, required)
      - `initiator` (`urlscanner-get-scan-v2.response.200.data.requests.requests.initiator`; object, required)
        - `type` (`urlscanner-get-scan-v2.response.200.data.requests.requests.initiator.type`; string, required)
      - `loaderId` (`urlscanner-get-scan-v2.response.200.data.requests.requests.loaderId`; string, required)
      - `redirectHasExtraInfo` (`urlscanner-get-scan-v2.response.200.data.requests.requests.redirectHasExtraInfo`; boolean, required)
      - `request` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request`; object, required)
        - `headers` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.headers`; object, required)
          - `name` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.headers.name`; string, required)
        - `initialPriority` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.initialPriority`; string, required)
        - `isSameSite` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.isSameSite`; boolean, required)
        - `method` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.method`; string, required)
        - `mixedContentType` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.mixedContentType`; string, required)
        - `referrerPolicy` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.referrerPolicy`; string, required)
        - `url` (`urlscanner-get-scan-v2.response.200.data.requests.requests.request.url`; string, required)
      - `requestId` (`urlscanner-get-scan-v2.response.200.data.requests.requests.requestId`; string, required)
      - `type` (`urlscanner-get-scan-v2.response.200.data.requests.requests.type`; string, required)
      - `wallTime` (`urlscanner-get-scan-v2.response.200.data.requests.requests.wallTime`; number, required)
- `lists` (`urlscanner-get-scan-v2.response.200.lists`; object, required)
  - `asns` (`urlscanner-get-scan-v2.response.200.lists.asns`; array of string, required)
  - `certificates` (`urlscanner-get-scan-v2.response.200.lists.certificates`; array of object, required)
    - `issuer` (`urlscanner-get-scan-v2.response.200.lists.certificates.issuer`; string, required)
    - `subjectName` (`urlscanner-get-scan-v2.response.200.lists.certificates.subjectName`; string, required)
    - `validFrom` (`urlscanner-get-scan-v2.response.200.lists.certificates.validFrom`; number, required)
    - `validTo` (`urlscanner-get-scan-v2.response.200.lists.certificates.validTo`; number, required)
  - `continents` (`urlscanner-get-scan-v2.response.200.lists.continents`; array of string, required)
  - `countries` (`urlscanner-get-scan-v2.response.200.lists.countries`; array of string, required)
  - `domains` (`urlscanner-get-scan-v2.response.200.lists.domains`; array of string, required)
  - `hashes` (`urlscanner-get-scan-v2.response.200.lists.hashes`; array of string, required)
  - `ips` (`urlscanner-get-scan-v2.response.200.lists.ips`; array of string, required)
  - `linkDomains` (`urlscanner-get-scan-v2.response.200.lists.linkDomains`; array of string, required)
  - `servers` (`urlscanner-get-scan-v2.response.200.lists.servers`; array of string, required)
  - `urls` (`urlscanner-get-scan-v2.response.200.lists.urls`; array of string, required)
- `meta` (`urlscanner-get-scan-v2.response.200.meta`; object, required)
  - `processors` (`urlscanner-get-scan-v2.response.200.meta.processors`; object, required)
    - `asn` (`urlscanner-get-scan-v2.response.200.meta.processors.asn`; object, required)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.asn.data`; array of object, required)
        - `asn` (`urlscanner-get-scan-v2.response.200.meta.processors.asn.data.asn`; string, required)
        - `country` (`urlscanner-get-scan-v2.response.200.meta.processors.asn.data.country`; string, required)
        - `description` (`urlscanner-get-scan-v2.response.200.meta.processors.asn.data.description`; string, required)
        - `ip` (`urlscanner-get-scan-v2.response.200.meta.processors.asn.data.ip`; string, required)
        - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.asn.data.name`; string, required)
    - `dns` (`urlscanner-get-scan-v2.response.200.meta.processors.dns`; object, required)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.dns.data`; array of object, required)
        - `address` (`urlscanner-get-scan-v2.response.200.meta.processors.dns.data.address`; string, required)
        - `dnssec_valid` (`urlscanner-get-scan-v2.response.200.meta.processors.dns.data.dnssec_valid`; boolean, required)
        - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.dns.data.name`; string, required)
        - `type` (`urlscanner-get-scan-v2.response.200.meta.processors.dns.data.type`; string, required)
    - `domainCategories` (`urlscanner-get-scan-v2.response.200.meta.processors.domainCategories`; object, required)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.domainCategories.data`; array of object, required)
        - `inherited` (`urlscanner-get-scan-v2.response.200.meta.processors.domainCategories.data.inherited`; object, required)
        - `isPrimary` (`urlscanner-get-scan-v2.response.200.meta.processors.domainCategories.data.isPrimary`; boolean, required)
        - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.domainCategories.data.name`; string, required)
    - `geoip` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip`; object, required)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data`; array of object, required)
        - `geoip` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data.geoip`; object, required)
          - `city` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data.geoip.city`; string, required)
          - `country` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data.geoip.country`; string, required)
          - `country_name` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data.geoip.country_name`; string, required)
          - `ll` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data.geoip.ll`; array of number, required)
          - `region` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data.geoip.region`; string, required)
        - `ip` (`urlscanner-get-scan-v2.response.200.meta.processors.geoip.data.ip`; string, required)
    - `phishing` (`urlscanner-get-scan-v2.response.200.meta.processors.phishing`; object, required)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.phishing.data`; array of string, required)
    - `radarRank` (`urlscanner-get-scan-v2.response.200.meta.processors.radarRank`; object, required)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.radarRank.data`; array of object, required)
        - `bucket` (`urlscanner-get-scan-v2.response.200.meta.processors.radarRank.data.bucket`; string, required)
        - `hostname` (`urlscanner-get-scan-v2.response.200.meta.processors.radarRank.data.hostname`; string, required)
        - `rank` (`urlscanner-get-scan-v2.response.200.meta.processors.radarRank.data.rank`; number, optional)
    - `wappa` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa`; object, required)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data`; array of object, required)
        - `app` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.app`; string, required)
        - `categories` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.categories`; array of object, required)
          - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.categories.name`; string, required)
          - `priority` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.categories.priority`; number, required)
        - `confidence` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.confidence`; array of object, required)
          - `confidence` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.confidence.confidence`; number, required)
          - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.confidence.name`; string, required)
          - `pattern` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.confidence.pattern`; string, required)
          - `patternType` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.confidence.patternType`; string, required)
        - `confidenceTotal` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.confidenceTotal`; number, required)
        - `icon` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.icon`; string, required)
        - `website` (`urlscanner-get-scan-v2.response.200.meta.processors.wappa.data.website`; string, required)
    - `agentReadiness` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness`; object, optional)
      - `checks` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks`; object, required)
        - `botAccessControl` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl`; object, required)
          - `contentSignals` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.status`; string, required)
              - example: `"pass"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.contentSignals.messageRef.params`; object, optional)
          - `robotsTxtAiRules` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.status`; string, required)
              - example: `"pass"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.robotsTxtAiRules.messageRef.params`; object, optional)
          - `webBotAuth` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.botAccessControl.webBotAuth.messageRef.params`; object, optional)
        - `commerce` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce`; object, required)
          - `acp` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.acp.messageRef.params`; object, optional)
          - `ap2` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ap2.messageRef.params`; object, optional)
          - `mpp` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.mpp.messageRef.params`; object, optional)
          - `ucp` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.ucp.messageRef.params`; object, optional)
          - `x402` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.commerce.x402.messageRef.params`; object, optional)
        - `contentAccessibility` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility`; object, required)
          - `markdownNegotiation` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.markdownNegotiation.messageRef.params`; object, optional)
          - `searchForAgents` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents`; object, optional)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.contentAccessibility.searchForAgents.messageRef.params`; object, optional)
        - `discoverability` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability`; object, required)
          - `dnsAid` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.dnsAid.messageRef.params`; object, optional)
          - `linkHeaders` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.linkHeaders.messageRef.params`; object, optional)
          - `robotsTxt` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.status`; string, required)
              - example: `"pass"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.robotsTxt.messageRef.params`; object, optional)
          - `sitemap` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.status`; string, required)
              - example: `"pass"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discoverability.sitemap.messageRef.params`; object, optional)
        - `discovery` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery`; object, required)
          - `a2aAgentCard` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.a2aAgentCard.messageRef.params`; object, optional)
          - `agentSkills` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.agentSkills.messageRef.params`; object, optional)
          - `apiCatalog` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.apiCatalog.messageRef.params`; object, optional)
          - `ard` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.ard.messageRef.params`; object, optional)
          - `authMd` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.authMd.messageRef.params`; object, optional)
          - `mcpServerCard` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.mcpServerCard.messageRef.params`; object, optional)
          - `oauthDiscovery` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthDiscovery.messageRef.params`; object, optional)
          - `oauthProtectedResource` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.oauthProtectedResource.messageRef.params`; object, optional)
          - `personalAgentProtocol` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.status`; string, required)
              - example: `"fail"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.personalAgentProtocol.messageRef.params`; object, optional)
          - `webMcp` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp`; object, required)
            - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.status`; string, required)
              - example: `"neutral"`
            - `details` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.details`; object, optional)
            - `durationMs` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.durationMs`; number, optional)
            - `evidence` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence`; array of object, optional)
              - `action` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.action`; string, required)
                - example: `"fetch"`
              - `label` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.label`; string, required)
                - example: `"GET /robots.txt"`
              - `finding` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.finding`; object, optional)
                - `outcome` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.finding.outcome`; string, required)
                  - example: `"positive"`
                - `summary` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.finding.summary`; string, required)
                  - example: `"Found valid robots.txt"`
              - `request` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.request`; object, optional)
                - `method` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.request.method`; string, required)
                  - example: `"GET"`
                - `url` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.request.url`; string, required)
                  - example: `"https://example.com/robots.txt"`
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.request.headers`; object, optional)
              - `response` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.response`; object, optional)
                - `status` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.response.status`; integer, required)
                  - example: `200`
                - `statusText` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.response.statusText`; string, required)
                  - example: `"OK"`
                - `bodyPreview` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.response.bodyPreview`; string, optional)
                - `bodySize` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.response.bodySize`; integer, optional)
                - `headers` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.response.headers`; object, optional)
                - `redirectedTo` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.evidence.response.redirectedTo`; string, optional)
            - `message` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.message`; string, optional)
            - `messageRef` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.messageRef`; object, optional)
              - `code` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.messageRef.code`; string, required) — Stable, translatable message code.
                - example: `"check.robotsTxt.valid"`
              - `params` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.checks.discovery.webMcp.messageRef.params`; object, optional)
      - `level` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.level`; integer, required)
        - example: `2`
      - `levelName` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.levelName`; string, required)
        - example: `"Bot-Aware"`
      - `commerceSignals` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.commerceSignals`; array of string, optional)
      - `isCommerce` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.isCommerce`; boolean, optional)
      - `nextLevel` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel`; object, optional)
        - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.name`; string, required)
          - example: `"Agent-Readable"`
        - `requirements` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.requirements`; array of object, required)
          - `check` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.requirements.check`; string, required)
            - example: `"markdownNegotiation"`
          - `description` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.requirements.description`; string, required)
            - example: `"Support content negotiation with Accept: text/markdown"`
          - `prompt` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.requirements.prompt`; string, required)
            - example: `"Add markdown content negotiation support"`
          - `skillUrl` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.requirements.skillUrl`; string, required)
            - example: `"https://agentready.cloudflare.com/.well-known/skills/markdown-negotiation"`
          - `specUrls` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.requirements.specUrls`; array of string, required)
        - `target` (`urlscanner-get-scan-v2.response.200.meta.processors.agentReadiness.nextLevel.target`; integer, required)
          - example: `3`
    - `phishing_v2` (`urlscanner-get-scan-v2.response.200.meta.processors.phishing_v2`; object, optional)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.phishing_v2.data`; array of string, required)
    - `robotsTxt` (`urlscanner-get-scan-v2.response.200.meta.processors.robotsTxt`; object, optional)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.robotsTxt.data`; array of object, required)
        - `rules` (`urlscanner-get-scan-v2.response.200.meta.processors.robotsTxt.data.rules`; map of object, required)
        - `sitemaps` (`urlscanner-get-scan-v2.response.200.meta.processors.robotsTxt.data.sitemaps`; array of string, required)
        - `hash` (`urlscanner-get-scan-v2.response.200.meta.processors.robotsTxt.data.hash`; string, optional)
    - `urlCategories` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories`; object, optional)
      - `data` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data`; array of object, required)
        - `content` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.content`; array of object, required)
          - `id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.content.id`; number, required)
          - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.content.name`; string, required)
          - `super_category_id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.content.super_category_id`; number, required)
        - `inherited` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited`; object, required)
          - `content` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.content`; array of object, required)
            - `id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.content.id`; number, required)
            - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.content.name`; string, required)
            - `super_category_id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.content.super_category_id`; number, required)
          - `from` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.from`; string, required)
          - `risks` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.risks`; array of object, required)
            - `id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.risks.id`; number, required)
            - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.risks.name`; string, required)
            - `super_category_id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.inherited.risks.super_category_id`; number, required)
        - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.name`; string, required)
        - `risks` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.risks`; array of object, required)
          - `id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.risks.id`; number, required)
          - `name` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.risks.name`; string, required)
          - `super_category_id` (`urlscanner-get-scan-v2.response.200.meta.processors.urlCategories.data.risks.super_category_id`; number, required)
- `page` (`urlscanner-get-scan-v2.response.200.page`; object, required)
  - `apexDomain` (`urlscanner-get-scan-v2.response.200.page.apexDomain`; string, required)
  - `asn` (`urlscanner-get-scan-v2.response.200.page.asn`; string, required)
  - `asnname` (`urlscanner-get-scan-v2.response.200.page.asnname`; string, required)
  - `city` (`urlscanner-get-scan-v2.response.200.page.city`; string, required)
  - `country` (`urlscanner-get-scan-v2.response.200.page.country`; string, required)
  - `domain` (`urlscanner-get-scan-v2.response.200.page.domain`; string, required)
  - `ip` (`urlscanner-get-scan-v2.response.200.page.ip`; string, required)
  - `mimeType` (`urlscanner-get-scan-v2.response.200.page.mimeType`; string, required)
  - `server` (`urlscanner-get-scan-v2.response.200.page.server`; string, required)
  - `status` (`urlscanner-get-scan-v2.response.200.page.status`; string, required)
    - example: `"200"`
  - `title` (`urlscanner-get-scan-v2.response.200.page.title`; string, required)
  - `tlsAgeDays` (`urlscanner-get-scan-v2.response.200.page.tlsAgeDays`; number, required)
  - `tlsIssuer` (`urlscanner-get-scan-v2.response.200.page.tlsIssuer`; string, required)
  - `tlsValidDays` (`urlscanner-get-scan-v2.response.200.page.tlsValidDays`; number, required)
  - `tlsValidFrom` (`urlscanner-get-scan-v2.response.200.page.tlsValidFrom`; string, required)
  - `url` (`urlscanner-get-scan-v2.response.200.page.url`; string, required)
  - `screenshot` (`urlscanner-get-scan-v2.response.200.page.screenshot`; object, optional)
    - `dhash` (`urlscanner-get-scan-v2.response.200.page.screenshot.dhash`; string, required)
    - `mm3Hash` (`urlscanner-get-scan-v2.response.200.page.screenshot.mm3Hash`; number, required)
    - `name` (`urlscanner-get-scan-v2.response.200.page.screenshot.name`; string, required)
    - `phash` (`urlscanner-get-scan-v2.response.200.page.screenshot.phash`; string, required)
- `scanner` (`urlscanner-get-scan-v2.response.200.scanner`; object, required)
  - `colo` (`urlscanner-get-scan-v2.response.200.scanner.colo`; string, required)
  - `country` (`urlscanner-get-scan-v2.response.200.scanner.country`; string, required)
- `stats` (`urlscanner-get-scan-v2.response.200.stats`; object, required)
  - `IPv6Percentage` (`urlscanner-get-scan-v2.response.200.stats.IPv6Percentage`; number, required)
  - `domainStats` (`urlscanner-get-scan-v2.response.200.stats.domainStats`; array of object, required)
    - `count` (`urlscanner-get-scan-v2.response.200.stats.domainStats.count`; number, required)
    - `countries` (`urlscanner-get-scan-v2.response.200.stats.domainStats.countries`; array of string, required)
    - `domain` (`urlscanner-get-scan-v2.response.200.stats.domainStats.domain`; string, required)
    - `encodedSize` (`urlscanner-get-scan-v2.response.200.stats.domainStats.encodedSize`; number, required)
    - `index` (`urlscanner-get-scan-v2.response.200.stats.domainStats.index`; number, required)
    - `initiators` (`urlscanner-get-scan-v2.response.200.stats.domainStats.initiators`; array of string, required)
    - `ips` (`urlscanner-get-scan-v2.response.200.stats.domainStats.ips`; array of string, required)
    - `redirects` (`urlscanner-get-scan-v2.response.200.stats.domainStats.redirects`; number, required)
    - `size` (`urlscanner-get-scan-v2.response.200.stats.domainStats.size`; number, required)
  - `ipStats` (`urlscanner-get-scan-v2.response.200.stats.ipStats`; array of object, required)
    - `asn` (`urlscanner-get-scan-v2.response.200.stats.ipStats.asn`; object, required)
      - `asn` (`urlscanner-get-scan-v2.response.200.stats.ipStats.asn.asn`; string, required)
      - `country` (`urlscanner-get-scan-v2.response.200.stats.ipStats.asn.country`; string, required)
      - `description` (`urlscanner-get-scan-v2.response.200.stats.ipStats.asn.description`; string, required)
      - `ip` (`urlscanner-get-scan-v2.response.200.stats.ipStats.asn.ip`; string, required)
      - `name` (`urlscanner-get-scan-v2.response.200.stats.ipStats.asn.name`; string, required)
      - `org` (`urlscanner-get-scan-v2.response.200.stats.ipStats.asn.org`; string, required)
    - `countries` (`urlscanner-get-scan-v2.response.200.stats.ipStats.countries`; array of string, required)
    - `domains` (`urlscanner-get-scan-v2.response.200.stats.ipStats.domains`; array of string, required)
    - `encodedSize` (`urlscanner-get-scan-v2.response.200.stats.ipStats.encodedSize`; number, required)
    - `geoip` (`urlscanner-get-scan-v2.response.200.stats.ipStats.geoip`; object, required)
      - `city` (`urlscanner-get-scan-v2.response.200.stats.ipStats.geoip.city`; string, required)
      - `country` (`urlscanner-get-scan-v2.response.200.stats.ipStats.geoip.country`; string, required)
      - `country_name` (`urlscanner-get-scan-v2.response.200.stats.ipStats.geoip.country_name`; string, required)
      - `ll` (`urlscanner-get-scan-v2.response.200.stats.ipStats.geoip.ll`; array of number, required)
      - `region` (`urlscanner-get-scan-v2.response.200.stats.ipStats.geoip.region`; string, required)
    - `index` (`urlscanner-get-scan-v2.response.200.stats.ipStats.index`; number, required)
    - `ip` (`urlscanner-get-scan-v2.response.200.stats.ipStats.ip`; string, required)
    - `ipv6` (`urlscanner-get-scan-v2.response.200.stats.ipStats.ipv6`; boolean, required)
    - `redirects` (`urlscanner-get-scan-v2.response.200.stats.ipStats.redirects`; number, required)
    - `requests` (`urlscanner-get-scan-v2.response.200.stats.ipStats.requests`; number, required)
    - `size` (`urlscanner-get-scan-v2.response.200.stats.ipStats.size`; number, required)
    - `count` (`urlscanner-get-scan-v2.response.200.stats.ipStats.count`; number, optional)
  - `malicious` (`urlscanner-get-scan-v2.response.200.stats.malicious`; number, required)
  - `protocolStats` (`urlscanner-get-scan-v2.response.200.stats.protocolStats`; array of object, required)
    - `count` (`urlscanner-get-scan-v2.response.200.stats.protocolStats.count`; number, required)
    - `countries` (`urlscanner-get-scan-v2.response.200.stats.protocolStats.countries`; array of string, required)
    - `encodedSize` (`urlscanner-get-scan-v2.response.200.stats.protocolStats.encodedSize`; number, required)
    - `ips` (`urlscanner-get-scan-v2.response.200.stats.protocolStats.ips`; array of string, required)
    - `protocol` (`urlscanner-get-scan-v2.response.200.stats.protocolStats.protocol`; string, required)
    - `size` (`urlscanner-get-scan-v2.response.200.stats.protocolStats.size`; number, required)
  - `resourceStats` (`urlscanner-get-scan-v2.response.200.stats.resourceStats`; array of object, required)
    - `compression` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.compression`; number, required)
    - `count` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.count`; number, required)
    - `countries` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.countries`; array of string, required)
    - `encodedSize` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.encodedSize`; number, required)
    - `ips` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.ips`; array of string, required)
    - `percentage` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.percentage`; number, required)
    - `size` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.size`; number, required)
    - `type` (`urlscanner-get-scan-v2.response.200.stats.resourceStats.type`; string, required)
  - `securePercentage` (`urlscanner-get-scan-v2.response.200.stats.securePercentage`; number, required)
  - `secureRequests` (`urlscanner-get-scan-v2.response.200.stats.secureRequests`; number, required)
  - `serverStats` (`urlscanner-get-scan-v2.response.200.stats.serverStats`; array of object, required)
    - `count` (`urlscanner-get-scan-v2.response.200.stats.serverStats.count`; number, required)
    - `countries` (`urlscanner-get-scan-v2.response.200.stats.serverStats.countries`; array of string, required)
    - `encodedSize` (`urlscanner-get-scan-v2.response.200.stats.serverStats.encodedSize`; number, required)
    - `ips` (`urlscanner-get-scan-v2.response.200.stats.serverStats.ips`; array of string, required)
    - `server` (`urlscanner-get-scan-v2.response.200.stats.serverStats.server`; string, required)
    - `size` (`urlscanner-get-scan-v2.response.200.stats.serverStats.size`; number, required)
  - `tlsStats` (`urlscanner-get-scan-v2.response.200.stats.tlsStats`; array of object, required)
    - `count` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.count`; number, required)
    - `countries` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.countries`; array of string, required)
    - `encodedSize` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.encodedSize`; number, required)
    - `ips` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.ips`; array of string, required)
    - `protocols` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.protocols`; object, required)
      - `TLS 1.3 / AES_128_GCM` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.protocols.TLS 1.3 / AES_128_GCM`; number, required)
    - `securityState` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.securityState`; string, required)
    - `size` (`urlscanner-get-scan-v2.response.200.stats.tlsStats.size`; number, required)
  - `totalLinks` (`urlscanner-get-scan-v2.response.200.stats.totalLinks`; number, required)
  - `uniqASNs` (`urlscanner-get-scan-v2.response.200.stats.uniqASNs`; number, required)
  - `uniqCountries` (`urlscanner-get-scan-v2.response.200.stats.uniqCountries`; number, required)
- `task` (`urlscanner-get-scan-v2.response.200.task`; object, required)
  - `apexDomain` (`urlscanner-get-scan-v2.response.200.task.apexDomain`; string, required)
  - `domURL` (`urlscanner-get-scan-v2.response.200.task.domURL`; string, required)
  - `domain` (`urlscanner-get-scan-v2.response.200.task.domain`; string, required)
  - `method` (`urlscanner-get-scan-v2.response.200.task.method`; string, required)
  - `options` (`urlscanner-get-scan-v2.response.200.task.options`; object, required)
    - `customHeaders` (`urlscanner-get-scan-v2.response.200.task.options.customHeaders`; object, optional) — Custom headers set.
    - `screenshotsResolutions` (`urlscanner-get-scan-v2.response.200.task.options.screenshotsResolutions`; array of string, optional)
  - `reportURL` (`urlscanner-get-scan-v2.response.200.task.reportURL`; string, required)
  - `screenshotURL` (`urlscanner-get-scan-v2.response.200.task.screenshotURL`; string, required)
  - `source` (`urlscanner-get-scan-v2.response.200.task.source`; string, required)
  - `success` (`urlscanner-get-scan-v2.response.200.task.success`; boolean, required)
  - `time` (`urlscanner-get-scan-v2.response.200.task.time`; string, required)
  - `url` (`urlscanner-get-scan-v2.response.200.task.url`; string, required)
  - `uuid` (`urlscanner-get-scan-v2.response.200.task.uuid`; string, required)
  - `visibility` (`urlscanner-get-scan-v2.response.200.task.visibility`; string, required)
- `verdicts` (`urlscanner-get-scan-v2.response.200.verdicts`; object, required)
  - `overall` (`urlscanner-get-scan-v2.response.200.verdicts.overall`; object, required)
    - `categories` (`urlscanner-get-scan-v2.response.200.verdicts.overall.categories`; array of string, required)
    - `hasVerdicts` (`urlscanner-get-scan-v2.response.200.verdicts.overall.hasVerdicts`; boolean, required)
    - `malicious` (`urlscanner-get-scan-v2.response.200.verdicts.overall.malicious`; boolean, required)
    - `tags` (`urlscanner-get-scan-v2.response.200.verdicts.overall.tags`; array of string, required)

### 400

Invalid input.

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "status": 400,
      "title": "Invalid url"
    }
  ],
  "message": "string",
  "status": 400
}
```

- `errors` (`urlscanner-get-scan-v2.response.400.errors`; array of object, required)
  - `detail` (`urlscanner-get-scan-v2.response.400.errors.detail`; string, required)
  - `status` (`urlscanner-get-scan-v2.response.400.errors.status`; integer, required) — Status code.
    - example: `400`
  - `title` (`urlscanner-get-scan-v2.response.400.errors.title`; string, required)
    - example: `"Invalid url"`
- `message` (`urlscanner-get-scan-v2.response.400.message`; string, required)
- `status` (`urlscanner-get-scan-v2.response.400.status`; integer, required) — Status code.
  - example: `400`

### 404

Scan not found or in progress.

#### Example

```json
{
  "errors": [
    {
      "detail": "Queued",
      "status": 404,
      "title": "Scan is not finished yet."
    }
  ],
  "message": "Scan is not finished yet.",
  "status": 404,
  "task": {
    "status": "Queued",
    "time": "string",
    "url": "string",
    "uuid": "string",
    "visibility": "public"
  }
}
```

- `errors` (`urlscanner-get-scan-v2.response.404.errors`; array of object, required)
  - `detail` (`urlscanner-get-scan-v2.response.404.errors.detail`; string, required)
    - example: `"Queued"`
  - `status` (`urlscanner-get-scan-v2.response.404.errors.status`; integer, required) — Status code.
    - example: `404`
  - `title` (`urlscanner-get-scan-v2.response.404.errors.title`; string, required)
    - example: `"Scan is not finished yet."`
- `message` (`urlscanner-get-scan-v2.response.404.message`; string, required) — Scan not found or in progress.
  - example: `"Scan is not finished yet."`
- `status` (`urlscanner-get-scan-v2.response.404.status`; integer, required) — Status code.
  - example: `404`
- `task` (`urlscanner-get-scan-v2.response.404.task`; object, required)
  - `status` (`urlscanner-get-scan-v2.response.404.task.status`; string, required)
    - example: `"Queued"`
  - `time` (`urlscanner-get-scan-v2.response.404.task.time`; string, required)
  - `url` (`urlscanner-get-scan-v2.response.404.task.url`; string, required)
  - `uuid` (`urlscanner-get-scan-v2.response.404.task.uuid`; string, required)
  - `visibility` (`urlscanner-get-scan-v2.response.404.task.visibility`; string, required)
    - example: `"public"`


Source: https://docs.cf-api-docs.workers.dev/api/url-scanner/scans/methods/get/index.md
