Aranan kelimeyi eksik, fazla veya hatalı aradığınızda yine de sonuç bulmaya çalışan arama şeklidir. <br>
**Elektronik** isimli index ve içindeki Document:
```ruby
     "name": "Kahve Makinesi",
     "price": 90,
     "in_stock": 10
```
Örneğin aşağıdaki örnekte **kahve** yerine yanlışlıkla **kakve** yazarsak bile yine de sonuç bulunur:
```ruby
GET elektronik/_search
{
  "query": {
    "fuzzy": {
      "name": {"value": "kakve"}
    }
  }
}
```
<br>

## Hata Toleransı
Fuzzy arama default olarak bir veya iki harf hatayı düzeltir, fakat hata oranı elle ayarlanabilir. Örneğin **kahve** yerine **kagme** yazalım, iki harf hatalı olsun. **fuzziness** kullanarak hata toleransını 2 yaparsak sonuç bulunur.
```ruby
GET elektronik/_search
{
  "query": {
    "fuzzy": {
      "name": {
        "value": "kagme",
        "fuzziness": 2
      }
    }
  }
}
```
<br>

Bazen maksimum hata toleransında daha fazla esnekliğe ihtiyacımız olur. Örneğin kısa kelimeler için 2'den daha büyük bir hata toleransı çok sayıda yanlış pozitif sonuç üretebilir. Bu nedenle fuzziness aramada **AUTO** değerini kullanabiliriz.
```ruby
GET elektronik/_search
{
  "query": {
    "fuzzy": {
      "name": {
        "value": "kahveks",
        "fuzziness": "AUTO"
      }
    }
  }
}
```

**AUTO için kelime uzunluğuna göre tolerans:**
```ruby
        0-2 harf uzunluk
                Tam olarak eslesmelidir
        3-5 harf
                Bir duzenlemeye izin verilir
        >5 harf
                Iki duzenlemeye izin verilir
```
 