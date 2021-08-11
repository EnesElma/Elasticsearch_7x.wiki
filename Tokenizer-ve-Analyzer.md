# Nedir
Elasticsearch'e bir veri gönderildiği zaman çeşitli tokenizer ve analyzer'lardan geçer ve indexlenip veritabanına kaydedilir. Metinleri kelimelere bölme, küçük harf yapma, noktalamaları kaldırma vb işlemlerden sonra indexlenmesini sağlar.
<br>
<br>
<br>

# Tokenizer
**Tokenizasyon (Tokenization)**, metinleri belirli bir kurala dayalı olarak kelime parçalarına veya  token(simge, işaret) adı verilen terimsel parçalara ayırma işlemidir. <br>
Örnek:
```ruby
	input  ->   "Örnek METİN parçaSI."
	output ->   ["örnek", "metin", "parçası"]
```
## Tokenizer Türleri
Indexleme yapmadan bir metni tokenizer ile analiz etmek için **_analyze Api** kullanılabilir.
```ruby
POST _analyze
{
  "tokenizer": "tokenizer ismi",
  "text": "Analiz yapılacak metin"
}
```
#### 1.Kelime Odaklı Tokenizer'lar
Aşağıdaki tokenizerlar genellikle tam metni tek tek sözcüklere ayırmak için kullanılır: <br>

* **Standard Tokenizer**'da gönderilen metin sadece kelimelere ayrılır, noktalamalar kaldırılır fakat tırnak işareti engellenmez.
```ruby
	The lazy dog's bone BROWN-Fox..2
	[The, lazy, dog's, bone, BROWN, Fox, 2]
```

* **Letter Tokenizer**'da gönderilen metin kelimelere ayrılır, noktalamalar(tırnak dahil) ve rakamlar kaldırılır , fakat küçük harfe dönüştürülmez.
```ruby
	The lazy dog's bone BROWN-Fox..2
	[The, lazy, dog, s, bone, BROWN, Fox]
```
* **Lowercase Tokenizer**'da gönderilen metin kelimelere ayrılır, küçük harfe dönüştürülür, noktalamalar(tırnak dahil) ve rakamlar kaldırılır.
```ruby
	The lazy dog's bone BROWN-Fox..2
	[the, lazy, dog, s, bone, brown, fox]
```
* **Whitespace Tokenizer**'da gönderilen metin sadece boşluklarla ayrılır, noktalama ve her şey aynı kalır. Çok uzun kelime sorunlarını engellemek için *max_token_length* özelliği kullanılır.
```ruby
	The lazy dog's bone BROWN-Fox..2
	[The, lazy, dog's, bone, BROWN-Fox..2]
```
* **UAX URL Email Tokenizer** içinde mail adresi olan metinler için özel yapıdır.
```ruby
	Email me at john.smith@global-international.com
	[Email, me, at, john.smith@global-international.com ]
```
<br>

#### 2.Kısmi Kelime Tokenizer'lar
Bu tokenizerlar, kısmi kelime eşleştirme için metni veya kelimeleri küçük parçalara ayırır. Örneğin sorgularda **ip** yazdığımızda kelimenin devamını tahmin ederek **iphone** şeklinde tamamlamaya çalışır. (Benzer yapılar için <ins>"prefix queries"</ins> ve <ins>"completion suggester"</ins> araştırınız.)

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

:warning: Film veya şarkı başlıkları gibi yaygın olarak bilinen bir sıraya sahip metinler için sorgu yapılacaksa **completion suggester** edge ngramlardan çok daha verimli bir seçimdir. <ins>"prefix queries"</ins> ve <ins>"completion suggester"</ins> araştırınız.
<br>
<br>

#### 3.Yapılandırılmış Text Tokenizer
Bu tokenizerlar genellikler tam metin yerine identifierlar, e-posta adresleri, posta kodları ve path gibi yapılandırılmış metinler için kullanılır.

