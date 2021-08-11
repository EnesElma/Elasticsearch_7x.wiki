## Match Query
Full text aramalar için **match** sorguları kullanılır.
Örneğin aşağıdaki gibi **kahve makinesi** ve **saç düzleştirici** şeklinde iki document'e sahip bir indeximiz olsun:
````ruby
     "name": "Kahve Makinesi",
     "price": 90,
     "in_stock": 10

     "name": "Saç Düzleştirici",
     "price": 150,
     "in_stock": 21
````

:warning: Match Query kullandığımız zaman istenen kelimeler ayrı ayrı aranır, yani **kahve makinesi** şeklinde arama yaparsak içinde hem **kahve** hem de **makinesi** geçen bütün document'ler getirilir. Veya üstteki document'e bakılarak **kahve düzleştirici** şeklinde arama yaparsak hem **Kahve Makinesi** hem de **Saç Düzleştirici** sonuçları getirilir.:warning: 
````ruby
GET elektronik/_search
{
  "query": {
    "match": {
      "name": "kahve makinesi"
    }
  }
}
````
````ruby
GET elektronik/_search
{
  "query": {
    "match": {
      "name": "kahve düzleştirici"
    }
  }
}
````

Aranan kelimeler bir document'teki kelimelerle ne kadar çok uyuşursa **arama scoru** o kadar artar. Örneğin **düzleştirici kahve makinesi** şeklinde arama yapılırsa ilk document olan **Kahve Makinesi** scoru ikinci document'e göre çok daha yüksek olur.

````ruby
GET elektronik/_search
{
  "query": {
    "match": {
      "name": "düzleştirici kahve makinesi"
    }
  }
}
````
<br>
<br>

## Operator
Kelimelerin arama şeklinin nasıl olacağı aramada belirtilebilir. Örneğin iki kelimeli bir sorguda **her iki kelimenin olduğu sorgular** veya **kelimelerin ayrı ayrı bulunduğu sorgular** şeklinde bulunmak istenebilir. Bunun için **operator** kullanılır ve **and-or** değerlerini alır. **"operator" : "and"** yapılırsa aranan kelimelerin sadece hepsinin olduğu sonuçlar gösterilir. Örneğin **kahve makinesi** sorgusu **and** ile yapılırsa içinde hem **kahve** hem de **makinesi** olan sorgular getirilir.
````ruby
1.sorgu:
GET elektronik/_search
{
  "query": {
    "match": {
      "name": {
        "query": "kahve makinesi",
        "operator": "and"
      }
    }
  }
}
````````ruby


2.sorgu:
GET elektronik/_search
{
  "query": {
    "match": {
      "name": {
        "query": "kahve düzleştirici",
        "operator": "and"
      }
    }
  }
}


3.sorgu:
GET elektronik/_search
{
  "query": {
    "match": {
      "name": {
        "query": "kahve düzleştirici",
        "operator": "or"
      }
    }
  }
}
````
Üstteki 1.sorgu ile ilk document olan **kahve makinesi** bulunur ama 2.sorgu ile hiç bir sonuç bulunmaz, çünkü indeximizde içinde hem **kahve** hem de **düzleştirici** olan bir document yok. Fakat 3.sorgudaki gibi **and** yerine **or** yazılırsa hem **kahve makinesi** hem de **saç düzleştirici** document'leri bulunur.



<br>
<br>

## Fuzzy Match Arama
Term sorgularda ki [fuzzy arama](Elasticsearch/Fuzzy Arama) match sorgularda da kullanılır. Örneğin **kahve makinesi** yerine yanlışlıkla **gahve maginesi** yazılırsa [tolerans oranına](Elasticsearch/Fuzzy-Arama#hata-tolerans%C4%B1) göre sorgu düzeltilir ve sonuçlar bulunur.
````ruby
GET elektronik/_search
{
  "query": {
    "match": {
      "name": {
        "query": "gahve maginesi",
        "fuzziness": "auto"
      }
    }
  }
}
````


<br>
<br>

## Minimum Should Match
Full text aramalarda aradığımız kelimelerin uyuşma miktarını da seçebiliriz. Örneğin **bana en az 2 kelimenin birden uyuştuğu sorguları getir** diyebiliriz. Aşağıdaki gibi 2 documente sahip bir indeximiz olsun:

````ruby
          "name" : "Lenovo 250GB SSD Laptop",
          "price" : 8000,
          "in_stock" : 15,
          "category" : "Bilgisayar"



          "name" : "250GB SSD Disk",
          "price" : 320,
          "in_stock" : 32,
          "category" : "SSD Disk"
````
Aşağıdaki sorgu yapılsın.

````ruby
GET elektronik/_search
{
  "query": {
    "match": {
      "name": {
        "query": "lenovo ssd laptop",
        "minimum_should_match": 2
      }
    }
  }
}
````
Bu sorgu ile normalde **ssd** kelimesinden dolayı iki document birden bulunmalıydı ama **minimum_should_match** oranını 2 yaptığımız için sadece  içinde **lenovo** ve **leptop** olan ilk document bulunur.



<br>
<br>
<br>
Daha çok özellik için :arrow_right:  https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html
