# WhoisFreaks::SignupFraudDetectionApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**signup_fraud_check**](SignupFraudDetectionApi.md#signup_fraud_check) | **POST** /v1.0/signup/fraud | Signup Fraud Check |


## signup_fraud_check

> <SignupFraudResponse> signup_fraud_check(signup_fraud_request)

Signup Fraud Check

Send the email address from your signup form, and optionally the signup IP and the country the user gave, and get back one decision (allow, review or block), a risk score from 0 to 100 and the reasons behind it. The mailbox, the email's domain (WHOIS, DNS and Domain Reputation) and the IP (IP Reputation) are checked in parallel; the answer comes within 5 seconds, or 15 seconds with deep_search. If one check is slow or fails, the API still answers 200 with a verdict from the checks that completed. Emails and IPs are not stored or logged.

### Examples

```ruby
require 'time'
require 'whoisfreaks'
# setup authorization
WhoisFreaks.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['apiKey'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['apiKey'] = 'Bearer'
end

api_instance = WhoisFreaks::SignupFraudDetectionApi.new
signup_fraud_request = WhoisFreaks::SignupFraudRequest.new({email: 'email_example'}) # SignupFraudRequest | 

begin
  # Signup Fraud Check
  result = api_instance.signup_fraud_check(signup_fraud_request)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SignupFraudDetectionApi->signup_fraud_check: #{e}"
end
```

#### Using the signup_fraud_check_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SignupFraudResponse>, Integer, Hash)> signup_fraud_check_with_http_info(signup_fraud_request)

```ruby
begin
  # Signup Fraud Check
  data, status_code, headers = api_instance.signup_fraud_check_with_http_info(signup_fraud_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SignupFraudResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SignupFraudDetectionApi->signup_fraud_check_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **signup_fraud_request** | [**SignupFraudRequest**](SignupFraudRequest.md) |  |  |

### Return type

[**SignupFraudResponse**](SignupFraudResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

