# UltracartClient::TaxApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**delete_tax_provider_self_city**](TaxApi.md#delete_tax_provider_self_city) | **DELETE** /tax/providers/self/city/{city} | Deletes a Self tax provider city |
| [**delete_tax_provider_self_country**](TaxApi.md#delete_tax_provider_self_country) | **DELETE** /tax/providers/self/country/{countryCode} | Deletes a Self tax provider country |
| [**delete_tax_provider_self_county**](TaxApi.md#delete_tax_provider_self_county) | **DELETE** /tax/providers/self/county/{county} | Deletes a Self tax provider county |
| [**delete_tax_provider_self_postal_code**](TaxApi.md#delete_tax_provider_self_postal_code) | **DELETE** /tax/providers/self/postalCode/{postal_code} | Deletes a Self tax provider postalCode |
| [**delete_tax_provider_self_state**](TaxApi.md#delete_tax_provider_self_state) | **DELETE** /tax/providers/self/state/{stateCode} | Deletes a Self tax provider state |
| [**get_tax_provider_anrok**](TaxApi.md#get_tax_provider_anrok) | **GET** /tax/providers/anrok | Retrieve the Anrok tax provider |
| [**get_tax_provider_anrok_test**](TaxApi.md#get_tax_provider_anrok_test) | **GET** /tax/providers/anrok/test | Attempts to connect to Anrok and returns back the response |
| [**get_tax_provider_avalara**](TaxApi.md#get_tax_provider_avalara) | **GET** /tax/providers/avalara | Retrieve the Avalara tax provider |
| [**get_tax_provider_avalara_companies**](TaxApi.md#get_tax_provider_avalara_companies) | **POST** /tax/providers/avalara/companies | Returns Avalara Tax companies configured by the merchant |
| [**get_tax_provider_avalara_test**](TaxApi.md#get_tax_provider_avalara_test) | **GET** /tax/providers/avalara/test | Attempts to connect to Avalara and returns back the response |
| [**get_tax_provider_self**](TaxApi.md#get_tax_provider_self) | **GET** /tax/providers/self | Retrieve the Self tax provider |
| [**get_tax_provider_self_countries**](TaxApi.md#get_tax_provider_self_countries) | **GET** /tax/providers/self/countries | Retrieve the Self tax provider countries |
| [**get_tax_provider_self_regions_by_country_code**](TaxApi.md#get_tax_provider_self_regions_by_country_code) | **GET** /tax/providers/self/regions/{countryCode} | Retrieve the Self tax provider regions for a given country code |
| [**get_tax_provider_sovos**](TaxApi.md#get_tax_provider_sovos) | **GET** /tax/providers/sovos | Retrieve the Sovos tax provider |
| [**get_tax_provider_sovos_test**](TaxApi.md#get_tax_provider_sovos_test) | **GET** /tax/providers/sovos/test | Attempts to connect to Sovos and returns back the response |
| [**get_tax_provider_tax_cloud**](TaxApi.md#get_tax_provider_tax_cloud) | **GET** /tax/providers/taxcloud | Retrieve the TaxCloud tax provider |
| [**get_tax_provider_tax_cloud_test**](TaxApi.md#get_tax_provider_tax_cloud_test) | **GET** /tax/providers/taxcloud/test | Attempts to connect to TaxCloud and returns back the response |
| [**get_tax_provider_tax_jar**](TaxApi.md#get_tax_provider_tax_jar) | **GET** /tax/providers/taxjar | Retrieve the TaxJar tax provider |
| [**get_tax_provider_tax_jar_test**](TaxApi.md#get_tax_provider_tax_jar_test) | **GET** /tax/providers/taxjar/test | Attempts to connect to TaxJar and returns back the response |
| [**get_tax_provider_ultra_cart**](TaxApi.md#get_tax_provider_ultra_cart) | **GET** /tax/providers/ultracart | Retrieve the UltraCart tax provider |
| [**get_tax_providers**](TaxApi.md#get_tax_providers) | **GET** /tax/providers | Retrieve tax methods |
| [**set_active_tax_provider**](TaxApi.md#set_active_tax_provider) | **POST** /tax/providers/setActive/{providerName} | Toggle a tax provider to active |
| [**update_tax_provider_anrok**](TaxApi.md#update_tax_provider_anrok) | **POST** /tax/providers/anrok | Update the Anrok tax provider |
| [**update_tax_provider_avalara**](TaxApi.md#update_tax_provider_avalara) | **POST** /tax/providers/avalara | Update the Avalara tax provider |
| [**update_tax_provider_self**](TaxApi.md#update_tax_provider_self) | **POST** /tax/providers/self | Update the Self tax provider |
| [**update_tax_provider_self_city**](TaxApi.md#update_tax_provider_self_city) | **POST** /tax/providers/self/city/{city} | Updates a Self tax provider city |
| [**update_tax_provider_self_country**](TaxApi.md#update_tax_provider_self_country) | **POST** /tax/providers/self/country/{countryCode} | Updates a Self tax provider country |
| [**update_tax_provider_self_county**](TaxApi.md#update_tax_provider_self_county) | **POST** /tax/providers/self/county/{county} | Updates a Self tax provider county |
| [**update_tax_provider_self_postal_code**](TaxApi.md#update_tax_provider_self_postal_code) | **POST** /tax/providers/self/postalCode/{postal_code} | Updates a Self tax provider postalCode |
| [**update_tax_provider_self_state**](TaxApi.md#update_tax_provider_self_state) | **POST** /tax/providers/self/state/{stateCode} | Updates a Self tax provider state |
| [**update_tax_provider_sovos**](TaxApi.md#update_tax_provider_sovos) | **POST** /tax/providers/sovos | Update the Sovos tax provider |
| [**update_tax_provider_tax_cloud**](TaxApi.md#update_tax_provider_tax_cloud) | **POST** /tax/providers/taxcloud | Update the TaxCloud tax provider |
| [**update_tax_provider_tax_jar**](TaxApi.md#update_tax_provider_tax_jar) | **POST** /tax/providers/taxjar | Update the TaxJar tax provider |
| [**update_tax_provider_ultra_cart**](TaxApi.md#update_tax_provider_ultra_cart) | **POST** /tax/providers/ultracart | Update the UltraCart tax provider |


## delete_tax_provider_self_city

> delete_tax_provider_self_city(city, tax_city)

Deletes a Self tax provider city

Deletes a Self tax provider city. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the delete_tax_provider_self_city_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_tax_provider_self_city_with_http_info(city, tax_city)

```ruby
begin
  # Deletes a Self tax provider city
  data, status_code, headers = api_instance.delete_tax_provider_self_city_with_http_info(city, tax_city)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->delete_tax_provider_self_city_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **city** | **String** | The city being deleted. |  |
| **tax_city** | [**TaxCity**](TaxCity.md) | tax city to be deleted |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_tax_provider_self_country

> delete_tax_provider_self_country(country_code, tax_country)

Deletes a Self tax provider country

Deletes a Self tax provider country. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the delete_tax_provider_self_country_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_tax_provider_self_country_with_http_info(country_code, tax_country)

```ruby
begin
  # Deletes a Self tax provider country
  data, status_code, headers = api_instance.delete_tax_provider_self_country_with_http_info(country_code, tax_country)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->delete_tax_provider_self_country_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **country_code** | **String** | The country code being deleted. |  |
| **tax_country** | [**TaxCountry**](TaxCountry.md) | tax country to be deleted |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_tax_provider_self_county

> delete_tax_provider_self_county(county, tax_county)

Deletes a Self tax provider county

Deletes a Self tax provider county. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the delete_tax_provider_self_county_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_tax_provider_self_county_with_http_info(county, tax_county)

```ruby
begin
  # Deletes a Self tax provider county
  data, status_code, headers = api_instance.delete_tax_provider_self_county_with_http_info(county, tax_county)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->delete_tax_provider_self_county_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **county** | **String** | The county being deleted. |  |
| **tax_county** | [**TaxCounty**](TaxCounty.md) | tax county to be deleted |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_tax_provider_self_postal_code

> delete_tax_provider_self_postal_code(postal_code, tax_postal_code)

Deletes a Self tax provider postalCode

Deletes a Self tax provider postalCode. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the delete_tax_provider_self_postal_code_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_tax_provider_self_postal_code_with_http_info(postal_code, tax_postal_code)

```ruby
begin
  # Deletes a Self tax provider postalCode
  data, status_code, headers = api_instance.delete_tax_provider_self_postal_code_with_http_info(postal_code, tax_postal_code)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->delete_tax_provider_self_postal_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **postal_code** | **String** | The postal code being deleted. |  |
| **tax_postal_code** | [**TaxPostalCode**](TaxPostalCode.md) | tax postal code to be deleted |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_tax_provider_self_state

> delete_tax_provider_self_state(state_code, tax_state)

Deletes a Self tax provider state

Deletes a Self tax provider state. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the delete_tax_provider_self_state_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_tax_provider_self_state_with_http_info(state_code, tax_state)

```ruby
begin
  # Deletes a Self tax provider state
  data, status_code, headers = api_instance.delete_tax_provider_self_state_with_http_info(state_code, tax_state)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->delete_tax_provider_self_state_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **state_code** | **String** | The state code being deleted. |  |
| **tax_state** | [**TaxState**](TaxState.md) | tax state to be deleted |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_tax_provider_anrok

> <TaxProviderAnrok> get_tax_provider_anrok

Retrieve the Anrok tax provider

Retrieves the Anrok tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_anrok_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderAnrok>, Integer, Hash)> get_tax_provider_anrok_with_http_info

```ruby
begin
  # Retrieve the Anrok tax provider
  data, status_code, headers = api_instance.get_tax_provider_anrok_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderAnrok>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_anrok_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderAnrok**](TaxProviderAnrok.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_anrok_test

> <TaxProviderAnrokTestResult> get_tax_provider_anrok_test

Attempts to connect to Anrok and returns back the response

Attempts to connect to Anrok and returns back the response, including the products configured on the merchant's Anrok account. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_anrok_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderAnrokTestResult>, Integer, Hash)> get_tax_provider_anrok_test_with_http_info

```ruby
begin
  # Attempts to connect to Anrok and returns back the response
  data, status_code, headers = api_instance.get_tax_provider_anrok_test_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderAnrokTestResult>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_anrok_test_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderAnrokTestResult**](TaxProviderAnrokTestResult.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_avalara

> <TaxProviderAvalara> get_tax_provider_avalara

Retrieve the Avalara tax provider

Retrieves the Avalara tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_avalara_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderAvalara>, Integer, Hash)> get_tax_provider_avalara_with_http_info

```ruby
begin
  # Retrieve the Avalara tax provider
  data, status_code, headers = api_instance.get_tax_provider_avalara_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderAvalara>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_avalara_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderAvalara**](TaxProviderAvalara.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_avalara_companies

> <TaxProviderAvalaraCompaniesResult> get_tax_provider_avalara_companies(tax_provider_avalara)

Returns Avalara Tax companies configured by the merchant

Returns Avalara Tax companies configured by the merchant 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_avalara_companies_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderAvalaraCompaniesResult>, Integer, Hash)> get_tax_provider_avalara_companies_with_http_info(tax_provider_avalara)

```ruby
begin
  # Returns Avalara Tax companies configured by the merchant
  data, status_code, headers = api_instance.get_tax_provider_avalara_companies_with_http_info(tax_provider_avalara)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderAvalaraCompaniesResult>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_avalara_companies_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_avalara** | [**TaxProviderAvalara**](TaxProviderAvalara.md) | TaxProviderAvalara object |  |

### Return type

[**TaxProviderAvalaraCompaniesResult**](TaxProviderAvalaraCompaniesResult.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_tax_provider_avalara_test

> <TaxProviderTestResult> get_tax_provider_avalara_test

Attempts to connect to Avalara and returns back the response

Attempts to connect to Avalara and returns back the response. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_avalara_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTestResult>, Integer, Hash)> get_tax_provider_avalara_test_with_http_info

```ruby
begin
  # Attempts to connect to Avalara and returns back the response
  data, status_code, headers = api_instance.get_tax_provider_avalara_test_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTestResult>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_avalara_test_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderTestResult**](TaxProviderTestResult.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_self

> <TaxProviderSelf> get_tax_provider_self

Retrieve the Self tax provider

Retrieves the Self tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_self_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderSelf>, Integer, Hash)> get_tax_provider_self_with_http_info

```ruby
begin
  # Retrieve the Self tax provider
  data, status_code, headers = api_instance.get_tax_provider_self_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderSelf>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_self_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderSelf**](TaxProviderSelf.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_self_countries

> <TaxProviderSelfCountriesResponse> get_tax_provider_self_countries

Retrieve the Self tax provider countries

Retrieves the Self tax provider countries. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_self_countries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderSelfCountriesResponse>, Integer, Hash)> get_tax_provider_self_countries_with_http_info

```ruby
begin
  # Retrieve the Self tax provider countries
  data, status_code, headers = api_instance.get_tax_provider_self_countries_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderSelfCountriesResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_self_countries_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderSelfCountriesResponse**](TaxProviderSelfCountriesResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_self_regions_by_country_code

> <TaxProviderSelfRegionsResponse> get_tax_provider_self_regions_by_country_code(country_code)

Retrieve the Self tax provider regions for a given country code

Retrieves the Self tax provider regions for a given country code. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_self_regions_by_country_code_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderSelfRegionsResponse>, Integer, Hash)> get_tax_provider_self_regions_by_country_code_with_http_info(country_code)

```ruby
begin
  # Retrieve the Self tax provider regions for a given country code
  data, status_code, headers = api_instance.get_tax_provider_self_regions_by_country_code_with_http_info(country_code)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderSelfRegionsResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_self_regions_by_country_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **country_code** | **String** | The country code regions desired. |  |

### Return type

[**TaxProviderSelfRegionsResponse**](TaxProviderSelfRegionsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_sovos

> <TaxProviderSovos> get_tax_provider_sovos

Retrieve the Sovos tax provider

Retrieves the Sovos tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_sovos_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderSovos>, Integer, Hash)> get_tax_provider_sovos_with_http_info

```ruby
begin
  # Retrieve the Sovos tax provider
  data, status_code, headers = api_instance.get_tax_provider_sovos_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderSovos>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_sovos_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderSovos**](TaxProviderSovos.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_sovos_test

> <TaxProviderTestResult> get_tax_provider_sovos_test

Attempts to connect to Sovos and returns back the response

Attempts to connect to Sovos and returns back the response. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_sovos_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTestResult>, Integer, Hash)> get_tax_provider_sovos_test_with_http_info

```ruby
begin
  # Attempts to connect to Sovos and returns back the response
  data, status_code, headers = api_instance.get_tax_provider_sovos_test_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTestResult>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_sovos_test_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderTestResult**](TaxProviderTestResult.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_tax_cloud

> <TaxProviderTaxCloud> get_tax_provider_tax_cloud

Retrieve the TaxCloud tax provider

Retrieves the TaxCloud tax provider. 


### Examples


(No example for this operation).


#### Using the get_tax_provider_tax_cloud_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTaxCloud>, Integer, Hash)> get_tax_provider_tax_cloud_with_http_info

```ruby
begin
  # Retrieve the TaxCloud tax provider
  data, status_code, headers = api_instance.get_tax_provider_tax_cloud_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTaxCloud>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_tax_cloud_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderTaxCloud**](TaxProviderTaxCloud.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_tax_cloud_test

> <TaxProviderTestResult> get_tax_provider_tax_cloud_test

Attempts to connect to TaxCloud and returns back the response

Attempts to connect to TaxCloud with the saved API key and Connection ID and returns back the response. 


### Examples


(No example for this operation).


#### Using the get_tax_provider_tax_cloud_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTestResult>, Integer, Hash)> get_tax_provider_tax_cloud_test_with_http_info

```ruby
begin
  # Attempts to connect to TaxCloud and returns back the response
  data, status_code, headers = api_instance.get_tax_provider_tax_cloud_test_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTestResult>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_tax_cloud_test_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderTestResult**](TaxProviderTestResult.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_tax_jar

> <TaxProviderTaxJar> get_tax_provider_tax_jar

Retrieve the TaxJar tax provider

Retrieves the TaxJar tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_tax_jar_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTaxJar>, Integer, Hash)> get_tax_provider_tax_jar_with_http_info

```ruby
begin
  # Retrieve the TaxJar tax provider
  data, status_code, headers = api_instance.get_tax_provider_tax_jar_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTaxJar>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_tax_jar_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderTaxJar**](TaxProviderTaxJar.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_tax_jar_test

> <TaxProviderTestResult> get_tax_provider_tax_jar_test

Attempts to connect to TaxJar and returns back the response

Attempts to connect to TaxJar and returns back the response. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_tax_jar_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTestResult>, Integer, Hash)> get_tax_provider_tax_jar_test_with_http_info

```ruby
begin
  # Attempts to connect to TaxJar and returns back the response
  data, status_code, headers = api_instance.get_tax_provider_tax_jar_test_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTestResult>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_tax_jar_test_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderTestResult**](TaxProviderTestResult.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_provider_ultra_cart

> <TaxProviderUltraCart> get_tax_provider_ultra_cart

Retrieve the UltraCart tax provider

Retrieves the UltraCart tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_provider_ultra_cart_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderUltraCart>, Integer, Hash)> get_tax_provider_ultra_cart_with_http_info

```ruby
begin
  # Retrieve the UltraCart tax provider
  data, status_code, headers = api_instance.get_tax_provider_ultra_cart_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderUltraCart>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_provider_ultra_cart_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**TaxProviderUltraCart**](TaxProviderUltraCart.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_providers

> <TaxProvidersResponse> get_tax_providers(opts)

Retrieve tax methods

Retrieves tax methods for this account. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the get_tax_providers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProvidersResponse>, Integer, Hash)> get_tax_providers_with_http_info(opts)

```ruby
begin
  # Retrieve tax methods
  data, status_code, headers = api_instance.get_tax_providers_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProvidersResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->get_tax_providers_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **_limit** | **Integer** | The maximum number of records to return on this one API call. (Max 200) | [optional][default to 100] |
| **_offset** | **Integer** | Pagination of the record set.  Offset is a zero based index. | [optional][default to 0] |
| **_expand** | **String** | The object expansion to perform on the result.  See documentation for examples | [optional] |

### Return type

[**TaxProvidersResponse**](TaxProvidersResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## set_active_tax_provider

> <TaxProviderActivateResult> set_active_tax_provider(provider_name)

Toggle a tax provider to active

Toggle a tax provider to active. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the set_active_tax_provider_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderActivateResult>, Integer, Hash)> set_active_tax_provider_with_http_info(provider_name)

```ruby
begin
  # Toggle a tax provider to active
  data, status_code, headers = api_instance.set_active_tax_provider_with_http_info(provider_name)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderActivateResult>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->set_active_tax_provider_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **provider_name** | **String** | The tax provider to set active. |  |

### Return type

[**TaxProviderActivateResult**](TaxProviderActivateResult.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_tax_provider_anrok

> <TaxProviderAnrok> update_tax_provider_anrok(tax_provider_anrok)

Update the Anrok tax provider

Update the Anrok tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_anrok_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderAnrok>, Integer, Hash)> update_tax_provider_anrok_with_http_info(tax_provider_anrok)

```ruby
begin
  # Update the Anrok tax provider
  data, status_code, headers = api_instance.update_tax_provider_anrok_with_http_info(tax_provider_anrok)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderAnrok>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_anrok_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_anrok** | [**TaxProviderAnrok**](TaxProviderAnrok.md) | TaxProviderAnrok object |  |

### Return type

[**TaxProviderAnrok**](TaxProviderAnrok.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_avalara

> <TaxProviderAvalara> update_tax_provider_avalara(tax_provider_avalara)

Update the Avalara tax provider

Update the Avalara tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_avalara_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderAvalara>, Integer, Hash)> update_tax_provider_avalara_with_http_info(tax_provider_avalara)

```ruby
begin
  # Update the Avalara tax provider
  data, status_code, headers = api_instance.update_tax_provider_avalara_with_http_info(tax_provider_avalara)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderAvalara>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_avalara_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_avalara** | [**TaxProviderAvalara**](TaxProviderAvalara.md) | TaxProviderAvalara object |  |

### Return type

[**TaxProviderAvalara**](TaxProviderAvalara.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_self

> <TaxProviderSelf> update_tax_provider_self(tax_provider_self)

Update the Self tax provider

Update the Self tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_self_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderSelf>, Integer, Hash)> update_tax_provider_self_with_http_info(tax_provider_self)

```ruby
begin
  # Update the Self tax provider
  data, status_code, headers = api_instance.update_tax_provider_self_with_http_info(tax_provider_self)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderSelf>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_self_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_self** | [**TaxProviderSelf**](TaxProviderSelf.md) | TaxProviderSelf object |  |

### Return type

[**TaxProviderSelf**](TaxProviderSelf.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_self_city

> <TaxCity> update_tax_provider_self_city(city, tax_city)

Updates a Self tax provider city

Updates a Self tax provider city. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_self_city_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxCity>, Integer, Hash)> update_tax_provider_self_city_with_http_info(city, tax_city)

```ruby
begin
  # Updates a Self tax provider city
  data, status_code, headers = api_instance.update_tax_provider_self_city_with_http_info(city, tax_city)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxCity>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_self_city_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **city** | **String** | The city being updated. |  |
| **tax_city** | [**TaxCity**](TaxCity.md) | tax city to be updated |  |

### Return type

[**TaxCity**](TaxCity.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_self_country

> <TaxCountry> update_tax_provider_self_country(country_code, tax_country)

Updates a Self tax provider country

Updates a Self tax provider country. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_self_country_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxCountry>, Integer, Hash)> update_tax_provider_self_country_with_http_info(country_code, tax_country)

```ruby
begin
  # Updates a Self tax provider country
  data, status_code, headers = api_instance.update_tax_provider_self_country_with_http_info(country_code, tax_country)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxCountry>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_self_country_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **country_code** | **String** | The country code being updated. |  |
| **tax_country** | [**TaxCountry**](TaxCountry.md) | tax country to be updated |  |

### Return type

[**TaxCountry**](TaxCountry.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_self_county

> <TaxCounty> update_tax_provider_self_county(county, tax_county)

Updates a Self tax provider county

Updates a Self tax provider county. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_self_county_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxCounty>, Integer, Hash)> update_tax_provider_self_county_with_http_info(county, tax_county)

```ruby
begin
  # Updates a Self tax provider county
  data, status_code, headers = api_instance.update_tax_provider_self_county_with_http_info(county, tax_county)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxCounty>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_self_county_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **county** | **String** | The county being updated. |  |
| **tax_county** | [**TaxCounty**](TaxCounty.md) | tax county to be updated |  |

### Return type

[**TaxCounty**](TaxCounty.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_self_postal_code

> <TaxPostalCode> update_tax_provider_self_postal_code(postal_code, tax_postal_code)

Updates a Self tax provider postalCode

Updates a Self tax provider postalCode. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_self_postal_code_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxPostalCode>, Integer, Hash)> update_tax_provider_self_postal_code_with_http_info(postal_code, tax_postal_code)

```ruby
begin
  # Updates a Self tax provider postalCode
  data, status_code, headers = api_instance.update_tax_provider_self_postal_code_with_http_info(postal_code, tax_postal_code)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxPostalCode>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_self_postal_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **postal_code** | **String** | The postal code being updated. |  |
| **tax_postal_code** | [**TaxPostalCode**](TaxPostalCode.md) | tax postal code to be updated |  |

### Return type

[**TaxPostalCode**](TaxPostalCode.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_self_state

> <TaxState> update_tax_provider_self_state(state_code, tax_state)

Updates a Self tax provider state

Updates a Self tax provider state. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_self_state_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxState>, Integer, Hash)> update_tax_provider_self_state_with_http_info(state_code, tax_state)

```ruby
begin
  # Updates a Self tax provider state
  data, status_code, headers = api_instance.update_tax_provider_self_state_with_http_info(state_code, tax_state)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxState>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_self_state_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **state_code** | **String** | The state code being updated. |  |
| **tax_state** | [**TaxState**](TaxState.md) | tax state to be updated |  |

### Return type

[**TaxState**](TaxState.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_sovos

> <TaxProviderSovos> update_tax_provider_sovos(tax_provider_sovos)

Update the Sovos tax provider

Update the Sovos tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_sovos_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderSovos>, Integer, Hash)> update_tax_provider_sovos_with_http_info(tax_provider_sovos)

```ruby
begin
  # Update the Sovos tax provider
  data, status_code, headers = api_instance.update_tax_provider_sovos_with_http_info(tax_provider_sovos)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderSovos>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_sovos_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_sovos** | [**TaxProviderSovos**](TaxProviderSovos.md) | TaxProviderSovos object |  |

### Return type

[**TaxProviderSovos**](TaxProviderSovos.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_tax_cloud

> <TaxProviderTaxCloud> update_tax_provider_tax_cloud(tax_provider_taxcloud)

Update the TaxCloud tax provider

Update the TaxCloud tax provider. 


### Examples


(No example for this operation).


#### Using the update_tax_provider_tax_cloud_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTaxCloud>, Integer, Hash)> update_tax_provider_tax_cloud_with_http_info(tax_provider_taxcloud)

```ruby
begin
  # Update the TaxCloud tax provider
  data, status_code, headers = api_instance.update_tax_provider_tax_cloud_with_http_info(tax_provider_taxcloud)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTaxCloud>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_tax_cloud_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_taxcloud** | [**TaxProviderTaxCloud**](TaxProviderTaxCloud.md) | TaxProviderTaxCloud object |  |

### Return type

[**TaxProviderTaxCloud**](TaxProviderTaxCloud.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_tax_jar

> <TaxProviderTaxJar> update_tax_provider_tax_jar(tax_provider_tax_jar)

Update the TaxJar tax provider

Update the TaxJar tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_tax_jar_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderTaxJar>, Integer, Hash)> update_tax_provider_tax_jar_with_http_info(tax_provider_tax_jar)

```ruby
begin
  # Update the TaxJar tax provider
  data, status_code, headers = api_instance.update_tax_provider_tax_jar_with_http_info(tax_provider_tax_jar)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderTaxJar>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_tax_jar_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_tax_jar** | [**TaxProviderTaxJar**](TaxProviderTaxJar.md) | TaxProviderTaxJar object |  |

### Return type

[**TaxProviderTaxJar**](TaxProviderTaxJar.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_tax_provider_ultra_cart

> <TaxProviderUltraCart> update_tax_provider_ultra_cart(tax_provider_ultracart)

Update the UltraCart tax provider

Update the UltraCart tax provider. 


### Examples

```ruby
# Internal API.  No samples are provided as merchants will never need this api method
```


#### Using the update_tax_provider_ultra_cart_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxProviderUltraCart>, Integer, Hash)> update_tax_provider_ultra_cart_with_http_info(tax_provider_ultracart)

```ruby
begin
  # Update the UltraCart tax provider
  data, status_code, headers = api_instance.update_tax_provider_ultra_cart_with_http_info(tax_provider_ultracart)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxProviderUltraCart>
rescue UltracartClient::ApiError => e
  puts "Error when calling TaxApi->update_tax_provider_ultra_cart_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_provider_ultracart** | [**TaxProviderUltraCart**](TaxProviderUltraCart.md) | TaxProviderUltraCart object |  |

### Return type

[**TaxProviderUltraCart**](TaxProviderUltraCart.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

