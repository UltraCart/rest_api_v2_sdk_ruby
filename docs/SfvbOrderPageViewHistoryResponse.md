# UltracartClient::SfvbOrderPageViewHistoryResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **analytics_events** | [**Array&lt;SfvbOrderAnalyticsEvent&gt;**](SfvbOrderAnalyticsEvent.md) | One per platform and event id. | [optional] |
| **analytics_events_available** | **Boolean** | False when analytics provider events are not recorded completely for this session, which is the case for sessions that started before December 1 2026 (America New York time). | [optional] |
| **approval_expires_dts** | **String** | When that approval stops covering reads, as an ISO 8601 date and time. | [optional] |
| **approval_id** | **String** | The approval that covered this read, when pii_included is true. | [optional] |
| **customer_email** | **String** | The order&#39;s email.  Only with a customer details approval. | [optional] |
| **hint** | **String** | What to read next, or why something is missing. | [optional] |
| **order_id** | **String** | The order. | [optional] |
| **page_views** | [**Array&lt;SfvbOrderPageView&gt;**](SfvbOrderPageView.md) | Pages in time order, then any upsell closer rows. | [optional] |
| **pii_included** | **Boolean** | True when a customer details approval covered this read, so URLs, the referrer, meta data and payloads are exactly as recorded and customer_email is set. | [optional] |
| **referrer** | **String** | The full referring URL.  Only with a customer details approval; summary.referrer_host has the host. | [optional] |
| **session_found** | **Boolean** | False when no analytics session could be found for the order, for example an order placed without the storefront&#39;s tracking or one whose session has not been processed yet. | [optional] |
| **session_start_dts** | **String** | When the session started, as an ISO 8601 date and time. | [optional] |
| **storefront_oid** | **Integer** | The storefront the order belongs to. | [optional] |
| **summary** | [**SfvbOrderPageViewHistorySummary**](SfvbOrderPageViewHistorySummary.md) |  | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbOrderPageViewHistoryResponse.new(
  analytics_events: null,
  analytics_events_available: null,
  approval_expires_dts: null,
  approval_id: null,
  customer_email: null,
  hint: null,
  order_id: null,
  page_views: null,
  pii_included: null,
  referrer: null,
  session_found: null,
  session_start_dts: null,
  storefront_oid: null,
  summary: null
)
```

