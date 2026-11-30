# UltracartClient::SfvbItemTranslationBatchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **plan_hash** | **String** | From the dry run.  Required to apply, with exactly the rows the dry run answered as change. | [optional] |
| **rows** | [**Array&lt;SfvbItemTranslationBatchRow&gt;**](SfvbItemTranslationBatchRow.md) | Up to 100 rows on up to 25 items.  Each item, field and language at most once. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbItemTranslationBatchRequest.new(
  plan_hash: null,
  rows: null
)
```

