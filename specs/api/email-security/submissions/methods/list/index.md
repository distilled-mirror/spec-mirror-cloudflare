---
title: "List reclassify submissions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List reclassify submissions

Path: API Reference › Email Security › Submissions

`GET /accounts/{account_id}/email-security/submissions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/submissions`

Returns information for submissions made to reclassify emails. Shows the status, outcome, and disposition changes for reclassification requests made by users or the security team. Useful for tracking false positive/negative reports.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_submissions.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `start` (`email_security_submissions.query.start`; string, optional) — The beginning of the search date range. Defaults to `now - 30 days`.
  - format: `date-time` · example: `"2022-06-25T14:30:00Z"`
- `end` (`email_security_submissions.query.end`; string, optional) — The end of the search date range. Defaults to `now`.
  - format: `date-time` · example: `"2022-07-25T14:30:00Z"`
- `type` (`email_security_submissions.query.type`; string, optional) — Filter by who created the submission — `TEAM` for security team members or `USER` for end users.
  - one of `"TEAM"`, `"USER"`
- `submission_id` (`email_security_submissions.query.submission_id`; string, optional) — Filter by a specific submission ID.
- `original_disposition` (`email_security_submissions.query.original_disposition`; string, optional) — The disposition a message is submitted to have.
  - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
- `requested_disposition` (`email_security_submissions.query.requested_disposition`; string, optional) — The disposition a message is submitted to have.
  - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
- `outcome_disposition` (`email_security_submissions.query.outcome_disposition`; string, optional) — The disposition a message is submitted to have.
  - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
- `status` (`email_security_submissions.query.status`; string, optional) — Filter by review status — `escalated`, `reviewed`, or `unreviewed`.
- `query` (`email_security_submissions.query.query`; string, optional) — Search term for filtering submissions.
- `escalated_from_user` (`email_security_submissions.query.escalated_from_user`; boolean, optional) — When true, return only submissions that were escalated by an end user (vs. by the security team). When false, return only submissions that were not escalated by an end user. When omitted, no filter is applied.
- `order` (`email_security_submissions.query.order`; string, optional) — Field to sort by.
  - one of `"submission_id"`, `"subject"`, `"original_disposition"`, `"requested_disposition"`, `"outcome_disposition"`, `"requested_at"` · default: `"requested_at"`
- `direction` (`email_security_submissions.query.direction`; string, optional) — The sorting direction.
  - one of `"asc"`, `"desc"`
- `page` (`email_security_submissions.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_submissions.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf email-security submissions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/submissions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const submissionListResponse of client.emailSecurity.submissions.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(submissionListResponse.submission_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.submissions.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.submission_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailSecurity.Submissions.List(context.TODO(), email_security.SubmissionListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of submissions.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
    {
      "customer_status": "escalated",
      "escalated_as": "MALICIOUS",
      "escalated_at": "2019-08-24T14:15:22Z",
      "escalated_by": "string",
      "escalated_submission_id": "string",
      "original_disposition": "MALICIOUS",
      "original_edf_hash": "string",
      "original_postfix_id": "string",
      "outcome": "string",
      "outcome_disposition": "MALICIOUS",
      "requested_at": "2019-08-24T14:15:22Z",
      "requested_by": "string",
      "requested_disposition": "MALICIOUS",
      "requested_ts": "string",
      "status": "string",
      "subject": "string",
      "submission_id": "string",
      "type": "Team"
    }
  ]
}
```

- `errors` (`email_security_submissions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_submissions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_submissions.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_submissions.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_submissions.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_submissions.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_submissions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_submissions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_submissions.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_submissions.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_submissions.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_submissions.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_submissions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email_security_submissions.response.200.result_info`; object, optional)
  - `count` (`email_security_submissions.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_submissions.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_submissions.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_submissions.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`email_security_submissions.response.200.result`; array of object, optional)
  - `requested_at` (`email_security_submissions.response.200.result.requested_at`; string, required) — When the submission was requested (UTC).
    - format: `date-time`
  - `submission_id` (`email_security_submissions.response.200.result.submission_id`; string, required)
  - `customer_status` (`email_security_submissions.response.200.result.customer_status`; string, optional, nullable)
    - one of `"escalated"`, `"reviewed"`, `"unreviewed"`
  - `escalated_as` (`email_security_submissions.response.200.result.escalated_as`; string, optional, nullable) — The disposition a message is submitted to have.
    - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
  - `escalated_at` (`email_security_submissions.response.200.result.escalated_at`; string, optional, nullable) — When the submission was escalated to the security team.
    - format: `date-time`
  - `escalated_by` (`email_security_submissions.response.200.result.escalated_by`; string, optional, nullable) — Email address of the user who escalated the submission.
  - `escalated_submission_id` (`email_security_submissions.response.200.result.escalated_submission_id`; string, optional, nullable) — Submission ID of the escalated team submission, when this user submission was escalated.
  - `original_disposition` (`email_security_submissions.response.200.result.original_disposition`; string, optional, nullable) — The disposition a message is submitted to have.
    - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
  - `original_edf_hash` (`email_security_submissions.response.200.result.original_edf_hash`; string, optional, nullable) — EDF hash of the original message.
  - `original_postfix_id` (`email_security_submissions.response.200.result.original_postfix_id`; string, optional, nullable) — The postfix ID of the original message that was submitted.
  - `outcome` (`email_security_submissions.response.200.result.outcome`; string, optional, nullable) — Processing outcome of the submission.
  - `outcome_disposition` (`email_security_submissions.response.200.result.outcome_disposition`; string, optional, nullable) — The disposition a message is submitted to have.
    - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
  - `requested_by` (`email_security_submissions.response.200.result.requested_by`; string, optional, nullable) — Email address of the user who requested the submission.
  - `requested_disposition` (`email_security_submissions.response.200.result.requested_disposition`; string, optional, nullable) — The disposition a message is submitted to have.
    - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
  - `requested_ts` (`email_security_submissions.response.200.result.requested_ts`; string, optional, deprecated) — Deprecated, use `requested_at` instead.
  - `status` (`email_security_submissions.response.200.result.status`; string, optional, nullable) — Processing status of the submission.
  - `subject` (`email_security_submissions.response.200.result.subject`; string, optional, nullable) — Subject line of the submitted message.
  - `type` (`email_security_submissions.response.200.result.type`; string, optional, nullable) — Indicates whether a team member or an end user created the submission.
    - one of `"Team"`, `"User"`

### 4XX

Client error.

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

- `errors` (`email_security_submissions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_submissions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_submissions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_submissions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/submissions/methods/list/index.md
