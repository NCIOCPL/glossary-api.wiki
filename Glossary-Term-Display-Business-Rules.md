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

Glossary terms linked from a Cancer Information Summary have fallback rules according to the particular summary type.  If a definition doesn't exist for the requested combination of Dictionary and Audience, it falls back to the next preference. If all combinations are unavailable, no definition is available.

### Patient Summaries

Preference | Dictionary | Audience
---: | --- | ---
| 1. | Cancer.Gov | Patient
| 2. | Cancer.Gov | Health Professional
| 3. | (not set) | Patient
| 4. | (not set) | Health Professional
| 5. | Genetics | Patient
| 6. | Genetics | Health Professional

### Health Professional, Genetic Summaries

Preference | Dictionary | Audience
---: | --- | ---
| 1. | Genetics | Health Professional
| 2. | Genetics | Patient
| 3. | Cancer Terms | Health Professional
| 4. | Cancer Terms | Patient
| 5. | (not set) | Health Professional
| 6. | (not set) | Patient

### All other Health Professional Summaries

Preference | Dictionary | Audience
---: | --- | ---
| 1. | (not set) | Health Professional
| 2. | (not set) | Patient
| 3. | Genetics | Health Professional
| 4. | Genetics | Patient
| 5. | Cancer Terms | Health Professional
| 6. | Cancer Terms | Patient

