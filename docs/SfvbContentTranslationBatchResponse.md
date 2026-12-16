# UltracartClient::SfvbContentTranslationBatchResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **applied** | **Boolean** | True after an apply. | [optional] |
| **change** | **Integer** | Rows that would be stored, from a dry run. | [optional] |
| **deferred** | **Integer** | Rows the apply ran out of time for.  Nothing about them changed; send them again as a new batch. | [optional] |
| **error** | **Integer** | Rows that could not be stored, after an apply. | [optional] |
| **fields** | **Array&lt;String&gt;** | The fields of the rows that would be stored, or were. | [optional] |
| **invalid** | **Integer** | Rows refused by the checks. | [optional] |
| **languages** | **Array&lt;String&gt;** | The languages of the rows that would be stored, or were. | [optional] |
| **not_found** | **Integer** | Rows naming a blog post or page that does not exist on this storefront. | [optional] |
| **plan_hash** | **String** | The hash of the rows answered as change, with their current_sha256.  Apply exactly those rows with this hash. | [optional] |
| **rows** | [**Array&lt;SfvbContentTranslationBatchRowResult&gt;**](SfvbContentTranslationBatchRowResult.md) | One result per row, in request order. | [optional] |
| **skipped_hand** | **Integer** | Rows left alone because a hand translation is already there. | [optional] |
| **stale** | **Integer** | Rows skipped because the translation changed since the dry run. | [optional] |
| **subject_count** | **Integer** | Distinct blog posts or pages with at least one row that would be stored, or was. | [optional] |
| **total** | **Integer** | Rows checked. | [optional] |
| **updated** | **Integer** | Rows stored, after an apply. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbContentTranslationBatchResponse.new(
  applied: null,
  change: null,
  deferred: null,
  error: null,
  fields: null,
  invalid: null,
  languages: null,
  not_found: null,
  plan_hash: null,
  rows: null,
  skipped_hand: null,
  stale: null,
  subject_count: null,
  total: null,
  updated: null
)
```

