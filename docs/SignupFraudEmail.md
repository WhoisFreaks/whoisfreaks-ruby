# WhoisFreaks::SignupFraudEmail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **address** | **String** | The address as sent. | [optional] |
| **normalized** | **String** | The address with +tags removed (and dots removed for Gmail). | [optional] |
| **is_free_provider** | **Boolean** | The domain is a free mail provider such as Gmail or Outlook. | [optional] |
| **is_disposable** | **Boolean** | The domain is a disposable or temporary email service. | [optional] |
| **is_role** | **Boolean** | Role or shared address (admin@, info@, support@...). | [optional] |
| **is_subaddressed** | **Boolean** | The address uses a +tag. | [optional] |
| **is_relay** | **Boolean** | Privacy relay or alias, such as Apple Hide My Email. | [optional] |
| **username_random_score** | **Float** | 0 to 1, how machine-generated the username looks. Higher is more random. | [optional] |
| **did_you_mean** | **String** | The likely intended address when the domain looks like a typo of a popular mail domain. Present only then. | [optional] |
| **deliverability** | **String** | Result of the mailbox check. Present only when the mailbox was checked. | [optional] |
| **is_catch_all** | **Boolean** | The domain accepts mail for any address. Mailbox check only. | [optional] |
| **is_mailbox_full** | **Boolean** | The mailbox is full, often a sign it is abandoned. Mailbox check only. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SignupFraudEmail.new(
  address: null,
  normalized: null,
  is_free_provider: null,
  is_disposable: null,
  is_role: null,
  is_subaddressed: null,
  is_relay: null,
  username_random_score: null,
  did_you_mean: null,
  deliverability: null,
  is_catch_all: null,
  is_mailbox_full: null
)
```

