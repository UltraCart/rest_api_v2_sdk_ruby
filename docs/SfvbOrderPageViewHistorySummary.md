# UltracartClient::SfvbOrderPageViewHistorySummary

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **capi_count** | **Integer** | Events with a server to server leg, including errors and skips. | [optional] |
| **entry_source** | **String** | The first utm_source seen, or Direct. | [optional] |
| **error_count** | **Integer** | Events whose server to server send failed. | [optional] |
| **event_count** | **Integer** | Analytics provider events. | [optional] |
| **identity_mismatch_count** | **Integer** | Identity values sent that do not match the order. | [optional] |
| **pages_viewed** | **Integer** | Pages viewed, not counting upsell closer rows. | [optional] |
| **platforms** | **Array&lt;String&gt;** | The providers with at least one event. | [optional] |
| **referrer_host** | **String** | The host the session came from, or null for a direct visit. | [optional] |
| **session_span_seconds** | **Integer** | Seconds from the first row to the last. | [optional] |
| **skip_count** | **Integer** | Events whose server to server send was deliberately skipped. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbOrderPageViewHistorySummary.new(
  capi_count: null,
  entry_source: null,
  error_count: null,
  event_count: null,
  identity_mismatch_count: null,
  pages_viewed: null,
  platforms: null,
  referrer_host: null,
  session_span_seconds: null,
  skip_count: null
)
```

