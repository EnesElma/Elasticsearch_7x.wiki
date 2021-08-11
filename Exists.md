Exists(varlık-yokluk) araması: Documentlerde bir alanın(field) olup olmadığını veya boş olup olmadığını kontrol edebildiğimiz arama şeklidir.

```ruby
GET elektronik/_search
{
  "query": {
    "exists": {
      "field":"price"
    }
  }
}
```

Örneğin elektronik ürünler arasında fiyat alanı olmayan ürünleri listelemek için:
```ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "must_not": {
        "exists": {
          "field": "price"
        }
      }
    }
  }
}
```