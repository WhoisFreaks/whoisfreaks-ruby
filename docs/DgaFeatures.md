# WhoisFreaks::DgaFeatures

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_length** | **Integer** |  | [optional] |
| **vowel_consonant_ratio** | **Float** |  | [optional] |
| **ngram_perplexity** | **Float** |  | [optional] |
| **shannon_entropy** | **Float** |  | [optional] |
| **digit_letter_ratio** | **Float** |  | [optional] |
| **consonant_streak_max** | **Integer** |  | [optional] |
| **tld_in_known_dga_set** | **Boolean** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DgaFeatures.new(
  domain_length: null,
  vowel_consonant_ratio: null,
  ngram_perplexity: null,
  shannon_entropy: null,
  digit_letter_ratio: null,
  consonant_streak_max: null,
  tld_in_known_dga_set: null
)
```

