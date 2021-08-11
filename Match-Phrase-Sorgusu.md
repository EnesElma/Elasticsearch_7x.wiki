Normal match sorgusunda kelimelerin sırası çok önemli değildir, örneğin **kahve makinesi** kelimelerini aradığımızda **kahve** ve **makinesi** kelimelerinin sırasına önem verilmez, yani **makinesi kahve** şeklinde arama yaparsak yine aynı sonuçlar bulunur. Fakat **match phrase** sorgularında yazılan kelimelerin sırasına göre arama yapılır. 

````ruby
     "name": "Taşınabilir SSD Disk",
     "price": 90,
     "in_stock": 10
````
Örneğin yukardaki document için:

````ruby
1.sorgu
GET elektronik/_search
{
  "query": {
    "match_phrase": {
      "name": "taşınabilir ssd disk"
    }
  }
}


2.sorgu
GET elektronik/_search
{
  "query": {
    "match_phrase": {
      "name": "disk ssd taşınabilir"
    }
  }
}


3.sorgu
GET elektronik/_search
{
  "query": {
    "match_phrase": {
      "name": "taşınabilir disk"
    }
  }
}
````
Yukardaki sorgulardan sadece 1.sorgu doğru sonuç verir. 2.sorguda kelimelerin sıralaması yanlış ve 3.sorguda iki kelime arasında **ssd** kelimesi olmadığı için sonuç bulunmaz. 
<br>
<br>
**Yani özetle aranan metin parçasının birebir uyması gerekir.**

