---
title: "Update Zone Bot Management Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zone Bot Management Config

Path: API Reference › Bot Management

`PUT /zones/{zone_id}/bot_management`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/bot_management`

Updates the Bot Management configuration for a zone.

This API is used to update:
- **Bot Fight Mode**
- **Super Bot Fight Mode**
- **Bot Management for Enterprise**

See [Bot Plans](https://developers.cloudflare.com/bots/plans/) for more information on the different plans
\
If you recently upgraded or downgraded your plan, refer to the following examples to clean up old configurations.
Copy and paste the example body to remove old zone configurations based on your current plan.
### Clean up configuration for Bot Fight Mode plan
```json
{
  "sbfm_likely_automated": "allow",
  "sbfm_definitely_automated": "allow",
  "sbfm_verified_bots": "allow",
  "sbfm_static_resource_protection": false,
  "optimize_wordpress": false,
  "suppress_session_score": false
}
```
### Clean up configuration for SBFM Pro plan
```json
{
  "sbfm_likely_automated": "allow",
  "fight_mode": false
}
```
### Clean up configuration for SBFM Biz plan
```json
{
  "fight_mode": false
}
```
### Clean up configuration for BM Enterprise Subscription plan
It is strongly recommended that you ensure you have [custom rules](https://developers.cloudflare.com/waf/custom-rules/) in place to protect your zone before disabling the SBFM rules. Without these protections, your zone is vulnerable to attacks.
```json
{
  "sbfm_likely_automated": "allow",
  "sbfm_definitely_automated": "allow",
  "sbfm_verified_bots": "allow",
  "sbfm_static_resource_protection": false,
  "optimize_wordpress": false,
  "fight_mode": false
}
```

Accepted token permissions (at least one required): `Bot Management Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`bot-management-for-a-zone-update-config.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Every option has:

- `ai_agents` (`<option>.ai_agents`; object, optional) — Configure blocking behavior for supported personal AI agents.
  - `anthropic_agent` (`<option>.ai_agents.anthropic_agent`; string, optional) — Action to apply to one supported personal AI agent.
    - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
  - `google_agent` (`<option>.ai_agents.google_agent`; string, optional) — Action to apply to one supported personal AI agent.
    - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
  - `instinct` (`<option>.ai_agents.instinct`; string, optional) — Action to apply to one supported personal AI agent.
    - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
  - `muse` (`<option>.ai_agents.muse`; string, optional) — Action to apply to one supported personal AI agent.
    - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
  - `openai_agent` (`<option>.ai_agents.openai_agent`; string, optional) — Action to apply to one supported personal AI agent.
    - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
- `ai_bots_migration_opt_out` (`<option>.ai_bots_migration_opt_out`; boolean, optional, deprecated) — Deprecated temporary migration flag tracking zones opted out of AI bots managed-rule updates.
  - default: `false` · example: `false`
- `ai_bots_protection` (`<option>.ai_bots_protection`; string, optional, deprecated) — Deprecated. Use ai_training, ai_search, and ai_user instead.
  - one of `"block"`, `"disabled"`, `"only_on_ad_pages"` · example: `"block"`
- `ai_search` (`<option>.ai_search`; string, optional) — Configure robots.txt policy for AI search bots.
  - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
- `ai_training` (`<option>.ai_training`; string, optional) — Configure robots.txt policy for AI model training bots.
  - one of `"disabled"`, `"disallow"`, `"block"`, `"only_on_ad_pages"` · example: `"disallow"`
- `ai_user` (`<option>.ai_user`; string, optional) — Configure robots.txt policy for AI assistant and agent bots.
  - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"only_on_ad_pages"`
- `bot_preference_sync_enabled` (`<option>.bot_preference_sync_enabled`; boolean, optional) — Enable Bot Preference Sync for this zone. When enabled, Cloudflare can serve robots.txt content derived from the zone's AI Search, AI User, and AI Training preferences.
  - default: `false` · example: `true`
