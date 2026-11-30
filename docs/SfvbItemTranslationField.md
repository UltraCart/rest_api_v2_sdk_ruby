# UltracartClient::SfvbItemTranslationField

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **english_text** | **String** | The item&#39;s English text for the field, the source of every translation. | [optional] |
| **field** | **String** | title or extended_description. | [optional] |
| **translations** | [**Array&lt;SfvbItemTranslation&gt;**](SfvbItemTranslation.md) | One entry per language, in the order of languages. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbItemTranslationField.new(
  english_text: null,
  field: null,
  translations: null
)
```

