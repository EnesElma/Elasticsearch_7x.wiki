**Should** kelime anlamı olarak tavsiyedir. Bool ile should kullanıldığı zaman içi içe sorguların tümünün doğru olması gerekmez, sorgulardan doğru olanlar gösterilir ve yanlış olanlar gösterilmez. Farklı sorgular arasında ki **or operatörü** gibi düşünülebilir.<br>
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

Ve aşağıdaki 3 sorgulu bool sorgusu yapılsın:
```ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "should": [
        {"match": {
          "name": "lenovo ssd"
        }},
        {"wildcard": {
          "category": {
            "value": "dis*"
          }
        }},
        {"range": {
          "price": {
            "gte": 100,
            "lte": 5000
          }
        }}
      ]
    }
  }
}
```
* Üstteki bool query içindeki ilk sorguda name alanında **lenovo** veya **ssd** geçen documentler aranmış, indexteki iki documentte bu sorguya uyuyor.   
* İkinci sorguda category alanında **dis** ile başlayan kelimeler aranmış, örneğin ürünün **disk** veya **disc** olarak kaydedildiğini unuttuğumuzu varsayalım, indexteki sadece ikinci document bu sorguya uyuyor.   
* Üçüncü sorguda price alanında fiyatı 100 ile 5000 arasındaki ürünler aranmış, indexteki sadece ikinci document bu sorguya uyuyor. <br>

`Sonuç olarak 3 sorgunun sonunda ayrı ayrı iki document içinde doğru sonuçlar bulunabildiği için iki document birden sonuç olarak gösterilir.`
