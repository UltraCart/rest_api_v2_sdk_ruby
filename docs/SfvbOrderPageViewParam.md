# UltracartClient::SfvbOrderPageViewParam

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | The parameter or meta data name. | [optional] |
| **value** | **String** | The value.  Null when value_hidden is true. | [optional] |
| **value_hidden** | **Boolean** | True when the value is left out because it may identify the shopper.  Without a customer details approval only known marketing parameters (utm_ and the ad click ids) keep their values. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbOrderPageViewParam.new(
  name: null,
  value: null,
  value_hidden: null
)
```

