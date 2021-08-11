Başı, sonu veya ortası bilinmeyen kelimeleri arama şeklidir. <br>
Elektronik isimli index ve içindeki Document:
```ruby
     "name": "Kahve Makinesi",
     "price": 90,
     "in_stock": 10
```

```ruby
GET elektronik/_search
{
  "query": {
    "wildcard": {
      "name": {
        "value": "*ahve"
      }
    }
  }
}
```
veya
```ruby
GET elektronik/_search
{
  "query": {
    "wildcard": {
      "name": {
        "value": "Makin*"
      }
    }
  }
}
```
veya 
```ruby
GET elektronik/_search
{
  "query": {
    "wildcard": {
      "name": {
        "value": "ma**si"
      }
    }
  }
}
```