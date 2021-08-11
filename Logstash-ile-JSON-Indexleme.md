Json dosyamız aşağıdaki gibi olsun ve **home** dizinindeki kullanıcı klasörümüzde **data.json** şeklinde kayıtlı olsun (**/home/elmaenes123/data.json**):
````ruby
{"id":1,"timestamp":"2019-09-12T13:43:42Z","paymentType":"Amex","name":"Merrill Duffield","gender":"Female","ip_address":"132.150.218.21","purpose":"Toys","country":"United Arab Emirates","age":33}
{"id":2,"timestamp":"2019-08-11T17:55:56Z","paymentType":"Visa","name":"Darby Dacks","gender":"Female","ip_address":"77.72.239.47","purpose":"Shoes","country":"Poland","age":55}
{"id":3,"timestamp":"2019-07-14T04:48:25Z","paymentType":"Visa","name":"Harri Cayette","gender":"Female","ip_address":"227.6.210.146","purpose":"Sports","country":"Canada","age":27}
{"id":4,"timestamp":"2020-02-29T12:41:59Z","paymentType":"Mastercard","name":"Regan Stockman","gender":"Male","ip_address":"139.224.15.154","purpose":"Home","country":"Indonesia","age":34}
{"id":5,"timestamp":"2019-08-03T19:37:51Z","paymentType":"Mastercard","name":"Wilhelmina Polle","gender":"Female","ip_address":"252.254.68.68","purpose":"Health","country":"Ukraine","age":51}
````

Json dosyasını logstash ile elasticsearch'e uyumlu hale gelecek şekilde filtreleyip output ile indexliyeceğiz. Bunun için **/etc/logstash/conf.d** klasörü altına **json-indexing.conf** adında kendi config dosyamızı aşağıdaki gibi oluşturuyoruz (**/etc/logstash/conf.d/json-indexing.conf**):


````ruby

input {
  file {
    path => "/home/elmaenes123/data.json"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
filter {
  json{
    source => "message"
  }
}
output {
   elasticsearch {
     hosts => "http://localhost:9200"
     index => "demo-json"
     user => elastic
     password => elasticsearch_sifresi
  }
stdout {}
}
````

:warning: Input kısmındaki dosya yolu(**path**) ve output kısmındaki **user ve password** değerlerine dikkat edilmelidir. :warning: 
<br>
<br>


### Input
*  **path**, input dosyasının tam yolunu gösterir.

*  **Start_position**, Logstash'a dosyayı en baştan okuması talimatını verdiğimiz yerdir. Bu ayar yalnızca ilk kez okunan dosyalar için
      geçerlidir. Varsayılan olarak, program, kendisine düzenli aralıklarla veri eklenecek bir dosyayı işlemeyi beklediğinden, en sondan okumayı
      tercih eder.Bu şekilde, JSON dosyasının sonuna her eklendiğinde yalnızca yeni verileri içe aktarabilir. Dosya daha önce görüldüyse, ne
      yapılacağına karar vermek için sonraki parametre kullanılacaktır.

*  **sincedb_path**, bir input dosyasında parse edilen son satırı izleyen bir veritabanı dosyasına işaret eder. Input dosyası bir dahaki sefere
      parse edildiğinde, işlem sincedb dosyasında kaydedilen konumdan devam eder. 
<br>
<br>

### Filter
Prune, Mutate gibi filtrelerin uygulandığı kısımdır.
<br>
<br>

### Output
*  **elasticsearch** ayarları içindir, host, index ismi(**herzaman küçük harf**), username ve password ayarlanan yapıldığı kısımdır.

*  **stdout** içe aktarma eyleminin terminaldeki durum çıktısını ve günlük bilgilerinin görüntülemesini sağlayacaktır.
<br>

Yukardaki konfigürasyon dosyası tamamlanınca aşağıdaki kod kullanılarak logstashten index aktarımı yapılabilir.
>  `sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-indexing.conf`
<br>
<br>

# Mutate ve Prune
Yukardaki config dosyasıyla elasticsearche veriler kaydedildiğinde **ip, path, version, host vs** şeklinde kaydetmek istemeyeceğiniz field alanlarıda elasticsearche kaydedilebilir. Bunun için filter içinde **Mutate** ve **Prune** gibi yapılar kullanılır. 

*  **Mutate** ile datalar mutasyona uğratılır, yani convert(dönüştürme), remove_field(field silme) gibi işlemler yapılır:
````ruby
filter {
    ...
    mutate {
      convert => {
        age => "intiger"
      }
      remove_field => ["message","path","host"]      
    }
}
````

*  **Prune** ile sadece istenen field alanları seçilebilir. Örneğin sadece **name** ve **age** değerleri alınıp diğer herşey dışarda bırakılırsa aşağıdaki gibi kullanılır:
````ruby
filter {
    ...
      prune {
        whitelist_names => [ "name", "age" ]
      }
}
````
Prune ve mutate'in birçok farklı özelliği vardır.