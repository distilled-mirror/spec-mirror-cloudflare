---
title: "Update account or zone Load Balancer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update account or zone Load Balancer

Path: API Reference › Load Balancers › Account

`PUT /{account_or_zone}/{account_or_zone_id}/load_balancers/{load_balancer_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/load_balancers/{load_balancer_id}`

Update a configured account or zone-scoped load balancer.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`account-load-balancers-update-account-load-balancer.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`account-load-balancers-update-account-load-balancer.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `load_balancer_id` (`account-load-balancers-update-account-load-balancer.path.load_balancer_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `default_pools` (`account-load-balancers-update-account-load-balancer.default_pools`; array of string, required) — A list of pool IDs ordered by their failover priority. Pools defined here are used by default, or when region_pools are not configured for a given region.
  - example: `["17b5962d775c646f3f9725cbc7a53df4","9290f38c5d07c2e2f4df57b1f61d4196","00920f38ce07c2e2f4df50b1f61d4194"]`
- `fallback_pool` (`account-load-balancers-update-account-load-balancer.fallback_pool`; string, required) — The pool ID to use when all other pools are detected as unhealthy.
- `name` (`account-load-balancers-update-account-load-balancer.name`; string, required) — The DNS hostname to associate with your Load Balancer. If this hostname already exists as a DNS record in Cloudflare's DNS, the Load Balancer will take precedence and the DNS record will not be used.
  - example: `"www.example.com"`
- `adaptive_routing` (`account-load-balancers-update-account-load-balancer.adaptive_routing`; object, optional) — Controls features that modify the routing of requests to pools and origins in response to dynamic conditions, such as during the interval between active health monitoring requests. For example, zero-downtime failover occurs immediately when an origin becomes unavailable due to HTTP 521, 522, or 523 response codes. If there is another healthy origin in the same pool, the request is retried once against this alternate origin.
  - `failover_across_pools` (`account-load-balancers-update-account-load-balancer.adaptive_routing.failover_across_pools`; boolean, optional) — Extends zero-downtime failover of requests to healthy origins from alternate pools, when no healthy alternate exists in the same pool, according to the failover order defined by traffic and origin steering. When set false (the default) zero-downtime failover will only occur between origins within the same pool. See `session_affinity_attributes` for control over when sessions are broken or reassigned.
    - default: `false` · example: `true`
- `country_pools` (`account-load-balancers-update-account-load-balancer.country_pools`; map of array\<string\>, optional) — A mapping of country codes to a list of pool IDs (ordered by their failover priority) for the given country. Any country not explicitly defined will fall back to using the corresponding region_pool mapping if it exists else to default_pools.
  - example: `{"GB":["abd90f38ced07c2e2f4df50b1f61d4194"],"US":["de90f38ced07c2e2f4df50b1f61d4194","00920f38ce07c2e2f4df50b1f61d4194"]}`
- `description` (`account-load-balancers-update-account-load-balancer.description`; string, optional) — Object description.
  - example: `"Load Balancer for www.example.com"`
- `enabled` (`account-load-balancers-update-account-load-balancer.enabled`; boolean, optional) — Whether to enable (the default) this load balancer.
  - default: `true` · example: `true`
- `location_strategy` (`account-load-balancers-update-account-load-balancer.location_strategy`; object, optional) — Controls location-based steering for non-proxied requests. See `steering_policy` to learn how steering is affected.
  - `mode` (`account-load-balancers-update-account-load-balancer.location_strategy.mode`; string, optional) — Determines the authoritative location when ECS is not preferred, does not exist in the request, or its GeoIP lookup is unsuccessful. - `"pop"`: Use the Cloudflare PoP location. - `"resolver_ip"`: Use the DNS resolver GeoIP location. If the GeoIP lookup is unsuccessful, use the Cloudflare PoP location.
    - one of `"pop"`, `"resolver_ip"` · default: `"pop"` · example: `"resolver_ip"`
  - `prefer_ecs` (`account-load-balancers-update-account-load-balancer.location_strategy.prefer_ecs`; string, optional) — Whether the EDNS Client Subnet (ECS) GeoIP should be preferred as the authoritative location. - `"always"`: Always prefer ECS. - `"never"`: Never prefer ECS. - `"proximity"`: Prefer ECS only when `steering_policy="proximity"`. - `"geo"`: Prefer ECS only when `steering_policy="geo"`.
    - one of `"always"`, `"never"`, `"proximity"`, `"geo"` · default: `"proximity"` · example: `"always"`
- `networks` (`account-load-balancers-update-account-load-balancer.networks`; array of string, optional) — List of networks where Load Balancer or Pool is enabled.
  - example: `["cloudflare","jdcloud"]`
- `pool_sets` (`account-load-balancers-update-account-load-balancer.pool_sets`; array of object, optional) — An optional list of pool sets, evaluated in array order with first match wins. Pool sets are independent from the standard steering fields (`region_pools` / `country_pools` / `pop_pools` / `default_pools` / `steering_policy` / `random_steering` / `fallback_pool` / `rules`). On a PATCH, an empty array (`pool_sets: []`) clears all pool sets, while omitting the field leaves existing pool sets unchanged.
  - `disabled` (`account-load-balancers-update-account-load-balancer.pool_sets.disabled`; boolean, optional) — Disable this specific pool set. It will no longer be evaluated.
    - default: `false`
  - `fixed_response` (`account-load-balancers-update-account-load-balancer.pool_sets.fixed_response`; object, optional) — A collection of fields used to directly respond to the client instead of routing to a pool. When supplied on a rule, that rule stops further rule evaluation.
    - `content_type` (`account-load-balancers-update-account-load-balancer.pool_sets.fixed_response.content_type`; string, optional) — The http 'Content-Type' header to include in the response.
      - maxLength: `32` · example: `"application/json"`
    - `location` (`account-load-balancers-update-account-load-balancer.pool_sets.fixed_response.location`; string, optional) — The http 'Location' header to include in the response.
      - maxLength: `2048` · example: `"www.example.com"`
    - `message_body` (`account-load-balancers-update-account-load-balancer.pool_sets.fixed_response.message_body`; string, optional) — Text to include as the http body.
      - maxLength: `1024` · example: `"Testing Hello"`
    - `status_code` (`account-load-balancers-update-account-load-balancer.pool_sets.fixed_response.status_code`; integer, optional) — The http status code to respond with.
  - `match` (`account-load-balancers-update-account-load-balancer.pool_sets.match`; object, optional) — Determines which requests a pool set applies to. Set `topology` to match by location or `default: true` to match all requests; the two are mutually exclusive. A pool set with no `match` matches all requests.
    - `default` (`account-load-balancers-update-account-load-balancer.pool_sets.match.default`; boolean, optional) — When true, matches every request. Cannot be combined with `topology`.
      - default: `false`
    - `topology` (`account-load-balancers-update-account-load-balancer.pool_sets.match.topology`; object, optional) — Matches requests by location. Set any combination of `pops`, `countries`, and `regions` (at least one is required); a request matches when its value appears in any populated list (e.g. `regions: ["WNAM"]` with `countries: ["US"]` matches a request in either WNAM or the US).
      - `countries` (`account-load-balancers-update-account-load-balancer.pool_sets.match.topology.countries`; array of string, optional) — A list of ISO 3166-1 alpha-2 country codes. Matches when the request's country is in this list.
      - `pops` (`account-load-balancers-update-account-load-balancer.pool_sets.match.topology.pops`; array of string, optional) — A list of Cloudflare PoP codes. Matches when the request's PoP is in this list.
      - `regions` (`account-load-balancers-update-account-load-balancer.pool_sets.match.topology.regions`; array of string, optional) — A list of Cloudflare region codes (e.g. `WNAM`, `ENAM`, `WEU`). Matches when the request's region is in this list.
  - `name` (`account-load-balancers-update-account-load-balancer.pool_sets.name`; string, optional) — A human-readable name for this pool set.
    - maxLength: `200` · example: `"wnam-primary"`
  - `overrides` (`account-load-balancers-update-account-load-balancer.pool_sets.overrides`; object, optional) — The behavior a pool set applies when its `match` succeeds. A strict subset of a rule's `overrides`: a pool set replaces the topology wholesale with a flat pool list (`pools`), so only the declarative pool-routing fields plus `fallback_pool` and `steering_policy` are settable. All fields are optional.
    - `fallback_pool` (`account-load-balancers-update-account-load-balancer.pool_sets.overrides.fallback_pool`; string, optional) — The pool ID to use when all other pools are detected as unhealthy.
    - `pool_default_weight` (`account-load-balancers-update-account-load-balancer.pool_sets.overrides.pool_default_weight`; number, optional) — The default weight for pools not listed in `pool_weights`. The declarative alternative to `random_steering.default_weight`; mutually exclusive with `random_steering`.
      - maximum: `1` · minimum: `0` · example: `0.2`
    - `pool_weights` (`account-load-balancers-update-account-load-balancer.pool_sets.overrides.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights, relative to the other pools. The declarative alternative to `random_steering.pool_weights`; mutually exclusive with `random_steering`.
      - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
    - `pools` (`account-load-balancers-update-account-load-balancer.pool_sets.overrides.pools`; array of string, optional) — A flat, ordered list of pool IDs to route the matched audience to. Replaces the resolved topology with exactly these pools. Mutually exclusive with `fixed_response`.
      - example: `["17b5962d775c646f3f9725cbc7a53df4"]`
    - `steering_policy` (`account-load-balancers-update-account-load-balancer.pool_sets.overrides.steering_policy`; string, optional) — Steering Policy for this load balancer. - `"off"`: Use `default_pools`. - `"geo"`: Use `region_pools`/`country_pools`/`pop_pools`. For non-proxied requests, the country for `country_pools` is determined by `location_strategy`. - `"random"`: Select a pool randomly. - `"dynamic_latency"`: Use round trip time to select the closest pool in default_pools (requires pool health checks). - `"proximity"`: Use the pools' latitude and longitude to select the closest pool using the Cloudflare PoP location for proxied requests or the location determined by `location_strategy` for non-proxied requests. - `"least_outstanding_requests"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of outstanding requests. Pools with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of open connections. Pools with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections. - `""`: Will map to `"geo"` if you use `region_pools`/`country_pools`/`pop_pools` otherwise `"off"`.
      - one of `"off"`, `"geo"`, `"random"`, `"dynamic_latency"`, `"proximity"`, `"least_outstanding_requests"`, `"least_connections"`, `""` · default: `""` · example: `"dynamic_latency"`
- `pop_pools` (`account-load-balancers-update-account-load-balancer.pop_pools`; map of array\<string\>, optional) — Enterprise only: A mapping of Cloudflare PoP identifiers to a list of pool IDs (ordered by their failover priority) for the PoP (datacenter). Any PoPs not explicitly defined will fall back to using the corresponding country_pool, then region_pool mapping if it exists else to default_pools.
  - example: `{"LAX":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"],"LHR":["abd90f38ced07c2e2f4df50b1f61d4194","f9138c5d07c2e2f4df57b1f61d4196"],"SJC":["00920f38ce07c2e2f4df50b1f61d4194"]}`
- `proxied` (`account-load-balancers-update-account-load-balancer.proxied`; boolean, optional) — Whether the hostname should be gray clouded (false) or orange clouded (true).
  - default: `false` · example: `true`
- `random_steering` (`account-load-balancers-update-account-load-balancer.random_steering`; object, optional) — Configures pool weights. - `steering_policy="random"`: A random pool is selected with probability proportional to pool weights. - `steering_policy="least_outstanding_requests"`: Use pool weights to scale each pool's outstanding requests. - `steering_policy="least_connections"`: Use pool weights to scale each pool's open connections.
  - `default_weight` (`account-load-balancers-update-account-load-balancer.random_steering.default_weight`; number, optional) — The default weight for pools in the load balancer that are not specified in the pool_weights map.
    - maximum: `1` · minimum: `0` · default: `1` · example: `0.2`
  - `pool_weights` (`account-load-balancers-update-account-load-balancer.random_steering.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights. The weight is relative to other pools in the load balancer.
    - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
- `region_pools` (`account-load-balancers-update-account-load-balancer.region_pools`; map of array\<string\>, optional) — A mapping of region codes to a list of pool IDs (ordered by their failover priority) for the given region. Any regions not explicitly defined will fall back to using default_pools.
  - example: `{"ENAM":["00920f38ce07c2e2f4df50b1f61d4194"],"WNAM":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"]}`
- `rules` (`account-load-balancers-update-account-load-balancer.rules`; array of object, optional) — BETA Field Not General Access: A list of rules for this load balancer to execute.
  - `condition` (`account-load-balancers-update-account-load-balancer.rules.condition`; string, optional) — The condition expressions to evaluate. If the condition evaluates to true, the overrides or fixed_response in this rule will be applied. An empty condition is always true. For more details on condition expressions, please see https://developers.cloudflare.com/load-balancing/understand-basics/load-balancing-rules/expressions.
    - example: `"http.request.uri.path contains \"/testing\""`
  - `disabled` (`account-load-balancers-update-account-load-balancer.rules.disabled`; boolean, optional) — Disable this specific rule. It will no longer be evaluated by this load balancer.
    - default: `false`
  - `fixed_response` (`account-load-balancers-update-account-load-balancer.rules.fixed_response`; object, optional) — A collection of fields used to directly respond to the client instead of routing to a pool. When supplied on a rule, that rule stops further rule evaluation.
    - `content_type` (`account-load-balancers-update-account-load-balancer.rules.fixed_response.content_type`; string, optional) — The http 'Content-Type' header to include in the response.
      - maxLength: `32` · example: `"application/json"`
    - `location` (`account-load-balancers-update-account-load-balancer.rules.fixed_response.location`; string, optional) — The http 'Location' header to include in the response.
      - maxLength: `2048` · example: `"www.example.com"`
    - `message_body` (`account-load-balancers-update-account-load-balancer.rules.fixed_response.message_body`; string, optional) — Text to include as the http body.
      - maxLength: `1024` · example: `"Testing Hello"`
    - `status_code` (`account-load-balancers-update-account-load-balancer.rules.fixed_response.status_code`; integer, optional) — The http status code to respond with.
  - `name` (`account-load-balancers-update-account-load-balancer.rules.name`; string, optional) — Name of this rule. Only used for human readability.
    - maxLength: `200` · example: `"route the path /testing to testing datacenter."`
  - `overrides` (`account-load-balancers-update-account-load-balancer.rules.overrides`; object, optional) — A collection of overrides to apply when this rule's condition (or a pool set's `match`) is true. All fields are optional.
    - `adaptive_routing` (`account-load-balancers-update-account-load-balancer.rules.overrides.adaptive_routing`; object, optional) — Controls features that modify the routing of requests to pools and origins in response to dynamic conditions, such as during the interval between active health monitoring requests. For example, zero-downtime failover occurs immediately when an origin becomes unavailable due to HTTP 521, 522, or 523 response codes. If there is another healthy origin in the same pool, the request is retried once against this alternate origin.
      - `failover_across_pools` (`account-load-balancers-update-account-load-balancer.rules.overrides.adaptive_routing.failover_across_pools`; boolean, optional) — Extends zero-downtime failover of requests to healthy origins from alternate pools, when no healthy alternate exists in the same pool, according to the failover order defined by traffic and origin steering. When set false (the default) zero-downtime failover will only occur between origins within the same pool. See `session_affinity_attributes` for control over when sessions are broken or reassigned.
        - default: `false` · example: `true`
    - `country_pools` (`account-load-balancers-update-account-load-balancer.rules.overrides.country_pools`; map of array\<string\>, optional) — A mapping of country codes to a list of pool IDs (ordered by their failover priority) for the given country. Any country not explicitly defined will fall back to using the corresponding region_pool mapping if it exists else to default_pools.
      - example: `{"GB":["abd90f38ced07c2e2f4df50b1f61d4194"],"US":["de90f38ced07c2e2f4df50b1f61d4194","00920f38ce07c2e2f4df50b1f61d4194"]}`
    - `default_pools` (`account-load-balancers-update-account-load-balancer.rules.overrides.default_pools`; array of string, optional) — A list of pool IDs ordered by their failover priority. Pools defined here are used by default, or when region_pools are not configured for a given region.
      - example: `["17b5962d775c646f3f9725cbc7a53df4","9290f38c5d07c2e2f4df57b1f61d4196","00920f38ce07c2e2f4df50b1f61d4194"]`
    - `fallback_pool` (`account-load-balancers-update-account-load-balancer.rules.overrides.fallback_pool`; string, optional) — The pool ID to use when all other pools are detected as unhealthy.
    - `location_strategy` (`account-load-balancers-update-account-load-balancer.rules.overrides.location_strategy`; object, optional) — Controls location-based steering for non-proxied requests. See `steering_policy` to learn how steering is affected.
      - `mode` (`account-load-balancers-update-account-load-balancer.rules.overrides.location_strategy.mode`; string, optional) — Determines the authoritative location when ECS is not preferred, does not exist in the request, or its GeoIP lookup is unsuccessful. - `"pop"`: Use the Cloudflare PoP location. - `"resolver_ip"`: Use the DNS resolver GeoIP location. If the GeoIP lookup is unsuccessful, use the Cloudflare PoP location.
        - one of `"pop"`, `"resolver_ip"` · default: `"pop"` · example: `"resolver_ip"`
      - `prefer_ecs` (`account-load-balancers-update-account-load-balancer.rules.overrides.location_strategy.prefer_ecs`; string, optional) — Whether the EDNS Client Subnet (ECS) GeoIP should be preferred as the authoritative location. - `"always"`: Always prefer ECS. - `"never"`: Never prefer ECS. - `"proximity"`: Prefer ECS only when `steering_policy="proximity"`. - `"geo"`: Prefer ECS only when `steering_policy="geo"`.
        - one of `"always"`, `"never"`, `"proximity"`, `"geo"` · default: `"proximity"` · example: `"always"`
    - `pool_default_weight` (`account-load-balancers-update-account-load-balancer.rules.overrides.pool_default_weight`; number, optional) — The default weight for pools not listed in `pool_weights`. The declarative alternative to `random_steering.default_weight`; mutually exclusive with `random_steering`.
      - maximum: `1` · minimum: `0` · example: `0.2`
    - `pool_weights` (`account-load-balancers-update-account-load-balancer.rules.overrides.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights, relative to the other pools. The declarative alternative to `random_steering.pool_weights`; mutually exclusive with `random_steering`.
      - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
    - `pools` (`account-load-balancers-update-account-load-balancer.rules.overrides.pools`; array of string, optional) — A flat, ordered list of pool IDs to route the matched audience to. Replaces the resolved topology with exactly these pools. Mutually exclusive with `fixed_response`.
      - example: `["17b5962d775c646f3f9725cbc7a53df4"]`
    - `pop_pools` (`account-load-balancers-update-account-load-balancer.rules.overrides.pop_pools`; map of array\<string\>, optional) — Enterprise only: A mapping of Cloudflare PoP identifiers to a list of pool IDs (ordered by their failover priority) for the PoP (datacenter). Any PoPs not explicitly defined will fall back to using the corresponding country_pool, then region_pool mapping if it exists else to default_pools.
      - example: `{"LAX":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"],"LHR":["abd90f38ced07c2e2f4df50b1f61d4194","f9138c5d07c2e2f4df57b1f61d4196"],"SJC":["00920f38ce07c2e2f4df50b1f61d4194"]}`
    - `random_steering` (`account-load-balancers-update-account-load-balancer.rules.overrides.random_steering`; object, optional) — Configures pool weights for a rule override. An omitted default_weight inherits the load balancer's default weight. - `steering_policy="random"`: A random pool is selected with probability proportional to pool weights. - `steering_policy="least_outstanding_requests"`: Use pool weights to scale each pool's outstanding requests. - `steering_policy="least_connections"`: Use pool weights to scale each pool's open connections.
      - `default_weight` (`account-load-balancers-update-account-load-balancer.rules.overrides.random_steering.default_weight`; number, optional) — The default weight for pools in the load balancer that are not specified in the pool_weights map. An omitted value inherits the load balancer's default weight.
        - maximum: `1` · minimum: `0` · example: `0.2`
      - `pool_weights` (`account-load-balancers-update-account-load-balancer.rules.overrides.random_steering.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights. The weight is relative to other pools in the load balancer.
        - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
    - `region_pools` (`account-load-balancers-update-account-load-balancer.rules.overrides.region_pools`; map of array\<string\>, optional) — A mapping of region codes to a list of pool IDs (ordered by their failover priority) for the given region. Any regions not explicitly defined will fall back to using default_pools.
      - example: `{"ENAM":["00920f38ce07c2e2f4df50b1f61d4194"],"WNAM":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"]}`
    - `session_affinity` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity`; string, optional) — Specifies the type of session affinity the load balancer should use unless specified as `"none"`. The supported types are: - `"cookie"`: On the first request to a proxied load balancer, a cookie is generated, encoding information of which origin the request will be forwarded to. Subsequent requests, by the same client to the same load balancer, will be sent to the origin server the cookie encodes, for the duration of the cookie and as long as the origin server remains healthy. If the cookie has expired or the origin server is unhealthy, then a new origin server is calculated and used. - `"ip_cookie"`: Behaves the same as `"cookie"` except the initial origin selection is stable and based on the client's ip address. - `"header"`: On the first request to a proxied load balancer, a session key based on the configured HTTP headers (see `session_affinity_attributes.headers`) is generated, encoding the request headers used for storing in the load balancer session state which origin the request will be forwarded to. Subsequent requests to the load balancer with the same headers will be sent to the same origin server, for the duration of the session and as long as the origin server remains healthy. If the session has been idle for the duration of `session_affinity_ttl` seconds or the origin server is unhealthy, then a new origin server is calculated and used. See `headers` in `session_affinity_attributes` for additional required configuration.
      - one of `"none"`, `"cookie"`, `"ip_cookie"`, `"header"` · default: `"none"` · example: `"cookie"`
    - `session_affinity_attributes` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_attributes`; object, optional) — Configures attributes for session affinity.
      - `drain_duration` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_attributes.drain_duration`; number, optional) — Configures the drain duration in seconds. This field is only used when session affinity is enabled on the load balancer.
        - example: `100`
      - `headers` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_attributes.headers`; array of string, optional) — Configures the names of HTTP headers to base session affinity on when header `session_affinity` is enabled. At least one HTTP header name must be provided. To specify the exact cookies to be used, include an item in the following format: `"cookie:<cookie-name-1>,<cookie-name-2>"` (example) where everything after the colon is a comma-separated list of cookie names. Providing only `"cookie"` will result in all cookies being used. The default max number of HTTP header names that can be provided depends on your plan: 5 for Enterprise, 1 for all other plans.
        - maxLength: `100` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$` · default: `[]`
      - `require_all_headers` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_attributes.require_all_headers`; boolean, optional) — When header `session_affinity` is enabled, this option can be used to specify how HTTP headers on load balancing requests will be used. The supported values are: - `"true"`: Load balancing requests must contain *all* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created. - `"false"`: Load balancing requests must contain *at least one* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created.
        - default: `false`
      - `samesite` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_attributes.samesite`; string, optional) — Configures the SameSite attribute on session affinity cookie. Value "Auto" will be translated to "Lax" or "None" depending if Always Use HTTPS is enabled. Note: when using value "None", the secure attribute can not be set to "Never".
        - one of `"Auto"`, `"Lax"`, `"None"`, `"Strict"` · default: `"Auto"` · example: `"Auto"`
      - `secure` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_attributes.secure`; string, optional) — Configures the Secure attribute on session affinity cookie. Value "Always" indicates the Secure attribute will be set in the Set-Cookie header, "Never" indicates the Secure attribute will not be set, and "Auto" will set the Secure attribute depending if Always Use HTTPS is enabled.
        - one of `"Auto"`, `"Always"`, `"Never"` · default: `"Auto"` · example: `"Auto"`
      - `zero_downtime_failover` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_attributes.zero_downtime_failover`; string, optional) — Configures the zero-downtime failover between origins within a pool when session affinity is enabled. This feature is currently incompatible with Argo, Tiered Cache, and Bandwidth Alliance. The supported values are: - `"none"`: No failover takes place for sessions pinned to the origin (default). - `"temporary"`: Traffic will be sent to another other healthy origin until the originally pinned origin is available; note that this can potentially result in heavy origin flapping. - `"sticky"`: The session affinity cookie is updated and subsequent requests are sent to the new origin. Note: Zero-downtime failover with sticky sessions is currently not supported for session affinity by header.
        - one of `"none"`, `"temporary"`, `"sticky"` · default: `"none"` · example: `"sticky"`
    - `session_affinity_ttl` (`account-load-balancers-update-account-load-balancer.rules.overrides.session_affinity_ttl`; number, optional) — Time, in seconds, until a client's session expires after being created. Once the expiry time has been reached, subsequent requests may get sent to a different origin server. The accepted ranges per `session_affinity` policy are: - `"cookie"` / `"ip_cookie"`: The current default of 23 hours will be used unless explicitly set. The accepted range of values is between [1800, 604800]. - `"header"`: The current default of 1800 seconds will be used unless explicitly set. The accepted range of values is between [30, 3600]. Note: With session affinity by header, sessions only expire after they haven't been used for the number of seconds specified.
      - example: `1800`
    - `steering_policy` (`account-load-balancers-update-account-load-balancer.rules.overrides.steering_policy`; string, optional) — Steering Policy for this load balancer. - `"off"`: Use `default_pools`. - `"geo"`: Use `region_pools`/`country_pools`/`pop_pools`. For non-proxied requests, the country for `country_pools` is determined by `location_strategy`. - `"random"`: Select a pool randomly. - `"dynamic_latency"`: Use round trip time to select the closest pool in default_pools (requires pool health checks). - `"proximity"`: Use the pools' latitude and longitude to select the closest pool using the Cloudflare PoP location for proxied requests or the location determined by `location_strategy` for non-proxied requests. - `"least_outstanding_requests"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of outstanding requests. Pools with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of open connections. Pools with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections. - `""`: Will map to `"geo"` if you use `region_pools`/`country_pools`/`pop_pools` otherwise `"off"`.
      - one of `"off"`, `"geo"`, `"random"`, `"dynamic_latency"`, `"proximity"`, `"least_outstanding_requests"`, `"least_connections"`, `""` · default: `""` · example: `"dynamic_latency"`
    - `ttl` (`account-load-balancers-update-account-load-balancer.rules.overrides.ttl`; number, optional) — Time to live (TTL) of the DNS entry for the IP address returned by this load balancer. This only applies to gray-clouded (unproxied) load balancers.
      - example: `30`
  - `priority` (`account-load-balancers-update-account-load-balancer.rules.priority`; integer, optional) — The order in which rules should be executed in relation to each other. Lower values are executed first. Values do not need to be sequential. If all priorities are omitted or zero, the API assigns priorities based on the array order of the rules field.
    - minimum: `0`
  - `terminates` (`account-load-balancers-update-account-load-balancer.rules.terminates`; boolean, optional) — If this rule's condition is true, this causes rule evaluation to stop after processing this rule.
- `session_affinity` (`account-load-balancers-update-account-load-balancer.session_affinity`; string, optional) — Specifies the type of session affinity the load balancer should use unless specified as `"none"`. The supported types are: - `"cookie"`: On the first request to a proxied load balancer, a cookie is generated, encoding information of which origin the request will be forwarded to. Subsequent requests, by the same client to the same load balancer, will be sent to the origin server the cookie encodes, for the duration of the cookie and as long as the origin server remains healthy. If the cookie has expired or the origin server is unhealthy, then a new origin server is calculated and used. - `"ip_cookie"`: Behaves the same as `"cookie"` except the initial origin selection is stable and based on the client's ip address. - `"header"`: On the first request to a proxied load balancer, a session key based on the configured HTTP headers (see `session_affinity_attributes.headers`) is generated, encoding the request headers used for storing in the load balancer session state which origin the request will be forwarded to. Subsequent requests to the load balancer with the same headers will be sent to the same origin server, for the duration of the session and as long as the origin server remains healthy. If the session has been idle for the duration of `session_affinity_ttl` seconds or the origin server is unhealthy, then a new origin server is calculated and used. See `headers` in `session_affinity_attributes` for additional required configuration.
  - one of `"none"`, `"cookie"`, `"ip_cookie"`, `"header"` · default: `"none"` · example: `"cookie"`
- `session_affinity_attributes` (`account-load-balancers-update-account-load-balancer.session_affinity_attributes`; object, optional) — Configures attributes for session affinity.
  - `drain_duration` (`account-load-balancers-update-account-load-balancer.session_affinity_attributes.drain_duration`; number, optional) — Configures the drain duration in seconds. This field is only used when session affinity is enabled on the load balancer.
    - example: `100`
  - `headers` (`account-load-balancers-update-account-load-balancer.session_affinity_attributes.headers`; array of string, optional) — Configures the names of HTTP headers to base session affinity on when header `session_affinity` is enabled. At least one HTTP header name must be provided. To specify the exact cookies to be used, include an item in the following format: `"cookie:<cookie-name-1>,<cookie-name-2>"` (example) where everything after the colon is a comma-separated list of cookie names. Providing only `"cookie"` will result in all cookies being used. The default max number of HTTP header names that can be provided depends on your plan: 5 for Enterprise, 1 for all other plans.
    - maxLength: `100` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$` · default: `[]`
  - `require_all_headers` (`account-load-balancers-update-account-load-balancer.session_affinity_attributes.require_all_headers`; boolean, optional) — When header `session_affinity` is enabled, this option can be used to specify how HTTP headers on load balancing requests will be used. The supported values are: - `"true"`: Load balancing requests must contain *all* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created. - `"false"`: Load balancing requests must contain *at least one* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created.
    - default: `false`
  - `samesite` (`account-load-balancers-update-account-load-balancer.session_affinity_attributes.samesite`; string, optional) — Configures the SameSite attribute on session affinity cookie. Value "Auto" will be translated to "Lax" or "None" depending if Always Use HTTPS is enabled. Note: when using value "None", the secure attribute can not be set to "Never".
    - one of `"Auto"`, `"Lax"`, `"None"`, `"Strict"` · default: `"Auto"` · example: `"Auto"`
  - `secure` (`account-load-balancers-update-account-load-balancer.session_affinity_attributes.secure`; string, optional) — Configures the Secure attribute on session affinity cookie. Value "Always" indicates the Secure attribute will be set in the Set-Cookie header, "Never" indicates the Secure attribute will not be set, and "Auto" will set the Secure attribute depending if Always Use HTTPS is enabled.
    - one of `"Auto"`, `"Always"`, `"Never"` · default: `"Auto"` · example: `"Auto"`
  - `zero_downtime_failover` (`account-load-balancers-update-account-load-balancer.session_affinity_attributes.zero_downtime_failover`; string, optional) — Configures the zero-downtime failover between origins within a pool when session affinity is enabled. This feature is currently incompatible with Argo, Tiered Cache, and Bandwidth Alliance. The supported values are: - `"none"`: No failover takes place for sessions pinned to the origin (default). - `"temporary"`: Traffic will be sent to another other healthy origin until the originally pinned origin is available; note that this can potentially result in heavy origin flapping. - `"sticky"`: The session affinity cookie is updated and subsequent requests are sent to the new origin. Note: Zero-downtime failover with sticky sessions is currently not supported for session affinity by header.
    - one of `"none"`, `"temporary"`, `"sticky"` · default: `"none"` · example: `"sticky"`
- `session_affinity_ttl` (`account-load-balancers-update-account-load-balancer.session_affinity_ttl`; number, optional) — Time, in seconds, until a client's session expires after being created. Once the expiry time has been reached, subsequent requests may get sent to a different origin server. The accepted ranges per `session_affinity` policy are: - `"cookie"` / `"ip_cookie"`: The current default of 23 hours will be used unless explicitly set. The accepted range of values is between [1800, 604800]. - `"header"`: The current default of 1800 seconds will be used unless explicitly set. The accepted range of values is between [30, 3600]. Note: With session affinity by header, sessions only expire after they haven't been used for the number of seconds specified.
  - example: `1800`
- `steering_policy` (`account-load-balancers-update-account-load-balancer.steering_policy`; string, optional) — Steering Policy for this load balancer. - `"off"`: Use `default_pools`. - `"geo"`: Use `region_pools`/`country_pools`/`pop_pools`. For non-proxied requests, the country for `country_pools` is determined by `location_strategy`. - `"random"`: Select a pool randomly. - `"dynamic_latency"`: Use round trip time to select the closest pool in default_pools (requires pool health checks). - `"proximity"`: Use the pools' latitude and longitude to select the closest pool using the Cloudflare PoP location for proxied requests or the location determined by `location_strategy` for non-proxied requests. - `"least_outstanding_requests"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of outstanding requests. Pools with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of open connections. Pools with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections. - `""`: Will map to `"geo"` if you use `region_pools`/`country_pools`/`pop_pools` otherwise `"off"`.
  - one of `"off"`, `"geo"`, `"random"`, `"dynamic_latency"`, `"proximity"`, `"least_outstanding_requests"`, `"least_connections"`, `""` · default: `""` · example: `"dynamic_latency"`
- `ttl` (`account-load-balancers-update-account-load-balancer.ttl`; number, optional) — Time to live (TTL) of the DNS entry for the IP address returned by this load balancer. This only applies to gray-clouded (unproxied) load balancers.
  - example: `30`

## Example request

```json
{
  "adaptive_routing": {
    "failover_across_pools": true
  },
  "country_pools": {
    "GB": [
      "abd90f38ced07c2e2f4df50b1f61d4194"
    ],
    "US": [
      "de90f38ced07c2e2f4df50b1f61d4194",
      "00920f38ce07c2e2f4df50b1f61d4194"
    ]
  },
  "default_pools": [
    "17b5962d775c646f3f9725cbc7a53df4",
    "9290f38c5d07c2e2f4df57b1f61d4196",
    "00920f38ce07c2e2f4df50b1f61d4194"
  ],
  "description": "Load Balancer for www.example.com",
  "enabled": true,
  "fallback_pool": "string",
  "location_strategy": {
    "mode": "resolver_ip",
    "prefer_ecs": "always"
  },
  "name": "www.example.com",
  "networks": [
    "cloudflare",
    "jdcloud"
  ],
  "pool_sets": [
    {
      "match": {
        "topology": {
          "regions": [
            "WNAM"
          ]
        }
      },
      "name": "wnam-primary",
      "overrides": {
        "fallback_pool": "9290f38c5d07c2e2f4df57b1f61d4196",
        "pools": [
          "17b5962d775c646f3f9725cbc7a53df4"
        ],
        "steering_policy": "random"
      }
    }
  ],
  "pop_pools": {
    "LAX": [
      "de90f38ced07c2e2f4df50b1f61d4194",
      "9290f38c5d07c2e2f4df57b1f61d4196"
    ],
    "LHR": [
      "abd90f38ced07c2e2f4df50b1f61d4194",
      "f9138c5d07c2e2f4df57b1f61d4196"
    ],
    "SJC": [
      "00920f38ce07c2e2f4df50b1f61d4194"
    ]
  },
  "proxied": true,
  "random_steering": {
    "default_weight": 0.2,
    "pool_weights": {
      "9290f38c5d07c2e2f4df57b1f61d4196": 0.5,
      "de90f38ced07c2e2f4df50b1f61d4194": 0.3
    }
  },
  "region_pools": {
    "ENAM": [
      "00920f38ce07c2e2f4df50b1f61d4194"
    ],
    "WNAM": [
      "de90f38ced07c2e2f4df50b1f61d4194",
      "9290f38c5d07c2e2f4df57b1f61d4196"
    ]
  },
  "rules": [
    {
      "condition": "http.request.uri.path contains \"/testing\"",
      "disabled": false,
      "fixed_response": {
        "content_type": "application/json",
        "location": "www.example.com",
        "message_body": "Testing Hello",
        "status_code": 0
      },
      "name": "route the path /testing to testing datacenter.",
      "overrides": {
        "adaptive_routing": {
          "failover_across_pools": true
        },
        "country_pools": {
          "GB": [
            "abd90f38ced07c2e2f4df50b1f61d4194"
          ],
          "US": [
            "de90f38ced07c2e2f4df50b1f61d4194",
            "00920f38ce07c2e2f4df50b1f61d4194"
          ]
        },
        "default_pools": [
          "17b5962d775c646f3f9725cbc7a53df4",
          "9290f38c5d07c2e2f4df57b1f61d4196",
          "00920f38ce07c2e2f4df50b1f61d4194"
        ],
        "fallback_pool": "string",
        "location_strategy": {
          "mode": "resolver_ip",
          "prefer_ecs": "always"
        },
        "pool_default_weight": 0.2,
        "pool_weights": {
          "9290f38c5d07c2e2f4df57b1f61d4196": 0.5,
          "de90f38ced07c2e2f4df50b1f61d4194": 0.3
        },
        "pools": [
          "17b5962d775c646f3f9725cbc7a53df4"
        ],
        "pop_pools": {
          "LAX": [
            "de90f38ced07c2e2f4df50b1f61d4194",
            "9290f38c5d07c2e2f4df57b1f61d4196"
          ],
          "LHR": [
            "abd90f38ced07c2e2f4df50b1f61d4194",
            "f9138c5d07c2e2f4df57b1f61d4196"
          ],
          "SJC": [
            "00920f38ce07c2e2f4df50b1f61d4194"
          ]
        },
        "random_steering": {
          "default_weight": 0.2,
          "pool_weights": {
            "9290f38c5d07c2e2f4df57b1f61d4196": 0.5,
            "de90f38ced07c2e2f4df50b1f61d4194": 0.3
          }
        },
        "region_pools": {
          "ENAM": [
            "00920f38ce07c2e2f4df50b1f61d4194"
          ],
          "WNAM": [
            "de90f38ced07c2e2f4df50b1f61d4194",
            "9290f38c5d07c2e2f4df57b1f61d4196"
          ]
        },
        "session_affinity": "cookie",
        "session_affinity_attributes": {
          "drain_duration": 100,
          "headers": [],
          "require_all_headers": false,
          "samesite": "Auto",
          "secure": "Auto",
          "zero_downtime_failover": "sticky"
        },
        "session_affinity_ttl": 1800,
        "steering_policy": "dynamic_latency",
        "ttl": 30
      },
      "priority": 0,
      "terminates": true
    }
  ],
  "session_affinity": "cookie",
  "session_affinity_attributes": {
    "drain_duration": 100,
    "headers": [],
    "require_all_headers": false,
    "samesite": "Auto",
    "secure": "Auto",
    "zero_downtime_failover": "sticky"
  },
  "session_affinity_ttl": 1800,
  "steering_policy": "dynamic_latency",
  "ttl": 30
}
```

## Code samples

### cf CLI

```cf
cf load-balancers account update <load-balancer-id> \
    --default-pools <default-pools> \
    --fallback-pool <fallback-pool> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/load_balancers/$LOAD_BALANCER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"default_pools":["17b5962d775c646f3f9725cbc7a53df4","9290f38c5d07c2e2f4df57b1f61d4196","00920f38ce07c2e2f4df50b1f61d4194"],"fallback_pool":"<fallback_pool>","name":"www.example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const loadBalancer = await client.loadBalancers.update('699d98642c564d2e855e9661899b7252', {
  default_pools: [
    '17b5962d775c646f3f9725cbc7a53df4',
    '9290f38c5d07c2e2f4df57b1f61d4196',
    '00920f38ce07c2e2f4df50b1f61d4194',
  ],
  fallback_pool: 'fallback_pool',
  name: 'www.example.com',
  account_id: 'account_id',
});

console.log(loadBalancer.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
load_balancer = client.load_balancers.update(
    load_balancer_id="699d98642c564d2e855e9661899b7252",
    default_pools=["17b5962d775c646f3f9725cbc7a53df4", "9290f38c5d07c2e2f4df57b1f61d4196", "00920f38ce07c2e2f4df50b1f61d4194"],
    fallback_pool="fallback_pool",
    name="www.example.com",
    account_id="account_id",
)
print(load_balancer.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/load_balancers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  loadBalancer, err := client.LoadBalancers.Update(
    context.TODO(),
    "699d98642c564d2e855e9661899b7252",
    load_balancers.LoadBalancerUpdateParams{
      DefaultPools: cloudflare.F([]load_balancers.DefaultPoolsParam{"17b5962d775c646f3f9725cbc7a53df4", "9290f38c5d07c2e2f4df57b1f61d4196", "00920f38ce07c2e2f4df50b1f61d4194"}),
      FallbackPool: cloudflare.F("fallback_pool"),
      Name: cloudflare.F("www.example.com"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", loadBalancer.ID)
}

```

### Terraform

```terraform
resource "cloudflare_load_balancer" "example_load_balancer" {
  default_pools = ["17b5962d775c646f3f9725cbc7a53df4", "9290f38c5d07c2e2f4df57b1f61d4196", "00920f38ce07c2e2f4df50b1f61d4194"]
  fallback_pool = "fallback_pool"
  name = "www.example.com"
  zone_id = "zone_id"
  adaptive_routing = {
    failover_across_pools = true
  }
  country_pools = {
    GB = ["abd90f38ced07c2e2f4df50b1f61d4194"]
    US = ["de90f38ced07c2e2f4df50b1f61d4194", "00920f38ce07c2e2f4df50b1f61d4194"]
  }
  description = "Load Balancer for www.example.com"
  enabled = true
  location_strategy = {
    mode = "resolver_ip"
    prefer_ecs = "always"
  }
  networks = ["cloudflare", "jdcloud"]
  pool_sets = [{
    disabled = true
    fixed_response = {
      content_type = "application/json"
      location = "www.example.com"
      message_body = "Testing Hello"
      status_code = 0
    }
    match = {
      default = true
      topology = {
        countries = ["string"]
        pops = ["string"]
        regions = ["WNAM"]
      }
    }
    name = "wnam-primary"
    overrides = {
      fallback_pool = "9290f38c5d07c2e2f4df57b1f61d4196"
      pool_default_weight = 0.2
      pool_weights = {
        "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
        de90f38ced07c2e2f4df50b1f61d4194 = 0.3
      }
      pools = ["17b5962d775c646f3f9725cbc7a53df4"]
      steering_policy = "random"
    }
  }]
  pop_pools = {
    LAX = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
    LHR = ["abd90f38ced07c2e2f4df50b1f61d4194", "f9138c5d07c2e2f4df57b1f61d4196"]
    SJC = ["00920f38ce07c2e2f4df50b1f61d4194"]
  }
  proxied = true
  random_steering = {
    default_weight = 0.2
    pool_weights = {
      "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
      de90f38ced07c2e2f4df50b1f61d4194 = 0.3
    }
  }
  region_pools = {
    ENAM = ["00920f38ce07c2e2f4df50b1f61d4194"]
    WNAM = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
  }
  rules = [{
    condition = "http.request.uri.path contains \"/testing\""
    disabled = true
    fixed_response = {
      content_type = "application/json"
      location = "www.example.com"
      message_body = "Testing Hello"
      status_code = 0
    }
    name = "route the path /testing to testing datacenter."
    overrides = {
      adaptive_routing = {
        failover_across_pools = true
      }
      country_pools = {
        GB = ["abd90f38ced07c2e2f4df50b1f61d4194"]
        US = ["de90f38ced07c2e2f4df50b1f61d4194", "00920f38ce07c2e2f4df50b1f61d4194"]
      }
      default_pools = ["17b5962d775c646f3f9725cbc7a53df4", "9290f38c5d07c2e2f4df57b1f61d4196", "00920f38ce07c2e2f4df50b1f61d4194"]
      fallback_pool = "fallback_pool"
      location_strategy = {
        mode = "resolver_ip"
        prefer_ecs = "always"
      }
      pool_default_weight = 0.2
      pool_weights = {
        "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
        de90f38ced07c2e2f4df50b1f61d4194 = 0.3
      }
      pools = ["17b5962d775c646f3f9725cbc7a53df4"]
      pop_pools = {
        LAX = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
        LHR = ["abd90f38ced07c2e2f4df50b1f61d4194", "f9138c5d07c2e2f4df57b1f61d4196"]
        SJC = ["00920f38ce07c2e2f4df50b1f61d4194"]
      }
      random_steering = {
        default_weight = 0.2
        pool_weights = {
          "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
          de90f38ced07c2e2f4df50b1f61d4194 = 0.3
        }
      }
      region_pools = {
        ENAM = ["00920f38ce07c2e2f4df50b1f61d4194"]
        WNAM = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
      }
      session_affinity = "cookie"
      session_affinity_attributes = {
        drain_duration = 100
        headers = ["x"]
        require_all_headers = true
        samesite = "Auto"
        secure = "Auto"
        zero_downtime_failover = "sticky"
      }
      session_affinity_ttl = 1800
      steering_policy = "dynamic_latency"
      ttl = 30
    }
    priority = 0
    terminates = true
  }]
  session_affinity = "cookie"
  session_affinity_attributes = {
    drain_duration = 100
    headers = ["x"]
    require_all_headers = true
    samesite = "Auto"
    secure = "Auto"
    zero_downtime_failover = "sticky"
  }
  session_affinity_ttl = 1800
  steering_policy = "dynamic_latency"
  ttl = 30
}

# Import an existing cloudflare_load_balancer:
# terraform import cloudflare_load_balancer.example '<zone_id>/<load_balancer_id>'
```

## Responses

### 200

Update account or zone Load Balancer response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "adaptive_routing": {
      "failover_across_pools": true
    },
    "country_pools": {
      "GB": [
        "abd90f38ced07c2e2f4df50b1f61d4194"
      ],
      "US": [
        "de90f38ced07c2e2f4df50b1f61d4194",
        "00920f38ce07c2e2f4df50b1f61d4194"
      ]
    },
    "created_on": "2014-01-01T05:20:00.12345Z",
    "default_pools": [
      "17b5962d775c646f3f9725cbc7a53df4",
      "9290f38c5d07c2e2f4df57b1f61d4196",
      "00920f38ce07c2e2f4df50b1f61d4194"
    ],
    "description": "Load Balancer for www.example.com",
    "enabled": true,
    "fallback_pool": "string",
    "id": "699d98642c564d2e855e9661899b7252",
    "location_strategy": {
      "mode": "resolver_ip",
      "prefer_ecs": "always"
    },
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "name": "www.example.com",
    "networks": [
      "cloudflare",
      "jdcloud"
    ],
    "pool_sets": [
      {
        "match": {
          "topology": {
            "regions": [
              "WNAM"
            ]
          }
        },
        "name": "wnam-primary",
        "overrides": {
          "fallback_pool": "9290f38c5d07c2e2f4df57b1f61d4196",
          "pools": [
            "17b5962d775c646f3f9725cbc7a53df4"
          ],
          "steering_policy": "random"
        }
      }
    ],
    "pop_pools": {
      "LAX": [
        "de90f38ced07c2e2f4df50b1f61d4194",
        "9290f38c5d07c2e2f4df57b1f61d4196"
      ],
      "LHR": [
        "abd90f38ced07c2e2f4df50b1f61d4194",
        "f9138c5d07c2e2f4df57b1f61d4196"
      ],
      "SJC": [
        "00920f38ce07c2e2f4df50b1f61d4194"
      ]
    },
    "proxied": true,
    "random_steering": {
      "default_weight": 0.2,
      "pool_weights": {
        "9290f38c5d07c2e2f4df57b1f61d4196": 0.5,
        "de90f38ced07c2e2f4df50b1f61d4194": 0.3
      }
    },
    "region_pools": {
      "ENAM": [
        "00920f38ce07c2e2f4df50b1f61d4194"
      ],
      "WNAM": [
        "de90f38ced07c2e2f4df50b1f61d4194",
        "9290f38c5d07c2e2f4df57b1f61d4196"
      ]
    },
    "rules": [
      {
        "condition": "http.request.uri.path contains \"/testing\"",
        "disabled": false,
        "fixed_response": {
          "content_type": "application/json",
          "location": "www.example.com",
          "message_body": "Testing Hello",
          "status_code": 0
        },
        "name": "route the path /testing to testing datacenter.",
        "overrides": {
          "adaptive_routing": {
            "failover_across_pools": true
          },
          "country_pools": {
            "GB": [
              "abd90f38ced07c2e2f4df50b1f61d4194"
            ],
            "US": [
              "de90f38ced07c2e2f4df50b1f61d4194",
              "00920f38ce07c2e2f4df50b1f61d4194"
            ]
          },
          "default_pools": [
            "17b5962d775c646f3f9725cbc7a53df4",
            "9290f38c5d07c2e2f4df57b1f61d4196",
            "00920f38ce07c2e2f4df50b1f61d4194"
          ],
          "fallback_pool": "string",
          "location_strategy": {
            "mode": "resolver_ip",
            "prefer_ecs": "always"
          },
          "pool_default_weight": 0.2,
          "pool_weights": {
            "9290f38c5d07c2e2f4df57b1f61d4196": 0.5,
            "de90f38ced07c2e2f4df50b1f61d4194": 0.3
          },
          "pools": [
            "17b5962d775c646f3f9725cbc7a53df4"
          ],
          "pop_pools": {
            "LAX": [
              "de90f38ced07c2e2f4df50b1f61d4194",
              "9290f38c5d07c2e2f4df57b1f61d4196"
            ],
            "LHR": [
              "abd90f38ced07c2e2f4df50b1f61d4194",
              "f9138c5d07c2e2f4df57b1f61d4196"
            ],
            "SJC": [
              "00920f38ce07c2e2f4df50b1f61d4194"
            ]
          },
          "random_steering": {
            "default_weight": 0.2,
            "pool_weights": {
              "9290f38c5d07c2e2f4df57b1f61d4196": 0.5,
              "de90f38ced07c2e2f4df50b1f61d4194": 0.3
            }
          },
          "region_pools": {
            "ENAM": [
              "00920f38ce07c2e2f4df50b1f61d4194"
            ],
            "WNAM": [
              "de90f38ced07c2e2f4df50b1f61d4194",
              "9290f38c5d07c2e2f4df57b1f61d4196"
            ]
          },
          "session_affinity": "cookie",
          "session_affinity_attributes": {
            "drain_duration": 100,
            "headers": [],
            "require_all_headers": false,
            "samesite": "Auto",
            "secure": "Auto",
            "zero_downtime_failover": "sticky"
          },
          "session_affinity_ttl": 1800,
          "steering_policy": "dynamic_latency",
          "ttl": 30
        },
        "priority": 0,
        "terminates": true
      }
    ],
    "session_affinity": "cookie",
    "session_affinity_attributes": {
      "drain_duration": 100,
      "headers": [],
      "require_all_headers": false,
      "samesite": "Auto",
      "secure": "Auto",
      "zero_downtime_failover": "sticky"
    },
    "session_affinity_ttl": 1800,
    "steering_policy": "dynamic_latency",
    "ttl": 30,
    "zone_name": "example.com"
  }
}
```

- `errors` (`account-load-balancers-update-account-load-balancer.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancers-update-account-load-balancer.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancers-update-account-load-balancer.response.200.errors.message`; string, required)
- `messages` (`account-load-balancers-update-account-load-balancer.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancers-update-account-load-balancer.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancers-update-account-load-balancer.response.200.messages.message`; string, required)
- `success` (`account-load-balancers-update-account-load-balancer.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancers-update-account-load-balancer.response.200.result`; object, required)
  - `adaptive_routing` (`account-load-balancers-update-account-load-balancer.response.200.result.adaptive_routing`; object, optional) — Controls features that modify the routing of requests to pools and origins in response to dynamic conditions, such as during the interval between active health monitoring requests. For example, zero-downtime failover occurs immediately when an origin becomes unavailable due to HTTP 521, 522, or 523 response codes. If there is another healthy origin in the same pool, the request is retried once against this alternate origin.
    - `failover_across_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.adaptive_routing.failover_across_pools`; boolean, optional) — Extends zero-downtime failover of requests to healthy origins from alternate pools, when no healthy alternate exists in the same pool, according to the failover order defined by traffic and origin steering. When set false (the default) zero-downtime failover will only occur between origins within the same pool. See `session_affinity_attributes` for control over when sessions are broken or reassigned.
      - default: `false` · example: `true`
  - `country_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.country_pools`; map of array\<string\>, optional) — A mapping of country codes to a list of pool IDs (ordered by their failover priority) for the given country. Any country not explicitly defined will fall back to using the corresponding region_pool mapping if it exists else to default_pools.
    - example: `{"GB":["abd90f38ced07c2e2f4df50b1f61d4194"],"US":["de90f38ced07c2e2f4df50b1f61d4194","00920f38ce07c2e2f4df50b1f61d4194"]}`
  - `created_on` (`account-load-balancers-update-account-load-balancer.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `default_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.default_pools`; array of string, optional) — A list of pool IDs ordered by their failover priority. Pools defined here are used by default, or when region_pools are not configured for a given region.
    - example: `["17b5962d775c646f3f9725cbc7a53df4","9290f38c5d07c2e2f4df57b1f61d4196","00920f38ce07c2e2f4df50b1f61d4194"]`
  - `description` (`account-load-balancers-update-account-load-balancer.response.200.result.description`; string, optional) — Object description.
    - example: `"Load Balancer for www.example.com"`
  - `enabled` (`account-load-balancers-update-account-load-balancer.response.200.result.enabled`; boolean, optional) — Whether to enable (the default) this load balancer.
    - default: `true` · example: `true`
  - `fallback_pool` (`account-load-balancers-update-account-load-balancer.response.200.result.fallback_pool`; string, optional) — The pool ID to use when all other pools are detected as unhealthy.
  - `id` (`account-load-balancers-update-account-load-balancer.response.200.result.id`; string, optional)
    - example: `"699d98642c564d2e855e9661899b7252"`
  - `location_strategy` (`account-load-balancers-update-account-load-balancer.response.200.result.location_strategy`; object, optional) — Controls location-based steering for non-proxied requests. See `steering_policy` to learn how steering is affected.
    - `mode` (`account-load-balancers-update-account-load-balancer.response.200.result.location_strategy.mode`; string, optional) — Determines the authoritative location when ECS is not preferred, does not exist in the request, or its GeoIP lookup is unsuccessful. - `"pop"`: Use the Cloudflare PoP location. - `"resolver_ip"`: Use the DNS resolver GeoIP location. If the GeoIP lookup is unsuccessful, use the Cloudflare PoP location.
      - one of `"pop"`, `"resolver_ip"` · default: `"pop"` · example: `"resolver_ip"`
    - `prefer_ecs` (`account-load-balancers-update-account-load-balancer.response.200.result.location_strategy.prefer_ecs`; string, optional) — Whether the EDNS Client Subnet (ECS) GeoIP should be preferred as the authoritative location. - `"always"`: Always prefer ECS. - `"never"`: Never prefer ECS. - `"proximity"`: Prefer ECS only when `steering_policy="proximity"`. - `"geo"`: Prefer ECS only when `steering_policy="geo"`.
      - one of `"always"`, `"never"`, `"proximity"`, `"geo"` · default: `"proximity"` · example: `"always"`
  - `modified_on` (`account-load-balancers-update-account-load-balancer.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`account-load-balancers-update-account-load-balancer.response.200.result.name`; string, optional) — The DNS hostname to associate with your Load Balancer. If this hostname already exists as a DNS record in Cloudflare's DNS, the Load Balancer will take precedence and the DNS record will not be used.
    - example: `"www.example.com"`
  - `networks` (`account-load-balancers-update-account-load-balancer.response.200.result.networks`; array of string, optional) — List of networks where Load Balancer or Pool is enabled.
    - example: `["cloudflare","jdcloud"]`
  - `pool_sets` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets`; array of object, optional) — An optional list of pool sets, evaluated in array order with first match wins. Pool sets are independent from the standard steering fields (`region_pools` / `country_pools` / `pop_pools` / `default_pools` / `steering_policy` / `random_steering` / `fallback_pool` / `rules`). On a PATCH, an empty array (`pool_sets: []`) clears all pool sets, while omitting the field leaves existing pool sets unchanged.
    - `disabled` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.disabled`; boolean, optional) — Disable this specific pool set. It will no longer be evaluated.
      - default: `false`
    - `fixed_response` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.fixed_response`; object, optional) — A collection of fields used to directly respond to the client instead of routing to a pool. When supplied on a rule, that rule stops further rule evaluation.
      - `content_type` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.fixed_response.content_type`; string, optional) — The http 'Content-Type' header to include in the response.
        - maxLength: `32` · example: `"application/json"`
      - `location` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.fixed_response.location`; string, optional) — The http 'Location' header to include in the response.
        - maxLength: `2048` · example: `"www.example.com"`
      - `message_body` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.fixed_response.message_body`; string, optional) — Text to include as the http body.
        - maxLength: `1024` · example: `"Testing Hello"`
      - `status_code` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.fixed_response.status_code`; integer, optional) — The http status code to respond with.
    - `match` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.match`; object, optional) — Determines which requests a pool set applies to. Set `topology` to match by location or `default: true` to match all requests; the two are mutually exclusive. A pool set with no `match` matches all requests.
      - `default` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.match.default`; boolean, optional) — When true, matches every request. Cannot be combined with `topology`.
        - default: `false`
      - `topology` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.match.topology`; object, optional) — Matches requests by location. Set any combination of `pops`, `countries`, and `regions` (at least one is required); a request matches when its value appears in any populated list (e.g. `regions: ["WNAM"]` with `countries: ["US"]` matches a request in either WNAM or the US).
        - `countries` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.match.topology.countries`; array of string, optional) — A list of ISO 3166-1 alpha-2 country codes. Matches when the request's country is in this list.
        - `pops` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.match.topology.pops`; array of string, optional) — A list of Cloudflare PoP codes. Matches when the request's PoP is in this list.
        - `regions` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.match.topology.regions`; array of string, optional) — A list of Cloudflare region codes (e.g. `WNAM`, `ENAM`, `WEU`). Matches when the request's region is in this list.
    - `name` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.name`; string, optional) — A human-readable name for this pool set.
      - maxLength: `200` · example: `"wnam-primary"`
    - `overrides` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.overrides`; object, optional) — The behavior a pool set applies when its `match` succeeds. A strict subset of a rule's `overrides`: a pool set replaces the topology wholesale with a flat pool list (`pools`), so only the declarative pool-routing fields plus `fallback_pool` and `steering_policy` are settable. All fields are optional.
      - `fallback_pool` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.overrides.fallback_pool`; string, optional) — The pool ID to use when all other pools are detected as unhealthy.
      - `pool_default_weight` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.overrides.pool_default_weight`; number, optional) — The default weight for pools not listed in `pool_weights`. The declarative alternative to `random_steering.default_weight`; mutually exclusive with `random_steering`.
        - maximum: `1` · minimum: `0` · example: `0.2`
      - `pool_weights` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.overrides.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights, relative to the other pools. The declarative alternative to `random_steering.pool_weights`; mutually exclusive with `random_steering`.
        - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
      - `pools` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.overrides.pools`; array of string, optional) — A flat, ordered list of pool IDs to route the matched audience to. Replaces the resolved topology with exactly these pools. Mutually exclusive with `fixed_response`.
        - example: `["17b5962d775c646f3f9725cbc7a53df4"]`
      - `steering_policy` (`account-load-balancers-update-account-load-balancer.response.200.result.pool_sets.overrides.steering_policy`; string, optional) — Steering Policy for this load balancer. - `"off"`: Use `default_pools`. - `"geo"`: Use `region_pools`/`country_pools`/`pop_pools`. For non-proxied requests, the country for `country_pools` is determined by `location_strategy`. - `"random"`: Select a pool randomly. - `"dynamic_latency"`: Use round trip time to select the closest pool in default_pools (requires pool health checks). - `"proximity"`: Use the pools' latitude and longitude to select the closest pool using the Cloudflare PoP location for proxied requests or the location determined by `location_strategy` for non-proxied requests. - `"least_outstanding_requests"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of outstanding requests. Pools with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of open connections. Pools with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections. - `""`: Will map to `"geo"` if you use `region_pools`/`country_pools`/`pop_pools` otherwise `"off"`.
        - one of `"off"`, `"geo"`, `"random"`, `"dynamic_latency"`, `"proximity"`, `"least_outstanding_requests"`, `"least_connections"`, `""` · default: `""` · example: `"dynamic_latency"`
  - `pop_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.pop_pools`; map of array\<string\>, optional) — Enterprise only: A mapping of Cloudflare PoP identifiers to a list of pool IDs (ordered by their failover priority) for the PoP (datacenter). Any PoPs not explicitly defined will fall back to using the corresponding country_pool, then region_pool mapping if it exists else to default_pools.
    - example: `{"LAX":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"],"LHR":["abd90f38ced07c2e2f4df50b1f61d4194","f9138c5d07c2e2f4df57b1f61d4196"],"SJC":["00920f38ce07c2e2f4df50b1f61d4194"]}`
  - `proxied` (`account-load-balancers-update-account-load-balancer.response.200.result.proxied`; boolean, optional) — Whether the hostname should be gray clouded (false) or orange clouded (true).
    - default: `false` · example: `true`
  - `random_steering` (`account-load-balancers-update-account-load-balancer.response.200.result.random_steering`; object, optional) — Configures pool weights. - `steering_policy="random"`: A random pool is selected with probability proportional to pool weights. - `steering_policy="least_outstanding_requests"`: Use pool weights to scale each pool's outstanding requests. - `steering_policy="least_connections"`: Use pool weights to scale each pool's open connections.
    - `default_weight` (`account-load-balancers-update-account-load-balancer.response.200.result.random_steering.default_weight`; number, optional) — The default weight for pools in the load balancer that are not specified in the pool_weights map.
      - maximum: `1` · minimum: `0` · default: `1` · example: `0.2`
    - `pool_weights` (`account-load-balancers-update-account-load-balancer.response.200.result.random_steering.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights. The weight is relative to other pools in the load balancer.
      - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
  - `region_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.region_pools`; map of array\<string\>, optional) — A mapping of region codes to a list of pool IDs (ordered by their failover priority) for the given region. Any regions not explicitly defined will fall back to using default_pools.
    - example: `{"ENAM":["00920f38ce07c2e2f4df50b1f61d4194"],"WNAM":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"]}`
  - `rules` (`account-load-balancers-update-account-load-balancer.response.200.result.rules`; array of object, optional) — BETA Field Not General Access: A list of rules for this load balancer to execute.
    - `condition` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.condition`; string, optional) — The condition expressions to evaluate. If the condition evaluates to true, the overrides or fixed_response in this rule will be applied. An empty condition is always true. For more details on condition expressions, please see https://developers.cloudflare.com/load-balancing/understand-basics/load-balancing-rules/expressions.
      - example: `"http.request.uri.path contains \"/testing\""`
    - `disabled` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.disabled`; boolean, optional) — Disable this specific rule. It will no longer be evaluated by this load balancer.
      - default: `false`
    - `fixed_response` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.fixed_response`; object, optional) — A collection of fields used to directly respond to the client instead of routing to a pool. When supplied on a rule, that rule stops further rule evaluation.
      - `content_type` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.fixed_response.content_type`; string, optional) — The http 'Content-Type' header to include in the response.
        - maxLength: `32` · example: `"application/json"`
      - `location` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.fixed_response.location`; string, optional) — The http 'Location' header to include in the response.
        - maxLength: `2048` · example: `"www.example.com"`
      - `message_body` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.fixed_response.message_body`; string, optional) — Text to include as the http body.
        - maxLength: `1024` · example: `"Testing Hello"`
      - `status_code` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.fixed_response.status_code`; integer, optional) — The http status code to respond with.
    - `name` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.name`; string, optional) — Name of this rule. Only used for human readability.
      - maxLength: `200` · example: `"route the path /testing to testing datacenter."`
    - `overrides` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides`; object, optional) — A collection of overrides to apply when this rule's condition (or a pool set's `match`) is true. All fields are optional.
      - `adaptive_routing` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.adaptive_routing`; object, optional) — Controls features that modify the routing of requests to pools and origins in response to dynamic conditions, such as during the interval between active health monitoring requests. For example, zero-downtime failover occurs immediately when an origin becomes unavailable due to HTTP 521, 522, or 523 response codes. If there is another healthy origin in the same pool, the request is retried once against this alternate origin.
        - `failover_across_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.adaptive_routing.failover_across_pools`; boolean, optional) — Extends zero-downtime failover of requests to healthy origins from alternate pools, when no healthy alternate exists in the same pool, according to the failover order defined by traffic and origin steering. When set false (the default) zero-downtime failover will only occur between origins within the same pool. See `session_affinity_attributes` for control over when sessions are broken or reassigned.
          - default: `false` · example: `true`
      - `country_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.country_pools`; map of array\<string\>, optional) — A mapping of country codes to a list of pool IDs (ordered by their failover priority) for the given country. Any country not explicitly defined will fall back to using the corresponding region_pool mapping if it exists else to default_pools.
        - example: `{"GB":["abd90f38ced07c2e2f4df50b1f61d4194"],"US":["de90f38ced07c2e2f4df50b1f61d4194","00920f38ce07c2e2f4df50b1f61d4194"]}`
      - `default_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.default_pools`; array of string, optional) — A list of pool IDs ordered by their failover priority. Pools defined here are used by default, or when region_pools are not configured for a given region.
        - example: `["17b5962d775c646f3f9725cbc7a53df4","9290f38c5d07c2e2f4df57b1f61d4196","00920f38ce07c2e2f4df50b1f61d4194"]`
      - `fallback_pool` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.fallback_pool`; string, optional) — The pool ID to use when all other pools are detected as unhealthy.
      - `location_strategy` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.location_strategy`; object, optional) — Controls location-based steering for non-proxied requests. See `steering_policy` to learn how steering is affected.
        - `mode` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.location_strategy.mode`; string, optional) — Determines the authoritative location when ECS is not preferred, does not exist in the request, or its GeoIP lookup is unsuccessful. - `"pop"`: Use the Cloudflare PoP location. - `"resolver_ip"`: Use the DNS resolver GeoIP location. If the GeoIP lookup is unsuccessful, use the Cloudflare PoP location.
          - one of `"pop"`, `"resolver_ip"` · default: `"pop"` · example: `"resolver_ip"`
        - `prefer_ecs` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.location_strategy.prefer_ecs`; string, optional) — Whether the EDNS Client Subnet (ECS) GeoIP should be preferred as the authoritative location. - `"always"`: Always prefer ECS. - `"never"`: Never prefer ECS. - `"proximity"`: Prefer ECS only when `steering_policy="proximity"`. - `"geo"`: Prefer ECS only when `steering_policy="geo"`.
          - one of `"always"`, `"never"`, `"proximity"`, `"geo"` · default: `"proximity"` · example: `"always"`
      - `pool_default_weight` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.pool_default_weight`; number, optional) — The default weight for pools not listed in `pool_weights`. The declarative alternative to `random_steering.default_weight`; mutually exclusive with `random_steering`.
        - maximum: `1` · minimum: `0` · example: `0.2`
      - `pool_weights` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights, relative to the other pools. The declarative alternative to `random_steering.pool_weights`; mutually exclusive with `random_steering`.
        - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
      - `pools` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.pools`; array of string, optional) — A flat, ordered list of pool IDs to route the matched audience to. Replaces the resolved topology with exactly these pools. Mutually exclusive with `fixed_response`.
        - example: `["17b5962d775c646f3f9725cbc7a53df4"]`
      - `pop_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.pop_pools`; map of array\<string\>, optional) — Enterprise only: A mapping of Cloudflare PoP identifiers to a list of pool IDs (ordered by their failover priority) for the PoP (datacenter). Any PoPs not explicitly defined will fall back to using the corresponding country_pool, then region_pool mapping if it exists else to default_pools.
        - example: `{"LAX":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"],"LHR":["abd90f38ced07c2e2f4df50b1f61d4194","f9138c5d07c2e2f4df57b1f61d4196"],"SJC":["00920f38ce07c2e2f4df50b1f61d4194"]}`
      - `random_steering` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.random_steering`; object, optional) — Configures pool weights for a rule override. An omitted default_weight inherits the load balancer's default weight. - `steering_policy="random"`: A random pool is selected with probability proportional to pool weights. - `steering_policy="least_outstanding_requests"`: Use pool weights to scale each pool's outstanding requests. - `steering_policy="least_connections"`: Use pool weights to scale each pool's open connections.
        - `default_weight` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.random_steering.default_weight`; number, optional) — The default weight for pools in the load balancer that are not specified in the pool_weights map. An omitted value inherits the load balancer's default weight.
          - maximum: `1` · minimum: `0` · example: `0.2`
        - `pool_weights` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.random_steering.pool_weights`; map of number, optional) — A mapping of pool IDs to custom weights. The weight is relative to other pools in the load balancer.
          - example: `{"9290f38c5d07c2e2f4df57b1f61d4196":0.5,"de90f38ced07c2e2f4df50b1f61d4194":0.3}`
      - `region_pools` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.region_pools`; map of array\<string\>, optional) — A mapping of region codes to a list of pool IDs (ordered by their failover priority) for the given region. Any regions not explicitly defined will fall back to using default_pools.
        - example: `{"ENAM":["00920f38ce07c2e2f4df50b1f61d4194"],"WNAM":["de90f38ced07c2e2f4df50b1f61d4194","9290f38c5d07c2e2f4df57b1f61d4196"]}`
      - `session_affinity` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity`; string, optional) — Specifies the type of session affinity the load balancer should use unless specified as `"none"`. The supported types are: - `"cookie"`: On the first request to a proxied load balancer, a cookie is generated, encoding information of which origin the request will be forwarded to. Subsequent requests, by the same client to the same load balancer, will be sent to the origin server the cookie encodes, for the duration of the cookie and as long as the origin server remains healthy. If the cookie has expired or the origin server is unhealthy, then a new origin server is calculated and used. - `"ip_cookie"`: Behaves the same as `"cookie"` except the initial origin selection is stable and based on the client's ip address. - `"header"`: On the first request to a proxied load balancer, a session key based on the configured HTTP headers (see `session_affinity_attributes.headers`) is generated, encoding the request headers used for storing in the load balancer session state which origin the request will be forwarded to. Subsequent requests to the load balancer with the same headers will be sent to the same origin server, for the duration of the session and as long as the origin server remains healthy. If the session has been idle for the duration of `session_affinity_ttl` seconds or the origin server is unhealthy, then a new origin server is calculated and used. See `headers` in `session_affinity_attributes` for additional required configuration.
        - one of `"none"`, `"cookie"`, `"ip_cookie"`, `"header"` · default: `"none"` · example: `"cookie"`
      - `session_affinity_attributes` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_attributes`; object, optional) — Configures attributes for session affinity.
        - `drain_duration` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_attributes.drain_duration`; number, optional) — Configures the drain duration in seconds. This field is only used when session affinity is enabled on the load balancer.
          - example: `100`
        - `headers` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_attributes.headers`; array of string, optional) — Configures the names of HTTP headers to base session affinity on when header `session_affinity` is enabled. At least one HTTP header name must be provided. To specify the exact cookies to be used, include an item in the following format: `"cookie:<cookie-name-1>,<cookie-name-2>"` (example) where everything after the colon is a comma-separated list of cookie names. Providing only `"cookie"` will result in all cookies being used. The default max number of HTTP header names that can be provided depends on your plan: 5 for Enterprise, 1 for all other plans.
          - maxLength: `100` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$` · default: `[]`
        - `require_all_headers` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_attributes.require_all_headers`; boolean, optional) — When header `session_affinity` is enabled, this option can be used to specify how HTTP headers on load balancing requests will be used. The supported values are: - `"true"`: Load balancing requests must contain *all* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created. - `"false"`: Load balancing requests must contain *at least one* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created.
          - default: `false`
        - `samesite` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_attributes.samesite`; string, optional) — Configures the SameSite attribute on session affinity cookie. Value "Auto" will be translated to "Lax" or "None" depending if Always Use HTTPS is enabled. Note: when using value "None", the secure attribute can not be set to "Never".
          - one of `"Auto"`, `"Lax"`, `"None"`, `"Strict"` · default: `"Auto"` · example: `"Auto"`
        - `secure` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_attributes.secure`; string, optional) — Configures the Secure attribute on session affinity cookie. Value "Always" indicates the Secure attribute will be set in the Set-Cookie header, "Never" indicates the Secure attribute will not be set, and "Auto" will set the Secure attribute depending if Always Use HTTPS is enabled.
          - one of `"Auto"`, `"Always"`, `"Never"` · default: `"Auto"` · example: `"Auto"`
        - `zero_downtime_failover` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_attributes.zero_downtime_failover`; string, optional) — Configures the zero-downtime failover between origins within a pool when session affinity is enabled. This feature is currently incompatible with Argo, Tiered Cache, and Bandwidth Alliance. The supported values are: - `"none"`: No failover takes place for sessions pinned to the origin (default). - `"temporary"`: Traffic will be sent to another other healthy origin until the originally pinned origin is available; note that this can potentially result in heavy origin flapping. - `"sticky"`: The session affinity cookie is updated and subsequent requests are sent to the new origin. Note: Zero-downtime failover with sticky sessions is currently not supported for session affinity by header.
          - one of `"none"`, `"temporary"`, `"sticky"` · default: `"none"` · example: `"sticky"`
      - `session_affinity_ttl` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.session_affinity_ttl`; number, optional) — Time, in seconds, until a client's session expires after being created. Once the expiry time has been reached, subsequent requests may get sent to a different origin server. The accepted ranges per `session_affinity` policy are: - `"cookie"` / `"ip_cookie"`: The current default of 23 hours will be used unless explicitly set. The accepted range of values is between [1800, 604800]. - `"header"`: The current default of 1800 seconds will be used unless explicitly set. The accepted range of values is between [30, 3600]. Note: With session affinity by header, sessions only expire after they haven't been used for the number of seconds specified.
        - example: `1800`
      - `steering_policy` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.steering_policy`; string, optional) — Steering Policy for this load balancer. - `"off"`: Use `default_pools`. - `"geo"`: Use `region_pools`/`country_pools`/`pop_pools`. For non-proxied requests, the country for `country_pools` is determined by `location_strategy`. - `"random"`: Select a pool randomly. - `"dynamic_latency"`: Use round trip time to select the closest pool in default_pools (requires pool health checks). - `"proximity"`: Use the pools' latitude and longitude to select the closest pool using the Cloudflare PoP location for proxied requests or the location determined by `location_strategy` for non-proxied requests. - `"least_outstanding_requests"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of outstanding requests. Pools with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of open connections. Pools with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections. - `""`: Will map to `"geo"` if you use `region_pools`/`country_pools`/`pop_pools` otherwise `"off"`.
        - one of `"off"`, `"geo"`, `"random"`, `"dynamic_latency"`, `"proximity"`, `"least_outstanding_requests"`, `"least_connections"`, `""` · default: `""` · example: `"dynamic_latency"`
      - `ttl` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.overrides.ttl`; number, optional) — Time to live (TTL) of the DNS entry for the IP address returned by this load balancer. This only applies to gray-clouded (unproxied) load balancers.
        - example: `30`
    - `priority` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.priority`; integer, optional) — The order in which rules should be executed in relation to each other. Lower values are executed first. Values do not need to be sequential. If all priorities are omitted or zero, the API assigns priorities based on the array order of the rules field.
      - minimum: `0`
    - `terminates` (`account-load-balancers-update-account-load-balancer.response.200.result.rules.terminates`; boolean, optional) — If this rule's condition is true, this causes rule evaluation to stop after processing this rule.
  - `session_affinity` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity`; string, optional) — Specifies the type of session affinity the load balancer should use unless specified as `"none"`. The supported types are: - `"cookie"`: On the first request to a proxied load balancer, a cookie is generated, encoding information of which origin the request will be forwarded to. Subsequent requests, by the same client to the same load balancer, will be sent to the origin server the cookie encodes, for the duration of the cookie and as long as the origin server remains healthy. If the cookie has expired or the origin server is unhealthy, then a new origin server is calculated and used. - `"ip_cookie"`: Behaves the same as `"cookie"` except the initial origin selection is stable and based on the client's ip address. - `"header"`: On the first request to a proxied load balancer, a session key based on the configured HTTP headers (see `session_affinity_attributes.headers`) is generated, encoding the request headers used for storing in the load balancer session state which origin the request will be forwarded to. Subsequent requests to the load balancer with the same headers will be sent to the same origin server, for the duration of the session and as long as the origin server remains healthy. If the session has been idle for the duration of `session_affinity_ttl` seconds or the origin server is unhealthy, then a new origin server is calculated and used. See `headers` in `session_affinity_attributes` for additional required configuration.
    - one of `"none"`, `"cookie"`, `"ip_cookie"`, `"header"` · default: `"none"` · example: `"cookie"`
  - `session_affinity_attributes` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_attributes`; object, optional) — Configures attributes for session affinity.
    - `drain_duration` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_attributes.drain_duration`; number, optional) — Configures the drain duration in seconds. This field is only used when session affinity is enabled on the load balancer.
      - example: `100`
    - `headers` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_attributes.headers`; array of string, optional) — Configures the names of HTTP headers to base session affinity on when header `session_affinity` is enabled. At least one HTTP header name must be provided. To specify the exact cookies to be used, include an item in the following format: `"cookie:<cookie-name-1>,<cookie-name-2>"` (example) where everything after the colon is a comma-separated list of cookie names. Providing only `"cookie"` will result in all cookies being used. The default max number of HTTP header names that can be provided depends on your plan: 5 for Enterprise, 1 for all other plans.
      - maxLength: `100` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$` · default: `[]`
    - `require_all_headers` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_attributes.require_all_headers`; boolean, optional) — When header `session_affinity` is enabled, this option can be used to specify how HTTP headers on load balancing requests will be used. The supported values are: - `"true"`: Load balancing requests must contain *all* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created. - `"false"`: Load balancing requests must contain *at least one* of the HTTP headers specified by the `headers` session affinity attribute, otherwise sessions aren't created.
      - default: `false`
    - `samesite` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_attributes.samesite`; string, optional) — Configures the SameSite attribute on session affinity cookie. Value "Auto" will be translated to "Lax" or "None" depending if Always Use HTTPS is enabled. Note: when using value "None", the secure attribute can not be set to "Never".
      - one of `"Auto"`, `"Lax"`, `"None"`, `"Strict"` · default: `"Auto"` · example: `"Auto"`
    - `secure` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_attributes.secure`; string, optional) — Configures the Secure attribute on session affinity cookie. Value "Always" indicates the Secure attribute will be set in the Set-Cookie header, "Never" indicates the Secure attribute will not be set, and "Auto" will set the Secure attribute depending if Always Use HTTPS is enabled.
      - one of `"Auto"`, `"Always"`, `"Never"` · default: `"Auto"` · example: `"Auto"`
    - `zero_downtime_failover` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_attributes.zero_downtime_failover`; string, optional) — Configures the zero-downtime failover between origins within a pool when session affinity is enabled. This feature is currently incompatible with Argo, Tiered Cache, and Bandwidth Alliance. The supported values are: - `"none"`: No failover takes place for sessions pinned to the origin (default). - `"temporary"`: Traffic will be sent to another other healthy origin until the originally pinned origin is available; note that this can potentially result in heavy origin flapping. - `"sticky"`: The session affinity cookie is updated and subsequent requests are sent to the new origin. Note: Zero-downtime failover with sticky sessions is currently not supported for session affinity by header.
      - one of `"none"`, `"temporary"`, `"sticky"` · default: `"none"` · example: `"sticky"`
  - `session_affinity_ttl` (`account-load-balancers-update-account-load-balancer.response.200.result.session_affinity_ttl`; number, optional) — Time, in seconds, until a client's session expires after being created. Once the expiry time has been reached, subsequent requests may get sent to a different origin server. The accepted ranges per `session_affinity` policy are: - `"cookie"` / `"ip_cookie"`: The current default of 23 hours will be used unless explicitly set. The accepted range of values is between [1800, 604800]. - `"header"`: The current default of 1800 seconds will be used unless explicitly set. The accepted range of values is between [30, 3600]. Note: With session affinity by header, sessions only expire after they haven't been used for the number of seconds specified.
    - example: `1800`
  - `steering_policy` (`account-load-balancers-update-account-load-balancer.response.200.result.steering_policy`; string, optional) — Steering Policy for this load balancer. - `"off"`: Use `default_pools`. - `"geo"`: Use `region_pools`/`country_pools`/`pop_pools`. For non-proxied requests, the country for `country_pools` is determined by `location_strategy`. - `"random"`: Select a pool randomly. - `"dynamic_latency"`: Use round trip time to select the closest pool in default_pools (requires pool health checks). - `"proximity"`: Use the pools' latitude and longitude to select the closest pool using the Cloudflare PoP location for proxied requests or the location determined by `location_strategy` for non-proxied requests. - `"least_outstanding_requests"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of outstanding requests. Pools with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select a pool by taking into consideration `random_steering` weights, as well as each pool's number of open connections. Pools with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections. - `""`: Will map to `"geo"` if you use `region_pools`/`country_pools`/`pop_pools` otherwise `"off"`.
    - one of `"off"`, `"geo"`, `"random"`, `"dynamic_latency"`, `"proximity"`, `"least_outstanding_requests"`, `"least_connections"`, `""` · default: `""` · example: `"dynamic_latency"`
  - `ttl` (`account-load-balancers-update-account-load-balancer.response.200.result.ttl`; number, optional) — Time to live (TTL) of the DNS entry for the IP address returned by this load balancer. This only applies to gray-clouded (unproxied) load balancers.
    - example: `30`
  - `zone_name` (`account-load-balancers-update-account-load-balancer.response.200.result.zone_name`; string, optional)
    - example: `"example.com"`

### 4XX

Update account or zone Load Balancer response failure.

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

- `errors` (`account-load-balancers-update-account-load-balancer.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancers-update-account-load-balancer.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancers-update-account-load-balancer.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancers-update-account-load-balancer.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/account/methods/update/index.md
