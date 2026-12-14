# UltracartClient::SfvbItemTranslationField

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **english_text** | **String** | The item&#39;s English text for the field, the source of every translation. | [optional] |
| **field** | **String** | title, extended_description, or the word attribute, a colon and an attribute&#39;s name, for a text or HTML item attribute.  An attribute&#39;s translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N. | [optional] |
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

