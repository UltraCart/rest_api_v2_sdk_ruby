# UltracartClient::SfvbContentTranslationBatchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **plan_hash** | **String** | From the dry run.  Required to apply, with exactly the rows the dry run answered as change. | [optional] |
| **rows** | [**Array&lt;SfvbContentTranslationBatchRow&gt;**](SfvbContentTranslationBatchRow.md) | Up to 100 rows on up to 25 blog posts or pages.  Each one, field and language at most once. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbContentTranslationBatchRequest.new(
  plan_hash: null,
  rows: null
)
```