- `cf_robots_variant` (`<option>.cf_robots_variant`; string, optional, deprecated) — Deprecated Robots Access Control License variant used for managed robots.txt content.
  - one of `"off"`, `"policy_only"` · example: `"policy_only"`
- `content_bots_protection` (`<option>.content_bots_protection`; string, optional) — Enable rule to block content bots. When enabled, blocks automated traffic with low bot scores, excluding safe verified bot categories. Exceptions should be managed via skip rules.
  - one of `"block"`, `"disabled"` · example: `"disabled"`
- `crawler_protection` (`<option>.crawler_protection`; string, optional) — Enable rule to punish AI Scrapers and Crawlers via a link maze.
  - one of `"enabled"`, `"disabled"` · example: `"enabled"`
- `enable_js` (`<option>.enable_js`; boolean, optional) — Use lightweight, invisible JavaScript detections to improve Bot Management. [Learn more about JavaScript Detections](https://developers.cloudflare.com/bots/reference/javascript-detections/).
  - example: `true`
- `is_robots_txt_managed` (`<option>.is_robots_txt_managed`; boolean, optional, deprecated) — Deprecated. Use bot_preference_sync_enabled instead.
  - default: `false` · example: `false`
- `jsd_api_results_enabled` (`<option>.jsd_api_results_enabled`; boolean, optional) — Whether to use JavaScript Detection results submitted through the API for this zone.
  - example: `true`
- `using_latest_model` (`<option>.using_latest_model`; boolean, optional) — A read-only field that indicates whether the zone currently is running the latest ML model.
  - example: `true`

One of the following, each adding:

- `bot-management_bot_fight_mode_config`
  - `fight_mode` (`bot-management_bot_fight_mode_config.fight_mode`; boolean, optional) — Whether to enable Bot Fight Mode.
    - example: `true`
  - `stale_zone_configuration` (`bot-management_bot_fight_mode_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
    - `optimize_wordpress` (`bot-management_bot_fight_mode_config.stale_zone_configuration.optimize_wordpress`; boolean, optional) — Indicates that the zone's wordpress optimization for SBFM is turned on.
    - `sbfm_definitely_automated` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_definitely_automated`; string, optional) — Indicates that the zone's definitely automated requests are being blocked or challenged.
    - `sbfm_likely_automated` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_likely_automated`; string, optional) — Indicates that the zone's likely automated requests are being blocked or challenged.
    - `sbfm_static_resource_protection` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_static_resource_protection`; string, optional) — Indicates that the zone's static resource protection is turned on.
    - `sbfm_verified_bots` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_verified_bots`; string, optional) — Indicates that the zone's verified bot requests are being blocked.
    - `suppress_session_score` (`bot-management_bot_fight_mode_config.stale_zone_configuration.suppress_session_score`; boolean, optional) — Indicates that the zone's session score tracking is disabled.
- `bot-management_sbfm_definitely_config`
  - `optimize_wordpress` (`bot-management_sbfm_definitely_config.optimize_wordpress`; boolean, optional) — Whether to optimize Super Bot Fight Mode protections for Wordpress.
    - example: `true`
  - `sbfm_definitely_automated` (`bot-management_sbfm_definitely_config.sbfm_definitely_automated`; string, optional) — Super Bot Fight Mode (SBFM) action to take on definitely automated requests.
    - one of `"allow"`, `"block"`, `"managed_challenge"` · example: `"allow"`
  - `sbfm_static_resource_protection` (`bot-management_sbfm_definitely_config.sbfm_static_resource_protection`; boolean, optional) — Super Bot Fight Mode (SBFM) to enable static resource protection. Enable if static resources on your application need bot protection. Note: Static resource protection can also result in legitimate traffic being blocked.
    - example: `true`
  - `sbfm_verified_bots` (`bot-management_sbfm_definitely_config.sbfm_verified_bots`; string, optional) — Super Bot Fight Mode (SBFM) action to take on verified bots requests.
    - one of `"allow"`, `"block"` · example: `"allow"`
  - `stale_zone_configuration` (`bot-management_sbfm_definitely_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
    - `fight_mode` (`bot-management_sbfm_definitely_config.stale_zone_configuration.fight_mode`; boolean, optional) — Indicates that the zone's Bot Fight Mode is turned on.
    - `sbfm_likely_automated` (`bot-management_sbfm_definitely_config.stale_zone_configuration.sbfm_likely_automated`; string, optional) — Indicates that the zone's likely automated requests are being blocked or challenged.
