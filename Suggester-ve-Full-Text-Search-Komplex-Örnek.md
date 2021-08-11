Mapping aşağıdaki gibi olacak:
```ruby
PUT /myindex
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "my_analyzer": {
          "tokenizer": "standard",
          "filter": [ "my_ascii_filter","lowercase","my_synonym_filter"]
        }
      },
      "filter": {
        "my_ascii_filter": {
          "type": "asciifolding",
          "preserve_original": true
        },
        "my_synonym_filter":{
          "type": "synonym",
          "synonyms_path":"analysis/synonyms.txt"
        }
      }
    }
  },
  "mappings": {
    "properties": {
        "name":{
          "type": "text",
          "analyzer": "my_analyzer"
        },
        "name_suggest": {
          "type": "completion",
          "analyzer": "my_analyzer"
        },
        "year": {
          "type": "keyword"
        }
    }
  }
}
```
<br>

İçinde fuzzy ve full textli wildcards(query_string) olan full text arama örneği:
```ruby
GET myindex/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "name": {
              "query": "ip plus",
              "fuzziness": "auto"
            }
          }
        },
        {
          "query_string": {
            "default_field": "name",
            "query": "*ip* *plus*"
          }
        }
      ]
    }
  }
}
```
<br>

Ve completion suggester sorgusu:
```ruby
GET myindex/_search
{
  "suggest": {
    "my-suggest": {
      "prefix": "iphone",
      "completion": {
        "field": "name_suggest"
      }
    }
  }
}

```