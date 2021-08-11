Range arama: İki sayı arasını veya bir sayıdan büyük/küçük olan sayıları bulmaya yarar. Sayısal alanlar(integer, long vs) için geçerlidir.


> gt 	- greater than (büyüktür) <br>
> gte     - greater than equal (büyük eşittir) <br>
> lt	- less then (küçüktür) <br>
> lte	- less then equal (küçük eşittir) <br>

Örneğin fiyatı 10-100 arasında olan ürünleri bulmak için:
```ruby
GET elektronik/_search
{
  "query": {
    "range": {
      "price": {
        "gte": 10,
        "lte": 100
      }
    }
  }
}
```
