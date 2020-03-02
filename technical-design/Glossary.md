[[/images/diagrams/dictionaries/glossary.png|Glossary]]

## GlossaryTerm
This represents a term and its definition for a specific Dictionary (Cancer.gov, Genetics, NotSet, etc), Audience (Patient, HealthProfessional) and Language (en for English, es for Spanish).

A GlossaryTerm document contains can contain multiple definitions for the various dictionaries, audiences and languages we support. A GlossaryTerm record in Elasticsearch will ONLY contain the content relevant to a specific dictionary/audience/language combination. As such, one GlossaryTerm document can be expanded into multiple Elasticsearch records. The number of records created will match to the number of `/GlossaryTerm/TermDefinition` and `/GlossaryTerm/SpanishTermDefinition` elements contained within the document.  

For the purposes of the tables below:
* the convention of `/GlossaryTerm/TermDefinition` and `/GlossaryTerm/SpanishTermDefinition` and any elements under that node will refer to the current dictionary/audience/language being processed
* if processing a `/GlossaryTerm/TermDefinition` element, consider the language to be English, and `/GlossaryTerm/SpanishTermDefinition` to be Spanish. This will also be referred to as "Current Language"
* The term "Current Audience" will refer to the `Audience` element of the current `/GlossaryTerm/TermDefinition` or `/GlossaryTerm/SpanishTermDefinition` element being processed
* The term "Current Dictionary" will refer to the `Dictionary` element of the current `/GlossaryTerm/TermDefinition` or `/GlossaryTerm/SpanishTermDefinition` element being processed

| Field Name        | Type                | Description                   |
| ----------------- | ------------------- | ----------------------------- |
| TermId            | long                | The CDR ID of the GlossaryTerm <br><br> **SOURCE:** `/GlossaryTerm/@id` - Strip leading "CDR0*" and convert to long|
| Language          | string              | The ISO 639-1 Code for this term <br><br> **SOURCE:** `en` for English, `es` for Spanish |
| Dictionary        | string              | The dictionary for the definition <br<br>> **SOURCE:** <ul><li> English - `/GlossaryTerm/TermDefinition/Dictionary` <li> Spanish - `/GlossaryTerm/SpanishTermDefinition/Dictionary`</ul> <br> **NOTE:** If there is no Dictionary element the value `NotSet` will be used.|
| Audience          | AudienceType        | The Audience of this term <br><br> **SOURCE:** <ul><li> English - `/GlossaryTerm/TermDefinition/Audience` <li> Spanish - `/GlossaryTerm/SpanishTermDefinition/Audience` </ul> <br> Value Mappings: <ul><li>`HealthProfessional` - when the value of the element begins with `health`, case insensitive <li>`Patient` - when the value of the element begins with `patient`, case insensitive |
| TermName          | string              | The name of this term <br><br> **SOURCE:** <ul><li> English - `/GlossaryTerm/TermName` <li> Spanish - `/GlossaryTerm/SpanishTermName` </ul> |
| FirstLetter       | char                | The first letter of the term as would be used by the expand endpoint <br><br> **SOURCE:** The first letter (a-z) of the value used for TermName field, or `#` if it is not a letter |
| PrettyUrlName     | string              | The url fragment used in the full defintion URL of `/def/<PrettyUrlName>`. <br><br> **SOURCE:** TermName field processed using [Pretty Url Generation Rules](#pretty-url-generation-rules) |
| Pronunciation     | Pronunciation       | |
| Definition        | Definition          | The definition of the term. <br><br> **SOURCE:** The source of the content for both HTML and Text is: <ul><li>English - `/GlossaryTerm/TermDefinition/DefinitionText`<li> Spanish - `/GlossaryTerm/SpanishTermDefinition/DefinitionText` </ul> <br> The Processing rules are <ul><li>Definition.Html - the "content" transformed to HTML following the rules defined in [HTML Generation Rules](#html-generation-rules) <li> Definition.Text - the "content" with markup stripped </ul> |
| RelatedResources  | IRelatedResource[]  | The more information links for this record. <br><br> **SOURCE:** `/GlossaryTerm/RelatedInformation/*` where * is one of: <ul><li>`RelatedSummaryRef[@UseWith="Current Language"]`<li>`RelatedDrugSummaryLink[@UseWith="Current Language"]`<li>`RelatedExternalRef[@UseWith="Current Language"]`<li>`RelatedGlossaryTermRef[@UseWith="Current Language" and @audience="Current Audience"]` </ui> <br><br> See section [Related Resources](#related-resources) for additional mapping rules. <br> **_NOTE:_** There are no additional filters for audience for `RelatedSummaryRef`, `RelatedDrugSummary` and `RelatedExternalRef` elements. If a GlossaryTerm document has a link to an HP summary, and it has patient definitions in addition to an HP defitions, the link will appear on both Elasticsearch records.  | 
| Media             | IMedia[]            | The various media of the  |

### Pretty URL Generation Rules
### HTML Generation Rules

## Related Resources

## Media
