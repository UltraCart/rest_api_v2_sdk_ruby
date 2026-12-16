# UltracartClient::SfvbContentTranslationField

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **english_text** | **String** | The English text of the field, the source of every translation. | [optional] |
| **field** | **String** | For a blog post title, body or excerpt.  For a page title, description, or the word attribute, a colon and a page attribute&#39;s name, for a text or HTML page attribute.  A page attribute&#39;s translation shows only where the template renders it with getAttributeI18N. | [optional] |
| **translations** | [**Array&lt;SfvbContentTranslation&gt;**](SfvbContentTranslation.md) | One entry per language, in the order of languages. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbContentTranslationField.new(
  english_text: null,
  field: null,
  translations: null
)
```

