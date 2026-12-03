# UltracartClient::AffiliateApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**delete_affiliate**](AffiliateApi.md#delete_affiliate) | **DELETE** /affiliate/affiliates/{affiliate_oid} | Delete an affiliate |
| [**get_affiliate**](AffiliateApi.md#get_affiliate) | **GET** /affiliate/affiliates/{affiliate_oid} | Retrieve an affiliate |
| [**get_affiliates_by_query**](AffiliateApi.md#get_affiliates_by_query) | **POST** /affiliate/affiliates/query | Retrieve affiliates |
| [**get_clicks_by_query**](AffiliateApi.md#get_clicks_by_query) | **POST** /affiliate/clicks/query | Retrieve clicks |
| [**get_ledgers_by_query**](AffiliateApi.md#get_ledgers_by_query) | **POST** /affiliate/ledgers/query | Retrieve ledger entries |
| [**insert_affiliate**](AffiliateApi.md#insert_affiliate) | **POST** /affiliate/affiliates | Insert an affiliate |
| [**send_affiliate_welcome_email**](AffiliateApi.md#send_affiliate_welcome_email) | **POST** /affiliate/affiliates/{affiliate_oid}/welcome_email | Send a welcome email to an affiliate |
| [**update_affiliate**](AffiliateApi.md#update_affiliate) | **PUT** /affiliate/affiliates/{affiliate_oid} | Update an affiliate |


## delete_affiliate

> delete_affiliate(affiliate_oid)

Delete an affiliate

Delete an affiliate on the UltraCart account.  The affiliate is disabled within the active affiliate program; their ledger and click history is preserved. 


### Examples

```ruby
#!/usr/bin/env ruby

require 'ultracart_api'
require_relative '../constants'

# delete_affiliate disables an affiliate within the active affiliate program (a soft delete). The
# affiliate's click and ledger history is preserved; they simply stop appearing in the default
# active-only listings.
#
# To stay self-contained this sample first inserts a throwaway affiliate, then deletes it using the
# oid returned from the insert. In your own code you would already have the oid.
# This call changes data. Requires the affiliate_write permission.

puts '--- delete_affiliate ---'

affiliate_api = UltracartClient::AffiliateApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

begin
  # Insert an affiliate so we have something to delete.
  affiliate = UltracartClient::Affiliate.new(
    first_name: 'Delete',
    last_name: 'Sample',
    email: 'delete.sample@example.com',
    status: 'Active'
  )
  insert_response = affiliate_api.insert_affiliate(affiliate)
  affiliate_oid = insert_response.affiliate.affiliate_oid
  puts "Inserted temporary affiliate, oid = #{affiliate_oid}"

  # Now disable (soft delete) it.
  affiliate_api.delete_affiliate(affiliate_oid)
  puts "Deleted (disabled) affiliate oid = #{affiliate_oid}"
rescue UltracartClient::ApiError => e
  puts "Error: #{e.message}"
end
```


#### Using the delete_affiliate_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_affiliate_with_http_info(affiliate_oid)

```ruby
begin
  # Delete an affiliate
  data, status_code, headers = api_instance.delete_affiliate_with_http_info(affiliate_oid)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->delete_affiliate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **affiliate_oid** | **Integer** | The affiliate oid to delete. |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_affiliate

> <AffiliateResponse> get_affiliate(affiliate_oid, opts)

Retrieve an affiliate

Retrieves a single affiliate using the specified affiliate oid. 


### Examples

```ruby
#!/usr/bin/env ruby

require 'ultracart_api'
require_relative '../constants'

# get_affiliate retrieves a single affiliate by its oid. Use the optional _expand opt to
# control which child objects are returned.
#
# To stay self-contained this sample first queries for an affiliate, then re-reads it by oid. In
# your own code you would already have the oid.
# Requires the affiliate_read permission.

puts '--- get_affiliate ---'

affiliate_api = UltracartClient::AffiliateApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

begin
  query_response = affiliate_api.get_affiliates_by_query(
    UltracartClient::AffiliateQuery.new(status: 'Active'),
    { _limit: 1, _offset: 0, _sort: 'affiliate_oid' }
  )

  affiliates = query_response.affiliates || []
  if affiliates.empty?
    puts 'No affiliates found to retrieve. Run insert_affiliate.rb first.'
  else
    affiliate_oid = affiliates[0].affiliate_oid
    api_response = affiliate_api.get_affiliate(affiliate_oid)
    affiliate = api_response.affiliate

    puts "Affiliate oid #{affiliate.affiliate_oid}"
    puts "  Name:   #{affiliate.first_name} #{affiliate.last_name}"
    puts "  Email:  #{affiliate.email}"
    puts "  Status: #{affiliate.status}"
  end
rescue UltracartClient::ApiError => e
  puts "Error: #{e.message}"
end
```


#### Using the get_affiliate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AffiliateResponse>, Integer, Hash)> get_affiliate_with_http_info(affiliate_oid, opts)

```ruby
begin
  # Retrieve an affiliate
  data, status_code, headers = api_instance.get_affiliate_with_http_info(affiliate_oid, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AffiliateResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->get_affiliate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **affiliate_oid** | **Integer** | The affiliate oid to retrieve. |  |
| **_expand** | **String** | The object expansion to perform on the result.  See documentation for examples | [optional] |

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_affiliates_by_query

> <AffiliatesResponse> get_affiliates_by_query(affiliate_query, opts)

Retrieve affiliates

Retrieves a group of affiliates from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the affiliates returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Examples

```ruby
#!/usr/bin/env ruby

require 'ultracart_api'
require_relative '../constants'

# get_affiliates_by_query returns the affiliates that match the supplied criteria. Every field on the
# AffiliateQuery is optional, but you must supply at least one; an empty query returns a 400 bad
# request. Pagination and sort are passed in the opts hash as _limit, _offset, and _sort
# (maximum _limit is 200, default 100).
#
# This sample searches for active affiliates and prints the first page of results.
# Requires the affiliate_read permission.

puts '--- get_affiliates_by_query ---'

affiliate_api = UltracartClient::AffiliateApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

affiliate_query = UltracartClient::AffiliateQuery.new(status: 'Active')

begin
  api_response = affiliate_api.get_affiliates_by_query(affiliate_query, { _limit: 100, _offset: 0, _sort: 'affiliate_oid' })

  affiliates = api_response.affiliates || []
  puts "Found #{affiliates.length} active affiliate(s)"
  affiliates.each do |affiliate|
    puts "  oid #{affiliate.affiliate_oid} - #{affiliate.first_name} #{affiliate.last_name} <#{affiliate.email}>"
  end
rescue UltracartClient::ApiError => e
  puts "Error: #{e.message}"
end
```


#### Using the get_affiliates_by_query_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AffiliatesResponse>, Integer, Hash)> get_affiliates_by_query_with_http_info(affiliate_query, opts)

```ruby
begin
  # Retrieve affiliates
  data, status_code, headers = api_instance.get_affiliates_by_query_with_http_info(affiliate_query, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AffiliatesResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->get_affiliates_by_query_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **affiliate_query** | [**AffiliateQuery**](AffiliateQuery.md) | Affiliate query |  |
| **_limit** | **Integer** | The maximum number of records to return on this one API call. (Maximum 200) | [optional][default to 100] |
| **_offset** | **Integer** | Pagination of the record set.  Offset is a zero based index. | [optional][default to 0] |
| **_sort** | **String** | The sort order of the affiliates.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional] |

### Return type

[**AffiliatesResponse**](AffiliatesResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_clicks_by_query

> <AffiliateClicksResponse> get_clicks_by_query(click_query, opts)

Retrieve clicks

Retrieves a group of clicks from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the clicks returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_clicks_by_query_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AffiliateClicksResponse>, Integer, Hash)> get_clicks_by_query_with_http_info(click_query, opts)

```ruby
begin
  # Retrieve clicks
  data, status_code, headers = api_instance.get_clicks_by_query_with_http_info(click_query, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AffiliateClicksResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->get_clicks_by_query_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **click_query** | [**AffiliateClickQuery**](AffiliateClickQuery.md) | Click query |  |
| **_limit** | **Integer** | The maximum number of records to return on this one API call. (Maximum 10000) | [optional][default to 10000] |
| **_offset** | **Integer** | Pagination of the record set.  Offset is a zero based index. | [optional][default to 0] |
| **_expand** | **String** | The object expansion to perform on the result.  Only option is link. | [optional] |

### Return type

[**AffiliateClicksResponse**](AffiliateClicksResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_ledgers_by_query

> <AffiliateLedgersResponse> get_ledgers_by_query(ledger_query, opts)

Retrieve ledger entries

Retrieves a group of ledger entries from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the ledgers returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_ledgers_by_query_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AffiliateLedgersResponse>, Integer, Hash)> get_ledgers_by_query_with_http_info(ledger_query, opts)

```ruby
begin
  # Retrieve ledger entries
  data, status_code, headers = api_instance.get_ledgers_by_query_with_http_info(ledger_query, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AffiliateLedgersResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->get_ledgers_by_query_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ledger_query** | [**AffiliateLedgerQuery**](AffiliateLedgerQuery.md) | Ledger query |  |
| **_limit** | **Integer** | The maximum number of records to return on this one API call. (Maximum 200) | [optional][default to 100] |
| **_offset** | **Integer** | Pagination of the record set.  Offset is a zero based index. | [optional][default to 0] |
| **_expand** | **String** | The object expansion to perform on the result.  Only option is link. | [optional] |

### Return type

[**AffiliateLedgersResponse**](AffiliateLedgersResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## insert_affiliate

> <AffiliateResponse> insert_affiliate(affiliate, opts)

Insert an affiliate

Insert an affiliate on the UltraCart account.  The affiliate is created within the merchant's active affiliate program. 


### Examples

```ruby
#!/usr/bin/env ruby

require 'ultracart_api'
require_relative '../constants'

# insert_affiliate creates a single affiliate within the merchant's active affiliate program. Only
# a handful of fields are required to get started; the rest default sensibly (status defaults to
# Active). The optional send_welcome_email opt (default false) also emails the affiliate the
# program's welcome letter.
#
# This sample inserts a new affiliate and prints the oid assigned by the server.
# This call creates data. Requires the affiliate_write permission.

puts '--- insert_affiliate ---'

affiliate_api = UltracartClient::AffiliateApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

affiliate = UltracartClient::Affiliate.new(
  first_name: 'Sample',
  last_name: 'Affiliate',
  company_name: 'Sample Affiliate LLC',
  email: 'sample.affiliate@example.com',
  city: 'Atlanta',
  state: 'GA',
  postal_code: '30303',
  country_code: 'US',
  status: 'Active'
)

begin
  api_response = affiliate_api.insert_affiliate(affiliate)
  created = api_response.affiliate
  puts "Inserted affiliate, oid = #{created.affiliate_oid}"
  puts "  #{created.first_name} #{created.last_name} <#{created.email}>"
rescue UltracartClient::ApiError => e
  puts "Error: #{e.message}"
end
```


#### Using the insert_affiliate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AffiliateResponse>, Integer, Hash)> insert_affiliate_with_http_info(affiliate, opts)

```ruby
begin
  # Insert an affiliate
  data, status_code, headers = api_instance.insert_affiliate_with_http_info(affiliate, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AffiliateResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->insert_affiliate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **affiliate** | [**Affiliate**](Affiliate.md) | Affiliate to insert |  |
| **send_welcome_email** | **Boolean** | Whether to send a welcome email to the affiliate after it is created.  Defaults to false. | [optional][default to false] |
| **_expand** | **String** | The object expansion to perform on the result.  See documentation for examples | [optional] |

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json


## send_affiliate_welcome_email

> send_affiliate_welcome_email(affiliate_oid)

Send a welcome email to an affiliate

Sends a welcome email to the specified affiliate using the welcome letter configured on the merchant's active affiliate program. 


### Examples

```ruby
#!/usr/bin/env ruby

require 'ultracart_api'
require_relative '../constants'

# send_affiliate_welcome_email sends a welcome email to the specified affiliate using the welcome letter
# configured on the merchant's active affiliate program. The only parameter is the affiliate oid.
# Nothing is returned on success.
#
# Caveats:
# - This sends a real email to the affiliate's email address every time it is called.
# - Requires the affiliate_write permission.
# - If you are creating a new affiliate, insert_affiliate accepts an optional send_welcome_email opt
#   that does the same thing as part of the insert.
#
# Replace the affiliate oid below with one of your own. To find one, call get_affiliates_by_query.

puts '--- send_affiliate_welcome_email ---'

affiliate_api = UltracartClient::AffiliateApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

affiliate_oid = 94822

begin
  affiliate_api.send_affiliate_welcome_email(affiliate_oid)
  puts "Welcome email sent to affiliate oid = #{affiliate_oid}"
rescue UltracartClient::ApiError => e
  puts "Error: #{e.message}"
end
```


#### Using the send_affiliate_welcome_email_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> send_affiliate_welcome_email_with_http_info(affiliate_oid)

```ruby
begin
  # Send a welcome email to an affiliate
  data, status_code, headers = api_instance.send_affiliate_welcome_email_with_http_info(affiliate_oid)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->send_affiliate_welcome_email_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **affiliate_oid** | **Integer** | The affiliate oid to send the welcome email to. |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_affiliate

> <AffiliateResponse> update_affiliate(affiliate_oid, affiliate, opts)

Update an affiliate

Update an affiliate on the UltraCart account.  This is a full replacement of the affiliate; omitted fields are reset to their defaults, with the exception of password which is only changed when supplied. 


### Examples

```ruby
#!/usr/bin/env ruby

require 'ultracart_api'
require_relative '../constants'

# update_affiliate replaces an existing affiliate. This is a full replacement (PUT): any field you
# omit is reset to its default, with the single exception of password, which is left unchanged when
# not supplied. The safe pattern is therefore get -> modify -> update.
#
# To stay self-contained this sample first inserts an affiliate, then updates its company name.
# This call changes data. Requires the affiliate_write permission.

puts '--- update_affiliate ---'

affiliate_api = UltracartClient::AffiliateApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

begin
  # Insert one so we have something to update.
  new_affiliate = UltracartClient::Affiliate.new(
    first_name: 'Update',
    last_name: 'Sample',
    email: 'update.sample@example.com',
    status: 'Active'
  )
  insert_response = affiliate_api.insert_affiliate(new_affiliate)
  affiliate_oid = insert_response.affiliate.affiliate_oid
  puts "Inserted affiliate oid = #{affiliate_oid}"

  # Re-read it, change a field, and write the whole object back.
  existing = affiliate_api.get_affiliate(affiliate_oid).affiliate
  existing.company_name = 'Updated Company Name LLC'

  updated = affiliate_api.update_affiliate(affiliate_oid, existing).affiliate
  puts "Updated affiliate oid = #{updated.affiliate_oid}"
  puts "  Company is now: #{updated.company_name}"
rescue UltracartClient::ApiError => e
  puts "Error: #{e.message}"
end
```


#### Using the update_affiliate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AffiliateResponse>, Integer, Hash)> update_affiliate_with_http_info(affiliate_oid, affiliate, opts)

```ruby
begin
  # Update an affiliate
  data, status_code, headers = api_instance.update_affiliate_with_http_info(affiliate_oid, affiliate, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AffiliateResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling AffiliateApi->update_affiliate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **affiliate_oid** | **Integer** | The affiliate oid to update. |  |
| **affiliate** | [**Affiliate**](Affiliate.md) | Affiliate to update |  |
| **_expand** | **String** | The object expansion to perform on the result.  See documentation for examples | [optional] |

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json

