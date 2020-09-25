[[/images/diagrams/dictionaries/glossary.png|Glossary]]

## GlossaryTerm
This represents a term and its definition for a specific Dictionary (Cancer.gov, Genetics, NotSet, etc), Audience (Patient, HealthProfessional) and Language (en for English, es for Spanish).

A GlossaryTerm document contains can contain multiple definitions for the various dictionaries, audiences and languages we support. A GlossaryTerm record in Elasticsearch will ONLY contain the content relevant to a specific dictionary/audience/language combination. As such, one GlossaryTerm document can be expanded into multiple Elasticsearch records. The number of records created will match to the number of `/GlossaryTerm/TermDefinition` and `/GlossaryTerm/SpanishTermDefinition` elements contained within the document.  

For the purposes of the tables below:
* the convention of `/GlossaryTerm/TermDefinition` and `/GlossaryTerm/SpanishTermDefinition` and any elements under that node will refer to the current dictionary/audience/language being processed
* if processing a `/GlossaryTerm/TermDefinition` element, consider the language to be English, and `/GlossaryTerm/SpanishTermDefinition` to be Spanish. This will also be referred to as "Current Language"
* The term "Current Audience" will refer to the `Audience` element of the current `/GlossaryTerm/TermDefinition` or `/GlossaryTerm/SpanishTermDefinition` element being processed
  * Additionally the term "Current Audience" will also apply to the various ways that audience is defined in the source data. The general rule is that the audience is determined by a *case-insensitive* string comparison with the conditions being:
    * If the content begins with `health` then it is `HealthProfessional`.
    * If the content begins with `patient` then it is `Patient`.
* The term "Current Dictionary" will refer to the `Dictionary` element of the current `/GlossaryTerm/TermDefinition` or `/GlossaryTerm/SpanishTermDefinition` element being processed

