# Document Bulma/Çekme
Id'si 100 yapılan Document'i Elektronik indexinden almak için:	
```ruby
GET /elektronik/_doc/100
```
id'si bilinmeyen Documentler'i güncellemek için aşağıdaki gibi veya search sorguları ile id bulunmalı:
```ruby
GET /elektronik/_search?q=Blender
```
<br>
<br>

# Güncelleme
### Alan Güncelleme
Varolan bir indexin sadece istenen alanını güncellemek için **_update** kullanılır:
```ruby
POST /elektronik/_update/100
{
     "doc": {
	 "in_stock": 7
      }
}
```
<br>
<br>

### Yeni Nitelik Ekleyerek Güncelleme
```ruby
POST /elektronik/_update/100
{
     "doc": {
	"tags": ["electronics","robotic"],
	"color": "red"
      }
}
```
<br>
<br>

### Komut Dosyalı Güncelleme
>  Değeri elle azaltmak yerine **otomatik** azalmasını nasıl sağlarız?
```ruby
POST /elektronik/_update/100
{
     "script": {
	"source": "ctx._source.in_stock--"
     }
}
```

**ctx --> context kısaltmasıdır. in_stock-- yaparak stoğu bir azaltırız.**
```ruby
POST /elektronik/_update/100
{
     "script": {
	"source": "ctx._source.in_stock-=params.quantity",
	"params": {
	    "quantity":4
	}
     }
}
```

Değişken miktar kadar azaltmak için ise parametre koyup *params.quantity* çıkararak azaltabiliriz. <br> 
		quantity = miktar

>  `Document güncellenince aslında değişmiş olmuyor, önceki Document silinip yerine düzenlenmiş yenisi konuluyor. `

<br>
<br>

# Document Silme
```ruby
DELETE /elektronik/_doc/100
```

