# UltracartClient::AutoOrderItemFrequencyUpdateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **arbitrary_schedule_days** | **Integer** | The number of days to rebill if the frequency is set to Every... | [optional] |
| **fire_flow_trigger** | **Boolean** | True to fire the auto order frequency change flow trigger if the frequency changed | [optional] |
| **frequency** | **String** | Frequency of the rebill | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::AutoOrderItemFrequencyUpdateRequest.new(
  arbitrary_schedule_days: null,
  fire_flow_trigger: null,
  frequency: null
)
```

