## Must
**Must** kelime anlamı olarak zorunluluktur. Yani bool ile must kullanıldığı zaman sadece içi içe sorguların tümünün **true** verdiği sonuçlar gösterilir. Farklı sorgular arasında ki **and operatörü** gibi düşünülebilir.
Örnek index:
````ruby
     "name": "Lenovo 250GB SSD Laptop",
     "price": 8000,
     "in_stock": 15,
     "category":"Bilgisayar"


     "name": "250GB SSD Disk",
     "price": 320,
     "in_stock": 35,
     "category":"SSD Disk"
````
Ve aşağıdaki 3 sorgulu bool sorgusu yapılsın:

````ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "must": [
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
````
* Üstteki bool query içindeki ilk sorguda name alanında **lenovo** veya **ssd** geçen documentler aranmış, indexteki iki documentte bu sorguya uyuyor. <br>
* İkinci sorguda category alanında **dis** ile başlayan kelimeler aranmış, örneğin ürünün **disk** veya **disc** olarak kaydedildiğini unuttuğumuzu varsayalım, indexteki sadece ikinci document bu sorguya uyuyor. <br>
* Üçüncü sorguda price alanında fiyatı 100 ile 5000 arasındaki ürünler aranmış, indexteki sadece ikinci document bu sorguya uyuyor. <br>
`Üç sorgunun da ortak olduğu tek sonuç ikinci document oluyor.`
<br>
<br>

## Must Not
Must sorgusunun tersidir fakat **filter** gibi çalışır, yani **arama skorunu etkilemez**. <br>
````ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "must": [
        {"match": {
          "name": "lenovo ssd"
        }}
      ],
      "must_not": [
        {"range": {
          "price": {
            "lte": 5000
          }
        }}
      ]
    }
  }
}
````
* Yukardaki sorguda **must** ile name alanında**lenovo** veya **ssd** geçen documentler aranmış. 
* **must_not** ile de price değeri 5000'den aşağı olmayan, yani 5000 üstü olan sonuçlar aranmış. <br>
`İki sorgunun da ortak olduğu tek sonuç ilk document oluyor.`

![Q6bOY](https://user-images.githubusercontent.com/45045243/128998182-61d5ed19-bf7a-4674-b377-f6b2186a30d8.png)