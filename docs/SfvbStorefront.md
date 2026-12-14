# UltracartClient::SfvbStorefront

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **active_theme_oid** | **Integer** | Oid of the theme currently serving live traffic. | [optional] |
| **host_name** | **String** | Host name of the storefront. | [optional] |
| **locked** | **Boolean** | True when the storefront is locked, so the public sees the coming soon page.  Left out means false.  The merchant locks and unlocks it in the admin, on the StoreFront General tab.  The unlock password is never returned. | [optional] |
| **storefront_oid** | **Integer** | StoreFront oid. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbStorefront.new(
  active_theme_oid: null,
  host_name: null,
  locked: null,
  storefront_oid: null
)
```