| Field Name        | Type                | Description                   |
| ----------------- | ------------------- | ----------------------------- |
| TermId            | long                | The CDR ID of the GlossaryTerm <br><br> **SOURCE:** `/GlossaryTerm/@id` - Strip leading "CDR0*" and convert to long|
| Language          | string              | The ISO 639-1 Code for this term <br><br> **SOURCE:** `en` for English, `es` for Spanish |
| Dictionary        | string              | The dictionary for the definition <br<br>> **SOURCE:** <ul><li> English - `/GlossaryTerm/TermDefinition/Dictionary` <li> Spanish - `/GlossaryTerm/SpanishTermDefinition/Dictionary`</ul> <br> **NOTE:** If there is no Dictionary element the value `NotSet` will be used.|
| Audience          | AudienceType        | The Audience of this term <br><br> **SOURCE:** <ul><li> English - `/GlossaryTerm/TermDefinition/Audience` <li> Spanish - `/GlossaryTerm/SpanishTermDefinition/Audience` </ul> <br> following our "Current Audience" rule from above. |
| TermName          | string              | The name of this term <br><br> **SOURCE:** <ul><li> English - `/GlossaryTerm/TermName` <li> Spanish - `/GlossaryTerm/SpanishTermName` </ul> |
| FirstLetter       | char                | The first letter of the term as would be used by the expand endpoint <br><br> **SOURCE:** The normalized first letter (a-z) of the value used for TermName field, or `#` if it is not a letter |
| PrettyUrlName     | string              | The url fragment used in the full defintion URL of `/def/<PrettyUrlName>`. <br><br> **SOURCE:** TermName field processed using [Pretty Url Generation Rules](#pretty-url-generation-rules) |
| Pronunciation     | Pronunciation       | The phonetic spelling (key field) as well as an audio file (audio field) of the pronunciation <br><br> **SOURCE:** <ul><li>Pronunciation.Key - string -  `/GlossaryTerm/TermPronunciation` NOTE: This is English only<li>Pronunciation.Audio - URI - The CDRID of the media item is pulled from `/GlossaryTerm/MediLink[@type="audio/mpeg" and @language="Current Language"]/@ref` (there should only be one for each language). A URI is created for the audio file following the conventions defined in the section titled [Media URIs](#media-uris).</ul> |
| Definition        | Definition          | The definition of the term. <br><br> **SOURCE:** The source of the content for both HTML and Text is: <ul><li>English - `/GlossaryTerm/TermDefinition/DefinitionText`<li> Spanish - `/GlossaryTerm/SpanishTermDefinition/DefinitionText` </ul> <br> The Processing rules are <ul><li>Definition.Html - the "content" transformed to HTML following the rules defined in [HTML Generation Rules](#html-generation-rules) <li> Definition.Text - the "content" with markup stripped </ul> |
| OtherLanguages    | TermOtherLanguage[] | The other available translations of a definition (NOTE: we only currently have Spanish, so this will only ever have at most one item) <br><br> **SOURCE:** <br>Determination if there is an other language available: <ul><li>If the Current Language is English - does the following exist? `/GlossaryTerm/SpanishTermDefinition[/Audience="Current Audience" and /Dictionary="Current Dictionary"]`<li>If the Current Language is Spanish - does the following exist? `/GlossaryTerm/TermDefinition[/Audience="Current Audience" and /Dictionary="Current Dictionary"]`</ul> <br> For the fields: <ul><li>Current Language English:<ul><li>TermOtherLanguage.Language - contstant value `es`.<li>TermOtherLanguage.TermName - `/GlossaryTerm/SpanishTermName` <li>TermOtherLanguage.PrettyUrlName - `/GlossaryTerm/SpanishTermName` passed through the [Pretty Url Generation Rules](#pretty-url-generation-rules)</ul><li>Current Language Spanish<ul><li>TermOtherLanguage.Language - contstant value `en`.<li>TermOtherLanguage.TermName - `/GlossaryTerm/TermName`<li>TermOtherLanguage.PrettyUrlName - `/GlossaryTerm/TermName` passed through the [Pretty Url Generation Rules](#pretty-url-generation-rules)</ul></ul>  |
| RelatedResources  | IRelatedResource[]  | The more information links for this record. <br><br> **SOURCE:** `/GlossaryTerm/RelatedInformation/*` where * is one of: <ul><li>`RelatedSummaryRef[@UseWith="Current Language"]`<li>`RelatedDrugSummaryLink[@UseWith="Current Language"]`<li>`RelatedExternalRef[@UseWith="Current Language"]`<li>`RelatedGlossaryTermRef[@UseWith="Current Language" and @audience="Current Audience"]` - the @audience filter is pending a conversation with the business owner </ui> <br><br> See section [Related Resources](#related-resources) for additional mapping rules. <br> **_NOTE:_** There are no additional filters for audience for `RelatedSummaryRef`, `RelatedDrugSummary` and `RelatedExternalRef` elements. If a GlossaryTerm document has a link to an HP summary, and it has patient definitions in addition to an HP defitions, the link will appear on both Elasticsearch records.  | 
| Media             | IMedia[]            | The various media (currently Video and Image) items associated with this term **SOURCE:** All the `/GlossaryTerm/MediaLink[@language="Current Language" and @audience="Current Audience" and @type="image/jpeg"]` elements followed by all the `/GlossaryTerm/EmbeddedVideo[@language="Current Language" and @audience="Current Audience"]` elements. <br><br> See section [Media](#media) for additional mapping rules. |

### Pretty URL Generation Rules
* Pretty Url Name fields cannot be longer than 75 characters. If the generated pretty url name is longer than 75 characters leave it null.
* Pretty Url Name fields must be unique across the records with the same Dictionary, Audience and Language. (e.g. they must be unique with a www.cancer.gov dictionary). If it is not unique leave it null (for now...)
* The process for converting the Term Name into a pretty URL uses the following steps:

1. replace all sequences of one or more contiguous whitespace characters with a HYPHEN-MINUS (U+002D)
2. replace each uppercase character with its lowercase equivalent
3. replace each occurrence of Unicode GREEK SMALL LETTER ALPHA (U+03B1) with LATIN SMALL LETTER A (U+0061)
4. replace each occurrence of Unicode GREEK SMALL LETTER BETA (U+03B2) with LATIN SMALL LETTER B (U+0062)
5. replace each occurrence of Unicode GREEK SMALL LETTER MU (U+03BC) with LATIN SMALL LETTER U (U+0075)
6. replace each of the following with HYPHEN-MINUS (U+002D):
    * SEMICOLON (U+003B)
    * LOW LINE (U+005F) (commonly referred to as "underscore")
    * AMPERSAND (U+0026)
    * EN DASH (U+2013)
    * SOLIDUS (U+002F) (commonly referred to as "forward slash" or just "slash")
7. remove each occurrence of the following characters:
    * QUOTATION MARK (U+0022)
    * COMMA (U+002C)
    * PLUS SIGN (U+002B)
    * LEFT PARENTHESIS (U+0028)
    * RIGHT PARENTHESIS (U+0029)
    * FULL STOP (U+002E) (commonly referred to as "period" in the US)
    * FEMININE ORDINAL INDICATOR (U+00AA) (raised small a)
    * APOSTROPHE (U+0027) (a.k.a. "single quote")
    * RIGHT SINGLE QUOTATION MARK (U+2019) (frequently injected by Microsoft Word)
    * LEFT SQUARE BRACKET (U+005B)
    * RIGHT SQUARE BRACKET (U+005D)
    * COLON (U+003A)
    * FULLWIDTH COLON (U+FF1A)
    * ASTERISK (U+002A)
    * REVERSE SOLIDUS (U+005C) (commonly known as "backslash")
8. convert the string to its NFKD normal form and remove any combining characters in the result
9. replace any occurrences of PERCENT SIGN (U+0025) to the string pct (U+0070 U+0063 U+0074)


### HTML Generation Rules
Currently only:
* ExternalRef element gets marked up as a link (<a href=….) 
* SummaryRef element gets marked up as a link (<a href=….) 

## Related Resources
While the CDR has multiple Related Resource types, the API only has two object types. Each related resource has a RelatedResourceType which identifies the source CDR type.
The Types are:
* LinkResource - A simple link to another URL. This type is used for the following `/GlossaryTerm/RelatedInformation` sub-elements:
  * `RelatedSummaryRef` - A link to a PDQ Cancer Information Summary on www.cancer.gov. RelatedResourceType: `Summary`
  * `RelatedDrugSummaryLink` - A link to a PDQ Drug Information Summary on www.cancer.gov. RelatedResourceType: `DrugSummary`
  * `RelatedExternalRef` - A link outside of the PDQ content. (So it can be a link on www.cancer.gov...) RelatedResourceType: `External`
* GlossaryResource - A link to another definition in the same dictionary. RelatedResourceType: `GlossaryTerm`

For the purposes of source documentation, we will document using `.` as the current related information element that is being processed. 

### LinkResource
| Field Name        | Type                | Description                   |
| ----------------- | ------------------- | ----------------------------- |
| Type              | RelatedResourceType | The type of related resource <br><br> **SOURCE:** See above for the type to use. |
| Url               | URI                 | The URI of the related resource <br><br> **SOURCE:** It differs depending on the type. <ul><li>`RelatedSummaryRef` and `RelatedDrugSummaryRef` - `./@url`<li>`RelatedExternalRef` - `./@xref`</ul> |
| Name              | string              | The text for the link <br><br> **SOURCE:** `./text()` (the text contents of the node) |

### GlossaryResource
| Field Name        | Type                | Description                   |
| ----------------- | ------------------- | ----------------------------- |
| Type              | RelatedResourceType | The type of related resource <br><br> **SOURCE:** See above for the type to use. |
| TermId            | long                | The term id of the related term <br><br> **SOURCE:** `./@href` converted from a CDRID to a long |
| Audience          | AudienceType        | Pending Removal... |
| PrettyUrlName     | string              | The pretty url name of the related term <br><br> **SOURCE:** Text field processed using [Pretty Url Generation Rules](#pretty-url-generation-rules)`` <br>**ASSUMPTION:** the contents of the text field is ALWAYS the TermName of the related term, not user generated.  |
| Text              | string              | The text for the link <br><br> **SOURCE:** `./text()` (the text contents of the node) <br><br>NOTE: this text is the TermName pulled from the referenced GlossaryTerm document. There is an edge case in which a hotfix could include the referenced GlossaryTerm document, and but not THIS GlossaryTerm document, thus causing a bad PrettyUrlName field on the GlossaryResource. This is more of an FYI than an actual "this needs to be fixed" item. |

## Media
Media in the API is loosely represented by the IMedia interface with, at the time of this writing, two types of media:
* Images - These are represented by `MediaLink` elements
* Videos - These are represented by `EmbeddedVideo` elements

There is only one field in common, and that is the type of media. 

For the purposes of source documentation, we will document using `.` as the current media element that is being processed. 

### Image

| Field Name        | Type                | Description                   |
| ----------------- | ------------------- | ----------------------------- |
| Type              | MediaType           | The type of media item <br><br> **SOURCE:** The constant value, `Image` |
| Ref               | String              | The CDR ID of the media item (prepended with `CDR0*` beginning) <br><br> **SOURCE:** `./@ref` |
| ImageSources      | ImageSource[]       | The published image sizes available for this image, currently one of `original`, `750` and `571` <br><br> **SOURCE:** <ul><li>ImageSource.Size - string - the size <li>ImageSource.Src - URI - the URI for the image at this size. See [Media URIs](#media-uris) for information on how to generate the image URI.</ul> | 
| Template          | string              | The "requested" display placement for the image <br><br> **SOURCE:** `./@placement`. The valid values are `image-center`, `image-center-full`, `image-center-medium`, `image-left-medium`, `image-left-small`, `image-right-medium`, `image-right-small`. These correspond to the current, at the time of this writing, image styles on www.cancer.gov|
| Alt               | string              | The accessible text <br><br> **SOURCE:** `./@alt` |
| Caption           | string              | The caption for the image. <br><br> **SOURCE:** `./Caption` |

### Video

| Field Name        | Type                | Description                   |
| ----------------- | ------------------- | ----------------------------- |
| Type              | MediaType           | The type of media item <br><br> **SOURCE:** The constant value, `Video` |
| Ref               | String              | The CDR ID of the media item (prepended with `CDR0*` beginning) <br><br> **SOURCE:** `./@ref` |
| Hosting           | HostingTypes        | The type of hosting for this video, at the time of this writing, only `youtube` is supported <br><br> **SOURCE:** `./@hosting` | 
| UniqueId          | string              | The unique identifer or key for the video on its hosting service, e.g. the YouTube id <br><br> **SOURCE:** `./@unique_id` | 
| Template          | string              | The "requested" display placement for the video <br><br> **SOURCE:** `./@template` . Valid values are `Video100NoTitle`, `Video100Title`, `Video50NoTitle`, `Video50NoTitleRight`, `Video50TitleRight`, `Video75NoTitle`, `Video75Title`. The correspond to the current, at the time of this writing, video styles on www.cancer.gov |
| Title             | string              | The title of the video <br><br>**SOURCE:** `./VideoTitle` |
| Caption           | string              | The caption of the video <br><br>**SOURCE:** `./Caption` |

## Media URIs
Image and Audio files are published separately from the `GlossaryTerm` documents that reference them and are referenced by the MediaLink element. 

Each file is published on a tier of the nci-media site matching the CDR server. Tiers are as follow:
* CDR Dev → nci-media-dev.cancer.gov
* CDR QA → nci-media-qa.cancer.gov
* CDR Stage → nci-media-stage.cancer.gov
* CDR Production → nci-media.cancer.gov

### Image Source URIs

The folder path images are published to is `/pdq/media/images/`. Each PDQ image is sized and published to the following files:
* Original - `<CDRID>.jpg`
* 750 px wide - `<CDRID>-750.jpg`
* 571 px wide - `<CDRID>-571.jpg`
Where `<CDRID>` is the integer version of the CDRID.

The URI for each CDR image size is built up from the nci-media tier host name, the PDQ image path and the published filename. For example the 571 px wide size of the CDR image with cdrid `12345`, on the staging tier, would have a URI of `https://nci-media-stage.cancer.gov/pdq/media/images/12345-571.jpg`.

### Audio Source URIs

The folder path images are published to is `/pdq/media/audio/`. The audio file's filename is `<CDRID>.mp3` where `<CDRID>` is the integer version of the CDRID. For example the audio file for the audio with cdrid `12345`, on the staging tier, would have a URI of `https://nci-media-stage.cancer.gov/pdq/media/audio/12345.mp3`.
