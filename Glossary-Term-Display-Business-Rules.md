# Dictionary/Audience Combinations

Regardless of language, glossary terms may have definitions for the following dictionaries and audiences

**Audiences**
* Patient
* Health Professional

**Dictionary**
* "Cancer.gov" - general cancer terms.
* Genetics - genetic terms.
* (not set) - literally, not specified.

## NCI Dictionaries

* The [NCI Dictionary of Cancer Terms](https://www.cancer.gov/publications/dictionaries/cancer-terms) always uses the **Genetic / Health Professional** combination.
* The [NCI Dictionary of Genetics Terms](https://www.cancer.gov/publications/dictionaries/genetics-dictionary) always uses the **"Cancer.Gov" / Patient** combination.

## Cancer Information Summaries

Glossary terms linked from a Cancer Information Summary have fallback rules according to the particular summary type.  If a definition doesn't exist for the preferred combination of Dictionary and Audience, it falls back to the next preference. If all combinations are unavailable, no definition is available.

### Patient Summaries

Preference | Dictionary | Audience
--- | --- | ---
| 1. | Cancer.Gov | Patient
| 2. | Cancer.Gov | HP
| 3. | (not set) | Patient
| 4. | (not set) | HP
| 5. | Genetics | Patient
| 6. | Genetics | HP