# UltracartClient::SfvbApprovalCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **action** | **String** | The gated action to approve. | [optional] |
| **affiliate_network** | [**SfvbAffiliateNetworkRequest**](SfvbAffiliateNetworkRequest.md) |  | [optional] |
| **comms_list_import** | [**SfvbCommsProviderImportRequest**](SfvbCommsProviderImportRequest.md) |  | [optional] |
| **comms_settings** | [**SfvbCommsSettingsUpdateRequest**](SfvbCommsSettingsUpdateRequest.md) |  | [optional] |
| **content** | **String** | For a file.put_script write, the exact script to be written, at most 256 KB, and for a file.put_template write the exact template.  For tracking_html.put, the exact HTML the write will send, at most 256 KB.  UltraCart reviews it and keeps only its hash, so send the same bytes again on the write.  Leave it out for a revert, which names params.version. | [optional] |
| **content_translation_rows** | [**Array&lt;SfvbContentTranslationBatchRow&gt;**](SfvbContentTranslationBatchRow.md) | For content.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with blog_post_oid or path, field, language, text and current_sha256.  UltraCart keeps only their hash. | [optional] |
| **delegate_email** | **String** | Optional.  The email of a colleague on this account who should decide the request instead of the person who signed in.  They must hold an admin permission that covers the action; they get an email with a link and decide with their own authenticator code.  Any colleague who can&#39;t be used is refused with sfvb.delegate_not_allowed, for every reason alike.  The approval stays yours to poll and use. | [optional] |
| **experiment_start** | [**SfvbExperimentStartRequest**](SfvbExperimentStartRequest.md) |  | [optional] |
| **flow_backfill** | [**SfvbFlowBackfillRequest**](SfvbFlowBackfillRequest.md) |  | [optional] |
| **item_attribute_rows** | [**Array&lt;SfvbItemAttributeBatchRow&gt;**](SfvbItemAttributeBatchRow.md) | For item.attribute_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid and current_sha256.  UltraCart keeps only their hash. | [optional] |
| **item_default_page_rows** | [**Array&lt;SfvbItemDefaultPageRow&gt;**](SfvbItemDefaultPageRow.md) | For item.default_page, exactly the rows the apply will send - the dry run&#39;s ready rows, each with merchant_item_oid, page_oid and current_sha256.  UltraCart keeps only their hash. | [optional] |
| **item_preorder** | [**SfvbItemPreorderRequest**](SfvbItemPreorderRequest.md) |  | [optional] |
| **item_preorder_children** | [**SfvbItemPreorderChildrenRequest**](SfvbItemPreorderChildrenRequest.md) |  | [optional] |
| **item_pricing** | [**SfvbItemPricingRequest**](SfvbItemPricingRequest.md) |  | [optional] |
| **item_translation_rows** | [**Array&lt;SfvbItemTranslationBatchRow&gt;**](SfvbItemTranslationBatchRow.md) | For item.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid, field, language, text and current_sha256.  UltraCart keeps only their hash. | [optional] |
| **item_variations** | [**SfvbItemVariationsRequest**](SfvbItemVariationsRequest.md) |  | [optional] |
| **params** | [**SfvbApprovalParams**](SfvbApprovalParams.md) |  | [optional] |
| **postcard_test_mail** | [**SfvbCommsTestPostcardRequest**](SfvbCommsTestPostcardRequest.md) |  | [optional] |
| **reason** | **String** | Why the agent wants to do this, in a sentence.  Shown to the person as unverified text, capped at 500 characters. | [optional] |
| **redirect_rows** | [**Array&lt;SfvbRedirectDeleteRow&gt;**](SfvbRedirectDeleteRow.md) | For redirect.delete_batch, exactly the rows the batch delete will send, up to 5,000, each with its hash_sha256.  UltraCart keeps only their hash. | [optional] |
| **segment_update** | [**SfvbCommsSegmentWriteRequest**](SfvbCommsSegmentWriteRequest.md) |  | [optional] |
| **site_seo** | [**SfvbSiteSeoRequest**](SfvbSiteSeoRequest.md) |  | [optional] |
| **smart_attribution** | [**SfvbSmartAttributionRequest**](SfvbSmartAttributionRequest.md) |  | [optional] |
| **tracking_provider** | [**SfvbTrackingProviderRequest**](SfvbTrackingProviderRequest.md) |  | [optional] |
| **transactional_email** | [**SfvbTransactionalEmailUpdateRequest**](SfvbTransactionalEmailUpdateRequest.md) |  | [optional] |

## Example

```ruby
require 'ultracart_api'

instance = UltracartClient::SfvbApprovalCreateRequest.new(
  action: null,
  affiliate_network: null,
  comms_list_import: null,
  comms_settings: null,
  content: null,
  content_translation_rows: null,
  delegate_email: null,
  experiment_start: null,
  flow_backfill: null,
  item_attribute_rows: null,
  item_default_page_rows: null,
  item_preorder: null,
  item_preorder_children: null,
  item_pricing: null,
  item_translation_rows: null,
  item_variations: null,
  params: null,
  postcard_test_mail: null,
  reason: null,
  redirect_rows: null,
  segment_update: null,
  site_seo: null,
  smart_attribution: null,
  tracking_provider: null,
  transactional_email: null
)
```

