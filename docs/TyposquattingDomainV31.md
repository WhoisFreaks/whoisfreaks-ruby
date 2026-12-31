# WhoisFreaks::TyposquattingDomainV31

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **create_date** | **String** |  | [optional] |
| **expiry_date** | **String** |  | [optional] |
| **last_seen** | **String** |  | [optional] |
| **is_dropped** | **Boolean** |  | [optional] |
| **variant_type** | **String** | Kind of lookalike the domain is. typo: a misspelling. keyboard_slip: one letter swapped for the key beside it. homoglyph: looks like the brand, such as 0 for o or a Cyrillic letter in an xn-- name. added_word: the brand plus a word. other_extension: the exact name on any extension. pattern_match: only matches the wildcards of the pattern. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::TyposquattingDomainV31.new(
  domain_name: null,
  create_date: null,
  expiry_date: null,
  last_seen: null,
  is_dropped: null,
  variant_type: homoglyph
)
```