- `bot-management_sbfm_likely_config`
  - `optimize_wordpress` (`bot-management_sbfm_likely_config.optimize_wordpress`; boolean, optional) — Whether to optimize Super Bot Fight Mode protections for Wordpress.
    - example: `true`
  - `sbfm_definitely_automated` (`bot-management_sbfm_likely_config.sbfm_definitely_automated`; string, optional) — Super Bot Fight Mode (SBFM) action to take on definitely automated requests.
    - one of `"allow"`, `"block"`, `"managed_challenge"` · example: `"allow"`
  - `sbfm_likely_automated` (`bot-management_sbfm_likely_config.sbfm_likely_automated`; string, optional) — Super Bot Fight Mode (SBFM) action to take on likely automated requests.
    - one of `"allow"`, `"block"`, `"managed_challenge"` · example: `"allow"`
  - `sbfm_static_resource_protection` (`bot-management_sbfm_likely_config.sbfm_static_resource_protection`; boolean, optional) — Super Bot Fight Mode (SBFM) to enable static resource protection. Enable if static resources on your application need bot protection. Note: Static resource protection can also result in legitimate traffic being blocked.
    - example: `true`
  - `sbfm_verified_bots` (`bot-management_sbfm_likely_config.sbfm_verified_bots`; string, optional) — Super Bot Fight Mode (SBFM) action to take on verified bots requests.
    - one of `"allow"`, `"block"` · example: `"allow"`
  - `stale_zone_configuration` (`bot-management_sbfm_likely_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
    - `fight_mode` (`bot-management_sbfm_likely_config.stale_zone_configuration.fight_mode`; boolean, optional) — Indicates that the zone's Bot Fight Mode is turned on.
- `bot-management_bm_subscription_config`
  - `auto_update_model` (`bot-management_bm_subscription_config.auto_update_model`; boolean, optional) — Automatically update to the newest bot detection models created by Cloudflare as they are released. [Learn more.](https://developers.cloudflare.com/bots/reference/machine-learning-models#model-versions-and-release-notes)
    - example: `true`
  - `bm_cookie_enabled` (`bot-management_bm_subscription_config.bm_cookie_enabled`; boolean, optional) — Indicates that the bot management cookie can be placed on end user devices accessing the site. Defaults to true
    - example: `true`
  - `stale_zone_configuration` (`bot-management_bm_subscription_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
    - `fight_mode` (`bot-management_bm_subscription_config.stale_zone_configuration.fight_mode`; boolean, optional) — Indicates that the zone's Bot Fight Mode is turned on.
    - `optimize_wordpress` (`bot-management_bm_subscription_config.stale_zone_configuration.optimize_wordpress`; boolean, optional) — Indicates that the zone's wordpress optimization for SBFM is turned on.
    - `sbfm_definitely_automated` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_definitely_automated`; string, optional) — Indicates that the zone's definitely automated requests are being blocked or challenged.
    - `sbfm_likely_automated` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_likely_automated`; string, optional) — Indicates that the zone's likely automated requests are being blocked or challenged.
    - `sbfm_static_resource_protection` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_static_resource_protection`; string, optional) — Indicates that the zone's static resource protection is turned on.
    - `sbfm_verified_bots` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_verified_bots`; string, optional) — Indicates that the zone's verified bot requests are being blocked.
  - `suppress_session_score` (`bot-management_bm_subscription_config.suppress_session_score`; boolean, optional) — Whether to disable tracking the highest bot score for a session in the Bot Management cookie.
    - example: `false`

