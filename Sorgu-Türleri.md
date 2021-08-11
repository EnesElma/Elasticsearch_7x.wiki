## Query Dsl - Sorgu Türleri
Elasticsearch query’leri tanımlayabilmek için, JSON temelli bir Query DSL (Domain Specific Language) yapısı kullanır. Bu yapı ise iki maddeye dayanır:

*   **Leaf Query:** Belirli bir alan üzerindeki belirli değerlere bakılmak istenildiğinde kullanılır. Örneğin term, match, range vb. sorgular.
*    **Compound Query:** Leaf Query’leri veya Compound Query’leri sarmalayarak, beklenen doğrultusunda birden fazla sorguyu birleştirmek için kullanılır.
<br>

````ruby
GET /product/_search
{
  "query": {
    "term": {
      "name": {
        "value": "iphone"
      }
    }
  }
}
````
Yukardaki sorgu örneğine baktığımızda önce  `{index adı veya alias}/_search` şeklinde bir URI path’i oluşturuyoruz ve devamındaki JSON objesine baktığımızda ise, içerisinde bir adet “query” context’i bulunmakta.  
<br>
Bu query context’i içerisinde kullanılacak olan herhangi bir **Leaf Query** veya **Compound Query**, ElasticSearch’ün kendi referans sitesinde de bahsettiği gibi şu soruya cevap verir *“How well does this document match this query clause?” (Bu belge bu sorgu cümlesiyle ne kadar iyi eşleşiyor?)* ve ayrıca eşleşenler arasında bir skorlama(scoring) işlemi gerçekleştirir.
<br>

Yukarıdaki query context içerisinde kullanılan “term” query, **leaf query’e** bir örnektir.
<br>

![Screenshot_2](https://user-images.githubusercontent.com/45045243/128997035-af821843-15b2-415e-92d7-b0f7e64f3681.png)

## Özellikler
JSON objesi üzerine query contextden farklı olarak kullanabileceğimiz önemli bir kaç alana daha bakmak gerekirse:
* **size:** geriye dönecek olan result sayısı (default 10)
* **from:** result içerisindeki offset (default 0)
* **fields:** geriye dönmesini istediğiniz field’lar
* **sort:** neye göre sıralama yapılacağı
* **facets:** data içerisindeki belirli bir field(lar) özelinde özet bilgileri getirmektedir (örneğin bir e-ticaret sitesinde bir ürün aradığınızda, genelde sol menüde o ürün özelinde hangi renkten kaç adet, hangi markadan kaç adet mevcut olduğu bilgileri)
* **filter:** query’leri daha fazla özelleştirebilmek için kullanılır


Kaynak: 
*  https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html#query-dsl
*  https://www.gokhan-gokalp.com/elasticsearch-serisi-03-csharp-ile-genisletilebilir-temel-search-ve-filter-yapisi/