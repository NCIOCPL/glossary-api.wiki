# 1. a-z list expand
```
{
    "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
        {"term": { "first_letter": "m"}}
        ]
    }}
,"sort": ["term_name"]
, "size": 9999
, "_source": ["term_id", "term_name", "definition","pretty_url_name", "pronunciation"]
}
{
    "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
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
        {"term" : { "dictionary" : "Term" }},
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

if below returns 0 results
```
{
  "query": {
    "bool" : {
      "must" : 
        [{"term" : { "language" : "en" }},
        { "term" : { "term_id" : "43966" } },
         {"term" : { "audience" : "Patient" }},
         {"term" : { "dictionary" : "Cancer.gov" }}
       ]
    }
  }
}
```

use one of the below queries, based on the PDQ summary the link come from

```
-- if summary's audience = patient

{
 "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
        {"term": { "term_id": "44487"}}
        ]
    }}
 ,"sort" :
 [ {"audience": "desc"}
   , {
        "_script" : {
            "type" : "number",
            "script" : {
                "lang": "painless",
                "source": "if (doc['dictionary'].value == \"Cancer.gov\" ) {return 0;} else if (doc['dictionary'].value == \"Genetics\") {return 6;} else {return 3;}"
            },
            "order" : "asc"
        }
   }
 ]
 ,"_source":["dictionary", "audience"]
   }


-- if summary is HP and none genetic

{
 "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
        {"term": { "term_id": "44452"}}
        ]
    }}
 ,"sort" :
 [ {"audience": "asc"}
   , {
        "_script" : {
            "type" : "number",
            "script" : {
                "lang": "painless",
                "source": "if (doc['dictionary'].value == \"Cancer.gov\" ) {return 6;} else if (doc['dictionary'].value == \"Genetics\") {return 3;} else {return 0;}"
            },
            "order" : "asc"
        }
   }
 ]
 ,"_source":["dictionary", "audience"]
   }



-- if summary is HP genetic

{
 "query": {
      "bool": {
        "must": 
        [
        {"term": { "language": "en"}},
        {"term": { "term_id": "44393"}}
        ]
    }}
 ,"sort" :
 [ {"audience": "asc"}
   , {
        "_script" : {
            "type" : "number",
            "script" : {
                "lang": "painless",
                "source": "if (doc['dictionary'].value == \"Cancer.gov\" ) {return 6;} else if (doc['dictionary'].value == \"Genetics\") {return 0;} else {return 3;}"
            },
            "order" : "asc"
        }
   }
 ]
 ,"_source":["dictionary", "audience"]
   }
```