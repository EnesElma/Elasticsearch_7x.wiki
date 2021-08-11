Örneğin bir indexte bir takım verileriniz birikti ve sonradan farkettiniz ki **id** alanını **integer** yerine **string** olarak kaydetmişsiniz. Ancak varolan bir indexin veri tipini değiştirmeye çalıştığınızda Elasticsearch hata verecektir. <br>
<br>
Reindex ve Mapping kullanarak hatalı indexten yeni ve sağlıklı bir index oluşturabilirsiniz. Fakat uygulamanız hali hazırda kullanılıyorsa eğer uygulama içerisinde de bir çok yerdeki index ismini değiştirmeniz gerekecektir ve bu çok zahmetlidir.
<br>

Bu zahmetten ve hata yapma ihtimalinden kurtulmak için **_alias Api** kullanılır. Öncelikle **mapping** ve **reindex** kullanarak yeni index oluşturulur. Ardından çakışma olmaması için eski index silinir. Sonra da alias api ile yeni indexe takma ad verilir.
<br>


#### Kullanım
```ruby
DELETE /kullanicilar
```

```ruby
POST /_aliases
{
     "actions" : [
        { "add" : { "index" : "kullanicilar_0001", "alias" : "kullanicilar" } }
     ]
}
```
Üstteki örnekte **kullanicilar** isimli hatalı index silinde ardından oluşturulan **kullanicilar_0001** isimli yeni indexe eski indexin ismi **kullanicilar** takma ad olarak verildi.
<br>

Bu işlem teknik olarak "yeniden adlandırma" değildir, ancak yeniden indexe eklemeye gerek kalmadan muhtemelen yardımcı olabilir.
<br>


#### Takma Adları Görüntüleme
```ruby
GET _cat/aliases?v
```
<br>
<br>
<br>


[Kaynak](https://elasticsearch.kulekci.net/blog/2016/05/06/index-adi-olarak-alias-kullanmak-ve-reindex-api.html)



