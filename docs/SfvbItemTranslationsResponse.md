# UltracartClient::SfvbItemTranslationsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **fields** | [**Array&lt;SfvbItemTranslationField&gt;**](SfvbItemTranslationField.md) | title, then extended_description. | [optional] |
| **hash_sha256** | **String** | Over the English and every enabled language of both fields, even when one language was asked for.  Send it as If-Match to change a translation. | [optional] |
| **languages** | **Array&lt;String&gt;** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional] |
| **merchant_item_id** | **String** | The item&#39;s merchant item id. | [optional] |
| **merchant_item_oid** | **Integer** | The item. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbItemTranslationsResponse.new(
  fields: null,
  hash_sha256: null,
  languages: null,
  merchant_item_id: null,
  merchant_item_oid: null
)
```

