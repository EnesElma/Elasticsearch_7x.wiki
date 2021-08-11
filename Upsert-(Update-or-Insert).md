**Document zaten mevcutsa, Script çalıştırılır, ama Document yoksa yeni bir Document indexlenir.**
```ruby
POST /elektronik/_update/101
{
	"script": {
		"source": "ctx._source.in_stock++"
	},
	"upsert": {
		"name": "Blender",
		"price": 120,
		"in_stock":23
	}
}
```
Eğer 101 id ile herhangi bir Document yoksa upsert komutu ile Document oluşturulur. Eğer varsa script içinde ki kod ile güncelleme yapılır ve stok arttırılır.