# UltracartClient::BulkApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**bulk_cancel_job**](BulkApi.md#bulk_cancel_job) | **DELETE** /bulk/{object}/{job_id} | Request cancellation of a bulk job |
| [**bulk_generate_upload_url**](BulkApi.md#bulk_generate_upload_url) | **POST** /bulk/{object}/upload-url | Generate a presigned upload URL for a bulk payload |
| [**bulk_get_job**](BulkApi.md#bulk_get_job) | **GET** /bulk/{object}/{job_id} | Retrieve a bulk job&#39;s status and counts |
| [**bulk_get_job_records**](BulkApi.md#bulk_get_job_records) | **GET** /bulk/{object}/{job_id}/records | Paginate a bulk job&#39;s per-record results |
| [**bulk_list_jobs**](BulkApi.md#bulk_list_jobs) | **GET** /bulk/{object} | List bulk jobs for the calling merchant |
| [**bulk_submit_job**](BulkApi.md#bulk_submit_job) | **POST** /bulk/{object} | Submit a bulk job |


## bulk_cancel_job

> bulk_cancel_job(object, job_id)

Request cancellation of a bulk job

Queued jobs cancel immediately (200). In-progress jobs finalize as cancelled between records (202); already-processed records stand. 


### Examples

```ruby
# frozen_string_literal: true

# bulk_cancel_job requests cancellation of a bulk job.
# WARNING: this changes data.  The job stops processing and cannot be resumed.
#
# Parameters:
#   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
#   job_id  - required.  The job id returned by bulk_submit_job or bulk_list_jobs.
#
# Behavior:
#   - A queued job is cancelled immediately (HTTP 200).
#   - An in_progress job is finalized as cancelled between records (HTTP 202).  Records that were
#     already processed are NOT rolled back; they stand.
#   - Only queued or in_progress jobs can be cancelled.  A job that already reached a terminal
#     status (succeeded, partial_success, failed, cancelled) cannot be cancelled.
#
# There is no response body.  Call bulk_get_job afterwards to confirm the job reached 'cancelled'.

require_relative '../constants'
require 'ultracart_api'

bulk_api = UltracartClient::BulkApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

object_type = 'customer'
# Replace with the id of a queued or in_progress job.  Find one with bulk_list_jobs.rb using status 'queued'.
job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'

begin
  bulk_api.bulk_cancel_job(object_type, job_id)
  puts "Cancellation requested for job #{job_id}"
rescue UltracartClient::ApiError => e
  puts "An error occurred: #{e.response_body || e.message}"
end
```


#### Using the bulk_cancel_job_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> bulk_cancel_job_with_http_info(object, job_id)

```ruby
begin
  # Request cancellation of a bulk job
  data, status_code, headers = api_instance.bulk_cancel_job_with_http_info(object, job_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue UltracartClient::ApiError => e
  puts "Error when calling BulkApi->bulk_cancel_job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **object** | **String** | Object type |  |
| **job_id** | **String** | The bulk job id |  |

### Return type

nil (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulk_generate_upload_url

> <BulkUploadUrlResponse> bulk_generate_upload_url(object)

Generate a presigned upload URL for a bulk payload

Returns a presigned S3 PUT URL the merchant uploads NDJSON to, plus the s3_key to pass to submit. 


### Examples

```ruby
# frozen_string_literal: true

# bulk_generate_upload_url is step one of every bulk job.  It returns a presigned S3 PUT URL that you
# upload your NDJSON payload to, plus the s3_key you pass to bulk_submit_job afterwards.
#
# Parameters:
#   object  - required.  The bulk object type the payload will contain: 'order' or 'customer'.
#
# Response fields:
#   upload_url   - presigned S3 URL.  Upload with a plain HTTP PUT (Content-Type: application/x-ndjson).
#                  The URL carries its own auth, so the PUT does NOT go through the SDK.
#   s3_key       - opaque reference to pass back as BulkJobRequest.s3_key on bulk_submit_job.
#   expires_at   - the upload URL stops working after this time.
#   max_records  - the most NDJSON lines a single job may contain.
#
# The payload is NDJSON: one minified JSON object per line, LF separated, UTF-8, no array wrapper.
# Each line also carries a top-level _merchant_record_id used for de-duplication.
#
# Calling this endpoint does not change any data, but it does issue a new upload slot each time.
# See bulk_import_orders.rb and bulk_upsert_customers.rb for the complete upload, submit and poll flow.

require_relative '../constants'
require 'ultracart_api'

bulk_api = UltracartClient::BulkApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

object_type = 'customer'

begin
  api_response = bulk_api.bulk_generate_upload_url(object_type)

  puts "upload_url=#{api_response.upload_url}"
  puts "s3_key=#{api_response.s3_key}"
  puts "expires_at=#{api_response.expires_at}"
  puts "max_records=#{api_response.max_records}"
rescue UltracartClient::ApiError => e
  puts "An error occurred: #{e.response_body || e.message}"
end
```


#### Using the bulk_generate_upload_url_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkUploadUrlResponse>, Integer, Hash)> bulk_generate_upload_url_with_http_info(object)

```ruby
begin
  # Generate a presigned upload URL for a bulk payload
  data, status_code, headers = api_instance.bulk_generate_upload_url_with_http_info(object)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkUploadUrlResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling BulkApi->bulk_generate_upload_url_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **object** | **String** | Object type |  |

### Return type

[**BulkUploadUrlResponse**](BulkUploadUrlResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulk_get_job

> <BulkJobResponse> bulk_get_job(object, job_id)

Retrieve a bulk job's status and counts


### Examples

```ruby
# frozen_string_literal: true

# bulk_get_job retrieves a single bulk job's status and record counts.  This is a read-only call
# and is what you poll after bulk_submit_job until the job reaches a terminal status.
#
# Parameters:
#   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
#   job_id  - required.  The job id returned by bulk_submit_job or bulk_list_jobs.
#
# Job status values: queued, in_progress, succeeded, partial_success, failed, cancelled.
# The last four are terminal.  queue_position is only populated for queued jobs.
# results_summary_url is a short-lived presigned link to the per-record results file once the
# job has finished.  Use bulk_get_job_records to page through results through the API instead.
#
# Bulk endpoints have their own rate-limit bucket, so polling does not consume your normal REST
# budget, but please still poll politely (every few seconds).

require_relative '../constants'
require 'ultracart_api'

bulk_api = UltracartClient::BulkApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

object_type = 'customer'
job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c' # replace with your own job id (see bulk_list_jobs.rb)

begin
  job = bulk_api.bulk_get_job(object_type, job_id).bulk_job

  puts "Job #{job.job_id} (#{job.object} #{job.operation})"
  puts "  status=#{job.status}"
  puts "  submitted_at=#{job.submitted_at} started_at=#{job.started_at} completed_at=#{job.completed_at}"
  puts "  total=#{job.total_records} processed=#{job.processed_records} success=#{job.success_count} " \
       "failed=#{job.fail_count} duplicate=#{job.duplicate_count}"
  puts "  queue_position=#{job.queue_position}" if job.status == 'queued'
  puts "  error_code=#{job.error_code}" if job.error_code
rescue UltracartClient::ApiError => e
  puts "An error occurred: #{e.response_body || e.message}"
end
```


#### Using the bulk_get_job_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkJobResponse>, Integer, Hash)> bulk_get_job_with_http_info(object, job_id)

```ruby
begin
  # Retrieve a bulk job's status and counts
  data, status_code, headers = api_instance.bulk_get_job_with_http_info(object, job_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkJobResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling BulkApi->bulk_get_job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **object** | **String** | Object type |  |
| **job_id** | **String** | The bulk job id |  |

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulk_get_job_records

> <BulkRecordsResponse> bulk_get_job_records(object, job_id, opts)

Paginate a bulk job's per-record results


### Examples

```ruby
# frozen_string_literal: true

# bulk_get_job_records pages through the per-record results of a bulk job.  This is a read-only call.
#
# Parameters:
#   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
#   job_id  - required.  The job id returned by bulk_submit_job or bulk_list_jobs.
#   opts[:status] - optional.  Filter by per-record result status: success, failed or duplicate.
#   opts[:cursor] - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
#   opts[:limit]  - optional.  Page size (default 100, max 1000).
#
# Each BulkRecord reports the NDJSON line_number, your merchant_record_id, the record status,
# the UltraCart id it landed as (uc_id), and for upsert jobs the action taken (inserted or updated).
# Failed records carry an error_code and error_message.
#
# The most common use is listing only the failed records so they can be fixed and resubmitted.
# A job with no matching records returns an empty records list.  That is a success, not an error.

require_relative '../constants'
require 'ultracart_api'

bulk_api = UltracartClient::BulkApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

object_type = 'customer'
job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c' # replace with your own job id (see bulk_list_jobs.rb)

begin
  cursor = nil
  loop do
    opts = { limit: 100 }
    # opts[:status] = 'failed' # optional: only show failed records
    opts[:cursor] = cursor if cursor

    api_response = bulk_api.bulk_get_job_records(object_type, job_id, opts)

    (api_response.records || []).each do |record|
      puts "line #{record.line_number} [#{record.merchant_record_id}] status=#{record.status} " \
           "action=#{record.action} uc_id=#{record.uc_id}"
      puts "    #{record.error_code}: #{record.error_message}" if record.error_code
    end

    cursor = api_response.next_cursor
    break unless cursor
  end

  puts "Done listing records for job #{job_id}"
rescue UltracartClient::ApiError => e
  puts "An error occurred: #{e.response_body || e.message}"
end
```


#### Using the bulk_get_job_records_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkRecordsResponse>, Integer, Hash)> bulk_get_job_records_with_http_info(object, job_id, opts)

```ruby
begin
  # Paginate a bulk job's per-record results
  data, status_code, headers = api_instance.bulk_get_job_records_with_http_info(object, job_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkRecordsResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling BulkApi->bulk_get_job_records_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **object** | **String** | Object type |  |
| **job_id** | **String** | The bulk job id |  |
| **status** | **String** | Filter by per-record result status (success, failed, duplicate) | [optional] |
| **cursor** | **String** | Opaque pagination cursor | [optional] |
| **limit** | **Integer** | Page size (default 100, max 1000) | [optional] |

### Return type

[**BulkRecordsResponse**](BulkRecordsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulk_list_jobs

> <BulkJobsResponse> bulk_list_jobs(object, opts)

List bulk jobs for the calling merchant


### Examples

```ruby
# frozen_string_literal: true

# bulk_list_jobs lists the bulk jobs submitted by the calling merchant for one object type.
# This is a read-only call.
#
# Parameters:
#   object  - required.  The bulk object type: 'order' or 'customer'.
#   opts[:status] - optional.  Filter by job status: queued, in_progress, succeeded, partial_success,
#                   failed or cancelled.
#   opts[:cursor] - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
#   opts[:limit]  - optional.  Page size (default 100, max 1000).
#
# Each BulkJob carries its job_id, status, operation (insert or upsert) and the record counts
# (total_records, processed_records, success_count, fail_count, duplicate_count).  A merchant may
# only have one active job at a time; additional submissions queue and report a queue_position.
#
# A merchant with no bulk jobs gets back an empty bulk_jobs list.  That is a success, not an error.

require_relative '../constants'
require 'ultracart_api'

bulk_api = UltracartClient::BulkApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

object_type = 'customer'

begin
  cursor = nil
  loop do
    opts = { limit: 100 }
    # opts[:status] = 'succeeded' # optional status filter
    opts[:cursor] = cursor if cursor

    api_response = bulk_api.bulk_list_jobs(object_type, opts)

    (api_response.bulk_jobs || []).each do |job|
      puts "#{job.job_id} status=#{job.status} operation=#{job.operation} submitted_at=#{job.submitted_at}"
      puts "    total=#{job.total_records} processed=#{job.processed_records} success=#{job.success_count} " \
           "failed=#{job.fail_count} duplicate=#{job.duplicate_count}"
    end

    cursor = api_response.next_cursor
    break unless cursor
  end
rescue UltracartClient::ApiError => e
  puts "An error occurred: #{e.response_body || e.message}"
end
```


#### Using the bulk_list_jobs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkJobsResponse>, Integer, Hash)> bulk_list_jobs_with_http_info(object, opts)

```ruby
begin
  # List bulk jobs for the calling merchant
  data, status_code, headers = api_instance.bulk_list_jobs_with_http_info(object, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkJobsResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling BulkApi->bulk_list_jobs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **object** | **String** | Object type |  |
| **status** | **String** | Filter by job status | [optional] |
| **cursor** | **String** | Opaque pagination cursor | [optional] |
| **limit** | **Integer** | Page size (default 100, max 1000) | [optional] |

### Return type

[**BulkJobsResponse**](BulkJobsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulk_submit_job

> <BulkJobResponse> bulk_submit_job(object, bulk_job)

Submit a bulk job

Submits a job referencing a previously uploaded NDJSON object. One active job per merchant; additional submissions queue. The bulk surface is write-only (insert / upsert); it has no bulk read or export operation. 


### Examples

```ruby
# frozen_string_literal: true

# bulk_submit_job submits a bulk job that processes an NDJSON file you already uploaded.
# WARNING: this changes data.  Every line in the uploaded file is inserted (or upserted) as a real record.
#
# Parameters:
#   object   - required.  The bulk object type: 'order' or 'customer'.
#   bulk_job - required.  A BulkJobRequest with:
#       s3_key          - required.  The s3_key returned by bulk_generate_upload_url, after you have PUT
#                         your NDJSON to the matching upload_url.
#       operation       - 'insert' (create only, the default) or 'upsert' (create or replace).
#                         upsert is currently supported for 'customer' only; upsert on 'order' is a 400.
#       webhook_url     - optional.  UltraCart POSTs to this URL once when the job completes.
#       webhook_secret  - optional.  Echoed in the completion POST's Authorization header.
#
# Only one job per merchant is active at a time.  Additional submissions queue and report a
# queue_position.  Poll bulk_get_job until the status is succeeded, partial_success, failed or
# cancelled, then use bulk_get_job_records to review per-record results.
#
# The bulk surface is write-only.  There is no bulk read or export operation.
# See bulk_import_orders.rb and bulk_upsert_customers.rb for the complete upload, submit and poll flow.

require_relative '../constants'
require 'ultracart_api'

bulk_api = UltracartClient::BulkApi.new_using_api_key(Constants::API_KEY, Constants::VERIFY_SSL, Constants::DEBUG_MODE)

object_type = 'customer'

# The s3_key comes from bulk_generate_upload_url.  Upload your NDJSON to its upload_url first.
s3_key = 'REPLACE_WITH_S3_KEY_FROM_BULK_GENERATE_UPLOAD_URL'

bulk_job_request = UltracartClient::BulkJobRequest.new
bulk_job_request.s3_key = s3_key
bulk_job_request.operation = 'insert'
# bulk_job_request.webhook_url = 'https://example.com/hooks/bulk' # optional completion POST
# bulk_job_request.webhook_secret = 'my-shared-secret'            # optional

begin
  job = bulk_api.bulk_submit_job(object_type, bulk_job_request).bulk_job

  puts "Submitted job #{job.job_id} status=#{job.status} operation=#{job.operation}"
  puts "  queue_position=#{job.queue_position}" if job.status == 'queued'
rescue UltracartClient::ApiError => e
  puts "An error occurred: #{e.response_body || e.message}"
end
```


#### Using the bulk_submit_job_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkJobResponse>, Integer, Hash)> bulk_submit_job_with_http_info(object, bulk_job)

```ruby
begin
  # Submit a bulk job
  data, status_code, headers = api_instance.bulk_submit_job_with_http_info(object, bulk_job)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkJobResponse>
rescue UltracartClient::ApiError => e
  puts "Error when calling BulkApi->bulk_submit_job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **object** | **String** | Object type |  |
| **bulk_job** | [**BulkJobRequest**](BulkJobRequest.md) | Bulk job submission |  |

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json

