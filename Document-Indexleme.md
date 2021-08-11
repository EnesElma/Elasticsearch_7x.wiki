# Tek Document Indexleme
Eğer eklenecek Document'in id'si elle verilmezse otomatik verilir:
```ruby
POST /elektronik/_doc
{
     "name": "Kahve Makinesi",
     "price": 90,
     "in_stock": 10
}
```

Document id'si elle verilecekse **_doc**'tan sonra eklenir:
```ruby
POST /elektronik/_doc/100
{
     "name": "Kahve Makinesi",
     "price": 90,
     "in_stock": 10
}
```
<br>
<br>

# Çoklu Document Indexleme (Bulk Api)
Birden çok Document üzerinde işlem yapılacaksa Bulk api kullanılır. 
Eğer otomatik id verilecekse **create** yerine **index** yazılmalı:

```ruby
POST /_bulk
	{"index": {"_index":"elektronik"}}
	{"name": "Tablet", "price":400, "in_stock":30}
	{"create": {"_index":"elektronik", "_id":201}}
	{"name": "Telefon", "price":4000, "in_stock":20}
	{"create": {"_index":"elektronik", "_id":202}}
	{"name": "Bilgisayar", "price":10000, "in_stock":34}
        {"update" : {"_id" : "1", "_index" : "elektronik"} }
        {"doc" : {"name" : "Usb Bellek"} }
        {"delete": {"_index":"elektronik", "_id" : "2" } }
```
<br>
<br>
