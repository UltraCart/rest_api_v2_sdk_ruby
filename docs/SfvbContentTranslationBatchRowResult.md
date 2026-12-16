# UltracartClient::SfvbContentTranslationBatchRowResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **blog_post_oid** | **Integer** | The blog post, on the batch for blog posts. | [optional] |
| **current_sha256** | **String** | The state of this field and language now.  Send it back to apply. | [optional] |
| **current_source** | **String** | What shoppers see now in this language. | [optional] |
| **field** | **String** | The field, normalized. | [optional] |
| **language** | **String** | The language code. | [optional] |
| **message** | **String** | Why a row is invalid, skipped, stale, error or deferred. | [optional] |
| **path** | **String** | The page path, normalized, on the batch for pages. | [optional] |
| **result** | **String** | change from a dry run, updated after an apply, skipped_hand (a hand translation is there and is never overwritten), stale (changed since the dry run), not_found, invalid, error when it could not be stored, or deferred when the apply ran out of time before reaching it (nothing changed, send it again). | [optional] |
| **row** | **Integer** | The row&#39;s position in the request, from 1. | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbContentTranslationBatchRowResult.new(
  blog_post_oid: null,
  current_sha256: null,
  current_source: null,
  field: null,
  language: null,
  message: null,
  path: null,
  result: null,
  row: null
)
```

