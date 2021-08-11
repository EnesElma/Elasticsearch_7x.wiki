Bir document'in birden çok alanında(field) arama yapmak için kullanılan arama şeklidir. Aranan kelimenin birden çok alanla uyuşması **arama skorunu** yükseltir. Örneğin indeximiz aşağıdaki document'lerden oluşsun:
````ruby
     "name": "Lenovo 250GB SSD Laptop",
     "price": 8000,
     "in_stock": 15,
     "category":"Bilgisayar"


     "name": "250GB SSD Disk",
     "price": 320,
     "in_stock": 35,
     "category":"SSD Disk"
````
Hem **name** hem de **category** alanlarını kullanarak arama yapmak için **multi match** kullanılır. 

````ruby
GET elektronik/_search
{
  "query": {
    "multi_match": {
      "query": "ssd",
      "fields": ["name","category"]
    }
  }
}
````
Yukardaki sorguda name **veya** category alanlarında **ssd** kelimesi geçen sonuçlar gösterilir. Bilgisayar ürününde **ssd** geçtiği için ve disk ürününde hem name hem de category de **ssd** geçtiği için gösterilir. <br>
 <br>
:warning: Fakat ikinci üründe hem **name** hem de **category** alanında **ssd** kelimesi olduğu için **arama skoru** daha yüksek çıkar.:warning: 