# UltracartClient::SfvbItemTranslationBatchRowResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **current_sha256** | **String** | The state of this field and language now.  Send it back to apply. | [optional] |
| **current_source** | **String** | What shoppers see now in this language. | [optional] |
| **field** | **String** | The field, normalized. | [optional] |
| **language** | **String** | The language code. | [optional] |
| **merchant_item_id** | **String** | The item&#39;s merchant item id. | [optional] |
| **merchant_item_oid** | **Integer** | The item.  Absent when not_found. | [optional] |
| **message** | **String** | Why a row is invalid, skipped, stale, error or deferred. | [optional] |
| **result** | **String** | change from a dry run, updated after an apply, skipped_hand (a hand translation is there and is never overwritten), stale (changed since the dry run), not_found, invalid, error when it could not be stored, or deferred when the apply ran out of time before reaching it (nothing changed, send it again). | [optional] |
| **row** | **Integer** | The row&#39;s position in the request, from 1. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbItemTranslationBatchRowResult.new(
  current_sha256: null,
  current_source: null,
  field: null,
  language: null,
  merchant_item_id: null,
  merchant_item_oid: null,
  message: null,
  result: null,
  row: null
)
```

