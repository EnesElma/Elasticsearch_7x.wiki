**Filter*, sorgularda filtreleme yapmak için veya direk net aramalar yapmak için kullanılır ve **arama skorunu etkilemez**.
Örnek index:
```ruby
     "name": "Lenovo 250GB SSD Laptop",
     "price": 8000,
     "in_stock": 15,
     "category":"Bilgisayar"


     "name": "250GB SSD Disk",
     "price": 320,
     "in_stock": 35,
     "category":"SSD Disk"
```
Sorgu:
```ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "filter": {
        "range": {
          "price": {
            "gte": 10,
            "lte": 500
          }
        }
      }
    }
  }
}
```
Yukardaki sorguda arama skorundan tamamen bağımsız olarak **price** değeri 10-500 arasında olan ürünler aranır.
```ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "must": [
        {"match": {
          "name": "250gb"
        }}
      ],
      "filter": [
        {"term": { "category": "disk" }},
        {"range": { "price": { "gte": 10, "lte": 500 }}}
      ]
    }
  }
}
```
Yukardaki sorguda name alanında **250gb** geçen, category alanı **disk** olan ve price değeri **10-500** arası olan sonuçlar listelenir.

:warning: Filter içine birden fazla filtreleme koyulduğunda köşeli ve süslü parantezlere dikkat edilmelidir.