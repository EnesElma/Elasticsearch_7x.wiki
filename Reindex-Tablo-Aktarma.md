Mapping'i hatalı bir index oluşturmak, id alanı integer yerine string olarak kaydetmek veya herhangi bir sebepten dolayı istenilen indexi başka bir yere aktarmak için **_reindex Api** kullanılır. 

#### Temel Kullanım
```ruby
POST /_reindex
{
     "source": {
         "index": "Eski_Index"
     },
     "dest": {
         "index": "Yeni_Index"
     }
}
```

#### Özel Kullanım
Index içindeki Document'ler belli koşullara bağlı olacak şekilde de aktarılabilir. Örneğin adres alanında **istanbul** geçen indexlerden yeni index oluşturmak istenebilir. Bu reindex içinde query, filter vb yöntemlerle yapılır.

```ruby
POST /_reindex
{
     "source": {
         "index": "kullanicilar",
         "query": {
		 "term": {
		      "adres": {
		          "value": "istanbul"
		      }
		 }
	  }
     },
     "dest": {
         "index": "kullanicilar_istanbul"
     }
}
```