## Example request

```json
{
  "ai_agents": {
    "anthropic_agent": "block",
    "google_agent": "block",
    "instinct": "block",
    "muse": "block",
    "openai_agent": "block"
  },
  "ai_bots_migration_opt_out": false,
  "ai_bots_protection": "block",
  "ai_search": "block",
  "ai_training": "disallow",
  "ai_user": "only_on_ad_pages",
  "bot_preference_sync_enabled": true,
  "cf_robots_variant": "policy_only",
  "content_bots_protection": "disabled",
  "crawler_protection": "enabled",
  "enable_js": true,
  "is_robots_txt_managed": false,
  "jsd_api_results_enabled": true,
  "fight_mode": true
}
```

## Code samples

### cf CLI

```cf
cf bot-management update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/bot_management \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ai_bots_migration_opt_out":false,"ai_bots_protection":"block","ai_search":"block","ai_training":"disallow","ai_user":"only_on_ad_pages","bot_preference_sync_enabled":true,"cf_robots_variant":"policy_only","content_bots_protection":"disabled","crawler_protection":"enabled","enable_js":true,"is_robots_txt_managed":false,"jsd_api_results_enabled":true,"using_latest_model":true,"fight_mode":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const botManagement = await client.botManagement.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(botManagement);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bot_management = client.bot_management.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(bot_management)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/bot_management"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  botManagement, err := client.BotManagement.Update(context.TODO(), bot_management.BotManagementUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: bot_management.BotFightModeConfigurationParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", botManagement)
}

```

### Terraform

```terraform
resource "cloudflare_bot_management" "example_bot_management" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  ai_agents = {
    anthropic_agent = "block"
    google_agent = "block"
    instinct = "block"
    muse = "block"
    openai_agent = "block"
  }
  ai_bots_migration_opt_out = false
  ai_bots_protection = "block"
  aisearch = "block"
  ai_training = "disallow"
  ai_user = "only_on_ad_pages"
  bot_preference_sync_enabled = true
  cf_robots_variant = "policy_only"
  content_bots_protection = "disabled"
  crawler_protection = "enabled"
  enable_js = true
  fight_mode = true
  is_robots_txt_managed = false
  jsd_api_results_enabled = true
}

# Import an existing cloudflare_bot_management:
# terraform import cloudflare_bot_management.example '<zone_id>'
```

## Responses

### 200

