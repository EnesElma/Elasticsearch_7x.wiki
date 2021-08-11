Elasticsearch'te eş anlamlı, yakın anlamlı veya aynı manaya gelecek kelimeleri birbiriyle bağdaştırmak için **synonyms** kullanılır. 
Örneğin:
````ruby
        laptop  -> notebook, bilgisayar
        mouse   -> fare
        iphone  -> ayfon
        krem    -> merhem
        siyah   -> kara
```` 
Yukardakiler ve benzeri bir çok kelime bağdaştırıldığında arama sorguları önemli ölçüde iyileştirilir. ,
<br>

## Synonym Dosyası Oluşturma
Synonym kelimeleri tanımlamak için **/etc/elasticsearch** içine **analysis** isimli klasör oluşturulur ve bu klasörün içinde **synonym.txt** dosyası oluşturulur.

>  `sudo mkdir /etc/elasticsearch/analysis` <br>
>  `sudo nano /etc/elasticsearch/analysis/synonyms.txt` <br>

Ardından dosyanın içine synonym kelimeler aşağıdaki syntax ile eklenir.
````ruby
    laptop  => notebook, bilgisayar
    mouse   => fare
    ayfon   => iphone
    krem    => merhem
    kara    => siyah
    ip      => iphone, ip
```` 

## Kullanım
**synonyms_path** şeklinde dosya yolu eklenerek yapılır.
````ruby
PUT deneme
{
  "settings": {
    "analysis": {
      "filter": {
        "synonym_test":{
          "type": "synonym",
          "synonyms_path":"analysis/synonyms.txt"
        }
      },
      "analyzer": {
        "my_analyzer": {
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "synonym_test"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name":{
        "type": "text",
        "analyzer": "my_analyzer"
      }
    }
  }
}
```` 
Yukarda oluşturulan indexin analyzer'ını denemek için aşağıdaki sorguyu kullanabiliriz.
````ruby
GET deneme/_analyze
{
  "text": ["ayfon","kara"],
  "analyzer": "my_analyzer"
}
```` 



## Yeni Kelimeler Ekleme
Yeni kelimeler eklemek istediğimizde dosyayı açıp kelimeleri ekliyoruz ve ardından update işlemi için aşağıdaki gibi **_close** ve **_open** apilerini kullanıyoruz.
>  `POST index_adi/_close` <br>
>  `POST index_adi/_open` <br>



