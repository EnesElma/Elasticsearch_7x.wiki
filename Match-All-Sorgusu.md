Tüm document'ler ile eşleşen ve hepsine 1.0'lık bir **_score** veren en basit sorgudur. Bu sorgu ile indexteki tüm document'ler gösterilir.
````ruby
GET /_search
{
    "query": {
        "match_all": {}
    }
}
````

**_Score**, **boost** parametresi ile değiştirilebilir:
````ruby
GET /_search
{
  "query": {
    "match_all": { "boost" : 1.2 }
  }
}
````
Tersi **match_none** sorgusudur.

````ruby
GET /_search
{
  "query": {
    "match_none": {}
  }
}
````