Update Bot Management response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "ai_agents": {
      "anthropic_agent": "block",
      "google_agent": "block",
      "instinct": "block",
      "muse": "block",
      "openai_agent": "block"
    },
    "ai_bots_migration_opt_out": false,
    "ai_bots_protection": "block",
    "ai_search": "block",
    "ai_training": "disallow",
    "ai_user": "only_on_ad_pages",
    "bot_preference_sync_enabled": true,
    "cf_robots_variant": "policy_only",
    "content_bots_protection": "disabled",
    "crawler_protection": "enabled",
    "enable_js": true,
    "is_robots_txt_managed": false,
    "jsd_api_results_enabled": true,
    "using_latest_model": true,
    "fight_mode": true,
    "stale_zone_configuration": {
      "optimize_wordpress": true,
      "sbfm_definitely_automated": "string",
      "sbfm_likely_automated": "string",
      "sbfm_static_resource_protection": "string",
      "sbfm_verified_bots": "string",
      "suppress_session_score": true
    }
  }
}
```

- `errors` (`bot-management-for-a-zone-update-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`bot-management-for-a-zone-update-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`bot-management-for-a-zone-update-config.response.200.errors.message`; string, required)
  - `documentation_url` (`bot-management-for-a-zone-update-config.response.200.errors.documentation_url`; string, optional)
  - `source` (`bot-management-for-a-zone-update-config.response.200.errors.source`; object, optional)
    - `pointer` (`bot-management-for-a-zone-update-config.response.200.errors.source.pointer`; string, optional)
- `messages` (`bot-management-for-a-zone-update-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`bot-management-for-a-zone-update-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`bot-management-for-a-zone-update-config.response.200.messages.message`; string, required)
  - `documentation_url` (`bot-management-for-a-zone-update-config.response.200.messages.documentation_url`; string, optional)
  - `source` (`bot-management-for-a-zone-update-config.response.200.messages.source`; object, optional)
    - `pointer` (`bot-management-for-a-zone-update-config.response.200.messages.source.pointer`; string, optional)
- `success` (`bot-management-for-a-zone-update-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`bot-management-for-a-zone-update-config.response.200.result`; one of, optional)
  - every option has:
    - `ai_agents` (`<option>.ai_agents`; object, optional) — Configure blocking behavior for supported personal AI agents.
      - `anthropic_agent` (`<option>.ai_agents.anthropic_agent`; string, optional) — Action to apply to one supported personal AI agent.
        - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
      - `google_agent` (`<option>.ai_agents.google_agent`; string, optional) — Action to apply to one supported personal AI agent.
        - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
      - `instinct` (`<option>.ai_agents.instinct`; string, optional) — Action to apply to one supported personal AI agent.
        - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
      - `muse` (`<option>.ai_agents.muse`; string, optional) — Action to apply to one supported personal AI agent.
        - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
      - `openai_agent` (`<option>.ai_agents.openai_agent`; string, optional) — Action to apply to one supported personal AI agent.
        - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
    - `ai_bots_migration_opt_out` (`<option>.ai_bots_migration_opt_out`; boolean, optional, deprecated) — Deprecated temporary migration flag tracking zones opted out of AI bots managed-rule updates.
      - default: `false` · example: `false`
    - `ai_bots_protection` (`<option>.ai_bots_protection`; string, optional, deprecated) — Deprecated. Use ai_training, ai_search, and ai_user instead.
      - one of `"block"`, `"disabled"`, `"only_on_ad_pages"` · example: `"block"`
    - `ai_search` (`<option>.ai_search`; string, optional) — Configure robots.txt policy for AI search bots.
      - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"block"`
    - `ai_training` (`<option>.ai_training`; string, optional) — Configure robots.txt policy for AI model training bots.
      - one of `"disabled"`, `"disallow"`, `"block"`, `"only_on_ad_pages"` · example: `"disallow"`
    - `ai_user` (`<option>.ai_user`; string, optional) — Configure robots.txt policy for AI assistant and agent bots.
      - one of `"disabled"`, `"block"`, `"only_on_ad_pages"` · example: `"only_on_ad_pages"`
    - `bot_preference_sync_enabled` (`<option>.bot_preference_sync_enabled`; boolean, optional) — Enable Bot Preference Sync for this zone. When enabled, Cloudflare can serve robots.txt content derived from the zone's AI Search, AI User, and AI Training preferences.
      - default: `false` · example: `true`
    - `cf_robots_variant` (`<option>.cf_robots_variant`; string, optional, deprecated) — Deprecated Robots Access Control License variant used for managed robots.txt content.
      - one of `"off"`, `"policy_only"` · example: `"policy_only"`
    - `content_bots_protection` (`<option>.content_bots_protection`; string, optional) — Enable rule to block content bots. When enabled, blocks automated traffic with low bot scores, excluding safe verified bot categories. Exceptions should be managed via skip rules.
      - one of `"block"`, `"disabled"` · example: `"disabled"`
    - `crawler_protection` (`<option>.crawler_protection`; string, optional) — Enable rule to punish AI Scrapers and Crawlers via a link maze.
      - one of `"enabled"`, `"disabled"` · example: `"enabled"`
    - `enable_js` (`<option>.enable_js`; boolean, optional) — Use lightweight, invisible JavaScript detections to improve Bot Management. [Learn more about JavaScript Detections](https://developers.cloudflare.com/bots/reference/javascript-detections/).
      - example: `true`
    - `is_robots_txt_managed` (`<option>.is_robots_txt_managed`; boolean, optional, deprecated) — Deprecated. Use bot_preference_sync_enabled instead.
      - default: `false` · example: `false`
    - `jsd_api_results_enabled` (`<option>.jsd_api_results_enabled`; boolean, optional) — Whether to use JavaScript Detection results submitted through the API for this zone.
      - example: `true`
    - `using_latest_model` (`<option>.using_latest_model`; boolean, optional) — A read-only field that indicates whether the zone currently is running the latest ML model.
      - example: `true`
  - one of the following, each adding:
    - `bot-management_bot_fight_mode_config`
      - `fight_mode` (`bot-management_bot_fight_mode_config.fight_mode`; boolean, optional) — Whether to enable Bot Fight Mode.
        - example: `true`
      - `stale_zone_configuration` (`bot-management_bot_fight_mode_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
        - `optimize_wordpress` (`bot-management_bot_fight_mode_config.stale_zone_configuration.optimize_wordpress`; boolean, optional) — Indicates that the zone's wordpress optimization for SBFM is turned on.
        - `sbfm_definitely_automated` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_definitely_automated`; string, optional) — Indicates that the zone's definitely automated requests are being blocked or challenged.
        - `sbfm_likely_automated` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_likely_automated`; string, optional) — Indicates that the zone's likely automated requests are being blocked or challenged.
        - `sbfm_static_resource_protection` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_static_resource_protection`; string, optional) — Indicates that the zone's static resource protection is turned on.
        - `sbfm_verified_bots` (`bot-management_bot_fight_mode_config.stale_zone_configuration.sbfm_verified_bots`; string, optional) — Indicates that the zone's verified bot requests are being blocked.
        - `suppress_session_score` (`bot-management_bot_fight_mode_config.stale_zone_configuration.suppress_session_score`; boolean, optional) — Indicates that the zone's session score tracking is disabled.
    - `bot-management_sbfm_definitely_config`
      - `optimize_wordpress` (`bot-management_sbfm_definitely_config.optimize_wordpress`; boolean, optional) — Whether to optimize Super Bot Fight Mode protections for Wordpress.
        - example: `true`
      - `sbfm_definitely_automated` (`bot-management_sbfm_definitely_config.sbfm_definitely_automated`; string, optional) — Super Bot Fight Mode (SBFM) action to take on definitely automated requests.
        - one of `"allow"`, `"block"`, `"managed_challenge"` · example: `"allow"`
      - `sbfm_static_resource_protection` (`bot-management_sbfm_definitely_config.sbfm_static_resource_protection`; boolean, optional) — Super Bot Fight Mode (SBFM) to enable static resource protection. Enable if static resources on your application need bot protection. Note: Static resource protection can also result in legitimate traffic being blocked.
        - example: `true`
      - `sbfm_verified_bots` (`bot-management_sbfm_definitely_config.sbfm_verified_bots`; string, optional) — Super Bot Fight Mode (SBFM) action to take on verified bots requests.
        - one of `"allow"`, `"block"` · example: `"allow"`
      - `stale_zone_configuration` (`bot-management_sbfm_definitely_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
        - `fight_mode` (`bot-management_sbfm_definitely_config.stale_zone_configuration.fight_mode`; boolean, optional) — Indicates that the zone's Bot Fight Mode is turned on.
        - `sbfm_likely_automated` (`bot-management_sbfm_definitely_config.stale_zone_configuration.sbfm_likely_automated`; string, optional) — Indicates that the zone's likely automated requests are being blocked or challenged.
    - `bot-management_sbfm_likely_config`
      - `optimize_wordpress` (`bot-management_sbfm_likely_config.optimize_wordpress`; boolean, optional) — Whether to optimize Super Bot Fight Mode protections for Wordpress.
        - example: `true`
      - `sbfm_definitely_automated` (`bot-management_sbfm_likely_config.sbfm_definitely_automated`; string, optional) — Super Bot Fight Mode (SBFM) action to take on definitely automated requests.
        - one of `"allow"`, `"block"`, `"managed_challenge"` · example: `"allow"`
      - `sbfm_likely_automated` (`bot-management_sbfm_likely_config.sbfm_likely_automated`; string, optional) — Super Bot Fight Mode (SBFM) action to take on likely automated requests.
        - one of `"allow"`, `"block"`, `"managed_challenge"` · example: `"allow"`
      - `sbfm_static_resource_protection` (`bot-management_sbfm_likely_config.sbfm_static_resource_protection`; boolean, optional) — Super Bot Fight Mode (SBFM) to enable static resource protection. Enable if static resources on your application need bot protection. Note: Static resource protection can also result in legitimate traffic being blocked.
        - example: `true`
      - `sbfm_verified_bots` (`bot-management_sbfm_likely_config.sbfm_verified_bots`; string, optional) — Super Bot Fight Mode (SBFM) action to take on verified bots requests.
        - one of `"allow"`, `"block"` · example: `"allow"`
      - `stale_zone_configuration` (`bot-management_sbfm_likely_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
        - `fight_mode` (`bot-management_sbfm_likely_config.stale_zone_configuration.fight_mode`; boolean, optional) — Indicates that the zone's Bot Fight Mode is turned on.
    - `bot-management_bm_subscription_config`
      - `auto_update_model` (`bot-management_bm_subscription_config.auto_update_model`; boolean, optional) — Automatically update to the newest bot detection models created by Cloudflare as they are released. [Learn more.](https://developers.cloudflare.com/bots/reference/machine-learning-models#model-versions-and-release-notes)
        - example: `true`
      - `bm_cookie_enabled` (`bot-management_bm_subscription_config.bm_cookie_enabled`; boolean, optional) — Indicates that the bot management cookie can be placed on end user devices accessing the site. Defaults to true
        - example: `true`
      - `stale_zone_configuration` (`bot-management_bm_subscription_config.stale_zone_configuration`; object, optional) — A read-only field that shows which unauthorized settings are currently active on the zone. These settings typically result from upgrades or downgrades.
        - `fight_mode` (`bot-management_bm_subscription_config.stale_zone_configuration.fight_mode`; boolean, optional) — Indicates that the zone's Bot Fight Mode is turned on.
        - `optimize_wordpress` (`bot-management_bm_subscription_config.stale_zone_configuration.optimize_wordpress`; boolean, optional) — Indicates that the zone's wordpress optimization for SBFM is turned on.
        - `sbfm_definitely_automated` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_definitely_automated`; string, optional) — Indicates that the zone's definitely automated requests are being blocked or challenged.
        - `sbfm_likely_automated` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_likely_automated`; string, optional) — Indicates that the zone's likely automated requests are being blocked or challenged.
        - `sbfm_static_resource_protection` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_static_resource_protection`; string, optional) — Indicates that the zone's static resource protection is turned on.
        - `sbfm_verified_bots` (`bot-management_bm_subscription_config.stale_zone_configuration.sbfm_verified_bots`; string, optional) — Indicates that the zone's verified bot requests are being blocked.
      - `suppress_session_score` (`bot-management_bm_subscription_config.suppress_session_score`; boolean, optional) — Whether to disable tracking the highest bot score for a session in the Bot Management cookie.
        - example: `false`

### 4XX

Update Bot Management response failure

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

- `errors` (`bot-management-for-a-zone-update-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`bot-management-for-a-zone-update-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`bot-management-for-a-zone-update-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`bot-management-for-a-zone-update-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/bot-management/methods/update/index.md
