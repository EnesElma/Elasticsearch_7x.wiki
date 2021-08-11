# Terminalde Index Oluşturma
**kullanicilar** isimli index:
>  `curl -XPUT "localhost:9200/kullanicilar"`

Mapping Ekleyerek Oluşturma:
>  `curl -H "Content-Type: application/json" -XPUT localhost:9200/kullanicilar -d '{"mappings":{"properties":{"isim":{"type":"text"}}}}'`

Shard ve Replica ile Oluşturmak (Indexi parçalara bölme ve Shard Kopyaları Oluşturma, Default Shard:1):
>  `curl -H "Content-Type: application/json" -XPUT localhost:9200/kullanicilar -d '{"settings":{"index":{"number_of_shards":3,"number_of_replicas":2}}}'`

Document Ekleyerek Oluşturma (Eğer index yoksa bu şekilde hem index oluşturulur hem de document eklenir):
>  `curl -H "Content-Type: application/json" -XPOST localhost:9200/kullanicilar/_doc -d '{"isim": "Enes Elma","boy": 180, "memleket": "Erzurum"}'`
<br>
<br>

# Kibanada Index Oluşturma

```ruby
PUT /index_isim
```

Shard ve Replica Oluşturmak (Indexi parçalara bölme ve Shard Kopyaları Oluşturma, Default Shard:1):
```ruby
PUT /index_isim
{
    "settings":{
	"number_of_shards":  2,
	"number_of_replica": 2
    }
}
```

Mapping Ekleyerek Oluşturma:
```ruby
PUT /kullanicilar
{
  "mappings": {
    "properties": {
      "isim":{
        "type": "text"
      }
    }
  }
}
```

Document Ekleyerek Oluşturma (Eğer index yoksa bu şekilde hem index oluşturulur hem de document eklenir):
```ruby
POST /kullanicilar/_doc
{
  "isim": "Enes Elma",
  "boy": 180,
  "memleket": "Erzurum"
}
```
<br>
<br>

# Index Silme
```ruby
DELETE index_isim
```