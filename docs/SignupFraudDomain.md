# WhoisFreaks::SignupFraudDomain

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | The email&#39;s domain. | [optional] |
| **is_trusted_provider** | **Boolean** | Well-established email provider. | [optional] |
| **is_known_abusive** | **Boolean** | Known disposable or abusive email provider (a hard block). | [optional] |
| **registered** | **Boolean** | The domain is registered. | [optional] |
| **created_date** | **Date** | Registration date. | [optional] |
| **updated_date** | **Date** | Last update of the registration. | [optional] |
| **expiry_date** | **Date** | Expiry date. | [optional] |
| **age_days** | **Integer** | Days since registration. | [optional] |
| **registrar** | **String** | Registrar name. | [optional] |
| **privacy_whois** | **Boolean** | The registrant is hidden or redacted. | [optional] |
| **mx_records** | **Array&lt;String&gt;** | The domain&#39;s mail servers. | [optional] |
| **mx_provider** | **String** | Mail provider recognised from the MX records, such as google, microsoft, zoho, proofpoint. | [optional] |
| **has_null_mx** | **Boolean** | The domain publishes a null MX and accepts no email (a hard block). | [optional] |
| **disposable_mx_host** | **String** | The mail server shared with known disposable services, when one is found. | [optional] |
| **has_spf** | **Boolean** | The domain publishes an SPF record. | [optional] |
| **has_dmarc** | **Boolean** | The domain publishes a DMARC record. | [optional] |
| **dmarc_policy** | **String** | The DMARC policy, when DMARC exists. | [optional] |
| **is_risky_tld** | **Boolean** | The TLD is frequently abused. | [optional] |
| **is_spam_listed** | **Boolean** | The domain is listed in spam databases. | [optional] |
| **reputation** | [**SignupFraudDomainReputation**](SignupFraudDomainReputation.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SignupFraudDomain.new(
  name: null,
  is_trusted_provider: null,
  is_known_abusive: null,
  registered: null,
  created_date: null,
  updated_date: null,
  expiry_date: null,
  age_days: null,
  registrar: null,
  privacy_whois: null,
  mx_records: null,
  mx_provider: null,
  has_null_mx: null,
  disposable_mx_host: null,
  has_spf: null,
  has_dmarc: null,
  dmarc_policy: null,
  is_risky_tld: null,
  is_spam_listed: null,
  reputation: null
)
```

