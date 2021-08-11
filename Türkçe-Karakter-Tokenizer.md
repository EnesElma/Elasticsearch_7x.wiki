Türkçe karakterli kelimelerde arama yaparken içinde **ç, ı** vb. geçen kelimelerde hem **ç, ı** hem de **c, i** şeklinde arama yapabilmek için **Ascii Folding Token Filter** kullanılır. Token ve filterlara bakmak için [tıklayınız](Elasticsearch/Tokenizer ve Analyzer). 
<br>

Örneğin bir **kisiler** isimli index ve içinde **isim** şeklinde bir field oluşturalım. Bu field için **standard tokenizer**, **lowercase** ve **asccifolding filter** ekleyelim.
````ruby
PUT /kisiler
{
  "settings": { 
    "analysis": {
      "analyzer": {
        "my_ascii_analyzer": {
          "tokenizer": "standard",
          "filter": [ "lowercase","my_ascii_filter"]
        }
      },
      "filter": {
        "my_ascii_filter": {
          "type": "asciifolding",
          "preserve_original": true
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "isim":{
        "type": "text", 
        "analyzer": "my_ascii_analyzer"
      }
    }
  }
}
````
Yukarda oluşturduğumuz analyzer ile **ıphone - iphone** veya **ozcekim - özçekim** vb. bütün harf sorunları sorgularda düzeltilir. Ek olarak **"preserve_original": true** değeri ile hem filtreden geçen tokenlar hem de orijinal tokenlar indexlenir. Yapılan sorgularda eğer orjinal kelimeye daha benzer bir kelime aranırsa daha yüksek skor değeri çıkar. Örneğin indexe **kürşat** ve **KURSAT** şeklinde 2 farklı document ekleyelim:
````ruby
POST kisiler/_doc
{
  "isim":"KURSAT"
}

POST kisiler/_doc
{
  "isim":"kürşat"
}
````

Sorguyu **kürşat** olarak yapalım:
````ruby
GET kisiler/_search
{
  "query": {
    "match": {
      "isim": "kürşat"
    }
  }
}
````

Çıkan sonuç:
````ruby
      {
        "_index" : "kisiler",
        "_type" : "_doc",
        "_id" : "-zclC3cBtwSLUP0T6Ilm",
        "_score" : 0.27662584,
        "_source" : {
          "isim" : "kürşat"
        }
      },
      {
        "_index" : "kisiler",
        "_type" : "_doc",
        "_id" : "-jclC3cBtwSLUP0T5Ila",
        "_score" : 0.21110919,
        "_source" : {
          "isim" : "KURSAT"
        }
      }
````
Yukarda da görüldüğü gibi **kürşat** şeklinde olan ikinci documentin arama skoru diğerinden daha yüksek.