* **Keyword Tokenizer**'da metin kelimelere ayrılmaz ve olduğu gibi kalır.
```ruby
	Quick Foxes
	[Quick Foxes]
```
* **Pattern Tokenizer**'da metin kelimelere ayrılır fakat alt tire(_) içeren kelimeler ayrılmaz.
```ruby
	The foo_bar_size's default is 5.
	[The, foo_bar_size, s, default, is, 5]
```
<br>

Daha fazlası için [tıklayınız.](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenizers.html#_structured_text_tokenizers)
<br>

## Token Filter
Tokenizerdan üretilen tokenler üstünde bir veya birden fazla filtreleme yapılarak istenen şekilde modifiye yapılmasına yarayan araçtır. Token filterlara bakmak için [tıklayınız.](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenfilters.html)
```ruby
POST _analyze
{
  "tokenizer": "tokenizer ismi",
  "filter": ["filter 1", "filter 2",....],
  "text": "Analiz yapılacak metin"
}
```
* Örneğin standard tokenizera küçük harf için **lowercase filter** ve tekrarlı kelimeleri silmek için **unique filter** eklemek istersek aşağıdaki gibi yapabiliriz:
```ruby
POST _analyze
{
  "tokenizer": "standard",
  "filter": ["lowercase","unique"], 
  "text": "The quick fox JUMPS the lazy fox"
}
```
Yukardaki sorgunun çıktısı:

```ruby
	[the, quick, fox, jumps, lazy]
```
<br>

 * Veya Türkçedeki "ama, veya, acaba, çok daha" vb. indexlenmesi gereksiz olan kelimeleri çıkarmak için **stopwords filter** kullanmak gereklidir. Daha fazla bilgi için [buraya](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-stop-tokenfilter.html) ve [buraya](https://www.elastic.co/guide/en/elasticsearch/reference/7.x/analysis-stop-analyzer.html) tıklayınız.
```ruby
POST _analyze
{
  "tokenizer": "standard",
  "filter": [
    {"type":"stop",
     "stopwords":"_turkish_"}
    ],
  
  "text": "Ben bile daha gelmedim."
}
```
Yukardaki sorgunun çıktısı:

```ruby
	[Ben, gelmedim]
```
<br>



https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-stop-tokenfilter.html#analysis-stop-tokenfilter-stop-words-by-lang


[Apostrophe filter](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-apostrophe-tokenfilter.html), [Stop filter](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-stop-tokenfilter.html) ve [diğer filter](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenfilters.html) leri inceleyiniz.



<br>
<br>
<br>

# Analyzers
Analyzer, elasticsearch'te field alanlarını analiz etmek için herhangi bir field alana uygulanabilen <ins>**tokenizer ve filtrelerin bir kombinasyonudur**</ins>.

## Analyzer Türleri
* **Standard analyzer**'da gönderilen metin kelimelere ayrılır, hepsi küçük harfe dönüştürülür ve tırnak işareti engellenmez. Standard tokenizer ile lowercase filter kombinasyonudur. Ek olarak içinde **stopword** kullanılır. Ek bilgi için [tıklayınız.](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-standard-analyzer.html).
```ruby
	The lazy dog's bone BROWN-Fox..2
	[the, lazy, dog's, bone, brown, fox, 2]
```
* **Simple analyzer**'da gönderilen metin kelimelere ayrılır, hepsi küçük harfe dönüştürülür ve tırnak işareti de kaldırılır. Lowercase tokenizer türevidir.
```ruby
	The lazy dog's bone BROWN-Fox..2
	[the, lazy, dog, s, bone, brown, fox, 2]
```
* **Whitespace analyzer**'da gönderilen metin kelimelere ayrılır, küçük harfe dönüştürülmez ve noktalamalar da indexlenir. Whitespace tokenizer türevidir.
```ruby
	The lazy dog's bone BROWN-Fox..2
	[The, lazy, dog's, bone, BROWN-Fox..2]
```
* **Stop analyzer**'da simple analyzer gibidir ama ek olarak istenmeyen kelimelerin ve sayıların indexlenmemesi için **stopwords** kullanılır. Default olarak **_englis_ tokenizer** kullanılır, yani "the, is, are" gibi kelimeler engellenir. **stopwords** diğer analyzerlar içinde de kullanılabilir.
```ruby
  "stopwords": ["lazy", "the", "bone"]
	The lazy dog's bone BROWN-Fox..2
	[dog, s, brown, fox]
```
* **Keyword analyzer**'da gönderilen metin kelimelere ayrılmadan olduğu gibi indexlenir. Keyword tokenizer türevidir
```ruby
	The lazy dog's bone BROWN-Fox..2
	[The lazy dog's bone BROWN-Fox..2]
```
<br>
<br>


# Indexe Tokenizer ve Analyzer Ekleme
Oluşturma şekli olarak önce Tokenizer ve Filter oluşturulup sonra Analyzer içine eklenebilir. <br>
1.  Öncelikle **settings** ve içine **analysis** oluşturulur. Analysis içine **tokenizer, filter ve analyzer** eklenir(Bunlar isteğe göre eklenip çıkarılabilir, örn filter yapılmayacaksa filter eklenmez):
```ruby
PUT deneme
{
  "settings": {
    "analysis": {
      "tokenizer": {....},
      "filter": {....},
      "analyzer": {....}
    }
  }
}
```
2.  Ardından Tokenizer, Filter ve Analyzer içine kendi isimlendirdiğimiz tokenizer, filter ve analyzerları ekliyoruz:
```ruby
PUT deneme
{
  "settings": {
    "analysis": {
      "tokenizer": {
        "my_tokenizer":{....}
      },
      "filter": {
        "my_filter":{....}
      },
      "analyzer": {
        "my_analyzer":{....}
      }
    }
  }
}
```
3.  Ardından özel isimlendirdiğimiz tokenizer ve filterı özel olarak isimlendirdiğimiz analyzerın içine yazıyoruz.
```ruby
PUT deneme
{
  "settings": {
    "analysis": {
      "tokenizer": {
        "my_tokenizer":{....}
      },
      "filter": {
        "my_filter":{....}
      },
      "analyzer": {
        "my_analyzer":{
          "tokenizer":"my_tokenizer",
          "filter": ["my_filter"]
        }
      }
    }
  }
}
```
4.  Ardından tokenizer içine kullanılacak tokenizer tipini ve varsa eğer istenen konfigürasyon özelliklerini verebiliriz.
```ruby
PUT deneme
{
  "settings": {
    "analysis": {
      "tokenizer": {
        "my_tokenizer":{
          "type": "standard"
        }
      },
      "filter": {
        "my_filter":{}
      },
      "analyzer": {
        "my_analyzer":{
          "tokenizer":"my_tokenizer",
          "filter": ["my_filter"]
        }
      }
    }
  }
}
```
5.  Son olarak filter içine kullanılacak filter tipini ve varsa eğer istenen konfigürasyon özelliklerini verebiliriz. Örneğin lowercase ve language özelliği ekleyelim.
```ruby
PUT deneme
{
  "settings": {
    "analysis": {
      "tokenizer": {
        "my_tokenizer":{
          "type": "standard"
        }
      },
      "filter": {
        "my_filter":{
          "type": "lowercase",
          "language": "turkish"
        }
      },
      "analyzer": {
        "my_analyzer":{
          "tokenizer":"my_tokenizer",
          "filter": ["my_filter"]
        }
      }
    }
  }
}
```
<br>
<br>

Oluşturulan analyzerı indexleme yapmadan denemek için:
```ruby
POST deneme/_analyze
{
  "analyzer": "my_analyzer",
  "text": "İstanbul çok GÜZEL..2"
}
```