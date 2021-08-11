**Completion Suggester**, Elasticsearch'te otomatik tamamlama işlevini uygulamak için kullanılan bir tür önericidir. Finite State Transducer (Sonlu Durum Dönüştürücüsü) adı verilen bir bellek içi veri yapısı kullanır. Elasticsearch, FST'yi segment bazında depolar; bu, daha fazla yeni düğüm eklendikçe önerilerin yatay olarak ölçekleneceği anlamına gelir.
<br>

## Mapping 
Completion Suggester'ı kullanmak için, **completion** adı verilen özel bir mapping türü tanımlanmıştır. Örneğin içinde **name** ve **year** bilgileri olan **marvel_filmleri** isimli bir index oluşturduğumuzu varsayalım. Suggester kullanabilmek için ek olarak  **name_suggest** isimli ve **completion** tipinde bir field oluşturulur. Bu indexin mappingi aşağıdaki gibi olacak. Tam film listesi için [tıklayınız.](https://github.com/taranjeet/data/blob/master/marvel_movies_v2.json)
````ruby
PUT marvel_movies
{
  "mappings": {
      "properties": {
        "name":{
          "type": "text"
        },
        "name_suggest": {
          "type": "completion"
        },
        "year": {
          "type": "keyword"
        }
      }
  }
}
````
<br>

## Data Indexleme
Mapping oluşturulduktan sonra aşağıdaki gibi indexe ekleme yapılır:
````ruby
POST marvel_movies/_doc
{
  "name":"Iron Man",
  "name_suggest": {
    "input": ["Iron Man"]
  },
  "year": 2008
}


POST marvel_movies/_doc
{
  "name":"Thor",
  "name_suggest": {
    "input": ["Thor"]
  },
  "year": 2011
}
````
<br>

## Query
Documentler indexlendikten sonra aşağıdaki gibi suggester sorgusu yapılır. Suggester **prefix** şeklinde çalışır ve metnin başından itibaren arama gerçekleştirilir. Ortadan arama şeklinin çözümü yazının devamında işlenecektir.
````ruby
GET marvel_movies/_search
{
  "suggest": {
    "movie-suggest": {
      "prefix": "thor",
      "completion": {
        "field": "name_suggest"
      }
    }
  }
}
````

Yukardaki sorguda **th** veya **thor** yazarsak kendisi aramayı otomatik tamamlar. Gelen sonuçlar metin eşleşmesine göre sıralanır ve tümünün score değeri 1 dir. Örneğin indexte **Thor** ve **Thor Ragnarok** filmleri varsa ve **thor** şeklinde arama yaparsak **Thor** ilk sırada ve **Thor Ragnarok** ikinci sırada gösterilir çünkü içinde fazladan **ragnarok** kelimesi olduğu için aramayla daha az uyuşur. Fakat isteğe göre bazı önerileri ön plana çıkarabiliriz. Bunun için **weight** özelliği kullanılır. 
<br>
<br>

## Weight Özelliği
Örneğin film listesinde **Iron Man 2** ve **Iron Man 3** filmleri olsun, üçüncü film en son çıktığı için önerilerde daha önde olmasını istiyorsak **weight** değerini aşağıdaki gibi daha yüksek yapmalıyız. Default değer 1 dir.
````ruby
POST marvel_movies/_doc
{
  "name":"Iron Man 3",
  "name_suggest": {
    "input": ["Iron Man 3"],
    "weight": 5
  },
  "year": 2008
}


POST marvel_movies/_doc
{
  "name":"Iron Man 2",
  "name_suggest": {
    "input": ["Iron Man 2"]
  },
  "year": 2011
}
````
Yukardaki indexlemeden sonra suggester ile **ir** veya **iron** şeklinde arama yaptığımızda üçüncü film öneri olarak daha önde çıkar.

Eğer var olan bir documentin weight değerini eklemek, azaltmak veya arttırmak istersek normal document güncelleme ile aşağıdaki gibi yapabiliriz. 
````ruby
POST /marvel_movies/_update/document_id
{
  "doc": {
    "name_suggest": {
       "weight": 6
    }
  }
}
````
<br>
<br>

## Fuzzy ve Size
[Fuzzy](Elasticsearch/Fuzzy Arama) ile hata toleransı ayarlayabiliriz (örneğin **iron man** yerine **iron max** yazarsak) ve  gösterilecek document sayısını kontrol etmek için **size** değeri belirtebiliriz. 
````ruby
GET marvel_movies/_search
{
  "suggest": {
    "movie-suggest": {
      "prefix": "irox",
      "completion": {
        "field": "name_suggest",
        "size": 4,
        "fuzzy":{
          "fuzziness": "auto"
        }
      }
    }
  }
}
````
<br>
<br>

## Metnin Ortasından Sorgu Yapma
Örneğin indeximizde **Captain America: The First Avenger** filmi olsun. Yukardaki gibi indexleme yaparsak ve **america** veya **avenger** şeklinde suggester sorgusu yaparsak herhangi bir sonuç bulunmaz, çünkü daha önce söylediğimiz gibi suggester sorgular **prefix** şeklinde metnin başından itibaren arama yapar. Bunun çözümü olarak metni aşağıdaki gibi kanonik şekilde parçalayarak indexlemeliyiz. 
````ruby
POST marvel_movies/_doc
{
  "name":"Captain America: The First Avenger",
  "name_suggest": {
    "input": [
      "Captain America: The First Avenger",
      "America: The First Avenger",
      "The First Avenger",
      "First Avenger",
      "Avenger"]
  },
  "year": 2011
}
````

Bu şekilde sorgu metnin neresinden başlarsa başlasın document bulunur. 
<br>
<br>

## Analyzer ve Synonyms
Suggester içinde anaylzer ve Synonym aşağıdaki gibi kullanılır. [Analyzer](Elasticsearch/Tokenizer ve Analyzer) ve [Synonyms](Elasticsearch/Synonyms) yazılarını inceleyebilirsiniz.
````ruby
PUT /marvel_movies
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "my_analyzer": {
          "tokenizer": "standard",
          "filter": [ "lowercase","my_ascii_filter","my_synonym_filter"]
        }
      },
      "filter": {
        "my_ascii_filter": {
          "type": "asciifolding",
          "preserve_original": true
        },
        "my_synonym_filter":{
          "type": "synonym",
          "synonyms_path":"analysis/synonyms.txt"
        }

      }
    }
  },
  "mappings": {
    "properties": {
        "name":{
          "type": "text",
          "analyzer": "my_analyzer"
        },
        "name_suggest": {
          "type": "completion",
          "analyzer": "my_analyzer"
        },
        "year": {
          "type": "keyword"
        }
    }
  }
}
````
**asciifolding** ile türkçe karakter sorunu çözülür ve synonym ile örneğin **iron man** yerine **demir adam** şeklinde sorgulama yaptığımızda bize **iron man** sonucunu gösterir.
<br>
<br>

Kaynak ve daha fazla bilgi(suggester içinde filter vb.) için [tıklayınız.](https://medium.com/@taranjeet/elasticsearch-using-completion-suggester-to-build-autocomplete-e9c120cf6d87)



