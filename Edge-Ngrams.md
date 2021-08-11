# Nedir
Bu tokenizerlar, kısmi kelime eşleştirme için metni veya kelimeleri küçük parçalara ayırır. Örneğin sorgularda **ip** yazdığımızda kelimenin devamını tahmin ederek **iphone** şeklinde tamamlamaya çalışır. (Benzer yapılar için "prefix queries" ve "completion suggester" araştırınız.)

* **Ngram Tokenizer** belirtilen karakterlerin bir listesiyle karşılaştığında önce metni kelimelere böler, ardından belirtilen uzunluktaki her kelimenin N-gramını çıkarır. Ngramlar, kelime boyunca hareket eden kayan bir pencere gibidir, aşağıdaki örneği inceleyebilirsiniz. Min veya max karakter sorgulama ve bölme uzunluğu için **min_gram** ve **max_gram** özellikleri kullanılır. Aşağıdaki örnekte **min_gram:1** ve **max_gram:2** dir. Ayrıca **token_chars** özelliği vardır. Daha fazla bilgi için [tıklayınız.](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-ngram-tokenizer.html)

```ruby
	Quick Fox
	[Q, Qu, u, ui, i, ic, c, ck, k, "k ", " ", " F", F, Fo, o, ox, x]
```

* **Edge Ngram Tokenizer**, ngram tokizerdan farklı olarak ngramların başlangıcı her zaman kelime başlangıcıdır, yani kelimenin başından itibaren ngramlar oluşturulur. Default **min_gram: 1** ve **max_gram: 2** olduğu için örnekte incelemek için öncelikle bu değerler ayarlanmalıdır. Aşağıdaki örnek **min_gram: 2** ve **max_gram: 10** olarak yapılmıştır. Ngram ile farkı anlamak için aşağıdaki örneği inceleyebilirsiniz. **token_chars** özelliği ve daha fazlası için [tıklayınız.](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-edgengram-tokenizer.html)

```ruby
	Quick Foxes
	[ Qu, Qui, Quic, Quick, Fo, Fox, Foxe, Foxes ]
```

:warning: Film veya şarkı başlıkları gibi yaygın olarak bilinen bir sıraya sahip metinler için sorgu yapılacaksa **completion suggester** edge ngramlardan çok daha verimli bir seçimdir. "prefix queries" ve "completion suggester" araştırınız.
<br>
<br>

# Mapping
Edge Ngram mapping aşağıdaki gibi yapılır.
```ruby
PUT my-index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_autocomplete": {
          "tokenizer": "my_autocomplete_tokenizer",
          "filter": [ "lowercase","my_ascii_filter"]
        },
        "my_autocomplete_search": {
          "tokenizer": "lowercase",
          "filter": [ "my_ascii_filter" ]
        }
      },
      "tokenizer": {
        "my_autocomplete_tokenizer": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 10
        }
      },
      "filter": {
        "my_ascii_filter": {
          "type": "asciifolding",
          "preserve_original": true
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "my_autocomplete",
        "search_analyzer": "my_autocomplete_search"
      }
    }
  }
}
```
*  **min_gram**: Bir gram cinsinden minimum karakter uzunluğu. Varsayılan olarak 1'dir
*  **max_gram**: Bir gram cinsinden maksimum karakter uzunluğu. Varsayılan olarak 2'dir.

**Asciifolding** Türkçe karakter sorunları için kullanılır.
<br>
<br>

# Query
Edge ngram sorgusu aşağıdaki gibi yapılır.
```ruby
GET my-index/_search
{
  "query": {
    "match": {
      "title": {
        "query": "quick fo"
      }
    }
  }
}
```