## Nedir
Elasticsearch’de **mapping** verilerin index’lerde nasıl tutulacağını(text,keyword,date,intiger vb) belirleyen yapılarıdır. Mapping ile **field** alanlarına **type** değeri verilir. 
<br>

Index oluştururken eğer mapping ataması yapmazsanız Elasticsearch indexe eklenen ilk Document'in field alanlarına göre otomatik mapping oluşturur. Ve **varolan bir mapping sonradan değiştirilemez** ([çözüm için bakınız](Elasticsearch/Reindex Tablo Aktarma)).
<br>
<br>

## Mapping Type Türleri
#### Text Type
Bir metin **text** türünde indexlenirse kelimelerine ayrılarak indexlenir ve search işlemlerinde metnin herhangi bir kelimesi aranarak da bulunabilir. Örneğin "Zeytin Dalı" metni için "zeytin" aratılırsa ilgili Document bulunabilir.
#### Keyword Type
Bir metin **keyword** türünde indexlenirse kelimelerine ayrılmadan indexlenir ve search işlemlerinde sadece metnin tamamı aranarak bulunabilir. Örneğin "Zeytin Dalı" metni için "zeytin" aratılırsa ilgili Document **bulunamaz**, bulunması için komple metin aranmalıdır yani "zeytin dalı". 
#### Date Type
Tarih tipinde indexleme için kullanılır. 
#### Boolean Type
True ve False değeri vererek indexleme için kullanılır.
#### Range Type
Aralık vererek indexlemekte kullanılır. **intiger_range, date_range, ip_range vb**
#### Ip Type
ip = ip adresi
<br>
<br>

#### Mapping Oluşturma
```ruby
PUT /my-index-000001
{
  "mappings": {
    "properties": {
      "age":    { "type": "integer" },  
      "email":  { "type": "keyword"  }, 
      "name":   { "type": "text"  }     
    }
  }
}
```

Bir alan hem text hem de keyword olarak da indexlenebilir. Fakat mapping yapılmadığında Elasticsearch metin alanları için bunu default olarak kendisi yapar.
```ruby
PUT kullanicilar
{
  "mappings": {
    "properties": {
      "baba_adi": { 
        "type": "text",
        "fields": {
          "keyword": { 
            "type": "keyword"
          }
        }
      }
    }
  }
}
```
<br>
<br>

## Mapping Yeni Alan Ekleme
Zaten varolan bir indexin Mapping'ine yeni alan eklenebilir. Bunun için **_mapping** sona yazılır.
```ruby
PUT /my-index-000001/_mapping
{
    "properties": {
      "age":    { "type": "integer" },  
      "email":  { "type": "keyword"  }, 
      "name":   { "type": "text"  }     
    }
}
```


