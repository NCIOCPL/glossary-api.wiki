# 1. a-z list expand

When expanding a letter, use the form:
```
{
    "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
        {"term": { "audience": "Patient"}},
        {"term": { "dictionary": "Cancer.gov"}},
        {"term": { "first_letter": "m"}}
        ]
    }}
,"sort": ["term_name"]
, "size": 9999
, "_source": ["term_id", "term_name", "definition","pretty_url_name", "pronunciation"]
}
```

```
{
    "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
        {"term": { "audience": "Patient"}},
        {"term": { "dictionary": "Cancer.gov"}},
        {"term": { "first_letter": "#"}}
        ]
    }}
,"sort": ["term_name"]
, "size": 9999
, "_source": ["term_id", "term_name", "definition","pretty_url_name", "pronunciation"]
}
```

# 2. auto complete 
## Begin with
```
{
  "query": {
    "bool" : {
      "must" : 
        [{"term" : { "language" : "es" }},
        {"term": { "audience": "Patient"}},
        {"term": { "dictionary": "Cancer.gov"}},
        {"prefix" : {"term_name" : "cutáneo"}}
      ]
    }
  }
,"sort": ["term_name"]
, "_source": ["term_id", "term_name"]
, "size": 10
}
```
## Contain
```
{
  "query": {
    "bool" : {
      "must" : 
        [{"term" : { "language" : "es" }},
        {"term" : { "dictionary" : "Cancer.gov" }},
        {"term": { "audience": "Patient"}},
        {"match":{"term_name._autocomplete":"cutáneo"}}
        ],
         "must_not" :  {"prefix" : {"term_name" : "cutáneo"}}
      }
    }
,"sort": ["term_name"]
, "_source": ["term_id", "term_name"]
, "size": 10
}
```

# 3. Search 
Begin with
```
{
  "query": {
    "bool" : {
      "must" : 
        [{"term" : { "language" : "es" }},
        {"term" : { "dictionary" : "Cancer.gov" }},
        {"term": { "audience": "Patient"}},
        {"prefix" : {"term_name" : "cutáneo"}}
       ]
    }
  }
,"sort": ["term_name"]
, "_source": ["term_name", "definition", "pretty_url_name", "related_resources", "media", "pronunciation"]
, "size": 9999
}
```
Contain
```
{
  "query": {
    "bool" : {
      "must" : 
        [{"term" : { "language" : "es" }},
        {"term" : { "dictionary" : "Cancer.gov" }},
        {"term": { "audience": "Patient"}},
        {"match":{"term_name._contain":"cutáneo"}}
        ]
    }
  }
,"sort": ["term_name"]
, "_source": ["term_name", "definition", "pretty_url_name", "related_resources", "media", "pronunciation"]
, "size": 9999
}
```

# 4. Get

```
GET /glossaryv1/terms/43966_cancer.gov_en_patient
```

# 5. for fall back

```
{
    "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
         {"term": { "term_id": "44058"}}
        ]
    }}
,"sort": ["term_name"]
, "size": 9999
, "_source": ["term_id", "term_name", "definition","pretty_url_name", "pronunciation"]
}
```