Term ve Terms arama ile **kelime bazlı** arama yapılır.
<br>
<br>

## Term Arama 
**Elektronik** isimli bir index ve içinde aşağıdaki Document olsun. 
```ruby
     "name": "Kahve Makinesi",
     "price": 90,
     "in_stock": 10
```
Aranacak kelime **kahve** olsun:
```ruby
GET elektronik/_search
{
  "query": {
    "term": {
      "name": {
        "value": "kahve"
      }
    }
  }
}
```
Üstteki örnek sorunsuz çalışır. :warning: Fakat **kahve** yerine **kahve makinesi** diye arama yapılırsa sonuç bulunmaz.:warning: 
Çünkü term ile sadece kelime bazlı arama yapılır, kelimeler grubu aranamaz.
<br>
<br>

## Terms Arama 
Term aramadan farklı olarak birden çok kelime aranabilir.

```ruby
GET elektronik/_search
{
  "query": {
    "terms": {
      "name": [                   
        "kahve",
        "telefon"
      ]
    }
  }
}
```
Üstteki sorgu ile hem içinde kahve geçen datalar hem de telefon geçen datalar gösterilir.



# Önemli Not
Term level aramalarda(term, wildcards, fuzzy vs) aranan kelime analize sokulmaz, yani aranacak kelime komple küçük harf olmalıdır. Örneğin **"name":"KAHVE"** şeklinde komple büyük harfle bir data standart analyzer ile indexlenirse hafızada **kahve** olarak saklanır, **KAHVE** olarak değil. Eğer term sorgusu ile **KAHVE** veya **Kahve** olarak arama yaparsanız sonuç bulunmaz, sadece **kahve** olarak arama yapmalısınız.
<br>

Fakat full text yani match aramalarında böyle bir durum yoktur. Çünkü sorguya alınan kelimelerde standart analyzer'a sokulup o  şekilde arama yapılır.