Otomatik metin tamamlama sorgularından biridir, fakat **index tabanlı** çözümlere (ngram, edge ngram) kıyasla daha yoğun kaynak tüketimine sebep olur. [Index_prefixes](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-prefixes.html)  eşleme parametresini kullanarak ön ek(prefix) sorgularını hızlandırabilirsiniz fakat yine de ngram sorguları daha sağlıklı olabilir. Ve en iyi çözüm **completion suggester**'dır.
<br>


[Match Phrase Sorgusu](Elasticsearch/Match Phrase Sorgusu) gibi sorgudaki kelimelerin sırası önemlidir. Örneğin **Çizgili Pijamalı Çocuk** metnini ararken **çiz**, **çizgili pij**, **pijamalı çoc**, **çizgili pijamalı** vb. yazılırsa bulunur, ama **çizgili çocuk**, **pijamalı çizgili** şeklinde sırayı bozan veya araya kelime sokma şeklindeki sorgular bulunmaz. Fakat bu sorun **slop** özelliği ile halledilir.
````ruby
  GET /filmler/_search
{
  "query": {
    "match_phrase_prefix": {
      "isim": {
        "query": "çizg"
      }
    }
  }
}
````

````ruby
  GET /filmler/_search
{
  "query": {
    "match_phrase_prefix": {
      "isim": {
        "query": "çizgili pij"
      }
    }
  }
}
````

## Slop Parametresi
Normalde sorgu yaparken araya kelime girerse veya sıraya uygun yazılmazsa match phrase sorguları çalışmaz. Fakat slop özelliği ile sorguya esneklik kazandırılabilir. Örneğin **çizgili pijamalı çocuk** documenti için **"slop":"1"** değeri ile aradaki kelime atlanarak **çizgili çocuk** sorgusu ile document bulunur. Eğer **"slop":"2"** yapılırsa hem iki kelime atlanarak sorgu bulunur hem de tersine kelime sırası ile de sonuç bulunur, yani **pijamalı çizgili** veya ** çocuk pijamalı** sonucu gibi. **çocuk çizgili** şeklinde 1 atlamalı ters sorgu için ise **"slop":"3"** yapılmalıdır, yani slop değeri bu şekilde isteğe göre ayarlanabilir.
````ruby
GET filmler/_search
{
  "query": {
    "match_phrase_prefix": {
      "isim": {
        "query": "çizgili çocuk",
        "slop":1
      }
    }
  }
}
````

````ruby
GET filmler/_search
{
  "query": {
    "match_phrase_prefix": {
      "isim": {
        "query": "çocuk çizg",
        "slop":3
      }
    }
  }
}
````
<br>
<br>

## Index Prefixes
[Index_prefixes](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-prefixes.html)  parametresi, prefix (ön ek) aramalarını hızlandırmak için terim ön eklerinin indexlenmesini sağlar.

*  **min_chars**, indexlenecek minimum ön ek uzunluğudur. 0'dan büyük olmalıdır ve varsayılan değer 2'dir. <br>
*  **max_chars**, indexe eklenecek maksimum ön ek uzunluğu. 20'den az olmalı ve varsayılan değer 5'tir.

````ruby
PUT filmler
{
  "mappings": {
    "properties": {
      "isim": {
        "type": "text",
        "index_prefixes": {
          "min_chars" : 1,
          "max_chars" : 10
        }
      }
    }
  }
}
````