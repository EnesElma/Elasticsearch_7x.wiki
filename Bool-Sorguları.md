Bool sorgular birden fazla sorgu iç içe ve aynı anda yapabilmek için kullanılır. **Yes/No**‘lu cevap verilecek sorular ile kullanılır, yani sorgu sonucu **true** olan sonuçları listeleme şeklindedir.
````ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "must, must_not, should veya filter": [
        {"1.sorgu"},
        {"2.sorgu"},
        {"3.sorgu"},
        ...
      ]
    }
  }
}
````

Yukardaki örnekte **bool** içene yazılan **must, must_not veya should** durumları ile aynı anda birden çok sorgu çalıştırılabilir.
<br>
<br>

### Örnek Kullanım
Örneğin **[range](Elasticsearch/Range Arama)** ile bool sorgusunu kullanalım. Aşağıdaki sorgunun range kısmında fiyat için **price>=100** olan ve stok durumu için **in_stock>=10** olan indexlerde evet cevabı veren ürünler gösterilir.
````ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "must": [
        {"range": {
          "price": {
            "gte": 100
          }
        }},
        {
          "range": {
            "in_stock": {
              "gte": 10
            }
          }
        }
      ]
    }
  }
}
````
<br>
<br>

### Must, Should ve Filter
**Must** kelime anlamı olarak zorunluluktur. Yani bool ile must kullanıldığı zaman içi içe sorguların tümünün **true** verdiği sonuçlar gösterilir. <br>
**Should** kelime anlamı olarak tavsiyedir. Bool ile should kullanıldığı zaman içi içe sorguların tümünün doğru olması gerekmez, sorgulardan doğru olanlar gösterilir ve yanlış olanlar gösterilmez. <br>
**Filter**, must ve should sorgularından farklı olarak **arama skorunu etkilemez**, filtreleme işlevi görür. 
````ruby
          Must    -> and
          Should  -> or
````

![Q6bOY](https://user-images.githubusercontent.com/45045243/128998182-61d5ed19-bf7a-4674-b377-f6b2186a30d8.png)